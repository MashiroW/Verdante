![Banniere Github_Autom](https://github.com/user-attachments/assets/0f058a29-b6db-4e5d-a5cb-125b06e851d9)

# Verdante - Silver Preservation Project

[![Version](https://img.shields.io/github/v/release/MashiroW/Verdante?style=for-the-badge&label=version&color=2ea44f)](https://github.com/MashiroW/Verdante/releases/latest) [![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=data:image/svg%2bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0wIDBoMTF2MTFIMHpNMTMgMGgxMXYxMUgxM3pNMCAxM2gxMXYxMUgwek0xMyAxM2gxMXYxMUgxM3oiLz48L3N2Zz4=&logoColor=white)](#) [![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)](#) [![Stars](https://img.shields.io/github/stars/MashiroW/Verdante?style=for-the-badge&logo=github&color=e3b341)](https://github.com/MashiroW/Verdante/stargazers) [![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/MashiroW)

*A complete preservation and turnkey execution package for **Silver** (1999) by Infogrames, running on a pre-configured 86Box Windows 98 SE emulated machine.*

> [!IMPORTANT]
> **Verdante does not contain the game.** No file from *Silver* is provided in this repository or in its releases:
> no CD image, no game data, no executable. **You must bring your own CD 1 and CD 2 ISO images**, made from a copy of
> the 1999 game that you own. Verdante only provides the emulated machine and the tools to run your copy in it.

---

## 📌 Project Intent & Preservation Notice

The primary goal of **Verdante** is **digital preservation**. This project is built to ensure that a classic piece of PC gaming history remains playable, stable, and accessible on modern hardware through a meticulously tuned virtualization environment.

### The Problem with Original Code & Modern Hardware

Running the original PC release of *Silver* natively on modern hardware has long been practically impossible to maintain or execute realistically. Beyond the deep-seated engine bugs that plagued various historical versions (requiring a patchwork of community fixes just to run on shifting OS architectures of the past), the fundamental shift from 32-bit to 64-bit computing completely broke the game's internal clock structures and time management. Trying to keep the native game functional on modern hardware requires constant, costly intervention that quickly becomes unsustainable.

### The Compromises of the THQ Nordic Port (Steam & GOG)

To address modern compatibility, a modern port was published by THQ Nordic on Steam and GOG, intended to bring the game to contemporary systems with built-in fixes. However, this port comes with major compromises:

* **Clock Speeds & Input Lag:** Because modern CPUs break the original timing, the port attempts to work around it by slowing down the global game speed, resulting in sluggish performance and persistent input lag on all character actions.
* **Forced Visual Filters:** It introduces harsh graphical filters designed to mask underlying rendering incompatibilities, distorting the original art style.
* **Framerate Caps:** The experience is locked down to 30FPS, failing to deliver the smooth fluidity the game used to have.

### The Purpose of Verdante

Because of these issues, **Verdante** was engineered through extensive trial and error to bypass modern port limitations entirely. Countless hours were spent testing combinations of retro hardware components, BIOS ROMs, CD-ROM read speeds, and precise driver pairings to discover the exact "sweet spot" that preserves the genuine original experience.

* **No game files, ever:** this repository and its releases contain no file from *Silver*. The CD 1 and CD 2 ISO images are yours to provide, from a copy of the game you own.
* **Support the Developers & Publishers:** We strongly encourage everyone to legally obtain and own copies of the games they love. Please ensure you own an official retail copy or a digital version (such as from Steam or GOG) to support the rights holders before utilizing this archival package.

https://github.com/user-attachments/assets/ed05338f-d845-4c1e-a0ee-8c57865ad932

---

## 💻 Under the Hood: The Custom Emulated Hardware Spec

Unlike a standard virtual machine (like VirtualBox), **Verdante** uses **86Box** to emulate a physical retro computer down to the individual component and controller level. The exact hardware cocktail engineered for this setup consists of:

* **Processor:** Intel Pentium II (450 MHz)
* **Memory:** 1024 MB RAM
* **Graphics:** 3dfx Voodoo3 3500 (with optimized driver pairings to eliminate visual bugs)
* **Storage:** 5 GB Hard Disk Drive (5400 RPM)
* **Optical Drives:** Dual 8x CD-ROM drives (facilitating multi-disc image mounting via ISO files using tools like ImgBurn)
* **Floppy Drives:** Dual 360 KB floppy drives
* **Audio:** Sound Blaster PCI 4.1 (CT5880)

### Software & Driver Stack

* **Operating System:** Windows 98 SE
* **Graphics & Multimedia Drivers:** 
    * Voodoo3 10700 drivers
    * Specific sound/system drivers (`win9x-me-nt-2000-driver`)
    * **DirectX 8.1** (coupled together to guarantee maximum stability and pristine visual rendering without glitches)
---

## 🗂️ Archive & Folder Structure

For those inspecting the complete release layout, the archive is structured as follows:

* `Silver/` — Where **you** put your own CD images (none is provided), in the folder of their language:
    * `SILVER [FRENCH]/` — your French `Silver (1999) - CD 1.iso` and `Silver (1999) - CD 2.iso`.
    * `SILVER [ENGLISH]/` — your English `Silver (1999) - CD 1.iso` and `Silver (1999) - CD 2.iso`.
* `Game Soluce/` — Archived HTML walkthroughs and guides preserved from historical fan websites.
* `machine/` — Houses the virtual machine compressed archive (`PC-Silver-Win98-stable.zip`): Windows 98 SE with its drivers, **without the game** (you install it in the machine from your own CDs).
* `drivers/` — The driver ISOs used to build the machine (Voodoo3, sound, DirectX 8.1).
* `roms/` — Contains the comprehensive 86Box component ROM set (~112 MB) used for hardware validation and testing.

---

## 📥 Downloads & Releases

Due to file size limits on GitHub, **the source code repository itself does not contain the runtime binaries**. Neither the repository nor the releases contain any game asset.

👉 **Head over to the [GitHub Releases tab](../../releases) to download the package archives.**

In the Releases section, you will find the complete, ready-to-run package:

1. **The Core Archive:** a turnkey execution environment: the pre-configured 86Box, the component ROMs it needs and the virtual machine with its drivers. **It does not include the game**: add your own CD 1 and CD 2 ISO images (see the Quick Start).

*(Note: Separate Windows and Linux targeted archives are provided in the releases to match your host operating system environment.)*

### 🌍 Languages

Verdante was built and set up with the **French** version of the game in mind. The **French and English**
versions are tested and work. Other languages will likely work too, but they have not been tested yet.

---

## 🚀 Quick Start (Windows Setup)

1. Download your preferred archive edition from the **Releases** tab and extract it to a directory of your choice.
2. **Add your own game CDs**: copy your two ISO images into `Silver/SILVER [FRENCH]/` or `Silver/SILVER [ENGLISH]/`,
   named exactly `Silver (1999) - CD 1.iso` and `Silver (1999) - CD 2.iso`. They are not provided.
3. Run the **`Silver First Setup.bat`** script located at the root of the project. This will automatically unpack and set up the virtual machine structure from its compressed template.
4. Once the setup script has completed, use **`Silver Launcher.bat`** whenever you want to boot up the game environment.
5. **The first time, install Silver inside the machine** from your CD 1 (it is mounted by the launcher): open *My Computer*,
   the CD drive, and run its setup. Decline the DirectX installation the game offers: DirectX 8.1 is already installed.

---

## 🎮 Essential Controls & Shortcuts

* **Reclaiming Your Mouse Cursor:** Press the **Middle Mouse Button** to release the mouse cursor from the 86Box window back to your host operating system.
* **Fullscreen / Windowed Toggle:** Press **Ctrl + Alt + Page Up** to switch between fullscreen and windowed mode.
* **Changing Discs (CD Swapping):** Open the top menu bar of the 86Box window, navigate to the media settings, and swap the ISO file when prompted by the game during multi-disc sequences.

---

## ✨ Looking for a Full Remaster?

Verdante keeps the original 1999 experience exactly as it was. If you would rather play *Silver* brought up to today's standards (HD visuals, 60 FPS, lighting effects, co-op and many fixes), have a look at my other project, **[Jarrah](https://github.com/MashiroW/Jarrah)**: a remaster built as a mod for the 2017 release.

---

## ⚖️ License

Copyright (C) 2026 MashiroW

Verdante is free software, released under the [GNU General Public License v3.0](LICENSE). You may use, modify and redistribute it, in whole or in part (snippets included), as long as anything you distribute that is based on it is also released under the GPL-3.0 with its source code, and keeps this copyright notice. Third-party assets and libraries included in or used by this project remain under their own licenses.

**Commercial or closed-source use:** if you want to use this project, or any part of it, in a proprietary or closed-source product without the GPL obligations, you need a separate commercial license. Contact me on Discord to get one: https://discord.gg/Y4HfQReA9y
