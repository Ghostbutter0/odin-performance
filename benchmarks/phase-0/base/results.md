# Phase 0 — Base Bench Results (CP2077)
Date: 2026-05-30
Condition: bpftune inactive, bifrost --sleep, GPU at 97-98% utilization (GPU-bound)
Route: H10 Atrium → north Kabuki market ~90s → return ~90s
Settings: 1440p, High preset, FSR3 Native AA, RT off
Runtime: proton-cachyos 11.0.20260506-2, Steam Linux Runtime

| Run | 0.1% Low | 1% Low | Avg FPS | Notes |
|---|---|---|---|---|
| 1 | 44.4 | 69.5 | 120.2 | Shader cache warmup — exclude from avg |
| 2 | 29.9 | 78.6 | 123.3 | Shader cache warmup — exclude from avg |
| 3 | 67.0 | 105.6 | 127.3 | Representative |
| 4 | 83.8 | 105.8 | 127.0 | Representative |
| 5 | 71.2 | 100.7 | 121.6 | Representative |

**Representative baseline (runs 3–5):**
- Avg FPS: 125.3
- 1% low: 104.0
- 0.1% low: 74.0

**Notes:**
- GPU metrics (observed from overlay — CSV logging bug fixed for tuning bench):
  - Utilization: ~98% avg (GPU-bound ✓)
  - Temperature: ~50°C avg (edge)
  - Clock speed: ~2800 MHz avg
- GPU Load / VRAM columns read 0 in CSV — MangoHud csv logging bug for RDNA4;
  fixed by adding `gpu_list=0` to benchmark.conf for tuning bench runs
- Runs 1–2 show shader cache warmup penalty in 1% and 0.1% lows; expect
  tuning bench to be more consistent now that cache is warm
- Frame timing data valid; GPU load observation from overlay
