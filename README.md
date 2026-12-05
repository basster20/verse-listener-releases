# VSL for Windows

VSL is a specialised **offline Bible presentation system for churches**. It listens
to the preacher through a microphone, recognises spoken Scripture references and
quotations, and presents the verse on screen through VSL Direct Output, NDI or
HDMI — entirely on the local machine.

VSL is proprietary software. Its **source code is private**; this repository only
publishes approved Windows binaries, checksums and documentation.

---

## Download VSL for Windows

<p align="center">
  <a href="https://github.com/basster20/verse-listener-releases/releases/download/v1.0.2/VSL-Setup-1.0.2-x64.exe">
    <strong>Download VSL 1.0.2 for Windows (64-bit installer)</strong>
  </a><br>
  <sub>Windows 11 x64 &middot; 1,077,157,336 bytes &middot; SHA-256 <code>6bfc2cc6&hellip;be4b6d</code></sub>
</p>

| | |
|---|---|
| Version | **1.0.2** |
| Installer | [`VSL-Setup-1.0.2-x64.exe`](https://github.com/basster20/verse-listener-releases/releases/download/v1.0.2/VSL-Setup-1.0.2-x64.exe) — 1,077,157,336 bytes |
| Portable (alternative) | [`VSL-Portable-1.0.2-x64.zip`](https://github.com/basster20/verse-listener-releases/releases/download/v1.0.2/VSL-Portable-1.0.2-x64.zip) — 1,215,201,225 bytes |
| SHA-256 checksums | [`CHECKSUMS.sha256`](CHECKSUMS.sha256) |
| Release notes | [`RELEASE_NOTES.md`](RELEASE_NOTES.md) |
| Installation | [`INSTALL.md`](INSTALL.md) |

Both archives contain the same application build, the Nemotron speech model, the
eight Bible editions, the full notice set **and the offline semantic retrieval
pack**. No Python, no Git and no network connection are required.

| Artifact | Purpose |
|---|---|
| `VSL-Setup-1.0.2-x64.exe` | Recommended. Per-user installer, Start Menu shortcut, optional desktop shortcut, normal uninstall. No administrator rights required. |
| `VSL-Portable-1.0.2-x64.zip` | Extract and run. No installation, no registry use beyond user settings. |

The previous release, VSL 1.0.1, remains available at
[`v1.0.1`](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.1).

---

## What VSL needs

| | |
|---|---|
| Operating system | Windows 11 x64 (Windows 10 1903+ should work; only Windows 11 was tested) |
| Python | **Not required.** The Python runtime, Qt, PySide6 and every native library are bundled. |
| Internet | **Not required.** Nothing is downloaded at startup or on first run. |
| Disk space | About 1.5 GB installed |
| Memory | 4 GB recommended; the speech model runs on CPU |
| Audio | Any Windows capture device; multi-channel interfaces supported |
| Output | A second display for VSL Direct Output/HDMI, or NDI for network video |

---

## What is in the box

- The VSL application, Qt 6.12 / PySide6 6.12 runtime, QML front end and all
  native libraries.
- **Nemotron Speech Streaming English 0.6B (Q8_0)** — the production speech
  recognition model, about 700 MB, loaded from disk and never re-downloaded.
- **NeMo-Speech.cpp 0.3.0** — the local inference server.
- **Bible corpus**: eight editions ship in both artifacts — King James Version
  and American Standard Version (public domain), the Biblica Open Yoruba
  Contemporary Bible, Biblica Igbo Contemporary Bible and Biblica Hausa Open
  Bible (CC BY-SA 4.0), and the English Standard Version, New American
  Standard Bible, New International Version, New King James Version and New
  Living Translation, distributed under the publisher authorization recorded
  in the source repository. Every edition keeps its copyright line; the
  notices ship in `assets/bible/rights/` and `NOTICES.md`.
- **Voice-controlled translation switching** across the eight voice-selectable
  editions (KJV, NKJV, NIV, NLT, ESV, NASB, Yoruba and Igbo), including
  combined commands such as "switch to Yoruba and open John 3:16".
- Fonts, backgrounds, themes, icons and the complete third-party notices.

## Known limitation in this release

**Semantic retrieval has a similarity floor.** A paraphrase whose best match
falls below the internal 0.6 cosine threshold returns *no* semantic result rather
than an unrelated verse; the engine then falls back to spoken and typed
references, exact-quotation matching and full-text search. A wrong verse on
screen is worse than no verse, so this is deliberate.

Live microphone capture, NDI delivery to OBS and HDMI output were exercised on
this build on one machine, but not across a range of hardware.
---

## Release status

**Version 1.0.2 is published.** Both artifacts are attached to the
[release](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.2).
V1.0.0 remains available at
[`v1.0.0`](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.0).

Conditions carried with this release:

1. **KJV territorial restriction.** The complete King James Version is public
   domain in the United States but subject to Crown rights in the United
   Kingdom. The package carries that restriction notice; do not distribute the
   complete KJV text in the UK without permission from Cambridge University
   Press. The other seven bundled editions are unaffected.
2. **NDI SDK terms.** The NDI runtime is redistributed under its own licence.
   The required notices and the trademark statement are bundled inside the
   application.
3. **Third-party notices.** Full licence texts for Qt/PySide6, NVIDIA Nemotron,
   NeMo-Speech.cpp, NDI and EmbeddingGemma, plus the font licences, ship inside
   the application under `resources\licenses\` and are reproduced in
   [NOTICES.md](NOTICES.md).
4. **No end-user licence agreement is presented.** VSL 1.0.2 ships without a
   EULA; installing and using it is at your discretion under the notices above.

## Verifying a download

Every published artifact is accompanied by a SHA-256 checksum in
[`CHECKSUMS.sha256`](CHECKSUMS.sha256). Verify before running:

```powershell
Get-FileHash .\VSL-Setup-1.0.2-x64.exe -Algorithm SHA256
```

The model file inside the bundle is separately checksummed
(`d9a01898d2a611c8764e23a1c2f45e70bbd5a425dc4de93692ac951dd603812d`) and is
verified by the application before the speech engine starts.

---

## Documentation

- [Installation and first run](INSTALL.md)
- [Release notes](RELEASE_NOTES.md)
- [Licence and third-party notices](NOTICES.md)

## Support

VSL is a specialist product for church presentation operators. Bug reports and
questions: open an issue in this repository. Please include the VSL version,
Windows build and output mode.

---

*NDI® is a registered trademark of Vizrt NDI AB. NVIDIA and Nemotron are
trademarks of NVIDIA Corporation. Biblica is a registered trademark of Biblica,
Inc. Qt and PySide6 are trademarks of The Qt Company Ltd.*
