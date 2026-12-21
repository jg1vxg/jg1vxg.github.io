+++
title = "PAN-OSにLet's Encryptの証明書をXML APIで自動投入する"
date = "2026-12-22"
tags = ["Palo Alto", "PAN-OS", "Let's Encrypt", "acme.sh", "XML API", "SSL Inbound Inspection"]
description = "SSL Inbound Inspection用に、acme.shで更新した証明書をPAN-OSへXML APIで入れる仕組みと、実機で踏んだ罠（パスフレーズ31文字、EC鍵の形式、403、vsys）のメモ"
draft = false
noindex = false
+++

Palo AltoでSSL Inbound Inspectionを使うと、守りたいWebサーバの証明書と秘密鍵をファイアウォールにも持たせる必要がある。Let's Encryptの証明書は更新のたびに中身が変わるので、手で入れ替えていると絶対どこかで忘れる。そこで、更新された証明書を拾ってPAN-OSへXML APIで入れる仕組みを作った話。

<!--more-->

## 概要

- Webサーバ側はacme.shで証明書を更新し、決まった置き場にパーミッション600で置く
- 管理用の中央サーバがcronで毎分SSHして、置き場の証明書を取ってくる（pull型）
- 証明書のSHA-256フィンガープリントが前回と同じなら何もしない
- 変わっていたら鍵ペアをXML APIでimportし、自分の変更だけを部分コミットする

APIキーはWebサーバには置かない。Webサーバが取られても、Paloの設定を書き換えられる鍵が一緒に漏れないようにするため。

## なぜ自動化が要るか

Let's Encryptの証明書の有効期間は短くなっていく。既定のclassicプロファイルは2027年2月10日に64日、2028年2月16日に45日になる。更新の回数が増えるほど、手作業での入れ替えは破綻する。

もう一つ大事なのが、Paloは「サーバが返した証明書」と「復号ルールに登録した証明書」が一致しないセッションを終了させること。復号をあきらめて素通しにはしてくれない。Decryptionログには終了理由として証明書の不一致が出る。つまり、Webサーバだけ先に新しい証明書になると、その間のHTTPSが切れる。

## 構成

```
 [Webサーバ]                         [管理サーバ]                       [PAN-OS]
  acme.sh                             cron (毎分)
    └─ ~/palo-ssl-auto/fullchain.pem ──ssh pull──> 指紋比較
                                                    └─ 変化あり ──XML API──> import (keypair)
                                                                             partial commit
```

置き場の `fullchain.pem` には鍵・サーバ証明書・中間証明書が入っている。

## 実装の要所

全体は数十行のシェルスクリプト。APIキーや管理IFのホスト名は `.env` に逃がしている。

```sh
# .env
PAN_HOST=fw.example.akirakko.com  # 管理IF
PAN_ADMIN=svc-certpull            # 部分コミットの対象にする管理者（APIキーの持ち主）
PAN_VSYS=vsys1                    # 証明書を入れるvsys
PAN_CACERT=./fw-mgmt.pem          # 管理IFの証明書
CERT_NAME=www-inbound             # Palo上の証明書オブジェクト名
SRC_HOST=www.example.akirakko.com
SRC_PATH=palo-ssl-auto/fullchain.pem
```

### 1. 取ってきて、変わっていなければ終わる

```sh
work=$(mktemp -d /dev/shm/palo-ssl.XXXXXX); trap 'rm -rf "$work"' EXIT

ssh "$SRC_HOST" "cat $SRC_PATH" > "$work/fullchain.pem"
fp=$(openssl x509 -in "$work/fullchain.pem" -noout -fingerprint -sha256)
[[ "$fp" == "$(cat last.fp 2>/dev/null)" ]] && exit 0
```

毎分回しても、証明書が変わらない限りAPIは一回も叩かない。

### 2. 鍵を暗号化して、証明書とまとめる

keypairのimportは、パスフレーズで暗号化した鍵と証明書を1つのPEMにまとめて渡す。

```sh
export PASS=$(openssl rand -hex 15)   # 30文字。31文字を超えるとimportが失敗する

# EC鍵は openssl ec、RSA鍵は -traditional を付けて「従来形式」で暗号化する
openssl ec  -in "$work/fullchain.pem" -aes256 -passout env:PASS -out "$work/key.enc" 2>/dev/null \
 || openssl rsa -in "$work/fullchain.pem" -aes256 -traditional -passout env:PASS -out "$work/key.enc"

sed -n '/BEGIN CERTIFICATE/,/END CERTIFICATE/p' "$work/fullchain.pem" > "$work/certs.pem"
cat "$work/key.enc" "$work/certs.pem" > "$work/bundle.pem"
```

証明書はサーバ証明書→中間証明書の順で入れておく。

### 3. import

```sh
printf 'X-PAN-KEY: %s\n' "$PAN_KEY" > "$work/hdr"
api() { curl -sS --cacert "$PAN_CACERT" -H @"$work/hdr" "$@"; }

res=$(api -F "file=@$work/bundle.pem" -F "passphrase=$PASS" \
  "https://$PAN_HOST/api/?type=import&category=keypair&certificate-name=$CERT_NAME&format=pem&vsys=$PAN_VSYS")
grep -q 'status="success"' <<<"$res"
```

APIキーとパスフレーズはURLに載せない。クエリ文字列に入れると、プロキシや管理系のログに残る可能性がある。

