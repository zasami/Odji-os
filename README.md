<p align="center"><img src="banner.png" alt="Odji OS" width="100%"></p>

# Odji OS

**Optimised. Designed. Just. Innovative.**

<p align="center"><img src="screenshots/odji-demo.gif" alt="Odji OS demo: desktop, start menu, app grid, Floux, Settings, Apertura" width="100%"></p>

Odji OS is a new operating system for PCs, written **from scratch in Rust** by one developer, with AI coding agents
as helpers. Bootloader, microkernel, drivers, file systems, network stack, desktop, web browser and applications:
every line that runs is written for the project. No Linux kernel, no BusyBox, no third-party libraries.

> **Status: in active development.** Odji OS boots and runs a full desktop, but it is not ready for everyday use.
> This repository holds the project's public description and screenshots only. The source code is private for now.

The four coloured arcs of the logo stand for the four families of programs Odji aims to run, Windows, macOS,
Android and Linux, around the violet dot of the Rust microkernel.

## Download · Télécharger

| | |
|---|---|
| **[⬇ Odji OS v1.307.0 (ISO, 41 MB)](https://github.com/zasami/Odji-os/raw/downloads/odji-os.7z)** | The system image, compressed with 7-Zip · L'image du système, compressée avec 7-Zip |
| **[⬇ OdjiStick.exe (550 KB)](https://github.com/zasami/Odji-os/raw/downloads/OdjiStick.exe)** | Makes the bootable USB stick on Windows · Fabrique la clé USB de démarrage sous Windows |
| **[⬇ Developers' SDK (0.8 MB)](https://github.com/zasami/Odji-os/raw/downloads/odji-sdk.zip)** | Write apps for Odji in Rust · Écrire des apps pour Odji en Rust |

Step by step (USB stick, PC settings, commands, sending a diagnostic): **[GUIDE.md](GUIDE.md)** · en français : **[GUIDE.fr.md](GUIDE.fr.md)**.
SHA-256 sums: [SHA256SUMS.txt](https://github.com/zasami/Odji-os/raw/downloads/SHA256SUMS.txt). Test software, tried in virtual machines only.

## Our philosophy · Notre philosophie

Odji and its applications are **100 % Rust**, with **no dependencies**: no outside library, no DLL, no shared
library, nothing loaded at run time. Fewer foreign lines mean a faster system and less room for flaws. Every
application is **secure by design** (its own memory space, only the permissions the user granted) and has **AI
built in** (the assistant uses it by name, and asks before changing anything).
We ask developers to write their apps the same way: **[PHILOSOPHY.md](PHILOSOPHY.md)**.

Odji et ses applications sont **100 % Rust**, **sans aucune dépendance** (ni bibliothèque extérieure, ni DLL), sûrs
dès la conception et avec **l'IA intégrée**. Nous demandons la même chose aux développeurs.

## Screenshots

![The desktop](screenshots/desktop.png)
**The desktop**: free widgets (calendar, clock, system), the bar with the command center, the O-waves background.

| | |
|---|---|
| ![App grid](screenshots/app-grid.png) | ![Start menu](screenshots/start-menu.png) |
| **App grid**, with folders, pages and "At a glance" widgets | **Start menu**, two columns with categories |
| ![Floux](screenshots/files-floux.png) | ![Settings](screenshots/settings.png) |
| **Floux**, the file manager | **Settings** |
| ![Wi-Fi](screenshots/wifi-panel.png) | ![Xcells](screenshots/xcells.png) |
| **Wi-Fi panel** (simulated networks in a virtual machine) | **Xcells**, the spreadsheet (interface designed, features coming) |
| ![Assistant](screenshots/assistant-hardware.png) | ![Apertura](screenshots/apertura-assistant.png) |
| **The assistant** answering with formatted tables | **Apertura**, the web browser, with its assistant panel |
| ![Mahjong](screenshots/mind-games-mahjong.png) | ![Chess](screenshots/mind-games-chess.png) |
| **Mind Games**: mahjong solitaire | **Mind Games**: chess against the computer |

All screenshots are taken in a virtual machine (QEMU), at 1920x1080. More in [screenshots/](screenshots/).

## The vision

Odji OS is designed for **modern computers** (64-bit x86 PCs with UEFI, NVMe disks, USB-C, Wi-Fi 6, Intel graphics,
touch screens, several cores) and built around four promises:

1. **No telemetry.** Odji sends nothing about you, ever. There is no account to create, no usage statistics, no
   "improvement program", no advertising ID. The system only connects when you ask for something (a web page, a
   download, the weather for a city you chose, your own online assistant key) and to keep the clock on time.
2. **One system that does everything.** Files, browser, mail, chat, office suite, pictures, music, video, games,
   budget, invoices, archives, backups: the everyday programs come with the system, made to work together, in one
   look, in your language.
3. **No more subscriptions.** The programs that come with Odji are part of the system. No monthly fee to open your
   own documents, no account to unlock a feature, no cloud that holds your files hostage. Your files stay on your PC,
   in open formats.
4. **An AI agent that can run the whole system for you, safely.** Ask in plain words; the assistant acts through
   the system's real functions, never by faking clicks, and anything that changes your PC asks you first in a window
   drawn by the system itself.

### What the assistant can do (examples)

| You type | What happens |
|---|---|
| *"Show me my hardware"* | A read-only report, shown at once as a table (processor, memory, disks, devices, drivers) |
| *"Put the Clock top right and the Calculator on the left"* | The desktop opens both and places them (Loom's own window actions) |
| *"Switch to dark mode and set the volume to 30"* | An **Allow** window shows both changes; nothing happens until you click |
| *"Why is my Wi-Fi slow?"* | It reads the network and driver status and explains; repairs are proposed, never forced |
| *"Summarise this page"* (in Apertura) | The page's text goes to the assistant in its own side panel; no action can ever be started from a web page |
| *"Delete the old downloads"* | Shown in **red** with the exact files; a clear Yes/No from you, otherwise nothing runs |

Every application declares what it can do (for example `notes.create_note`, `files.search`, `apertura.open_page`,
`purse.balance`), and the system checks every call. The assistant can run **locally** (our own inference engine,
nothing leaves the PC) or **online** with your own key for a provider of your choice.

### A terminal that speaks your language

Coming from Windows, Linux or a Mac? Type the commands you know. The terminal recognises cmd, PowerShell, bash and
zsh commands and translates them into Odji's own, showing what it understood:

| You type | Understood as | Odji runs |
|---|---|---|
| `dir /home` | Windows (cmd) | `ls /home` |
| `Get-ChildItem /home/Documents` | PowerShell | `ls /home/Documents` |
| `ipconfig` | Windows (cmd) | `net` |
| `ls -la /home` | Linux | `ls /home` |
| `free -h` | Linux | `mem` |
| `sw_vers`, `uname -a` | Mac / Linux | `info` |
| `win dir /s`, `linux ls -la`, `mac open -a Notes` | forced language for one line | |

![Terminal](screenshots/terminal-languages.png)

## What makes it different

- **A real microkernel.** The kernel keeps only memory, tasks and cores, interrupts, address spaces, messages
  between programs and checked system calls. Every driver (disks, USB, network, Wi-Fi, sound, graphics, input) is a
  user-space **service** with only the rights it needs, restarted on its own when it fails: a crashing Wi-Fi driver
  never takes the system down.
- **Everything is ours.** Our own UEFI bootloader, TrueType font reader, picture decoders (JPEG, PNG, WebP, GIF...),
  TLS 1.3 and cryptography, FAT/exFAT/NTFS/ext file systems, Wi-Fi WPA2/WPA3 station, Bluetooth host, compression,
  a shader compiler for Intel GPUs, and a JavaScript engine. The only outside pieces are device firmware blobs
  (shipped unchanged, as the makers publish them), OFL fonts and the Phosphor icon set.
- **Privacy by design.** Passwords are never stored (salted PBKDF2 only); private app data can be encrypted with
  AES-256; the browser blocks trackers and third-party cookies before any request leaves the PC; the assistant's
  actions always go through a permission window drawn by the system.
- **An assistant built into the system**, local (our own inference engine) or online with your own key, acting only
  through a fixed list of real system actions, never by simulating clicks.
- **Honest interface.** Features that do not exist yet are shown greyed "Coming soon"; no made-up numbers.

## What works today

- UEFI boot from a USB stick or CD; installs next to Windows in free space, with its own boot menu.
- Multi-core scheduling, IOMMU, crash-safe driver services with automatic restart.
- **Drivers (all as services):** NVMe (also behind Intel VMD/RST), SATA, IDE, SD cards, USB 1/2/3 (keyboards, mice,
  sticks, phones' USB tethering), HD Audio and AC97 sound, Intel/Realtek/virtio network cards, Realtek and Qualcomm
  Wi-Fi, Bluetooth (keyboards and mice), I2C touchpads and touch screens, Intel graphics (page flips, copy engine,
  compute shaders), ACPI battery, lid, brightness.
- **File systems:** FAT12/16/32 and exFAT read/write; NTFS and ext4 read (NTFS writing only on clean volumes).
- **Network:** TCP/IP, DNS, HTTP, TLS 1.3 with certificate checks, Wi-Fi WPA2/WPA3.
- **Desktop "Loom":** three styles (Frost glass, Tri, Calme), free widgets, app grid, window animations, snapping,
  virtual desktops, fractional scaling (1.25x, 1.5x, 2x), light/dark, English/French, accessibility (magnifier,
  colour filters).
- **Apertura, the web browser:** HTML/CSS layout with flexbox and grids, pictures, our own JavaScript engine
  (register virtual machine, ~93 % of the Test262 tests it runs pass), `fetch` and `XMLHttpRequest` with full CORS,
  each site isolated in its own process, ad and tracker blocking, private windows, reader mode, zoom.
- **Programs from other systems:** small Linux programs (static and dynamic), and early Windows (.exe with
  windows), macOS and Android (.dex) test programs, each in its own host process.
- **About 30 applications:** Floux (files), Settings, terminal (speaks cmd, PowerShell, Linux and Mac commands),
  Notes, Pictures, Play, Mind Games (19 games), Snake Planet (3D), Purse (budget), Ledger (invoices), Paper Trail,
  Skies (weather), Chatterbox (Matrix, end-to-end encrypted), Waveform (audio editor), Upack (archives), Snapper,
  and more. Office programs (Words, Xcells, Slides) are designed but not functional yet.

## Tested where

Every change is tested in QEMU (virtual machines) with automated test tools. Real-hardware testing is done on two
laptops: an HP with an Intel Core i5 (Tiger Lake), where Wi-Fi, the Intel GPU's page flipping and copy engine, USB and
the desktop run; and an older Acer with an Intel Celeron. Many drivers have only run in QEMU so far.

## Architecture

See **[ARCHITECTURE.md](ARCHITECTURE.md)** for how the system is built.

## Follow the project

<p align="center">
  <a href="https://www.youtube.com/@OdjiOS"><img alt="Odji OS on YouTube" src="https://img.shields.io/badge/YouTube-Odji%20OS-FF0000?logo=youtube&logoColor=white"></a>
  <a href="https://github.com/zasami/Odji-os"><img alt="Odji OS on GitHub" src="https://img.shields.io/badge/GitHub-Odji--os-181717?logo=github&logoColor=white"></a>
</p>
