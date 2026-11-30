# Rukn — Scoop Bucket

**رُكن (Rukn)** is a premium Quran app for Windows: Quran text and audio, Tafsir,
adhkar, Hisn al-Muslim, prayer times, tasbih, a 35,000+ book Islamic library, and
Khatmah tracking with daily wird reminders. Offline-first, Arabic interface.

- 🌐 Website: https://rukn-monasser.vercel.app/
- 📦 Releases: https://github.com/BN-Nasser/Rukn-releases
- 📜 License: GPL-3.0

## Install

```powershell
scoop bucket add rukn https://github.com/BN-Nasser/scoop-rukn
scoop install rukn
```

## Update

```powershell
scoop update rukn
```

## Uninstall

```powershell
scoop uninstall rukn
```

## How it works

This bucket contains a single manifest, [`bucket/rukn.json`](bucket/rukn.json).
It downloads the official NSIS installer (`Rukn.Setup.<version>.exe`) from the
public releases mirror and installs it silently (`/S`).

The manifest includes `checkver` (GitHub mode, pointed at the public releases
mirror) and `autoupdate`, so new Rukn releases are picked up automatically:

```powershell
scoop checkver rukn   # check for a newer version
```

> **Note:** the releases do not currently publish a checksum file, so after a
> version bump the manifest hash is refreshed with Scoop's `checkhashes.ps1`
> (or automatically once a `SHA256SUMS.txt` asset is added to releases).
