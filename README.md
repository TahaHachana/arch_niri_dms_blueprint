---
title: "Arch + Niri + DankMaterialShell Installation Blueprint"
tags: [arch-linux, niri, dms, wayland, performance]
created: 2025-09-07
last_modified: 2025-09-07
---

# Arch + Niri + DankMaterialShell Installation Blueprint

## Table of Contents
1. [Pre-Installation Setup](#pre-installation-setup)
2. [Base Installation](#base-installation)
3. [System Configuration](#system-configuration)
4. [Desktop Environment](#desktop-environment)
<!--5. [Development Tools](#development-tools)
6. [Applications](#applications)
7. [Performance Optimization](#performance-optimization)
8. [Aesthetics & Customization](#aesthetics--customization)
9. [Troubleshooting](#troubleshooting)
10. [Verification Checklist](#verification-checklist)-->

---

## Pre-Installation Setup

1. Download Arch ISO and companion files
   - Official downloads: https://archlinux.org/download/#http-downloads
   - From the same mirror directory, download:
     - `archlinux-YYYY.MM.DD-x86_64.iso`
     - `archlinux-YYYY.MM.DD-x86_64.iso.sig` (the PGP signature)
     - `b2sums.txt` (checksums)
   - Keep all three files in the same directory.

2. Verify the BLAKE2b checksums
   - In the directory with the ISO and `b2sums.txt`, run:
     `b2sum -c b2sums.txt`
   - Expect “OK” for the ISO you downloaded.

3. Verify the PGP signature
   - Import the signing key via WKD:
     `gpg --auto-key-locate clear,wkd -v --locate-external-key pierre@archlinux.org`
   - Verify the signature (substitute the actual date):
     `gpg --verify archlinux-YYYY.MM.DD-x86_64.iso.sig archlinux-YYYY.MM.DD-x86_64.iso`

4. Create the bootable USB (this will erase the target device)
   - Identify the correct USB device:
     `lsblk -o NAME,SIZE,TYPE,MOUNTPOINT,FSTYPE,MODEL`
   - Unmount any mounted partitions on the USB (replace X with your device letter):
     `sudo umount /dev/sdX? || true`
   - Write the ISO (replace the paths and device accordingly):
     `sudo dd bs=4M if=/path/to/archlinux-YYYY.MM.DD-x86_64.iso of=/dev/sdX conv=fsync oflag=direct status=progress`
   - Flush buffers to be safe before removing:
     `sync`

5. Firmware/BIOS configuration
   - Disable Secure Boot.
   - Set boot priority to the USB for the first boot.

---

## Base Installation

### Network Connection

If using Wi‑Fi, connect with iwctl:

- Unblock radios if needed and identify your interface:
  - `rfkill list`
  - `rfkill unblock all`   # only if something is blocked
- Connect:
  - `iwctl`
    - `device list`                      # find your Wi‑Fi interface (e.g., wlan0 or wlp…)
    - `station <IFACE> scan`
    - `station <IFACE> get-networks`
    - `station <IFACE> connect <SSID>` # will prompt for passphrase if needed
  - `exit`
- Verify:
  - `ping -c 3 archlinux.org`

If using wired Ethernet, DHCP should be automatic on the Arch ISO. Verify with:
- `ping -c 3 archlinux.org`

### Automated Installation

- `archinstall`

Recommended selections in archinstall:
- Mirrors: choose 2–3 nearby regions.
- Disk: Partitioning → Default partitioning layout → select target disk.
- File system: Btrfs (default structure) with compression.
- Locale/Keymap: set language and keyboard layout.
- Hostname and Users: set root password; create a superuser; add to wheel (sudo).
- Network: NetworkManager.
- Timezone: select your timezone.

After install completes, reboot into the new system.

---

## System Configuration

### Connect to Wi‑Fi
- Enable Wi‑Fi radio (if off): `nmcli radio wifi on`
- Scan and list networks: `nmcli device wifi list`
- Connect: `nmcli device wifi connect <SSID> password <PASSWORD>`
- Verify connectivity: `ping -c 3 archlinux.org`

### System Utilities
- Install essentials: `sudo pacman -S --needed base-devel git`
- Improve pacman UX (edit `/etc/pacman.conf`):
  - Un-comment `Color`
  - Set `ParallelDownloads = 5` (or a number that suits your connection)

### Git Configuration
- Identity: `git config --global user.name "YOUR_USER_NAME"`; `git config --global user.email "YOUR_EMAIL_ADDRESS"`
- Defaults: `git config --global init.defaultBranch main`
- Workflow preference (optional): `git config --global pull.rebase true` (or `false` if you prefer no to rebase)

### Paru (AUR Helper)
- Prepare directory: `mkdir -p ~/Documents/code/archlinux && cd ~/Documents/code/archlinux`
- Clone and build: `git clone https://aur.archlinux.org/paru.git && cd paru && makepkg -si`
- Tips:
  - Always review `PKGBUILD` before building.
  - Run `makepkg` as a regular user (not root).

### Nvidia Driver
- Refer to this guide: https://gist.github.com/jatinkrmalik/86afb07cbe6abf5baa2d29d3842aa328

```bash
# For RTX 5080
sudo pacman -S nvidia-open nvidia-utils
```

---

## Desktop Environment

### Alacritty
- Install: `paru -S alacritty`

### Niri
- Install: `paru -S niri`
- Install important software:
```bash
paru -S gnome-keyring xwayland-satellite
# Verify that xdg-desktop-portal-gtk and xdg-desktop-portal-gnome are installed
paru -Q xdg-desktop-portal-gtk xdg-desktop-portal-gnome
```
- Docs: https://yalter.github.io/niri/
- Config path: `~/.config/niri/config.kdl`
- Manual test start (TTY): `niri-session`

### Login manager (greetd + tuigreet)
