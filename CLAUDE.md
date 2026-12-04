# CLAUDE.md — Performance Project

## What This Is
Systematic gaming performance tuning for Odin (CachyOS Linux, Ryzen 9800X3D, RX 9070 XT). Evidence-driven: one change at a time, baseline before, measure after. AI inference is out of scope.

## Current Status
Design phase complete. **Phase 0 (Foundation) not yet started.**

## Project Structure
```
system-spec.md        — live truth: hardware, OS config, all tuning axes (41 items)
GOAL.md               — project goal, phase index, success criteria
test-plan.md          — benchmark methodology, global test set, run structure
phases/               — one file per phase: goal, tasks, tests, completion criteria
  phase-0-foundation.md
  phase-1-low-risk.md
  phase-2-gameperf.md
  phase-3-system-tuning.md
  phase-4-hardware-firmware.md
  phase-5-custom-builds.md
benchmarks/           — raw results, organized by phase
configs/              — sysctl/kernel config snapshots at each milestone
tuning/               — per-axis notes: hypothesis, method, result, verdict
logs/                 — session notes, anomalies
```

## Key Conventions
- **One axis per measurement cycle.** Never stack changes before benchmarking.
- **Benchmark structure:** base bench (5 runs, bpftune off) + tuning bench (5 runs, bpftune on + sysctl diff) at the end of each phase.
- **Standard condition:** `bifrost --sleep` before all benchmark runs.
- **Primary metric:** frame time (1% / 0.1% lows). Secondary: avg FPS, fidelity.
- **Phase 1 mini bench rule:** changes with instability/regression risk (GPU UV, DXVK async, mitigations=off) get a 3-run mini bench before folding into the combined phase bench.
- **system-spec.md is the live truth** — update it as config changes are applied.

## Key Tools
| Tool | Role |
|---|---|
| `lact` | GPU power cap, fan curve, undervolting |
| `mangohud` | In-game frame time + GPU metric logging |
| `goverlay` | MangoHud profile configuration |
| `gamescope` | Micro-compositor (Phase 1 evaluation) |
| `cpupower` | CPU governor / EPP |
| `bpftune` | Auto-tuning (disabled for base bench, enabled for tuning bench) |
| `phoronix-test-suite` | Synthetic benchmarks (to be installed in Phase 0) |
| `bifrost` | AI container control — `bifrost --sleep` before all game/bench sessions |
| `skadi` | Steam launch wrapper — installed at `/usr/local/bin/skadi` |

## Services Already Managed (don't duplicate)
- `plasma-foreground-booster` — CPU cgroup prioritization by window focus (passive, leave alone)
- `dmemcg-booster` — GPU memory cgroup for foreground games (passive, leave alone)
- `power-profiles-daemon` — not installed; tyr masks the unit as a belt-and-suspenders measure; skadi writes sysfs directly

## skadi (Steam launch wrapper — complete, in skadi repo)
- Steam launch option: `skadi %command%`
- Privilege model: sudoers whitelist (no daemon)
- Owns: EPP, C-states, GPU power cap, GPU profile, cpuset isolation, bpftune toggle
- Does NOT manage cgroups or GPU memory — delegated to the services above
- Full restore via background subshell monitoring game PID on all exit conditions

## Ask Before Assuming
This project has specific measurement requirements and phase ordering. If anything is unclear about scope, phase status, or what to change — ask.
