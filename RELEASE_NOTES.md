# VSL 1.0.1 — Windows x64 release notes

| | |
|---|---|
| Application version | **1.0.1** |
| Platform | Windows 11 x64 (Windows 10 1903+ expected; only Windows 11 tested) |
| Build date | 2026-12-04 |
| Installer | `VSL-Setup-1.0.1-x64.exe` — 1,077,206,078 B — SHA-256 `5606e699212737db8f42a4ca24165b203ea53bf3e35d450e7267b3ed04cd7120` |
| Portable | `VSL-Portable-1.0.1-x64.zip` — 1,215,195,887 B — SHA-256 `9f852f99f4f3f50a6935caa0302bdd2f5b903ef3371beaaff98c5ca8de4aba03` |
| Bundle | 1,706.2 MiB / 3,130.4 MiB of payload |

## What this release contains

This release packages the N-1.14.2 application changes and ships **all eight
bundled Bible editions** in the public build.

- **Translation import no longer crashes the operator application.** The
  Install-from-file control opens the Qt Quick file chooser (no QWidget, no
  `QFileDialog`), validates the selected JSON corpus before it can become
  active, and installs it without a restart. Corrupt, empty or unsupported
  files are rejected with a readable message; cancel leaves the app untouched.
- **Startup readiness reports READY only when the speech session is ready.**
  The loading overlay clears on the measured ready mark rather than on a fixed
  delay, a broken runtime ends in `FAILED` with an actionable message instead of
  loading forever, and Listen enters the listening state immediately on the
  already-loaded runtime.
- **All eight Bible editions ship in both artifacts:** KJV, ASV, Yoruba, Igbo,
  Hausa, ESV, NASB, NIV, NKJV and NLT corpora (ten corpus files including the
  book-alias table and checksums).
- **Notices:** every edition's copyright line is retained in the corpus
  metadata, in `NOTICES.md` and in `assets/bible/rights/english-editions.md`;
  the Biblica editions keep their CC BY-SA 4.0 attribution and upstream
  copyright pages.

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
edition in VSL 1.0.1 is authorized by the publisher of this release; the
copyright lines above are retained and the text is unmodified. No open licence
is claimed for those editions.

**UK restriction:** the complete KJV may not be used in the United Kingdom
without permission from Cambridge University Press. The other seven editions
are unaffected.

## What works in this build

- Spoken and typed Scripture references, book aliases and progressive phrases.
- Quotation matching (shingle) and BM25 full-text retrieval.
- Offline semantic paraphrase retrieval across all eight editions.
- Manual Bible navigation, translation switching and verse presentation.
- VSL Direct Output, NDI and HDMI output selection with configurable resolution.
- Themes, slides, alerts and the theme designer.
- Multichannel audio capture with channel selection.
- Offline operation: no network access is required at any point.

## Verified before publication

- All eight editions load from the packaged bundle, the installed payload and
  the portable archive: 66 books / 1,189 chapters each, exact verse counts, no
  filled-in missing verses.
- Installer: per-user install, reference/quotation/semantic retrieval, bundled
  runtime discovery, clean uninstall; uninstall while the app, its runtime and a
  portable copy were running left no leftovers and did not touch the portable.
- Portable: extracted to a path with spaces, ran with no Python or development
  environment, same retrieval results, clean close with no orphan process.
- NDI verified through a real receiver: 47 of 48 self-checks, 51 frames
  submitted with 0 dropped, 1080p and crossfade checks pass; the only failure is
  the pre-existing "1280x720 returns after switching back" timing check, which
  also fails in the published 1.0.0 build (frames do return; 1.42 s measured).
- Full test suite: 1,747 collected, 1,737 passed, 10 skipped, 0 failed.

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
Get-FileHash .\VSL-Setup-1.0.1-x64.exe -Algorithm SHA256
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
