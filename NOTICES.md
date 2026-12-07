# LVX third-party notices

LVX bundles the components below. Full licence texts are installed under
`resources/licenses/` and are also kept in this repository. This notice
must accompany every LVX installer and installed copy.

## Qt / PySide6

LVX uses PySide6 6.12.0 and the Qt 6 libraries it provides, under the
**GNU Lesser General Public License, version 3 (LGPLv3)**. Qt and PySide6 are
copyright The Qt Company Ltd. and contributors. LVX links to the Qt shared
libraries dynamically; the unmodified Qt/PySide6 libraries are replaceable in
the installed directory, and the corresponding source is available from
<https://download.qt.io/official_releases/QtForPython/> and
<https://code.qt.io/>. Licence text: `resources/licenses/qt/LGPL-3.0.txt`.
LVX does not statically link Qt and does not modify Qt or PySide6.

### LGPL written offer and relinking

LVX distributes the Qt and PySide6 shared libraries as unmodified DLLs in the
installed directory (`PySide6/`, `shiboken6/`, and the Qt plugins). They are
loaded at run time, not linked into `LVX.exe`.

To exercise the LGPLv3 right to modify and relink:

1. Install LVX to a writable directory (the default per-user install is
   writable by the installing user).
2. Replace the relevant `.dll` under `PySide6/` or `shiboken6/` with your own
   build of the same Qt/PySide6 version (6.12.0), keeping the file name.
3. Start `LVX.exe`. No recompilation of LVX is required.

If an LVX build ever statically links Qt or modifies a Qt/PySide6 library, the
corresponding complete source for the modified library will be made available
on written request to the copyright holder, valid for three years from the
date of distribution. Qt 6 source for version 6.12.0 is also publicly available
at <https://code.qt.io/cgit/qt/> and the PySide6 source at
<https://code.qt.io/cgit/pyside/pyside-setup.git/>.

## NVIDIA Nemotron Speech Streaming English 0.6B

The speech recognition model is
`nvidia/nemotron-speech-streaming-en-0.6b`, revision
`ebe59e5a817142986528bbbee5dba8db7b38ed50` (Q8_0 GGUF,
SHA-256 `d9a01898d2a611c8764e23a1c2f45e70bbd5a425dc4de93692ac951dd603812d`,
699,872,960 bytes), distributed under the **NVIDIA Open Model License
Agreement** (last modified 24 October 2025).

> Licensed by NVIDIA Corporation under the NVIDIA Open Model License

The agreement permits reproduction and distribution of the model provided
recipients receive a copy of the agreement and the attribution notice above;
both are installed at `resources/licenses/nvidia/` (`NVIDIA-Open-Model-License.pdf`
and `NOTICE.txt`). NVIDIA and Nemotron are trademarks of NVIDIA Corporation.
Model outputs are not claimed by NVIDIA.

The model weights are a separate, clearly identified component: an LVX
application update and a model update are versioned and checksummed
independently (see `resources/model-runtime-manifest.json`).

## NeMo-Speech.cpp runtime (Apache-2.0)

The inference server under `runtime/nemo-speech/0.3.0/` is **NeMo-Speech.cpp
0.3.0** (upstream tag `v0.3.0`, source revision
`69154fdf9de0e77f7c62d4472245fff7c79fd8f5`), copyright NVIDIA Corporation and
contributors, licensed under the **Apache License, Version 2.0**, not the
NVIDIA Open Model License.

- Licence text: `runtime/nemo-speech/0.3.0/LICENSE`
- Attribution: `runtime/nemo-speech/0.3.0/NOTICE`
- Additional component notices: `runtime/nemo-speech/0.3.0/THIRD_PARTY_NOTICES.md`
- Upstream: <https://github.com/NVIDIA/NeMo-Speech.cpp>

The Apache-2.0 licence permits redistribution of the unmodified binaries
provided this notice, the licence text and any upstream NOTICE are retained.

## EmbeddingGemma semantic model (Gemma Terms of Use)

