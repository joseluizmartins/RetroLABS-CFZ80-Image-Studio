# RetroLABS CF-Z80 Image Studio

**English** · [Português](README.pt-BR.md)

**Create, edit, read and write CompactFlash card images for the [CF-Z80](https://github.com/joseluizmartins/CF-Z80-RetroLABS) interface: TRS-80, CP/M machines, ZX81 and ZX Spectrum, in a single program.**

JL Martins · Luiz Pacheco · RetroLABS · 2026

![Main window: a floppy image on the left, the CF card on the right](docs/screenshots/main_en.png)

---

## What it is

The [CF-Z80](https://github.com/joseluizmartins/CF-Z80-RetroLABS) is a board that plugs into the Z80 socket of a vintage computer and turns a CompactFlash card into its hard disk. Each machine family uses its own card format: LDOS volumes on the TRS-80, CP/M drives on the Altos and the Poly, 512 KB slices on the Sistema 600, program areas on the ZX81 and the Spectrum.

The Image Studio is the desktop program that prepares those cards. You open a floppy image on one side, a card image on the other, and copy files across. When the card image is ready, the program writes it to a real CF card in a USB reader and checks every byte. (The program window is titled *RetroLABS Storage Studio*.)

## What it does

- **One program for every CF-Z80 card type.** It recognizes the type of a card you open by itself, and asks which machine a new card is for.
- **Reads floppy images in the formats people actually have:** IMG, HFE, IMD, JV1, JV3, DMK and DSK. It decodes FM and MFM, works out the geometry, and reads the files from TRSDOS 1.3, LDOS, TRSDOS 2.x, NEWDOS/80, DIGDOS and CP/M 2.2 (the disk format is detected from the directory).
- **Copies files between them,** with free space, name conflicts and file-name rules checked before anything is written. Copying is all-or-nothing: if one file fails, nothing changes.
- **Manages the card's volumes:**
  - create (LDOS only), rename (LDOS only), format, clone, export, import and delete (LDOS only);
  - on the CP/M cards, drive A: (or slice 0) holds the system that boots the machine and is protected.
- **Writes the image straight to a CF card** in a USB reader, with a progress bar. It then reads the card back and compares every byte, and finally asks whether to eject.
- **Reads a CF card back into an image file,** read-only. Unreadable sectors are retried one by one. The program says what it found on the card: a CF-Z80 card, a Windows-formatted one, an erased one… If someone formatted the card in Windows by mistake, it can rebuild the CF-Z80 header **in a copy** and the LDOS volumes come back.
- **Verify** checks the card structure (allocation table, directory, volumes) before you save.
- **Portuguese or English,** chosen on the start screen.

### Safe by design

- **The image you open is never changed.** Every edit happens in memory; *Save as…* always writes a new file.
- **Operations are transactional** and can be undone, step by step.
- **The boot volume is protected.** Actions that erase ask for confirmation, and writing a card asks twice.
- **Only external and removable disks are offered for writing.** The system disk never appears in the list.
- **Everything runs on your computer.** The interface talks only to a small internal server at 127.0.0.1, protected by a per-session code.

## Card types

| Card type | Machines | Layout |
| --- | --- | --- |
| TRS-80 · LDOS 5.3.1 | CP-300, CP-500, DGT-100/1000, TRS-80 Model I and III, Sysdata JR III, Dismac D-8000 and clones | 8 volumes of 12.6 MiB; :0 is the boot volume |
| Altos 5-15 · CP/M 2.2 | Altos 5-15 | drives A: to D:, 8 MB each |
| Poly 901 / Altos ACS8000 · CP/M 2.2 | Polymax Poly 901 (ACS8000 and Poly 201 to be confirmed) | drives A: to D:, 8 MB each |
| Altos ACS8000 · MP/M II *(provisional)* | Altos ACS8000 | drives A: to D:, 8 MB each, no system yet |
| Sistema 600 / SuperBrain · CP/M 2.2 | Prológica Sistema 600, Intertec SuperBrain | 8 slices of 512 KB, one 350 KB QD floppy each |
| ZX81 / Ringo | Ringo R-470 and the ZX81 family | `.P` programs plus 64 slots for SAVE on the machine |
| ZX Spectrum / TK-90X | TK-90X and the Spectrum family | `.TAP` files plus an area for SAVE on the machine |

## Screenshots

| | |
| --- | --- |
| ![Start screen with language choice](docs/screenshots/splash_en.png) | ![New card: choose the machine](docs/screenshots/newcard_en.png) |
| **Start screen**: version, credits, and the language choice | **New card**: choose the machine the card is for |
| ![Volume menu](docs/screenshots/menu_en.png) | ![Writing to a CF card](docs/screenshots/burn_en.png) |
| **Menus**: the *Volume* menu follows the card type (Volume, Drive, Slice) | **Writing to a CF card**: write, then read back and compare (captured with a simulated card) |

## Download

**Coming soon.** The program will be published on this page, under *Releases*.

| System | How it runs |
| --- | --- |
| Windows 10 / 11, 64-bit | In its own window. It needs Microsoft Edge WebView2, which comes with Windows 11 and an up-to-date Windows 10. Without it, the program opens in the browser |
| macOS 11 or later, Apple Silicon | Through Terminal, with the interface in the browser |

## Status

The program is a **release candidate** under active testing.

- **Tested on real hardware:** an LDOS card created by the program, written to a CF card by the program, boots a Prológica CP-300.
- **Checked against independent tools:**
  - the CP/M cards with `cpmtools` (`fsck.cpm`, `cpmls`, `cpmcp`);
  - the ZX81 and Spectrum cards byte for byte against the CF-Z80 project's own card tools.
- **Still to be tested on the bench:** the CP/M cards on the Altos 5-15 and the Poly 901, and the ZX81/Spectrum cards on the Ringo and the TK-90X.

Use a **spare card** while testing. After writing a card, Windows may offer to format the disk, because it does not know the CF-Z80 format: click **Cancel**.

## The CF-Z80 interface

The board, its philosophy (minimal and reversible intervention on the original machine) and the list of supported computers are on the project's page: **[CF-Z80 — RetroLABS](https://github.com/joseluizmartins/CF-Z80-RetroLABS)**.

## Credits

- **CF-Z80 project:** JL Martins and Luiz Pacheco, RetroLABS.
- **Third-party components:**
  - Go and golang.org/x/sys (BSD license);
  - go-webview2 by John Chadwick (MIT);
  - purego by Ebitengine (Apache 2.0).

© 2026 RetroLABS. All rights reserved. The source code is not published yet.
