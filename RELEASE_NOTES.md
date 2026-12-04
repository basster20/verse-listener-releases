# VSL 1.0.0 — Windows x64 release notes

| | |
|---|---|
| Application version | **1.0.0** |
| Platform | Windows 11 x64 (Windows 10 1903+ expected; only Windows 11 tested) |
| Build date | 2026-12-04 |
| Source revision | `b9bd888e51d9e5e72499fd41118b5fb1b9c150f1` (private repository, branch `main`) |
| Installer | `VSL-Setup-1.0.0-x64.exe` — 1,073,616,229 B |
| Portable | `VSL-Portable-1.0.0-x64.zip` — 1,208,330,339 B |
| Bundle | 1684.2 MiB / 3,338 files |

## What this release adds

**Offline semantic (paraphrase) retrieval is now included.** Earlier builds
reported `resources-missing` on the semantic path; this build ships the full
resource pack, so a spoken paraphrase that shares no wording with the verse can
still find it.

```text
"God's only son was given because of his love for the world"
  -> 1 John 4:9  (0.750)   John 3:16  (0.737)          [semantic path]
```

The same query returns the corresponding Yoruba and Igbo verses through VSL's
one-to-one verse mapping — the vector space is shared, the display text follows
the selected translation. Everything runs locally: no network access, and no
dependency on any other application's installation.

## Installer correction (2026-12-04)

The installer attached to this release was rebuilt so that uninstalling while
VSL is still running completes cleanly. The previous uninstaller removed most
of the payload but left the files Windows had locked open — about 200 files,
`VSL.exe` among them — and scheduled no cleanup for them, so they stayed on
disk permanently.

The uninstaller now closes only the processes that belong to the installation
being removed, identified by their installed executable path: the application
and the bundled NeMo speech runtime. It asks them to close first, waits for a
clean shutdown, and force-terminates only what is still running. A portable
copy of VSL, or a second installation running from another directory, is left
untouched. If a process cannot be terminated, the uninstall is aborted with a
non-zero exit code instead of leaving files behind.

The application payload is unchanged; only the installer differs. The portable
ZIP is unaffected and keeps its checksum.

## Semantic resource pack

