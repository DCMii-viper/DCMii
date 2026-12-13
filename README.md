# DCMii F-16 Sufa Mod for DCS World

**Current version: V5.2.0** · Unofficial community project for DCS World · Made by the DCMii Modding Team (Digital Combat Mod Integration Intelligence)

> ### Download, installation guide and support: **[dcmii.de](https://dcmii.de)**
> The **DCMii Installer** is available on the **[DCMii Discord](https://discord.gg/3cS3ACjEs)** and in the **[Google Drive folder](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing)** (too large for GitHub). This repository contains the PDF documentation, README and LICENSE.
>
> **[Website](https://dcmii.de)** · **[Download & install](https://dcmii.de/download)** · **[Discord](https://discord.gg/3cS3ACjEs)** · **[Changelog](https://dcmii.de/changelog)** · **[FAQ](https://dcmii.de/faq)**

The DCMii F-16 Sufa Mod brings ten F-16 variants to DCS World, including the F-16I Sufa, the F-16D Barak and the USAF F-16D Block 40/42/50/52, with a two-seat pilot/WSO multicrew system, visible crew figures, native DTC support, the native AN/AAQ-33 Sniper ATP, a reworked CFT fuel system, a full standalone weapon lineup and Helios support. It is based on the **IDF Mods Project** F-16 mod, which the DCMii team has overhauled, substantially extended and fixed.

> **Requirement:** DCS World **2.9.33** with the official **DCS: F-16C Viper** module.

## What's new in V5.2.0

- **Choose your own F-16** — the new DCMii Installer has an **Aircraft options** card with one tile per aircraft, applied with every install or update or right away with **Apply options**. Other players see your aircraft with their own choice.
- **F-16C Center Pedestal Display on / off** — off gives ED's standard center pedestal (ADI, HSI, standby instruments) instead of a dark CPD; the AN/ALQ-213 panel stays.
- **WarHUD on five more airframes** — besides the Block 40 / 42 now also the **F-16C Block 50**, **F-16D Block 50 / 52** (incl. NS) and **Barak 40**, each with the AN/AAQ-13 FLIR / TFR pod; chosen per aircraft in the Installer.
- **Rafael Derby and I-Derby ER** — new BVR missiles with their own models and live DLZ, wherever an AIM-120C may hang; OSB 6 cycles C-5 → C-8 → D-3 → DERBY → DERBY-ER.
- **Multicrew & fixes** — horizontal-stabilizer sync for smooth `R` handovers, CMS / CMDS / jettison on all two-seaters with ALQ-213 or ASPIS II, ALQ-213 DTC programs (MAN 1–6) on the two-seaters, crash fix for a second flight in a different two-seater, SMS sync and data link with DCS outside Program Files.
- **Cockpit & exterior** — Sufa-style side consoles in the F-16I front cockpit, symmetric GE nozzle petals.
- **Delivery** — about 1 GB, **only through the new DCMii_Installer.exe** (the previous Installer stays on V5.1.0).

Full details: [V5.2.0 Changelog](V5.2.0_Changelog.pdf) · [dcmii.de/changelog](https://dcmii.de/changelog)

### V5.1.0 highlights

- **DCS 2.9.33 & F16V-PoBit V3.1** — full compatibility with the current DCS build and the integrated F16V-PoBit V3.1 core (FCR ECM status readout, improved SDB PRE target handling, SPI and TGP stability fixes, display brightness persistence, Scorpion HMD DLZ refinements).
- **New weapons** — **AGM-88J SiAW** (stations 3, 4, 6, 7), **AGM-158 JASSM** and **GBU-54 LJDAM** (single and BRU-57) across all ten variants.
- **Performance** — 3.25 GB less VRAM through BC7 texture recompression, HUD-repeater auto-pause in singleplayer while sitting in the front seat, and a lock-free shared-memory link between the multicrew scripts (no more per-frame disk writes).
- **Deeper multicrew sync** — live fuel (incl. air-to-air refueling, all 48 tank combinations), DED pages and inputs, Data Cartridge waypoints and SMS / inventory counts are synchronized between both seats; smoother canopy, throttle and rotary-switch sync; rear-seat RWR power restored.
- **Exterior & cockpit** — new 4K F110-GE-129 engine texture, livery custom args to hide the drag-chute ECM pods, flush TGP pylon on the GE two-seaters, restored JHMCS visor housing, Helios double-image fix (by ÇAKIR), AN/ALR-93 threat audio.

V5.1.0 details: [V5.1.0 Changelog](V5.1.0_Changelog.pdf)

Earlier releases: [V5.0.0 Changelog](V5.0.0_Changelog.pdf) · [all releases on dcmii.de](https://dcmii.de/changelog)

## Aircraft

| Variant | Seats | Notes |
| --- | --- | --- |
| F-16CM Block 50 | 1 | Center Pedestal Display (CPD) or ED standard pedestal (Installer option), AN/ALQ-213 EWMS, sharper HUD/HMD; optional WarHUD |
| F-16D Block 40 | 2 | USAF, GE engine (Big Mouth), no CFT, ALR-56M RWR; optional WarHUD and AN/AAQ-13 |
| F-16D Block 42 | 2 | USAF, P&W engine (Small Mouth), no CFT, ALR-56M RWR; optional WarHUD and AN/AAQ-13 |
| F-16D Block 50 | 2 | Dorsal spine, GE engine (Big Mouth), ALR-56M RWR, AN/ALQ-213 EWMS; optional AN/ALR-93 and WarHUD |
| F-16D Block 50 NS | 2 | No spine, GE engine (Big Mouth), ALR-56M RWR, no rear HUD repeater; optional AN/ALR-93 and WarHUD |
| F-16D Block 52 | 2 | Dorsal spine, P&W engine (Small Mouth), ALR-56M RWR, AN/ALQ-213 EWMS; optional AN/ALR-93 and WarHUD |
| F-16D Block 52 NS | 2 | No spine, P&W engine (Small Mouth), ALR-56M RWR, no rear HUD repeater; optional AN/ALR-93 and WarHUD |
| F-16D Barak 30 | 2 | Israeli two-seater, GE engine (Big Mouth), IDF RWR; no rear HUD-repeater camera |
| F-16D Barak 40 | 2 | Israeli two-seater, GE engine (Big Mouth), IDF RWR; no CFT; optional WarHUD |
| F-16I Sufa | 2 | Sufa cockpit with Sufa-style side consoles, P&W engine (Small Mouth), Sufa-style RWR, CFT options; optional AN/AAQ-13 |

## Key features

- **Multicrew:** pilot and WSO in one aircraft, synchronized cold start, Request Control (`R` in multiplayer), shared mission systems, jettison and horizontal-stabilizer sync and a rear-cockpit HUD-repeater camera on supported variants.
- **Native DTC:** DCS Data Transfer Cartridge support on all variants.
- **Native AN/AAQ-33 Sniper ATP:** selectable separately from the Litening pod.
- **Avionics and cockpit:** Sufa-style RWR, round ALR-56M RWR on USAF two-seaters, AN/ALQ-213 EWMS, optional AN/ALR-93 (ASPIS II), HSD moving map, sharper HUD/HMD lines, CPD (or ED standard pedestal) in the F-16CM, and optional WarHUD + AN/AAQ-13 FLIR / TFR chosen per aircraft in the Installer.
- **Standalone weapons and fuel:** built-in GBU-39/53 SDB, GBU-54 LJDAM, GBU-62 LJDAM-ER, AGM-88E HARM, AGM-88J SiAW, AGM-158 JASSM, AGM-154 A/B/C JSOW, SPICE-2000, Python-5, AIM-120 B/C-5/C-8/D-3, Rafael Derby / I-Derby ER and AIM-7M Sparrow with no global DCS overrides, plus realistic two-seat and CFT fuel handling.
- **Helios:** DED and RWR exports from all four cockpits without double images.

### Controls

| Key | Function |
| --- | --- |
| `9` / `0` | Singleplayer: select the pilot (`9`) or WSO (`0`) seat |
| `R` | Multiplayer: request flight control without changing seats |
| `RShift+P` | Show or hide the pilot and WSO figures |
| `V` | Toggle the helmet visor |

A full overview is on [dcmii.de/features](https://dcmii.de/features).

## Download

| Option | What it is |
| --- | --- |
| **DCMii Installer** (`DCMii_Installer.exe`) | **Recommended.** Downloads and installs DCMii in one step and keeps it up to date. Get it on the [DCMii Discord](https://discord.gg/3cS3ACjEs) or in the [Google Drive folder](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing). |
| **[Google Drive](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing)** | The installer, the Zstandard archives for manual installation, documentation, README and LICENSE. |
| **[dcmii.de/download](https://dcmii.de/download)** | Step-by-step guide for both ways. |
| **[Releases](https://github.com/DCMii-viper/DCMii/releases)** | Release history. |

**Verify your download:** only download DCMii from the links above. To check that your copy is genuine and unmodified, run `Get-FileHash .\DCMii_Installer.exe -Algorithm SHA256` in PowerShell and compare it against the hash published on the [DCMii Discord](https://discord.gg/3cS3ACjEs).

**Archives (manual installation)**

| Archive | Required | Contents |
| --- | --- | --- |
| `V5.0.0 DCMii-Project-Core` (Zstandard) | Yes | `DCS_ROOT` folder (four OvGME packages) and `SAVED_GAMES` folder (multicrew scripts: `DCMII_MC_V3` and `Hooks`) |
| `V5.0.0 DCMii-Project-Liveries` (Zstandard) | No | `F-16C_50`, `F-16D_50`, `F-16D_50_NS`, `F-16D_52` and `F-16D_52_NS` livery folders |

## Installation

Close DCS before installing or updating. Coming from V4.3.x or earlier: disable and remove all previous DCMii packages in OvGME first (including the retired separate weapon packages).

### Option 1 — DCMii Installer (recommended)

1. Run the **new** `DCMii_Installer.exe` with DCS closed. It needs no installation of its own.
2. Choose **Normal install** (the installer manages DCMii itself, no OvGME needed) or **OvGME install** (the DCS packages go into your OvGME mods folder and you enable them in OvGME).
3. Check the folders: the DCS World folder (or the OvGME mods folder) and your Saved Games profile are found automatically; otherwise use **Browse…**.
4. Tick the packages you want. The DCMii core (`DCMii-F-16-Project`, `DCMii-PW-229 Sounds-Project` and crew scripts) is required; `DCMii-WARHUD-Project`, `DCMii-ALR93-Project` and the liveries are optional.
5. Click **Install selected**. The installer displays the required download and disk space before starting, and installs the V5.0.0 base plus all updates up to V5.2.0.
6. Check the **Aircraft options** card: CPD or standard pedestal for the F-16C, and which aircraft get the WarHUD + AN/AAQ-13 (the tiles appear while `DCMii-WARHUD-Project` is selected). Change it any time with DCS closed via **Apply options**.

Already on V5.0.x or V5.1.0? Download the **new** `DCMii_Installer.exe` (the previous Installer stays on V5.1.0 and shows "No update available"), click **Update** — it downloads only the V5.2.0 update (about 1 GB) — and then check the Aircraft options. Unchanged packages are not rewritten. **Disable** and **Uninstall** restore your original files.

### Option 2 — Manual installation with OvGME (V5.0.0 base)

> **Note:** Google Drive provides the full **V5.0.0** archives. The V5.1.0 / V5.2.0 updates are too complex to apply by hand and are delivered **only through the DCMii Installer**. A purely manual installation therefore runs V5.0.0 — and in multicrew both crew members need the same version. OvGME users who want V5.2.0 can use the installer's **OvGME install** mode.

1. Download the V5.0.0 Zstandard archive(s) from the [Google Drive folder](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing) and extract them (Windows 11 extracts Zstandard archives natively, or use 7-Zip ZS / PeaZip / WinRAR). Inside `V5.0.0 DCMii-Project-Core`, `DCS_ROOT` and `SAVED_GAMES` are regular folders — no nested archives to unpack.
2. Put the four package folders from `DCS_ROOT/` side by side into your OvGME repository (DCS-root profile). Do not merge them together.
   ```
   DCS-Mods/   (example OvGME repository)
   ├── DCMii-F-16-Project            required
   ├── DCMii-PW-229 Sounds-Project   required
   ├── DCMii-WARHUD-Project          optional
   └── DCMii-ALR93-Project           optional
   ```
3. With DCS closed, enable `DCMii-F-16-Project` and `DCMii-PW-229 Sounds-Project` in OvGME, plus `DCMii-WARHUD-Project` and/or `DCMii-ALR93-Project` if desired.
4. Copy the `Scripts` folder from `SAVED_GAMES/` into the Saved Games profile your DCS actually uses (for example `Saved Games/DCS` or `DCS.openbeta`), merging with existing `Scripts` and `Hooks` folders and replacing old DCMii files when asked. Afterwards this must exist — watch out for a `Scripts/Scripts` nesting:
   ```
   Saved Games/DCS/Scripts/
   ├── DCMII_MC_V3/        multicrew transport
   └── Hooks/
       └── DCMII_MC_Role.lua
   ```
5. Optional: extract `V5.0.0 DCMii-Project-Liveries` into `Saved Games/DCS/Liveries`. The aircraft folders sit directly inside the archive.

> **Pobit F16V mod:** DCMii contains the F16V files it needs (F16V-PoBit V3.1 core). Do not install Pobit's F16V mod on top — its installer writes into the DCS folder and overwrites DCMii files.

Step-by-step guide: [dcmii.de/download](https://dcmii.de/download#install)

**Documentation (V5.2.0):**

- [Installation Instructions](V5.2.0_Installation_Instructions.pdf) — Part 1: DCMii Installer & aircraft options · Part 2: manual OvGME installation
- [Beginner's Guide](V5.2.0_Beginners_Guide.pdf)
- [Feature Reference](V5.2.0_Feature_Reference.pdf)
- [Changelog V5.2.0](V5.2.0_Changelog.pdf) · [V5.1.0](V5.1.0_Changelog.pdf) · [V5.0.0](V5.0.0_Changelog.pdf)

## Multiplayer

Both crew members need the same DCMii version (V5.2.0 via the DCMii Installer), including the matching Saved Games scripts (`Scripts/DCMII_MC_V3` and `Scripts/Hooks/DCMII_MC_Role.lua`), and a server that supports the mod; for the shared aircraft both should pick the same WarHUD option. Some servers reject modified DCS-root files through integrity checks.

**Confirmed server:** Pixel Storm.

In multicrew, pilot and WSO must each request and complete rearm and refuel on their own client.

The leg kneeboard uses the DCS ownship export. On servers that do not allow it, the sheet may stay dark until the kneeboard is opened; the crew figures work normally.

## Known issues

- F-16C with the CPD switched off: the CPD shape can still be seen through the canopy from outside.
- No CPD for the Block 50 / 52 two-seaters in this release.

## Known limits

Intentionally not synchronized between the seats: TGP/FCR cursor and target lock, the underlying native INS alignment, threat display and CMDS/ECM states, and IFF codes.

The night-vision and FLIR shader changes apply to all aircraft in DCS while the core package is enabled. All DCMii weapons are standalone and do not replace stock DCS weapons for other aircraft.

## Community and support

- **Website:** [dcmii.de](https://dcmii.de)
- **Discord:** [discord.gg/3cS3ACjEs](https://discord.gg/3cS3ACjEs) — downloads, support tickets, release announcements
- **YouTube:** [@viper-spike](https://www.youtube.com/@viper-spike)

For support, open a ticket on Discord and include your DCS version, aircraft variant, a description of the problem and your `dcs.log` if possible. The DCMii Installer writes its own log (**Open log** in the installer).

## Credits

- **IDF Mods Project** — original F-16I Sufa / F-16D mod base and aircraft variants
- **Kaiqi / Pobit** — F16V-PoBit Core V3.1 (CPD, GBU-39/53, GBU-54, GBU-62, AGM-88E/J, AGM-158, WarHUD, AN/AAQ-13, AN/ALQ-213, AN/ALR-93)
- **Roughmaster** — Hellenic Air Force liveries
- **Crash** — Bulgarian Air Force liveries
- **DCMii Modding Team** (viper.spike) — overhaul, multicrew system, standalone weapons, CFT fuel system, exterior and cockpit rework, Installer and packaging
- **itsTomK1** — contributions
- **ÇAKIR** — Helios double-image fix
- **Pixel Storm team** — support for multiplayer development
- Everyone who submitted bug reports and feedback

This list is not exhaustive. Other original contributors keep the credit for their respective models, textures, scripts, liveries, code and tools. Existing credits, copyright notices and license information supplied with the original projects and assets must be retained. Credit for one person's work must never be assigned to someone else.

## Usage and license

Please read [LICENSE.md](LICENSE.md) before using or modifying project files. In short:

- Personal use and private modifications are permitted where the relevant rights holders allow them.
- Do not reupload, redistribute or publish this mod or modified versions without the necessary written permissions.
- Do not present this project or someone else's contributions as your own.
- Keep all existing copyright notices and creator credits intact.

Permission from one contributor does not grant rights over materials owned by other contributors.

## Disclaimer

This is an **unofficial** community modification for DCS World. It is not affiliated with or endorsed by **Eagle Dynamics**. DCS World, the DCS: F-16C Viper and all third-party content belong to their respective owners. The mod is provided as is, without warranty, to the extent permitted by law.
