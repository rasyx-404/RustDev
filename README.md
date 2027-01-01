# RustDev — RasyaTech Developer

Lightweight local development server stack (**PHP**, **Apache**, **Nginx**, **MySQL/MariaDB**, **PostgreSQL**, **Redis**, **MongoDB**, **Node.js**, **phpMyAdmin**, **Git Bash**) built with **Rust + Tauri v2**.

> This repository hosts **public release binaries only**. Source code is maintained in a separate private repository.

## Download

Get the latest Windows release from [**Releases**](https://github.com/rasyx-404/RustDev/releases/latest) — download **`RustDev_0.1.1_x64-setup.exe`** and run the installer:

| File | Size | Description |
| --- | --- | --- |
| `RustDev_0.1.1_x64-setup.exe` | 2.67 MB | Recommended Windows installer (NSIS) |
| `RustDev_0.1.1_x64_en-US.msi` | 3.76 MB | Windows MSI installer |
| `rustdev.exe` | 10.06 MB | Standalone portable executable |

## Key Features
- **Lightweight native desktop app** with customizable **Liquid Glass** UI, Light / Dark / System themes, and **6 languages** (EN, ID, JA, ZH, ES, FR).
- **One-Click Setup & Live Downloads** — signed component manifest (`minisign` + SHA-256), real-time download progress bar (MB/total, stage indicator, Cancel button), and optional auto-start for downloaded servers.
- **Service & Port Manager** — auto-detects and resolves port conflicts automatically, supports version switching, **Start with Windows**, and **Run as Administrator**.
- **System Tray** — minimize to tray with localized quick actions (*Start All*, *Stop All*, *phpMyAdmin*, *www*, *php.ini*, *Config*).
- **Pretty URLs & Local HTTPS** — automatic `.test` / `.local` / `.localhost` virtual host generation with optional `mkcert` SSL certificates.
- **Safe Updates & Backups** — automatic DB backup before major upgrades (retains latest 5 backups) and rollback history.

## System Requirements
- **Windows 10 / 11 (x64)** with Microsoft Edge WebView2 Runtime (pre-installed on Windows 11).

<details>
<summary>Optional: Verify checksums (SHA-256)</summary>

Every release includes `SHA256SUMS.txt` alongside the installers.

```powershell
Get-FileHash .\RustDev_0.1.1_x64-setup.exe -Algorithm SHA256
```

</details>

## Notes
- Built with standard release optimization (`strip = true`, `lto = true`, no UPX/obfuscation).
- Binaries are not yet signed with a Windows Authenticode EV/OV certificate, so Windows SmartScreen may show an *Unknown publisher* prompt on first launch.
- Bug reports and feature requests are welcome in [**Issues**](https://github.com/rasyx-404/RustDev/issues).
