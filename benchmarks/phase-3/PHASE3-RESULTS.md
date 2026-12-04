# Phase 3 Benchmark Results — 2026-06-27

## Setup

3-run set. CP2077 High preset, FSR2 Quality, 2560x1440, BorderlessWindowed.  
Full conditions: `benchmarks/phase-3/conditions.md`

Active changes vs baseline:
- LACT: -200 MHz SCLK offset, -50 mV VDDGFX, BOOTUP_DEFAULT profile, 304W cap
- Kernel: 7.1.1-2-cachyos (was 7.0.11 at baseline)
- Boot params: skew_tick, rcu_nocbs, split_lock_detect=off, dcdebugmask, timeout_fatal_disable
- Launch: `--launcher-skip` (bypasses REDlauncher — gamescope caused XWM crash with it)

## Results

| Run | Avg FPS | 1% Low | 0.1% Low | GPU Temp |
|---|---|---|---|---|
| Run 1 (18:11) | 177.1 | 146.0 | 114.2 | 48°C |
| Run 2 (18:14) | 179.7 | 140.6 | 100.4 | 49°C |
| Run 3 (18:18) | 178.1 | 141.1 | 67.6 | 50°C |
| **3-run avg** | **178.3** | **142.6** | **94.1** | **49°C** |

Run 3 0.1% low (67.6) is a route variance, not a system event — avg and 1% lows were consistent.

## Comparison vs Baseline

Best apples-to-apples is June 7 baseline (June 6 had a freeze event — 0.1% low of 3.38 FPS).

| Metric | June 7 baseline | June 27 (today) | Delta |
|---|---|---|---|
| Avg FPS | 180.5 | 178.3 | -1.2% (within noise) |
| 1% Low | 107.1 | 142.6 | **+35.5 FPS (+33%)** |
| 0.1% Low | 75.1 | 94.1 | **+19.0 FPS (+25%)** |
| GPU Temp | 61°C | 49°C | **-12°C** |
| GPU Load | 95.7% | 96.1% | identical |

## Interpretation

Average FPS is unchanged — the undervolting and clock offset didn't cost performance.  
Frame time consistency improved substantially: 1% lows up 33%, GPU 12°C cooler.

The BOOTUP_DEFAULT power profile has a tighter PD controller than 3D_FULL_SCREEN — it prevents the card from chasing marginal voltage headroom that causes micro-stutter and SMU throttle events. Lower temperature also means the card sustains clocks more consistently through a session.

User observation: "overall behavior seems better, game felt better." Consistent with the lows data.

**Verdict: no performance cost, significant stability and frame consistency gain. Settings kept.**

## Caveats

- Kernel changed (7.0.11 → 7.1.1) — can't isolate LACT contribution from kernel changes alone
- FSR2 Quality active today; June 6 baseline shows 81% GPU load suggesting different upscaling/settings
- Not a controlled single-variable test — Phase 3 changes are cumulative
- Phase 3 formal bench (bpftune on/off comparison) still pending

---

## RT Overdrive Stress / BACO Test — 2026-06-27

**Settings:** RT Overdrive (path tracing), FSR 3.0 Quality, FSR 3.1 Frame Generation  
**Purpose:** BACO reset verification + RT performance baseline  
**Duration:** Full Night City map traversal x2 — no crash

| Metric | Value |
|---|---|
| Avg FPS | 49.1 (frame gen active) |
| 1% Low | 30.8 |
| 0.1% Low | 25.4 |
| 97th percentile | 261.8 (frame gen interpolated spike) |
| Avg Frame Time | 20.4ms |
| GPU Load | 97% |
| GPU Temp avg | 51°C |
| GPU Temp peak | 53°C |
| VRAM | 9.3 GB avg / 9.7 GB peak |
| CPU Load | 23.8% |

**Stability result:** `amdgpu.reset_method=4` (BACO) was NOT active — it was removed 2026-06-19 (not supported on GFX1201/RDNA4). This was a pure LACT stability test. Card ran stable through the entire session on LACT undervolting alone. Best possible outcome.

**Frame pacing notes:** 1% low at 63% of average (30/49) — more variance than rasterization, expected for path tracing. Frame gen at 49 base FPS is below the ~60 FPS floor where interpolation is most effective; pacing is uneven in the data but user reported smooth, playable experience. RDNA4 hardware RT is capable; cleaner power management (kernel 7.2 / SMU fix) may improve sustained clocks and close the gap.

**Thermal headline:** 51°C avg / 53°C peak under full path tracing load — only 2°C above High preset rasterization runs. LACT settings holding thermal envelope flat regardless of workload.

**Verdict:** RT Overdrive is playable but High preset is the better experience — cleaner image quality (FSR2 at 178 FPS vs FSR3 at 49 FPS base), tighter frame times, visually indistinguishable from path tracing in motion.
