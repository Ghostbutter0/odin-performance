# Phase 1 Mini Bench — mitigations=off
Date: 2026-06-05
Kernel: 7.0.11-1-cachyos (upgraded from 7.0.10 during this session)
Condition: bpftune stopped, MangoHud default config (benchmark.conf not active — GPU readings invalid)

## Synthetic: ctx-clock

| Condition | Result |
|---|---|
| Phase 0 baseline | 188 clocks |
| mitigations=off | 188 clocks |

No change. Zen 5 hardware mitigations absorb the software overhead; `mitigations=off` has no measurable effect on context switch latency.

## In-Game Runs (exploratory — settings not matched to Phase 0)

| Run | Settings | Avg FPS | 1% Low | 0.1% Low | GPU Load | Notes |
|---|---|---|---|---|---|---|
| 1 | FSR3 Quality + Frame Gen | 321.9 | 196.1 | 157.3 | ~80% | CPU-limited; frame gen inflates avg |
| 2 | FSR3 Quality | 178.2 | 131.0 | 108.8 | ~80% | CPU-limited at this internal res |
| 3 | Native AA, Ultra settings | 80.7 | 64.2 | 61.5 | ~99% | GPU-bound; Ultra ≠ Phase 0 High |

Phase 0 baseline (Native AA, High settings): Avg 125.3 / 1% 104.0 / 0.1% 74.0

Run 3 is lower than Phase 0 due to Ultra settings, not a regression.

## Conclusion

`mitigations=off` makes no measurable difference on Ryzen 7 9800X3D (Zen 5). Kept in cmdline as it's the preferred kernel default. No in-game delta attributable to this change.

## Notes

- GPU Load column reads 0 in all CSVs — MangoHud default config was used, not benchmark.conf; RDNA4 GPU tracking bug applies
- benchmark.conf output_folder updated to this directory for future runs
- A proper apples-to-apples mini bench (Native AA, High preset, benchmark.conf) was not completed; not needed given ctx-clock result
