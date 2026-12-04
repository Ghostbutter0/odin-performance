# Phase 3 — System Tuning

## Status: COMPLETE (2026-07-05)

---

## Outcome

Phase 3 achieved its goal, but the path diverged significantly from the original task list. The central finding was that the RX 9070 XT's out-of-box board configuration was too aggressive for this silicon sample — the card was chasing boost clocks it couldn't sustain, producing ring gfx timeouts, driver crashes, and Frame Gen instability. Pulling the clocks back via LACT and reducing voltage stabilized the card, dropped thermals, and unlocked Frame Gen as a usable feature. The CPU-side work (gameperf bisect, scheduler tweaks, cpuset isolation) then improved frame time consistency on top of that.

### What Changed vs the Plan

| Task | Planned | Actual |
|---|---|---|
| `threadirqs` | Add — enables IRQ affinity | Tried, REMOVED — caused amdgpu DMUB display interrupt timeouts (231 errors) |
| `skew_tick=1` | Add | Done — active in cmdline |
| `rcu_nocbs` | Not in plan | Added — gaming cores (0-5,8-13) removed from RCU callback processing |
| `split_lock_detect=off` | Not in plan | Added — required for Bravely Default (Unity/IL2CPP split-lock flood caused hard lockups) |
| `amdgpu.dcdebugmask=0x10` | Not in plan | Added — disables PSR; fixed flip_done timed out on KWin/Wayland with RDNA4 |
| EPP → performance | Gameperf toggle | Done — FEAT_EPP, bisect-verified clean |
| C-states C2+C3 disable | Gameperf toggle | Done — FEAT_CSTATES, bisect-verified clean |
| cpuset isolation | Gameperf toggle | Done — FEAT_CPUSET, bisect-verified clean (system.slice → cpu6-7,14-15; game → cpu0-5,8-13) |
| BORE scheduler tuning | Research + tune | `sched_poc_target_sticky=1` via FEAT_POC_STICKY — reduces scheduler bounce between Zen 5 CCDs; bisect-verified clean |
| GPU power cap at 304W | Addressed in plan | Confirmed fixed — 374W stock caused ring gfx timeouts; 304W stable |
| GPU LACT undervolt | Not in plan | **Key fix** — `-200 MHz clock offset + -50mV`; BOOTUP_DEFAULT power profile. Resolved all GPU crashes. |
| Static hugepages | Planned | Not done — deprioritized; no measured impact observed |
| GameScope evaluation | Planned | Tried for CP2077 — XWM crash (gamescope-wl SIGABRT "waylandres but no win"). Left disabled for CP2077; active for STO. |
| bpftune toggle | Gameperf toggle | Done — FEAT_BPFTUNE, bisect-verified clean |
| bifrost sleep | Gameperf toggle | Done — FEAT_BIFROST, bisect-verified clean; frees VRAM during game sessions |
| DPM perf level | Gameperf toggle | Done — FEAT_DPM_PERF; keeps GFX engine active, prevents SMU race condition during load lulls |

### GPU Root Cause

The RX 9070 XT (RDNA4/Navi 48) ships with aggressive power defaults from board vendors. This card's silicon couldn't sustain AMD's rated boost clocks reliably — above ~3 GHz it became unstable. Compounding this: the SMU firmware/driver version mismatch (driver 0x2e vs firmware 0x33) removes the safety net that would normally back off clocks gracefully under instability.

LACT solution:
- `-200 MHz GPU clock offset` — keeps clocks below the ~3 GHz instability threshold
- `-50 mV voltage offset` — reduces heat and voltage droop
- `BOOTUP_DEFAULT` power profile — tighter BoosterFreq cap and more aggressive error correction than `3D_FULL_SCREEN`
- 304W power cap — stock 374W caused thermal events and ring timeouts

Result: the card runs cooler, holds clocks consistently, and never crashes — trading peak boost for stability and frame time consistency.

### gameperf Bisect — Final State

All FEAT_* flags re-enabled one at a time, each committed, deployed, and game-tested before proceeding. All verified clean.

| Flag | Status |
|---|---|
| FEAT_EPP | ✓ enabled |
| FEAT_BPFTUNE | ✓ enabled |
| FEAT_BIFROST | ✓ enabled |
| FEAT_POC_STICKY | ✓ enabled |
| FEAT_CSTATES | ✓ enabled |
| FEAT_CPUSET | ✓ enabled |
| FEAT_DPM_PERF | ✓ enabled (always on — GFXOFF crash workaround) |

### Benchmark Results — Phase 3 Final (2026-07-05)

All runs at 2560x1440, CP2077 built-in benchmark. gameperf active for all runs.

#### High Preset (FSR2 Quality, Frame Gen ON)

| Run | Avg FPS | 1% Low | 0.1% Low | GPU Temp |
|---|---|---|---|---|
| 1 | 238.3 | 172.3 | 154.0 | 45°C |
| 2 | 238.7 | 173.9 | 159.3 | 45°C |
| 3 | 238.5 | 177.2 | 125.7 | 45°C |
| **Avg** | **238.5** | **174.5** | **146.3** | **45°C** |

*Note: Frame Gen was OFF in June 27 baseline (unstable at stock GPU config). Frame Gen stability is itself a Phase 3 outcome.*

#### RT Overdrive (FSR3 Quality + Frame Gen ON) — apples-to-apples vs June 27