LVX's offline semantic retrieval uses the `google/embeddinggemma-300m` text
embedding model, converted to ONNX (`onnx/model_q4.onnx` and
`onnx/model_q4.onnx_data`) by `onnx-community/embeddinggemma-300m-ONNX`.

> Gemma is provided under and subject to the Gemma Terms of Use found at
> <https://ai.google.dev/gemma/terms>

The model is distributed under the **Gemma Terms of Use**, together with the
**Gemma Prohibited Use Policy**
(<https://ai.google.dev/gemma/prohibited_use_policy>). Section 3.1 of the terms
requires that recipients receive a copy of the agreement, that its use
restrictions are passed on to them, and that a NOTICE file carries the sentence
above. All three travel with this application, installed under
`resources/licenses/gemma/` as `NOTICE.txt`, `Gemma-Terms-of-Use.txt` and
`Gemma-Prohibited-Use-Policy.txt`.

LVX redistributes the model weights as published and has not modified them, so
no modified-file notice is required. EmbeddingGemma runs entirely on the local
machine; no verse text or operator query is transmitted. EmbeddingGemma and
Gemma are trademarks of Google LLC.

The semantic resource pack ships the quantised model, its tokenizer, a
31,078 × 768 float32 verse-vector matrix, and a verse map. The map contains
verse identifiers and row order only — it carries **no Bible text of any
copyrighted translation**.

## NDI

NDI output uses the `ndi-python` 6.3.2.6 binding (MIT, copyright respective
authors) and the NDI runtime library `Processing.NDI.Lib.x64.dll` (file
version 6.3.2.0), copyright Vizrt NDI AB, distributed under the NDI SDK
licence. The runtime licence text and its third-party notices are installed at
`resources/licenses/ndi/Processing.NDI.Lib.Licenses.txt` and must remain with
the DLL.

**NDI® is a registered trademark of Vizrt NDI AB.**

LVX uses NDI only for local-network video output. No NDI Tools, NDI Advanced
SDK or other prohibited redistributable is bundled. NDI licensing information:
<https://docs.ndi.video/all/developing-with-ndi/sdk/licensing>

Conditions that apply to every LVX release that ships the NDI runtime:

1. **Flow-down.** This notice, the NDI SDK licence text and the trademark
   statement are presented to the end user during installation and are
   installed with the application, so the end user receives the NDI terms.
2. **Currency.** The NDI SDK terms require the redistributed runtime to be
   based on a current SDK (less than 30 days old if a newer SDK exists). The
   SDK version used to build a release must be re-checked at each release and
   recorded in the release notes.
3. **No NDI branding claims.** LVX does not claim NDI certification, and does
   not use NDI logos beyond the word mark required for the statement above.
4. **Codec licensing.** Any H.264/HEVC encoding used with an NDI flow is the
   distributor's responsibility; LVX itself only produces the NDI stream.

## Bible translations

- **King James Version (KJV)** and **American Standard Version (ASV)**:
  public domain in the United States. Bundled as `assets/bible/kjv.json` and
  `asv.json`.
- **Biblica® Open Yoruba Contemporary Bible™**, © 2009, 2017 Biblica, Inc.
- **Biblica® Baịbụlụ Nsọ nʼIgbo Ndị Ugbu a nke dịrị onye ọbụla ịgụ**,
  © 1980, 1988, 2019, 2020 Biblica, Inc.
- **Biblica® Buɗaɗɗen Littafi Mai Tsarki, Sabon Rai Don Kowa™**,
  © 2009, 2020 Biblica, Inc.

The three Biblica editions are used under **Creative Commons
Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. The text is
unmodified apart from removal of USFM markup; notices and upstream copyright
pages are retained in `assets/bible/rights/`. `Biblica` is a registered
trademark of Biblica, Inc. Redistribution of derived Bible data must remain
CC BY-SA 4.0 and retain attribution. The verse records shipped in
`assets/bible/{yoruba,igbo,hausa}.json` are a format conversion of the
upstream CC BY-SA 4.0 text and are offered under the same licence; the LVX
application code that reads them is not.

### Copyrighted English editions

These editions were first bundled in VSL 1.0.1 and are carried in LVX 2.0.0 under the publisher authorization
recorded in the release notices retained by the distributor. The verse text is
unmodified; the copyright lines below are retained and shown in the
application's translation metadata and in `assets/bible/rights/`.

- **English Standard Version (ESV)** — © 2001 Crossway, a publishing ministry
  of Good News Publishers.
- **New American Standard Bible (NASB)** — © 1960, 1971, 1977, 1995, 2020 The
  Lockman Foundation.
- **New International Version (NIV)** — © 1973, 1978, 1984, 2011 Biblica, Inc.
- **New King James Version (NKJV)** — © 1982 Thomas Nelson.
- **New Living Translation (NLT)** — © 1996, 2004, 2015 Tyndale House
  Foundation.

### KJV territorial restriction

The KJV is subject to Crown rights in the United Kingdom, administered by
Cambridge University Press. The standard permission covers liturgical and
non-commercial quotation of up to 500 verses, no complete book and under 25%
of the work. A complete KJV corpus exceeds those limits.

LVX therefore distributes the complete KJV corpus on the basis that it is
public domain in the recipient's jurisdiction. **Recipients in the United
Kingdom must not use the bundled KJV corpus without written permission from
Cambridge University Press.** The other bundled translations (ASV, the three CC BY-SA Biblica editions and
the five copyrighted English editions) are unaffected. This restriction is repeated
in the release notes and the installer notice.

## Fonts

**Inter** — Copyright (c) 2016 The Inter Project Authors
(<https://github.com/rsms/inter>). Licensed under the SIL Open Font License 1.1.
Licence text: `resources/licenses/fonts/OFL-1.1.txt`. Shipped as
`assets/fonts/InterVariable.ttf` (Inter 4.001).

**Figtree** — Copyright 2022 The Figtree Project Authors
(<https://github.com/erikdkennedy/figtree>). Licensed under the SIL Open Font
License 1.1. Licence text: `resources/licenses/fonts/Figtree-OFL.txt`, the
upstream `OFL.txt` published with the font, which carries the Figtree copyright
statement that condition 2 of the licence requires to accompany the font. The
statement is reproduced exactly as the copyright holder wrote it, without an
added "(c)". Shipped as `assets/fonts/Figtree-Variable.ttf` and
`assets/fonts/Figtree-Variable-Italic.ttf` (Version 2.002, wght 300–900), both
byte-identical to the Google Fonts release of the font.

Each font keeps its own OFL file because the licence requires the copyright
notice and the licence to accompany each copy of that Font Software; a single
shared file would carry only one of the two copyright statements.

Both fonts are bundled **inside the LVX application only**, to render the
operator interface and the presentation canvas. They are not distributed as
standalone font files, not offered for separate download and not sold
separately, as OFL condition 1 requires. Neither font file has been modified,
subset, renamed or re-versioned by LVX.

`resources/licenses/fonts/COPYRIGHT.txt` records both copyright statements and
names the licence file for each font.

## Python and libraries

LVX bundles a CPython 3.13 runtime (Python Software Foundation License) and
these packages under their respective licences: numpy (BSD-3-Clause), scipy
(BSD-3-Clause), psutil (BSD-3-Clause), sounddevice (MIT, including PortAudio
under MIT), websockets (BSD-3-Clause), ndi-python (MIT), onnxruntime (MIT),
tokenizers (Apache-2.0), PySide6/shiboken6 (LGPLv3), and PyInstaller
(GPL-2.0 with a special exception permitting distribution of bundled
applications, <https://pyinstaller.org/en/stable/license.html>).

The licence texts actually shipped with the installed distributions are
collected by `scripts/generate_licence_bundle.py` into
`resources/licenses/python/<distribution>/`, with a generated index at
`resources/licenses/python/INDEX.md` listing every bundled distribution, its
version and its declared licence. That directory is part of the installed
bundle; the index, not this summary, is the authoritative list of the licence
files shipped for Python packages.

## Local development reference material

A developer workspace may contain third-party application material kept only
for engineering reference. It is **not** part of LVX, is excluded from the
installer and must not be published or redistributed. Its original ownership,
notices and provenance are retained where it remains locally.
