# Installation and Setup

## Windows 10 / 11
1. Download **`RAINA-Setup-1.0.0.exe`** (or `RAINA-Portable-1.0.0-win-x64.zip`) from [Releases](https://github.com/arindemaurice/RAINA/releases).
2. Double-click `RAINA-Setup-1.0.0.exe` — no admin rights or external Python/Tcl installation required.
3. Legacy **RYNA** installations are automatically deactivated and removed during setup. (Standalone cleanup script: `Deactivate-And-Delete-RYNA.bat`.)
4. **Controls:** Say **"Hello RAINA"** hands-free, **Left-Click** RAINA to talk/interrupt, or **Right-Click** RAINA to open Settings & System Control.

## macOS 13+ (Apple Silicon & Intel)
1. Download **`RAINA-1.0.0-macOS.dmg`** and drag `RAINA.app` into `/Applications`.
2. On first launch, clear Gatekeeper quarantine if prompted:
   ```bash
   xattr -cr /Applications/RAINA.app && open /Applications/RAINA.app
   ```
3. Grant **Microphone** permission when prompted.

## Linux (Ubuntu, Debian, Mint, Fedora, Arch)
- **Debian / Ubuntu / Mint:**
  ```bash
  sudo apt install ./RAINA_1.0.0_amd64.deb
  raina
  ```
- **Universal AppImage:**
  ```bash
  chmod +x RAINA-1.0.0-Linux-x86_64.AppImage
  ./RAINA-1.0.0-Linux-x86_64.AppImage
  ```

## Android 8.0+ (Standalone Phone Management System)
1. Install **`RAINA-Mobile-1.0.0.apk`** on your phone.
2. Use the **`◉ Mini`** button to float a compact `54dp` draggable RAINA icon over other apps.
3. Tap the small **`🖥`** header icon whenever you want to link/sync with your PC on shared Wi-Fi.

## iOS / iPadOS 16+
- Sideload **`RAINA-iOS-1.0.0-Unsigned.ipa`** via AltStore/Sideloadly, or open `RAINA-iOS-Standalone.html` in Safari and choose **Share → Add to Home Screen**.
