# Phase 0 — Complete Results Summary
Completed: 2026-05-31
System: Asgard — CachyOS, Ryzen 7 9800X3D, RX 9070 XT
Runtime: proton-cachyos 11.0.20260506-2, Steam Linux Runtime

---

## CP2077 Frame Times (1440p High, FSR3 Native AA, RT off)
Route: H10 Atrium → Kabuki market north ~90s → return
Statistics: 95% CI using t-distribution (df=2, t=4.303 for n=3 representative runs)

| Metric | Base (runs 3–5) | 95% CI | Tuning (runs 1–3) | 95% CI | Delta | Significant? |
|---|---|---|---|---|---|---|
| Avg FPS | 125.3 | ±8.0 | 125.4 | ±1.0 | +0.1 | No — CI overlap |
| 1% low | 104.0 | ±7.2 | 104.9 | ±2.8 | +0.9 | No — CI overlap |
| 0.1% low | 74.0 | ±21.7 | 92.7 | ±8.2 | +18.7 | No — CI overlap |
| GPU util | ~98% | — | ~97% | — | — | — |
| VRAM | n/a* | — | 7.8 GB | — | — | — |
| GPU clock | ~2800 MHz | — | ~2800 MHz | — | — | — |
| GPU temp | ~50°C edge | — | ~48°C edge | — | — | — |

*VRAM not captured in base bench CSV (MangoHud bug, fixed with gpu_list=0 for tuning runs)

**Statistical note:** No delta is statistically significant. The base bench 0.1% low has
±21.7 FPS margin of error because runs 3–5 had high variance (67, 84, 71 FPS). The
apparent +18.7 improvement in tuning is explained by shader cache warmup — base runs 1–2
(discarded as warmup) confirm this pattern.

**Methodology fix for Phase 1+:** Do one unlogged warmup route before the 5 benchmark
runs. This eliminates shader cache warmup from the data and will tighten 0.1% low variance
significantly, reducing margins of error and improving statistical power.

---

## Synthetic Benchmarks

| Test | Base | Tuning | Delta | Notes |
|---|---|---|---|---|
| STREAM Triad | 50,888 MB/s | 50,907 MB/s | +0.04% | Noise |
| ctx-clock | 188 clocks | 188 clocks | 0% | No change |
| fio (random read 4K) | 1,002 MB/s | 946 MB/s | -5.6% | Tuning contaminated |
| glmark2 | 23,689 | 23,526 | -0.7% | Noise |

---

## bpftune Contribution

bpftune made **one change** during the entire gaming session:
- `net.ipv4.tcp_rmem` max: 32MB → 40MB (TCP receive buffer, Steam/GOG network)

No memory, CPU, scheduler, or VM tuning was performed. bpftune is a non-factor
for gaming workloads. Its tuning bench value is primarily as a baseline comparison
control — confirming it does not harm gaming performance.

---

## Key Findings

1. **System is GPU-bound at 1440p High** — 97–98% GPU utilization throughout.
   All Phase 1 GPU-side changes will register directly in frame times.

2. **VRAM usage: 7.8 GB** at 1440p High (RX 9070 XT has 15.9 GB — 49% used).
   Substantial headroom; VRAM pressure is not a factor at this preset.

3. **Shader cache warmup penalty** is real — runs 1–2 of base bench show clearly
   degraded 0.1% lows. Tuning bench and all future phases benefit from warm cache.

4. **ctx-clock at 188** is the mitigation-on baseline. Phase 1 mitigations=off
   should drop this to ~120–150 and tighten 1% lows in thread-heavy scenes.

5. **STREAM at 50 GB/s** (53% of theoretical DDR5-6000 peak) is worth investigating.
   FCLK/Gear Mode not verified in software — check BIOS before Phase 1.

6. **fio at 1,002 MB/s / 256K IOPS** is not a gaming bottleneck. NVMe headroom
   is substantial; storage tuning (Phase 1 Btrfs options) is a minor target.

---

## Phase 1 Targets (priority order)

1. RADV_PERFTEST flags for RDNA4 (highest upside, unknown ceiling)
2. THP madvise (targets 0.1% lows — removes page fault pressure)
3. mitigations=off (ctx-clock reduction, 1% low improvement)
4. VKD3D-Proton / DXVK state cache tuning
5. GPU undervolting (thermal headroom, not direct FPS)
6. Btrfs mount options + readahead (minor storage improvement)
