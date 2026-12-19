# RetroLABS CF-Z80 Image Studio

**English** · [Português](README.pt-BR.md)

[What it does](#what-it-does) · [Card types](#card-types) · [Screenshots](#screenshots) · [**User guide**](#user-guide) · [Download](#download) · [Status](#status)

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

## User guide

### 1. First start

On the first start, the program asks for the language: click 🇧🇷/🇵🇹 **Português** or 🇺🇸/🇬🇧 **English**, then **Start**. The choice is saved. To change it later, use **Help › Language**.

On Windows the program opens in its own window. On the Mac it opens a Terminal window, which keeps the program running, and shows the interface in the browser. Use **File › Quit** to close it.

### 2. The window

| Area | What it is for |
| --- | --- |
| **Menus** (top bar) | Everything the program does, one subject per menu: **File** (the card image on your computer, and the source), **Edit** (files), **Volume** (the selected volume; it is called **Drive** or **Slice** on CP/M cards), **CF Card** (the physical card in the USB reader), **Tools** and **Help** |
| **Toolbar** | The most used actions: New card, Open card, Save as…, Write to CF card…, Undo, Verify |
| **Left side** | The card type (and which machines use it), the list of volumes, and the actions of the selected volume |
| **Source** (middle) | What you copy **from**: a floppy image, another card, or files from your computer |
| **Destination** (right) | The files of the volume marked **DESTINATION** on the left: what you copy **to** |
| **Status bar** | The last message, and the shortcuts of the panel you are in |

A right click (Control-click on the Mac) on a file or on a volume opens the menu for that item.

### 3. Create a card or open one

- **New card:** choose the machine the card is for. For TRS-80 (LDOS), the Altos, the Poly and the Sistema 600, the new card already carries the operating system. Tick *Keep the template files* to also get the utilities that come on the reference card. *Use another template…* starts from a card image of your own.
- **Open card:** opens an existing card image (`.img`). The program recognizes the type by itself. **The file you open is never changed:** all edits stay in memory until you save a new file.
- **File › Open recent** lists the last cards and sources you opened.

### 4. Choose the source

In the **Source** panel:
- **Open image…** opens a floppy image (IMG, HFE, IMD, JV1, JV3, DMK, DSK) or another CF-Z80 card. The summary line shows the format, the geometry, the file system and the number of files. **Details** shows the full media report (also under **Tools › Source media details**).
- **Files…** and **Folder…** load ordinary files from your computer, for example `.CMD`, `.COM`, `.P` or `.TAP` files.
- You can also drag files or images from your desktop and drop them on the panel.

If an image cannot be read, the program says why: copy protection, a disk that was only formatted, a boot disk with no file system, or a damaged one.

### 5. Copy files to the card

1. On the left, click the volume that should receive the files. It gets the **DESTINATION** tag.
2. In the Source, select the files (click, Ctrl+click, Shift+click, or **Ctrl+A** for all).
3. Press **Copy →** (or **F5**, double-click, or drag the files onto the Destination).
4. A summary opens before anything is written:
   - the space needed and the space available;
   - the proposed names, when a name does not fit the destination's rules (8.3 names on LDOS and CP/M; on CP/M, `3/NAME.EXT` goes to user area 3);
   - what to do with files that already exist: rename (NAME1, NAME2…), skip or replace.
5. Confirm. Copying is all-or-nothing: if one file fails, nothing is written.

System files from the source (SYS, DCT, DVR, FI1) cannot be copied: leave them out of the selection. On ZX81 and Spectrum cards, only valid `.P` and `.TAP` files are accepted.

### 6. Work with the files on the card

In the **Destination** panel, or in the **Edit** menu:
- **Rename** (F2) and **Delete** (Del).
- **Extract…** saves the selected files to your computer. It works in the Source too.
- **Hex** (F3) shows the first 8,192 bytes of a file.
- **Clear…** deletes every file of the volume (on LDOS, the system files are kept).
- **Filter** (the box above each list) shows only names that contain the text you type.

### 7. Manage volumes

Select a volume on the left. Its actions appear below the list, and also in the **Volume** menu and on the right click:

| Action | TRS-80 (LDOS) | CP/M cards | ZX81 / Spectrum |
| --- | --- | --- | --- |
| **Create** a volume in a free slot (*clean*, with only BOOT/SYS and DIR/SYS, or with the system files of :0) | ✓ | — fixed drives | — single volume |
| **Rename** | ✓ | — CP/M has no volume name | — |
| **Format** (empty directory) | ✓ | ✓ | — |
| **Clone** to another slot | ✓ | ✓ | — |
| **Export** to a file / **Import** (replace) | ✓ `.vol` | ✓ `.cpm` | — |
| **Delete** the volume | ✓ | — use Format | — |
| **Use as source** (copy between volumes) | ✓ | ✓ | — |

The boot volume (:0 on LDOS; drive A: or slice 0 on the CP/M cards) is protected: it cannot be formatted, replaced or deleted.

If a card can be read as more than one compatible type (for example a Poly 901 or an Altos ACS8000 card), **Tools › Treat the card as** switches the type. The data on the card does not change; only what the program shows and creates does.

### 8. Check and save

- **Verify** checks the card's structure (header, allocation table, directory, every volume) and lists any problem.
- **Tools › Save full report…** saves a text report about the card.
- **Save as…** (Ctrl+S) writes the edited card to a **new** file and asks for its name. On Windows a normal save window opens; on the Mac the file goes to the browser's downloads folder.
- **Undo** (Ctrl+Z) takes back the last changes, step by step, while the card is not saved. **Tools › Operation history** lists what was done.

### 9. Write a CF card

1. Put the CF card in a USB reader and choose **Write to CF card…**
2. Only external and removable disks appear. A card smaller than the image is shown but cannot be chosen. A reader with no card (or a card that does not answer) appears with a warning.
3. Choose the card, tick *I understand that all the content of the chosen card will be erased*, and confirm again in the second window.
4. Answer the system's prompt: the UAC window on Windows, the administrator password on the Mac.
5. Two bars show the progress: **1. Writing**, then **2. Verification**, which reads the card back and compares every byte.
6. At the end, choose whether to eject the card.

> Close File Explorer windows open on the card before writing. After the write, Windows may offer to format the disk because it does not know the CF-Z80 format: click **Cancel**. On the Mac, choose **Ignore** or **Eject**, never **Initialize**.

### 10. Read a CF card (backup and recovery)

**CF Card › Read CF card…** copies a card to an image file. **The card is only read.**
- The image is saved in **Documents › RetroLABS › Leituras**. Nothing is overwritten: a repeated name gets _2, _3…
- By default the program reads the first 256 MB, where all CF-Z80 formats live. Tick *Read the whole card* only to recover other content.
- Sectors that fail are retried one by one. The ones that cannot be read are left as zeros in the image and listed in the report.
- At the end, the program says what it found: a CF-Z80 card of a given type, a card formatted by Windows or another device, an erased card, or unknown content.
- **Open in the Studio** opens the image you read. If the beginning of the card was overwritten, for example by a format in Windows, but the LDOS volumes are still there, **Open with the header rebuilt** rebuilds the CF-Z80 header **in a copy**. Then use **Verify**, and save the result or write it to a good card.

### 11. Keyboard shortcuts

| Keys | Action |
| --- | --- |
| Ctrl+O · Ctrl+S | Open card · Save as |
| Ctrl+Z | Undo |
| F5 | Copy the selected source files to the destination |
| F2 · Del | Rename · Delete (destination) |
| F3 | View the selected file in hex |
| Ctrl+A · Esc | Select all · Clear the selection (in the panel you are in) |
| F10 or Alt | Open the menus; then the arrow keys, Enter and Esc |

On the Mac, use ⌘ instead of Ctrl. **Help › Keyboard shortcuts** shows this list inside the program.

### 12. If something goes wrong

- **The card does not appear in the list:** check that the reader shows the card in Windows Explorer or in the Mac's Finder, try another USB port, and look at the reader's pins. A single bent pin is enough to stop it.
- **"The reader does not detect a card":** the card is missing, badly seated or defective, or the reader has a problem.
- **The machine does not boot from the card:** use **Verify** on the image, and **Read CF card…** to check what is really on the card.
- **Windows offers to format the card:** that is normal for CF-Z80 cards; click **Cancel**.

## Download

| System | File | Status |
| --- | --- | --- |
| **Windows 10 / 11, 64-bit** | **[RetroLABS_Image_Studio_1.0-RC22_Windows_x64.exe](download/RetroLABS_Image_Studio_1.0-RC22_Windows_x64.exe?raw=1)** (12 MB) | Release candidate 1.0 RC22 |
| macOS 11 or later, Apple Silicon | — | Coming soon |

- **No installation.** Download the `.exe` and double-click it. It opens in its own window and needs Microsoft Edge WebView2, which comes with Windows 11 and an up-to-date Windows 10. Without WebView2, the program says so and opens in the browser.
- **Windows SmartScreen:** the program is not digitally signed yet, so Windows may show *"Windows protected your PC"*. Click **More info › Run anyway**.
- **Checking the download:** the SHA-256 is in [`download/SHA256SUMS.txt`](download/SHA256SUMS.txt):
  `dd341253c9ffb5d2bfe379974f6469c4917de4cc46438141203d99658dc882de`.
  In PowerShell: `Get-FileHash .\RetroLABS_Image_Studio_1.0-RC22_Windows_x64.exe`.
- Writing and reading CF cards asks for administrator permission (the UAC window). Nothing else needs it.
- The program keeps only its settings (language, recent files) in your user folder. Images you read from cards go to *Documents › RetroLABS › Leituras*.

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
