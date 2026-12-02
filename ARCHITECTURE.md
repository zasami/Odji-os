# Odji OS architecture

A tour of how Odji OS is built. Everything below is written in Rust for the project (`no_std`, only `core` and
`alloc`), with short `asm!` blocks only where the processor requires them. Target: x86-64 PCs with UEFI; ARM64 is
planned later.

```
 ┌──────────────────────────────────────────────────────────────────────┐
 │ Applications (user programs, one address space each)                  │
 │  Floux · Apertura (+ one process per site) · Settings · Assistant ... │
 │  Hosts for other systems' programs: Linux, Windows, macOS, Android    │
 ├──────────────────────────────────────────────────────────────────────┤
 │ Desktop: Loom (bar, windows, widgets, menus, lock screen)             │
 ├──────────────────────────────────────────────────────────────────────┤
 │ System services (user space, restarted alone when they fail)          │
 │  windows · files · filesystems · network · sound · pictures · session │
 │  settings · shell · disks/diskguard · packages · manager · platform   │
 ├──────────────────────────────────────────────────────────────────────┤
 │ Driver services (user space, only their device's rights)              │
 │  nvme · ahci · xhci · hda · rtw89 (Wi-Fi) · bluetooth · intel-gpu ... │
 ├──────────────────────────────────────────────────────────────────────┤
 │ Microkernel: memory · tasks & cores · interrupts · address spaces     │
 │              messages (channels) · checked system calls · IOMMU      │
 ├──────────────────────────────────────────────────────────────────────┤
 │ UEFI bootloader (own boot menu, starts Windows next to Odji)          │
 └──────────────────────────────────────────────────────────────────────┘
```


### The same picture as a diagram

```mermaid
flowchart TB
  subgraph Apps["Applications (one address space each)"]
    A1[Floux] --- A2[Apertura] --- A3[Settings] --- A4[Assistant] --- A5[Mind Games]
    H[Hosts for Linux / Windows / macOS / Android programs]
  end
  subgraph Desk["Desktop"]
    L[Loom: bar, windows, widgets, lock screen]
  end
  subgraph Sys["System services (user space)"]
    S1[windows] --- S2[files] --- S3[filesystems] --- S4[network] --- S5[sound]
    S6[session] --- S7[settings] --- S8[shell] --- S9[diskguard / disks] --- S10[manager]
  end
  subgraph Drv["Driver services (user space, one device kind each)"]
    D1[nvme] --- D2[xhci USB] --- D3[hda sound] --- D4[rtw89 Wi-Fi] --- D5[bluetooth] --- D6[intel-gpu]
  end
  subgraph K["Microkernel"]
    K1[memory] --- K2[tasks & cores] --- K3[interrupts] --- K4[channels] --- K5[checked calls] --- K6[IOMMU]
  end
  Apps --> Desk --> Sys --> Drv --> K
  Apps -. channels .-> Sys
```

### A driver that crashes

```mermaid
sequenceDiagram
  participant D as Wi-Fi service (rtw89)
  participant K as Microkernel
  participant M as manager service
  participant U as Desktop
  D->>K: fault (bad memory access)
  K->>K: stop only that service, take back its memory, interrupts and DMA
  K->>M: "rtw89 stopped"
  M->>K: start it again (after 5 failures in a minute: rest 1 minute)
  K->>D: fresh copy, same device rights only
  D-->>U: Wi-Fi back; the desktop never stopped
```

## 1. Boot

Our own UEFI bootloader reads the kernel and the start-up programs from the boot partition, collects the firmware's
facts (memory map, screen, ACPI tables) and hands over. When Odji is installed next to Windows, its boot menu lists
both systems; the EFI partitions of other systems are never written. The ISO carries a small boot partition and an
exFAT data partition for applications, fonts and firmware; started from a USB stick, settings are kept on the stick.

## 2. The microkernel

The kernel keeps only what cannot live anywhere else:

- **Memory:** physical frames, 4-level page tables, one address space per program, shared pages lent with rights.
- **Tasks and cores:** a preemptive scheduler on every core, threads, futexes, a watchdog that explains a stuck start.
- **Interrupts:** APIC/IOAPIC, MSI and MSI-X routed to the services that own a device; storm guards.
- **IOMMU (Intel VT-d):** each driver service can reach only the DMA memory the kernel lent it.
- **Channels:** shared-memory rings between programs and services, with "doors" that name who may open them; a
  question through a channel hands the core straight to the other side.
- **Checked system calls:** every address and length a program gives is checked; rights come from a signed-off list
  per program, never from what a program says about itself.

What it keeps on purpose because it is a matter of rights: the mount table, the lending of window pages, the lock
screen decision, and the checks around disk writes (sector grants).

## 3. Services

Everything else runs as user-space services, each with only the rights it needs and restarted alone when it fails
(after five failures in a minute it rests, and the rest of the system keeps working):

- **Drivers:** one service per device kind, following the order of Linux's drivers (read to understand, our own
  code). NVMe, AHCI, IDE, SD/eMMC, xHCI/EHCI/OHCI/UHCI USB, HD Audio, AC97, e1000/igb/virtio/RTL network cards,
  Realtek RTL8852AE and Qualcomm QCA9377 Wi-Fi, Bluetooth, I2C-HID touch devices, GPIO, Intel graphics, ACPI platform.
- **files / filesystems:** the folder tree, copies, the Trash, FAT/exFAT/NTFS/ext modules; every written sector is
  checked by the kernel against the volume it allowed. Writes survive power cuts at any point (tested by cutting
  after every write).
