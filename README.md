# RustDev — RasyaTech Developer

Lightweight local development server stack (**PHP**, **Apache**, **Nginx**, **MySQL/MariaDB**, **PostgreSQL**, **Redis**, **MongoDB**, **Node.js**, **phpMyAdmin**, **Git Bash**) built with **Rust + Tauri v2**.

> This repository hosts **public release binaries only**. Source code is maintained in a separate private repository.

## Download

Get the latest Windows release from [**Releases**](https://github.com/rasyx-404/RustDev/releases/latest) — download **`RustDev_0.1.2_x64-setup.exe`** and run the installer:

| File | Size | Description |
| --- | --- | --- |
| `RustDev_0.1.2_x64-setup.exe` | 2.76 MB | Recommended Windows installer (NSIS) |
| `RustDev_0.1.2_x64_en-US.msi` | 3.88 MB | Windows MSI installer |
| `rustdev.exe` | 10.48 MB | Standalone portable executable |

## Key Features
- **Lightweight native desktop app** with customizable **Liquid Glass** UI, Light / Dark / System themes, and **6 languages** (EN, ID, JA, ZH, ES, FR).
- **One-Click Setup & 10-Component Signed Downloads** — PHP, Apache, MariaDB, phpMyAdmin, Nginx, Node.js LTS, Redis, Git Bash, PostgreSQL, and MongoDB verified via Ed25519 `minisign` + SHA-256, with real-time download bar, Cancel button, and auto-start.
- **Quick App & Pretty URLs** — create Blank PHP / Static HTML / Laravel projects in one click, custom local domains + `.test`/`.local`/`.localhost`, **HTTPS (`mkcert`)**, **Apply hosts (Admin)**, and auto-detected project roots.
- **Service, Port & Database Tools** — auto-fix port conflicts, version switching, PHP extension toggles, per-service `Conf`/`Log` shortcuts, live `RAM · CPU` metrics, **Create/Backup/Restore DB**, **HeidiSQL**, **Share Tunnel** (`cloudflared`/`ngrok`), **`sc.exe` Windows Services**, **Start with Windows**, and **Run as Admin**.
- **Clean Activity Log** — expandable, wrappable, copyable log console with `OK` / `INFO` / `ERR` badges.
- **System Tray** — minimize to tray with localized quick actions (*Start All*, *Stop All*, *phpMyAdmin*, *www*, *php.ini*, *Config*).

## System Requirements
- **Windows 10 / 11 (x64)** with Microsoft Edge WebView2 Runtime (pre-installed on Windows 11).

<details>
<summary>Optional: Verify checksums (SHA-256)</summary>

Every release includes `SHA256SUMS.txt` alongside the installers.

```powershell
Get-FileHash .\RustDev_0.1.2_x64-setup.exe -Algorithm SHA256
```

</details>

## Notes
- Built with standard release optimization (`strip = true`, `lto = true`, no UPX/obfuscation).
- Binaries are not yet signed with a Windows Authenticode EV/OV certificate, so Windows SmartScreen may show an *Unknown publisher* prompt on first launch.
- Bug reports and feature requests are welcome in [**Issues**](https://github.com/rasyx-404/RustDev/issues).
