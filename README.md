# DCMii F-16 Sufa Mod for DCS World

**Current version: V4.3.0** · Unofficial community project for DCS World · Made by the DCMii Modding Team (Digital Combat Mod Integration Intelligence)

> ### Download, installation guide and support: **[dcmii.de](https://dcmii.de)**
> The **DCMii Installer** is available on the **[DCMii Discord](https://discord.gg/3cS3ACjEs)** and in the **[Google Drive folder](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing)** (too large for GitHub). This repository contains the PDF documentation, README and LICENSE.
>
> **[Website](https://dcmii.de)** · **[Download & install](https://dcmii.de/download)** · **[Discord](https://discord.gg/3cS3ACjEs)** · **[Changelog](https://dcmii.de/changelog)** · **[FAQ](https://dcmii.de/faq)**

The DCMii F-16 Sufa Mod brings ten F-16 variants to DCS World, including the F-16I Sufa, the F-16D Barak and the USAF F-16D Block 40/42/50/52, with a two-seat pilot/WSO multicrew system, visible crew figures, native DTC support, the native AN/AAQ-33 Sniper ATP and the GBU-39/53 Small Diameter Bombs. It is based on the **IDF Mods Project** F-16 mod, which the DCMii team has overhauled, substantially extended and fixed.

> **Requirement:** DCS World with the official **DCS: F-16C Viper** module.

## What's new in V4.3.0

- **New aircraft: F-16D Block 40 and Block 42** — USAF two-seaters (GE and P&W engine) without CFTs, with the full DCMii two-seat cockpit, multicrew, crew figures, DTC and USAF default liveries.
- **New optional package: WarHUD + AN/AAQ-13** — the wide-angle WarHUD in the cockpit and on the exterior model of the Block 40/42, and the AN/AAQ-13 navigation pod with FLIR picture and terrain-following radar (TFR) for the Block 40/42 and the F-16I. Both are switched per aircraft in the Mission Editor.
- **New DCMii Installer** — downloads and installs everything in one step (core, optional packages, crew scripts, liveries), with or without OvGME, and updates later releases with one click.
- **F16V Core 2.94** (Kaiqi / Pobit) — updated GBU-39/53 SDB code and guidance, current CPD files. DCMii runs standalone.
- **DCS 2.9.32** support, including the rear-cockpit HUD-repeater camera.
- **Fixes:** the helmet visor toggle (`V`) works in the two-seaters instead of crashing DCS, the front-seat crew figure no longer jitters, your own figure is hidden while the mission loads, the SPICE 2000 is drawn on the pylon again, the Barak 40 has no CFT loadouts any more, and the Mission Editor names are cleaner ("F-16 CFT").
- **New liveries:** high-resolution USAF default liveries for all F-16D, Hellenic Air Force 347 Sqn "Perseus" 079 and 337 Sqn "Ghost" 619, and USAF 354th FW "Have Glass" AK 87-264 / 88-409.
- New main menu picture and loading screens.

Full details: [V4.3.0 Changelog](V4.3.0_Changelog.pdf) (covers all changes since V4.2.0) · [dcmii.de/changelog](https://dcmii.de/changelog)

## Aircraft

| Variant | Seats | Notes |
| --- | --- | --- |
| F-16CM Block 50 | 1 | Integrated Center Pedestal Display (CPD) |
| F-16D Block 40 | 2 | **New.** USAF, GE engine, no CFT; optional WarHUD and AN/AAQ-13 |
| F-16D Block 42 | 2 | **New.** USAF, P&W engine, no CFT; optional WarHUD and AN/AAQ-13 |
| F-16D Block 50 | 2 | Dorsal spine, pilot and WSO figures |
| F-16D Block 50 NS | 2 | No spine, pilot and WSO figures |
| F-16D Block 52 | 2 | Dorsal spine, pilot and WSO figures |
| F-16D Block 52 NS | 2 | No spine, pilot and WSO figures |
| F-16D Barak 30 | 2 | Pilot and WSO figures; no rear HUD-repeater camera |
| F-16D Barak 40 | 2 | Pilot and WSO figures; no CFT |
| F-16I Sufa | 2 | Sufa cockpit treatment, Sufa-style RWR, pilot and WSO figures; optional AN/AAQ-13 |

## Key features

- **Multicrew:** pilot and WSO in one aircraft, synchronized cold start, Request Control (`R` in multiplayer), shared mission systems and a rear-cockpit HUD-repeater camera.
- **Native DTC:** DCS Data Transfer Cartridge support on all variants.
- **Native AN/AAQ-33 Sniper ATP:** selectable separately from the Litening pod, with calibrated mounting per variant.
- **Avionics and cockpit:** Sufa-style RWR, HSD moving map, HUD/HMD rework on the two-seaters, CPD in the F-16CM, optional WarHUD and AN/AAQ-13 FLIR / TFR.
- **Weapons:** GBU-39/53; optional Modern AMRAAM, SPICE 2000, Python-5 and AGM-154B packages; CFT configurations on supported airframes.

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
| **[Google Drive](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing)** | The installer, the ZIP packages for a manual installation, documentation, README and LICENSE. |
| **[dcmii.de/download](https://dcmii.de/download)** | Step-by-step guide for both ways. |
| **[Releases](https://github.com/DCMii-viper/DCMii/releases)** | Release history. |

**Verify your download:** only download DCMii from the links above. To check that your copy is genuine and unmodified, run `Get-FileHash .\DCMii_Installer.exe -Algorithm SHA256` in PowerShell and compare:

- `DCMii_Installer.exe` — `SHA-256: af858908c1cf62bc60602c7219286619389dc65f4cd5e7b5797da81b1d59019c`

**Packages**

| Package | Required | Contents |
| --- | --- | --- |
| `V4.3.0 DCMii-Project F-16 Sufa Main.zip` | Yes | `DCS_ROOT.zip` (seven OvGME packages) and `SAVED_GAMES.zip` (multicrew scripts: `DCMII_MC_V3` and `Hooks`) |
| `V4.3.0 DCMii-Project F-16 Liveries.zip` | No | `F-16C_50`, `F-16D_50`, `F-16D_50_NS`, `F-16D_52` and `F-16D_52_NS` livery folders |

## Installation

Close DCS before installing or updating. Coming from an earlier version: disable your existing DCMii mods in OvGME first.

### Option 1 — DCMii Installer (recommended)

1. Run `DCMii_Installer.exe` with DCS closed. It needs no installation of its own.
2. Choose **Normal install** (the installer manages DCMii itself, no OvGME needed) or **OvGME install** (the DCS packages go into your OvGME mods folder and you enable them in OvGME).
3. Check the folders: the DCS World folder (or the OvGME mods folder) and your Saved Games profile are found automatically; otherwise use **Browse…**.
4. Tick the packages you want. The DCMii core (aircraft, PW-229 sounds, crew scripts) is required; WarHUD, Modern AMRAAM, SPICE-2000, AGM-154B, Python-5 and the liveries are optional.
5. Click **Install selected**. The full download is about 7.4 GB plus 3.3 GB for the liveries.

Later releases: the **Update** button brings every installed package to the new version; unchanged packages are not rewritten. **Disable** and **Uninstall** restore your original files.

### Option 2 — Manual installation with OvGME

1. Download the two ZIPs from the [Google Drive folder](https://drive.google.com/drive/folders/1TOPeYokL09qGGidg5-iWRLYPqAdklzlh?usp=sharing). Extract the Main ZIP, then extract `DCS_ROOT.zip` and `SAVED_GAMES.zip` inside it. Do not drop the outer Main ZIP into DCS.
2. Put the seven package folders from `DCS_ROOT.zip` side by side into your OvGME repository (DCS-root profile). Do not merge them together.
   ```
   DCS-Mods/   (example OvGME repository)
   ├── DCMii-Project-F-16I_Sufa                required
   ├── DCMii-Project-F-16I Sufa PW-229 Sounds  required
   ├── DCMii-Project-WARHUD                    optional
   ├── DCMii-Project-Modern-AMRAAM             optional
   ├── DCMii-Project-AGM-154B                  optional
   ├── DCMii-Project-Python-5                  optional
   └── DCMii-Project-Spice_2000                optional
   ```
3. With DCS closed, enable `F-16I_Sufa` and `PW-229 Sounds` in OvGME, plus any optional packages you want. Enable SPICE 2000 after the main package.
4. `SAVED_GAMES.zip` holds the folders `DCMII_MC_V3` and `Hooks` **without** a `Scripts` folder around them. Extract both into `Saved Games/DCS/Scripts` of the profile your DCS actually uses (for example `DCS` or `DCS.openbeta`). Create `Scripts` if it does not exist; merge into an existing `Hooks` folder and replace old DCMii files when asked.
   ```
   Saved Games/DCS/Scripts/
   ├── DCMII_MC_V3/        multicrew transport
   └── Hooks/
       └── DCMII_MC_Role.lua
   ```
5. Optional: extract the Liveries ZIP into `Saved Games/DCS/Liveries`. The aircraft folders sit directly in the ZIP.

> **Pobit F16V mod:** DCMii contains the F16V files it needs. Do not install Pobit's F16V mod on top — its installer writes into the DCS folder and overwrites DCMii files.

Step-by-step guide: [dcmii.de/download](https://dcmii.de/download#install)

**Documentation (V4.3.0):**

- [Installation Instructions](V4.3.0_Installation_Instructions.pdf) — Part 1: DCMii Installer · Part 2: manual OvGME installation
- [Beginner's Guide](V4.3.0_Beginners_Guide.pdf)
- [Feature Reference](V4.3.0_Feature_Reference.pdf)
- [Changelog](V4.3.0_Changelog.pdf)

## Multiplayer

Both crew members need V4.3.0, including the matching Saved Games scripts (`Scripts/DCMII_MC_V3` and `Scripts/Hooks/DCMII_MC_Role.lua`), and a server that supports the mod. Some servers reject modified DCS-root files through integrity checks.

**Confirmed server:** Pixel Storm.

In multicrew, pilot and WSO must each request and complete rearm and refuel on their own client.

The leg kneeboard uses the DCS ownship export. On servers that do not allow it, the sheet may stay dark until the kneeboard is opened; the crew figures work normally.

## Known issues

- Incorrect pitch or horizontal stabilizer behavior may occur during multicrew flight-control handovers.
- Singleplayer: the HUD-repeater camera may still be visible through the front cockpit seat (fixed in multiplayer).

## Known limits

Intentionally not synchronized between the seats: the native SMS weapon counter, TGP/FCR cursor and target lock, the underlying native INS alignment, threat display and CMDS/ECM states, and IFF codes.

The night-vision, FLIR and Modern AMRAAM changes apply to all aircraft in DCS while the respective package is enabled.

## Community and support

- **Website:** [dcmii.de](https://dcmii.de)
- **Discord:** [discord.gg/3cS3ACjEs](https://discord.gg/3cS3ACjEs) — downloads, support tickets, release announcements
- **YouTube:** [@viper-spike](https://www.youtube.com/@viper-spike)

For support, open a ticket on Discord and include your DCS version, aircraft variant, a description of the problem and your `dcs.log` if possible. The DCMii Installer writes its own log (**Open log** in the installer).

## Credits

- **IDF Mods Project** — the original F-16I Sufa / F-16D mod and its aircraft variants
- **Kaiqi / Pobit** — F16V Core: Center Pedestal Display (CPD), GBU-39/53, WarHUD and AN/AAQ-13
- **Roughmaster** — Hellenic Air Force liveries
- **Crash** — Bulgarian Air Force liveries
- **DCMii Modding Team** (viper.spike) — overhaul, multicrew system, features, fixes, Installer and packaging
- **itsTomK1** — contributions
- **Sylvi** — extensive multicrew testing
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