| | |
|---|---|
| Model | `google/embeddinggemma-300m`, ONNX q4 (`model_q4.onnx` + `model_q4.onnx_data`) |
| ONNX export | `onnx-community/embeddinggemma-300m-ONNX` |
| Embedding | 768 dimensions, output tensor `sentence_embedding`, unit-norm |
| Matrix | 31,078 rows × 768 float32 = 91.05 MB |
| Map | `dual_embeddinggemma_map.json` — verse ids and row order only |
| Query cost | ~40 ms warm, ~2.5 s first load |
| Licence | Gemma Terms of Use + Prohibited Use Policy, in `resources\licenses\gemma\` |

| Resource | SHA-256 |
|---|---|
| `model_q4.onnx` | `ad1dfee81a70f7944b9b9d1cc6e48075b832881cf33fab2f2b248be78f3f0043` |
| `model_q4.onnx_data` | `599962c3143b040de2dd05e5975be3e9091dd067cacc6a8f7186e3203bab9e02` |
| `tokenizer.json` | `4dda02faaf32bc91031dc8c88457ac272b00c1016cc679757d1c441b248b9c47` |
| `verses_mapsorted_f32.bin` | `0ba94cd31caa033f18063f40fada051164f14adfab303962738c0a410e25480f` |
| `dual_embeddinggemma_map.json` | `eb7ca835142edef6addb610e083a9acd5496af6525f9ba54a6bbe06e97e70c66` |

The verse map contains **no Bible text of any translation** — only verse
identifiers, chapter, verse and the matrix row order. No NKJV or NLT text is
distributed in this release.

## Speech model (versioned independently of the application)

| | |
|---|---|
| Model | NVIDIA Nemotron Speech Streaming English 0.6B |
| Revision | `ebe59e5a817142986528bbbee5dba8db7b38ed50` |
| File | `nemotron-speech-streaming-en-0.6b.q8_0.gguf` — 699,872,960 B |
| SHA-256 | `d9a01898d2a611c8764e23a1c2f45e70bbd5a425dc4de93692ac951dd603812d` |
| Runtime | NeMo-Speech.cpp 0.3.0 (Apache-2.0) |
| Right context | 1 frame (production configuration, unchanged) |

The application verifies size and SHA-256 before starting the speech engine and
never substitutes another model. Nothing is downloaded at startup.

## Bible corpus (versioned independently of the application)

Corpus set dated 2026-11-27, integrity-checked by `assets\bible\SHA256SUMS` at
build time and re-verified inside the packaged bundle.

| Translation | Verses | Rights |
|---|---|---|
| King James Version (`kjv`) | 31,102 | Public domain (US); Crown rights in the UK |
| American Standard Version (`asv`) | 31,086 | Public domain |
| Biblica Open Yoruba Contemporary Bible (`yoruba`) | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica Igbo Contemporary Bible (`igbo`) | 31,103 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica Hausa Open Bible (`hausa`) | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |

**UK restriction:** the complete KJV may not be used in the United Kingdom
without permission from Cambridge University Press. The other four translations
are unaffected.

## What works in this build

- Spoken and typed Scripture references, including book aliases and progressive
  phrases.
- Quotation matching (shingle) and BM25 full-text retrieval.
- **Semantic paraphrase retrieval**, offline, across KJV, Yoruba, Igbo, Hausa
  and ASV display texts.
- Manual Bible navigation across all five translations.
- VSL Direct Output, NDI and HDMI output selection with configurable resolution.
- Themes, slides, alerts and the theme designer.
- Multichannel audio capture with channel selection.
- Offline operation: no network access is required at any point.

## Known limitations

1. **Semantic retrieval has a similarity floor.** A paraphrase whose best match
   scores below the 0.6 cosine threshold returns *no* semantic hit rather than an
   unrelated verse; the engine then falls back to quotation and text retrieval.
   This is deliberate — a wrong verse on screen is worse than no verse.
2. **KJV is not licensed for UK distribution** as a complete text.
3. **Unsigned binaries** — Windows SmartScreen will warn on first run. Verify the
   SHA-256 in `CHECKSUMS.sha256`.
4. **No automatic updates.** Application, model, corpus and semantic pack are
   separate downloads.
5. **Hardware-dependent paths were validated on one machine.** Live microphone
   capture, NDI delivery to OBS and HDMI output were exercised on this build, but
   not across a range of hardware.

## Updating

Application, speech model, Bible corpus and semantic pack are versioned
**separately** and must not be mixed across versions:

| Component | Identified by |
|---|---|
| Application | `1.0.0` — installer version and `bundle-manifest.json` |
| Speech model | revision `ebe59e5a…` and its SHA-256 |
| Corpus | corpus set date `2026-11-27` and `assets\bible\SHA256SUMS` |
| Semantic pack | the five SHA-256 values above; the loader validates matrix row count against the map |

## Verifying the download

```powershell
Get-FileHash .\VSL-Setup-1.0.0-x64.exe -Algorithm SHA256
```

Compare with `CHECKSUMS.sha256`. The application additionally verifies the
speech model's SHA-256 before the engine starts.

## Third-party notices

See [NOTICES.md](NOTICES.md) and the installed `resources\licenses\` tree.
EmbeddingGemma is distributed under the Gemma Terms of Use; the required NOTICE
and both policy documents ship in `resources\licenses\gemma\`.

NDI® is a registered trademark of Vizrt NDI AB. NVIDIA and Nemotron are
trademarks of NVIDIA Corporation. Biblica is a registered trademark of Biblica,
Inc. EmbeddingGemma and Gemma are trademarks of Google LLC.
