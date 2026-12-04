# Phase 1 — Low-Hanging Fruit

## Goal
Apply all changes that are runtime-reversible and carry low risk of instability. Each change is applied and validated individually before combining. The phase ends with a combined bench representing all Phase 1 changes together.

## Mini Bench Rule
Any change that can plausibly hurt performance or cause instability gets a dedicated 3-run mini bench before being folded into the combined phase bench. This makes regressions traceable to a specific change rather than the combined set.

Changes that require a mini bench (flagged with **[MINI BENCH]** below):
- GPU undervolting — stability risk
- DXVK async pipeline — corruption risk
- `mitigations=off` — instability risk on some workloads

All other changes: sanity check only before folding in.

## Tasks

### Memory
1. Switch THP `enabled`: `always` → `madvise` (`/sys/kernel/mm/transparent_hugepage/enabled`)
2. Verify Btrfs mount options: confirm `noatime`, `compress=zstd:1`, `space_cache=v2` in `/etc/fstab`
3. Tune storage readahead: set via `blockdev --setra` for NVMe devices

### GPU
4. Establish GPU undervolting baseline: log current voltage/clock curve via LACT
5. Find stable undervolting point: step down voltage, validate stability under 10-min GPU load
6. Apply and save UV profile in LACT
7. **[MINI BENCH]** — 3 runs with UV applied, bpftune off; record to `benchmarks/phase-1/mini/uv/`

### Proton / Translation Layer
8. Research proton-cachyos vs Proton-GE — document what CachyOS build already includes before deciding to switch
9. Configure DXVK state cache for reference title(s)
10. Test DXVK async pipeline compilation — enable and play through reference scene; confirm no artefacts or corruption
11. **[MINI BENCH]** — 3 runs with DXVK async enabled, bpftune off; record to `benchmarks/phase-1/mini/dxvk-async/`
12. Tune VKD3D-Proton with RDNA4-specific environment flags
13. Audit RADV_PERFTEST flags relevant to RDNA4 — test viable candidates

### Kernel
14. Add `mitigations=off` to kernel boot parameters, reboot, verify in `/proc/cmdline`
    - **Security note:** Documents the tradeoff — disables Spectre/Meltdown/Retbleed mitigations. Acceptable on a personal gaming machine with controlled workloads. Performance gain on Zen 5 is measurable but smaller than older architectures; primary benefit is in syscall-heavy Proton workloads. Record this decision in `tuning/mitigations-off.md`.
15. **[MINI BENCH]** — 3 runs post-reboot, bpftune off; record to `benchmarks/phase-1/mini/mitigations-off/`

### Display / Compositor
16. Configure compositor gaming mode / direct scanout (KDE Plasma gaming mode or equivalent)
17. Verify VRR / FreeSync active end-to-end: kernel → compositor → game

### Input / Audio
18. Set USB HID polling rate to 1000Hz: `options usbhid mousepoll=1` in `/etc/modprobe.d/`
19. Tune PipeWire quantum: find lowest stable value for gaming, set in `/etc/pipewire/pipewire.conf.d/`

### System Services
20. Configure Steam to suppress background downloads and shader pre-caching during active sessions

## Rollback Reference

| Change | How to revert |
|---|---|
| THP `madvise` | `echo always > /sys/kernel/mm/transparent_hugepage/enabled` |
| Btrfs mount options | Restore original `/etc/fstab` line; remount |
| Readahead | `blockdev --setra <original>` |
| GPU undervolting | Reset voltage curve to default in LACT |
| DXVK async | Remove `DXVK_ASYNC=1` from environment / Steam launch option |
| DXVK state cache | Delete `~/.cache/dxvk/` for the title |
| VKD3D-Proton flags | Remove env vars from Steam launch option |
| RADV_PERFTEST flags | Remove env var |
| `mitigations=off` | Remove from kernel cmdline in `/etc/default/grub`; `grub-mkconfig -o /boot/grub/grub.cfg`; reboot |
| Compositor gaming mode | Disable in KDE settings |
| USB polling rate | Remove `/etc/modprobe.d/usbhid.conf`; `modprobe -r usbhid && modprobe usbhid` |
| PipeWire quantum | Remove drop-in from `/etc/pipewire/pipewire.conf.d/`; restart PipeWire |
| Steam suppression | Re-enable in Steam settings |

## Phase-Specific Tests

### Per-Change Sanity Checks
Before the combined phase bench, confirm each change is active:
- THP: `cat /sys/kernel/mm/transparent_hugepage/enabled` shows `[madvise]`
- UV: no crash/artefacts after 10-min GPU stress
- mitigations=off: present in `/proc/cmdline`
- FreeSync: confirmed active in KDE display settings
- USB polling: `cat /sys/module/usbhid/parameters/mousepoll` = `1`
- PipeWire: `pw-metadata -n settings 0 clock.quantum` shows target value

### Mini Benches
- UV: `benchmarks/phase-1/mini/uv/` — 3 runs
- DXVK async: `benchmarks/phase-1/mini/dxvk-async/` — 3 runs
- mitigations=off: `benchmarks/phase-1/mini/mitigations-off/` — 3 runs

### Phase Bench
- Phase 1 base bench (5 runs, bpftune off) — all Phase 1 changes active; see `test-plan.md`
- Phase 1 tuning bench (5 runs, bpftune on) — see `test-plan.md`

## Completion Criteria
- All mini benches recorded with no instability or regression flagged
- All per-change sanity checks passed
- Phase 1 base and tuning benches complete
- Results recorded to `benchmarks/phase-1/`
- Config snapshot saved to `configs/phase-1.txt`
