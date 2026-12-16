# Skyloft Outfit

A lightweight, asset-free ExeFS code mod for *The Legend of Zelda: Skyward Sword HD* (Nintendo Switch) that lets Link wear his **Skyloft costume** instead of the Green Hero Tunic throughout the game — without RomFS asset swaps, save edits, or touching story progression flags.

## About
I think Link's original Skyloft outfit has a much more interesting design than the plain old green tunic. I understand why Nintendo included the classic tunic, given that Skyward Sword is the first game in the timeline, but its style feels outdated and better suited for a traditional medieval setting. In fact, being able to change outfits freely is easily one of the most beloved features of Breath of the Wild.

## Warning
The mod wasn't tested during history gameplay and for emulators even if it was targeted for them, please report bugs by opening issues or on gamebanana comments. Feel free to leave a feedeback.

## Features
- **ExeFS-only (4-byte patch):** No external RomFS models or textures required.
- **Story & Save Safe:** Never modifies Storyflag `0x24` ("Hero's Clothes obtained") in RAM or save data, so NPC dialogue, Knight Academy events, and story triggers work normally.
- **Silent Realm Preserved:** Keeps Link's Silent Realm (`PLSiren`) appearance intact.
- **Matching Map & HUD Icons:** Automatically shows Link's Skyloft icon on the World Map and HUD.

## Supported Versions
| Game | Title ID | Version | NSO Build ID | Source Patch | Compiled IPS32 |
|---|---|---|---|---|---|
| The Legend of Zelda: Skyward Sword HD | `01002DA013484000` | **1.0.1** | `5441AF3C89F97E1D25A8CCF14C742BF82336D8A8` | [src/1.0.1.pchtxt](src/1.0.1.pchtxt) | [5441AF3C89F97E1D25A8CCF14C742BF82336D8A8.ips](bin/atmosphere/exefs_patches/SkyloftSkin/5441AF3C89F97E1D25A8CCF14C742BF82336D8A8.ips) |
| The Legend of Zelda: Skyward Sword HD | `01002DA013484000` | **1.0.0** | `D824D4B1BBD45D03668380D6D041BA4CA00A64FF` | [src/1.0.0.pchtxt](src/1.0.0.pchtxt) | [D824D4B1BBD45D03668380D6D041BA4CA00A64FF.ips](bin/atmosphere/exefs_patches/SkyloftSkin/D824D4B1BBD45D03668380D6D041BA4CA00A64FF.ips) |

## Installation

### Nintendo Switch (Atmosphère — Drag & Drop)
1. Copy the `atmosphere/` folder directly onto the root of your Switch SD card (merging folders).
   - Both **1.0.1** and **1.0.0** `.ips` patches are included under `/atmosphere/exefs_patches/SkyloftSkin/`; Atmosphère automatically loads the one matching your installed game version.
2. Reboot / launch *Skyward Sword HD*.

### Ryujinx
1. Right-click *The Legend of Zelda: Skyward Sword HD* in Ryujinx -> **Open Mods Directory**.
2. Create a subfolder: `SkyloftSkin/exefs/`.
3. Copy the `.pchtxt` file(s) from `src/` (or the `.ips` file(s) from `bin/atmosphere/exefs_patches/SkyloftSkin/`) into `SkyloftSkin/exefs/`.
4. Launch the game.

## How It Works
In `dAcPy_c::createHeap` (`0x7100ab12d4` in v1.0.1 / `0x7100ab1334` in v1.0.0), Link's visual outfit index (`player->mModelType` at `+0x1a2b`) is chosen as:
- `2` (`Sl` / `Sl_head` / `Sl_face` / `Sl_hands`) when in the Silent Realm (`PLSiren` loaded).
- `1` (`pl_body` / `pl_head` / `al_face` / `pl_hands`) when Storyflag `0x24` is `0` (Skyloft costume).
- `0` (`al` / `al_head` / `al_face` / `al_hands`) when Storyflag `0x24` is nonzero (Green Hero Tunic).

This mod replaces a single conditional branch (`0x00AB1930` in v1.0.1 / `0x00AB1990` in v1.0.0) from `b.eq` to unconditional `b` (bytes `40110154` -> `8A080014`), unconditionally taking the Skyloft costume branch (`mModelType = 1`) whenever Link is not in the Silent Realm.
