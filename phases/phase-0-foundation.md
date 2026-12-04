# Phase 0 — Foundation

## Goal
Know where you're starting from before touching anything. Install measurement tools, verify hardware configuration, and capture baseline benchmarks. No performance changes in this phase — observation and confirmation only.

## Tasks

### Tooling Setup
1. Install missing tools: `phoronix-test-suite`, `amdgpu_top`, `perf`, `stress-ng`, `s-tui`, `ryzenadj`
2. Configure MangoHud benchmark profile (metrics, overlay position, CSV output path); use `toggle_logging` hotkey to bracket only the actual benchmark window in each run
3. Select and lock Phoronix test suite — **Locked: pts/stream-1.3.4, pts/ctx-clock-1.0.0, pts/fio-2.2.0** via PTS; **glmark2 run directly** (`glmark2 --fullscreen`, record score) — PTS wrapper requires pip which is unsafe on Arch
4. Select reference game title(s) and define a fixed reproducible benchmark scene/route — **Locked: Cyberpunk 2077** (app 1091500, VKD3D-Proton, GPU-heavy)
   - **Settings:** 2560×1440 full screen, Preset High, FSR 3 Native AA, ray tracing off
   - **Fast travel to:** H10 Atrium (Watson / Kabuki) — permanent point, accessible from any save
   - **Route:** Exit building to main entrance → walk north through Kabuki market ~90s → turn around → walk back ~90s
   - **Toggle logging:** Start after exiting building (loading screen cleared). Stop on return to entrance.
   - **Run duration:** ~3 min. Weather/time-of-day variance accepted across 5 runs.
5. Capture baseline system config snapshot to `configs/phase-0-baseline.txt` — include Mesa git hash and LLVM version (`mesa --version`, `llvm-config --version`)
6. Audit `cachyos-settings` — document every sysctl/sysfs value it sets; confirm no Phase 1–3 changes duplicate or conflict with distro-level tunables

### Hardware Verification
7. Verify Resizable BAR / SAM enabled end-to-end (BIOS + `dmesg` + vulkaninfo)
8. Verify FCLK / Gear Mode: confirm Gear 1 (FCLK 2000 MHz) at 6000 MT/s — check via `amdgpu_top` or `/sys/`
9. Verify `amd_pstate` driver active: `cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver`
10. Verify CPPC preferred cores reported: `cat /sys/devices/system/cpu/cpu*/cpufreq/amd_pstate_prefcore_ranking` — confirm non-uniform values indicating preferred core detection is active
11. Verify fsync active in Proton: check `PROTON_NO_FSYNC` is unset, kernel futex2 support present
12. Check AMD fTPM stutter: monitor system for stutter spikes at idle, correlate with fTPM via `ftrace` if present
13. Capture `dmesg --level=err,warn` to `benchmarks/phase-0/dmesg-baseline.txt` — confirm no PCIe bus errors or SMU warnings before tuning begins
14. Measure thermal headroom under load: CPU package + CCD temp, GPU hotspot via LACT — record to `benchmarks/phase-0/thermals.txt`
15. Measure memory latency baseline using `likwid-bench` — record to `benchmarks/phase-0/memory-latency.txt`; latency is more relevant than bandwidth for X3D cache-fed workloads

### Future Monitoring Note
- `amdgpu.gfxoff=0` is an active SMU stability workaround. Once stable RDNA4 firmware ships (driver/fw interface mismatch resolved), reverting this is a high-priority un-tuning check — it may reduce latency by allowing proper GPU power gating. Track Mesa/AMDGPU changelog.

### Benchmarks
16. Stop bpftune, run Phase 0 base bench (5 runs) — see `test-plan.md`
17. Enable bpftune, capture sysctl diff, run Phase 0 tuning bench (5 runs) — see `test-plan.md`

## Phase-Specific Tests

### Hardware Verification Checklist
Results recorded in `benchmarks/phase-0/verification.md`:

| Check | Expected | Result |
|---|---|---|
| ReBAR enabled | Yes (BIOS + driver) | |
| FCLK | 2000 MHz (Gear 1) | |
| Scaling driver | `amd_pstate` | |
| CPPC preferred cores | Non-uniform rankings detected | |
| fsync | Active | |
| fTPM stutter | None observed | |
| dmesg errors/warnings | None relevant | |

### Thermal Baseline
- CPU package temp under sustained Cinebench/stress-ng load
- CPU CCD temp under same load
- GPU edge + hotspot under sustained GPU load (Unigine or equivalent)
- Record all to `benchmarks/phase-0/thermals.txt`

### cachyos-settings Audit
- Document all active tunables from `cachyos-settings` 1.3.5
- Cross-reference against planned Phase 1–3 changes
- Flag any conflicts before work begins

## Completion Criteria
- All verification checks recorded
- cachyos-settings audit complete, conflicts flagged
- Mesa git hash + LLVM version in Phase 0 snapshot
- Thermal headroom documented
- Memory latency baseline captured
- dmesg baseline captured (no blocking errors)
- Phase 0 base bench (5 runs) complete
- Phase 0 tuning bench (5 runs) complete with bpftune diff
- Results establish the delta baseline for all subsequent phases
