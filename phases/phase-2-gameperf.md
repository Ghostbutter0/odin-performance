# Phase 2 — gamePerf

## Goal
Automate Phase 1's runtime optimizations and additional system-level toggles into a single Steam-integrated script. On game launch it applies the full optimization profile; on exit it fully restores the prior system state. The script is the long-term runtime foundation for all subsequent phases.

## Design Decisions (resolved)
- **Privilege model:** sudoers whitelist — specific commands allowed without password for `angrybeard`; no daemon required
- **Cgroup management:** `plasma-foreground-booster` (CPU scheduling priority) and `dmemcg-booster` (GPU memory) are left passive — `gamePerf` checks they are running at launch and warns if not, but does not duplicate their work
- **CPU affinity (cpuset):** `gamePerf` owns background-task cpuset management — moves `system.slice` to non-gaming cores at launch, restoring on exit. This is distinct from scheduling priority (plasma-foreground-booster) and does not conflict with it. Core layout decided in Phase 3.
- **bpftune:** `gamePerf` owns bpftune state — stops it on entry (base mode), can re-enable for tuning bench mode via flag
- **power-profiles-daemon:** already masked by tyr; `gamePerf` writes sysfs directly as expected
- **Steam integration:** `gameperf %command%` as launch option

## Tasks

### Design
1. Define complete feature set — enumerate every sysfs/sysctl write the script will make
2. Define all flags: `--sleep-ai`, `--bpftune` (tuning bench mode), `--dry-run`, `--verbose`
3. Design state capture: snapshot every value before changing it for clean restore
4. Design restore: triggered by EXIT trap — fires on normal exit, crash, and SIGKILL (via signal handler)
5. Define sudoers rules: list every privileged command needed

### Implementation
6. Implement core script: `apply`, `restore`, `run <command>` modes
7. Implement privileged operations via sudoers (write to sysfs nodes, manage services)
8. Implement status checks for `dmemcg-booster` and `plasma-foreground-booster` at launch
9. Implement bpftune toggle + sysctl diff capture for tuning bench mode
10. Implement cpuset background-task affinity: write gaming cores to `system.slice` cpuset, snapshot and restore on exit; core layout is a placeholder until Phase 3 decides the split
11. Write sudoers drop-in to `/etc/sudoers.d/gameperf`
12. Install script to `/usr/local/bin/gameperf`

### Testing
13. Test Steam launch option: `gameperf %command%`
14. Test clean exit: verify all settings restored
15. Test crash scenario: kill game process mid-run, verify restore fires
16. Test SIGKILL: `kill -9` on game PID, verify EXIT trap behavior
17. Test `--bpftune` mode: verify sysctl diff is captured correctly
18. Test `--dry-run`: verify no system changes made, only logged
19. Test cpuset apply/restore: confirm `system.slice` cpuset written on entry and restored on exit

## Phase-Specific Tests

### Functional Tests (not benchmark runs)
| Test | Expected |
|---|---|
| Apply: EPP written | `cat /sys/devices/.../energy_performance_preference` = `performance` |
| Apply: GPU power cap written | LACT or sysfs shows new cap |
| Apply: bpftune stopped | `systemctl is-active bpftune` = `inactive` |
| Apply: dmemcg-booster running | Logged as active, no warning |
| Apply: cpuset written | `cat /sys/fs/cgroup/system.slice/cpuset.cpus` shows non-gaming cores |
| Restore: cpuset reverted | `system.slice` cpuset returns to all cores |
| Restore: EPP reverted | Returns to pre-game value |
| Restore: GPU power cap reverted | Returns to pre-game value |
| Restore: bpftune restarted | `systemctl is-active bpftune` = `active` |
| SIGKILL restore | All values restored within 5s |
| Dry-run | Zero sysfs writes, full log output |

### Phase Bench
- Phase 2 base bench (5 runs, bpftune off) — `gameperf` active, bpftune suppressed by it
- Phase 2 tuning bench (5 runs, bpftune on) — `gameperf --bpftune` mode, sysctl diff captured
- See `test-plan.md`

## Completion Criteria
- All functional tests pass
- Steam launch option working end-to-end
- Restore verified under normal exit, crash, and SIGKILL
- Phase 2 base and tuning benches complete
- Script installed to `/usr/local/bin/gameperf`
- Sudoers drop-in in place
