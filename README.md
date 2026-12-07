# LVX 2.0.0 for Windows

**Speak it. See it.**

LVX is a specialised, offline Scripture presentation system for churches. It
listens to the preacher through a microphone, recognises spoken Bible references
and quoted or paraphrased Scripture, and puts the passage on screen through NDI,
LVX Direct Output or HDMI. Speech recognition, Bible retrieval and presentation
all run on the local computer.

LVX is **not** a general-purpose transcription service. It is an operator tool
for live Bible presentation: it listens for Scripture, validates references
against the bundled Bible text, keeps one authoritative passage on air, and lets
the operator correct or drive it at any moment.

LVX was previously named VSL. Existing installations upgrade in place and keep
their settings.

---

## Download LVX 2.0.0

| | |
|---|---|
| Version | **2.0.0** (released 7 December 2026) |
| Installer (recommended) | [`LVX-Setup-2.0.0-x64.exe`](https://github.com/basster20/verse-listener-releases/releases/download/v2.0.0/LVX-Setup-2.0.0-x64.exe) — 1,077,415,749 bytes |
| Portable | [`LVX-Portable-2.0.0-x64.zip`](https://github.com/basster20/verse-listener-releases/releases/download/v2.0.0/LVX-Portable-2.0.0-x64.zip) — 1,215,395,946 bytes |
| Checksums | [`CHECKSUMS.sha256`](https://github.com/basster20/verse-listener-releases/blob/main/CHECKSUMS.sha256) |
| Release notes | [`RELEASE_NOTES.md`](https://github.com/basster20/verse-listener-releases/blob/main/RELEASE_NOTES.md) |
| Installation | [`INSTALL.md`](https://github.com/basster20/verse-listener-releases/blob/main/INSTALL.md) |

Both downloads contain the same application build: the LVX executable, Qt 6 /
PySide6 runtime, QML interface, Nemotron speech model and runtime, all ten Bible
editions and the offline semantic retrieval pack. No Python, Git or internet
connection is required.

| Artifact | What it is |
|---|---|
| `LVX-Setup-2.0.0-x64.exe` | Per-user Windows installer. Start Menu shortcut, optional desktop shortcut, normal uninstall. No administrator rights required. |
| `LVX-Portable-2.0.0-x64.zip` | Extract the whole folder and run `LVX.exe`. Nothing is installed. |

### Verify the download

Every release asset has a SHA-256 checksum in `CHECKSUMS.sha256`. In PowerShell:

```powershell
Get-FileHash .\LVX-Setup-2.0.0-x64.exe -Algorithm SHA256
```

Compare the result with the matching line in `CHECKSUMS.sha256`.

---

## 1. What LVX does

A preacher says:

> “Turn with me to John chapter three, verse sixteen.”

LVX recognises the reference, validates it against the selected Bible edition
and presents John 3:16. If the preacher reads a passage continuously, Scripture
Follow can advance the displayed verse as the reading moves. If the preacher
paraphrases a verse without giving a reference, semantic retrieval can list the
closest verses; in Auto mode a clear winner may be presented automatically.

The operator remains in control. Every detected reference can be corrected
manually, automatic presentation can be turned off, and one shared presentation
state feeds the preview, the operator’s live panel and every output.

**Primary users:** church media operators, pastors, projection teams and live
production volunteers who need accurate Bible text on screen without typing
references during a sermon.

**Primary environment:** a live church service, with one operator computer, one
or more microphones, a second display or NDI receiver, and no reliable internet.

### Offline-first

- Speech recognition runs locally with Nemotron.
- Bible text is bundled; nothing is downloaded at startup.
- Reference parsing, lexical search and semantic search run locally.
- Themes, slides and settings are stored on the machine.
- NDI uses the local network only when the operator starts it.
- The optional “Send feedback” page opens a pre-filled GitHub issue in the
  operator’s browser; it never submits anything by itself.

---

## 2. Main features

- **Live speech recognition** with Nemotron Streaming English 0.6B (Q8_0),
  tuned for Nigerian English sermon speech and Scripture vocabulary.
- **Explicit reference detection** — book, chapter, verse, ranges and
  chapter/verse-only follow-ups, including spoken numbers.
- **Progressive recognition** — a reference can complete while the sentence is
  still being spoken.
- **Native voice navigation** — next/previous verse, next/previous chapter,
  go back, bare verse numbers and natural commands.
- **Scripture Follow** — chapter-anchored continuous reading that advances the
  displayed verse as the preacher reads, with pause, resume, range and manual
  override.
- **Semantic Scripture retrieval** — paraphrase and quotation matching against
  a local verse-vector index, with Auto and Manual modes.
- **Lexical retrieval** — exact text, shingle and BM25 search for typed queries.
- **Ten Bible editions**, switchable by selector or voice, without losing the
  current reference.
- **Multichannel audio** — select one physical input channel, test every
  channel independently, and detect copied/mixed channels.
- **Presentation output** — exactly one active mode: Disabled, NDI, LVX Direct
  Output or HDMI, at 720p–4K or a custom canvas size.
- **Theme Designer** — live text layout, backgrounds, verse/reference styling,
  built-in themes, import/export.
- **Slides** — simple decks with add/remove/reorder, live preview, presenter
  keyboard control and “Update live”.
- **Alerts** — a scrolling or static message drawn above the current Scripture
  without replacing it.
- **Settings and persistence** — appearance, Scripture behaviour, audio,
  language, output, themes and layout survive restarts.
- **Local Help** — shortcuts and About inside Settings.
- **Diagnostics and recovery** — readiness states, microphone test, channel
  test, NDI counters and explicit error messages.

---

## 3. System requirements

| | Minimum tested | Recommended |
|---|---|---|
| Operating system | Windows 11 x64 | Windows 11 x64, current updates |
| Processor | x64 CPU with AVX2 | Modern 6-core CPU or better |
| Memory | 4 GB | 8 GB or more |
| Free disk space | 2.2 GB | 3 GB |
| Audio | Any Windows capture device | Audio interface with a dedicated preacher channel |
| Display | 1280 × 800 operator display | 1920 × 1080 operator display plus a second output display |
| Network | None for offline use | Wired LAN for NDI |
| Internet | Not required | Only for optional feedback and manual downloads |

Notes:

- The application, Qt runtime, speech model and Bible text are bundled; Python
  is **not** installed or required.
- The speech model runs on the CPU by default. Settings → Audio → Speech
  acceleration can select an NVIDIA GPU where the runtime supports it; CPU
  remains the fallback.
- Windows 10 1903 or later is expected to work, but LVX 2.0.0 was built and
  tested on Windows 11 x64.
- NDI output requires the NDI runtime, which is bundled. Receiving software
  such as OBS, vMix, Wirecast or a hardware decoder must support NDI.
- Live microphone capture, external NDI receivers and HDMI output were exercised
  on one machine, not across a hardware matrix.

---

## 4. Download and installation

### Installer (recommended)

1. Download `LVX-Setup-2.0.0-x64.exe`.
2. Verify its SHA-256 checksum (optional but recommended).
3. Run the installer. Windows SmartScreen may show “Windows protected your PC”
   because the build is not code-signed. Choose **More info → Run anyway** only
   if you downloaded the file from this release page and the checksum matches.
4. The installer is per-user and does not ask for administrator rights. It
   installs to `%LOCALAPPDATA%\Programs\LVX`.
5. Keep the **Create a desktop shortcut** task unticked if you only want the
   Start Menu entry.
6. At the end, leave **Launch LVX** ticked or start LVX from the Start Menu.

The installer registers the product as **LVX 2.0.0**, creates the LVX Start Menu
folder and an uninstall entry, and removes the old `VSL.exe` and VSL shortcuts
when upgrading an earlier installation.

### Portable

1. Download `LVX-Portable-2.0.0-x64.zip`.
2. Extract the **whole archive** to a folder you can write to. A path containing
   spaces is fine (for example `D:\Church Tools\LVX`).
3. Run `LVX.exe` from that folder. Do not run it from inside the ZIP.
4. Settings are still stored per user in `%LOCALAPPDATA%\LVX\LVX`, not beside
   the executable.

### Updating from VSL or an older LVX

- Close LVX/VSL before installing.
- The installer keeps the same application identity, so it upgrades in place.
- Operator settings are preserved. On first launch, LVX copies the old
  `%LOCALAPPDATA%\VSL\VSL` settings folder to `%LOCALAPPDATA%\LVX\LVX` once and
  leaves the old folder untouched.
- The old VSL executable and shortcuts are removed. Speech-model and log
  folders under `%LOCALAPPDATA%\VSL` remain where they were for compatibility.
- A portable copy installed elsewhere is not touched.

### Uninstall

Use **Settings → Apps → Installed apps → LVX → Uninstall**, or the Start Menu
uninstall shortcut. Close LVX first. The uninstaller closes only processes whose
executable lives inside this installation, then removes the application files.
User settings in `%LOCALAPPDATA%\LVX\LVX` are deliberately kept. Delete that
folder manually if you also want to remove themes, layouts and preferences.

---

## 5. First-time setup

1. **Launch LVX.** The startup screen shows the LVX mark and a readiness
   message. Wait until it closes; this can take several seconds while the
   speech runtime starts.
2. **Check readiness.** The transcript panel says when the speech engine is
   unavailable. A normal start shows the microphone selector, Listen button and
   level meter.
3. **Select the microphone.** Settings → Audio → **Microphone**. Refresh the
   list after connecting a device.
4. **Select the input channel** (multichannel interfaces only). Settings →
   Audio → **Production input channel**. Only this physical channel is
   transcribed.
5. **Set input volume.** Settings → Audio → **Input volume** (±10 dB). Use the
   meter and **Test input**; then use **Channel testing** to check each physical
   channel separately.
6. **Choose the Bible translation.** Settings → Language → **Primary
   translation**, or the translation badge in the Bible panel.
7. **Choose the presentation output.** Outputs → **Output mode** → Disabled,
   NDI, LVX Direct Output or HDMI; then set resolution and target display.
8. **Test a reference.** Type or say “John 3:16”. Confirm the preview and the
   live panel show the correct verse.
9. **Test the output.** Start the selected output and confirm the verse appears
   on the second display or in the NDI receiver.
10. **Stop listening** before the service if you want to configure quietly.

---

## 6. Understanding the main interface

The operator window has a top navigation bar and one active workspace.

![LVX Scriptures workspace with John 3:16 live](docs/images/lvx-2.0.0-scriptures.png)

*The Scriptures workspace with John 3:16 live. The top row holds the transcript,
recent detections, live display and Main Output; the bottom row holds the Bible
browser, preview and queue.*

### Navigation bar

| Control | What it does |
|---|---|
| **LVX mark** | Application identity; the window title is LVX. |
| **Scriptures / Slides** | Switches workspace. |
| **LIVE** | Restores the presentation after BLACK or CLEAR. |
| **BLACK** | Blacks out every output while keeping the current verse. |
| **CLEAR** | Clears the output to the theme background. |
| **Outputs** | Opens output mode, resolution, display and NDI controls. |
| **Themes** | Opens the Theme Designer. |
| **Alerts** | Opens the alert composer. |
| **Help** | Opens Settings on the Help page (shortcuts and About LVX). |
| **Settings** | Opens the six-page settings sheet. |

### Scriptures workspace

| Panel | Purpose |
|---|---|
| **Transcript** | Microphone, Listen/Stop, level meter, speech activity and the live transcript. |
| **Recent detections** | Retrieved references and matches, with path/confidence; **Add to queue** and **Present**. |
| **Live display** | What is currently on air, with recent history; click a row to re-present it. |
| **Bible browser** | Translation, book/chapter/verse navigation, search results and the **Follow** controls. |
| **Preview** | A 16:9 preview of the selected passage using the active theme. |
| **Main Output** | A 16:9 view of what is live, plus previous/next navigation. |
| **Queue** | Passages waiting to be presented; click a row to present it. |

The search field is also the Bible browser. With an empty query the list shows
the demonstration passages. Press **Enter** to submit a query; click a result to
preview it, then press **Enter** to send it live.

### Settings

Settings has six pages:

1. **Appearance** — operator colour theme (LVX Original, Modern Slate, Neutral
   Zinc, Deep Ocean, Warm Sand), workspace mode and density.
2. **Scripture** — semantic detection Auto/Manual, auto-send threshold,
   explicit-reference Auto/Manual, translation, dot grid, output HUD, measured
   latency, display list, renderer.
3. **Audio** — microphone, production input channel, input volume, input level,
   microphone test, channel testing, speech acceleration, Windows audio
   enhancements advice, noise cancellation and custom voice commands.
4. **Language** — primary translation, install a validated translation file,
   and the installed-translation catalogue with copyright notices.
5. **Help** — keyboard shortcuts and About LVX (version, renderer, modules).
6. **Send feedback** — bug/feature/general report, optional diagnostics,
   **Open GitHub issue**.

![LVX Settings — Scripture page](docs/images/lvx-2.0.0-settings.png)

*Settings → Scripture. The six-page navigation stays visible while the page
controls semantic detection, the auto-send threshold, explicit references and
the active translation.*

### Slides workspace

The left column lists decks and slides; the centre shows the selected slide
preview; the right side edits the slide text. Controls include **New deck**,
**Add slide**, **Up**, **Down**, **Delete slide**, **Previous**, **Next** and
**Stop**. The red **LIVE** badge marks the slide on air. If the live slide is
edited, **Present** becomes **Update live**; nothing changes on screen until it
is clicked. Page Down / Right arrow moves forward and Page Up / Left arrow moves
back when no text field is focused.

### Theme Designer

The Themes workspace has a theme library, a live stage and an inspector.
The inspector edits background (solid, gradient, image, overlay), verse
(family, size, weight, colour, alignment, spacing, case, position, shadow) and
reference styling. Changes appear live in the preview and outputs. Built-in
themes are copied before saving; themes can be imported and exported.

### Alerts

Alerts draws a message over the current Scripture without replacing it.
Controls include message text, text size, background/text colour, **Scroll
alert**, **Scroll speed**, **Scroll count**, **Start/Restart**, pause/resume,
**Stop alert** and **Clear**. Closing the sheet leaves the alert running.

---

## 7. Microphone and audio configuration

LVX captures **one** input stream from one selected Windows device. On a
multichannel interface, it isolates one physical channel before transcription.

1. Open **Settings → Audio**.
2. Choose **Microphone**. Use the interface’s WDM-KS entry when available; it
   usually exposes physical channels without the Windows mixer combining them.
3. If **Production input channel** appears, choose the preacher’s channel.
   Changing it while listening switches the live channel; queued audio from the
   previous channel is not mixed with the new one.
4. Watch **Input level** while the preacher speaks. The meter moves only when
   capture is running.
5. Press **Test input** for a one-second check. On a multichannel device this
   tests the device’s mono signal, not one channel.
6. Press **Test channels** to meter every physical input independently. Speak
   into one microphone at a time. Only the selected production channel enters
   transcription.
7. If a row says **Same as Ch N**, two channels carry the same signal. LVX
   warns that the channels were mixed or copied before capture. Route the
   preacher’s microphone to its own output/bus, or use the interface’s WDM-KS
   entry and confirm its meters move independently.
8. Adjust **Input volume** if speech is consistently quiet. Avoid clipping:
   loud peaks and a pinned meter distort recognition.
9. **Noise cancellation** is available for steady background noise. It cannot
   remove another speaker; use channel isolation for that.
10. LVX never changes Windows sound settings. If speech cuts out, open Windows
    **Settings → System → Sound**, select the microphone and turn audio
    enhancements off manually.

To change devices safely, stop listening first. LVX refuses a device change
while capture or channel testing is active.

---

## 8. Operating LVX during a live sermon

1. **Start LVX before the service** and wait for the startup screen to close.
2. **Confirm the speech engine is ready.** The transcript panel must accept
   Listen; an unavailable model is reported explicitly.
3. **Verify the audio source.** Check the microphone, production input channel,
   input level and channel test. Speak a test sentence.
4. **Verify the translation.** The Bible panel badge and Settings → Language
   must show the edition you intend to use.
5. **Confirm the presentation output.** Start NDI/Direct/HDMI and check the
   receiver or second display.
6. **Start listening.** Press **Listen** in the Transcript panel.
7. **Let LVX detect references.** A validated reference appears in Recent
   detections and, in Auto mode, may present automatically. A semantic match
   may be listed with its percentage.
8. **Verify the displayed reference.** The Live display and Main Output show
   what is on air. If it is wrong, correct it before continuing.
9. **Correct manually.** Use the Bible browser, search, queue or the
   previous/next controls. A manual action takes priority over pending
   automatic results.
10. **Use Scripture Follow** when the preacher reads a chapter continuously.
    Confirm the chapter first, then press **Follow**.
11. **Switch translations** with the selector or a voice command. The current
    reference is preserved.
12. **Stop listening** after the sermon, then close LVX with the window close
    button. Wait for the speech runtime to exit.

### Four related but distinct functions

| Function | What it reacts to | Result |
|---|---|---|
| **Speech recognition** | All sermon speech | A transcript; it does not by itself change the screen. |
| **Explicit reference navigation** | A spoken book/chapter/verse or a navigation command | Presents that exact validated reference. |
| **Semantic / lexical retrieval** | A quotation or paraphrase (semantic), or a typed query (lexical) | Lists candidates; Auto may present a clear semantic winner. |
| **Scripture Follow** | Continuous reading of an already-declared chapter | Advances one verse at a time within that chapter, guided by what is actually read. |

Do not expect Follow to work from a single mention of a verse. Follow needs a
chapter declaration or a confirmed current chapter.

---

## 9. Bible reference voice commands

Commands run only on a **final** transcript (or a stable standalone
hypothesis), so ordinary preaching does not trigger them. The transcript is
never rewritten.

### Books, chapters and verses

| Say | Result |
|---|---|
| “Open John” / “Go to First Corinthians” / “Turn to Second Timothy” | Opens that book at chapter 1, verse 1. |
| “Go to chapter 7” | Chapter 7 of the current book. |
| “Verse seven” / “Give me verse 7” | Verse 7 of the current chapter. |
| “7” (bare, whole utterance) | Verse 7 in the open chapter. |
| “John 3:16” / “John chapter 3 verse 16” / “John 3 verse 16” | John 3:16. |
| “Romans chapter 8” | Romans 8:1. |
| “Genesis 24 start from verse 33” | Genesis 24:33. |
| “Next verse” / “Previous verse” | Moves one verse. |
| “Next chapter” / “Previous chapter” | Moves one chapter. |
| “Go back” / “Previous” (whole utterance) | Returns to the previous navigation position. |

### Spoken numbers and book quirks

- Spoken chapters and verses work: “Psalm one one two” → Psalms 112;
  “Psalm two two” → Psalms 2:2.
- **Bare “Sam” or “Samuel” resolves to Psalms**, an agreed fallback for the
  common “Sam 23” pronunciation. Say **“First Samuel 23”** or **“Second Samuel
  23”** for the historical books; the ordinal must belong to the name.
- “Third Samuel”, “my Samuel” and prose such as “the first thing Samuel did”
  are not treated as references.
- Invalid references are reported and leave the current display unchanged; LVX
  never redirects an invalid reference to Genesis or a nearby verse.

### Translation commands

The edition name can be selected on its own or inside a natural command:

- “KJV”, “King James Version”, “ASV”, “NKJV”, “NIV”, “NLT”, “ESV”, “NASB”,
  “Yoruba”, “Igbo”, “Hausa”.
- “Switch to Yoruba”, “Change the Bible to NIV”, “Use the ESV”, “Make it NLT”,
  “I want the Igbo Bible”, “Show this verse in Hausa”.
- “Use NIV for Romans 8:28” — switches, then presents the reference.
- “Switch to Yoruba and open John 3:16” — the translation changes before the
  reference is retrieved.
- “Change to Yoruba and continue from the current verse” — switches edition and
  keeps the current passage.
- “Yoruba”, “Igbo” and “Hausa” are also accepted as their Biblica edition
  names (“OYCB”, “BIUO”, “BSRK”). Nemotron variants such as “Yoroba”, “Yuba”,
  “Yoga Bible” and “Yuga” resolve to Yoruba inside a selection command; a bare
  “yoga” in ordinary speech does not.

### Scripture Follow commands

- “Start reading following” / “Start the reading follow” / “Begin following”
  starts Follow on the current chapter.
- A reading declaration such as “The reading is John chapter 3, verses 1 to 6”
  or “We are reading from John 3” starts Follow and sets the range.
- “Pause the reading follow”, “Resume the reading follow”, “Stop the reading
  follow”.
- “Continue reading” resumes the current Follow session.

### Custom commands

Settings → Audio → **Voice commands** can bind up to 50 exact phrases to one of:
Next verse, Previous verse, Next slide, Previous slide, Switch translation. A
phrase is matched against the whole final utterance (with optional “please”),
so a phrase buried in a sermon sentence does not run. Built-in navigation and
translation commands always win over a custom phrase.

---

## 10. Translation selection and switching

LVX 2.0.0 bundles **ten** editions:

| Edition | Abbreviation | Language | Rights basis |
|---|---|---|---|
| King James Version | KJV | English | Public domain (US); Crown rights in the UK |
| American Standard Version | ASV | English | Public domain (1901) |
| New King James Version | NKJV | English | Publisher-authorised distribution |
| New International Version | NIV | English | Publisher-authorised distribution |
| New Living Translation | NLT | English | Publisher-authorised distribution |
| English Standard Version | ESV | English | Publisher-authorised distribution |
| New American Standard Bible | NASB | English | Publisher-authorised distribution |
| Biblica Open Yoruba Contemporary Bible | OYCB | Yoruba | CC BY-SA 4.0 |
| Biblica Baịbụlụ Nsọ nʼIgbo Ndị Ugbu a | BIUO | Igbo | CC BY-SA 4.0 |
| Biblica Buɗaɗɗen Littafi Mai Tsarki | BSRK | Hausa | CC BY-SA 4.0 |

Switch manually with the translation badge in the Bible panel or Settings →
Language → **Primary translation**. Switch by voice with any command in section
9. The active edition is shown in the Bible panel and in Settings → Language.

When you switch, LVX keeps the current book/chapter/verse. If that verse is
absent from the new edition, LVX reports it instead of substituting a verse from
another translation. Missing verses are a property of the edition, not a
retrieval failure.

Settings → Language also validates and installs a user-supplied JSON corpus.
A malformed, partial or non-canonical file is rejected before it can become
active. Imported translations can be removed; bundled editions cannot.

---

## 11. Scripture Follow — detailed operating instructions

### What it is

Scripture Follow keeps the display aligned to a **chapter the preacher is
reading**, advancing one verse at a time. It is not reference detection: a single
“John 3:16” presents that verse and stops. Follow is for “turn to Romans 8” and
then several minutes of consecutive reading.

### Start it

1. Present the chapter or its first verse, for example “Romans chapter 8”.
2. In the Bible panel, press **Follow**. The status changes from the translation
   name to a Follow state such as “Following Romans 8”.
3. Alternatively, say a reading declaration: “The reading is Romans chapter 8”,
   “We are reading from Romans 8”, “Start reading following Romans 8”, or a range
   such as “Romans chapter 8, verses 1 to 11”. The declared start verse is shown
   immediately.

The initial verse is the one the declaration names, or verse 1 for a
chapter-only declaration. The announcer’s range is metadata: stronger evidence
inside the chapter can still re-anchor Follow.

### While following

- As the preacher reads, LVX compares the spoken text with the chapter and
  advances the display when the match is strong enough.
- Stable partial transcripts may move the display before the sentence ends; a
  final transcript is authoritative and cannot advance the same utterance twice.
- A range such as verses 1–11 shows “Range 1-11”; when the end is reached the
  status becomes **Range complete**.
- Pauses do not lose the position. Repeated phrases do not advance twice.
  Commentary around the reading is ignored unless it matches the chapter
  strongly.
- A skipped verse or a jump can re-anchor, but a large jump needs a higher
  match confidence than a local step; out-of-range matches need more evidence
  still.
- If recognition becomes uncertain, LVX keeps the last confirmed verse and shows
  a status such as “waiting for reliable reading”. It does not guess.

### Pause, resume, stop and manual override

- **Pause** stops advancement but keeps the session and range.
- **Resume** continues from the confirmed position.
- **Stop** ends Follow; the current verse stays on screen.
- Manual navigation while following sets **Manual override**. Selecting another
  chapter ends the old alignment scope; selecting a verse in the same chapter
  moves the confirmed position. Resume Follow when you want automatic
  advancement again.
- Changing translation while following keeps the passage and position; LVX
  re-resolves the same reference in the new edition.

### Start a different passage

Present the new chapter (or say its declaration) and press **Follow** again, or
say “Stop the reading follow”, navigate, then start Follow. Do not rely on a new
chapter being adopted silently while an old range is complete.

### Honest limits

Follow aligns to the **declared chapter**. It is not a general Bible tracker,
and it does not follow a preacher across chapters automatically. Very noisy
audio, a strong accent the model misreads, a preacher paraphrasing rather than
reading, or several people speaking at once can delay or prevent advancement.
Follow is a presentation aid, not a substitute for the operator.

---

## 12. Semantic and lexical Scripture lookup

### Semantic lookup

Semantic retrieval compares the meaning of the transcript with a local vector
index of the Bible. It is useful when the preacher quotes or closely paraphrases
a verse without giving a reference.

- Settings → Scripture → **Semantic detection**:
  - **Auto** lists the top five matches and presents the best one only when it
    reaches the **Auto-send threshold** (default 70%) **and** leads the next
    different verse by at least 3 points.
  - **Manual** lists the top five candidates but never presents automatically.
- The percentage is the real cosine similarity for a semantic match, or the
  share of the transcript found in the verse for a quotation (100% for
  word-for-word).
- Matches below the threshold remain in the list as grey “NN% match” rows. The
  one on air is green.
- Ordinary sermon talk normally stays below the threshold and does not replace
  the display. A shared phrase (“give thanks unto the Lord, for he is good”)
  is not sent on its own because several verses match it equally.
- A semantic suggestion is a candidate, not a confirmed reference. Treat it as
  a suggestion until you verify it, especially in Manual mode.

### Lexical lookup

Typing in the Bible search field and pressing Enter uses exact-reference
extraction, shingle matching and BM25 text search. It is the reliable fallback
for a known phrase. Live sermon transcripts do not use the BM25 fallback, which
prevents ordinary talk from filling the list with loosely related verses.

### Results and selection

Click a result to preview it; press Enter or **Present** to send it live.
Recent detections also show **Add to queue** and **Present**. A queued passage
does not go on air until it is presented.

---

## 13. Presentation output and NDI

### Output modes

![LVX Outputs sheet sending NDI](docs/images/lvx-2.0.0-outputs.png)

*The Outputs sheet with NDI sending. One mode is active at a time; the sheet
shows the canvas resolution, source name and live sender statistics.*

Open **Outputs** and choose exactly one mode:

| Mode | Behaviour |
|---|---|
| **Disabled** | No output window or sender. The operator preview still works. |
| **NDI** | Sends the program canvas over the LAN; no output window opens. |
| **LVX Direct Output** | A window on the selected display; optional full screen. |
| **HDMI Output** | A full-screen window on the selected display. It never changes the Windows display mode. |

Set **Output resolution** to a 720p–4K preset or a validated custom width ×
height. The canvas is rendered at that size independently of the operator
window. Switching modes closes the previous output before opening the new one;
the verse, theme, BLACK and CLEAR state survive the switch.

**Target display** lists the connected displays. Use **Rescan** after connecting
or disconnecting a display. Direct and HDMI letterbox the canvas rather than
stretching it.

### NDI

1. Choose **NDI** as the output mode.
2. Set the **Source name** (default `LVX`). Receivers see
   `DESKTOP-NAME (LVX)`; an old default `VSL` is migrated to `LVX`, while a name
   the operator typed is kept.
3. Press **Start sender**. The status shows sending/stopped/error, resolution,
   frame rate, frames sent and any error.
4. In OBS, vMix or another NDI receiver, add an NDI source and select the LVX
   source on the same network.
5. Press **Stop sender** before changing networks or closing LVX.

NDI troubleshooting:

- No source: confirm both machines are on the same LAN, the sender is running,
  and the receiver supports NDI; disable VPNs or client isolation that block
  multicast/discovery.
- Source appears but is black: check BLACK/CLEAR and the active theme.
- Stutter: use wired Ethernet, reduce the output resolution, and avoid running
  heavy downloads on the same link.
- NDI runtime missing: reinstall LVX. The runtime is bundled; do not install a
  mismatched runtime over it.

### BLACK, CLEAR and LIVE

**BLACK** hides the program while keeping the verse ready. **CLEAR** clears to
the theme background. **LIVE** restores the presentation. These are output
states, not navigation.

---

## 14. Manual operation and recovery

- **Navigate manually:** use the Bible browser book/chapter/verse controls, the
  previous/next arrows, search, the queue or a spoken command.
- **Correct a wrong reference:** present the correct passage manually. A manual
  action takes priority over pending automatic results; the automatic path
  checks a navigation boundary before replacing what you chose.
- **Recover from a wrong voice result:** press Stop, correct the verse, then
  press Listen/Follow again. The transcript is preserved for review.
- **Stop and restart listening:** use **Listen/Stop** in the Transcript panel.
  The speech runtime is managed by LVX; do not start a second copy of the ASR
  runtime.
- **Audio device changed:** stop listening, refresh the device list, select the
  new device and channel, test it, then listen again.
- **Temporary model/runtime error:** read the message in the transcript panel
  or startup screen. Restart LVX once. If the model is reported missing,
  reinstall LVX; model downloads are disabled.
- **Close safely:** close the operator window and wait for the speech runtime to
  exit. Do not kill processes while the app is shutting down unless it is
  unresponsive; the uninstaller handles owned processes for uninstall only.

---

## 15. Troubleshooting

| Problem | Possible cause | Recommended action |
|---|---|---|
| LVX does not start | Missing or damaged runtime resources; blocked by security software | Reinstall LVX, check the SmartScreen/antivirus quarantine, then start again. |
| Startup stays on the loading screen | Speech runtime is slow to start or failed | Wait up to a minute; if it fails, read the error and restart LVX. |
| “Speech engine unavailable” | Model or NeMo runtime missing/damaged | Reinstall LVX; do not copy model files from another version. |
| No microphone input | Wrong device, muted input, Windows permission | Check Settings → Audio, Windows Sound settings and the input meter. |
| Wrong microphone captured | Wrong multichannel channel selected | Use Channel testing, select the preacher’s physical channel, check for “Same as Ch N”. |
| Silent or very quiet recognition | Low gain, wrong channel, noise gate | Raise Input volume moderately, speak into the selected microphone, disable Windows enhancements. |
| Clipping/distortion | Input too hot | Lower the interface gain or LVX Input volume. |
| Bible reference not detected | Ambiguous speech, noise, unusual pronunciation | Repeat the reference clearly, use a simpler form, or navigate manually. |
| Wrong book detected | Homophones (“Sam” → Psalms) or an unclear ordinal | Say “First/Second Samuel”, spell the book in the browser, or correct manually. |
| Translation does not switch | Unrecognised command or edition name | Use the selector, say the full name/abbreviation, verify the active badge. |
| Verse missing after switching | The edition does not contain that verse | Choose another edition deliberately; LVX will not substitute one. |
| Follow does not advance | Reading does not match the declared chapter strongly enough | Confirm the chapter, speak the text clearly, check the translation, or advance manually. |
| Follow jumps or stalls | Commentary, skipping, or a large jump | Pause, correct manually, resume; keep the passage range narrow. |
| Semantic suggestions look wrong | Paraphrase is below the threshold or shared by several verses | Use Manual mode, raise the threshold, or search lexically. |
| NDI source missing | Sender stopped, network isolation, receiver problem | Start the sender, check LAN/firewall, reselect the source in the receiver. |
| Output is black | BLACK is active or the output is disabled | Press LIVE; check Outputs mode and Start sender/window. |
| Settings not saved | Data folder not writable or app closed during write | Check `%LOCALAPPDATA%\LVX\LVX`, restart, and avoid killing the process. |
| App closes unexpectedly | Runtime/resource failure | Restart, note the message, and use Send feedback with diagnostics. |

---

## 16. Frequently asked questions

**Does LVX need the internet?**
No. Speech recognition, Bible retrieval, semantic search, presentation and NDI
work offline. Only the optional feedback page opens GitHub in a browser.

**Does LVX transcribe the whole sermon?**
It keeps a live transcript for the operator, but its purpose is Scripture
presentation. It is not a transcription or captioning product.

**Does it recognise Nigerian English?**
The Nemotron model and the alias/reference layers are tuned for Nigerian English
sermon speech, including Yoruba/Igbo/Hausa book pronunciations and common
variants. No accent is recognised perfectly; verify references live.

**Can I use multiple microphones?**
One capture device and one production channel are transcribed at a time. A
multichannel interface can expose several microphones; select the preacher’s
channel and use Channel testing to identify it.

**Can I use a multichannel interface?**
Yes. LVX isolates one physical channel before transcription and warns when two
channels carry the same signal.

**Can I change translations during the sermon?**
Yes, by selector or voice. The current reference is preserved; a verse missing
from the new edition is reported, not substituted.

**Does LVX support NDI?**
Yes. NDI is one of the exclusive output modes and sends the composed program
canvas at the configured resolution.

**Can I use a second monitor?**
Yes. LVX Direct Output and HDMI target a selected display; the operator window
can stay on the primary display.

**What happens when a verse is missing from a translation?**
LVX reports it and does not substitute another translation. Choose an edition
that contains the verse if you need it on screen.

**Does LVX move through verses automatically?**
Only with Scripture Follow, and only inside the declared chapter. A single
reference presents one verse; semantic Auto may present a clear paraphrase
winner.

**What is the difference between Follow and voice navigation?**
Voice navigation executes an explicit command. Follow continuously aligns the
display to a chapter being read, without a command for every verse.

**How do I report a bug?**
Use Settings → Send feedback, choose Bug report, attach diagnostics if you
consent, and click **Open GitHub issue**. Review the pre-filled issue before
submitting. If the destination is not configured, report through the support
link in the release notes.

---

## 17. Privacy and offline operation

- Microphone audio is captured and processed on this computer. It is not sent to
  a cloud service.
- The transcript, detections, search queries and Bible history stay local.
- The Nemotron model, semantic encoder and Bible corpora are local files.
- NDI sends video on the local network only when the operator starts the sender.
- The feedback page includes only what the operator types plus, if explicitly
  enabled, non-sensitive diagnostics: LVX version, OS, Python version, renderer,
  model readiness and listener phase. It never includes microphone audio,
  transcript, Bible history, account data or API keys.
- The application opens GitHub only when the operator clicks **Open GitHub
  issue**; it does not submit on the operator’s behalf.

---

## 18. Release information

| | |
|---|---|
| Product | LVX |
| Release | 2.0.0 |
| Release date | 7 December 2026 |
| Architecture | Windows x64 |
| Installer | `LVX-Setup-2.0.0-x64.exe` |
| Portable | `LVX-Portable-2.0.0-x64.zip` |
| Source | Private; not published in this repository |
| Support | [Release page](https://github.com/basster20/verse-listener-releases/releases/tag/v2.0.0) and the feedback page in LVX |

### Known limitations

- Windows 11 x64 is the tested platform; Windows 10 is expected but not
  validated for this release.
- The build is not code-signed, so SmartScreen may warn on first run.
- Live microphone capture, external NDI receivers and HDMI output were verified
  on one machine, not across a hardware matrix.
- Scripture Follow aligns within a declared chapter; it does not follow across
  chapters automatically.
- Semantic retrieval has a similarity floor: a weak paraphrase returns no
  automatic result rather than an unrelated verse.
- The five copyrighted English editions ship under the publisher authorization
  recorded in the notices. The KJV is public domain in the US but subject to
  Crown rights in the UK; do not redistribute the complete KJV corpus in the UK
  without permission.
- The interface currently uses the internal package/command name `vsl`; this is
  not user-facing and does not affect operation.

### Previous releases

These releases were originally published under the VSL name. Their tags, dates,
binaries and checksums are unchanged; only the public presentation now uses LVX.

| Release | Tag | Historical note |
|---|---|---|
| LVX 1.0.2 | [`v1.0.2`](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.2) | Published as VSL 1.0.2 on 5 December 2026 |
| LVX 1.0.1 | [`v1.0.1`](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.1) | Published as VSL 1.0.1 on 4 December 2026 |
| LVX 1.0.0 | [`v1.0.0`](https://github.com/basster20/verse-listener-releases/releases/tag/v1.0.0) | Published as VSL 1.0.0 on 4 December 2026 |

---

## 19. Third-party notices

LVX is proprietary software. Its source code is not published and no
open-source licence is granted for it.

LVX bundles third-party components under their own terms, including Qt/PySide6
(LGPLv3), the NVIDIA Nemotron model (NVIDIA Open Model License), NeMo-Speech.cpp
(Apache-2.0), the EmbeddingGemma semantic encoder (Gemma Terms of Use), NDI
(Vizrt NDI SDK terms and trademark), Inter and Figtree fonts (SIL OFL 1.1), and
the Bible translations described above.

The complete notices and licence texts are installed under
`resources\licenses\` and reproduced in
[NOTICES.md](https://github.com/basster20/verse-listener-releases/blob/main/NOTICES.md).
NDI® is a registered trademark of Vizrt NDI AB. NVIDIA and Nemotron are
trademarks of NVIDIA Corporation. `Biblica` is a registered trademark of
Biblica, Inc.

---

**LVX 2.0.0 — Speak it. See it.**
