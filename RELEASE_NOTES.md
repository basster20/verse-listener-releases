# VSL 1.0.2 — Windows x64 release notes

| | |
|---|---|
| Application version | **1.0.2** |
| Platform | Windows 11 x64 (Windows 10 1903+ expected; only Windows 11 tested) |
| Build date | 2026-12-05 |
| Source revision | `cbc94db7f335f1ef843673a18b2a01a05352f00d` (private repository, branch `main`) |
| Installer | `VSL-Setup-1.0.2-x64.exe` — 1,077,157,336 B — SHA-256 `6bfc2cc6aba600471d43f0fa468c4f1e60a21ad4411a6804ca98d5d3adbe4b6d` |
| Portable | `VSL-Portable-1.0.2-x64.zip` — 1,215,201,225 B — SHA-256 `e13525af338af7d4e9210486e72a06ff99d7feadc3206348892f248d0d66c6ed` |
| Bundle | 1,706.3 MiB / 3,344 files |

## What this release adds

**Voice-controlled Bible translation switching.**

- Select a translation by speaking its full name, abbreviation or a supported
  alias: **KJV, NKJV, NIV, NLT, ESV, NASB, Yoruba and Igbo**. `Yuba` resolves to
  Yoruba and never to a separate edition.
- Understands standalone names (`Yoruba`) and natural commands (`switch to…`,
  `change translation to…`, `use…`, `open…`, `give me…`, `make it…`,
  `I want…`).
- Handles an edition change and a reference in one sentence (`switch to Yoruba
  and open John 3:16`); the new edition is applied before the reference is
  retrieved.
- Asks which edition was meant when two names are too close to call instead of
  guessing.
- Preserves the current verse across a switch, reports a reference that is
  absent from the new edition instead of filling it from another translation,
  and keeps manual navigation authoritative over stale ASR results.
- Carries every 1.0.1 fix: the translation-import crash correction (Qt Quick
  file chooser and off-thread validation), measured startup readiness, all
  bundled editions and the complete notice set.

## Bible editions in this build

| Translation | Verses | Rights |
|---|---:|---|
| King James Version (KJV) | 31,102 | Public domain (US); Crown rights in the UK |
| American Standard Version (ASV) | 31,086 | Public domain (1901) |
| Biblica® Open Yoruba Contemporary Bible™ | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica® Baịbụlụ Nsọ nʼIgbo Ndị Ugbu a | 31,103 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica® Buɗaɗɗen Littafi Mai Tsarki | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |
| English Standard Version (ESV) | 31,086 | © 2001 Crossway — publisher authorization |
| New American Standard Bible (NASB) | 31,090 | © The Lockman Foundation — publisher authorization |
| New International Version (NIV) | 31,087 | © Biblica, Inc. — publisher authorization |
| New King James Version (NKJV) | 31,102 | © 1982 Thomas Nelson — publisher authorization |
| New Living Translation (NLT) | 31,064 | © Tyndale House Foundation — publisher authorization |

"Publisher authorization" means the distribution and AI/ML processing of that
edition in VSL 1.0.1 and this 1.0.2 patch is authorized by the publisher of this release; the
copyright lines above are retained and the text is unmodified. No open licence
is claimed for those editions.

**UK restriction:** the complete KJV may not be used in the United Kingdom
without permission from Cambridge University Press. The other seven editions
are unaffected.

## What works in this build

- Spoken and typed Scripture references, book aliases and progressive phrases.
- Voice-controlled translation switching across the eight voice-selectable editions.
- Quotation matching (shingle) and BM25 full-text retrieval.
- Offline semantic paraphrase retrieval across all eight editions.
- Manual Bible navigation and verse presentation.
- VSL Direct Output, NDI and HDMI output selection with configurable resolution.
- Themes, slides, alerts and the theme designer.
- Multichannel audio capture with channel selection.
- Offline operation: no network access is required at any point.

## Verified before publication

- Translation command, recovery and navigation suites: **342 focused tests
  passed**.
- Full suite: **1,875 collected, 1,865 passed, 10 skipped, 0 failed**
  (2026-12-05, source `cbc94db`).
- Bundle manifest reports version 1.0.2, no missing required components and the
  semantic pack present; all ten corpus files are present and match
  `assets/bible/SHA256SUMS`.
- The portable archive passes an integrity test and contains `VSL.exe` 1.0.2;
  the installer reports FileVersion/ProductVersion 1.0.2.
- Installer/uninstaller, NDI and HDMI end-to-end checks were run for 1.0.1 and
  were not repeated for this code-only patch; the packaging path is unchanged
  apart from the version.

## Known limitations

1. **Semantic retrieval has a similarity floor.** A paraphrase scoring below the
   0.6 cosine threshold returns no semantic result; the engine falls back to
   references, quotation and full-text search.
2. **KJV is not licensed for UK distribution** as a complete text.
3. **Unsigned binaries.** Windows SmartScreen may warn; verify the SHA-256.
4. **No automatic updates.** Application, model, corpus and semantic pack are
   versioned separately.
5. **Hardware range.** Live microphone capture, NDI delivery and HDMI output
   were exercised on one machine, not across many.
6. **NDI resolution-switch timing.** The packaged NDI self-check's
   "1280x720 returns after switching back" step can time out on this machine
   (the same check fails in the published 1.0.0 build); direct receiver
   measurement shows 720p frames returning in about 1.4 s. All other NDI checks
   pass.

## Verifying the download

```powershell
Get-FileHash .\VSL-Setup-1.0.2-x64.exe -Algorithm SHA256
```

Compare with `CHECKSUMS.sha256`. The application additionally verifies the
speech model's SHA-256 before the engine starts.

## Third-party notices

See [NOTICES.md](NOTICES.md) and the installed `resources\licenses\` tree.
EmbeddingGemma ships under the Gemma Terms of Use with its NOTICE and policies
in `resources\licenses\gemma\`.

NDI® is a registered trademark of Vizrt NDI AB. NVIDIA and Nemotron are
trademarks of NVIDIA Corporation. Biblica is a registered trademark of Biblica,
Inc. EmbeddingGemma and Gemma are trademarks of Google LLC.
