# odin-performance

**Author:** AngryBeard

## Purpose

Systematic performance tuning project for the Odin host (AMD Ryzen 9800X3D, RX 9070 XT, CachyOS Linux). Evidence-backed changes only — establish a baseline, change one axis at a time, measure the delta, keep what helps. No cargo-culting settings from guides written for different hardware.

## How It Works

Work is organized into phases, each with a defined goal, a set of changes, and a benchmark verification step. Results are logged in `phases/` with before/after comparisons so every change has a documented reason to be kept or reverted.

**Workflow for each change:**

1. Record current benchmark baseline
2. Apply one change
3. Re-benchmark
4. Compare delta — keep if it helps, revert if it doesn't or is within noise
5. Document result in the phase log

**Benchmarks used** depend on what's being tuned: `lmbench` for system call and memory latency, frame time captures for gaming workloads, `ollama` inference throughput for AI workloads.

**Runtime optimizations** (per gaming session) are handled by the skadi script, not tracked here. This repo tracks persistent system-level tuning: kernel parameters, CPU/GPU driver settings, scheduler configuration, and build-time decisions (see ymir).

## Lessons Learned

- **Changing multiple variables at once makes it impossible to attribute results.** Every guide that says "apply all of these settings" is useless for understanding what actually helped. One change, one benchmark, one decision.
- **Gaming guide settings are frequently cargo-culted from old hardware.** Settings that mattered on spinning rust, DDR3, or pre-Zen CPUs often do nothing or actively hurt performance on modern hardware. Verify everything on this specific machine before keeping it.
- **CPU scheduling changes show up in 1% lows, not averages.** BORE and sched-ext improvements are most visible in frame time consistency — the average frame time barely moves, but the worst frames get significantly better.
- **Some settings interact in non-obvious ways.** C-state changes affect memory latency. LTO affects code layout which affects instruction cache behavior. Measure after each change, not just after a batch.
- **A recovery mechanism can share the failure mode it's supposed to recover from.** `amdgpu.reset_method=4` (BACO reset) looked like a plausible fix for the RX 9070 XT ring-timeout hangs — it's a reset path the driver supports. But BACO reset goes through `smu_baco_set_state`, the same SMU message channel that's broken by the driver/firmware interface mismatch (0x2e vs 0x33) causing the hang in the first place. Forcing it made crash recovery worse than the default `auto` (-1), which falls back to mode1/mode2 instead. Before trusting a fix to recover from a failure, check whether it depends on the same subsystem that's failing.

## About the Name

This project is scoped to the Odin host. The name reflects that directly rather than reaching for a Norse metaphor that would obscure what the repo is.
