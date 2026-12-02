<p align="center"><img src="banner.png" alt="Odji OS" width="100%"></p>

# Odji OS

**Optimised. Designed. Just. Innovative.**

Odji OS is a new operating system for PCs, written **from scratch in Rust** by one developer, with AI coding agents
as helpers. Bootloader, microkernel, drivers, file systems, network stack, desktop, web browser and applications:
every line that runs is written for the project. No Linux kernel, no BusyBox, no third-party libraries.

> **Status: in active development.** Odji OS boots and runs a full desktop, but it is not ready for everyday use.
> This repository holds the project's public description and screenshots only. The source code is private for now.

The four coloured arcs of the logo stand for the four families of programs Odji aims to run, Windows, macOS,
Android and Linux, around the violet dot of the Rust microkernel.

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

Progress videos and demos on YouTube: **Odji OS**.
