# Trying Odji OS on a real PC and sending a diagnostic

This guide explains how to make the USB stick, set up the PC, start Odji, type the useful commands and send the
diagnostic report. These reports are how drivers (Wi-Fi, sound, touch screen, graphics...) get written and fixed.
Version française : [GUIDE.fr.md](GUIDE.fr.md).

> Odji OS is test software. It runs from the USB stick and installs nothing on the PC unless you ask it to.
> For a first try, do not open the partitions of the PC's own disk, and use a stick without important files.

## 1. What you need

- A 64-bit PC with UEFI (almost every PC since 2012). Very old "BIOS only" PCs are not supported.
- A USB stick of 1 GB or more. **Everything on it will be erased.**
- The files on the [downloads](https://github.com/zasami/Odji-os/tree/downloads) ([odji-os.7z](https://github.com/zasami/Odji-os/raw/downloads/odji-os.7z), [OdjiStick.exe](https://github.com/zasami/Odji-os/raw/downloads/OdjiStick.exe)) branch: `odji-os.7z` (the
  compressed image) and, on Windows, `OdjiStick.exe`.

## 2. Make the stick

### On Windows (easiest)

1. Download `OdjiStick.exe` and `odji-os.7z` into the same folder.
2. Unpack the `.7z` (right click › Extract all, or 7-Zip): you get `odji-os-vX.iso`.
3. Plug in the stick, then run `OdjiStick.exe`. Windows may say "unknown publisher": the program is not signed yet;
   click "More info › Run anyway".
4. It finds the image by itself (or use "Choose..."). Choose the stick, then click **Write**.
5. When it is done, eject the stick.

Or use **Rufus** in "DD" mode.

### On Linux

```sh
7z x odji-os.7z
lsblk                              # find the stick, e.g. /dev/sdb (NOT the PC's disk!)
sudo dd if=odji-os-vX.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

### On macOS

```sh
diskutil list                      # find the stick, e.g. /dev/disk4
diskutil unmountDisk /dev/diskN
sudo dd if=odji-os-vX.iso of=/dev/rdiskN bs=4m
```

## 3. Set up the PC (once)

1. Open the firmware settings (UEFI/BIOS) while the PC starts. The key depends on the brand:

   | Brand | Settings (setup) | Boot menu |
   |---|---|---|
   | HP | F10 | F9 (or Esc then F9) |
   | Acer | F2 | F12 (sometimes switched on in setup) |
   | Dell | F2 | F12 |
   | Lenovo | F1 or F2 | F12 (or the small Novo button) |
   | ASUS | F2 or Del | F8 or Esc |
   | MSI | Del | F11 |

2. **Turn off Secure Boot** (Odji is not signed yet), usually under "Security" or "Boot".
3. Keep **UEFI** mode (not "Legacy" or "CSM").
4. Save and exit (often F10).

With BitLocker, changing these settings can make Windows ask for its recovery key at the next start: write it down
first (Microsoft account › Devices).

## 4. Start Odji

1. Plug in the stick, switch on the PC and press the **boot menu** key (table above).
2. Choose the USB stick (often "UEFI: stick name").
3. The Odji logo appears, then the lock screen: press **Enter** (no password at first).
4. The desktop appears. Open the **terminal** with **Ctrl+Alt+T**.

### If the start stops

- If the start-up screen stays more than 20 seconds after "Ready", Odji draws what it knows over it: **take a photo**;
  it says where the start stopped.
- **Safe start**: hold **S** (or F8) while the PC starts. Odji then starts with its log on screen, on one core, without
  the newest drivers (Realtek SD reader, Realtek Wi-Fi, I2C touchpad: use a USB mouse). The next start is normal.

## 5. Commands to type

In the terminal (Ctrl+Alt+T):

| Command | What it shows |
|---|---|
| `diagnose` | **The whole report**: every command below in one file |
| `hardware` | The processor and every PCI device (their numbers) |
| `services` | Every driver: running, waiting, stopped, and why |
| `services log NAME` | What one driver logged (e.g. `services log rtw89`, `services log xhci`) |
| `usb` | USB controllers, ports and devices |
| `disks` | Disks and partitions |
| `net`, `wifi chip`, `wifi` | The network, the Wi-Fi chip's start, the networks heard |
| `wifi join NAME PASSWORD` | Join a Wi-Fi network (the password is never written in the log) |
| `bluetooth` | The Bluetooth chip and the devices heard |
| `sound`, `beep` | Sound cards; a beep to try the sound |
| `battery`, `acpi`, `touchpad`, `touchscreen` | Laptops: battery, firmware, touchpad and touch screen |
| `gpu`, `display`, `brightness` | Graphics card, screen, brightness |

On an Intel graphics card you can also try `gpu engine test` then `gpu` (short tests that go back to the normal
picture by themselves).

## 6. Send the diagnostic

1. In the terminal type **`diagnose`** (or ask the assistant "make a diagnostic").
   The report is written to `Documents/diagnostic-DATE-TIME.txt` **and at the top of the USB stick**.
2. Shut Odji down and plug the stick into another PC: the file is on the stick's **ODJIDATA** partition.
3. **Read the file before you publish it.** It never holds a password or key (they are replaced by `[hidden]`), but it
   does hold your hardware's names and the names of Wi-Fi networks and Bluetooth devices heard around you. Delete
   what you do not want to show.
4. Open a ["Hardware report" issue](https://github.com/zasami/Odji-os/issues/new?template=hardware-report.md) and drop
   the `.txt` file in it (and any screen photos).

Odji itself sends nothing over the Internet: you choose to publish the file.
