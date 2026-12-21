---
title: "A Two-Tier KV Cache on the DGX Station GB300: Offloading GLM-5.3-Flash to Grace LPDDR under vLLM"
date: 2026-11-30
draft: false
inLanguage: "en"
tags: ["GB300", "DGX Station", "Grace Blackwell", "vLLM", "LLM inference", "KV cache", "NVFP4"]
summary: "We serve GLM-5.3-Flash (NVFP4) on one DGX Station GB300 for a long-context workload (configured max context 1,048,576 tokens; realized prompts stay under 500k) and use its Grace LPDDR5X as a second KV-cache tier under vLLM. This covers the configuration, the device-ordering and allocator gotchas, the NUMA/CDMM situation on an R580 driver, and what the vLLM counters attribute to the offload tier."
images: ["https://blog.akirakko.com/post/gb300-vllm-memory-hybrid/gb300-memory-hybrid.png"]
---

The DGX Station GB300 pairs a Blackwell GB300 GPU with a Grace CPU and exposes HBM3e and LPDDR5X as one coherent address space. For long-context LLM serving the second pool is useful: the KV cache for a long context does not have to live entirely in HBM. This is a write-up of running GLM-5.3-Flash (NVFP4) on one such station under vLLM with the Grace LPDDR as a second KV-cache tier — the configuration, the parts that are easy to get wrong, and what the telemetry does and does not support. Unless marked as platform specs, the numbers are measured from the running system at a single snapshot, 2026-11-30 04:56 UTC, over a ~2.9-day serving window.

## The platform

Per NVIDIA's [DGX Station development guide](https://docs.nvidia.com/dgx/dgx-station-development-guide/latest/overview.html) and [datasheet](https://www.nvidia.com/content/dam/en-zz/Solutions/products/workstations/dgx-station/workstation-datasheet-dgx-station-nvidia-us-5543600-web.pdf):

| Tier | Figure |
| --- | --- |
| GPU HBM3e | up to 252 GB, 7.1 TB/s |
| Grace LPDDR5X | up to 496 GB, 396 GB/s |
| Coherent total | 748 GB, single address space |
| NVLink-C2C | 900 GB/s aggregate bidirectional (≈450 GB/s per direction) |

On this driver (NUMA mode; see CDMM below), the GPU and CPU memory are separate NUMA nodes in one coherent address space. On this unit, `nvidia-smi` enumerates two GPUs:

```
$ nvidia-smi --query-gpu=index,name,memory.total,pci.bus_id --format=csv
index, name, memory.total [MiB], pci.bus_id
0, NVIDIA RTX PRO 2000 Blackwell, 16311 MiB, 00000004:01:00.0
1, NVIDIA GB300, 256703 MiB, 00000009:06:00.0
```

The RTX PRO 2000 is the station's secondary display-class GPU. (The GB300 reports 256,703 MiB ≈ 250.7 GiB. NVIDIA's 252 GB is seven 36 GB HBM3e stacks, effectively binary gigabytes; the small gap is reserved memory.) Note that `nvidia-smi` index order is PCI order and is not necessarily CUDA's device order, which matters below.

## The workload

