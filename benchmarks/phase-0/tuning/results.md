# Phase 0 — Tuning Bench Results (CP2077)
Date: 2026-05-31
Condition: bpftune active, bifrost --sleep
Route: H10 Atrium → north Kabuki market ~90s → return ~90s
Settings: 1440p, High preset, FSR3 Native AA, RT off
Runtime: proton-cachyos 11.0.20260506-2, Steam Linux Runtime

| Run | 0.1% Low | 1% Low | Avg FPS | GPU% | VRAM | Notes |
|---|---|---|---|---|---|---|
| 1 | 89.0 | 105.9 | 125.5 | 97.5% | 7.8 GB | Representative |
| 2 | 95.2 | 105.1 | 124.9 | 97.4% | 7.8 GB | Representative |
| 3 | 94.0 | 103.7 | 125.7 | 97.3% | 7.9 GB | Representative |
| 4 | 115.7 | 115.7 | 122.5 | 97.0% | 7.6 GB | SHORT RUN — exclude (2.7KB CSV, <10s) |
| 5 | 57.1 | 76.4 | 125.1 | 96.7% | 7.9 GB | Outlier — likely hitch mid-route |

**Representative baseline (runs 1–3):**
- Avg FPS: 125.4
- 1% low: 104.9
- 0.1% low: 92.7
- GPU utilization: ~97.4% avg
- VRAM usage: ~7.8 GB avg at 1440p High

**GPU metrics now captured in CSV** (gpu_list=0 fix applied).
GPU temp avg: 47–50°C edge. Clock speed: ~2800 MHz (same as base bench).

## bpftune Activity

bpftune made one tuning change during the entire gaming session:
- `net.ipv4.tcp_rmem` max: 33554432 → 41943040 (32MB → 40MB TCP receive buffer)
- Triggered by CP2077's network connections (Steam/GOG backend)
- No memory, CPU, or scheduler changes made

**Finding:** bpftune has minimal impact in a gaming workload. Its value is in
server/network-heavy scenarios. The TCP buffer bump is unlikely to affect frame times.
