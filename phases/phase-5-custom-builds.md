# Phase 5 — Custom Builds

## Goal
Maximum-effort native-compiled builds of Mesa, Proton/Wine, and the kernel. Only pursue if Phase 1–4 results leave meaningful headroom that profiling shows is compilation-bound. High maintenance cost — each custom build must be updated as upstream advances.

## Tasks

### Custom Mesa
1. Audit current mesa-git build flags — determine what CachyOS already applies
2. Set up local Mesa build environment (meson, LLVM toolchain)
3. Build Mesa with `-O3`, LTO, `-march=znver5`, RDNA4-specific enable flags
4. Install alongside system mesa, test for ABI compatibility
5. Benchmark against mesa-git baseline; document delta in `tuning/custom-mesa.md`
6. Maintain update cadence: track mesa-git, rebuild on significant RDNA4 patches

### Custom Proton / Wine
7. Determine what proton-cachyos includes vs Proton-GE vs vanilla Proton (research task from Phase 1)
8. Identify patches or build flags not in proton-cachyos worth adding
9. Set up Proton build environment
10. Build Proton with `-march=native`, targeted game patches for reference titles
11. Test compatibility on reference title(s) — verify no regressions vs proton-cachyos
12. Benchmark; document delta in `tuning/custom-proton.md`

### Known Issues to Fix in Custom Proton Build
- **`STEAM_COMPAT_DATA_PATH` not passed through `steam-launch-wrapper`**: When Steam launches native Proton (without SLR), `steam-launch-wrapper` does not propagate `STEAM_COMPAT_DATA_PATH` to the Proton script, causing a silent exit (`Proton: No compat data path?`). The script should detect this and derive the path from `SteamGameId` or emit a clear error. Workaround in use: set `STEAM_COMPAT_DATA_PATH` explicitly in Steam launch options. Fix belongs in the Proton script's startup path before any other initialization.

### Custom Kernel
13. Audit CachyOS kernel patch set — document what patches and build flags are already applied
14. Identify gaps: PGO, additional LLVM flags, workload-specific scheduler tweaks
15. Set up kernel build environment with Clang/LLVM
16. Build with LTO + PGO (requires profiling run for PGO training data)
17. Boot and validate: all hardware functional, no regressions in RDNA4 / EXPO / IOMMU behavior
18. Benchmark; document delta in `tuning/custom-kernel.md`
19. Maintain update cadence: track linux-cachyos, rebase patches

## Phase-Specific Tests

### Build Validation (before bench)
- Mesa: `vulkaninfo` passes, no GL errors in `glxinfo`
- Proton: reference title launches, plays through benchmark scene without crash or artefact
- Kernel: all hardware detected, EXPO active, IOMMU functional, LXC operational

### Regression Check
- Run reference title full session on each custom build before bench
- Any visual artefact, crash, or hang = revert and investigate before proceeding

### Phase Bench
- Phase 5 base bench (5 runs, bpftune off) — see `test-plan.md`
- Phase 5 tuning bench (5 runs, bpftune on) — see `test-plan.md`

## Completion Criteria
- Each custom build validated (no regressions)
- Delta vs prior phase documented for each build
- Update cadence plan documented for each maintained build
- Phase 5 base and tuning benches complete
- Config snapshot saved to `configs/phase-5.txt`

## Maintenance Commitment
Custom builds require ongoing effort. Before completing this phase, decide which builds (if any) to carry forward as permanent replacements vs reverting to packaged versions if the delta doesn't justify the maintenance cost.
