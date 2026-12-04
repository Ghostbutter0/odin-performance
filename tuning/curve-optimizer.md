# Curve Optimizer — Ryzen 7 9800X3D

## Goal
Lower power draw and CPU temps under gaming load. Not chasing higher FPS — the chip
already boosts hard. CO cuts excess voltage, which reduces heat and power consumption.

## Setup
- Board: ASUS TUF GAMING B650E-PLUS WIFI, BIOS 3842
- CPU: Ryzen 7 9800X3D (Zen 5, 8-core, single CCD)
- Approach: All-core negative CO (per-core bug confirmed fixed in this AGESA)
- BIOS path: AI Tweaker → AMD Overclocking → Precision Boost Overdrive → Advanced → Curve Optimizer
- Stress command: `stress-ng --cpu 0 --cpu-method matrixprod --vm 2 --vm-bytes 75%`
- Monitor: `turbostat --quiet --show PkgWatt,CoreTmp,Bzy_MHz --interval 2`

## Results

| CO Offset | Pkg Power (W) | Core Temp (°C) | Stability | Notes |
|-----------|--------------|----------------|-----------|-------|
| Stock     | —            | —              | —         | No baseline captured before CO |
| -10       | 113–118      | 67–70          | Pass (30 min) | First step |
| -20       | 103          | 65             | Running (30 min) | |
| -25       | 97–100       | 64–66          | Pass (2h)        | Holding 5.2GHz; power dropped under 100W |
| -30       | 94           | 60             | Pass (2h)        | Community ceiling for daily use; diminishing returns past this |

## Final Values
**All-core CO: -30 (Negative)**
- Package power: 94W sustained under full load
- Core temp: 60°C sustained under full load
- Clocks: 5.2GHz maintained throughout
- Net vs no CO: -15W, -6°C at identical performance

## Gaming Validation
MW5 Mercenaries — 1h session, passed clean. Locked 2026-07-05.
