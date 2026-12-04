# Phase 0 — Tuning Bench Phoronix + glmark2 Results
Date: 2026-05-31
Condition: bpftune active (stopped after runs), bifrost --sleep
PTS result name: phase-0-tuning

## pts/stream-1.3.4 — Memory Bandwidth (Triad)
50,906.9 MB/s  (base: 50,888 — delta: +0.04%, noise)

## pts/ctx-clock-1.0.0 — Context Switch Latency
188 clocks  (base: 188 — no change)

## pts/fio-2.2.0 — NVMe Storage (Random Read, 4K, io_uring, buffered, 1 job)
946 MB/s / 242,267 IOPS  (base: 1,002 MB/s / 256,667 IOPS)
CONTAMINATED — user file operations during run caused excessive variance
(PTS ran 11+ trials to reach consistency). Discard for comparison; base result is clean.

## glmark2 2023.01 — OpenGL GPU Throughput
Score: 23,526  (base: 23,689 — delta: -0.7%, noise)
Resolution: 5888×1872 (dual monitor: Samsung LC32G7xT + Dell S2417DG)
