# Sonic Advance 2 — Dedicated PSP Launcher

A single-game launcher for **Sonic Advance 2** (GBA) on the Sony PSP. It wraps a
tuned TempGBA core with automatic ROM detection, a Sonic-styled splash screen,
battery saves and native PSP save slots. There is no emulator menu in normal
play: put the ROM in `rom/`, launch the EBOOT, and the game boots.

> This project contains **no game ROM and no BIOS**. You must supply your own
> legally obtained dumps.

## Features

- **Automatic ROM detection.** Scans the launcher folder and `rom/`, accepts
  USA `A2NE`, Europe `A2NP` and Japan `A2NJ`, then falls back to the
  `SONIC ADVANCE` title and a 16 MB size check for translations and ROM hacks.
- **Flash saves.** Sonic Advance 2 uses a 64 KB Flash chip (SST39VF512 on the
  European cartridge). `A2NE`/`A2NP`/`A2NJ` are forced to Flash 64 KB; other
  builds fall back to the ROM's own save-type detection.
- **Native PSP save slots.** Five slots named `SONICADV2000` … `SONICADV2004`
  with the title **Sonic Advance 2**, plus a live screenshot thumbnail.
- **Battery saves and save states.** Ordinary `.sav` files live in `SAVES/`;
  quick states live in `STATES/`.
- **Dedicated input layout.** `○` = A, `✕` = B, `L`/`R`/`START`/`SELECT`/D-Pad
  unchanged. `△` and `□` are forced off in every build, even if an old
  `tempgba.cfg` contains a different mapping.
- **Full-screen 480×272 output.** Nearest-neighbour scaling, with an optional
  uniform 1.7× mode via `SELECT + RIGHT`.
- **Fast forward.** `SELECT + R` toggles an uncapped run mode.
- **HOME and sleep support.** Exit to the XMB without corrupting saves; the
  emulator survives suspend/resume.

## Requirements

- A PSP (tested on PSP-1000) with custom firmware.
- Your own legally obtained **Sonic Advance 2** ROM:
  - USA `A2NE`, Europe `A2NP` or Japan `A2NJ` (16 MB);
  - a translation or hack with the `SONIC ADVANCE` title or a 16 MB size.
- Your own legally obtained **16 KB GBA BIOS** (`gba_bios.bin`).

## Installation

Copy the release folder to:

```text
ms0:/PSP/GAME/SonicAdvance2/
├── EBOOT.PBP
├── gba_bios.bin
├── dir.ini
├── ICON0.PNG
├── PIC1.PNG
└── rom/
    └── <your game>.gba
```

The launcher also accepts a ROM next to `EBOOT.PBP`. Any `*.gba` filename works.
`SAVES/`, `STATES/`, `SNAPS/` and `CONFIG/` are created on first launch.

## Controls

| PSP | GBA / action |
|---|---|
| D-Pad | GBA D-Pad |
| `○` | GBA `A` |
| `✕` | GBA `B` |
| `L` / `R` | GBA `L` / `R` |
| `START` | GBA `START` |
| `SELECT` | GBA `SELECT` |
| `□` | Unbound in this build |
| `△` | Unbound in this build |
| `SELECT` + `L` | Native PSP **save** dialog |
| `SELECT` + `D-Pad Down` | Native PSP **load** dialog |
| `SELECT` + `R` | Toggle fast forward |
| `SELECT` + `D-Pad Right` | Toggle full-screen / uniform scaling |
| `HOME` | Exit to the XMB |
| `POWER` switch | Suspend / resume |
| `✕` or `START` on the splash | Skip the intro |

The analog nub is disabled by default; use the D-Pad. Triangle and Square are
intentionally unbound in the dedicated builds; the GBA controls above and the
`SELECT` shortcuts remain fully available. The launcher overrides any saved
mapping for those two buttons after loading `tempgba.cfg`, so an old config
file cannot restore them.

## Saves

- **Battery save:** `SAVES/<rom-name>.sav`, compatible with other GBA emulators.
- **PSP save slots:** `ms0:/PSP/SAVEDATA/SONICADV2000/` …
  `SONICADV2004/`. Each slot stores a compressed state in `DATA.BIN` and a
  `PIC1.PNG` screenshot.
- **Quick state:** `STATES/_sonic_native.svs` is used internally by the native
  save dialog.

## ROM validation

The launcher scores candidates in this order:

1. exact cartridge code **`A2NE`** (USA), **`A2NP`** (Europe) or **`A2NJ`**
   (Japan);
2. title containing **`SONIC`** and **`ADVANC`**;
3. file size **16 MB**.

A file with no match is rejected. The built-in diagnostic module (`make` in the
project root) prints the detected code, title, checksum status and size.

## Building from source

Set `PSPDEV` and make sure `psp-gcc`, `psp-prxgen` and `pack-pbp` are in `PATH`.

```sh
# Playable launcher (TempGBA core)
make -C vendor/TempGBA -j4
cp vendor/TempGBA/EBOOT.PBP EBOOT.PBP

# Optional: ROM-check diagnostic (separate EBOOT)
make -j4
```

The playable binary is `vendor/TempGBA/EBOOT.PBP`. The root `make` builds the
small diagnostic module and overwrites `EBOOT.PBP`, so copy the vendor EBOOT
again after building the diagnostic.

## Icons

Replace the placeholders with your own art:

- `ICON0.PNG` — **144 × 80**, PNG, 24-bit RGB;
- `PIC1.PNG` — **480 × 272**, PNG, 24-bit RGB.

The same files are used by the vendor build (`vendor/TempGBA/res/`). The native
save icon is embedded in `vendor/TempGBA/src/savedata_icon.h`; if you change
`ICON0.PNG`, regenerate that header or the save dialog will keep the old icon.

## Repository layout

```text
SonicAdvance2Launcher/
├── EBOOT.PBP              playable launcher
├── dir.ini                runtime folders
├── ICON0.PNG / PIC1.PNG   XMB art
├── src/main.c             ROM-check diagnostic
├── vendor/TempGBA/        emulator core and playable build
└── rom/                   put your ROM here
```

## Troubleshooting

| Symptom | Fix |
|---|---|
| “No Sonic Advance 2 ROM found” | Put a `.gba` file in `rom/` or next to `EBOOT.PBP`. |
| Black screen after the splash | Check `gba_bios.bin` is exactly 16 384 bytes. |
| Save dialog shows an old slot | Delete `ms0:/PSP/SAVEDATA/SONICADV2000`…`2004` and retry. |
| Game saves do not persist | Make sure `SAVES/` is writable; use the native save dialog for PSP slots. |

## Credits and legal

- **TempGBA / gpSP** — emulator core, GPL.
- **Sonic Advance 2** — © SEGA. All game assets, characters and trademarks
  belong to SEGA.
- This launcher is an unofficial wrapper and is not affiliated with SEGA.
  It ships without a ROM or BIOS; use only dumps you are legally entitled to.
