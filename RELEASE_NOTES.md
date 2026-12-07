# LVX 2.0.0 — Windows x64 release notes

| | |
|---|---|
| Product | **LVX** (formerly VSL) |
| Application version | **2.0.0** |
| Platform | Windows 11 x64 (Windows 10 1903+ expected; only Windows 11 tested) |
| Build date | 2026-12-07 |
| Source revision | `20647691633aadb3c24ab62926d92933e5307404` (private repository, branch `main`) |
| Installer | `LVX-Setup-2.0.0-x64.exe` — 1,077,415,749 B — SHA-256 `cfbb03baea40985d31ccd99e4161148f218855f0d59512e5dbc7208db873f8d9` |
| Portable | `LVX-Portable-2.0.0-x64.zip` — 1,215,395,946 B — SHA-256 `99adbc7010480db153fdb3cc1590eb25a7df73a5f05f0bc55e782ee081061080` |
| Bundle | 1,789,379,005 B / 1,706.5 MiB / 3,348 files |

## LVX 2.0.0

VSL is now **LVX**. The application, its Bible data, its speech model and its
outputs are the same product under a new name. This release also completes the
work that was in progress after 1.0.2 and packages it as a new major version.

### Name and identity

- Window title, taskbar, startup screen, installer, shortcuts, About page,
  uninstall entry, executable metadata and NDI default source now say **LVX**.
- New LVX application icon and startup mark.
- NDI receivers see `DESKTOP-NAME (LVX)` by default. An old default `VSL` is
  migrated to `LVX`; a source name typed by the operator is kept.
- Direct output is labelled **LVX Direct Output**.
- The default theme is shown as **LVX Original — Enhanced**; its saved id is
  unchanged, so existing theme choices still resolve.
- On first launch, settings are copied once from `%LOCALAPPDATA%\VSL\VSL` to
  `%LOCALAPPDATA%\LVX\LVX`. The old folder is left untouched.
- The installer keeps the same application identity, so it upgrades a VSL
  installation in place and removes the old `VSL.exe` and VSL shortcuts. The
  uninstaller closes only processes whose executable belongs to this
  installation.

### Scripture recognition and navigation

- **Semantic Auto now works.** Auto-send compares the real cosine similarity
  with the Auto-send threshold (default 70%) and requires a 3-point lead over
  the next different verse. The percentage shown is the real match value, not a
  fused ranking score.
- At most five semantic/quotation candidates are listed. Matches below the
  threshold stay visible but cannot go live automatically.
- Live sermon transcripts no longer fall back to BM25 keyword search, which
  used to replace the candidate list with loosely related verses during ordinary
  talk. Typed searches still use lexical retrieval.
- Explicit spoken references keep their own Auto/Manual setting and are
  presented only after shared arbitration.
- **Psalms / Sam / Samuel** resolution is deterministic. Bare “Sam”/“Samuel”
  resolves to Psalms (the agreed fallback); “First/Second Samuel” resolves to
  1/2 Samuel; “third Samuel”, “my Samuel” and prose are rejected. A natural
  lead-in no longer blocks the fallback (“we are reading Sam 23” works).
- Spoken-number handling accepts “Psalm two two” and the tested digit runs, and
  rejects out-of-range chapters/verses instead of clamping them.
- Spoken reference lists and split references are recognised; invalid
  references are reported and leave the current display unchanged.
- A verse introducer without a following number is treated as incomplete, not
  as a different verse.

### Voice control

- Translation selection covers all ten bundled editions: KJV, ASV, NKJV, NIV,
  NLT, ESV, NASB, Yoruba, Igbo and Hausa, including natural commands such as
  “switch to Yoruba”, “use NIV for Romans 8:28”, “show this verse in Igbo” and
  “change to Yoruba and continue from the current verse”.
- Nemotron variants such as “Yoroba”, “Yuba”, “Yoga Bible” and “Yuga” resolve to
  Yoruba inside a selection command; a bare “yoga” in ordinary speech does not
  switch editions.
- Scripture Follow commands: start/begin following, pause, resume, stop, and
  “continue reading”.
- Custom voice commands can bind up to 50 exact phrases to Next/Previous verse,
  Next/Previous slide or Switch translation. Built-in navigation and translation
  commands take precedence.

### Scripture Follow

- Follow is anchored to a declared chapter and advances from the text actually
  read, using conservative local, small-jump, large-jump and out-of-range
  confidence thresholds.
- Stable partial transcripts may advance the display; a final transcript is
  authoritative and cannot advance the same utterance twice.