- **network:** TCP/IP, DNS, HTTP, TLS 1.3, the Wi-Fi station (WPA2/WPA3), time sync.
- **windows:** the window table and the screen output (brightness, night light, scaling, magnifier).
- **session / settings:** accounts (salted PBKDF2 hashes, constant-time checks), the assistant's permission
  decisions, the settings file.
- **disks / diskguard:** installer and formatting; the deciding service and the writing service are separate, and
  the kernel refuses by itself any write to another system's EFI partition.

## 4. Graphics

The desktop is drawn by the processor today, with damage tracking so only changed rectangles are rebuilt. On Intel
GPUs the `intel-gpu` service already flips pages at 60 Hz, copies with the GPU's copy engine, runs per-client page
tables and fences, and runs compute shaders written in **WGSL** and compiled by **our own shader compiler** (front
end, intermediate representation, Intel Gen12 back end, verified on an EU simulator). Composition of the whole
desktop on the GPU is the next step.

## 5. The desktop: Loom

Loom is a user program: bar, dock, launcher and app grid, menus, notifications, widgets, virtual desktops, window
snapping and animations, Alt+Tab, the lock screen. Three styles: **Frost** (glass with blur), **Tri** (solid) and
**Calme**. Text uses our own TrueType/CFF rasteriser with OFL fonts (Outfit, JetBrains Mono, Noto for other scripts).

## 6. Apertura, the web browser

- HTML parsing per the WHATWG standard, CSS cascade and layout (blocks, floats, positioning, flexbox, grids),
  pictures decoded by the system's picture service.
- **Our own JavaScript engine:** parser with early errors, lazy compilation, a register-based bytecode checked by a
  static verifier before it runs, generators, async functions, private class members; Test262 is used as test data.
- **Site isolation:** each site's scripts run in a separate process that the kernel confines (no network, no files,
  memory and CPU quotas); the browser keeps networking, cookies and storage.
- `fetch` and `XMLHttpRequest` with full CORS (preflights) decided by the browser, never by the page.
- Tracker and ad blocking (EasyList plus our own lists), third-party cookies refused, HSTS, private windows.


### How a page is loaded and protected

```mermaid
flowchart LR
  U[You type an address] --> B[Apertura browser process]
  B --> G{Guard}
  G -->|HTTPS only? HSTS?| N[network service<br/>TLS 1.3, certificates checked]
  G -->|EasyList + our lists:<br/>ad or tracker| X[Blocked before it is sent<br/>counted on the shield]
  N --> P[HTML / CSS parser<br/>and layout]
  P --> S[Site program<br/>one per site, confined by the kernel]
  S -->|scripts run here<br/>no network, no files| S
  S -->|fetch / XHR request| B
  B -->|CORS, cookies, filter lists| G
  P --> D[Display list] --> W[Window on the desktop]
```

- **Ad and tracker blocking happens before a request exists**: every address a page asks for (pictures, scripts,
  styles, `fetch`) goes through the filter lists first; a blocked request never reaches the network, and the shield
  shows the true count.
- **Third-party cookies are refused**, cookies of a private window live only in memory, and a site may ask
  to forget everything it stored.
- **Site isolation**: a site's scripts cannot read another site's pages, cookies or storage; if a site program
  freezes or crashes, only its tabs show "This page stopped".
- **JavaScript pipeline**: source → lexer → parser with early errors → scope resolution → lazy compilation to
  register bytecode → static verifier → virtual machine with a garbage collector and per-run limits (time, memory,
  stack).

## 7. Running other systems' programs

Programs of other systems run in **host processes**, each in its own address space: Linux ELF programs (static and
dynamic with their own loader), Windows PE programs with windows (user32/gdi32 subset), macOS Mach-O and Android dex
test programs. Larger compatibility is a later stage.

## 8. The assistant

The assistant is a user program, local (our own inference engine for GGUF models, with SIMD) or online with the
user's own API key. It acts only through a fixed list of real system actions; settings changes need a click on
Allow, and risky actions (deleting, writing, installing) show a red Yes/No window drawn by the system, never by the
AI. Applications declare their functions, so the assistant drives them by name.


```mermaid
sequenceDiagram
  participant You
  participant A as Assistant program
  participant S as session service (decides)
  participant K as Kernel (Permission window)
  participant P as Application or service
  You->>A: "Put the Calculator on the left and switch to dark mode"
  A->>S: call desktop.open_app {app: Calculator, place: left}
  S->>P: allowed (shows things only)
  A->>S: call settings.set_theme {value: dark}
  S->>K: needs Allow
  K->>You: Permission window, drawn by the system
  You->>K: Allow
  K->>P: change applied
```

## 9. Security rules kept throughout

- No outside code in the system; firmware blobs only, unchanged, with their licences.
- Passwords never stored or logged; private data encrypted on request (AES-256, PBKDF2).
- Drivers outside the kernel, DMA limited by the IOMMU.
- Disk writes only through file system modules, checked per sector; other systems' boot partitions never written.
- Reading the screen is allowed only to two named programs, during a user's click, with a visible sign.

## 10. How it is tested

Every change runs in QEMU with automated host tests (file systems with fsck after power cuts, crypto against test
vectors, the JavaScript engine against Test262, picture decoders against reference images, a shader EU simulator,
fuzzers) and screenshot comparisons; then on real laptops (an Intel Tiger Lake HP and an older Acer).
