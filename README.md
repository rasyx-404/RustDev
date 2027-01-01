<p align="center">
  <img src="assets/rustdev-banner.jpg" alt="RustDev — A local development environment for PHP, databases, and Node.js" width="100%" />
</p>

# RustDev — RasyaTech Developer

Lightweight local development server stack (**PHP**, **Apache**, **Nginx**, **MySQL/MariaDB**, **PostgreSQL**, **Redis**, **MongoDB**, **Node.js**, **phpMyAdmin**, **Git Bash**) built with **Rust + Tauri v2**.

> This repository hosts **public release binaries & package manifests only**. Source code is maintained in a separate private repository.

## Download & Install

### Option 1 — Windows Installer *(Recommended)*
Get the latest release from [**Releases**](https://github.com/rasyx-404/RustDev/releases/latest) — download **`RustDev_0.1.3_x64-setup.exe`** and run it:

| File | Size | Description |
| --- | --- | --- |
| `RustDev_0.1.3_x64-setup.exe` | 3.04 MB | Recommended Windows installer (NSIS — custom branded) |
| `RustDev_0.1.3_x64_en-US.msi` | 4.14 MB | Windows MSI installer |
| `rustdev.exe` | 10.77 MB | Standalone portable executable |

### Option 2 — Scoop Package *(Auto-verifies SHA-256)*
```powershell
scoop bucket add rustdev https://github.com/rasyx-404/RustDev
scoop install rustdev
```
*(Or direct install: `scoop install https://raw.githubusercontent.com/rasyx-404/RustDev/main/bucket/rustdev.json`)*

A **WinGet** singleton manifest is also included at [`packaging/winget/RasyaTech.RustDev.yaml`](packaging/winget/RasyaTech.RustDev.yaml).

## Latest Bundled Stack (One-Click Download)
| Component | Version | Component | Version |
| --- | --- | --- | --- |
| **PHP** *(NTS VS18 x64)* | `8.6.1` | **Node.js** *(LTS)* | `26.15.1` |
| **Apache** *(VS18 x64)* | `2.4.72` | **PostgreSQL** | `19.0-4` |
| **MariaDB** *(MySQL)* | `13.1.2` | **MongoDB** | `9.0.9` |
| **Nginx** *(Mainline)* | `1.31.11` | **Redis** | `8.12.2` |
| **phpMyAdmin** | `5.2.3` | **Git Bash** *(MinGit)* | `2.56.1.2` |

## Key Features
- **Fast Native Desktop App** with customizable **Liquid Glass** UI, Light / Dark / System themes, and **6 languages** (EN, ID, JA, ZH, ES, FR).
- **One-Click Setup & Signed Updates** — detached Ed25519 `minisign` + SHA-256 verification, real-time download progress bar with Cancel, auto-start servers, **RustDev App Update checker**, accurate semantic version comparison, and rollback history.
- **Quick App & Pretty URLs** — scaffold Blank PHP / Static HTML / Laravel projects in one click, custom local domains + `.test`/`.local`/`.localhost`, **HTTPS (`mkcert`)**, **Apply hosts (Admin)**, and auto-detected project roots.
- **Service, Port & Database Tools** — auto-fix port conflicts, version switching, PHP extension toggles, per-service `Conf`/`Log` shortcuts, live `RAM · CPU` metrics, **Create/Backup/Restore DB**, **HeidiSQL**, **Share Tunnel** (`cloudflared`/`ngrok`), **`sc.exe` Windows Services**, **Start with Windows**, and **Run as Admin**.
- **Clean Activity Log** — expandable, wrappable, copyable console with `OK` / `INFO` / `ERR` badges.
- **System Tray** — minimize to tray with localized quick actions (*Start All*, *Stop All*, *phpMyAdmin*, *www*, *php.ini*, *Config*).

## System Requirements
- **Windows 10 / 11 (x64)** with Microsoft Edge WebView2 Runtime (pre-installed on Windows 11).

<details>
<summary>Optional: Verify checksums (SHA-256)</summary>

Every release includes `SHA256SUMS.txt` alongside the installers.

```powershell
Get-FileHash .\RustDev_0.1.3_x64-setup.exe -Algorithm SHA256
```

</details>

## Notes
- Built with standard release optimization (`strip = true`, `lto = true`, no UPX/obfuscation).
- Binaries are not yet signed with a Windows Authenticode EV/OV certificate, so Windows SmartScreen may show an *Unknown publisher* prompt on first launch.
- Bug reports and feature requests are welcome in [**Issues**](https://github.com/rasyx-404/RustDev/issues).