同じ名前でimportすると上書きになるので、復号ルール側の参照は変えなくてよい。

### 4. 自分の変更だけ部分コミットして、ジョブを待つ

```sh
res=$(api -G "https://$PAN_HOST/api/" --data-urlencode type=commit --data-urlencode action=partial \
  --data-urlencode "cmd=<commit><partial><admin><member>$PAN_ADMIN</member></admin></partial></commit>")
job=$(sed -n 's:.*<job>\([0-9]*\)</job>.*:\1:p' <<<"$res")

while :; do
  st=$(api -G "https://$PAN_HOST/api/" --data-urlencode type=op \
    --data-urlencode "cmd=<show><jobs><id>$job</id></jobs></show>")
  grep -q '<status>FIN</status>' <<<"$st" && break
  sleep 5
done
grep -q '<result>OK</result>' <<<"$st" && echo "$fp" > last.fp
```

部分コミットにしておけば、ほかの人がGUIで作業中の候補設定を巻き込まない。

## 実機で踏んだ罠

### パスフレーズは31文字まで

`openssl rand -hex 24`（48文字）で作ったパスフレーズを渡したら、importがエラーコード17で失敗した。`-hex 15`（30文字）にしたら通った。

### EC鍵はPKCS#8だと鍵だけ失敗する

`openssl pkey -aes256` で暗号化したEC鍵を渡すと、次のように証明書だけ入って鍵が入らない。

```
Import of certificate www-inbound succeeded. Import of private key www-inbound failed.
```

`openssl pkey` の出力は `BEGIN ENCRYPTED PRIVATE KEY`（PKCS#8）。`openssl ec -aes256` で `BEGIN EC PRIVATE KEY` ＋ `Proc-Type: 4,ENCRYPTED` の従来形式にしたら通った。

OpenSSL 3系では `openssl rsa -aes256` もPKCS#8で出てくる。RSA鍵も `-traditional` を付けて従来形式にそろえておくのが無難。

### 権限を絞ったカスタムロールだとimportが403

最小権限にしたくて、XML APIの権限を絞ったカスタムロールの管理者を作り、そのAPIキーで叩いたら、keypairのimportがHTTP 403で弾かれた。Superuserのキーでは通った。

ちなみにacme.sh同梱の `deploy/panos.sh` は、XML APIのImportとCommitだけ許したロールでよい、という前提で書かれている。

### vsysを付けないと狙ったvsysに入らない

マルチvsysの機体で `vsys=` を省略したら、証明書がvsys1に入った。復号ルールが別のvsysにある場合、同じ名前の証明書が別の場所に増えるだけで、ルールは古い証明書を見たまま期限切れを迎える。`vsys=` は明示する。

acme.shの `deploy/panos.sh` もvsysを指定しないので、マルチvsysで使うときは注意。

### importがたまにこける

管理プレーンが忙しいタイミングで、importが一時的に失敗することがあった。同じ内容で数十秒あけてやり直せば通るので、import と commit にはリトライを入れた。

## 切り替えの瞬間

同じ名前で上書きすると、Paloのcommitが終わってからWebサーバが新しい証明書に切り替わるまでの間、証明書が一致しない時間ができる。

PAN-OS 10.2以降は、1つのSSL Inbound Inspectionルールに証明書を12枚まで登録できる。これを使って新旧2枚を並べれば、無停止で渡れる。

1. 新しい証明書を別の名前でPaloへimportする
2. 復号ルールに新しい証明書を足す（旧・新の2枚になる）
3. commitが終わったのを確かめてから、Webサーバを新しい証明書に切り替える
4. 古い証明書をルールから外し、オブジェクトも消す

どの時点でも、Webサーバが返す証明書はルールのどちらかと一致している。

## まとめ

- pull型にすると、APIキーをWebサーバに置かずに済む
- 指紋を見て、変わったときだけAPIを叩く
- パスフレーズは31文字以下、EC鍵は従来形式、`vsys=` は明示
- 順番は「Paloが先、Webサーバが後」

45日化までに、更新タイミングを固定の日数で決めている箇所がないかも見直しておきたい。

## 参考

- [Manage Certificates (API) — PAN-OS 10.2](https://docs.paloaltonetworks.com/pan-os/10-2/pan-os-panorama-api/pan-os-xml-api-use-cases/manage-certificates-api)
- [Import Files (API) — PAN-OS 10.2](https://docs.paloaltonetworks.com/pan-os/10-2/pan-os-panorama-api/pan-os-xml-api-request-types/import-files-api)
- [Commit (API) — PAN-OS 10.2](https://docs.paloaltonetworks.com/pan-os/10-2/pan-os-panorama-api/pan-os-xml-api-request-types/commit-configuration-api/commit)
- [Configure SSL Inbound Inspection — PAN-OS 10.2](https://docs.paloaltonetworks.com/pan-os/10-2/pan-os-admin/decryption/configure-ssl-inbound-inspection)
- [Multiple Certificate Support for SSL Inbound Inspection — PAN-OS 10.2](https://docs.paloaltonetworks.com/pan-os/10-2/pan-os-new-features/decryption-features/multiple-certificate-support-for-ssl-inbound-inspection)
- [Let's Encrypt: Upcoming Features](https://letsencrypt.org/ca/upcoming-features/)
- [acme.sh deploy/panos.sh](https://github.com/acmesh-official/acme.sh/blob/master/deploy/panos.sh)
