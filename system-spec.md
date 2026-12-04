# Odin — System Specification
*Gaming / modding PC. Primary use: PC gaming, heavy modding (Bethesda titles), local AI inference.*

---

## CPU
| Field | Value |
|---|---|
| Model | AMD Ryzen 7 9800X3D |
| Architecture | Zen 5 + 3D V-Cache |
| Cores / Threads | 8C / 16T |
| Max Boost | 5271 MHz |
| Socket | AM5 |

**Notes:**
- 3D V-Cache (96MB L3) is the primary reason this CPU dominates in gaming — cache-sensitive workloads see massive uplift
- Boost is managed by AMD's own algorithms; manual OC on AM5 X3D is not recommended and voids advantages of PBO

---

## Motherboard
| Field | Value |
|---|---|
| Model | ASUS TUF GAMING B650E-PLUS WIFI |
| Chipset | AMD B650E |
| BIOS | AMI v3842 (2026-03-11) |

---

## RAM
| Field | Value |
|---|---|
| Kit | Corsair Vengeance CMH32GX5M2B6000C28 |
| Capacity | 32 GB (2x 16 GB) |
| Type | DDR5 |
| JEDEC Default | 4800 MT/s |
| Configured Speed | 6000 MT/s (EXPO enabled) |
| Bandwidth | ~96 GB/s |
| Timings | CL28 (rated) |
| Config | Dual channel — Channel A DIMM 1 + Channel B DIMM 1 |

**Notes:**
- EXPO was enabled 2026-05-27; previously running at JEDEC default 4800 MT/s
- 9800X3D is highly sensitive to memory speed/latency — this is a meaningful tuning axis
- Slots used: optimal for dual-channel on B650E (refer to mobo manual for exact slots)

---

## GPU
| Field | Value |
|---|---|
| Model | AMD Radeon RX 9070 XT |
| Architecture | RDNA4 (Navi 48) |
| VRAM | 15.9 GB GDDR6 |
| PCIe | 32 GT/s × 16 (PCIe 5.0 x16) |
| Driver | Mesa RADV 27.0.0-devel (mesa-git, git-f7dd61f78f) |
| Vulkan API | 1.4.363 |
| Current Power Cap | 304W always (374W caused thermal throttle and ring gfx timeouts) |
| Performance Level | BOOTUP_DEFAULT always (3D_FULL_SCREEN too permissive — ring gfx timeouts) |

**Notes:**
- RDNA4 — very new architecture (2025). Driver maturity is ongoing; mesa-git tracks latest patches
- Running `amdgpu.ppfeaturemask=0xfffd7fff` (corrected — live cmdline confirmed 2026-12-03, not `0xffffffff` as previously documented here; this mask *disables* GFXOFF at the driver level rather than unlocking all features, belt-and-suspenders alongside the GFXOFF kernel patch in `ymir`)
- `amdgpu.runpm=0` — active; disables GPU runtime PM to prevent unsafe power state transitions (SMU fw/driver mismatch: driver 0x2e, fw 0x33 — still present as of linux-ymir 7.3.3, confirmed in `ymir/phases/phase-4-7.3-upgrade.md`)
- Power cap fixed at 304W; 374W raised confirmed problems. Kernel 7.2 and 7.3.3 have both shipped since and this mismatch is still unresolved upstream — not revisited, confirmed still necessary

**LACT Fan Curve (active):**
| Temp (°C) | Fan Speed |
|---|---|
| 30 | 30% |
| 40 | 40% |
| 50 | 50% |
| 60 | 75% |
| 70 | 100% |

---

## Display
| Field | Value |
|---|---|
| Resolution | 2560×1440 (1440p) |
| Mode | Full Screen |

---

## Storage
| Device | Model | Size | Type |
|---|---|---|---|
| nvme0n1 | Seagate FireCuda 520 | 465.8 GB | NVMe SSD |
| nvme1n1 | Seagate FireCuda 520 | 465.8 GB | NVMe SSD |
| sda | Crucial MX500 | 931.5 GB | SATA SSD |
| sdb | Crucial MX500 | 931.5 GB | SATA SSD |

**Notes:**
- NVMe scheduler: `kyber` (low-latency, suitable for fast SSDs)
- OS lives on nvme0n1 (Btrfs, `@` subvolume)

---

