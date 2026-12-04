# VSL 1.0.1 — Windows x64 release notes

| | |
|---|---|
| Application version | **1.0.1** |
| Platform | Windows 11 x64 (Windows 10 1903+ expected; only Windows 11 tested) |
| Build date | 2026-12-04 |
| Installer | `VSL-Setup-1.0.1-x64.exe` — 1,073,642,978 B — SHA-256 `7f898594322800f0e931c886dc82330f3ad97deb9c046edeb3c01d2da65b515d` |
| Portable | `VSL-Portable-1.0.1-x64.zip` — 1,208,332,366 B — SHA-256 `fecdd1c042c1fe46c9773ed82c10a9ad973164fc2086f9f6376272d004fb1d34` |
| Bundle | 1,684.2 MiB / 3,338 files |

## What changed since 1.0.0

This release packages the N-1.14.2 application changes and rebuilds both
deliverables from a fresh, public-safe build.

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
- **Five Bible translations were recovered for local validation.** They are
  **not** in this release: the public build is restricted to the editions whose
  distribution is approved.
- Rebuilt installer and portable archive; uninstall remains scoped to the
  installation's own executable paths.

## Public-distribution allowlist

The public build contains only:

| Translation | Verses | Rights |
|---|---:|---|
| King James Version (`kjv`) | 31,102 | Public domain (US); Crown rights in the UK |
| American Standard Version (`asv`) | 31,086 | Public domain |
| Biblica Open Yoruba Contemporary Bible (`yoruba`) | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica Igbo Contemporary Bible (`igbo`) | 31,103 | CC BY-SA 4.0, © Biblica, Inc. |
| Biblica Hausa Open Bible (`hausa`) | 31,087 | CC BY-SA 4.0, © Biblica, Inc. |

ESV, NASB, NIV, NKJV and NLT are **not** included: their distribution
authorization is not established, and they are excluded at build time by an
allowlist that the packaging step enforces.

**UK restriction:** the complete KJV may not be used in the United Kingdom
without permission from Cambridge University Press. The other four translations
are unaffected.

## What works in this build

- Spoken and typed Scripture references, book aliases and progressive phrases.
- Quotation matching (shingle) and BM25 full-text retrieval.
- Offline semantic paraphrase retrieval across the five included translations.
- Manual Bible navigation, translation switching and verse presentation.
- VSL Direct Output, NDI and HDMI output selection with configurable resolution.
- Themes, slides, alerts and the theme designer.
- Multichannel audio capture with channel selection.
- Offline operation: no network access is required at any point.

## Verified before publication

- Ten corpus files and the eight named editions were checked in the private
  prototype against the N-1.14.2 counts (ESV 31,086, NASB 31,090, NIV 31,087,
  NKJV 31,102, NLT 31,064) — all exact, no silent KJV filling.
- Cold and warm startup, Listen, runtime reuse, four shutdown paths and
  process cleanup were measured on the real Windows desktop.
- NDI delivery was verified with a real receiver: distinct 1080p frames for each
  switched edition, no blank frames, no dropped frames, no reconnects.
- Installer: silent per-user install, reference/quotation/semantic retrieval,
  normal launch with its bundled runtime, and uninstall while the app and its
  runtime are running (no leftovers; a portable copy elsewhere is untouched).
- Portable: extracted to a path with spaces, ran with no Python or development
  environment, same retrieval results, clean close with no orphan process.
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