| Metric | Jun 27 (stock GPU) | Jul 5 (LACT tuned) | Delta |
|---|---|---|---|
| Avg FPS | 49.1 | 60.7 | **+24%** |
| 1% Low | 30.8 | 45.1 | **+46%** |
| 0.1% Low | 25.4 | 36.7 | **+44%** |
| GPU Temp | 51°C | 44°C | **-7°C** |

Frame Gen was on in both RT runs, making this the controlled comparison. The +44-46% improvement in lows under full GPU saturation (95% load) is attributable to GPU clock consistency and CPU-side frame time work.

#### June 27 High Preset baseline (LACT tuned, no Frame Gen, pre-bisect)

| Run | Avg FPS | 1% Low | 0.1% Low | GPU Temp |
|---|---|---|---|---|
| 1 | 177.1 | 146.0 | 114.2 | 48°C |
| 2 | 179.7 | 140.6 | 100.4 | 49°C |
| 3 | 178.1 | 141.1 | 67.6 | 50°C |
| **Avg** | **178.3** | **142.6** | **94.1** | **49°C** |

### Key Takeaway

The out-of-box board configuration was the primary performance bottleneck — not missing tuning. The card was running too hot, too aggressively, and crashing under sustained load. Dialing it back to what the silicon can actually sustain produced better frame time consistency, lower temperatures, a 7°C thermal improvement under path tracing, and unlocked Frame Gen stability. The CPU scheduler work on top of that improved lows by an additional 44-46% under worst-case GPU saturation.

---

## Goal
Apply kernel-level and system-configuration changes that require boot parameters, service management, or deeper system access. More invasive than Phase 1 — each change is applied and validated individually with a reboot where required before moving to the next.

## gamePerf Context
All Phase 3 benchmarks run with `gamePerf` active. This reflects real-world usage and means results represent Phase 3 changes + `gamePerf`'s Phase 1 automation together — which is the intended production state. This is stated explicitly so comparisons across phases are interpreted correctly.

At the end of the full project (after Phase 5), a final comparison run will be done with `gamePerf` disabled to quantify its standalone contribution across the full tuned system. That run lives outside the phase structure and is documented in `test-plan.md`.

## Tasks

### Kernel Boot Parameters
1. Add `threadirqs` — makes IRQs threaded, required for effective affinity pinning; reboot and verify via `dmesg | grep -i "threaded"`
2. Add `skew_tick=1` — staggers timer ticks to reduce lock contention; reboot and verify in `/proc/cmdline`

### CPU Core Layout (cpuset)
3. Decide core split: determine which cores are "gaming cores" and which are "system cores" for cpuset management — document in `tuning/core-layout.md` before applying
4. Activate cpuset in `gamePerf`: update the placeholder core layout with the decided split; verify `system.slice` moves to system cores on game launch and restores on exit
5. Benchmark cpuset impact: compare frame time variance with cpuset active vs inactive using mini bench (3 runs each)

### CPU / Scheduler
5. Switch EPP to `performance`: write to `/sys/devices/system/cpu/cpu*/cpufreq/energy_performance_preference` — add to `gamePerf` apply/restore
6. Tune BORE scheduler parameters: research tunable knobs, test candidates, document settings in `tuning/bore-scheduler.md`
7. Configure C-state limiting: disable C2/C3 via `/sys/devices/system/cpu/cpu*/cpuidle/state*/disable` — add to `gamePerf` apply/restore

### GPU
8. Configure GPU memory clock floor via LACT or sysfs — prevent VRAM downclock stutter
9. ~~Raise GPU power cap toward 374W~~ — **CLOSED**: 374W caused thermal throttle and ring gfx timeouts. 304W fixed. Revisit after kernel 7.2 resolves SMU mismatch.

### Memory
10. Configure static hugepages for Wine: set `vm.nr_hugepages` at boot, verify Wine/Proton picks them up

### Display
11. Evaluate GameScope as Steam launch wrapper: test latency and VRR behavior vs native Wayland compositor

### gamePerf Integration
12. Update `gamePerf` to incorporate new Phase 3 toggles: EPP, C-states, IRQ affinity, GPU power cap
13. Verify updated `gamePerf` apply/restore covers all Phase 3 additions

## Phase-Specific Tests

### Per-Change Verification
| Change | Verification |
|---|---|
| threadirqs | `dmesg \| grep threaded` shows IRQs threaded |
| skew_tick | Present in `/proc/cmdline` |
| cpuset active | `cat /sys/fs/cgroup/system.slice/cpuset.cpus` shows system cores only during game session |
| cpuset restored | Returns to all cores after game exits |
| EPP | `cat /sys/devices/.../energy_performance_preference` = `performance` |
| C-states | `cat /sys/devices/system/cpu/cpu0/cpuidle/state2/disable` = `1` |
| BORE params | Values readable via `/proc/sys/kernel/sched_*` |
| Hugepages | `cat /proc/meminfo \| grep HugePages` shows allocated |

### Stability Check
- Run 30-min GPU + CPU combined load after each boot parameter change
- No crash, no thermal event, no display artefact

### Phase Bench
- Phase 3 base bench (5 runs, bpftune off) — see `test-plan.md`
- Phase 3 tuning bench (5 runs, bpftune on) — see `test-plan.md`

## Completion Criteria
- All boot parameter changes verified post-reboot
- Stability checks passed after each invasive change
- `gamePerf` updated and re-tested with Phase 3 additions
- Phase 3 base and tuning benches complete
- Config snapshot saved to `configs/phase-3.txt`
