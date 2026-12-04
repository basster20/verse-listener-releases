# Installing and running VSL

> **VSL 1.0.0 is available.** Download it from the
> [release](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.0). The installer is `VSL-Setup-1.0.0-x64.exe`
> (1,073,614,620 bytes, SHA-256 `913e3044766f8b8f02ae2e00f32fc29bf98a87ae405f9891ce401b2f106a18a9`); the portable archive is
> `VSL-Portable-1.0.0-x64.zip` (1,208,330,339 bytes, SHA-256 `6be94e2520df689c194cfce2744957716a2f010f1715eb9b5c5b018bfb61a58d`).

VSL needs no Python, no Git and no development tools. Everything it requires is
inside the installer or the portable archive.

## Option 1 — Installer (recommended)

1. Download [`VSL-Setup-1.0.0-x64.exe`](https://github.com/basster20/verse-listener-releases/releases/download/v1.0.0/VSL-Setup-1.0.0-x64.exe).
2. Verify its SHA-256 against `CHECKSUMS.sha256`.
3. Run it. It installs **per user** into
   `%LOCALAPPDATA%\Programs\VSL` and needs no administrator rights. Installing
   for all users is offered if you want it, and will prompt for elevation.
4. A Start Menu shortcut is created. A desktop shortcut is optional and off by
   default.
5. Start **VSL** from the Start Menu.

The installer shows the licence and third-party notices before installing.

### Uninstalling

Use *Settings → Apps → Installed apps → VSL → Uninstall*, or the
**Uninstall VSL** shortcut in the Start Menu.

Your themes, layouts and settings are kept in `%LOCALAPPDATA%\VSL\VSL` and are
**not** removed by uninstall or overwritten by an upgrade. Delete that folder
yourself if you want a clean slate.

## Option 2 — Portable

1. Download [`VSL-Portable-1.0.0-x64.zip`](https://github.com/basster20/verse-listener-releases/releases/download/v1.0.0/VSL-Portable-1.0.0-x64.zip).
2. Extract the **whole** archive to a folder you can write to. A path with
   spaces is fine; do not run from inside the ZIP.
3. Run `VSL.exe`.

No installation, no shortcuts, no registry entries other than the per-user
settings folder. To remove it, delete the folder.

## First run

1. The application window opens and the bundled Nemotron model is loaded from
   disk. This takes a few seconds the first time; nothing is downloaded.
2. Open **Settings → Audio** and choose the microphone or interface channel the
   preacher uses. Multi-channel interfaces can be pointed at a single channel.
3. Open **Outputs** and choose exactly one output: **VSL Direct**, **NDI** or
   **HDMI**, and set the resolution.
4. Speak a reference — "John chapter three verse sixteen" — or use the Bible
   browser to navigate manually.
5. `Alt+L` live, `Alt+B` blackout, `Alt+C` clear.

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| "Semantic resources missing" in diagnostics | Expected in this build; semantic paraphrase retrieval is not included. Reference, quotation and full-text retrieval still work. |
| NDI not listed in Outputs | The NDI runtime is bundled, but NDI needs a receiver on the same network. Check the Outputs panel for the specific reason. |
| No audio levels | The selected channel is silent or the device is exclusive to another application. Re-check **Settings → Audio**. |
| Output window on the wrong display | Choose the display in **Outputs**; the operator window and the output window are independent. |
| Antivirus warning | The installer is not code-signed. Verify the SHA-256 checksum before running. |
| Very slow first launch | The 700 MB model is being mapped from disk. Subsequent launches are faster. |

## Reporting a problem

Include the VSL version (shown in Settings → About), your Windows build, the
output mode in use, and the diagnostics export from **Settings → Diagnostics**.
