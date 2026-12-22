<p align="center">
  <img src="assets/logo.svg" alt="NetSpeedMonitor for Windows 11" width="640" />
</p>

<p align="center">
  <a href="https://github.com/ferrenza/NetSpeedMonitor-Windows11/releases/latest">
    <img src="https://img.shields.io/badge/release-v2.5.4.0--win11-2563EB?style=flat-square&labelColor=181C24" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/OS-Windows%2011-0078D4?style=flat-square&labelColor=181C24" alt="Windows 11" />
  <img src="https://img.shields.io/badge/arch-x64-475569?style=flat-square&labelColor=181C24" alt="x64" />
  <img src="https://img.shields.io/badge/distribution-binary%20releases-16A34A?style=flat-square&labelColor=181C24" alt="Binary Releases Only" />
</p>

<p align="center">
  Classic <b>NetSpeedMonitor 2.5.4.0 x64</b> ported cleanly to Windows 11 — no Explorer injection, no third-party taskbar tools.<br/>
  <a href="https://github.com/ferrenza/NetSpeedMonitor-Windows11/releases/latest"><b>Download Latest Release →</b></a>
</p>

---

## Screenshots (Tested on Windows 11 26H2, Build 26300)

### Taskbar Display (Transparent Per-Pixel Alpha)
![NetSpeedMonitor on Windows 11 Taskbar](screenshots/taskbar.png)

### Right-Click Menu & Windows 11 Options
![Context Menu with Windows 11 Options](screenshots/context-menu.png)

### Configuration Dialog
![Configuration Dialog](screenshots/settings.png)

### Data Traffic (SQLite3 Logging)
![Data Traffic Dialog](screenshots/data-traffic.png)

### About / Version Info
![About Dialog](screenshots/info.png)

---

## Why This Exists

The original **NetSpeedMonitor 2.5.4.0 x64** installer (`netspeedmonitor_2_5_4_0_x64_setup.msi`) no longer works on Windows 11 because:
1. The MSI blocks Windows versions other than XP / Server 2003 / Vista / Windows 7.
2. Windows 11 removed legacy `IDeskBand` / *Toolbars* support from `explorer.exe`.

This port bundles the **exact, unmodified** `nsm.dll` (`core_dll_601_x64` from the original MSI) together with `NetSpeedMonitor.exe` — a lightweight native Win32 x64 host that:
- Loads `nsm.dll` directly via COM (`DllGetClassObject` / `IDeskBand2`) **without injecting into `explorer.exe`**.
- Works on stock Windows 11 **without** StartAllBack, ExplorerPatcher, or Windhawk.
- Renders cleanly next to the system tray using per-pixel alpha transparency (`UpdateLayeredWindow`).
- Preserves all original features: real-time upload/download readout, balloon tooltip, SQLite3 traffic logging (`%APPDATA%\NetSpeedMonitor\data.db`), TCP/UDP Connections viewer, Configuration dialog, localization, and `config.xml`.
- Adds a **Windows 11 Options** submenu in the right-click menu:
  - Start with Windows
  - Dock: Right (next to Tray) / Dock: Left
  - Background: Transparent / Solid Taskbar
  - Restart NetSpeedMonitor
- Handles `explorer.exe` restarts (`TaskbarCreated`), system tray resizing, Z-order changes, theme changes (Dark/Light auto-contrast for default white text), and clean shutdown (`Close`).

---

## How to Use

1. Download **`NetSpeedMonitor_2.5.4.0_x64_Win11.zip`** from **[Releases](https://github.com/ferrenza/NetSpeedMonitor-Windows11/releases/latest)** and extract it.
2. **Portable mode**: run `NetSpeedMonitor.exe` (keep `nsm.dll` in the same folder).
   - First launch opens the original **Welcome to NetSpeedMonitor** setup dialog (Language, Network Interface, SQLite Traffic Logging). Click **Save** and it appears directly on the taskbar.
   - Subsequent launches start immediately on the taskbar.
3. **Permanent install** *(optional)*: run `Install.bat` to install into `C:\Program Files\NetSpeedMonitor` with a Start Menu shortcut, Installed Apps entry, and optional *Start with Windows*.
4. **How to turn off / pause** (since Windows 11 has no taskbar *Toolbars* toggle):
   - **Close completely**: right-click the speed readout → **Close** (or run `NetSpeedMonitor.exe --exit`).
   - **Pause / resume**: right-click the speed readout → **Monitoring Off** / **Monitoring On** (or double-click it).
   - **Uninstall**: run `Uninstall.bat` or remove via **Settings → Apps**.

### Optional Command-Line Flags
| Flag | Description |
| --- | --- |
| `--exit` | Cleanly closes the running instance |
| `--popup` | Uses owned popup overlay mode instead of taskbar child attachment |
| `--solid` | Uses solid taskbar background matching instead of transparency |
| `--debug` | Writes diagnostic log to `%TEMP%\nsm_win11.log` |
| `--uninstall-autostart` | Removes the Windows startup registry entry |

---

## SHA-256 Checksums (`v2.5.4.0-win11`)

| File | SHA-256 |
| --- | --- |
| `NetSpeedMonitor_2.5.4.0_x64_Win11.zip` | `BB561426A15550FCBFB05333689503D0F8FC66B459BA9A0E0BF51B2E3CF33505` |
| `NetSpeedMonitor.exe` | `24124FF3E0407BAF8422886908328FF92EDFF59674AF74BC14BC42DB766E8C9A` |
| `nsm.dll` *(original `core_dll_601_x64`)* | `D6107CF230994470AB64E47EBAC067FA6205F46DA4FD40BA49A993238C8A1DE4` |

---

## Ringkasan (Bahasa Indonesia)

Port kompatibilitas **NetSpeedMonitor 2.5.4.0 x64** untuk **Windows 11** (khusus **Releases** binary, tanpa source code di repo ini).
- Tidak perlu ExplorerPatcher / StartAllBack dan tidak inject ke `explorer.exe`.
- Pakai `nsm.dll` asli tanpa modifikasi biner — semua fitur & dialog 100% sama persis.
- Download `NetSpeedMonitor_2.5.4.0_x64_Win11.zip` di halaman **[Releases](https://github.com/ferrenza/NetSpeedMonitor-Windows11/releases/latest)**, ekstrak, lalu jalankan `NetSpeedMonitor.exe` (atau `Install.bat` untuk install permanen).
- Klik kanan angka speed di taskbar untuk membuka **Configuration**, **Data Traffic**, **Connections**, **Windows 11 Options**, atau **Close**.

---

## Credits & Notice

- **Original Software**: **NetSpeedMonitor 2.5.4.0 x64** (`nsm.dll`) — Copyright © 2006–2010 **Florian Gilles**. All rights to the original NetSpeedMonitor binary remain with the original author.
- **Windows 11 Compatibility Port & Release**: Packaged and maintained by **[@ferrenza](https://github.com/ferrenza)**.

*Disclaimer*: The original NetSpeedMonitor was distributed as freeware/donationware and its official website (`floriangilles.com`) is no longer active. `nsm.dll` is bundled unmodified purely for Windows 11 compatibility convenience. If the original copyright holder requests removal, this release will be taken down promptly.
