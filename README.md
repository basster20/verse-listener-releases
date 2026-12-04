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
  <strong>Download not yet available</strong><br>
  <sub>No Windows build has been published. Nothing on this page downloads VSL.</sub>
</p>

| | |
|---|---|
| **Build status** | **Ready.** Version **1.0.0** was built and verified on Windows 11 x64 — the installer installed, launched and uninstalled cleanly, and the portable archive extracted to a path with spaces and launched. |
| **Public distribution status** | **Not approved.** The conditions in [Release status](#release-status) are unresolved, so no binary is offered here. |

The button that will appear here is deliberately **inactive**. There is no
installer asset to link to, and this page will not link to one until it is
genuinely downloadable without authentication.

When the release is published it will consist of exactly two artifacts:

| Artifact | Purpose |
|---|---|
| `VSL-Setup-<version>-x64.exe` | Recommended. Per-user installer, Start Menu shortcut, optional desktop shortcut, normal uninstall. No administrator rights required. |
| `VSL-Portable-<version>-x64.zip` | Extract and run. No installation, no registry use beyond user settings. |

Both contain the same verified application build, model and Bible corpus.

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
- **Bible corpus**: King James Version and American Standard Version (public
  domain), plus the Biblica Open Yoruba Contemporary Bible, Biblica Igbo
  Contemporary Bible and Biblica Hausa Open Bible (CC BY-SA 4.0).
- Fonts, backgrounds, themes, icons and the complete third-party notices.

## Known limitation in this build

**Semantic (paraphrase) retrieval is not included.** Precomputed semantic
retrieval resources are not part of this build. Retrieval works through spoken
and typed references, exact-quotation matching and full-text search; a
paraphrase that shares no words with the verse will not be found. VSL reports
the semantic path as `resources-missing` rather than returning an unrelated
verse. This is recorded in the release notes.

---

## Release status

Public download is **pending** these conditions:

1. **End-user licence.** The EULA is drafted but not legally reviewed. A binary
   cannot be offered publicly until users have terms they can accept.
2. **KJV in the United Kingdom.** The complete King James Version is public
   domain in the US but subject to Crown rights in the UK. UK distribution of
   the complete text needs Cambridge University Press permission, so the release
   carries a territorial restriction notice.
3. **NDI SDK terms.** The NDI runtime is redistributable with conditions
   (EULA flow-down, current SDK, trademark statement); those notices are
   bundled, and the release checklist confirms the SDK is current.
4. **Ownership attestation.** The owner's sole-authorship attestation for all
   components is being recorded.

None of these is a technical defect in the build. They are permissions and
paperwork that must be complete before a public binary exists.

The repository's [Releases page](https://github.com/basster20/verse-listener-releases/releases)
is currently **empty**: no release, tag or asset has been created, so nothing is
being withheld silently. When the conditions above are cleared it will carry
`VSL-Setup-<version>-x64.exe`, `VSL-Portable-<version>-x64.zip` and
`CHECKSUMS.sha256`, and the download button above will link directly to the
installer.

---

## Verifying a download

Every published artifact is accompanied by a SHA-256 checksum in
[`CHECKSUMS.sha256`](CHECKSUMS.sha256). Verify before running:

```powershell
Get-FileHash .\VSL-Setup-1.0.0-x64.exe -Algorithm SHA256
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
