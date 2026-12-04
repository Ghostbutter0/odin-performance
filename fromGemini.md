# Project Review & Recommendations — Asgard Performance Tuning

## Executive Summary
The project is exceptionally well-structured, with a clear evidence-driven methodology. The use of a "baseline -> change -> measure" loop is the gold standard for performance tuning. The hardware (Ryzen 7 9800X3D + RX 9070 XT) represents a high-end, cutting-edge platform where driver maturity and cache sensitivity are the primary levers.

---

## 1. Hardware-Specific Observations

### CPU: Ryzen 7 9800X3D (Zen 5 + 3D V-Cache)
- **Cache Sensitivity:** Most tuning gains on X3D chips come from reducing memory latency and background jitter to keep the 96MB L3 cache fed. The focus on FCLK (Gear 1) and memory sub-timings is correct.
- **PBO & Curve Optimizer:** Zen 5 X3D is more thermally constrained than non-X3D parts. While "manual OC is not recommended," a **Negative Curve Optimizer offset** is often the single biggest win, as it lowers the voltage floor and allows the boost algorithm to stay at max frequency longer within the same thermal/power envelope.
- **CPPC Preferred Cores:** Ensure `amd_pstate` is correctly reporting "preferred cores" to the BORE scheduler.

### GPU: Radeon RX 9070 XT (RDNA4)
- **Driver Maturity:** Being on `mesa-git` is essential. I recommend adding a task in Phase 0 to record the exact git hash of Mesa and the LLVM version, as RDNA4 performance can fluctuate significantly between weekly builds.
- **SMU Workaround:** The `amdgpu.gfxoff=0` workaround is noted. This likely impacts idle power consumption but is necessary for stability. Once stable firmware is released, reverting this should be a high-priority "un-tuning" task to check for latency improvements.

---

## 2. Methodology & Tooling Recommendations

### Benchmarking (The 1% Lows)
- **Frame Time Consistency:** You've correctly identified 1% and 0.1% lows as primary metrics. For Bethesda titles (Fallout 4, etc.), these are often ruined by "cell loading" stutters. 
- **Recommendation:** In Phase 0, define a "clean" benchmark run (no cell transitions) and a "dirty" benchmark run (sprinting through a city) to distinguish between engine-level asset streaming bottlenecks and pure rendering performance.
- **MangoHud Toggle:** Use MangoHud's `toggle_logging` hotkey rather than logging the entire session to ensure the CSV only contains the actual benchmarked gameplay.

### `phoronix-test-suite` (PTS) Selection
- **Recommended Tests:**
  - `pts/ramspeed` or `pts/stream`: To verify the Gear 1 / FCLK impact.
  - `pts/fio`: To measure the impact of `kyber` and `readahead` tuning.
  - `pts/glmark2` or `pts/unigine-super`: For raw GPU throughput.
  - `pts/ctx-clock`: To measure context switch latency (highly relevant for `mitigations=off`).

---

## 3. Specific Tuning Axis Feedback

### Axis 7: `mitigations=off`
- **Warning:** This is a significant security trade-off. Since this is a "gaming / modding PC" with a local AI container (potentially running untrusted models), ensure the trade-off is documented. The performance gain on Zen 5 is likely smaller than on older architectures, but still measurable in syscall-heavy Proton games.

### Axis 10: CPU Isolation (`isolcpus`)
- **Warning:** `isolcpus` is a heavy hammer. It removes cores from the global scheduler, meaning they will sit idle if the game doesn't explicitly affinity-pin to them. 
- **Alternative:** Use `cpuset` cgroups (via `gameperf`) to move background tasks away from cores 0-5, rather than hard-isolating them at boot. This provides the same benefit without the inflexibility of boot-time isolation.

### Axis 15: THP `always` → `madvise`
- **Strong Support:** This is likely your easiest "free win." `always` causes the kernel to aggressively try to collapse pages, which triggers the synchronous "compaction" pauses that cause stutters.

### Axis 32: PipeWire Quantum Size
- **Recommendation:** This is often overlooked but critical for 0.1% lows. If the audio buffer underruns because the CPU is busy with a heavy frame, it can stall the render thread. Setting a fixed quantum (e.g., 1024/48000) via `PIPEWIRE_LATENCY` for games is a safe Phase 1 change.

---

## 4. Phase 0 "Foundation" Gaps
- **Dmesg Baseline:** Add a task to capture `dmesg --level=err,warn` to ensure you aren't already fighting PCIe bus errors or SMU warnings before you start tuning.
- **Mesa Git Hash:** Record the specific Mesa/LLVM version in the Phase 0 snapshot.
- **Memory Latency:** Use a tool like `mlc` (Intel Memory Latency Checker, works on AMD) to get a nanosecond-latency baseline. Bandwidth (PTS) is less important for gaming than latency.

---

## 5. Strategic Advice: "The Ghost in the Machine"
CachyOS is already very "opinionated" with its BORE scheduler and kernel patches. 
- **Recommendation:** Always check if a tuning change is already being applied by `cachyos-settings` or the `cachyos-kernel-manager`. Avoid "fighting" the distro-level tunables. Your goal should be to specialize the system for *this* specific hardware combo, rather than general Linux optimization.

---
*End of Review*
