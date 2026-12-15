---
stub: true
description: >-
  Windows registry keys created by MuseScore — install paths, uninstall keys,
  HKCU and HKLM entries for sysadmin automation and cleanup.
tags:
  - music-notation
  - audio
  - HKCU
  - HKLM
  - msi-installer
---

<!-- Community stub: paths below are best-effort estimates. Verify against a live installation before removing stub: true. -->

# MuseScore

**Version tested:** *community contribution needed — install and verify*
**Installer type:** `.msi`

## 📦 Package Managers

| Manager | Command |
|---------|---------|
| **winget** | `winget install MuseScore.MuseScore` |
| **choco** | `choco install musescore` |
| **scoop** | `scoop install musescore` |

## 📁 Registry Paths

| Hive | Path | Purpose |
|------|------|---------|
| `HKCU` | `SOFTWARE\MuseScore\MuseScore` | Application settings and preferences |
| `HKLM` | `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\MuseScore` | Uninstall entry (named key) |
| `HKLM` | `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\{GUID}` | Uninstall entry (MSI GUID — verify on live install) |

## 🔑 Keys

| Path | Hive | Value Name | Type |
|------|------|------------|------|
| `SOFTWARE\MuseScore\MuseScore` | `HKCU` | *(verify key names and values against a live installation)* | REG_SZ |
| `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\MuseScore` | `HKLM` | `DisplayName` | REG_SZ |
| `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\MuseScore` | `HKLM` | `DisplayVersion` | REG_SZ |
| `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\MuseScore` | `HKLM` | `InstallLocation` | REG_EXPAND_SZ |
| `SOFTWARE\Microsoft\Windows\CurrentVersion\Uninstall\MuseScore` | `HKLM` | `UninstallString` | REG_SZ |

## 📝 Notes

- **Installer type:** `.msi`
- **Winget ID:** `MuseScore.MuseScore`
- This stub was auto-generated from the app backlog. Registry paths above are best-effort estimates.
- Please install MuseScore on a clean Windows environment, run `reg export` on the listed paths, and update this file with confirmed values.
- See [CONTRIBUTING.md](https://github.com/samibs/Registry-Keys-for-Open-Source-Applications-on-Windows/blob/main/CONTRIBUTING.md) for the contribution workflow.