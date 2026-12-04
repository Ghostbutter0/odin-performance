# Test Plan

## Methodology

### Standard Conditions
- AI container stopped (`bifrost --sleep`) for all runs
- Display: native resolution, FreeSync enabled
- No background downloads, no package operations
- System at thermal equilibrium before each run (idle 5 min)
- MangoHud logging active for all in-game runs

### Run Structure
Every phase ends with two bench sets:

**Base Bench (5 runs) — bpftune disabled**
- `systemctl stop bpftune` before first run
- Confirms bpftune is inactive: `systemctl is-active bpftune`
- Run global test suite 5 times
- Record all results to `benchmarks/phase-N/base/`

**Tuning Bench (5 runs) — bpftune enabled**
- Capture pre-enable sysctl snapshot: `sysctl -a > benchmarks/phase-N/sysctl-pre-bpftune.txt`
- `systemctl start bpftune` — allow 60s to settle
- Capture post-enable sysctl snapshot: `sysctl -a > benchmarks/phase-N/sysctl-post-bpftune.txt`
- Diff: `diff benchmarks/phase-N/sysctl-pre-bpftune.txt benchmarks/phase-N/sysctl-post-bpftune.txt > benchmarks/phase-N/bpftune-changes.diff`
- Run global test suite 5 times
- Record all results to `benchmarks/phase-N/tuning/`
- `systemctl stop bpftune` after final run

### Metrics Collected
**Primary (frame time — MangoHud CSV):**
- 1% low frame time
- 0.1% low frame time

**Secondary:**
- Average FPS
- GPU utilization %
- GPU clock (MHz)
- GPU hotspot temperature (°C)
- VRAM usage (MB)
- CPU utilization %

**Synthetic (Phoronix):**
- Suite locked during Phase 0 — must not change after baseline is captured
- Recommended tests:
  - `pts/ramspeed` or `pts/stream` — memory bandwidth; validates FCLK/Gear Mode impact
  - `pts/ctx-clock` — context switch latency; directly measures `mitigations=off` benefit
  - `pts/fio` — storage; validates `kyber` scheduler and readahead tuning
  - `glmark2 --fullscreen` — GPU throughput baseline, run directly (PTS wrapper skipped: requires pip, unsafe on Arch)

### Deltas Tracked Per Phase
| Comparison | What it tells us |
|---|---|
| Phase N base vs Phase N−1 base | What the phase's manual changes contributed |
| Phase N tuning vs Phase N base | What bpftune adds on top of those changes |
| Phase N tuning vs Phase N−1 tuning | Cumulative progress |

### Result Storage
```
benchmarks/
  phase-0/
    base/          — 5 run results, bpftune off
    tuning/        — 5 run results, bpftune on
    sysctl-pre-bpftune.txt
    sysctl-post-bpftune.txt
    bpftune-changes.diff
  phase-1/
    ...
```

---

## Global Test Set

Tests that run at the end of every phase. A test lives here if it appears in 2 or more phases.

### Synthetic Benchmarks (Phoronix)
- Suite selected during Phase 0 — covers GPU, CPU, memory, storage
- Run via `phoronix-test-suite run <suite>`
- Results auto-saved by PTS

### In-Game Frame Time (MangoHud)
- Reference title(s) selected during Phase 0
- Fixed scene/route for reproducibility; no game-specific engine testing
- Use MangoHud `toggle_logging` hotkey to bracket only the actual benchmark window — excludes loading screens and menus from the CSV
- MangoHud CSV output: `MANGOHUD_CONFIGFILE=~/.config/MangoHud/benchmark.conf MANGOHUD_OUTPUT=benchmarks/phase-N/base/run-N.csv mangohud %command%`
- Capture: FPS, 1% low, 0.1% low, GPU util, GPU clock, GPU hotspot, VRAM

### GPU Load Response
- Captured live during in-game runs via MangoHud
- Covers: utilization, clock speed, hotspot temp, VRAM usage
- No separate test needed — embedded in the frame time run

---

## Phase-Specific Test Sets

Tests unique to a single phase live in that phase's file. See `phases/`.

No test exists in both the global set and a phase-specific set.

---

## End-of-Project: gamePerf Isolation Run

After Phase 5 is complete, one additional comparison is run outside the phase structure to quantify `gamePerf`'s standalone contribution to the fully tuned system.

**Procedure:**
1. Run global test suite 5 times with `gamePerf` active (reuse Phase 5 tuning bench results if timing aligns)
2. Disable `gamePerf` — restore all its managed settings to their Phase 5 non-gamePerf values
3. Run global test suite 5 times with `gamePerf` inactive
4. Record both sets to `benchmarks/gameperf-isolation/`

**What this tells us:** The delta between the two sets is the measurable value of `gamePerf`'s runtime automation on a fully tuned system. If the delta is small, `gamePerf`'s value is primarily convenience. If large, it's a meaningful performance layer in its own right.
