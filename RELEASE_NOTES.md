# VSL 1.0.0 — Windows x64 release notes

**Status:** built and verified, **not yet published**. See the release status
section of the [download page](README.md).

| | |
|---|---|
| Application version | **1.0.0** |
| Platform | Windows 11 x64 (Windows 10 1903+ expected; only Windows 11 tested) |
| Build date | 2026-12-04 |
| Source revision | `cfb5093` (private repository `basster20/verse-listener`, branch `main`) |
| Installer | `VSL-Setup-1.0.0-x64.exe` — 825,873,419 B |
| Portable | `VSL-Portable-1.0.0-x64.zip` — 951,235,440 B |
| Bundle | 1,381.6 MiB / 3,323 files (the installer adds the uninstaller) |

## Changes since the previous build

This build differs from the N-1.13.5 build only in third-party notices:

- **Figtree** now ships its own licence file,
  `resources/licenses/fonts/Figtree-OFL.txt` — the official Google Fonts
  `OFL.txt` published with the font — and its copyright statement reads exactly
  `Copyright 2022 The Figtree Project Authors`, without the `(c)` the earlier
  notice had added.
- The Inter notice and `resources/licenses/fonts/OFL-1.1.txt` are **unchanged**.
- **No application code, speech model, Bible corpus or configuration changed.**
  The model hash (`d9a01898…`) and all five corpus checksums are identical to the
  previous build, which is what makes the artifact-hash change attributable to
  the notices alone.

Both Figtree files remain byte-identical to the Google Fonts release.

## Build configuration

| Component | Version |
|---|---|
| Python | 3.13.7 (CPython, embedded) |
| PyInstaller | 6.16.0 (onedir, console-less) |
| PySide6 / shiboken6 | 6.12.0 |
| numpy / scipy | 2.5.4 / 1.16.3 |
| onnxruntime / tokenizers | 1.32.0 / 0.23.3 |
| sounddevice / psutil / websockets | 0.5.6 / 7.2.2 / 17.4 |
| ndi-python | 6.3.2.6 (NDI runtime 6.3.2.0 bundled) |
| Inno Setup | 6.x, `lzma2/ultra64` solid compression |

Build command: `scripts/build_release.py` → `packaging/VSL.iss` →
`scripts/make_portable.py`. The bundle manifest (`bundle-manifest.json`, shipped
inside the application) records a SHA-256 for every component.

## Speech model (versioned independently of the application)

| | |
|---|---|
| Model | NVIDIA Nemotron Speech Streaming English 0.6B |
| Revision | `ebe59e5a817142986528bbbee5dba8db7b38ed50` |
| File | `nemotron-speech-streaming-en-0.6b.q8_0.gguf` |
| Size | 699,872,960 B |
| SHA-256 | `d9a01898d2a611c8764e23a1c2f45e70bbd5a425dc4de93692ac951dd603812d` |
| Runtime | NeMo-Speech.cpp 0.3.0 (Apache-2.0) |
| Right context | 1 frame (production configuration, unchanged) |
| Licence | NVIDIA Open Model License Agreement + NOTICE, installed under `resources\licenses\nvidia\` |

The application verifies size and SHA-256 before starting the speech engine and
never substitutes another model. The model is loaded once from disk; nothing is
downloaded at startup.

## Bible corpus (versioned independently of the application)

Corpus set dated 2026-11-27, integrity-checked by `assets\bible\SHA256SUMS` on
every build and re-verified inside the packaged bundle.

| Translation | Verses | Rights |
|---|---|---|
| King James Version (`kjv`) | 31,102 | Public domain (US); Crown rights in the UK |
| American Standard Version (`asv`) | 31,086 | Public domain |
| Biblica Open Yoruba Contemporary Bible (`yoruba`) | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica Igbo Contemporary Bible (`igbo`) | 31,103 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica Hausa Open Bible (`hausa`) | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |

Each corpus is 66 books / 1,189 chapters with no duplicate verse ids and no
empty verses. Attribution pages for the CC BY-SA editions ship in
`assets\bible\rights\`.

**UK restriction:** the complete KJV may not be used in the United Kingdom
without permission from Cambridge University Press. The other four translations
are unaffected.

## Semantic index

**Not included in this release.** Semantic retrieval resources are absent from
the build, so the semantic path reports `resources-missing` and the engine uses
reference, quotation and BM25 text retrieval only.

- Semantic index version: **n/a**
- Corpus compatibility: **not established**

A paraphrase that shares no wording with the verse will not be found. A
quotation that does share wording will be. The diagnostic is explicit; VSL does
not present an unrelated verse as a semantic match.

## What works in this build

- Spoken and typed Scripture references, including book aliases and progressive
  phrases.
- Quotation matching (shingle) and BM25 full-text retrieval.
- Manual Bible navigation across all five translations.
- VSL Direct Output, NDI and HDMI output selection with configurable resolution.
- Themes, slides, alerts and the theme designer.
- Multichannel audio capture with channel selection.
- Offline operation: no network access is required at any point.

## Known limitations

1. **No semantic (paraphrase) retrieval** — see above.
2. **KJV is not licensed for UK distribution** as a complete text.
3. **Unsigned binaries** — Windows SmartScreen will warn on first run. Verify the
   SHA-256 in `CHECKSUMS.sha256`.
4. **Not code-signed, so no automatic updates.** Application, model and corpus
   updates are separate downloads.
5. **Model-ready time and ASR latency unmeasured** — the release was validated
   headlessly; see the validation report.

## Updating

Application, speech model and Bible corpus are versioned **separately** and must
not be mixed across versions:

| Update | How it is identified |
|---|---|
| Application | `1.0.0` — installer version and `bundle-manifest.json` |
| Model | Hugging Face revision `ebe59e5a…` and its SHA-256 |
| Corpus | corpus set date `2026-11-27` and `assets\bible\SHA256SUMS` |

A semantic index, when it exists, is a fourth independently versioned component
and must match the bundled corpus before it is installed. No release will
silently replace the corpus or the index with an incompatible version: the
loader validates the matrix row count against the map, and the corpus checksums
are verified at build time.

## Verifying the download

```powershell
Get-FileHash .\VSL-Setup-1.0.0-x64.exe -Algorithm SHA256
```

Compare with `CHECKSUMS.sha256`. The application additionally verifies the
speech model's SHA-256 before the engine starts.

## Third-party notices

See [NOTICES.md](NOTICES.md) and the installed `resources\licenses\` tree,
which contains the licence bundle generated from the build environment
(67 files, indexed at `resources\licenses\python\INDEX.md`).

NDI® is a registered trademark of Vizrt NDI AB. NVIDIA and Nemotron are
trademarks of NVIDIA Corporation. Biblica is a registered trademark of Biblica,
Inc.
