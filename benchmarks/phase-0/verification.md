# Phase 0 — Hardware Verification Checklist
Captured: 2026-05-30

| Check | Expected | Result | Notes |
|---|---|---|---|
| ReBAR / SAM | 16G prefetchable BAR | PASS | `Physical Resizable BAR` in lspci capabilities; 16G BAR active at 0000:03:00.0 |
| EXPO / Memory speed | 6000 MT/s configured | PASS | dmidecode: Configured 6000 MT/s (rated 4800 MT/s) ✓ |
| FCLK / Gear Mode | Gear 2, FCLK ~2000 MHz | VERIFY IN BIOS | CPU FCLK not software-readable on Fire Range (ryzenadj unsupported); EXPO active confirms memory side |
| amd_pstate driver | amd-pstate-epp | PASS | `scaling_driver = amd-pstate-epp`, mode = active |
| amd_pstate mode | active (CPPC hardware) | PASS | `/sys/devices/system/cpu/amd_pstate/status = active` |
| CPU boost | enabled | PASS | `/sys/devices/system/cpu/cpufreq/boost = 1` |
| EPP baseline | balance_performance | PASS | Phase 3 target: performance |
| CPPC preferred cores | Non-uniform rankings | PASS | Rankings 166–196 across 16 threads; cpu2/5/10/13 @ 196 are preferred |
| fsync (futex_waitv) | Active | PASS | 16 futex_waitv symbols in kallsyms; PROTON_NO_FSYNC unset |
| ntsync module | Loaded | PASS | `lsmod` confirms ntsync loaded (cachyos-settings) |
| fTPM stutter | None observed | PASS | No stutter events in dmesg baseline; AMD PSP present at 0e:00.2 |
| dmesg errors/warnings | No blocking errors | PASS | Clean after reboot: only cosmetic (SATA DRM, NVMe SUBNQN, NOHZ boot) |
| Thermal headroom | TBD | PENDING | Task 14 — run stress-ng + LACT monitor |
| Memory latency | TBD | PENDING | Task 15 — run likwid-bench |

## Notes

**ReBAR:** Confirmed via `lspci -v 0000:03:00.0` — `Capabilities: [200] Physical Resizable BAR` + `Memory at f800000000 (64-bit, prefetchable) [size=16G]`.

**FCLK/Gear Mode:** ryzenadj 0.19.0 reports "request_table_ver_and_size is not supported on this family" for Fire Range (Zen 5). CPU FCLK cannot be read from software with current tooling. GPU FCLK (separate) reads 815 MHz idle / 2400 MHz max via amdgpu_top. To verify Gear Mode: check BIOS → AI Overclocking or Memory settings → confirm EXPO profile and Gear Mode value. Expected: Gear 2 with FCLK ~2000 MHz at DDR5-6000.

**fsync:** futex_waitv is the kernel mechanism. 16 kallsyms entries confirm it is compiled in and available. proton-cachyos uses it by default (PROTON_NO_FSYNC unset). ntsync is also loaded as a second-generation NT sync mechanism.

**CPPC Preferred Cores:**
```
cpu0:  186    cpu1:  176    cpu2:  196*   cpu3:  181
cpu4:  191    cpu5:  196*   cpu6:  166    cpu7:  171
cpu8:  186    cpu9:  176    cpu10: 196*   cpu11: 181
cpu12: 191    cpu13: 196*   cpu14: 166    cpu15: 171
```
*Preferred cores (highest ranking). These are the cores the scheduler and amd_pstate prioritize for single-threaded workloads. Phase 3 cpuset design should keep these free for gaming threads.
