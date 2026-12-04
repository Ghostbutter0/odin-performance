# Project Goal — Asgard Performance Tuning

Systematically tune Asgard for gaming performance, with evidence-backed changes.

## Scope

This is not a one-shot optimization. The workflow is:
1. Establish baselines (benchmarks, frame times, latency measurements)
2. Change one axis at a time
3. Re-measure and record delta
4. Keep changes that help, revert ones that don't, document both

## Primary Workload

- **Gaming** — Proton/Wine (Bethesda modded titles, demanding AAA); primary metric is frame time consistency (1% / 0.1% lows); secondary metrics are average FPS and maximum fidelity

## Tuning Axes

See `system-spec.md → Potential Tuning Axes` for the full categorized list (41 items).

## Phases

Work proceeds through 6 phases. Each has a goal, task list, and its own benchmark set. See `phases/` for full detail.

| Phase | File | Goal |
|---|---|---|
| 0 | `phases/phase-0-foundation.md` | Install tools, verify hardware, capture baseline — no perf changes |
| 1 | `phases/phase-1-low-risk.md` | Apply all runtime-reversible, low-risk changes |
| 2 | `phases/phase-2-gameperf.md` | Build the Steam-integrated automation script |
| 3 | `phases/phase-3-system-tuning.md` | Kernel parameters, scheduler, IRQ, CPU isolation |
| 4 | `phases/phase-4-hardware-firmware.md` | BIOS, Curve Optimizer, memory sub-timings |
| 5 | `phases/phase-5-custom-builds.md` | Custom Mesa, Proton/Wine, kernel |

See `test-plan.md` for benchmark methodology, run structure, and global test set.

## Success Criteria

A tuning change is kept when:
- Benchmark delta is measurable and positive (within noise floor)
- No regression in the secondary workload
- No new instability introduced

## Deliverables

- Populated `benchmarks/` with before/after results for each axis
- `tuning/` notes per axis: hypothesis, method, result, verdict
- `configs/` snapshots of active sysctl/kernel state at each milestone
- Updated `system-spec.md` as the live truth of current config

## Non-Goals

- Overclocking the 9800X3D CPU beyond PBO defaults (not recommended on AM5 X3D)
- Chasing synthetic benchmark numbers without gameplay validation
- Breaking system stability for marginal gains
