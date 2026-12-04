# Phase 3 Benchmark Conditions — Cyberpunk 2077

## System State (as of 2026-06-27)

**Kernel:** 7.1.1-2-cachyos  
**GPU driver:** AMDGPU / RADV GFX1201  
**LACT settings:** -200 MHz SCLK offset, -50 mV VDDGFX, BOOTUP_DEFAULT profile (index 0), 304W power cap  

**Launch options:**
```
MANGOHUD_CONFIGFILE=~/.config/MangoHud/benchmark.conf mangohud gameperf %command% --launcher-skip
```

## Game Settings (High preset)

| Setting | Value |
|---|---|
| Preset | High |
| Resolution | 2560x1440 |
| Window mode | BorderlessWindowed |
| Upscaling | FSR2 Quality |
| Frame generation | Off |
| Ray tracing | Off (all) |
| Texture quality | High |
| Shadow mesh quality | High |
| Local shadows | High |
| Cascaded shadows range | High |
| Cascaded shadows resolution | High |
| Distant shadows resolution | High |
| Volumetric fog | High |
| Volumetric clouds | High |
| Max dynamic decals | High |
| Screen space reflections | High |
| Subsurface scattering | High |
| Ambient occlusion | High |
| Color precision | High |
| Global illumination range | High |
| Mirror quality | High |
| LOD | High |
| Crowd density | Medium |
| Anisotropy | 16 |
| Contact shadows | On |
| Motion blur | High |
| Depth of field | On |
| Chromatic aberration | Off |
| Film grain | On |
| Lens flares | On |
| Vignette | On |
| VSync | Off |
| Reflex | Disabled |
| HDR | None |
| FOV | 80 |

## Notes

- RT disabled to isolate rasterization performance
- FSR2 Quality at 2560x1440 renders at ~1706x960 internally
- LACT stability settings active (new as of this session — not present in phase-3/base runs from 2026-06-06/07)
- Previous phase-3/base runs used different launch options (no `--launcher-skip`, no gamescope)

## BACO Reset Test — 2026-06-27 (separate session)

**Purpose:** Verify `amdgpu.reset_method=4` (BACO) display recovery after GPU crash.  
**Settings:** RT Overdrive (path tracing), FSR 3.0 Quality, FSR 3.1 Frame Generation  
**Goal:** Force a crash, observe whether display recovers or hangs post-reset.