The service runs [GLM-5.3-Flash](https://recipes.vllm.ai/zai-org/GLM-5.3-Flash), a 320B-parameter, 18B-active MoE. Per the vLLM recipe and the model's `config.json`, it is a 45-layer `glm5_next` model: the first three decoder layers use dense FFNs, the remaining 42 route each token through 8 of 288 experts plus one shared expert (`n_shared_experts: 1`), and the attention stack is 34 KDA linear-attention layers plus 11 NoPE sparse (KPool-DSA / MLA) layers. Relevant here, that hybrid attention keeps a paged KV pool **and** a separate KDA state pool, so per-token memory is not a single uniform KV size. The weights are a local copy of `RedHatAI/GLM-5.3-Flash-NVFP4` (~185 GB, NVFP4 / `compressed-tensors`), confirmed by matching the first shard's SHA-256 against the repository's LFS object.

vLLM `0.29.1rc1.dev409+g133b71e0b`, Python 3.12.14, driver `580.178.04`. It runs as a systemd user service, not in a container. The settings that matter:

| Setting | Value |
| --- | --- |
| `--tensor-parallel-size` | 1 |
| `--max-model-len` | 1048576 |
| `--gpu-memory-utilization` | 0.95 |
| `--kv-cache-dtype` | fp8 |
| `--max-num-seqs` | 7 |
| `--max-num-batched-tokens` | 8192 |
| `--kv-offloading-size` | 96 (GiB), native backend |
| `--enable-cumem-allocator` | on |
| `--enable-prefix-caching` | on |
| speculative decoding | MTP, 1 draft token |

vLLM reports `kv_cache_size_tokens` ≈ 5.75M and `kv_cache_max_concurrency` ≈ 5.5 for this configuration.[^blocks] `max-num-seqs` is 7 and MTP is 1 draft token; the GLM-5.3-Flash recipe's 4×H200 offload example uses `max-num-seqs 16`, and its larger multi-GPU examples use deeper MTP, but this is a single GPU carrying the full model.

[^blocks]: vLLM also reports 729 GPU blocks at block size 8576, which would be ~6.25M tokens; the smaller `kv_cache_size_tokens` reflects blocks reserved for the model's separate KDA state pool.

{{< figure src="gb300-memory-hybrid.png" alt="DGX Station GB300 two-tier KV cache: HBM3e on-GPU prefix cache plus a Grace LPDDR5X KV-offload tier, with measured prompt-token sourcing" caption="The two tiers and the offload path. Capacities and link bandwidths are NVIDIA platform specs; token splits, offload volumes, and effective rates are measured from vLLM /metrics at the snapshot." >}}

## Device ordering: the GB300 is pinned by UUID

With TP=1 vLLM uses one CUDA device. `nvidia-smi` lists the RTX PRO 2000 as GPU 0 and the GB300 as GPU 1, but `nvidia-smi` ordering is not CUDA's, so which device vLLM selects by default is not something to read off that table. The launcher removes the ambiguity by pinning the GB300 explicitly, which the running process confirms:

```
CUDA_DEVICE_ORDER=PCI_BUS_ID
CUDA_VISIBLE_DEVICES=GPU-<gb300-uuid>
```

A comment in our launcher records why the pin is there: unpinned, vLLM landed on the RTX PRO's SM120 MLA path and asserted in `fp8_ds_mla`. We have not re-tested the unpinned case for this write-up. A systemd user service also does not inherit a login shell's device-order environment, so the launcher sets `CUDA_DEVICE_ORDER`/`CUDA_VISIBLE_DEVICES` itself. Pinning by UUID is order-independent, which is the reliable form.

## The NUMA question, and CDMM

On hardware-coherent platforms there is a known failure mode for long-context vLLM: host file I/O fills the page cache, pages can land in the GPU HBM NUMA node, `nvidia-smi`/`cudaMemGetInfo` count them as GPU memory in use, and a large KV allocation then fails. NVIDIA's fix is Coherent Driver-based Memory Management (CDMM), which stops exposing GPU memory to the OS as a NUMA node and lets the driver manage it:

```bash
# /etc/modprobe.d/<file>.conf — then rebuild initramfs and reboot
options nvidia NVreg_CoherentGPUMemoryMode=driver
grep Coherent /proc/driver/nvidia/params   # driver = CDMM, numa = NUMA mode
```

CDMM is the default on newer drivers: NVIDIA's [DGX Station guide](https://docs.nvidia.com/dgx/dgx-station-development-guide/latest/coherency.html) says GB300 runs CDMM by default on R610+, and the [R615 release notes](https://docs.nvidia.com/datacenter/tesla/pdf/NVIDIA_Data_Center_GPU_Driver_Release_Notes_615_v2.0.pdf) (615.71.10) make it the default on hardware-coherent platforms, with NUMA mode still supported. The behavioral details are in NVIDIA's [memory-management note](https://developer.nvidia.com/blog/understanding-memory-management-on-hardware-coherent-platforms/) and its October 2025 CDMM white paper; it is a node-wide module parameter that takes effect after a driver reload or reboot, so it is chosen before an upgrade.

On this box the setting reads empty:

```
CoherentGPUMemoryMode: ""     # NUMA mode, not CDMM
```

This station is on the R580 driver (`580.178.04`), which predates the R610 default, so it runs in NUMA mode and `numactl -H` still shows the HBM as a ~250 GiB node. We have not updated the driver or taken the reboot, so this is a driver-version state, not a tuning choice.

What makes it safe today is that there is no page cache on the HBM node. `numastat -m` at the snapshot:

```
                  Node 0 (Grace)   Node 1 (HBM)
MemTotal              506,374 MB     255,488 MB
FilePages             358,951 MB           0 MB
  of which Shmem       99,766 MB           0 MB
```

The HBM node holds no file pages. On Grace, `FilePages` includes `Shmem`, and ~100 GB of that is the offload tier's `/dev/shm` region, so the genuine file-backed page cache is ~259 GB — all on Grace, none on HBM. The prospective risk is a vLLM service restart at `--gpu-memory-utilization 0.95` while the host is under heavy file I/O: a full reboot clears the page cache, so it is the restart-without-reboot case that could reproduce the trap. CDMM is the correct fix, and it is simply not active on this driver.

### A note on the memory bind

The launcher uses `numactl --cpunodebind=0`, which binds CPUs, not memory, and the HBM node has no CPUs. In practice `numastat -p` shows the process's host memory on node 0 (Grace), because local allocation lands there, but that is incidental rather than an explicit bind. `--cpuset-mems` is a Docker flag, not a vLLM one, and `numactl --membind=0` triggers `CUDA init error 802` on this host. A softer `numactl --preferred=0` might bind the offload tier without the hard failure; we have not tested it. For now this is an open item.

## The offload tier: Grace LPDDR as second-level KV

The hybrid itself is vLLM's native KV offloading connector, which uses host memory — here Grace LPDDR — as a second KV tier:

```bash
--kv-offloading-size 96     # GiB of host memory for the KV offload tier
--enable-cumem-allocator
```

`--kv-offloading-size` is experimental, and the offloading flag set and its failure handling have changed across vLLM releases, so pin the version if you reproduce this. Two implementation notes.

The cumem allocator is required here because this launcher sets `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`, and vLLM rejects that combination directly:

```
KV connector OffloadingConnector is incompatible with
PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True unless
enable_cumem_allocator is also enabled. [...] the CUDA VMM allocator
can remap KV cache virtual addresses to different physical pages,
invalidating any pinned/registered KV memory.
```

`--enable-cumem-allocator` routes KV allocations through a pool where expandable segments are disabled, which is why the two coexist. A deployment that does not set `expandable_segments` would not need cumem for this reason.

The first offload attempt also failed on `KV_OFFLOADING_SIZE: unbound variable` under `set -u` — a launcher bug that looked identical to a connector failure in the logs, which is the only reason it is worth mentioning.

## Batched tokens and interactive latency

Lowering `--max-num-batched-tokens` from 32768 to 8192 (the value in the GLM-5.3-Flash recipe's 4×H200 offload example) had the most visible effect on interactive requests: smaller batches reduced scheduler head-of-line blocking and brought short requests down to a few seconds TTFT. We do not have a clean controlled comparison — the before and after windows differ in load — so this is an observation rather than a measured speedup. It also has a cost: at 8192, a mean 66.9k-token prompt is split into nine or more prefill chunks, which lengthens first-token latency for the long-prompt tail.

## What the counters attribute to the offload tier

vLLM exposes prompt-token sourcing directly as `vllm:prompt_tokens_by_source_total`. At the snapshot, over 2.843 B prompt tokens across 42,510 requests (none finished in error or abort; no HTTP 5xx):

| Source (`prompt_tokens_by_source`) | Tokens | Share |
| --- | --- | --- |
| `local_compute` | 1.636 B | 57.5% |
| `local_cache_hit` (on-GPU / HBM prefix cache) | 946.1 M | 33.3% |
| `external_kv_transfer` (Grace offload tier) | 260.9 M | 9.2% |

The ~33% figure is the on-GPU (HBM) prefix cache. The Grace offload tier sits behind it and supplied 260.9 M tokens — 9.2% of all prompt tokens, and about a fifth (21.6%) of all cache hits — that would otherwise have been recomputed.

Offload traffic at the same snapshot, from `kv_offload_total_bytes_total` and `_time_total`:

| Direction | Volume | Effective rate |
| --- | --- | --- |
| HBM → LPDDR (offload) | 10.15 TB | ~261 GB/s |
| LPDDR → HBM (restore) | 4.66 TB | ~351 GB/s |

The restore rate (~351 GB/s) is about 89% of the LPDDR5X 396 GB/s figure and below the ~450 GB/s per-direction C2C figure, which suggests LPDDR bandwidth rather than the link is the nearer limit — though we have not profiled it, and a rate computed as bytes over cumulative transfer time is hard to interpret if transfers overlap. The transfers are asynchronous copies, but we have measured neither their CPU/GPU overhead nor a TTFT/TPOT delta with the tier on versus off, so we are not claiming the tier is free. The byte totals are also asymmetric: the offload side is ~6.2 KB per computed prompt token (10.15 TB / 1.636 B), in range for the 11 sparse-MLA layers' fp8 KV, while the restore side is ~18 KB per externally served token (4.66 TB / 260.9 M). We have not pinned down the cause of the ~3× gap. Candidates include restores moving whole blocks (block size 8576) when only part of a block counts as a hit, and the model's KDA state pool, but we have not verified either.

Why does a tier see hits when instantaneous `kv_cache_usage` is in the single digits (8.4% at this snapshot)? Because the usage gauge counts referenced blocks, not cached-but-idle ones. With ~1.636 B newly computed tokens against a ~5.75M-token pool, the on-GPU prefix cache turned over on the order of 280 times across the window. That churn is what produces hits in the offload tier: prefixes evicted from HBM are still available in Grace.

On preemptions: the counter is 0 for the window, but with `max-num-seqs` at 7, running requests never came close to filling HBM, so zero preemptions is evidence that this workload is not memory-bound rather than evidence the offload tier prevented them.

## On the "1M context" framing

The server is configured for `max-model-len 1048576`, but realized prompts are shorter. From the prompt-length histogram: about 79% of requests are under 100k tokens, the longest fall in the 200k–500k bucket, none exceeded 500k, and the mean is 66.9k. This is a long-context agent/retrieval workload rather than a 1M-token one; the 1M setting is headroom.

## Final words

The two-tier KV cache works and has been stable over this ~2.9-day window, and the Grace offload tier carries a measured 9.2% of prompt tokens on this traffic. Two operational changes mattered more visibly than the tier itself: the device pin, which our launcher notes was needed to avoid an assert on the RTX PRO's MLA path (not re-tested here), and the smaller batched-token budget, whose effect on interactive latency we observed but did not isolate. CDMM, the proper fix for the NUMA page-cache trap, is not active because this unit is on an R580 driver; that is the first thing we would change.

Two measurements are next. First, a tier-on versus tier-off comparison of TTFT and TPOT under matched load, which is the only way to turn "carries 9.2% of tokens" into a latency or throughput number. Second, re-running these numbers after moving to an R610+ driver with CDMM as the default, to see whether the NUMA-mode notes above still hold. We are leaving the offload tier on meanwhile, since its overhead appears small and it does real work — a judgment, pending that benchmark.

### Reproducibility

- DGX Station GB300 (GB300 GPU + RTX PRO 2000 16 GB secondary); driver 580.178.04.
- `CoherentGPUMemoryMode` empty (NUMA mode, CDMM off) on this driver.
- vLLM 0.29.1rc1.dev409+g133b71e0b, Python 3.12.14, systemd user service (no container).
- GLM-5.3-Flash, local NVFP4 (`compressed-tensors`) checkpoint; served name `glm-5.3-flash-nvfp4`.
- Settings of note: `max-num-seqs 7`, MTP 1 draft token, `--kv-offloading-size 96` (of 496 GB Grace); GB300 pinned by UUID.
- Window: one serving process, ~2.9 days; snapshot 2026-11-30 04:56 UTC.
- Metrics: `prompt_tokens_by_source_total` (`local_compute` / `local_cache_hit` / `external_kv_transfer`), `prefix_cache_hits/queries_total`, `external_prefix_cache_hits/queries_total`, `kv_offload_total_bytes_total`/`_time_total`, `request_prompt_tokens_bucket`, `numastat -m`.

*Measured figures are from the live system and vary with workload and time; capacities and link bandwidths are NVIDIA platform specifications.*
