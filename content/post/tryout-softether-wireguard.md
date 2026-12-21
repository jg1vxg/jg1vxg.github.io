+++
author = "akirakko"
title = "Memo：SoftEther VPN (Developer Edition) でWireGuardを受けてみる話"
date = "2026-12-21"
description = "SoftEther VPN Developer EditionのWireGuardサーバ機能をSecureNATで使ってみた"
tags = [
    "SoftEther",
    "WireGuard",
    "VPN",
]
noindex = false
+++

Memo：SoftEther VPN (Developer Edition) でWireGuardを受けてみる話

<!--more-->

## Disclaimer

検証環境での実験です。Developer Editionは実験的なコードを含むと開発元自身が書いているので、本番投入は各自の判断で。

## 結論

- WireGuardを受けられるのはDeveloper Edition (5.x) のみ。設定は `vpncmd` だけでできる
- 今回の環境では、ローカルブリッジだと最初の数パケットしか通らなかった。SecureNATにしたら安定した
- PSKがサーバ全体で1つ、ピアのIPをサーバ側で縛れない、など本家WireGuardと違う点がある（[後述](#本家wireguardとの違い)）

## 背景

SoftEtherのユーザ管理・アクセスリスト・ログはそのまま使いつつ、クライアントはOS標準やWireGuard公式アプリで済ませたい。

## 構成

- Ubuntu 24.04
- SoftEther VPN Developer Edition 5.02 Build 5192（ソースビルド）
- クライアント：macOSのWireGuardアプリ

```
 [WireGuardクライアント 192.168.30.201]
        │ UDP 51820
 ┌──────▼───────────────────────┐
 │ vpn-test01                   │
 │  仮想HUB DEFAULT             │
 │   └ SecureNAT 192.168.30.1   │
 └──────┬───────────────────────┘
        │ vpn-test01のIPでNAT
   既存NW (10.10.0.0/16, 10.20.0.0/16)
```

192.168.30.0/24 と .1 はSecureNATの初期値のまま。

## 手順

### ビルド・起動

```
$ sudo apt -y install cmake gcc g++ make pkgconf libncurses5-dev \
    libssl-dev libsodium-dev libreadline-dev zlib1g-dev
$ git clone https://github.com/SoftEtherVPN/SoftEtherVPN.git
$ cd SoftEtherVPN
$ git submodule update --init --recursive
$ ./configure
$ make -C build
$ sudo make -C build install
$ sudo systemctl enable --now softether-vpnserver
```

- `pkgconf` が無いと `configure` が `Could NOT find PkgConfig` で止まる
- `make install` はsystemdのユニットを置くだけで、有効化はしない

### SecureNAT と WireGuard

管理ポートは外に開けず、`localhost:5555` から入る。

```
$ sudo vpncmd localhost:5555 /SERVER
VPN Server> ServerPasswordSet
VPN Server> PortsUDPGet
VPN Server> PortsUDPSet 1194,51820
VPN Server> ProtoOptionsSet WireGuard /NAME:Enabled /VALUE:true
VPN Server> ProtoOptionsGet WireGuard
VPN Server> Hub DEFAULT
VPN Server/DEFAULT> SecureNatEnable
VPN Server/DEFAULT> SetStaticNetwork /GATEWAY:192.168.30.1 /SUBNET:255.255.255.0
```

- `PortsUDPSet` は上書きなので、`PortsUDPGet` で見た既存値に足して指定する
- `ProtoOptionsGet` の `PrivateKey` と `PresharedKey` を控える
- `SetStaticNetwork` のGWは、仮想HUB上に実在するIPにする（今回はSecureNATの仮想ホスト）

サーバ公開鍵は `PrivateKey` から自分で計算する。

```
$ sudo vpncmd /TOOLS
VPN Tools> GetPublicX25519 <サーバのPrivateKey>
```

### ユーザ・鍵の登録

クライアントで作った鍵ペアの公開鍵だけを受け取り、ユーザに紐づける。

```
VPN Server/DEFAULT> UserCreate test01 /GROUP:none /REALNAME:none /NOTE:none
VPN Server/DEFAULT> UserPasswordSet test01
VPN Server/DEFAULT> WgkAdd <クライアント公開鍵> /HUB:DEFAULT /USER:test01
VPN Server/DEFAULT> WgkEnum
```

パスワードはWireGuardでは使わないが、同じユーザで他プロトコルから入られないようランダム値にしておく。

### クライアント

```
[Interface]
PrivateKey = <クライアント秘密鍵>
Address = 192.168.30.201/24

[Peer]
PublicKey = <GetPublicX25519の出力>
PresharedKey = <ProtoOptionsGetのPresharedKey>
Endpoint = vpn-test01.akirakko.com:51820
AllowedIPs = 192.168.30.0/24, 10.10.0.0/16, 10.20.0.0/16
PersistentKeepalive = 25
```

- `Address` は手で決める。SecureNATのDHCPはWireGuardクライアントには配られないので、DHCP範囲（初期値 .10〜.200）の外から取った
- 経路も配られないので、トンネルに入れたい宛先はすべて `AllowedIPs` に書く

### FW

```
$ sudo ufw allow 51820/udp
```

最初 `/udp` を付け忘れてTCPも開けていた。

## 本家WireGuardとの違い

| 項目 | 本家WireGuard | SoftEther |
|---|---|---|
| PSK | ピアごとに設定できる | サーバ全体で1つ。全員が知る秘密になる |
| ピアのIP制限 | サーバ側 `AllowedIPs` で縛れる | 縛れない（`WgkAdd` は鍵・HUB・ユーザのみ）。重複しうる |
| 拠点間（背後のサブネット） | `AllowedIPs` で可 | 不可。1セッション=1IP、L3のみ |
| 接続の向き | どちらからでも | 受ける側のみ。SoftEtherからWireGuardで出られない |
| アクセス制御 | 自前でnftables等 | 仮想HUBのアクセスリスト・ユーザポリシーがそのまま効く |

- PSKを知っていても、`WgkAdd` された鍵が無ければ入れない
- サーバの `PrivateKey` が変わると全クライアントの設定やり直しになる。SoftEtherは設定を遅延書き込みするので、VMを落とす前に `systemctl stop softether-vpnserver` しておく（1敗

***

今回はここまで。利用者が増えるなら、SecureNATをやめてtap＋Linuxルーティングにしたい。

## 参考文献
- https://github.com/SoftEtherVPN/SoftEtherVPN
- https://github.com/SoftEtherVPN/SoftEtherVPN/pull/1200
- https://github.com/SoftEtherVPN/SoftEtherVPN/discussions/1366
- https://blog.vmeta.jp/article/20210327/
- https://obfusgated.com/blog/guide-to-configuring-wireguard-on-a-softether-vpn-server
