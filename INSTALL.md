# Installing and running LVX 2.0.0

> **LVX 2.0.0 is the current release.** Download it from the
> [release page](https://github.com/basster20/verse-listener-releases/releases/tag/v2.0.0).
> The installer is `LVX-Setup-2.0.0-x64.exe` (1,077,415,749 bytes,
> SHA-256 `cfbb03baea40985d31ccd99e4161148f218855f0d59512e5dbc7208db873f8d9`); the portable archive is
> `LVX-Portable-2.0.0-x64.zip` (1,215,395,946 bytes, SHA-256 `99adbc7010480db153fdb3cc1590eb25a7df73a5f05f0bc55e782ee081061080`).

LVX needs no Python, no Git and no development tools. Everything it requires is
inside the installer or the portable archive.

## Option 1 — Installer (recommended)

1. Download
   [`LVX-Setup-2.0.0-x64.exe`](https://github.com/basster20/verse-listener-releases/releases/download/v2.0.0/LVX-Setup-2.0.0-x64.exe).
2. Verify its SHA-256 against `CHECKSUMS.sha256`.
3. Run it. It installs **per user** into `%LOCALAPPDATA%\Programs\LVX` and needs
   no administrator rights.
4. A Start Menu shortcut is created. A desktop shortcut is optional and off by
   default.
5. Start **LVX** from the Start Menu.

The installer shows the licence and third-party notices before installing.
Windows SmartScreen may warn because the build is not code-signed; choose
**More info → Run anyway** only if the download came from this release page and
the checksum matches.

### Upgrading from VSL

Close VSL/LVX, then run the LVX 2.0.0 installer. It upgrades the existing
installation in place and removes the old VSL executable and shortcuts. On the
first launch LVX copies the old settings folder to `%LOCALAPPDATA%\LVX\LVX`
once; the old `%LOCALAPPDATA%\VSL\VSL` folder is left in place. Speech-model and
log folders under `%LOCALAPPDATA%\VSL` remain for compatibility.

A portable copy stored elsewhere is not touched by the installer or uninstaller.

### Uninstalling

Use *Settings → Apps → Installed apps → LVX → Uninstall*, or the
**Uninstall LVX** shortcut in the Start Menu. Close LVX first. The uninstaller
closes only processes whose executable is inside this installation.

Your themes, layouts and settings are kept in `%LOCALAPPDATA%\LVX\LVX` and are
**not** removed by uninstall or overwritten by an upgrade. Delete that folder
yourself if you want a clean slate.

## Option 2 — Portable

1. Download
   [`LVX-Portable-2.0.0-x64.zip`](https://github.com/basster20/verse-listener-releases/releases/download/v2.0.0/LVX-Portable-2.0.0-x64.zip).
2. Extract the **whole** archive to a folder you can write to. A path with
   spaces is fine; do not run from inside the ZIP.
3. Run `LVX.exe`.

No installation, no shortcuts and no registry entries beyond the per-user
settings location. The portable package contains the same build as the
installer.

## Verify a download

PowerShell:

```powershell
Get-FileHash .\LVX-Setup-2.0.0-x64.exe -Algorithm SHA256
Get-Content .\CHECKSUMS.sha256
```

Linux/macOS:

```bash
sha256sum -c CHECKSUMS.sha256
```

## First run

1. Wait for the startup screen to close.
2. Open **Settings → Audio** and choose the microphone and, on a multichannel
   interface, the production input channel.
3. Use **Test input** and **Test channels**.
4. Open **Outputs** and choose NDI, LVX Direct Output or HDMI; set the
   resolution and target display.
5. Open the Bible panel, choose a translation and test “John 3:16”.
6. Read the [README](README.md) for the full operating manual.

## Requirements

- Windows 11 x64 tested; Windows 10 1903+ expected.
- 4 GB RAM minimum, 8 GB recommended.
- About 2.2 GB free disk space.
- A Windows capture device; an audio interface is recommended for a dedicated
  preacher channel.
- A second display or an NDI receiver for presentation output.
- No internet connection for normal operation.

## Support

Use the [release page](https://github.com/basster20/verse-listener-releases/releases)
for downloads and known limitations. Inside LVX, **Settings → Send feedback**
opens a pre-filled GitHub issue when a feedback destination is configured; LVX
never submits it for you.
