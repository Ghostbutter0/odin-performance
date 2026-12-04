# Phase 4 — Hardware & Firmware

## Goal
BIOS-level and hardware changes that require reboots, stability testing, and careful rollback planning. Each change is applied in isolation with full stability validation before the next. This phase has the highest individual risk per task.

## Tasks

### BIOS / Firmware
1. Check current AGESA version — compare against latest available for B650E; document release notes for memory/stability improvements
2. If update available: update BIOS, verify EXPO still active post-update, re-run thermal and stability checks
3. ~~Audit PCIe ASPM settings in BIOS — determine if enabled for PCIe 5.0 x16 slot; disable if causing latency issues~~ — **RESOLVED (2026-06-07)**: fixed at the OS level, not BIOS. ASPM policy forced to `performance` via `/etc/tmpfiles.d/pcie-aspm.conf` (tracked in the `odin` repo), resolving a confirmed GPU device-lost-from-bus crash. See `logs/2026-06-07-session.md`.
4. Evaluate fTPM → disable or discrete TPM: if Phase 0 fTPM stutter was confirmed, plan mitigation

### CPU Undervolting (Curve Optimizer) — COMPLETE (2026-07-05)
5. ~~Research per-core CO methodology~~ — all-core chosen; per-core bug on older AGESA, diminishing returns for thermal/power goal
6. ~~Apply conservative offsets~~ — stepped -10 → -20 → -25 → -30 all-core
7. ~~Incrementally increase offsets, re-test~~ — 30min stress at -10/-20, 2h at -25/-30, MCE clean throughout
8. ~~Identify stable endpoint~~ — **-30 all-core, locked**; 94W / 60°C sustained, 5.2GHz maintained
9. ~~Verify under game load~~ — 1h MW5 session passed clean

**Results:** -15W and -6°C vs -10 baseline at identical clocks. See `tuning/curve-optimizer.md`.

### Memory Sub-Timings
Skipped — not pursuing. EXPO at 6000 MT/s CL28 is sufficient; diminishing returns don't justify the risk.

## Phase-Specific Tests

### Stability Testing (required after each BIOS change)
- 30-min stress-ng combined CPU + memory load: `stress-ng --cpu 8 --vm 4 --vm-bytes 12G --timeout 30m`
- 30-min GPU load (Unigine or Phoronix GPU test)
- No crash, no ECC error, no system hang

### CO Stability Protocol
- Each CO offset step: 2h stress-ng before proceeding
- Game session test: 1h gaming on reference title before locking in values
- Reset to BIOS defaults if any instability occurs

### Memory Stability Protocol
- After each sub-timing change: MemTest86 single pass OR 30-min stress-ng `--vm`
- Full MemTest86 pass after final configuration

### Phase Bench
- Phase 4 base bench (5 runs, bpftune off) — see `test-plan.md`
- Phase 4 tuning bench (5 runs, bpftune on) — see `test-plan.md`

## Completion Criteria
- All BIOS changes verified stable
- CO offsets validated with 2h+ stress testing per step
- Memory sub-timings validated with memtest
- Final CO and timing values documented in `tuning/`
- Phase 4 base and tuning benches complete
- Config snapshot saved to `configs/phase-4.txt`

## Rollback Plan
- BIOS: keep previous version noted; BIOS flashback if needed
- CO: clear CMOS or manually reset to 0 in BIOS
- Memory timings: BIOS default profile restores EXPO XMP settings
