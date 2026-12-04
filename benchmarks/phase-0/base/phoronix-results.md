# Phase 0 — Base Bench Phoronix + glmark2 Results
Date: 2026-05-30
Condition: bpftune inactive, bifrost --sleep
PTS result name: phase-0-base

## pts/stream-1.3.4 — Memory Bandwidth (Triad)
50,888 MB/s (~50 GB/s)

Note: DDR5-6000 dual-channel theoretical peak ~96 GB/s.
50 GB/s reflects STREAM Triad (not pure copy bandwidth) — realistic achievable
throughput under the Triad kernel (multiply + add + load/store). Expected range.

## pts/ctx-clock-1.0.0 — Context Switch Latency
188 clocks

Lower is better. Measures kernel context switch overhead.
Phase 1 target (mitigations=off): expect reduction to ~120-150 clocks.

## pts/fio-2.2.0 — NVMe Storage (Random Read, 4K, io_uring, buffered, 1 job)
1,002 MB/s / 256,667 IOPS

Seagate FireCuda 520 NVMe (kyber scheduler, Btrfs).
Phase 1 target (Btrfs mount options, readahead tuning): watch for improvement here.

## glmark2 2023.01 — OpenGL GPU Throughput
Score: 23,689

Resolution: 5888×1872 (fullscreen — spans all connected outputs)
Driver: Mesa RADV 26.2.0-devel (git-e5e375593b), OpenGL 4.6
Use `glmark2 --fullscreen` consistently every phase to keep resolution stable.