- Ranges (“verses 1 to 11”) are tracked to **Range complete**.
- Pause/resume, manual override, reacquisition, translation changes and a new
  chapter declaration are supported without inventing a second presentation
  cursor.
- The engine releases per-utterance coordinator metadata when an utterance
  finishes, removing unbounded retention during long services.

### Audio and multichannel capture

- Live production-channel switching: every 100 ms block delivered after a
  switch comes from exactly one channel, never a mix. Stale packets from the
  previous channel are dropped; the converter and noise gate are reset.
- Per-channel meters while channel testing or listening, with activity,
  silence, clipping and selected state.
- Copied/mixed channel detection: a channel correlated at 0.999 or higher with
  a lower channel is marked “Same as Ch N”, with a path-specific remedy.
- Input-device and channel changes are refused while capture or channel testing
  owns the stream.
- Speech acceleration can select CPU or an NVIDIA GPU; CPU remains the fallback.
- Noise cancellation and input volume are applied before transcription.

### Presentation, slides and themes

- The Theme Designer supports patterned/art backgrounds, a shared type scale
  and live propagation to preview and outputs.
- The Slides workspace was audited and fixed:
  - text can no longer be saved onto the wrong slide;
  - Present/Update live and the preview follow typing immediately;
  - Next/Previous move from the live slide and skip empty slides;
  - a red LIVE badge marks the live slide;
  - deleting a deck requires a second click;
  - Page Down/Right and Page Up/Left control slides from a presenter remote;
  - the slide list uses the panel height and keeps the live row visible.
- Alerts remain a session-only overlay above the current Scripture, using the
  same ticker as the output.
- Output modes remain exclusive: Disabled / NDI / LVX Direct / HDMI, one canvas
  resolution, one authoritative presentation state.

### Performance and reliability

- Retrieval source caching, bounded translation/index caching and a smaller
  semantic/index memory footprint.
- The 10-minute sustained-use memory investigation removed the unbounded
  coordinator retention described above. The remaining application plateau is
  edition/index and Qt/QML warm-up, not an unbounded per-utterance leak.
- Shutdown waits for owned speech, output and NDI workers; normal window close
  leaves no LVX or Nemotron process behind.

## What works in this build

- Application startup and shutdown; readiness and failure states.
- Local Nemotron speech recognition with the bundled Q8_0 model.
- Explicit reference detection, progressive references, spoken numbers,
  Psalms/Sam/Samuel and Yoruba/Igbo/Hausa command vocabulary.
- All ten Bible editions, manual switching and voice switching.
- Scripture Follow, including ranges, pause/resume and manual override.
- Semantic retrieval (Auto and Manual) and lexical search.
- Microphone selection, input volume, noise cancellation, one-second input test,
  channel testing, live channel switching and copy detection.
- Presentation preview, live panel, queue, recent detections and manual
  navigation.
- NDI, LVX Direct Output and HDMI output modes at the configured canvas size.
- Theme Designer, Slides and Alerts.
- Settings persistence and migration from VSL.
- Installer, portable package, uninstall and upgrade.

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

“Publisher authorization” means distribution of that edition is authorized by
the publisher of this release; the copyright lines are retained and the text is
unmodified. No open licence is claimed for those editions.

**UK restriction:** the complete KJV may not be used in the United Kingdom
without permission from Cambridge University Press. The other editions are
unaffected.

## Known limitations

- Windows 11 x64 is the tested platform; Windows 10 is expected but was not
  validated for this release.
- The build is not code-signed, so Windows SmartScreen may warn on first run.
- Live microphone capture, external NDI receivers and HDMI output were verified
  on one machine, not across a hardware matrix.
- Scripture Follow aligns within a declared chapter; it does not follow across
  chapters automatically.
- Semantic retrieval has a similarity floor: a weak paraphrase returns no
  automatic result rather than an unrelated verse.
- A bare “Sam”/“Samuel” resolves to Psalms by design; use “First/Second Samuel”
  for the historical books.
- The feedback destination is opt-in configuration; an unconfigured build
  composes a report but opens nothing.
- The internal Python package and console command remain `vsl`; this is not
  user-facing.

## Upgrade and verification

Existing VSL installations upgrade in place and keep their settings. Verify both
downloads against `CHECKSUMS.sha256` before running them. The release assets are
the only supported binaries for 2.0.0.

## Historical releases

The previous releases remain available under their original tags (`v1.0.0`,
`v1.0.1`, `v1.0.2`) and their original binaries and checksums are unchanged.
They are presented as LVX historical releases; their original version numbers
and chronology are preserved.
