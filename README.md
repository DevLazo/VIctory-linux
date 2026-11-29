# VIctory-linux

A Linux-only build of [VIctory](https://github.com/Marvisak/VIctory), a D3D12
compatibility layer that runs an Xbox Series title from a dump you made of your
own copy. It runs under **Proton (umu) through Lutris** on an AMD card with
RADV. Windows is not a target: several fixes here assume Wine, and nothing is
tested on Windows.

**This repository contains no game files, code or assets.** You need your own
copy of the game. It is not affiliated with or endorsed by the game's developer
or publisher.

Lineage: Marvisak/VIctory → avatarmanz/VIctory-7900XTX (gone) →
[Beqren/VIctory-7900XTX](https://github.com/Beqren/VIctory-7900XTX) branch
`linux-proton` → this. The upstream README is kept in
[docs/README-upstream.md](docs/README-upstream.md).

## Where it stands (2026-11-29)

One machine: CachyOS, Ryzen 7 5800X3D, Radeon RX 6800 XT 16 GB, 31 GB RAM
(+ zram), Mesa/RADV 26.3.1, Proton Experimental 11.0-20261112 with the patches
below.

| Scene | fps | ms a frame |
|---|---|---|
| Menus, videos, loading | 30 | 33 |
| Light views (~1,600 draws) | 17-18 | 55-58 |
| Typical world (~5-7k draws) | 11-12 | 84-91 |
| Heavy views (~9-12k draws) | 10-11 | 90-110 |
| Heavy views before the slot fixes | 3-4 | 260-390 |
| Ray tracing on (`VICTORY_BVH_BUILDER=1`) | 1-2 | 600-860 |

How it got here, in-world median fps on the same machine:

| Step | fps |
|---|---|
| First launch under Proton | ~3 |
| Lutris env from `play.ps1` + pipeline wait settings | 10-11 |
| vkd3d-proton master (dxil-spirv fix: 6 compute pipelines no longer crash) | ~16 in light scenes |
| linux-proton branch (skin, faces) on stock wineserver, long session | ~4.7 |
| + view-tree wineserver | 10.6 |
| + descriptor slot fixes (this repo) | heavy views 3.4 → 10-11, no popping |
| + VirtualQuery placeholder patch | light views 17.3 → 18.1 |

The frame is CPU-bound on one thread: `victory-submit` is busy for nearly the
whole frame, while the card is about 55 % busy. Most of that thread's time is
refreshing the host copies of title memory (watching for writes, copying
~50-120 MB a frame) and waiting for the helpers that do it.

### Known problems

- Multi-coloured artifacts on bright lights and glass (in every build so far).
- Dark interiors: ray tracing is off; `VICTORY_AMBIENT=0.8` stands in for it.
- Rarely, a freeze of ~30 s, after which the title's own watchdog ends the game
  (seen twice, while driving). Cause unknown.
- VRAM fills up after ~15 minutes; vkd3d then puts some heaps in system memory.
- The first launch after a new build or driver stutters for a few minutes while
  pipelines are made; later launches load them.

## What this repo changes

On top of Beqren's `linux-proton` branch (which already fixes missing skin,
still faces and the compute pipelines under Wine):

1. **Pipeline library under vkd3d-proton** (`pipeline/library.rs`): the empty
   library is created with a null blob. The `windows` crate passes a dangling
   non-null pointer for an empty slice, which vkd3d-proton refuses with
   `E_INVALIDARG`, so no pipelines were kept between launches.
2. **Descriptor slot search** (`descriptor/host.rs`): the dynamic slots' taken
   flags are a bitset searched 64 slots at a time. The old slot-by-slot search
   under one lock cost 1.3-1.9 s of thread time a frame in heavy views.
3. **Slots given back when the card has run a flight** (`list.rs`
   `tables_landed`, called from both landing paths in `host.rs`). They used to
   wait for `VICTORY_BURY_LAG` (64) more submissions, about three frames; heavy
   views then ran the pool out, and 1,000-2,000 tables a frame were refused and
   their draws dropped (things popping in and out).
4. **Vec reservations** in the submit path (`host.rs`, `host/card_steps.rs`).
5. **Safer stack unwinding** (`victory-loader/src/crash.rs`): the profiler no
   longer crashes when it unwinds a thread stopped inside Wine.

## Setup

### Proton

Proton Experimental (via umu) with two patches, in a **copy** of Proton so
Steam's own stays untouched:

- [`patches/wine-server-view-tree.patch`](patches/wine-server-view-tree.patch):
  the wineserver keeps memory views in a tree (Wine bug 60868, from
  CachyOS/wine-cachyos). This alone took the world from ~4.7 to ~10.6 fps.
- [`patches/wine-ntdll-virtualquery-placeholder.patch`](patches/wine-ntdll-virtualquery-placeholder.patch):
  `VirtualQuery` on a free placeholder answers without walking every page under
  Wine's memory lock. Same answers, a few percent faster.

Build both from the exact Wine commit of the Proton you use (Proton
Experimental 11.0-20261112 = `ValveSoftware/wine@5b557605`): `autoreconf -fi`,
`tools/make_specfiles`, `tools/make_requests`, configure 64-bit, then
`make server/wineserver dlls/ntdll/ntdll.so`. Copy Proton, replace
`files/bin/wineserver` and `files/lib/wine/x86_64-unix/ntdll.so`, and add a
`compatibilitytool.vdf`. The wineserver and Proton must match, so never run the
same prefix with stock Proton while the game runs.

Do not use GE-Proton11-12 (RADV crashes on a mesh pipeline), and do not set
`PROTON_USE_WINED3D`.

### vkd3d-proton

Proton 11.0-20261112's vkd3d-proton ships a dxil-spirv with an infinite
recursion that kills six of the title's compute pipelines. Build vkd3d-proton
master (≥ `71cae091`, dxil-spirv ≥ `b540c8a2`), 64-bit, and put `d3d12.dll` and
`d3d12core.dll` next to `victory.exe` with
`WINEDLLOVERRIDES=d3d12,d3d12core=n,b`. Drop them once Proton ships the fix.

### Build

```
cargo xwin build --target x86_64-pc-windows-msvc --release -p victory
```

Copy `target/x86_64-pc-windows-msvc/release/victory.exe` (and `.pdb`) outside
the source tree; Victory refuses to keep its cache inside it. The `diag` profile
with `--features diagnostics` adds the profiler (`VICTORY_PROFILE`) and stack
dumps (`VICTORY_STACKS`).

### Lutris

Executable: create a `run.bat` file next to `victory.exe` (Lutris does not capture the
Windows console, so the log goes to a file):

```
@echo off
cd /d C:\avatarmanz
victory.exe run C:\GTAVI\game_scarlett_master.exe --execute > C:\avatarmanz\victory-log.txt 2>&1
```

Environment:

```
VICTORY_TEXTURE_NO_WAIT=1     VICTORY_RELAY=2            VICTORY_WIDE_BACK=1
VICTORY_CARD_REHASH_RUNS=1    VICTORY_JOIN_COPIES=1      VICTORY_INDIRECT_WINDOW=1
VICTORY_RELAY_COPY=1          VICTORY_CARD_STEPS=2       VICTORY_INDIRECT_BATCH=2
VICTORY_MAP_THREADS=1         VICTORY_TITLE_PRIORITIES=0 VICTORY_CARD_AWAKE=1
VICTORY_SHOW_AFTER=1          VICTORY_AMBIENT=0.8        VICTORY_D3D12_DRED=light
VICTORY_SKIP_PIPELINES=none   VICTORY_THIN=1             VICTORY_JOIN_PARTS=8
VICTORY_UPLOAD_AHEAD=1        VICTORY_PIPELINE_WAIT_MS=100
VICTORY_PIPELINE_GATE_S=0     VICTORY_MEMORY_MAP=0
VICTORY_DISPLAY_MODE=2560x1440   (render size; costs no fps, the CPU is the limit)
MESA_SHADER_CACHE_DIR=<a persistent folder>   MESA_SHADER_CACHE_MAX_SIZE=20G
WINEDLLOVERRIDES=d3d12,d3d12core=n,b
```

Optional: frame generation with lsfg-vk works (`LSFGVK_PROFILE=<a profile for
victory.exe>`). MangoHud then shows the real frame rate, not the generated one.

## Things tried that did not help

| Change | Result |
|---|---|
| `VICTORY_CARD_BUFFERS_MIN_MB=1` | 8.8 → 6.6 fps |
| `VICTORY_TEXTURE_ROOM_PERCENT=80` | worse pop-in, more system-memory use |
| `VICTORY_INPLACE` | the GPU cannot read views of sections in place under Wine |
| Telling the layer about placeholders (`MemoryRegionInformationEx` in ntdll) | better image, about half the fps |
| `RUST_MIN_STACK` for the crashing pipelines | the crash was in dxil-spirv |
| Ray tracing | 1-2 fps, GPU-bound |
| Raising `VICTORY_DYNAMIC_SLOTS` | the heap is already at its limit |

## License

GPL-3.0, as upstream ([LICENSE](LICENSE)).