## Operating System
| Field | Value |
|---|---|
| Distro | CachyOS Linux |
| Kernel | 7.3.3-1-ymir (custom build — see `ymir` project; was 7.1.1-2-cachyos at this doc's original capture) |
| Session | Wayland (Hyprland — migrated from KDE Plasma, see `valhalla` project) |
| CPU Scheduler | BORE (via `ymir`'s firelzrd-sourced patch, not CachyOS's) |
| CPU Governor | `powersave` (boost enabled) — confirmed live |
| cachyos-settings | 1:1.4.5-1 |

**Notes:**
- CachyOS ships BORE scheduler, custom kernel patches, and performance-tuned defaults out of the box
- `powersave` governor is correct on modern AMD — the CPU boosts aggressively regardless; `performance` governor on AM5 doesn't meaningfully help and increases idle power/heat
- CPU boost: enabled

---

## Memory Management
| Field | Value |
|---|---|
| ZRAM | 30.5 GB, zstd compressed |
| ZRAM usage | ~4.1 GB used at time of capture |
| Physical swap | None |

**Notes:**
- ZRAM at 30.5 GB is effectively the swap — compressed in RAM, avoids SSD write wear
- With 32 GB physical + 30.5 GB ZRAM, OOM is essentially off the table even under heavy modding workloads

---

## Kernel Boot Parameters
```
nvme_load=YES
amd_iommu=on
iommu=pt
amdgpu.runpm=0
amdgpu.ppfeaturemask=0xfffd7fff
skew_tick=1
rcu_nocbs=0-5,8-13
amdgpu.lockup_timeout=10000,2000,2000,2000
amdgpu.timeout_fatal_disable=true
split_lock_detect=off
amdgpu.dcdebugmask=0x10
```

**Notes:**
- `amd_iommu=on iommu=pt` — required for LXC GPU passthrough (AI container)
- `amdgpu.ppfeaturemask=0xfffd7fff` — disables GFXOFF at the driver level (corrected from `0xffffffff`, which this doc previously listed; that mask is not what's actually set — see GPU section above)
- `amdgpu.runpm=0` — disables GPU runtime power management; workaround for SMU fw/driver mismatch (driver 0x2e, fw 0x33) preventing unsafe power state transitions
- `nowatchdog` — **no longer present on live** (confirmed via `/proc/cmdline` and `/etc/default/grub` as of 2026-12-03; `kernel.nmi_watchdog` now reads `1` live, consistent with its removal). No record found of when/why it was dropped — flagged as an observed discrepancy, not explained.
- `skew_tick=1` — staggers per-CPU timer ticks to reduce lock contention spikes
- `rcu_nocbs=0-5,8-13` — offloads RCU callbacks from gaming cores
- `amdgpu.lockup_timeout=10000,2000,2000,2000` — extended GPU ring timeout before reporting lockup
- `amdgpu.timeout_fatal_disable=true` — prevents GPU timeout from triggering fatal reset (allows recovery)
- `split_lock_detect=off` — disables CPU split-lock detection; Unity/IL2CPP games (e.g., Bravely Default) generate thousands of split-lock events/sec causing hard lockups without this
- `amdgpu.dcdebugmask=0x10` — disables Panel Self Refresh (PSR) at the DC layer; fixes flip_done timed out freezes under KWin/Wayland on RDNA3/4 (ongoing regression as of mid-2026)

---

## Gaming Runtime (skadi — renamed from gameperf 2026-07-05)
Steam launch option: `MANGOHUD_CONFIGFILE=~/.config/MangoHud/benchmark.conf mangohud skadi %command%`

`skadi` applies on launch and fully restores on exit (EXIT trap — fires on normal exit, crash, and SIGTERM).

| Setting | Idle | Gaming |
|---|---|---|
| EPP | balance_performance | performance |
| GPU power cap | 304W | 304W |
| GPU profile | BOOTUP_DEFAULT | BOOTUP_DEFAULT |
| bpftune | active | stopped |
| bifrost | running | sleeping |

Source: `~/Projects/skadi/`
Installed: `/usr/local/bin/skadi` (symlinked from `/usr/bin/skadi`)
Sudoers: `/etc/sudoers.d/skadi`

---

## Audio
| Parameter | Value | Notes |
|---|---|---|
| PipeWire quantum | 1024 | Set in `~/.config/pipewire/pipewire.conf.d/10-clock.conf` |
| Sample rate | 48000 (allows 44100, 96000, 192000) | Native rate passthrough to ESS9038Q2M DAC |

---

## Proton / Wine
| Setting | Value | Notes |
|---|---|---|
| Proton version | proton-cachyos-slr | CachyOS Steam Linux Runtime build |
| PROTON_USE_WAYLAND | 1 | Native Wayland driver (winewayland.drv); eliminates XWayland present path instability on RDNA4. Set globally via ~/.config/environment.d/proton-wayland.conf |

---

## Secondary System (AI Container)
The `ai` LXC container shares the GPU for local AI inference (Ollama + bifrostAgent). When gaming:
- Run `bifrost --sleep` to stop the container and free VRAM
- Container idle uses ~0 MB VRAM beyond display compositor baseline (~1.7 GB)
- Devstral 22B loaded: ~15–18 GB VRAM — **must sleep before heavy mod sessions**

---

## Known Issues / Active Workarounds
| Issue | Workaround | Status |
|---|---|---|
| RDNA4 SMU interface mismatch (driver 0x2e vs fw 0x33) | `amdgpu.runpm=0` — disables runtime PM to prevent unsafe power transitions | Active |
| System suspend triggers GPU crash | Suspend disabled at systemd level | Active |
| Unity/IL2CPP split-lock flood → hard lockup (Bravely Default) | `split_lock_detect=off` boot param — disables CPU-level detection entirely | Active — confirmed still present in live cmdline on kernel 7.3.3-1-ymir |

---

## Baseline Measurements
*To be populated — run benchmarks and record here.*

- 3DMark / Unigine results: TBD
- In-game frame times (Fallout 4, other titles): TBD
- Memory latency (likwid-bench): TBD
- Storage sequential / random (fio): TBD

---

## Kernel / Sysctl Configuration

### Memory Management
| Parameter | Value | Notes |
|---|---|---|
| `vm.swappiness` | 150 | >100 = prefer ZRAM compression over evicting file cache; optimal for ZRAM setups |
| `vm.dirty_bytes` | 256 MB | Hard cap on dirty write buffer (byte-based, overrides ratio settings) |
| `vm.dirty_background_bytes` | 64 MB | Background writeback threshold |
| `vm.dirty_writeback_centisecs` | 1500 | Writeback every 15s |
| `vm.page-cluster` | 0 | Read one page at a time from swap — correct for ZRAM (no readahead benefit) |
| `vm.compaction_proactiveness` | 0 | Proactive memory compaction disabled — reduces latency jitter |
| `vm.watermark_boost_factor` | 0 | Watermark boosting disabled — less memory management overhead |
| `vm.watermark_scale_factor` | 10 | Low watermark gap — less aggressive reclaim triggering |
| `vm.vfs_cache_pressure` | 50 | Kernel retains dentries/inodes longer — good for repeated file access |
| `vm.max_map_count` | 1048576 | High limit — required by many games (Star Citizen, modded Bethesda titles) |
| `vm.min_free_kbytes` | 67584 (~66 MB) | Minimum free RAM kept by kernel |

### Transparent Hugepages
| Parameter | Value | Notes |
|---|---|---|
| `transparent_hugepage/enabled` | **madvise** | Apps opt in; avoids compaction pauses during gameplay (Phase 1 confirmed) |
| `transparent_hugepage/defrag` | defer+madvise | Better than `always` defrag — defers compaction work, reduces jitter |
| `khugepaged/scan_sleep_ms` | 10000 | Slow scan interval — less background pressure |

**Tuning note:** `madvise` is commonly recommended for gaming workloads over `always` — lets applications opt in, avoids compaction pauses during gameplay.

### CPU
| Parameter | Value | Notes |
|---|---|---|
| `scaling_governor` | powersave | Correct for AM5 — CPU boosts aggressively regardless; `performance` adds heat with no gain |
| `energy_performance_preference` | balance_performance idle / performance gaming (managed by skadi) | EPP hint to CPU — skadi sets performance on launch, restores on exit |
| CPU boost | enabled | |
| `kernel.numa_balancing` | 0 | Disabled — single NUMA node system, no benefit |
| `kernel.split_lock_mitigate` | 0 | Split lock mitigation off — reduces overhead on legacy workloads |
| `kernel.nmi_watchdog` | **1 live, as of 2026-12-03** (doc previously said 0) | `nowatchdog` was removed from the cmdline at some undetermined point — watchdog is now active. Not re-tuned; flagged as a discrepancy from this doc's original capture. |
| `kernel.sched_autogroup_enabled` | 1 | Task grouping by session — helps desktop responsiveness under load |

### Clock & Timekeeping
| Parameter | Value | Notes |
|---|---|---|
| Clock source | **tsc** | Best option — lowest overhead, most precise |
| CPU idle states | POLL, C1, C2, C3 | C3 available; deeper states = more latency on wakeup |

### IRQ
| Parameter | Value | Notes |
|---|---|---|
| `irqbalance` | **not installed** | Package absent, not merely disabled — IRQs stay on assigned cores |

**Tuning note:** With irqbalance off, game-critical IRQs (GPU, NVMe) may land on any core. Manually pinning them to non-gaming cores (e.g., cores 6–7) is a common low-level optimization.

### Filesystem
| Parameter | Value | Notes |
|---|---|---|
| `vm.vfs_cache_pressure` | 50 | Dentries/inodes cached longer |
| `fs.inotify.max_user_watches` | 524288 | High — required by some game launchers and mod managers |
| NVMe I/O scheduler | kyber | Low-latency scheduler suitable for fast NVMe |
| NVMe readahead | 256 KB (512 sectors) | Persistent via udev rule `/etc/udev/rules.d/60-nvme-readahead.rules`; tested 1024 KB, showed regression in 4K random I/O |

### Security (tuning-relevant)
| Parameter | Value | Notes |
|---|---|---|
| `kernel.randomize_va_space` | 2 | Full ASLR — standard |
| `kernel.perf_event_paranoid` | 2 | Restricts perf events to root — set to 1 if using perf profiling |

---

## Potential Tuning Axes

### Verification / Free Wins
Confirm these before any active tuning — they're either already-on free performance or known issues that would confound measurements.

| # | Item | Notes |
|---|---|---|
| 1 | **Resizable BAR / SAM** | Confirm enabled end-to-end: BIOS Above 4G Decoding + ReBAR enabled + driver recognition; free GPU perf if off |
| 2 | **FCLK / Gear Mode** | At 6000 MT/s confirm Gear 1 (FCLK 2000 MHz, 1:1 ratio); Gear 2 significantly degrades memory latency |
| 3 | **amdpstate driver** | Confirm `amd_pstate` active (not `acpi-cpufreq`); EPP tuning requires it |
| 4 | **fsync** | Confirm fsync active in Proton (not just esync); reduces thread sync overhead |
| 5 | **AMD fTPM stutter** | Known AM5 issue — fTPM causes random ~100ms stutter spikes; check if contributing; mitigation: discrete TPM or disable in BIOS |
| 6 | **Thermal headroom** | Measure CPU package/CCD temps and GPU hotspot under load before raising any power limits |

### Kernel Boot Parameters

| # | Item | Notes |
|---|---|---|
| 7 | **`mitigations=off`** | Disables Spectre/Meltdown/Retbleed patches; meaningful under syscall-heavy workloads (Wine/Proton); acceptable on personal gaming machine |
| 8 | **`threadirqs`** | Makes IRQs threaded; required for effective IRQ affinity pinning |
| 9 | **`skew_tick=1`** | Staggers timer ticks across cores; reduces lock contention |
| 10 | **CPU core affinity (cpuset)** | `gamePerf` moves `system.slice` to non-gaming cores at launch via cpuset cgroups; more flexible than boot-time `isolcpus` — cores are not wasted if the game doesn't fill them |

### CPU / Scheduler

| # | Item | Notes |
|---|---|---|
| 11 | **EPP `balance_performance` → `performance`** | Burst frequency responsiveness on 9800X3D; costs idle power |
| 12 | **BORE scheduler parameters** | CachyOS ships defaults; tunable burst penalty and latency knobs worth investigating for gaming bias |
| 13 | **CPU undervolting (Curve Optimizer)** | PBO CO negative offsets per-core; lower voltage floor = longer sustained boost; conservative on X3D; requires stress testing |
| 14 | **C-state limiting** | Disable C2/C3; reduces wakeup latency at cost of idle power |

### Memory

| # | Item | Notes |
|---|---|---|
| 15 | **Transparent Hugepages `always` → `madvise`** | Well-established Wine/Proton stutter fix; low risk; runtime reversible |
| 16 | **Static hugepages for Wine** | Pre-allocate huge pages for Wine heap; reduces TLB pressure on large game heaps; requires boot-time config |
| 17 | **Memory sub-timings** | Tighten tRCD/tRP/tRAS below CL28 rated; Ryzen 3D sweet spot; BIOS required |

### GPU

| # | Item | Notes |
|---|---|---|
| 18 | **GPU undervolting** | Lower voltage curve via LACT; same clocks at lower power = more thermal headroom for sustained boost |
| 19 | **GPU power cap** | 374W confirmed problematic (thermal throttle + ring gfx timeouts); 304W fixed. SMU mismatch is still unresolved as of kernel 7.3.3 (see `ymir/phases/phase-4-7.3-upgrade.md`) — not yet revisited. |
| 20 | **GPU memory clock floor** | RDNA4 aggressively downclocks VRAM during light load; setting a floor prevents ramp-up stutter |
| 21 | **RADV_PERFTEST flags** | Experimental RDNA4 optimizations via environment variables; track as mesa-git matures |

### Display / Compositor

| # | Item | Notes |
|---|---|---|
| 22 | **Compositor gaming mode / direct scanout** | Disable compositor effects during gaming; enable direct scanout; reduces overhead and latency |
| 23 | **VRR / FreeSync** | Confirm active end-to-end: kernel → compositor → game; free latency win if not fully wired up |
| 24 | **GameScope** | Valve's micro-compositor; VRR, resolution scaling, lower input latency; usable as Steam launch wrapper |

### Translation Layer / Proton

| # | Item | Notes |
|---|---|---|
| 25 | **Proton-GE** | Drop-in replacement with additional patches and codecs; easy first step |
| 26 | **VKD3D-Proton tuning** | RDNA4-specific flags; independent update cadence from Proton itself |
| 27 | **DXVK state cache / async pipeline** | Pre-compiled shader cache reduces in-game compilation stutter; relevant for Bethesda titles |
| 28 | **Custom Proton/Wine** | Compiled with `-march=native` and game-specific patches; stretch goal |

### IRQ / System Overhead

| # | Item | Notes |
|---|---|---|
| 29 | **IRQ pinning** | Pin GPU + NVMe IRQs to non-gaming cores; more effective with `threadirqs` active |
| 30 | **Steam background overhead** | Pause downloads and shader pre-caching during gaming; candidate for gamePerf automation |
| 31 | **USB HID polling rate** | Default 125Hz (8ms); increase to 1000Hz via `usbhid` module param; trivial change |

### Audio

| # | Item | Notes |
|---|---|---|
| 32 | **PipeWire quantum size** | Default quantum can cause audio-induced micro-stutter during gaming; tune for lower latency |

### Storage / Filesystem

| # | Item | Notes |
|---|---|---|
| 33 | **Btrfs mount options** | Confirmed: `noatime`, `compress=zstd:3` (raised from `zstd:1` 2026-07-12 — sda1 subvolumes are SATA SSD, not NVMe; CPU compresses well above the ~550MB/s SATA cap so level 3 costs no real throughput), `space_cache=v2` |
| 34 | **Readahead tuning** | Game asset streaming benefits from larger readahead than kernel default |

### BIOS / Firmware

| # | Item | Notes |
|---|---|---|
| 35 | **AGESA version** | Newer AGESA improves EXPO stability and memory training; check for B650E updates |
| 36 | **PCIe ASPM** | **Applied 2026-06-07.** ASPM L1 was enabled across the full PCIe switch chain to the GPU, causing silent device-lost-from-bus crashes under heavy DX12 load. Fixed via `/etc/tmpfiles.d/pcie-aspm.conf` (policy=performance, disables ASPM) — see `logs/2026-06-07-session.md` and `odin/README.md`. Distinct from the GFXOFF/SMU-mismatch crash cause documented in `ymir`. |
| 37 | **fTPM → discrete TPM or disable** | Addresses fTPM stutter (see Verification section above) |

### Custom Builds

| # | Item | Notes |
|---|---|---|
| 38 | **Custom Mesa** | Compile with `-O3`, LTO, `-march=znver5`; meaningful given RDNA4 driver maturity stage |
| 39 | **Custom kernel** | Clang/LLVM + LTO + PGO; marginal over CachyOS's already-tuned kernel; highest effort, highest maintenance |

### Observability

| # | Item | Notes |
|---|---|---|
| 40 | **Profiling stack** | MangoHud (runtime overlay), `perf stat`, Radeon GPU Profiler, `ftrace` for stutter events; needed to identify actual bottlenecks before tuning blind |

### Game-Specific

| # | Item | Notes |
|---|---|---|
| 41 | **Bethesda / Creation Engine** | Thread count hints, memory allocator settings, cell load behavior via `.ini` tweaks; mod list and script extenders (F4SE/SKSE) significantly shift the perf profile |

### Already Resolved

| # | Item | Notes |
|---|---|---|
| — | **THP defrag** | Already `defer+madvise` — no change needed |
