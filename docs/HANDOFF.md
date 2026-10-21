# AuraScribe — Project Handoff

> **This is the single source of truth for project state.** If you are an AI assistant
> starting a fresh session, read this file first, then `docs/PROJECT-JOURNAL.md` (the journey /
> every experiment tried) and `docs/ARCHITECTURE.md`. Update this file at the end of every task —
> and append a dated entry to `docs/PROJECT-JOURNAL.md` for any **major** change — see
> `docs/MAINTAINING-DOCS.md` for the rules.

**Last updated:** 2026-10-21 (**README SEO pass for the Notetaker + voice-typing keyword clusters** —
no code change. The opening paragraph now names "voice typing" and the on-device meeting notetaker;
a new H2 "A free, open-source meeting notetaker that records locally" was added (parallel to the Wispr
H2), with an honest comparison to Otter.ai/Fireflies/Fathom, a feature list, a Windows-only +
extractive-summary caveat, and an "Also searched as" line for the meeting cluster; the dictation
"Also searched as" line gained voice-typing phrasings. This mirrors the landing-site SEO work pushed
the same day (4 new blog posts + keyword/FAQ additions in `aurascribe-landing`). Prior entry below.)

**Last updated:** 2026-10-16 (**v2.2.0 release cut — Notetaker + speaker intelligence shipped**.
Version bumped 2.1.0→**2.2.0** across the four synced files (package.json, Cargo.toml, Cargo.lock,
tauri.conf.json). README updated (badge, a "New in v2.2.0 — Notetaker" callout, a Notetaker feature
bullet, 2.2.0 asset names); **`docs/RELEASE-NOTES-v2.2.0.md`** written. Owner chose: version **2.2.0**,
**publish as Latest**, **merge PR #5 to master**, **defer prompt-optimization** to its own effort
(plan at `docs/superpowers/plans/2026-10-16-prompt-optimization-make-it-work.md`). The stale v2.1.0
tag + draft release (cut at the old panel-only commit) are superseded by 2.2.0. Release mechanism:
`release.yml` builds Windows/macOS/Linux with `--features moonshine` on a tag push and creates a draft;
publish as Latest once CI is green. **Prompt optimization is NOT working** today (it echoes input; the
`prompt` feature is off in the shipped build) — PR #3 has the real llama-cpp-2 code but is
conflicting + never compile-verified; see the plan. Also this session: the in-app **meeting detail now
opens as a full page** (back button, big serif title) instead of inline under the list — the Wispr-like
scalable layout the owner asked for. **Prior same-day — Notetaker speaker intelligence — live speaker labels + names
(Layers A + C), plus the panel chrome/list work below**. The Notetaker now understands *who* is
speaking and names them, **mid-meeting**, more capably than Wispr. Design:
`docs/superpowers/specs/2026-10-16-notetaker-speaker-intelligence-design.md`. **What shipped this
pass:** (1) a pure, 15-test **`diarize` engine** — Layer A `attribute_channel` ("You" vs guest
straight from our *separate* mic/loopback buffers — near-perfect on headphones, zero model), Layer B
`OnlineClusterer` (cosine centroids + agglomerative self-correction; the maths is tested, the
embedding extractor it consumes lands later on-device), and Layer C `resolve_speaker_names`
(address/intro/self-intro detection, confidence-gated, spelling-normalised). A fixture built from the
owner's **real pasted Wispr transcript** proves it resolves Teresa + Lenny, **rejects the one-off
"William" mis-hearing**, and leaves the lone stray line unnamed — i.e. it avoids the exact mislabel
Wispr itself produced. (2) **Wired live**: migration `014_meeting_speakers.sql` (speakers table +
`meeting_segments.speaker_cluster`); `process_tick` attributes each window by channel RMS; the chunker
re-resolves names every window and emits a `meeting-speakers` event so the UI relabels a cluster
**live and retroactively** ("Speaker 1" → "Teresa"); `get_meeting` returns speakers; `rename_speaker`
command (user edits win). (3) **UI**: `src/lib/speakers.ts` shared turn-grouping + theme-aware speaker
colours; the panel and in-app view render the transcript **grouped by speaker** — coloured, editable
name headings, grouped bubbles, an "N speakers" chip — live and on review. **120 Rust tests pass, tsc
clean, verified in /preview** (You + a named guest, grouped/coloured/editable). **Status of the four
layers:** A (You/guest) + C (names) are **live**; **Layer B** (guest split into Speaker 1/2/3) is
**built** — `embedding.rs` wraps sherpa-rs `EmbeddingExtractor` (nemo_en_titanet_small, ~40 MB
**opt-in download**, "Separate speakers" banner in the Notetaker view), the chunker fingerprints each
guest window → `OnlineClusterer` → Speaker 1/2/3, re-clusters every ~30 s to self-correct
(`meeting-remap` event + DB remap), and falls back to a single guest cluster when the model isn't
downloaded; the embedding *extraction* needs on-device verification like the loopback path. **Resume a
past meeting** is **built** — `start_meeting(resume_id)` continues an existing meeting (offsets +
naming + guest numbering continue; `finish_meeting` won't shrink duration), with a **Resume** button in
the detail. **Layer D (word-by-word streaming) — engine BUILT and FFI VERIFIED; live wiring remains.**
`streaming.rs` builds the online transducer recognizer sherpa-rs has no safe wrapper for, via raw
`sherpa-rs-sys` FFI (same pattern as `nemo_ctc.rs`): a small streaming zipformer (~45 MB, opt-in
download of encoder/decoder/joiner/tokens) through `CreateOnlineRecognizer` + `AcceptWaveform` +
`IsOnlineStreamReady`/`DecodeOnlineStream` + `GetOnlineStreamResult` + endpoint/reset. The unsafe FFI
was **de-risked by running it**: an `#[ignore]` smoke test (`streaming_ffi_smoke`) loaded the real
model on this machine and decoded silence to `""` without crashing — so the config structs and call
sequence are correct (run: download the 4 files into `<models>/streaming-zipformer-en-20M`, then
`cargo test --features moonshine streaming_ffi_smoke -- --ignored`). Opt-in download + status commands
and ipc wrappers are in. **Now fully wired and verified end to end.**
`StreamingRecognizer` holds a persistent online stream (`accept`/`poll`/`reset`); when the streaming
model is downloaded the chunker runs a **streaming loop** at ~300 ms cadence that emits a
`meeting-partial` event (the growing hypothesis) and, on a speech **endpoint**, finalizes the
utterance through the normal speaker-attribution + naming flow. The proven chunked offline path is
untouched and runs when streaming is off. UI: a growing **partial line** (muted, pulsing caret, under
the right speaker) in the panel and the in-app live transcript, plus an opt-in "Word-by-word
transcript" download banner. **Verified by running:** a smoke test decodes a real speech wav in
live-style chunks to actual words ("THE YELLOW LAMPS WOULD LIGHT UP HERE AND THERE…"), proving the
FFI + the accept/poll/endpoint/reset flow the live loop uses. The 20M model is light (all-caps, a bit
less accurate — labeled as such); swapping in a larger streaming model later is a one-line model
change. **So all four layers (A/B/C/D) + Resume are built; remaining polish is on-device accuracy/
latency tuning and optionally a punctuation/casing pass on streaming output.** **Also fixed:** the
selected-meeting highlight now tints from the accent (`--primary`) so it matches light/dark/glass. **Also
fixed this session:** the panel now **loads fresh for each meeting** (the reused panel window kept the
previous meeting's live transcript — reset on new meeting + drop stray cross-meeting segment events).
No cloud added anywhere. On PR #5; v2.1.0 release draft **held** pending on-device sign-off.
**Prior same-day — Notetaker panel window chrome + premium list redesign** — the
floating panel now has real window chrome top-right: **Expand** (⤢) grows it to a large centered
reading window, **restore** (the "small window" icon) docks it back to its default full-height
right-edge size, **Minimize**, and **Close** (hides the panel and brings the main app window back —
the meeting keeps recording, controllable again from the in-app Notetaker view). New Rust commands
`panel_dock` / `panel_expand` / `panel_close` in `panel.rs` do the monitor-aware sizing (expand =
~72%×92% of the work area, centered; restore reuses the existing dock `position()`); expanded view
constrains text to a 720px column so lines stay readable. The **in-app Notetaker list** was
redesigned Wispr-style: meetings are now **grouped by day** ("Today" / "Yesterday" / "Tue, Oct 13")
with clean rows — a rounded icon tile, title, and a muted `time · duration · words` subline — with
theme-robust **hover** (`bg-muted/70`) and **selected** (`bg-muted` + inset `primary/0.35` ring)
states and a delete action that reveals on hover. `tsc` clean, `cargo check` clean, both verified in
`/preview` (panel chrome + date-grouped list, dark; selected ring confirmed). On PR #5; the v2.1.0
release draft stays **held** pending the owner's on-device sign-off. **Prior (2026-10-14):**
**Notetaker Phase 2 — on-device VERIFIED + real-time transcript** —
the owner ran a real capture and `aurascribe.log` confirms **both paths work**: mic `format=F32,
48000Hz, 1ch` and **WASAPI system loopback `48000Hz, 2ch, 32bit, float=true`** — the previously
unverified COM audio path is proven on hardware, and Test A (Notepad paste-first fix) works perfectly.
Phase 2 added: (1) **real-time transcript** — the chunker now emits a `meeting-segment` event per
window (cadence lowered 10s→6s) and the Notetaker view shows a **live transcript panel** that grows
while recording, instead of only after Stop; (2) **local auto-rename** — `stop_meeting` derives a
title from the first sentence of the transcript (no model, no cloud) and emits `meeting-finished`.
`cargo check` clean, **cargo test 95/95** (3 new `derive_title` tests), `tsc` clean, live panel +
auto-title rendered/verified in `/preview` (added event-API stubs to the harness). **Open product
decision (owner raised):** the owner is reconsidering the strict no-cloud rule for *recency-dependent*
features (fact-check/enrichment) and wants a strategy — captured as a decision to make, NOT yet built;
summaries remain local-only (opt-in Qwen) until decided. Nothing cloud added. **Prior (2026-10-13):**
**Notepad injection fix + Notetaker MVP (Phase 1)** — see the
`### 2026-10-13` section below and `docs/superpowers/specs/2026-10-13-notetaker-design.md`. Two
things landed: (1) **the permanent fix for the Windows 11 Notepad garbling** a user (Ryan) reported
— his short dictations came out as `......`/`?????` **only in Notepad**, because the modern
WinAppSDK/RichEdit Notepad mishandles rapid injected Unicode keystrokes (Notepad++ / browser worked,
isolating it). Fix: **Windows now pastes every dictation** (the path that provably can't corrupt
text); per-char typing is the fallback only. `cargo check` clean, injection tests pass. **E2E
confirmation = owner dictating into the new Notepad.** (2) **Notetaker Phase 1** — local meeting
transcription backend: migration `011_meetings.sql` + DB methods, `meeting.rs` with **WASAPI loopback
(system audio) via the existing `windows` crate** + mic mix + a chunker reusing the dictation ASR
pipeline, 7 Tauri commands, and a **Notetaker sidebar view** (start/stop, list, read, delete). **92/92
cargo tests, tsc clean, UI rendered + verified in `/preview`** (list + transcript detail). **NOT yet
verified: the WASAPI loopback + mic capture + transcription at runtime** — that is COM audio code the
sandbox cannot exercise; it needs the owner to run a real call and check `aurascribe.log` (logs the
detected loopback format/rate). No cloud, no account, **no AI summary** (explicitly out of scope to
respect the no-cloud/lightweight non-negotiables). Nothing committed/pushed. **Prior:** 2026-09-23
(**v2.0.3 release prep** — the window/audio fixes below are on branch `fix/window-pinning-and-audio-capture` as **PR #4** (CI green: cargo test 88/88 + tsc), the rebuilt 2.0.2 installer was verified installed+launched on Windows, and a **build-only `workflow_dispatch` Release run built Windows ✓ and the Linux `.deb` ✓** (clean-container smoke test passed) — macOS failed on a transient `next build` Google-font fetch (`Newsreader` override), re-run triggered; not a code issue (Win+Linux built the same frontend fine). **Version bumped 2.0.2 → 2.0.3** across the four synced files; **release notes drafted** at `docs/RELEASE-NOTES-v2.0.3.md`; diagnostic capture logging added (format at start + deferred-flush count at stop). **PR #3 (`feat/prompt-optimizer-and-overlay-fix`) evaluated and NOT merged** — it is `CONFLICTING`/`DIRTY` against master AND its own body marks the llama-cpp-2 optimizer "not compile-verified" + both features "need on-device verification"; it fails "merge only if implemented properly" on both counts, so it stays open for its own rebase + `test-build.yml` on-device cycle. **Remaining before publishing v2.0.3:** (a) owner confirms the Windows app (window no longer pans; dictation still full), (b) friend runs the Linux `.deb` + sends `aurascribe.log`, then merge PR #4 → `git tag v2.0.3` → review draft → publish. Prior: 2026-09-21 — **Window/layout "slides around & feels cheap" fix + audio-capture robustness for the Linux "only half my words" report** — three targeted fixes, all sandbox-verified where possible, honest about what still needs the friend's hardware. (1) **Content can no longer pan/rubber-band inside the frameless window.** `html`/`body` are now pinned to the viewport (`body { position: fixed; inset: 0; overflow: hidden }`, `html { overflow: hidden }`) and the root React containers use `w-full/h-full` instead of `w-screen/h-screen` (`100vw` reserves scrollbar width and overflowed a few px). **Verified in the browser preview**: zero horizontal/vertical document overflow at both the design size and the 860×560 minimum, sidebar fully on-screen at min width (left:0 → right:216), nothing clipped. This is the root cause of *both* the Windows "moves within the frame" report and the Linux "width not kept / layout breaking" report — a document that could scroll even 1px let webkit/GTK pan the whole page. (2) **Audio capture is now sample-format-agnostic** (`build_capture_stream::<T>` dispatches on `config.sample_format()` → f32 / i16 / u16, converting via `f32::from_sample`). The old callback hard-coded `&[f32]`; many Linux/ALSA & PipeWire mics default to an **integer** format, on which the f32 stream fails to build → captured nothing. `check_microphone_permission` got the same treatment so an i16 device no longer falsely reads as "mic blocked." Capture now also **logs the detected format/rate/channels at start and a "deferred flushes" count at stop** (`aurascribe.log`), so the friend's Linux run shows the fixes firing (e.g. `format=I16` + a non-zero deferred count = the no-drop path saved audio). (3) **The capture callback no longer DROPS audio on lock contention** — the single most likely cause of "only half my words were transcribed." The realtime callback could only `try_lock` the shared buffer and *silently discarded the whole callback* when the drainer held it; it now accumulates into a per-stream `local` buffer and flushes on the next successful lock, so contention only *defers* samples, never loses them. `cargo check` clean, **88/88 tests pass**, tsc clean. **⚠️ Cannot confirm the transcription-accuracy improvement from this Windows box** — the drop/format bugs are real and platform-plausible, but the friend's on-device `.deb` run + `aurascribe.log` is still the proof. Nothing pushed/committed. Prior: 2026-08-28 — **Linux DICTATION VERIFIED on real hardware** — the friend's `.deb` installs, downloads models, records and transcribes: the missing-`.so`/segfault crash is genuinely fixed on-device. **New open issue: accuracy — transcription drops/misses words** for that friend (which model unknown, awaiting his reply). Pipeline reviewed (`commands.rs` capture at ~L471 + drain at ~L268): candidate causes are (1) live-chunk boundary effects, (2) the capture callback `try_lock()`-drops-audio pattern (real smell, small window), (3) an f32-only `build_input_stream` assumption that would fail on i16-default ALSA devices. Needs the friend's **model + a concrete said-vs-shown example + `~/.local/share/AuraScribe/aurascribe.log`** to pinpoint before fixing — do not rewrite the proven audio path on a guess. Also: **v2.0.2 PUBLISHED as Latest** (https://github.com/JeswinJestin/AuraScribe/releases/tag/v2.0.2) — `.exe`/`.deb`/`.dmg` attached; Linux verified, macOS labelled untested preview, release notes carry the known-accuracy note. Merged PR #2 (Linux `.deb` library bundling + Storage management), bumped 2.0.1→2.0.2, tagged `v2.0.2`. Release run 33146495019 GREEN on all 3 OSes; the Linux clean-machine `ldd` gate passed again. Draft has `AuraScribe_2.0.2_x64-setup.exe` (9.4 MB), `_aarch64.dmg` (25.9 MB), `_amd64.deb` (11.2 MB, libs bundled). **Not yet published to Latest** — Windows is proven, but Linux/macOS *dictation* still needs on-hardware confirmation (friend testing the .deb). Publish the draft from the Releases page when ready. Prior: 2026-08-27 — **Linux `.deb` fix — bundle the sherpa/onnx `.so`**: a tester's `.deb` died with `error while loading shared libraries: libsherpa-onnx-c-api.so`, and hand-compiling sherpa-onnx to fill the gap then segfaulted (ABI/version mismatch). Root cause: the Linux CI job never bundled the runtime libs (only macOS did). Fixed in `release.yml` — a Linux step injects the **exact** libs this build linked against into `/usr/lib/AuraScribe` (matching build.rs's rpath), sets `$ORIGIN` rpath on each so sherpa finds onnxruntime, and **verifies the layout with `ldd` in CI** before repacking. Ships in the next tag; owner tags + runs the `.deb` to confirm a model loads. See the Linux entry below. ALSO today: **Storage management + lightweight model direction** — new Settings → Storage view (per-model size + delete, totals, DB size) and one-click reclaim of orphaned/partial model downloads; `.part` partials auto-cleaned on startup; found ~6.2 GB of dead Whisper leftovers on the owner's machine that nothing was cleaning up. Prompt-optimization model switched to **Qwen2.5-0.5B (~0.4 GB) default, 1.5B optional** to stay light. `storage.rs` + 6 tests (88/0 total), tsc clean, Storage UI rendered in `/preview`. See the two 2026-08-27 entries below. ALSO earlier today: **prompt-optimization engine — Phase 1 scaffolding SHIPPED**, Tasks 1–4 of the plan: `optimize.rs` intent-adaptive system prompt + `prompt` cargo feature, clipboard `capture_selection`, migration `010` + enable/hotkey settings + UI section, and the `optimize_selection` command wired to a second global hotkey. All sandbox-verifiable and green — 5 optimize tests, `--features prompt` compiles. The **actual LLM call stubs to identity** (echo) until the owner-only Tasks 5–6: wire `llama-cpp-2` + a Qwen2.5-1.5B Q4 GGUF, then build/test on-device. See the 2026-08-27 entry below. Prior: 2026-08-25 — merged PR #1; **overlay reliability fix**; **PR CI** now runs `cargo test`+`tsc` on every PR (green on the runner); **opt-in spectral noise reduction** (`denoise.rs`, FFT spectral subtraction, off by default, 5 unit tests, 77/0). Overlay + noise-room efficacy need an on-device rebuild/mic to confirm. Prompt-optimization engine = still a spec-first item (needs a local-LLM dependency; not built). See below) &nbsp;·&nbsp; **Owner:** Jeswin Thomas Jestin

**Prior update:** 2026-08-18 (**v2.0.0** — first cross-platform release: CI now green on Windows/macOS/Linux. Fixed the warm-cache Windows DLL regression, switched Linux to a reliable `.deb`, and made the macOS `.dmg` self-contained: rpath in build.rs + embedded sherpa/ONNX dylibs + ad-hoc signing. New `docs/INSTALL.md` with macOS Gatekeeper steps. README + ARCHITECTURE.md rewritten for cross-platform. macOS/Linux model-loading still needs an on-device check — see below) &nbsp;·&nbsp; **Owner:** Jeswin Thomas Jestin

**Insights Stage 2 — shipped as v1.2.0:** the **yearly "Your Year" recap** (`year_recap` +
`RecapView`, reachable from Insights year-round, own sidebar entry Dec–Jan) and **shareable PNG cards**
(`lib/shareCard.ts` canvas → `save_share_image` command → Pictures folder, dependency-free, nothing
uploaded). Recap numbers verified against the real DB; tsc + 61 tests + moonshine build clean. The
card *visual* + save are cosmetic/additive (can't break dictation) — owner should glance in-app.
Streak-card share button deferred as an easy follow-up.

**Since Round 35:** **v1.1.0 released** (streaks + migration LF fix; correct 8.6 MB DLL-bundled
installer — a `npm run build` 4.9 MB build that omitted the DLLs was caught and discarded). A
**NeMo-CTC short-chunk experiment FAILED and was reverted** — the IndicConformer model degrades on
long inputs *and* fragments on short ones, so chunking can't fix it; Malayalam/Kannada are robust
only on short, clear, pure-Malayalam speech, and the real fix is a **better multilingual Indic model
(v2)**. The **sherpa docs PR #847 should be closed honestly** for the same reason. Full narrative +
all experiments now live in **`docs/PROJECT-JOURNAL.md`**.

**Status — v1.0.0 (first stable release), multi-engine, Windows. Malayalam AND Kannada VERIFIED
working by the owner's real mic tests.** AuraScribe presses a hotkey → speaks → clean text at the
cursor, 100% local. Five model tiers cover English, ~40 Asian languages, 25 European languages, and
Malayalam/Kannada — all fast, offline, free. Words/Snippets apply to dictation; cleanup, glass
default, 5-step onboarding, overlay click-to-stop all shipped.

**v1.0.0 changes (this milestone, see `docs/superpowers/specs/2026-08-08-v1-release-design.md`):**
- **Recommended model** now elects **AuraScribe English (Moonshine base)** — the election in
  `engine.rs` was speed-first (electing the fractionally-faster Mini); switched to accuracy-first,
  tie-broken by fastest (`elect_recommended`, with tests).
- **Dropdowns** — new accessible `Select` (`ui.tsx`) replaces the four native `<select>`s in
  Settings; themed popover, keyboard nav, no OS-drawn list.
- **History** — day-grouped headings, "Show more" pagination, a 6-month usage heatmap, and
  date-range delete (`db.daily_counts` / `delete_transcripts_between` + commands + `HistoryView`).
- **Cleanup** verified engine-agnostic (applied to the transcript string post-transcribe, no
  per-engine branch) — runs for all five engines.
- Injection "paste into terminal" report investigated: not reproducible (both typing and paste
  paths verified landing in Claude Code); transient, no code defect found.
- **Cross-platform:** macOS/Linux remain Windows-only for now — the honest plan (Linux via WSL2/VM;
  macOS via CI + a cloud/borrowed Mac) is not yet implemented and must be verified on-target.

**Open-source contribution (in progress):** Malayalam model published to HuggingFace
(`jeswinjestin/sherpa-onnx-nemo-ctc-indicconformer-malayalam`, verified: model.onnx + tokens.txt +
`test_wavs/0.wav`). Part A ✅ and Part B ✅ (sherpa-onnx discussion #3199, "Update — solved" comment)
done; Part C (docs PR) drafted, awaiting a maintainer reply before opening. Kannada is next (same
process, its own HF repo — batch with the Malayalam docs PR). See `docs/CONTRIBUTING-MALAYALAM.md`
(git-ignored: owner's private process notes).

**`.gitignore` hardened this session:** excludes local agent tooling (`.agents/`, `.codex/`,
`.github/hooks/`, `skills-lock.json`), the owner's private contribution/research notes, and the
Colab export notebook — so only working code + public docs get pushed. Verified no secrets or
machine-path leaks in the pushable tree.

**Current state at a glance**

- **Speech engines** (all via the `engine.rs` `Asr` facade, routed by each model's `EngineKind`):
  | UI name | `EngineKind` / crate | Model id(s) | Coverage | Verified? |
  |---|---|---|---|---|
  | AuraScribe English (+ Mini) | Moonshine (sherpa-rs) | `moonshine-base-en`, `moonshine-tiny-en` | English, ~0.1× | ✅ owner |
  | AuraScribe Asian | Dolphin (sherpa-rs) | `dolphin-base-multilang` | ~40 Asian incl. Hindi/Tamil (auto-detect) | ✅ owner (log) |
  | AuraScribe European | Parakeet (sherpa-rs `transducer`) | `parakeet-v3-multilingual` | 25 European (auto-detect) | ⚠️ owner should retest |
  | AuraScribe Malayalam / Kannada | NeMo-CTC (raw `sherpa-rs-sys` FFI) | `indicconformer-ml`, `indicconformer-kn` | Malayalam / Kannada | ✅ ml owner-verified; ⚠️ kn untested |
  | (fallback engine only) | Whisper (whisper.cpp) | — none shipped — | — | engine kept as code fallback |
- **The whole ASR stack is `moonshine`-feature-gated** and **only runs in a RELEASE build**
  (`moonshine-build.bat`) — a debug build trips a harmless CRT debug-heap assertion (Round 17).
  `sherpa-rs` + `sherpa-rs-sys` provide the sherpa-onnx runtime; DLLs are bundled by the installer.
- **Models download on demand**, packaged for sherpa-onnx at download/load time. **IndicConformer
  needs `ensure_packaged`** (`nemo_ctc.rs`) to append ONNX metadata, or sherpa-onnx `exit()`s and
  crashes the app — see Round 27/26b. Never ship a sherpa model load unverified.
- **Recommendation is speed-first** (`engine.rs`) → `moonshine-base-en`. **Glass** is the default
  appearance for fresh installs. **Language UI** shows AuraScribe names + "Powered by <engine>" +
  full language lists (`src/lib/models.ts`).
- **Build + publish** (owner runs; sandbox blocks the release network fetch + git):
  1. `moonshine-build.bat` → `AuraScribe_0.4.1_x64-setup.exe` (~8.8 MB).
  2. Install elevated, replacing `C:\Program Files\AuraScribe` (PROCESS RULE below).
  3. `git push origin master` · `git tag v0.4.1 && git push origin v0.4.1` ·
     `gh release create v0.4.1 --notes-file docs/RELEASE-NOTES-v0.4.1.md src-tauri/target/release/bundle/nsis/AuraScribe_0.4.1_x64-setup.exe`
- **Open-source contribution (owner, in progress):** publish the packaged Malayalam model to
  HuggingFace + answer sherpa-onnx discussion #3199 — full guide in `docs/CONTRIBUTING-MALAYALAM.md`.
- **Next features (discussed, not built):** a **Linux** port (feasible — Tauri + Linux
  text-injection à la Handy); an **"AuraScribe Universal"** auto-routing mode (heavy: several
  engines + a language-ID router). **iOS is a redesign, not a port** — iOS bans system-wide text
  injection / global hotkeys, so the core UX can't work as-is. Kannada needs an owner test.
- **PROCESS RULE:** there must be exactly ONE AuraScribe installed. To show the owner a change,
  rebuild the installer and reinstall (elevated, replacing Program Files) — never launch a loose
  `target\*` build. Ignoring this caused the recurring "old UI" confusion (Round 19).

### 2026-10-15 (later 4) — Notetaker panel: theme fix + premium redesign (impeccable pass)

Owner: panel opened WHITE regardless of theme, and wanted Wispr-grade polish. Used the `impeccable`
skill (craft floor) over the real warm-glass tokens (the stale "instrument" DESIGN.md is superseded).
- **Theme fix (the white bug):** the in-panel `getSettings` was racing/failing, leaving the light
  surface. `notetaker_ready` now **returns the user's theme** (read from the DB), and the panel
  applies it from that return value — one reliable call. Falls back to glass.
- **Premium redesign** (`panel/page.tsx`): **serif display title** (`font-display` Newsreader, like
  the app + Wispr), per-tab **metadata chips** (Transcript: ⏱ duration · N words; Summary: ~N min
  read), cleaner tabs/spacing to the craft floor, formatted summary bullets + keyword chips, a
  "Saved to this device only" notes footer, and a polished Pause/Resume + Stop bar. Record dot pulses
  while recording.
- **Browser surfaces** (`globals.css`): themed **text selection, caret, and a thin scrollbar** from
  the palette (craft-floor "cheapest signal it was designed"), app-wide.
`cargo check` + `tsc` clean. Verified in the browser (glass populated: serif title, chips, bullets,
keywords; light/dark surface mechanism verified earlier). Theme now comes from the backend so the
white-everywhere bug is fixed at the source.

### 2026-10-15 (later 3) — Notetaker panel: theme-aware + legible, Pause/Resume, bigger

Owner feedback: the panel forced the glass theme regardless of the Settings theme, the glass was
hard to read/write on, and it needed a Resume option + more size.
- **Theme-aware & legible** (`panel/page.tsx`) — the panel now reads `settings.theme` and applies the
  same light/dark/system/glass logic as the main app, and uses a **solid, legible surface** in every
  theme (white card in light, dark card in dark, a self-contained rich **navy gradient** for glass —
  no reliance on desktop backdrop-blur, which WebView2 can't do on Windows, which is why the old glass
  looked flat/unreadable). Verified in the browser: light → white panel + ink text; dark → dark panel
  + light text.
- **Pause / Resume** — new `paused` state in `MeetingState`; the chunker discards captured audio while
  paused (nothing transcribed) and the meeting stays open until Stop. `pause_meeting`/`resume_meeting`
  commands + `meeting_status.paused`; a Pause/Resume button in the panel's bottom bar; the timer reads
  "Paused".
- **Bigger** — panel 400→**480px** wide, taller, smaller docking gaps.
`cargo check` + `tsc` clean. Window/theme runtime still needs the owner's on-device confirmation.

### 2026-10-15 (later 2) — Notetaker UX pass: window swap, full-height panel, calmer accent

Owner feedback on the first panel build (wanted it Wispr-organized, main window to get out of the
way, and the accent toned down). Changes:
- **Window swap** (`meeting.rs`) — `start_meeting` now **hides the main window** and shows the panel;
  `stop_meeting` hides the panel and **re-shows + focuses the main window**. "Meeting mode" like Wispr.
- **Full-height right-docked panel** (`panel.rs`) — `position()` now sizes the window to the monitor
  height (clear of the taskbar) at a fixed ~400px width and docks it flush right (DPI-scaled), instead
  of a small centred box.
- **Panel layout** (`panel/page.tsx`) — compact draggable header (title · elapsed · minimize), tabs,
  a content area that fills, and a **persistent bottom bar** with a prominent **Stop & save** (plus
  **Generate summary** on the Summary tab) — the Wispr bottom-anchored action pattern.
- **Calmer accent** (`globals.css`) — `--primary` was neon `#4C6FFF` at **100% saturation**; toned to
  a calm indigo (`228 64% 56%` light / `228 56% 64%` dark), with `--ring`/`--standby` matched. Fixes
  the "button too bright / doesn't match" report for BOTH the Notetaker Start button and the Dictate
  record button (same token).
`cargo check` + `tsc` clean; panel full-height layout + toned button verified in the browser. **Window
swap is Rust runtime — needs the owner's on-device run** (multi-window), same caveat as the overlay.
**Release not re-cut yet** — iterate the design on local builds first, then re-tag v2.1.0.

### 2026-10-15 (later) — Floating Notetaker panel window

Owner asked for a **separate floating window when a meeting starts** (like Wispr Flow's Notetaker
panel). Built, mirroring the proven `overlay.rs` secondary-window lifecycle:
- **`panel.rs`** (new) — a `panel`-labelled, 440×600, frameless, transparent, always-on-top,
  **interactive** (not click-through) window; created hidden at setup, `show()` on `start_meeting`,
  `hide()` on `stop_meeting`, with a `READY` flag + `notetaker_ready` command (catch-up show if the
  page loads after a meeting started) — same 404-safety and is_dev path handling as the overlay.
  Added `panel` to `capabilities/default.json` windows.
- **`src/app/panel/page.tsx`** (new) — the floating UI in AuraScribe's glass theme: draggable header
  (editable title · elapsed · minimize · **Stop**) + **My thoughts / Transcript / Summary** tabs. The
  transcript appends live via the `meeting-segment` event; notes autosave; summary on demand. Clean,
  Wispr-like, but 100% local.
- `meeting.rs` shows/hides the panel on start/stop and emits segments to it.

**Verified:** `cargo check` clean, `tsc` clean, and the panel rendered + tab-switching exercised in
the browser (header, tabs, Stop, glass theme all correct). **NOT verified from the sandbox:** the
window actually showing on meeting start (multi-window Tauri runtime) — needs the owner's on-device
run, same as the overlay. Release notes updated to announce the panel.

### 2026-10-15 — v2.1.0 cut: PR #5 opened + release draft tagged

All the 2026-10-13..15 work (Notepad paste-fix + E2E validation, Notetaker MVP → Phase 2 real-time +
auto-rename, local extractive summary, editable meetings, opt-in fuzzy dictionary correction) is on
branch `feat/notetaker-mvp-and-notepad-fix`, **pushed** and opened as
**[PR #5](https://github.com/JeswinJestin/AuraScribe/pull/5)** (CI: `cargo test` + `tsc`). Version
**bumped 2.0.3 → 2.1.0** across the four synced files; release notes at
`docs/RELEASE-NOTES-v2.1.0.md`. Tag **`v2.1.0`** pushed → `release.yml` builds the 3-OS **draft**
release. **TO PUBLISH:** merge PR #5 to master (prefer a merge commit so the tag stays on master, or
re-tag master), confirm the new Notetaker features on-device (summary / fuzzy / editable meetings /
auto-rename — Notepad fix + loopback capture already owner-verified), then publish the draft from the
Releases page. **D (opt-in online AI endpoint) is NOT in this release** — pending the explicit
build-it decision.

### 2026-10-14 (later) — Notetaker: editable meetings (rename, My notes, edit transcript)

Owner asked to make meetings maintainable like Wispr's "My thoughts". Added, all local:
- **Rename** — inline-editable meeting title in the detail header (uses the existing
  `rename_meeting`); a pencil affordance on hover.
- **My notes** — free-text notes per meeting (migration `013_meeting_notes.sql` adds `meetings.notes`;
  `save_meeting_notes` command, debounced autosave as you type). `MeetingRow`/`Meeting` gained `notes`,
  and `list_meetings`/`get_meeting` SELECT it.
- **Editable transcript** — click any line to edit it (`update_meeting_segment`, which also recomputes
  `word_count`); clearing a line deletes it (`delete_meeting_segment`).
`cargo test 105/105`, `tsc` clean, verified in `/preview` (title → inline textbox, notes field,
click-to-edit lines).

### 2026-10-14 (later) — Notetaker: local summary (item A) + record-button visibility fix

**Record button fix (owner-reported).** The Notetaker Start/Stop button used `btn-ink`, whose light
background (`hsl(--foreground)`) + white text is near-invisible in the default Glass/dark theme. Now a
filled `bg-primary` pill with a red record dot (Start) / record-coloured pill (Stop) — the same
colour-means-state language as the Dictate record button. Works in light and dark.

**Item A — local meeting summary.** A *Qwen/llama.cpp abstractive* summary needs a multi-GB model +
from-source build (unverifiable from the sandbox) and strains "lightweight", so the shippable,
charter-fit version is **extractive** (`summary.rs`): it scores the transcript's own sentences by
significant-word density (Luhn/TF), returns the top ~5 in original order + up to 8 keywords. **No
model, no cloud, deterministic, can't hallucinate.** New `summarize_meeting` command (computes on
demand from segments), `summarizeMeeting` IPC, and a **Summary** card in the meeting detail (sparkle
header "· on-device, extractive", bulleted key points, keyword chips). `cargo test 105/105` (4 new
summary tests), `tsc` clean, verified in `/preview` (Summarize → card renders). **The richer
abstractive summary (fluent prose / action items) remains the opt-in LLM upgrade** via the `prompt`
Qwen path — still unwired (needs the llama.cpp build), still never cloud.

### 2026-10-14 (later) — Accuracy: opt-in fuzzy dictionary correction (item B)

First of the owner's A/B/C/D accuracy/feature asks. **In-recognizer contextual biasing (the original
"B") is NOT feasible** — `sherpa-rs`'s `MoonshineRecognizer::transcribe` (the default engine) takes
only audio, no hotword/context list, so true in-model biasing would require forking the ASR path (a
no-go per CLAUDE.md). Shipped the achievable, local, verifiable form instead: **`expand.rs::fuzzy_correct`**
— after the exact dictionary pass, optionally fix **near-miss mishears of the user's own Words** (e.g.
"kuberneties" → "Kubernetes"). Conservative to avoid false positives: whole-word, case-insensitive,
≥5-char terms only; bounded Levenshtein (≤1 for len 5–7, ≤2 longer); same first letter; length within
±2; replaces only on a single unambiguous match. **Opt-in** via a new `fuzzy_dictionary` setting
(migration `012`, default **off**) + a "Fuzzy-correct my Words" toggle in Settings, so default dictation
is byte-for-byte unchanged. `cargo test 101/101` (6 new fuzzy tests incl. false-positive guards), `tsc`
clean. **Status of the rest:** A (local Qwen summary) needs the llama.cpp build + model — owner-hardware
to verify; C (diarization) needs a speaker model + real multi-speaker audio; D (online enrichment) is
the no-cloud line — an explicit go-decision, built only if the owner says so. Real-world accuracy of the
fuzzy pass needs the owner's mic to judge (logic is unit-proven). On branch, not merged.

### 2026-10-14 — Notetaker Phase 2: on-device verified + real-time transcript + local auto-rename

**Capture VERIFIED on the owner's hardware.** `aurascribe.log` from a real run:
`Meeting mic capture: format=F32, 48000Hz, 1ch` and
`Meeting loopback capture: 48000Hz, 2ch, 32bit, float=true`. The WASAPI loopback COM path — the one
piece the sandbox could not exercise — works. Test A (the paste-first Notepad fix) also confirmed
working by the owner.

**Phase 2 shipped:**
- **Real-time transcript.** `meeting.rs` chunker now emits a `meeting-segment` Tauri event
  (`{meeting_id, offset_ms, text}`) each time a window is transcribed, and `CHUNK_SECS` was lowered
  10→6 for a snappier live feel (fine for Moonshine's short-form model). `NotetakerView.tsx` shows a
  **Live transcript** panel that appends segments as they arrive while recording, auto-scrolling —
  the fix for "it only shows after Stop." Events are the fast path; the 1s status poll remains the
  authoritative fallback.
- **Local auto-rename.** `stop_meeting` runs `derive_title()` (first sentence / first ~8 words of the
  transcript, capped — **no model, no network**) when the user never set a title, saves it, and emits
  `meeting-finished {id, title}` so the list refreshes. 3 unit tests.
- **Preview harness** gained Tauri event-API stubs (`transformCallback` + `plugin:event|listen`) so
  event-driven views preview without throwing.

**Verified:** `cargo check` clean, **cargo test 95/95**, `tsc` clean, live panel + recording timer
rendered in `/preview`. The real-time event flow itself only runs under real Tauri (events) — the
owner confirms it in the installed app; the backend capture it depends on is already log-verified.

**Open product decision (NOT built):** the owner is questioning the strict no-cloud non-negotiable for
features that need *current* external data (fact-checking claims made in a meeting, entity enrichment)
and for stronger summaries, noting a local model's knowledge is frozen/old. This is a genuine
identity-level decision (local-first privacy is the product's whole differentiator vs Wispr Flow).
**Recorded as a decision to make, with a proposed principled middle path** (local by default for
dictation/transcription/summary; any online call strictly opt-in, per-feature, clearly labeled, never
sending content without explicit consent). Nothing cloud has been added. Summaries stay local-only
(opt-in Qwen, still unwired) until the owner decides. See the session chat for the full strategy menu
(accuracy ideas: contextual biasing/hotwords, app-aware vocab, VAD endpointing, punctuation model,
diarization, streaming partials).

### 2026-10-13 — Notepad injection fix (paste-first on Windows) + Notetaker MVP Phase 1

Two pieces of work this session; full notetaker design at
`docs/superpowers/specs/2026-10-13-notetaker-design.md`.

**1. Permanent fix for the Windows 11 Notepad garbling (user report, Ryan, Oct 2026).** His short
dictations came out as runs of `......` / `?????` **only in Windows Notepad**; the same build typed
cleanly into Notepad++ and the browser. Root cause: short text (≤120 chars) took the per-character
`SendInput`/`KEYEVENTF_UNICODE` **typing** path, and the rewritten **Windows 11 Notepad**
(WinAppSDK/RichEdit) mishandles rapid injected Unicode keystrokes — a documented buffering defect
(AutoHotkey "SendInput halted in Win 11 Notepad"; microsoft/terminal #12977). Notepad++ (Scintilla)
and Chromium drain injected input normally, which is exactly why Ryan's A/B found only Notepad broken.
**Fix (`injection.rs`): Windows now pastes EVERY dictation** (the clipboard + Ctrl+V path the code
already trusted as "cannot corrupt the text"); per-char typing is the **fallback only** for windows
that refuse paste. The clipboard-restore race was already solved (background thread, 500 ms,
restore-only-if-still-ours). macOS/Linux paths unchanged. `cargo check` clean, both injection tests
pass. **E2E confirmation is the owner dictating into the modern Notepad** (interactive injection can't
be exercised headless — the repo's standard caveat for dictation).

**2. Notetaker (local meeting transcription) — Phase 1 foundation.** The owner chose to build a
**local-capture MVP** (recording → transcript, **no cloud AI summary**) over shelving it. The charter
conflict was resolved explicitly in the spec: Wispr-Flow-style cloud STT and LLM summaries are **out**
(they break the no-cloud + lightweight non-negotiables); capturing **what you hear in the call
(WASAPI system loopback) + your mic**, transcribed **locally**, is **in**. Landed this session, all
isolated from the dictation hot path:
- **`migration 011_meetings.sql`** — `meetings` + `meeting_segments` (transcript text only; no audio
  persisted). DB methods in `db.rs` (`create_meeting`, `add_meeting_segment`, `finish_meeting`,
  `list_meetings`, `get_meeting`, `list_meeting_segments`, `rename_meeting`, `delete_meeting`).
- **`meeting.rs`** (new) — WASAPI **loopback** capture of the default render endpoint via the
  **`windows` crate already in Cargo.toml** (added `Win32_Media_Audio` + `Win32_Media_KernelStreaming`
  features — **no new dependency**, respecting "weigh every dependency"), **+ mic capture** (reuses the
  proven format-agnostic cpal path), mixed to mono 16 kHz and fed through the **existing** resample →
  trim → gain → ASR pipeline by a 10 s chunker that writes segments. 7 Tauri commands
  (`start_meeting`/`stop_meeting`/`meeting_status`/`list_meetings`/`get_meeting`/`rename_meeting`/
  `delete_meeting`), registered in `main.rs`. `MeetingState` added to `AppState`.
- **Frontend** — a **Notetaker** sidebar view (`NotetakerView.tsx`): start/stop with elapsed timer,
  past-meetings list, click-to-read transcript (mono timestamps), delete. IPC wrappers in `ipc.ts`,
  `WidgetRail` cards, `/preview` harness tab with mock data.
- **Platform honesty:** `start_meeting` returns an explicit "Windows-only for now" error off Windows
  (macOS/Linux loopback needs a virtual/monitor device). The UI states system-audio is Windows-only
  and that long multi-speaker meetings are less accurate than dictation.

**Verified:** `cargo check` clean, **`cargo test` 92/92** (88 + 4 new meeting mix/downmix tests),
`npm run typecheck` clean, and the **Notetaker UI rendered + exercised in `/preview`** (list +
transcript detail screenshotted). **NOT verified (be honest):** the **WASAPI loopback + mic capture +
transcription at runtime** — it compiles and follows the documented WASAPI loopback sequence, but it is
COM audio code the sandbox cannot exercise. The owner's first real call + `aurascribe.log` (which logs
the detected loopback format/rate) is the proof; treat it as unverified until then, exactly like the
macOS/Linux dictation audio paths. **Phase 2** = owner runs a call, confirm/repair capture, add a
recording indicator + live transcript. **Phase 3** = long-form accuracy (a dedicated meeting model,
GPU-optional), export/search, optional local summary **only** via the already-opt-in `prompt` LLM —
never bundled, never cloud. **Nothing committed/pushed.**

### 2026-09-21 — Window/layout pinning + audio-capture robustness (Windows drag + Linux "half the words")

Owner reported, with screenshots, that the frameless window's **content slides around inside the frame
and "feels cheap"** on Windows (and the layout was breaking / width not kept on Linux), and that Linux
dictation was **only transcribing about half the words**. Three fixes:

**1. The document can no longer pan inside the window (`src/app/globals.css`, `src/app/page.tsx`).**
The frameless webview let the whole page scroll/rubber-band by a hair, which webkit/GTK turns into a
draggable pan of all content — exactly the screenshots (sidebar sliding off the left, right rail off the
right). Now `html { height:100%; overflow:hidden }` and `body { position:fixed; inset:0; width:100%;
height:100%; overflow:hidden; overscroll-behavior:none }` remove the document scroll surface entirely,
and the two root containers switched from `w-screen/h-screen` (i.e. `100vw`, which reserves scrollbar
width and overflowed a few px) to `w-full/h-full`. **Verified in the browser preview** (Chromium, matching
Windows WebView2; the CSS is standard so WebKitGTK/Linux behaves identically): `scrollWidth == innerWidth`
with no horizontal or vertical overflow at the 1480×936 design size *and* at the 860×560 minimum, sidebar
fully visible (left 0 → right 216) at min width, nothing clipped. This addresses both the Windows "moves
within the frame" and the Linux "width/layout breaking" reports with one root-cause fix.

**2. Capture is sample-format-agnostic (`commands.rs`).** `start_recording`'s cpal callback hard-coded
`move |data: &[f32]|`. Many Linux/ALSA & PipeWire input devices report an **integer** default format
(`i16`/`u16`); on those, `build_input_stream` for f32 fails and the app captured *nothing*. New
`build_capture_stream::<T>` + `append_mono_f32::<T>` are generic over the sample type, dispatched by
`config.sample_format()` (F32/I16/U16), converting each sample with `f32::from_sample`. Same fix applied
to `check_microphone_permission`, which previously could falsely report "mic blocked" on an i16 device.

**3. The realtime callback no longer drops audio on contention (`commands.rs`) — the likely "half the
words" cause.** The capture callback runs on a realtime thread and could only `try_lock()` the shared
`tokio::Mutex<Vec<f32>>`; when the async drainer held the lock it **silently discarded the entire
callback's samples**. On Linux/PipeWire (larger callback buffers → each dropped callback loses more
speech, and more contention with the tokio drainer) that plausibly reads as "only half transcribed." The
callback now appends into a per-stream `local: Vec<f32>` every time and *flushes* it into the shared
buffer on the next successful `try_lock`, so a busy lock only **defers** audio — nothing is lost. The
proven drain path (`std::mem::take` under a microseconds-held lock) is unchanged.

**Verified:** `cargo check` clean, **`cargo test` 88/88**, `npm run typecheck` clean, layout proven in
the live preview. **NOT verified (be honest):** the actual transcription-accuracy gain — the drop/format
bugs are real and platform-plausible, but only the friend's on-device `.deb` run + `aurascribe.log` (said
-vs-shown example) can confirm it. **Nothing committed or pushed** (owner's "get it working first" rule).

### 2026-08-27 (later) — Linux `.deb`: bundle the sherpa/onnx shared libraries (fixes missing-lib + segfault)

A tester ran the v2.0.0 Linux `.deb` and hit two failures, both root-caused to one gap:
1. **`error while loading shared libraries: libsherpa-onnx-c-api.so`** on launch — the lib was neither
   bundled in the `.deb` nor a `DEBIAN/control` dependency.
2. **`Segmentation fault (core dumped)` at `Loading Whisper model model=moonshine-base-en`** after they
   hand-compiled sherpa-onnx to satisfy #1 — an ABI/version mismatch against a library the binary was
   never linked to.

**Root cause:** the Linux CI job (`release.yml`) built the `.deb` with **no step to bundle the private
sherpa-onnx / ONNX Runtime `.so`** — only the macOS job embedded its dylibs. HANDOFF had flagged this
("Linux ships no libs — documented preview"); the tester hit exactly it. build.rs already gives the
Linux binary the runpath `$ORIGIN/../lib/AuraScribe`, and the binary installs at `/usr/bin/aurascribe`,
so the libs just needed to land at `/usr/lib/AuraScribe`.

**Fix (in `release.yml`, Linux-only step — Windows/macOS untouched):** after `tauri build --bundles deb`,
extract the `.deb` (`dpkg-deb -R`), copy the **exact `.so` this build produced** (`libsherpa-onnx-*.so*`
+ `libonnxruntime.so*`, name-matched, bundle dir pruned) into `usr/lib/AuraScribe/`, `patchelf
--set-rpath '$ORIGIN'` each so **libsherpa finds libonnxruntime beside it** (DT_RUNPATH is not
transitive — the binary's runpath alone won't resolve a *library's* own deps), add a versioned/unversioned
`libonnxruntime.so` symlink for whichever soname sherpa references, then repack with `--root-owner-group`.
Using the build's own libs (not a hand-compiled copy) is what removes the version mismatch behind the
segfault. **Verified in CI, not just written:** the step runs `ldd` on the binary in the staged layout —
`$ORIGIN` resolves to `usr/bin`, so `../lib/AuraScribe` points at the libs just placed — and **fails the
build loudly if any sherpa/onnx lib is still `not found`.** Draft-release notes updated to say Linux now
ships its libs.

**VERIFIED IN CI (run 33076617762, branch `fix/linux-deb-and-storage`, all 3 OSes green):** the Linux
job now **installs the built `.deb` in a clean `ubuntu:24.04` container** (only its declared deps pulled —
a fresh user's machine, not the dev-heavy runner) and runs `ldd`. Log proof: 3 libs bundled into
`/usr/lib/AuraScribe` (`libonnxruntime.so` 15.5 MB, `libsherpa-onnx-c-api.so` 5.2 MB,
`libsherpa-onnx-cxx-api.so` 74 KB), and **`ALL LIBRARIES RESOLVE ON A CLEAN MACHINE ✔`** with
`libsherpa-onnx-c-api.so`/`libonnxruntime.so` resolving from `/usr/lib/AuraScribe`. The `.deb` grew
~6 MB → **11 MB** (the libs are inside), mirroring the macOS 5→48 MB proof. Runtime `depends` expanded
(`libgomp1`, `libayatana-appindicator3-1`, `libstdc++6`, `libgcc-s1`) so a clean machine pulls what the
bundled libs need. The `.deb` is a downloadable **workflow artifact** (`aurascribe-linux-deb`) — shareable
with a tester before any release. This definitively closes the missing-`.so` launch crash and the
ABI-mismatch segfault (we ship the exact libs the binary linked against, so there is nothing to mismatch).

**⚠️ Still needs the friend's hardware:** CI proves the app **installs and every library loads on a clean
machine** — the reported crash. It does NOT exercise **dictation** (mic capture, the global hotkey,
keystroke injection) — those need a real Linux desktop. Install with **`sudo apt install
./AuraScribe_2.0.1_amd64.deb`** (apt resolves the deps; `dpkg -i` does NOT and would reintroduce a
missing-dep failure). If anything still misbehaves, `aurascribe.log` names it.
**Executable naming** (`/usr/bin/aurascribe` vs package `AuraScribe_*.deb`) is standard Debian convention
(lowercase binary, CamelCase package) and left as-is — it is cosmetic and changing it risks the rpath +
the proven Windows exe name.

### 2026-08-27 (later) — Storage management + lightweight-model direction

Owner asked to keep the whole app lightweight — the prompt-optimization model, the installed footprint,
and the stored transcription data — and to manage on-device storage properly. **Measured the real
footprint first** (verify by running): the owner's `%LOCALAPPDATA%\AuraScribe` was **8.2 GB**, and the
breakdown reframed the whole request:
- **Transcript data (the "words") = 0.88 MB.** A non-issue — text is cheap. There is no reason to prune
  dictation history to save space, so we don't (it's the user's data / "memories"; keep it).
- **Models = the entire weight, and ~6.2 GB of it was DEAD** — orphaned Whisper `ggml-*.bin` files from
  removed engines/experiments (Whisper's `MODELS` catalogue is empty; the app can't use any of them) plus
  a **stranded 1.5 GB `ggml-*.bin.part`** from a failed download. Nothing ever cleaned these up. That —
  not the tiny DB — was the actual "efficient management" gap.

**Shipped (all sandbox-verified — 6 new unit tests, 88/0 total, tsc clean, Storage UI rendered in
`/preview`):**
- **`src-tauri/src/storage.rs`** (new, pure + unit-tested) — scans the models dir, classifies each entry
  as **Model** (a name the live catalogue recognises), **Orphan** (a leftover), or **Partial** (`*.part`),
  measures sizes (recursive for dirs), and reclaims orphan+partial entries. It can **never** delete a
  catalogue model. Tests cover size/recurse, classification, report totals, reclaim-only-reclaimable,
  partials-only, and a missing dir. No new dependency (self-cleaning temp dir, not `tempfile`).
- **`engine.rs`** — `Asr` gains `models_dir()`, `known_on_disk_names()` (catalogue → on-disk basenames),
  `storage_report(db_bytes)`, and `reclaim_storage()`.
- **Commands** `get_storage_report` / `reclaim_storage` (`commands.rs`, registered in `main.rs`); DB size
  = `aurascribe.db` + `-wal` + `-shm`. **Startup** now calls `storage::remove_partials()` so a
  failed/cancelled download never strands gigabytes again (full orphans are left for a deliberate reclaim).
- **Settings → Storage** (`SettingsView.tsx`, `ipc.ts` types+wrappers) — a summary (Models / Your data /
  Total), a highlighted **"Reclaim N GB"** card when orphans/partials exist, and a per-entry list
  (largest first) labelled Active model / Leftover / Partial, with Delete on active models. `/preview`
  gained a **Settings · Storage** tab with a realistic storage mock; verified rendering (Models 913 MB ·
  Your data 880 KB · Total 5.7 GB · Reclaim 4.8 GB).
- **Prompt-optimization model → lightweight default:** spec + plan updated to **Qwen2.5-0.5B-Instruct Q4
  (~0.4 GB) as the default**, with **1.5B (~1 GB) optional** for stronger rewrites (same ChatML template,
  so the engine code is unchanged). This is the owner's "keep it light" call; Task 5 wiring is still owner.

**Owner action available now:** open Settings → Storage and hit **Reclaim** to free ~6.2 GB of dead
Whisper files immediately (or delete them straight from `%LOCALAPPDATA%\AuraScribe\models`). This needs
the rebuilt app to appear in the running UI; the reclaim/scan *logic* is proven by the unit tests here.

### 2026-08-27 — prompt-optimization engine: Phase 1 scaffolding shipped (Tasks 1–4)

Executed Tasks 1–4 of `docs/superpowers/plans/2026-08-25-prompt-optimization-engine.md` — the entire
"optimize selected text into a better prompt, in place" feature **except the actual LLM call**, which
stubs to identity so the whole pipeline is exercisable end-to-end. All four landed as separate commits
(`5446809`, `cd3aee8`, `b19e345`) and are **sandbox-verified green**.

- **`src-tauri/src/optimize.rs`** (new) — owns the behavior, model-free and unit-tested. `SYSTEM_PROMPT`
  is intent-adaptive (infer structured-prompt / cleanup / both from the text) with a hard "never lose
  the original context, output only the result" rule. `build_prompt()` wraps text in the Qwen2.5/ChatML
  template. `optimize_text()` is feature-gated: `#[cfg(not(feature = "prompt"))]` → a clean "not
  available in this build" error; `#[cfg(feature = "prompt")]` → **echoes the input** (identity stub)
  until the owner wires the model in Task 5. **5 unit tests pass.**
- **`prompt` cargo feature** (`Cargo.toml`, `= []` for now) — off by default, so the standard installer
  and existing users are untouched. `mod optimize;` added to `main.rs`.
- **`injection::capture_selection()`** — saves the clipboard, sends Ctrl/Cmd+C, reads the copied text,
  restores the clipboard on the background thread (reusing the race-free §8 restore). Windows
  `send_ctrl_c` mirrors `send_ctrl_v`; macOS/Linux via enigo + arboard. Unit-tested for the read/restore
  round-trip (the copy keystroke itself isn't unit-testable).
- **Settings** — migration `010_prompt_optimize.sql` adds `prompt_optimize_enabled` (default off) and
  `prompt_optimize_hotkey` (empty → code default `Ctrl+Shift+O` / `Super+Shift+O` on macOS). Threaded
  through `SettingsRow`/`save_settings`, the `Settings` struct, `ipc.ts`, `page.tsx` `DEFAULT_SETTINGS`,
  and a new **"Prompt optimization"** section in `SettingsView.tsx` (toggle + hotkey capture + a
  model-download placeholder for Task 6).
- **`optimize_selection` command + second global hotkey** — `capture_selection()` → `optimize_text()` →
  `inject_text()` to replace, surfacing "nothing selected" / "model not available" as errors, with an
  "Optimizing…" status. `hotkey.rs` registers the second shortcut alongside dictation when enabled.
  Compiles clean under `--features prompt` (and the owner's `--features "moonshine prompt"`).

**⚠️ Deliberately NOT done here — Tasks 5–6 are owner-only (unverifiable from the sandbox):** wiring
`llama-cpp-2` (a from-source llama.cpp build needing the toolchain + a network fetch) and running a
~1 GB Qwen2.5-1.5B Q4 GGUF. Until that lands, enabling the feature + pressing the hotkey **replaces the
selection with itself** (the identity stub) — correct, honest, and enough to prove the hotkey→capture→
replace plumbing on-device. The owner builds with `moonshine-build.bat --features "moonshine prompt"`,
drops the GGUF in the models dir, and **judges rewrite quality + latency** (Task 5 Step 3). See the plan
file for the exact remaining steps.

### 2026-08-25 — overlay "I hear the sound but see nothing" bug + PR #1 merged

**PR #1 (external, `amg555`) merged** after review + local verify (cargo test 72/0, tsc clean, moonshine
build): History gets **transcript search** (`search_transcripts`, parameterized) and **single-item
delete** (`delete_transcript`), Insights gets a **streak share card** (reuses `shareCard.ts`), and
cleanup now **skips the trailing period on 1–2 word dictations** (so "git status" / "Kubernetes" stay
clean; a genuine short sentence like "Ship it" also gets no period — an accepted product call, test
updated to match). Squash-merged as `cbada1a`. Note: the repo still has **no CI on PRs** — verification
was manual; adding a `cargo test` + `tsc` PR workflow is the standing fix (offered, not yet built).

**Overlay reliability fix (owner-reported: hotkey plays the sound but no indicator appears, "at some
times").** Root-caused three independent failure paths, all fixed:
1. **Startup race** — `overlay::show` bails when the page hasn't reported `overlay_ready`, and `READY`
   is set once per session; a dictation started ~1s after launch could hide the overlay for the whole
   session. Fix: `overlay_ready` (now async, takes app+state) **catches up** — if a dictation is
   already active when the page loads, it shows the overlay immediately.
2. **Blank-window race** — the window's visibility is Rust-controlled but its *content* depended solely
   on catching one `status-changed` event; a missed event left the window shown but rendering `null`.
   Fix: `overlay/page.tsx` now **seeds authoritative status via `get_status` on mount** (events are the
   fast path, not the only path — the exact CLAUDE.md rule). `get_status`/`getStatus` already existed.
3. **Wrong-monitor** — `position_bottom_center` used the PRIMARY monitor, so on multi-monitor it could
   park the pill on a screen the user wasn't looking at. Fix: `position()` uses `current_monitor()`
   (with its coordinate offset) → primary → a fixed on-screen fallback; also re-asserts always-on-top
   on every show, and logs `Overlay indicator shown` / the not-ready reason so the log pinpoints any
   recurrence. Compiles + 72/0; **the runtime behaviour needs an on-device rebuild+reinstall to confirm**
   (can't reproduce an intermittent windowing bug from the sandbox).

**PR CI added (2026-08-25).** `.github/workflows/ci.yml` now has a `rust-tests` job (`cargo test`
on Linux, default features, installs the Tauri/whisper build deps) alongside the frontend checks, on
push + PR. Confirmed green on the runner. This is the standing fix for "no automated gate on
contributions" — a broken Rust test now shows a red check on the PR (the gap that let PR #1's failing
test through until caught by hand).

**Opt-in noise reduction shipped (2026-08-25) — `src-tauri/src/denoise.rs`.** The energy-based
pipeline can't tell a loud voice from loud steady noise; this adds STFT **spectral subtraction**:
estimate the noise spectrum from the quietest ~10% of frames (pauses are noise-only in a noisy room),
subtract per-bin with a 10%-of-magnitude floor (avoids musical-noise artefacts). **Safe by design:**
on clean audio the quiet frames are near-silent → noise estimate ≈ 0 → ~identity, so it can't wreck a
clean recording. Pure Rust (`rustfft`), no model. Exposed as a **"Reduce background noise" setting,
OFF by default** (migration `009_noise_suppression.sql`); wired into `transcribe_chunk` before
trim/gain when enabled. **5 synthetic unit tests pass** (reduces steady noise, preserves voice,
near-identity on clean, edge cases) + 77/0 overall. **Still owner-work:** real-room efficacy and the
`strength` (1.5) tuning need a mic; a trained **Silero VAD** model is the heavier follow-up for hard
non-stationary noise (nature sounds, overlapping speech) — this DSP layer handles *steady* noise.

**Prompt-optimization engine — SPEC written, not yet built (2026-08-25).** Brainstormed with the owner
and speced at `docs/superpowers/specs/2026-08-25-prompt-optimization-engine-design.md`. Decisions:
**"optimize in place"** (not "dictate a prompt") — normal dictation inserts text, then a **floating
button** (after dictation) or a **global hotkey** optimizes the recent text / current selection in
place; **intent-adaptive** output (structured prompt / cleanup / both) that **never loses the original
context**; **self-contained** (v1 uses only the selected/dictated text); **no preview window**; runtime
**llama.cpp + Qwen2.5-1.5B-Instruct Q4 (~1 GB, Apache-2.0), optional download**, feature dormant until
downloaded. Phase 1 = hotkey-on-selection POC the owner runs to judge speed/quality (llama.cpp build +
generation are unverifiable from the sandbox). Awaiting the owner's spec review before an
implementation plan.

**CI + clipboard fixes (2026-08-25).** (1) `ci.yml` rust-tests went red with `unable to find library
-lonnxruntime` — because **moonshine is a DEFAULT feature** so `cargo test` links the sherpa stack, and
a warm rust-cache prunes sherpa-rs-sys's downloaded libs (green cold, red warm). Fixed with
**`cache-targets: false`** (same as release.yml); verified green. (2) **Clipboard injection bug**
(owner: "it pasted my clipboard, not what I said, sometimes") — the paste path restored the previous
clipboard after a fixed 120 ms, so a target that read the clipboard a beat later pasted the OLD value.
Now restores on a **background thread after 500 ms, only if the clipboard still holds our text**, and
skips restore entirely if Ctrl+V didn't fire. Both Win + mac/linux paths; injection tests 2/0. Needs
the on-device rebuild to confirm.

### 2026-08-18 — v2.0.0: cross-platform release CI goes green (Win/Mac/Linux) + macOS self-contained

The v1.3.0 tag's Release run exposed three separate CI failures; all diagnosed from the real logs and
fixed. Bumped to **v2.0.0** (`package.json` / `Cargo.toml` / `Cargo.lock` / `tauri.conf.json`) — this
is the first release that builds and ships all three OSes, a major milestone worth the major version.

**Root causes (from the run 32144218157 logs, not guesses):**
- **Windows — regressed to RED on a WARM Rust cache.** `sherpa-rs-sys` copies its runtime DLLs into
  `target/release` only while *its* build script runs. On a cache hit the crate isn't recompiled, and
  Swatinem's cache prunes loose top-level artifacts, so the DLLs vanish — yet Tauri's `build.rs`
  resource check still demands `sherpa-onnx-cxx-api.dll` etc. → `resource path … doesn't exist`. (The
  *previous*, cold-cache run built Windows fine, which is why it looked intermittent.) The libs survive
  under `target/release/deps` and `build/*/out`, so the fix is a **cache-safe restore step** that copies
  them back into `target/release` before `tauri build`. Cold builds find nothing there and produce them
  normally — a no-op.
- **Linux — `.deb` built fine; only the AppImage step failed** (`failed to run linuxdeploy`). GitHub's
  runners have no FUSE, and even with `APPIMAGE_EXTRACT_AND_RUN=1` linuxdeploy couldn't resolve the
  loose sherpa/onnx `.so` libs. **Dropped AppImage from CI** (`--bundles deb`); the `.deb` is the
  reliable Linux artifact and installs on Debian/Ubuntu.
- **macOS — built the `.dmg` green already**, but the bundle was not self-contained: `sherpa-rs-sys`
  deliberately adds **no desktop rpath** (its build.rs, ~line 575, only does mobile), and Tauri doesn't
  place the dylibs in the `.app`. So even a launching app couldn't load a model.

**The real cross-platform fix (make mac/linux able to load models, not just launch):**
- **`src-tauri/build.rs`** now emits rpath link args: macOS `@executable_path/../Frameworks` (+
  `@executable_path`, `@loader_path`), Linux `$ORIGIN` (+ `$ORIGIN/../lib/AuraScribe`, `-z origin`).
  No-op on Windows (DLLs resolve from the exe dir). `cargo check` clean at v2.0.0.
- **macOS CI step** (`release.yml`): after `tauri build`, embed every produced `*.dylib` into
  `AuraScribe.app/Contents/Frameworks`, **ad-hoc codesign** the bundle (identity `-`, so an unsigned
  build is even *allowed* to launch on Apple Silicon), then **rebuild the `.dmg`** from the patched app
  with the familiar drag-to-Applications layout via `hdiutil`.
- Draft-release notes rewritten to state honestly: Windows proven; macOS/Linux previews with dictation
  logic present, macOS libs embedded + ad-hoc signed, **model-loading pending on-device verification**.

**Injection/hotkey are now genuinely cross-platform (this predates today, confirmed while auditing):**
`injection.rs` uses native Windows clipboard/SendInput and, off Windows, **`enigo`** (keystrokes) +
**`arboard`** (clipboard paste, Cmd+V on macOS / Ctrl+V on Linux). The global hotkey uses Tauri's
cross-platform `global_shortcut`. Only `system.rs::set_startup` (auto-launch on login) and
`focus_window`/`capture_foreground_window` remain Windows-only — non-core; `focus_window` is a safe
no-op off Windows.

**New: `docs/INSTALL.md`** — per-OS install guide. The macOS section is the "so Mac doesn't block us"
answer: **Open Anyway** via Privacy & Security, or `xattr -dr com.apple.quarantine
/Applications/AuraScribe.app` (needed on Sequoia 15+ where right-click→Open no longer bypasses
Gatekeeper), plus the **Accessibility + Microphone + Input Monitoring** grants dictation requires.

**⚠️ Still unverified (cannot be tested from this Windows box — be honest):** whether the embedded
dylibs/.so actually load a model on macOS/Linux. The rpath + Frameworks embedding is the standard
approach and has a good chance, but the sherpa dylibs' `install_name`s could still need an
`install_name_tool` fixup. **The test is the owner tagging `v2.0.0` and running the `.dmg`/`.deb` on
real hardware** (or a friend's). If a model won't load, `aurascribe.log` names the exact missing
library — a tight next iteration. `fail-fast: false` + the draft release exist for exactly this.

**To ship:** `git push origin master` · `git tag v2.0.0 && git push origin v2.0.0`, then watch the
Release run. Expect all three green with `.exe` / `.dmg` / `.deb` attached to the draft.

**RESOLVED — all three platforms GREEN (run 32156359386, tag v2.0.0).** Getting there took several
iterations that each taught something about the CI cache; the fixes that stuck:
- **Never cache the `target` dir** (`Swatinem/rust-cache` `cache-targets: false`). The recurring
  Windows `sherpa-onnx-cxx-api.dll doesn't exist` AND the empty macOS embed were the SAME cause: on a
  warm cache Swatinem prunes sherpa-rs-sys's runtime libs from `target` and the crate isn't rebuilt to
  re-emit them, so they exist nowhere. A cold `target` every run = the proven first-run behaviour;
  libs are always freshly copied to `target/release`. (Registry cache kept, so only ~a few min slower.)
- **`tsconfig.json` must exclude `src-tauri`** — `next build` was type-checking whisper's CMake
  `compiler_depend.ts` under `target/` and failing with "Invalid character" (only on a warm cache).
- **macOS: build `--bundles app`, not the dmg** — Tauri's dmg bundler *deletes* the `.app` right after
  packaging, so the post-build lib-embed found nothing and shipped a 5 MB hollow dmg. Now we build the
  `.app`, embed only the onnxruntime/sherpa runtime dylibs (name-filtered so no proc-macro plugins),
  ad-hoc sign, then make the dmg with `hdiutil`. **Proof it worked: the dmg went 5 MB → 48 MB** (macOS
  job log lists `libonnxruntime.1.17.1.dylib` + `libsherpa-onnx-c-api/cxx-api.dylib` embedded).

**Final asset sizes on the v2.0.0 draft:** `.exe` ~8 MB · `.dmg` ~48 MB (libs inside) · `.deb` ~6 MB
(no libs — Linux stays a documented preview). **Still needs a real-Mac run to confirm a model loads**
(the rpath + embedded libs are correct in principle; `install_name` may still need an `install_name_tool`
pass — the log will name any missing lib). The draft release is unpublished for exactly that review.

### 2026-08-18 — Spotlight onboarding (interactive walkthrough) — built + verified, HELD

Replaced the old 5-step `Onboarding.tsx` modal with an **interactive spotlight walkthrough** the
owner requested: highlight one thing, dim + blur the rest, skippable at every step, replayable.
Design spec: `docs/superpowers/specs/2026-08-18-spotlight-onboarding-design.md`.

**What shipped (frontend only, no backend/IPC change):**
- **`src/components/SpotlightTour.tsx`** — portaled overlay, no dependency. Dim+blur surround is
  four `backdrop-filter` panels tiling around the target rect (no CSS-mask fragility) + an indigo
  ring; the target is tracked every animation frame so the cut-out follows layout/scroll/resize.
  Three stops: **Welcome** (card) → **"See it work"** (animation) → **"Add a voice model"** (a real
  DOM spotlight on the Dictate Download CTA, or the record button on replay). **Skip on every step**;
  final button "Start dictating". Card is height-capped + internally scrollable so controls never
  fall off a short window.
- **`src/components/HotkeyDemo.tsx`** — the step-2 motion graphic: a JS phase machine animates
  `Ctrl+Shift+Space` pressing → mic lights up (indigo) → signal bars → text types into a faux field
  ("Hi — right where my cursor is."). Colour-matched; **reduced-motion → static final frame**. A
  deliberate, documented exception to DESIGN.md's "only the signal meter moves" rule (first-run only).
- **Wiring:** `page.tsx` shows the tour on first run (`!onboarded`) or replay, and forces the Dictate
  view + expands the sidebar so the anchor exists. `DictateView` gained `data-tour="download-model"`
  / `data-tour="record"`. `SettingsView` got a **"Replay walkthrough"** button (Application section).
  Old `Onboarding.tsx` deleted. New caret keyframe `tour-caret` in `globals.css`.
- **Dev-only preview harness** (`src/app/preview/page.tsx`, `.claude/launch.json` `aurascribe-frontend`
  = `next dev`): renders the real Onboarding tour + Insights/Streak + Recap against a stubbed Tauri
  `invoke` with sample data, so UI can be reviewed in a browser without installing the app or touching
  the owner's DB. **Note: this route is in the frontend `next build` output — remove or gate it before
  a release** (kept for now since we're not shipping).

**Verified by RUNNING (`next dev` → /preview, owner watched it live):** all three steps, the full
animation cycle (keys→mic→typed text), the spotlight landing on the real "Choose a model" button with
the ring + dimmed surround, and Skip dismissing from any step. `npm run typecheck` clean. (No frontend
vitest suite exists; the Rust side was untouched.)

**Round 2 tweaks (same day, owner feedback, verified in preview):**
- **Sound effects** in step 2 (`src/lib/demoSounds.ts`, Web Audio, no dependency): a key-press click
  and a mic-on chime, plus `playDemoVoice()` which plays `public/onboarding-voice.mp3` **if present**
  (owner will drop an ElevenLabs clip there; 404s are swallowed until then).
- **Demo now plays ONCE → holds on the finished frame → "Replay" button**, instead of an endless
  loop, so the sound cues aren't repetitive. Reduced-motion still jumps to the final frame, silent.
- **Spoken line changed** to `Schedule my email for 9 AM.` (short, specific, no em dash) — the
  `DEMO_TEXT` constant in `HotkeyDemo.tsx`; keep the voice recording matching it.
- **Demo keycaps are now derived from the real hotkey** (so macOS shows Cmd, not Ctrl).
- **Skip moved inline** next to Next in a muted tone, on steps 1 & 2 only (step 3 has just "Start
  dictating"). The prominent top-right "Skip tour" was removed.

**Per-OS default hotkeys (done, `cargo check` clean):** `commands.rs::default_hotkey()` returns a
platform default — **Windows/Linux `Ctrl+Shift+Space`, macOS `Super+Shift+Space` (Cmd+Shift+Space)**,
dodging Cmd+Space (Spotlight) / Ctrl+Space (input source). Both are modifier + non-alphabet by rule.
Registration errors are surfaced, not swallowed: `save_settings` already returns a clear error for a
bad/taken combo (commands.rs), and `main.rs` startup now sets `status.last_error` ("another app may be
using it…") instead of only logging. **The macOS combo is unvalidated on a real Mac — confirm on-target.**

**Window sizing fix (done, `cargo test` 66/66):** `main.rs::fit_to_screen` was physical-pixel and
shrink-only, so on a high-DPI/smaller laptop the 1480×936 design size scaled past the screen and the
window opened a wrong shape with its controls off the edge (the friend's "width isn't right" report).
Rewrote it to size in **logical** pixels at ~92% of the monitor work area, clamped to `[min, design]`,
DPI-correct. Split the maths into a pure `fitted_window_size()` with **5 unit tests** covering 1080p,
4K, a 1366×768 laptop, a 150%-DPI laptop, and a tiny screen. **On-screen result still needs the built
app on real machines (esp. the friend's) — only the maths is verified here.**

**Onboarding voice wired (verified 200 + decodes + plays):** owner added `public/onboarding-voice.mp3`
(1.85 s mono). `HotkeyDemo` plays it once at the "speak" phase via `demoSounds.playDemoVoice()`. Keep
the recording matching `DEMO_TEXT` ("Schedule my email for 9 AM.") in `HotkeyDemo.tsx`.

**Round 3 tweaks (same day):**
- **Onboarding voice timing** re-ordered to the real dictation flow: key click → **mic-on chime** →
  **voice plays** (`public/onboarding-voice.mp3`, 1.85 s) → **mic-off chime** (`demoSounds.playMicOff`)
  → **text appears**. The mic now visually turns off before the text lands. Demo verified in `/preview`.
- **Disable-hotkey toggle** (Settings → Hotkey): new `hotkey_enabled` setting (migration
  `008_hotkey_enabled.sql`, DB + `commands.rs` + `ipc.ts` + `page.tsx` + a `Toggle`). When off,
  `hotkey::disable()` unregisters the global shortcut so no keypress triggers dictation — "sleep" the
  app from Settings. Startup skips registration when disabled. `cargo test` 66/66, `tsc` clean. The
  on-device "disabled key does nothing" behaviour needs the running app to fully confirm.
- **Favicon** (in `../aurascribe-landing`): investigated — it is **NOT broken**. Live
  `www.aurascribe.dev/favicon.ico` returns 200 / image/x-icon / 16/32/48, deployed since 2026-08-14.
  The Google blank-globe is **Google's favicon-refresh latency**, fixable only by **requesting
  re-indexing in Google Search Console** (see the landing repo's `docs/SEO-LAUNCH-CHECKLIST.md`), not
  by code. Hardened the icon to 7 sizes (16→256) as belt-and-suspenders (uncommitted in that repo).

**Round 4 (same day):**
- **Per-OS hotkey now actually reaches a fresh install (bug fix).** The settings row's hotkey is
  seeded by migration SQL as `Ctrl+Shift+Space` on every platform, so `commands::default_hotkey()`
  (the cfg default) never applied to real installs — a fresh **macOS** install would have gotten
  Ctrl+Shift+Space and onboarding would show the wrong keys. `Database::new`'s fresh-install block now
  also sets `hotkey = default_hotkey()` (macOS → Cmd+Shift+Space). Onboarding reads that value, and
  the tour's inline keycaps map `Super → Cmd`, so the walkthrough shows the right keys per device.
  **Needs on-target macOS verification.**
- **Low-voice gain (the doable half of the audio work), DONE.** `chunking::normalize_gain()` boosts a
  quiet recording toward a healthy peak before transcription — **only amplifies, capped at 10×, leaves
  already-loud audio untouched, skips near-silent buffers.** Applied in the transcribe path after
  `trim_silence`. Pure DSP, no dependency, 5 unit tests (`cargo test` 71/71). Real-world effect on
  quiet speech needs on-device testing, but it's low-risk (a loud, working setup is untouched).
- **Landing GSC — diagnosed, no code fix warranted.** "Page with redirect" (2) = the intentional
  apex→www canonicalization (those should be non-indexed; www is canonical). "Discovered – currently
  not indexed" (4 blog posts) = normal for a ~4-day-old site; the sitemap lists them and the blog index
  links them all, so it's time + backlinks + the re-index request the owner already made. Levers are
  in `docs/SEO-LAUNCH-CHECKLIST.md` (landing repo), not code.

**HELD — nothing pushed or committed (AuraScribe app).** Per the owner: get everything working across
devices first, *then* push together. **Deferred to a FUTURE release (owner's call):** **noisy-room
noise suppression** — the hard half of the audio work (a VAD/denoise model + on-device tuning across
noise conditions), which can't be responsibly done or verified without real audio testing. Journal:
2026-08-18.

### 2026-08-18 — Cross-platform release CI (Win/Mac/Linux matrix) + config de-Windows-ing

**First slice of Project B (macOS/Linux), the CI half only.** New
**`.github/workflows/release.yml`**: a `strategy.matrix` over **`windows-latest` /
`macos-latest` / `ubuntu-latest`** that, on a `v*` tag, builds each native bundle in parallel and
attaches all of them (`.exe` · `.dmg` · `.deb` + `.AppImage`) to **one** GitHub Release. Windows
mirrors the proven local build exactly (`--features moonshine --config
src-tauri/tauri.moonshine.conf.json`); macOS/Linux use default features. Native runners (not
cross-compile) because whisper.cpp builds from source per-host and sherpa-rs downloads a prebuilt
sherpa-onnx per-host. `workflow_dispatch` = build-only validation without publishing. Linux job
`chmod +x`'s the AppImage; the release is created as a **DRAFT** for human review before publish.

**Config change (the one real hardcoded-Windows assumption):** removed the three MSVC runtime DLLs
from `bundle.resources` in the **shared** `tauri.conf.json` — otherwise a macOS/Linux runner would
bundle Windows `.dll`s into a `.dmg`/`.deb`/`.AppImage`. They now live **only** in the Windows-only
overlay `tauri.moonshine.conf.json` (which every build script already passes), so the Windows
installer is **byte-for-byte unchanged**. Verified both JSON files parse and the overlay still
carries all 7 DLLs; `bundle.targets` left as-is (Tauri filters it to the host's valid types).

**Audit:** the Rust already compiles cross-platform — every `use windows::`/`use winreg::` is inside
a `#[cfg(target_os = "windows")]` fn, and the non-Windows paths are honest `Err("… not yet
implemented on this platform")` stubs. `cpal` (sound/audio) is cross-platform. The macOS deps
(`objc2`, `core-graphics`) are declared but **unused** — a placeholder for future injection.

**⚠️ HONEST LIMITS — the macOS/Linux bundles are NOT usable yet (this is why it's a draft):**
- **They can't dictate.** Text injection, hotkey→startup, "open settings folder", accessibility all
  return the "not implemented" stub off Windows. Install + launch works; speaking pastes nothing.
  Publishing these as "production" would break *"never claim more than the code does."*
- **sherpa/ONNX shared libs aren't bundled on Mac/Linux.** On Windows the overlay copies the `.dll`s
  next to the exe; the `.dylib`/`.so` equivalents have never been located/bundled. The **first CI run's
  logs** will reveal their names — that's the follow-up before a model will load off-Windows.
- **Not verifiable from this Windows box / sandbox.** Checked via YAML validation + config parse +
  full source audit. **The real test is the owner pushing a `v*` tag.** Expect the Mac/Linux rows to
  need 1–2 iterations — `fail-fast: false` + the draft release exist precisely for that.

**To make Mac/Linux real (next):** implement injection + hotkey/startup on macOS (CGEvent +
Accessibility — the deps are already in `Cargo.toml`) and Linux (`xdotool`/`wtype`), then bundle the
sherpa/ONNX `.dylib`/`.so`. Until then, non-Windows artifacts are **experimental previews**. Full
narrative in `docs/PROJECT-JOURNAL.md` (2026-08-18).

### Round 35 (2026-08-14) — Insights streaks + freezes + milestones (Project A, Stage 1)

First feature of the post-v1 roadmap (order: **A streaks → C prompt-optimization → B macOS/Linux**).
Design spec: `docs/superpowers/specs/2026-08-13-insights-streaks-recap-design.md`. Stage 1 only —
Stage 2 (yearly "Your Year" recap + local PNG share cards, recap prominent only Dec 1–Jan 31) is
designed in the spec but NOT built yet.

**What shipped (all local, no new data collected, no cloud):**
- **Streak engine — `src-tauri/src/streaks.rs`** (pure integer logic, 13 unit tests). Rules: a day
  counts at **≥25 words** (local day); **1 freeze per 10 consecutive counted days, cap 5**; a missed
  day auto-spends one freeze (one per missed day) else the streak resets; `longest_streak` survives
  resets. First launch **backfills current/longest from real history**; freezes start at 0 and accrue
  forward. `reconcile()` finalizes only whole days before today, so it is idempotent and safe to run
  on every read (today is a live bonus, never breaks the streak until it is over).
- **Persistence — migration `007_streaks.sql`** (singleton `streak_state` row: current, longest,
  freezes, earn_progress, last_reconciled_day ordinal, backfilled).
- **DB — `db.rs`**: `streak_day_data()` (per-local-day word sums via the same whitespace split as
  `stats()`, today's date from SQLite so day boundaries match), `load/save_streak_state()`.
- **Command — `get_streak_state`** (`commands.rs`, registered in `main.rs`, `mod streaks;`), reconciles
  on read and only writes when the finalized state changed. IPC: `getStreakState()` + `StreakInfo` in
  `src/lib/ipc.ts`.
- **UI:** `InsightsView.tsx` gets a **StreakCard** (current streak + flame, longest, 5 freeze pips,
  today's `words/25` progress) and a **Milestones** strip (7/30/100/365-day, 10k/100k/1M words, 10h/100h
  saved; earned chips lit, a plain "new" tag on newly-crossed ones via localStorage — no motion, per
  the instrument aesthetic). `Sidebar.tsx` status rail shows a glanceable flame + day count (cyan when
  today is safe, muted when at-risk), re-read on nav / when a dictation ends. Colour = state throughout.
- **Verified for real:** 61/61 cargo tests, `tsc` clean, full `npm run build` clean (produced the NSIS
  installer). Against the owner's ACTUAL db (271 dictations, 10 days): **current streak 10, longest 10,
  today counts (915 words)** — and because today makes 10 consecutive days, finalizing tonight earns
  freeze #1. Owner should reinstall to see it in-app (PROCESS RULE: one install).

**Crash fixed post-build (CRLF migration checksum — READ THIS, it can bite again):** the first rebuilt
installer crashed on EVERY launch — `migration 6 was previously applied but has been modified` — dying
inside `Database::new()` before the window shows (log stops right after "Logging to..."). Root cause was
NOT the streak code: `006_onboarding.sql` had drifted to **CRLF** in the working tree while every other
migration + the checksum stored in the owner's DB (from the original LF release) is **LF**. sqlx hashes
each migration's exact bytes, so the mismatched checksum made it refuse the DB. `core.autocrlf=true` and
there was **no `.gitattributes`**. Fix: reconverted `006` to LF (sha384 now matches the DB's stored v6
byte-for-byte) and added **`.gitattributes`** pinning `src-tauri/migrations/*.sql text eol=lf` so a
migration can never flip to CRLF again (that would silently brick every existing user on the next
rebuild). Verified by RUNNING the rebuilt release exe: log now reaches "Database initialized" + model
auto-load, and all 7 migrations show success=1 in `_sqlx_migrations` with the `streak_state` table
present. **Lesson: never let a migration's line endings change after release; the `.gitattributes` now
enforces it.** The owner must reinstall the freshly-rebuilt installer (elevated) to replace the broken
Program Files copy.

**Next:** Project C (prompt-optimization engine) — decided direction is an OPTIONAL, separately-
downloaded small/fast local instruct model (persona/context/task/format system prompt); app stays
4.6 MB by default, feature only works if the model is downloaded. Needs its own research + spec before
any code. Then Stage 2 of Insights, then Project B (macOS/Linux).

### Round 34 (2026-08-11/12) — v1.0.0 shipped + published; SEO, sponsors, PDF, landing page

The release-and-market session. All on `master` (merged from the feature branch, fast-forward).

- **v1.0.0 published to GitHub.** Merged to `master`, tagged `v1.0.0`, created the release (marked
  Latest) with the fixed `AuraScribe_1.0.0_x64-setup.exe` (8.6 MB, MSVC runtime bundled). The three
  older releases (`v0.4.1`, `v0.4.0`, `v0.3.0`) were relabeled **Pre-release** with a warning
  pointing to v1.0.0 (they could fail to launch on a clean PC).
- **Release-build footgun fixed.** `build.bat` used the base config (no onnxruntime DLLs) — now
  moonshine is a **default feature** and `build.bat` uses the moonshine config, so it can't produce
  a broken installer. The correct release build bundles sherpa-onnx + ONNX Runtime + the 3 MSVC
  runtime DLLs next to the exe.
- **Recommendation logic corrected (owner's fix, verified):** the accuracy-first rule would have
  elected the multilingual Parakeet (accuracy 5) as the English default; changed to **English-first,
  most-accurate, tie-broken by fastest** so it lands on AuraScribe English (Moonshine base). Locked
  with tests (48 pass).
- **README modernized + SEO.** Dropped stale Whisper claims (Whisper ships no models — the four
  sherpa-onnx engines do the work), corrected privacy/architecture/models/troubleshooting, added an
  honest **comparison vs Wispr Flow / Superwhisper / Windows Voice Typing / Dragon**, keyword
  positioning, and expanded acknowledgments. Repo **About** description + 20 discovery topics set via
  `gh repo edit` (incl. `wispr-flow-alternative`, `voice-dictation`, `offline-speech-recognition`).
- **Sponsors.** `.github/FUNDING.yml` → GitHub Sponsors (`JeswinJestin`) + Buy Me a Coffee
  (`jes.weee`); README Support section + badges.
- **Product/technical PDF** (for the owner's interviews): a 11-page `AuraScribe_Product_and_
  Technical_Overview.pdf` on the owner's **Desktop** (generator script in the session scratchpad).
  **Never pushed to GitHub** (owner's explicit request).
- **Sibling project: the marketing landing page** at **`../aurascribe-landing`** (Next.js 14 + GSAP +
  Lenis, its own deploy to Vercel). It has been rebuilt into an **editorial cream/dark-chamber design**
  (EB Garamond + Figtree, indigo accent, scroll-driven colour transitions, a language wheel, SEO pass,
  contact form). **See `../aurascribe-landing/docs/HANDOFF.md` and its CLAUDE.md — those are the source
  of truth for the site**; the earlier "awwwards frame-sequence" idea was abandoned. Not yet deployed.
- Still Windows-only; macOS/Linux remain the honest WSL2/VM + cloud-Mac plan, not yet implemented.

### Round 33 (2026-08-09) — fix "VCRUNTIME140_1.dll not found" on fresh Windows PCs

Friend installed `AuraScribe_1.0.0_x64-setup.exe` on a clean Windows machine; the app would not
start: *"code execution cannot proceed because VCRUNTIME140_1.dll was not found. Reinstalling the
program may fix this problem."* It is NOT a corrupt download — it is the missing **Microsoft Visual
C++ Redistributable** (x64, VS 2015–2022). The dev machine has it (it ships with the VS Build
Tools); a stock Windows install does not.

- **Root cause.** `aurascribe.exe` imports `MSVCP140.dll`; `onnxruntime.dll` imports
  `VCRUNTIME140.dll`, `VCRUNTIME140_1.dll`, `MSVCP140.dll`. All three live in the VC++ runtime, not
  in Windows itself. Verified with `dumpbin /DEPENDENTS` on the release exe and every bundled DLL.
- **Fix.** Ship the three runtime DLLs **app-locally** next to the exe (allowed under Microsoft's
  redistributable license — they are copied from the VS `VC\Redist\MSVC\...\x64\Microsoft.VC143.CRT`
  folder). Added `runtime/vcruntime140.dll`, `runtime/vcruntime140_1.dll`, `runtime/msvcp140.dll`
  to `bundle.resources` in **both** `tauri.conf.json` and `tauri.moonshine.conf.json`. Windows
  resolves them from the exe's own directory before System32, so a clean PC needs nothing installed.
- **Verified.** Rebuilt with `moonshine-build.bat`; extracted the new installer with 7-Zip — all
  three runtime DLLs sit beside `aurascribe.exe`. The unpacked exe launches cleanly (exit code 0,
  no `0xC0000135` loader error).
- **To ship:** give the friend the **new** `AuraScribe_1.0.0_x64-setup.exe`. The old installer (built
  before this fix) will keep failing on machines without the redistributable.

### Round 32 (2026-08-08) — DateField calendar could not select; calendar anchored per request

Owner reinstalled round 31 and reported: the calendar looks right but **nothing is selectable** —
clicking any day/chevron just closes it; and it should open **below the field**, not above.

- **Root cause of "no selection".** The popover's outside-click guard only checked the field
  wrapper (`rootRef`), but the panel is *portaled* to `document.body`, so it is not a descendant
  of the wrapper. Every `mousedown` on a day/chevron therefore counted as "outside" and closed
  the calendar before the `click` could commit — so no date could ever be picked. Fixed in
  `DateField` (`ui.tsx`): the guard now also treats clicks inside `panelRef` as inside.
  Identical latent bug fixed in the custom `Select` (list options were also unselectable the
  same way) — it now checks `listRef` too.
- **Anchor placement.** Removed the flip-up logic (`flipUp`) entirely; the calendar now opens
  pinned **below the field** (`top = rect.bottom + 4`) at the same 256 px width, nudging up
  **only** as far as needed if it would collide with the window's bottom edge — never swapping
  to sit above the card.
- Verified: `tsc --noEmit` clean, 48 tests pass, installer rebuilt
  (`AuraScribe_1.0.0_x64-setup.exe`, ~8.8 MB). **Owner must reinstall** and re-test: pick a
  From date, then a To date, month chevrons, and clicking a day actually commits DD/MM/YYYY.

### Round 31 (2026-08-08) — themed date picker replaces the broken native calendar

Owner reinstalled round 30 and reported the History **"Delete a date range"** card showed no
working calendar and misaligned M/D/Y segments (the WebView2 primitive `<input type="date">`
draws an unstyled, empty control in-app). Fixed by building a real themed calendar:

- **New `DateField` component (`ui.tsx`)** that draws its own popover calendar — closed it
  reads exactly like `.input` (with a calendar glyph), open it is a `--popover` panel in
  light/dark and a **frosted-glass** pane in Glass, matching the custom `Select` (portal into
  `document.body`, fixed-position, flips up when tight). Now shows **`DD/MM/YYYY`**, with month
  prev/next chevrons, weekday header, indigo selection, a ring on today, disabled days outside
  the From/To range, Escape/click-outside to close, and screen-reader labels.
- **`RangeDelete` (`WidgetRail.tsx`)** now uses `DateField` for From/To (grid-aligned, both
  `w-full`) instead of the native date input. Validation (`from <= to`) is unchanged — the
  values are still `YYYY-MM-DD`.
- **Glass highlights** for the calendar day cells: frosted white hover, indigo pick
  (`.date-cell` rules in `globals.css`), matching the dropdown/sidebar highlight language.
- Verified: `tsc --noEmit` clean, 48 tests pass, installer rebuilt
  (`--features moonshine --config src-tauri/tauri.moonshine.conf.json`,
  `AuraScribe_1.0.0_x64-setup.exe`, ~8.8 MB). **Owner must reinstall** and re-check the From/To
  calendar pickers in every appearance (Light/Dark/Glass) and confirm the DD/MM/YYYY alignment
  in the rail card.

### Round 30 (2026-08-08) — owner feedback round 2 on the v1.0.0 build

Owner inspected the round-29 build and flagged four things; all fixed and rebuilt:

- **Recommended badge sat on "AuraScribe European", not English.** The old rule was
  *accuracy-first over all models*, and the real catalogue gives `parakeet-v3-multilingual`
  accuracy 5 — so the badge landed on the multilingual Parakeet. `elect_recommended`
  (`engine.rs`) is now **English-first**: among models that keep up with speech it prefers
  non-multilingual (English) models, then most accurate then fastest — electing
  **`moonshine-base-en` (AuraScribe English)** and keeping the badge off the multilingual
  "European"/"Asian" models. Tests updated to the real catalogue values (parakeet accuracy 5,
  multilingual) plus a fallback test for when no English model keeps up.
- **Single-key hotkeys were accepted (a bare `C` would hijack dictation while typing).**
  `HotkeyCapture` (SettingsView) now **rejects any capture without a modifier** — a lone
  letter/number/space/F-key shows a hint and is ignored; you must press a modifier + a key
  (Ctrl/Alt/Shift + key). The default remains `Ctrl+Shift+Space`.
- **Heatmap top labels were unreadable.** Month labels were one-truncated-letter-per-cell
  ("J", "F", "M", …) that read as gibberish. Rewrote the label pass: each month now gets one
  **full short month name** ("Jan"…"Dec") spanning its own columns, exactly like GitHub's year
  graph, and the confusing day-letter column on the left was removed.
- **"Delete a date range" must live in the right-hand rail**, under the "Your data"/"Tip"
  cards, in red. Moved it out of the History tab entirely into the `WidgetRail` history card —
  a new `danger` card ("Delete a date range") with a red outline, red header, red border button
  and a two-step confirm. The rail bumps `HistoryView` via a `reloadToken` prop so the list and
  heatmap refresh after a range delete. History's own right-hand column is gone (full-width
  layout).
- **Dropdown option highlight now matches the sidebar.** Added `.select-option-active` (used by
  the custom `Select`) plus `.glass-bg .select-popover li:hover` rules so the hover/active row
  uses the same frosted-white hover and indigo active tone as the sidebar nav items, instead of
  the muddy warm-charcoal `bg-accent`.
- Verified: **48 tests pass** (was 47 — one new fallback test), `tsc --noEmit` clean, and the
  installer rebuilt with `--features moonshine --config src-tauri/tauri.moonshine.conf.json`
  (`AuraScribe_1.0.0_x64-setup.exe`, ~8.8 MB). **Owner must reinstall** (PROCESS RULE: one
  install) and re-check: Recommended badge on AuraScribe English, hotkey capture rejecting a
  bare key, the heatmap month labels, the red delete-range card in the right rail, and the
  dropdown hover tone in Glass.

### Round 29 (2026-08-08) — owner-verified UI fixes on the v1.0.0 build

Owner ran the v1.0.0 installer and flagged real defects; all fixed and rebuilt:

- **Model list order was wrong.** The user wants **AuraScribe English Mini first**, then
  **AuraScribe English (286 MB)** with the **Recommended** badge on it for English. The
  catalogue printed base-first. Fixed in `moonshine.rs`: `MOONSHINE_MODELS` now lists
  `moonshine-tiny-en` ("English Mini") first, `moonshine-base-en` ("English") second;
  the facade's `elect_recommended` (accuracy-first among real-time models) still pins the
  badge on **`moonshine-base-en`** (accuracy 4 vs Mini's 3). Tests lock it.
- **Custom `Select` popover (ui.tsx) was clipped and un-themeable.** It rendered as an
  absolutely-positioned child of the control, so the window's `overflow-y-auto` content
  column clipped it — it appeared *below* the card, half-hidden. Rewrote it to render through
  a **portal into `document.body`** with `position: fixed` coords computed from the button's
  `getBoundingClientRect()`, flipping **up** when there isn't enough room below. It now floats
  as a **glass-morphism pane above the card** in Glass (frosted blur + translucent navy via
  the new `.select-popover` / `.glass-bg .select-popover` rules in `globals.css`), and tracks
  `--popover` tokens in light/dark.
- **History layout.** The usage **heatmap now fills the full panel width** like GitHub's
  graph (`HEATMAP_WEEKS` = 53, a full year) with month labels up top, weekday hints on the
  left, per-day hover tooltips ("3 dictations on Thursday, 8 August 2026"), and the grid
  measured to exactly fill the container. **Delete-a-date-range moved out of the main column
  into a right-hand rail** of the History tab, per the owner's spec. The transcript day groups
  ("Today" / "Yesterday" / dated) render to its left.
- Version label in the Settings rail bumped v0.4.1 → **v1.0.0**.
- Verified: 47 tests pass, `tsc --noEmit` + `next build` clean, installer rebuilt with
  `--features moonshine` + the Moonshine bundle overlay (`AuraScribe_1.0.0_x64-setup.exe`,
  ~8.8 MB). **Owner must reinstall** (PROCESS RULE: one install) and re-check: model list
  order + badge, the open dropdown in every appearance, and the History heatmap/right rail.

### Round 28 (2026-08-08) — AuraScribe model branding; Whisper removed; contribution guide

Post-Malayalam polish (owner requests):

- **Removed Whisper `small`** (`asr.rs::MODELS` empty again) — "get rid of it, it's slow". The fast
  engines now cover what matters; Whisper engine stays as code fallback only.
- **AuraScribe-branded model names + full language lists** (`src/lib/models.ts` +
  `SettingsView`): each model shows an AuraScribe name (e.g. **AuraScribe European**,
  **AuraScribe Malayalam**, **AuraScribe Asian**, **AuraScribe English**), "Powered by <engine>"
  (credits Moonshine/Parakeet/Dolphin/AI4Bharat — also good license hygiene), and the **complete
  language list** so the user understands a model's coverage end-to-end. Removed the old raw-id +
  "multilingual" badge. `EUROPEAN_LANGS`/`ASIAN_LANGS` live in `models.ts`. (Dictate screen's small
  model readout still shows the raw id — minor, deferred.)
- **`docs/CONTRIBUTING-MALAYALAM.md`** — a complete, beginner-grade walkthrough for the owner to
  publish the packaged Malayalam model (HuggingFace upload via web UI + ready model card, answer
  #3199, optional PR). The upload files are the app-packaged `model.onnx` + `tokens.txt` in the
  owner's models folder (CC-BY-4.0, attribution included).
- Verified: 43 tests pass, `cargo check --features moonshine` clean, `next build` typechecks.

**Discussed, NOT built (owner said don't implement the "one model for everything" idea):** no single
free model does all of English+European+Asian+Malayalam fast; a true "auto across all regions" would
mean downloading several engines + a language-ID router (a heavy v2 feature). Each engine already
auto-detects within its own region. **iOS/Linux (owner's next ask):** Linux is a feasible Tauri port
(needs Linux text-injection via xdotool/wtype like Handy); **iOS is a redesign, not a port** — iOS
forbids system-wide text injection/global hotkeys, so the "dictate into any app" model can't work
as-is (would need a custom keyboard extension). sherpa-onnx itself runs on both.

### Round 27 (2026-08-07) — Malayalam WORKS: auto-package IndicConformer ONNX (verified load)

Solved the Round-26b crash properly. **Verified in the sandbox** with the sherpa-onnx Python API on
the exact `trysem` Malayalam model: appending the six `metadata_props` sherpa's own exporter sets
(`vocab_size`, `normalize_type=per_feature`, `subsampling_factor=8`,
`model_type=EncDecHybridRNNTCTCBPEModel`, `version`, `model_author`) makes `from_nemo_ctc` **load
cleanly (no `exit()`) and decode Malayalam** (silence → `അ`; UTF-8-confirmed).

- **`nemo_ctc.rs::append_sherpa_metadata`** writes those entries as raw protobuf bytes appended to
  `model.onnx` (metadata_props = field 14, repeated `StringStringEntryProto`; repeated fields merge
  regardless of position, so no 493 MB parse — verified onnxruntime reads them back). `ensure_packaged`
  runs it once (`.packaged` marker), from both download and load, so a **raw pre-existing download
  from the crashing build is auto-repaired on next load**.
- **Re-enabled `indicconformer-ml` / `-kn`** in the catalogue. `EngineKind::NemoCtc` path unchanged.
- Model I/O confirmed: `audio_signal[_,80,_]` + `length` → `logprobs[_,_,5633]` (5632 vocab + blank).
- Verified: `cargo check --features moonshine` clean; Python load+decode PASS.
- **✅ VERIFIED BY THE OWNER (real mic test):** dictated a full Malayalam paragraph, transcribed to
  clean, coherent Malayalam — including code-switched "Manglish" rendered sensibly. Owner reports
  it "far more better, accurate", satisfied with the speed. **Malayalam is DONE** — fast, local,
  accurate, no cloud. This closes the last language gap. Tooling: `scratchpad/package_and_test.py`.
  Only `ml` + `kn` are enabled; the `trysem` repo has all 12 Indian languages if more are wanted
  (though Dolphin already covers hi/ta/te/bn/gu/mr/pa/or/ur). Natural next step: repackage the
  metadata-added model, upload to HF, and answer #3199 — the owner's open-source contribution.

### Round 26b (2026-08-07) — CRASH FIX: raw IndicConformer ONNX aborts sherpa; catalogue cleared

Round 26 shipped a load that **crashed the app**. Log proof: each `Loading NeMo-CTC model
indicconformer-ml` line is immediately followed by a fresh `==== AuraScribe started ====` — the
process died inside `SherpaOnnxCreateOfflineRecognizer`. Root cause: `trysem`'s ONNX is **raw
AI4Bharat export with no sherpa-onnx metadata**, and sherpa-onnx calls **`exit()`** on such a model
rather than returning null — so the Rust null-check can't catch it. (Download + `tokens.txt`
generation worked; only the load aborts.)

Fix: **emptied `NEMO_MODELS`** so no nemo_ctc model can be selected → crash can't be triggered. The
engine code stays, ready for a *properly packaged* model. Lesson (re-)learned, the CLAUDE.md one:
**do not ship a sherpa model load without verifying it actually loads** — a bad one aborts the
process, it doesn't fail gracefully.

**The real Malayalam path from here:** the IndicConformer weights DO exist (trysem, CC-BY) — the
missing step is packaging them for sherpa-onnx (add metadata via `add-model-metadata.py`, generate
proper tokens) and **verifying the load with the sherpa-onnx Python API before shipping**. That
verified model can then be re-enabled in `NEMO_MODELS` (or dropped in via a future bring-your-own
nemo_ctc discovery). Dolphin remains the working fast option for Hindi/Tamil/Telugu/Bengali/etc.
(confirmed transcribing in the same log). Malayalam is still the one gap.

### Round 26 (2026-08-07) — NeMo-CTC engine: IndicConformer Malayalam/Kannada (the real path)

The owner's search turned up the breakthrough: **`trysem/indicconformer-120m-onnx`** (a copy of
`sulabhkatiyar/...`, **CC-BY-4.0**) publishes AI4Bharat IndicConformer for **all 12 Indian
languages as plain CTC ONNX** — one `model.onnx` (~493 MB) + `vocab.json` per language, including
**Malayalam (`ml`) and Kannada (`kn`)**. This **bypasses the blocked NeMo→sherpa export entirely**:
the weights already exist in ONNX, and the interface (`audio_signal [B,80,T]` + `length` → CTC
logits) is the standard NeMo Conformer-CTC that sherpa-onnx supports.

- **New `nemo_ctc.rs` engine** (`EngineKind::NemoCtc`), wired through the facade. sherpa-rs has no
  safe wrapper for the NeMo-CTC config, so it's built with **raw `sherpa-rs-sys` FFI** (added
  `sherpa-rs-sys` as an optional dep under the `moonshine` feature; recognizer lifecycle mirrors
  sherpa-rs's own `dolphin.rs`). Catalogue: `indicconformer-ml`, `indicconformer-kn` (downloadable).
- **`vocab.json` → `tokens.txt`** is generated on download (`write_tokens_from_vocab`): vocab
  tokens in order, blank appended at id = `len(vocab)` (IndicConformer's CTC blank convention).
- Frontend: `ipc.ts` engine union adds `nemoctc`; `SettingsView` shows the specific language per
  model ("Malayalam only …") and treats it as no-language-selection.
- **Verified: compiles (`cargo check --features moonshine` clean), 43 tests pass, `next build`
  typechecks.** NOT verified end-to-end — needs the owner's 493 MB download + a Malayalam mic test.
  **Two known risks, both visible in `aurascribe.log`:** (1) sherpa may reject the ONNX at load if
  it lacks sherpa metadata → the load logs "could not create recognizer"; (2) if it loads but the
  blank/token mapping is off, output will be garbled → we adjust `tokens.txt` generation. Either is
  a tight iterate loop now that the weights exist. If it works, the owner can repackage it as a
  proper sherpa-onnx model and contribute it to #3199 — the ideal ending.

### Round 25b (2026-08-07) — Malayalam via Whisper `small`; per-model language coverage in the UI

Owner: "I want Malayalam, completely, from our side" + "the UI doesn't say which languages each
model covers." Both addressed:

- **Malayalam works now (via Whisper).** Re-added Whisper **`small`** (multilingual, 466 MB) to
  `asr.rs::MODELS` — it covers all 99 Whisper languages, including **Malayalam and Kannada** which
  Dolphin/Parakeet/Moonshine all miss. It is slower (~1.5× CPU, so the model list warns), and it's
  the honest bridge until a fast IndicConformer export exists. For a multilingual Whisper model the
  Language selector stays active, so the user picks `ml`. Download URL verified live (487 MB).
  Recommendation is unaffected (still speed-first → `moonshine-base-en`); Whisper `small` carries a
  "slower than real time" warning by the existing rule.
- **Per-model language coverage in Settings.** `SettingsView` now shows a plain-language line under
  each model (`modelLanguages()`): Moonshine = English; Dolphin = Hindi/Tamil/Telugu/... *not*
  Malayalam/Kannada; Parakeet = 25 European; Whisper `small` = all 99 incl. Malayalam. Directly
  fixes "the user can't tell which model does which language."
- Verified: 43 tests pass, `cargo check --features moonshine` clean, `next build` typechecks. The
  owner confirmed the #3199 post is live. Dolphin download URLs verified reachable (a real Dolphin
  transcript is still an owner mic test). Fast Malayalam (IndicConformer) remains the tracked goal.

### Round 25 (2026-08-07) — Dolphin engine: fast local dictation in ~40 Asian languages

Reading sherpa-onnx discussion #3199 (where the owner was about to post) surfaced a ready-made
answer for Indian languages that skips the whole IndicConformer export grind: **Dolphin**
(DataoceanAI/Tsinghua), a multilingual **CTC** model already published in sherpa-onnx format and
exposed by `sherpa_rs::dolphin`.

- **New `dolphin.rs` engine** (`EngineKind::Dolphin`), wired through the facade exactly like
  Moonshine/Parakeet. Downloadable model `dolphin-base-multilang` = a single `model.int8.onnx`
  (~104 MB) + `tokens.txt` from `csukuangfj/sherpa-onnx-dolphin-base-ctc-multi-lang-int8-2025-04-02`.
  Auto-detects language (returns `.lang`). Covers **Hindi, Tamil, Telugu, Bengali, Urdu, Marathi,
  Gujarati, Punjabi, Odia** + more — ~40 Asian languages, on CPU, light (~105 MB).
- **Honest gap it does NOT close:** **Malayalam and Kannada** are absent from Dolphin
  (`DataoceanAI/Dolphin/languages.md`). Those two still need IndicConformer — the owner's upstream
  post (`docs/CONTRIB-indicconformer-sherpa-onnx.md`) targets exactly that gap.
- Frontend: `ipc.ts` engine union adds `dolphin`; `SettingsView` treats Dolphin as auto-detect and
  shows its real language list (Hindi/Tamil/... not the European one).
- Verified: `cargo check --features moonshine` clean, 43 default tests pass, `next build` typechecks.
  A real Dolphin voice transcript is an owner step (needs the download + a mic).

### Round 24 (2026-08-07) — click-to-stop focus bug; overlay jitter; tiny re-added; Colab fixes

Owner testing found real issues:

- **Click-to-stop pasted nothing (hotkey-stop worked).** Root cause: clicking the overlay moved
  foreground focus, and injection targets the focused window, so the paste went to the overlay
  instead of the app being dictated into. Fixed properly: `start_recording` now captures the
  foreground window (`system::capture_foreground_window`, stored in `AppState::target_window`),
  and the injection task calls `system::focus_window` to restore it right before pasting. No-op on
  the hotkey path (focus never moved), so no regression. `WS_EX_NOACTIVATE` stays as a first line
  of defence; this is the reliable backstop.
- **Overlay hover jitter.** The pill resized when the label changed ("Listening…" → "Stop"),
  shifting it under the cursor. Fixed with a fixed-width pill + fixed-width label box in
  `overlay/page.tsx` — content changes, geometry doesn't.
- **Re-added `moonshine-tiny-en`** as the genuinely-light option (110 MB) per owner request; the
  Whisper `tiny.en` stays removed. Recommendation is still speed-first → `moonshine-base-en`.
- **Colab notebook fixed** (`scripts/export_indicconformer_colab.ipynb`): the export cell used a
  non-existent `export-onnx.py`; corrected to the real **`export-onnx-transducer-non-streaming.py`**,
  dropped the redundant quantise cell, and added a step-by-step "download the zip / unzip into
  %LOCALAPPDATA%\AuraScribe\models" section.

  **Owner ran it (Round 24b) → two more fixes:** (1) a mangled `\n` escape in cell 1 broke that
  cell's `print`, so `LANG`/`OUT_DIR` were never defined and *every* later cell `NameError`'d —
  regenerated ASCII-only, no escape sequences. (2) The real blocker: the sherpa-onnx script loads
  via `nemo_asr.models.ASRModel.from_pretrained(model_name=...)`, which treats the arg as a HF repo
  id and rejects a local path (`HFValidationError: ... './model.nemo'`). The notebook now **patches
  that line** to `restore_from(restore_path=...)` when the arg ends in `.nemo`, so a local
  checkpoint loads.

  **Owner ran again (Round 24c):** the loader patch worked, but `restore_from` then hit
  `KeyError: 'dir'` in `_setup_monolingual_tokenizer` — a **known** AI4Bharat issue (confirmed via
  HF "Can't load model" discussions): their checkpoints load only with **their NeMo fork**
  (`git clone AI4Bharat/NeMo && git checkout nemo-v2 && bash reinstall.sh`), not vanilla NeMo.
  Notebook cell 2 updated to install the fork; loader patch switched to the concrete
  `EncDecHybridRNNTCTCBPEModel`. **This is the genuine frontier** — the fork install is heavy and
  the sherpa export may still need fixes; nobody has published a sherpa-onnx IndicConformer yet.
  **Decision (owner): pause the Colab grind and file the blocker upstream as the contribution.**
  Wrote `docs/CONTRIB-indicconformer-sherpa-onnx.md` — a ready-to-post write-up (partial recipe +
  the `KeyError: 'dir'` blocker + focused questions) for sherpa-onnx discussion #3199 and the
  AI4Bharat repos. The app side is complete and proven; IndicConformer/Malayalam is now tracked,
  waiting on either a community answer or AI4Bharat publishing sherpa-onnx-ready ONNX. The Colab
  notebook (with the fork route) stays in `scripts/` for whenever the export path is unblocked.

### Round 23 (2026-08-07) — removed tiny models; speed-first recommendation; IndicConformer Colab

Diagnosed the "tiny models not working" report using the new log: **all four models actually
produced text** (`tiny.en` 37 chars, `moonshine-tiny-en` 53, `moonshine-base-en` 89, `parakeet`
50–98/chunk at ~300 ms). So the tiny models weren't broken — just the least accurate, which felt
like "not working" next to base/Parakeet. Owner chose to **remove them**.

- **Removed `tiny.en` and `moonshine-tiny-en`.** The Whisper catalogue (`asr.rs::MODELS`) is now
  empty (the engine stays as a fallback); the Moonshine catalogue is just `moonshine-base-en`.
  Shipped catalogue = moonshine-base-en (English) + parakeet-v3 (European) + bring-your-own
  transducer bundles. Default model + `page.tsx` unchanged (`moonshine-base-en`). Empty-catalogue
  edge cases handled: `asr.rs` recommendation tests made empty-safe; `Settings::default` no longer
  references `tiny.en`.
- **Recommendation is now speed-first** (`engine.rs`): among models that keep up, pick the
  *fastest* (tie-break accuracy) → `moonshine-base-en` (~0.15×) rather than the heavier
  `parakeet-v3` (~0.5×). Matches the product's speed-first priority and the owner's.
- **Proven: the transducer engine works end-to-end** (Parakeet transcribed on the owner's machine
  at ~300 ms/chunk — in the log). This de-risks Indic: IndicConformer is the same engine.
- **IndicConformer Colab notebook** (`scripts/export_indicconformer_colab.ipynb`, valid JSON,
  generated + validated): downloads the **public** per-language `.nemo`
  (`objectstore.e2enetworks.net/indicconformer/models/indicconformer_stt_<lang>_hybrid_rnnt_large.nemo`
  — no HF gate), runs sherpa-onnx's hybrid NeMo→onnx exporter, packages encoder/decoder/joiner +
  tokens for drop-in. **Best-effort, untested** (can't run NeMo in the sandbox; AI4Bharat needs a
  NeMo fork; the hybrid export isn't a solved community path) — honest caveats are in the notebook
  and `docs/INDIC-CONFORMER.md`. Once a bundle is produced it drops into the models folder and is
  auto-discovered by the transducer engine (Round 21).

### Round 22 (2026-08-07) — observability: file logging + transcription diagnostics

The owner reinstalled v0.4.1, downloaded **parakeet-v3-multilingual** (all 4 files present, verified
on disk), and reported **no transcription** and that **"processing" wasn't visible**. Diagnosis was
impossible because **logs went only to stdout** — and a release build has no console
(`windows_subsystem = "windows"`), so `aurascribe.log` never existed. Fixes this round:

- **Persistent file logging** (`main.rs`, no new dependency): a custom `MakeWriter` tees `tracing`
  to `%LOCALAPPDATA%\AuraScribe\aurascribe.log` (truncated when >5 MB, session header on start),
  in addition to stdout. This is what makes "why isn't the model transcribing?" answerable — the
  file is what the owner can read/share. `get_log_file_path` already pointed here.
- **Transcription diagnostics**: `parakeet.rs`/`moonshine.rs` now log each chunk's sample count,
  output length, and time; the transducer logs model-load start/finish and a loud WARN when it
  returns empty text. So the log now says whether the model loaded, how long inference took, and
  whether it produced anything.
- **Processing indicator is NOT broken.** Verified by previewing `/overlay` with a forced
  `is_processing` state: it renders "Processing…" with the spinner. `DictateView` also shows
  Processing. The likely perception issue: with live chunking on the fast engines, most work
  happens *during* recording, so the post-stop "Processing" phase is brief — and if Parakeet was
  fed **Malayalam (which it does not support — it's 25 European languages)** it would return
  empty, flashing straight to "No speech detected." The new log will confirm which case it is.

**Owner step:** reinstall this build, dictate once (in English to test Parakeet, since it can't do
Malayalam), then read `%LOCALAPPDATA%\AuraScribe\aurascribe.log` — it will show the model load and
the transcribe result. Malayalam still needs the IndicConformer bundle (Round 21 / INDIC-CONFORMER.md).

**Follow-up (same round): engine-aware Language control.** The Settings "Audio and language"
selector was misleading — Parakeet auto-detects and the backend *ignores* the manual language
choice for it, yet the UI still offered a dropdown (incl. Malayalam, which Parakeet can't do).
`SettingsView` now derives `langMode` from the loaded model's engine: **auto** (Parakeet / custom
transducer — shows "Detected automatically" with the 25 languages as a tooltip), **english**
(Moonshine / tiny.en — shows "English"), or **manual** (a multilingual Whisper model — keeps the
dropdown). Backend behaviour was already correct (Parakeet's `transcribe` ignores the language
hint); this just makes the UI honest about it.

### Round 21 (2026-08-07) — overlay click-to-stop; fast multilingual (Parakeet + bring-your-own)

Two features, all verified by `cargo test` (45 pass) + `cargo check` (default and `--features
moonshine`) + `next build`/typecheck. Runtime click behaviour and any *voice* transcript remain
owner steps (need the release app + a mic).

1. **Overlay click-to-stop.** Clicking the "Listening…" pill stops dictation (previously only the
   hotkey could). The subtlety that makes this safe: on Windows a click would normally make the
   overlay the foreground window, and since injection pastes into whatever is focused, the
   transcript would land *in the overlay*. Fixed by marking the overlay `WS_EX_NOACTIVATE`
   (`overlay.rs::make_non_activating`) so it receives the click without ever stealing focus. The
   overlay page (`src/app/overlay/page.tsx`) shows a stop affordance on hover and calls
   `stop_recording`.

2. **Fast multilingual — the transducer engine (`parakeet.rs`).** Added on the sherpa-onnx engine
   we already link. Two things it serves:
   - **Parakeet-TDT-0.6b-v3** (built-in, downloadable from `csukuangfj/sherpa-onnx-nemo-parakeet-
     tdt-0.6b-v3-int8`): 25 European languages, auto language detection, ≥ Whisper large-v3
     accuracy, ~0.5× CPU. Loaded via sherpa-rs's `transducer::TransducerRecognizer`.
   - **Bring-your-own transducer bundles:** `parakeet.rs::custom_models` auto-discovers any
     sherpa-onnx transducer bundle (encoder/decoder/joiner + tokens.txt, int8 or full) dropped into
     the models dir, and lists it as a selectable multilingual model. `engine_of` became an
     instance method so the facade can route these disk-discovered ids to the transducer engine.
     Detection is unit-tested (and proven not to mis-detect a Moonshine bundle, which has no joiner).

   **This is the answer to Hindi/Malayalam** without a cloud call or a heavyweight Python server.
   The user researched Soniox/Speechyou (cloud — rejected, they violate the local-first
   non-negotiable) and VEXYL-STT (local but a ~3 GB Python/PyTorch server — too heavy to embed).
   Decision (owner, this round): run AI4Bharat **IndicConformer** natively in our engine instead.
   The model side is a one-time NeMo→sherpa-onnx export documented in **`docs/INDIC-CONFORMER.md`**;
   once exported and dropped in the models folder, it's auto-discovered and works. **Not yet
   verified end-to-end** — the export needs a Python/NeMo env + the gated model + a real-audio
   benchmark, which the sandbox can't do. Speed ceiling is honest: faster-than-real-time on a good
   CPU, not Moonshine-instant (no free model is, for these languages).

   SenseVoice (CJK) is reachable the same way via `sherpa_rs::sense_voice` if wanted later; it does
   not cover Malayalam so it was not added.

### Round 20 (2026-08-07) — v0.4.1: Moonshine-first, Words/Snippets wired, onboarding, Glass default

Six changes this round, all verified by `cargo test` / `cargo check` (default **and**
`--features moonshine`), a clean `next build` + typecheck, and a browser preview of the new UI.
A real Moonshine *voice* transcript and the release install remain owner steps (Moonshine only
runs in a release build; installing needs the UAC prompt).

1. **Model catalogue trimmed; Moonshine is the default.** Removed Whisper `base.en` and `base`
   (multilingual) from `asr.rs::MODELS` — `moonshine-tiny-en` is faster *and* more accurate on
   English, so a Whisper `base` model was strictly worse. Kept `tiny.en` as the smallest
   fallback. The **Recommended** badge is now computed in `engine.rs::list_available_models`
   **across both engines** (was per-engine, which would show two badges); it picks
   `moonshine-base-en`. Default `whisper_model` is now `moonshine-base-en` (feature-gated: a
   Whisper-only build falls back to `tiny.en`). Multilingual is intentionally deferred to the
   next SenseVoice/Parakeet engine rather than kept on slow Whisper `base`.

2. **Words + Snippets actually apply now (was a stored-but-dead feature).** `stop_recording`
   previously did transcribe → `cleanup::clean` → inject, with **no** dictionary/snippet step —
   the Words and Snippets screens saved entries that never touched dictation. New module
   `expand.rs` applies the personal dictionary (whole-word, optional case-sensitive) then snippet
   expansions (whole-phrase, case-insensitive, longest-trigger-first, inserted verbatim), loaded
   from the DB once per dictation and run after cleanup, before injection. Runs even when cleanup
   is off. 8 unit tests. This is the classic "looks done, does nothing" trap the docs warn about.

3. **First-run onboarding.** New `Onboarding.tsx` — a 5-step walkthrough (welcome · pick a model ·
   the hotkey · Cleanup/Words/Snippets · appearance) shown over the app on a fresh install, with
   Skip / Back / Next and a final "Start dictating". Gated on a new `onboarded` setting.

4. **Glass is the default appearance.** Fresh installs open in Glass; returning users keep their
   theme. **How first-run is detected:** `Database::new` captures `is_fresh = !db_path.exists()`
   *before* creating the file; on a fresh DB it runs `UPDATE settings SET theme='glass',
   onboarded=0`. Migration `006_onboarding.sql` adds `onboarded` with **DEFAULT 1** so existing
   installs are backfilled to "already onboarded" and never nagged or re-themed. (SQL alone can't
   tell a fresh DB from an old one — every migration runs at first launch — hence the Rust check.)

5. **Cleanup verified.** All 13 `cleanup` tests pass; filler removal works and stays behind its
   toggle. No change needed beyond confirming it.

6. **Version + docs.** Bumped 0.4.0 → **0.4.1** across `package.json` / `Cargo.toml` /
   `tauri.conf.json`, fixed the hardcoded "v1.0" in `WidgetRail.tsx`, added
   `docs/RELEASE-NOTES-v0.4.1.md`, and refreshed the README model table + first-run steps and the
   EXPLAINER pipeline/model sections. (Rationale for the bump is in the at-a-glance list above.)

**New wire fields:** `Settings.onboarded` (Rust `commands.rs` + `db.rs` `SettingsRow` +
`src/lib/ipc.ts`). The `settings_round_trip` wire-format test now asserts it.

### Round 19 (2026-08-06) — ROOT CAUSE of the recurring "old UI" (process fix)

The owner repeatedly saw the OLD UI after changes. **It was never a UI code bug.** Root cause:
an old copy installed at `C:\Program Files\AuraScribe` is what Windows launches when the owner
opens AuraScribe normally (shortcut/taskbar/Start). Fresh builds were being launched *directly*
from `target\debug` / `target\release` — a different exe — so the owner's shortcut kept opening
the stale installed copy. The single-instance guard (`dev.aurascribe.app`) made whichever copy
launched first win, compounding the confusion.

**Permanent fix applied:** installed v0.4.0 elevated (`Start-Process setup.exe -ArgumentList /S
-Verb RunAs`, owner accepts one UAC prompt), which OVERWRITES `C:\Program Files\AuraScribe` with
the new build + bundled DLLs. Fixed the stale HKCU `Run\AuraScribe` autostart value (it pointed
at `target\release`) to the installed exe. Verified: the INSTALLED Program Files app runs the new
UI with `moonshine-base-en` Active, no crash — end-to-end proof the bundled installer works.

**PROCESS RULE (do not repeat the mistake): to show the owner a change, rebuild the installer
and reinstall (elevated, replacing Program Files) — never launch a loose `target\*` build. There
must be exactly ONE AuraScribe installed.**

### Round 18 (2026-08-06) — v0.4.0 release: Moonshine bundled into the installer

Cut release **v0.4.0** (follows v0.3.0; version files aligned from an inconsistent 1.0.0 to
0.4.0 across Cargo.toml, package.json, tauri.conf.json). The Moonshine engine now ships in the
installer: a Moonshine-only config overlay (`src-tauri/tauri.moonshine.conf.json`) declares the
sherpa-onnx + ONNX Runtime DLLs as bundle resources, wired into `moonshine-build.bat` via
`--config` so the default Whisper installer is unaffected. Build with `moonshine-build.bat`.

Verified: the build produces `AuraScribe_0.4.0_x64-setup.exe` (~8.7 MB, up from the 4.6 MB
Whisper-only build because it bundles the ONNX Runtime), and the generated NSIS script
(`target/release/nsis/x64/installer.nsi`) installs `onnxruntime.dll`,
`onnxruntime_providers_shared.dll`, `sherpa-onnx-c-api.dll`, `sherpa-onnx-cxx-api.dll` to
`$INSTDIR` beside the exe — where the loader finds them. Release notes:
`docs/RELEASE-NOTES-v0.4.0.md`. Tag `v0.4.0` created locally. **Publishing (git push + GitHub
release) is done by the owner — the sandbox blocks network git here.** (The installed-app run
was verified in Round 19; a real voice transcript is still an owner step.)

### Round 17 (2026-08-06) — Moonshine RUNS on Windows (release); UI highlight fixes

**Moonshine works on Windows in a release build — verified by running.** The Round-14
`0x80000003` abort is a `_CrtIsValidHeapPointer` **debug-only** heap assertion caused by
sherpa-onnx-c-api.dll's STATIC CRT (/MT) vs the app's DYNAMIC CRT (/MD). Root cause confirmed
by dumpbin (sherpa dll has no VCRUNTIME140/MSVCP140 dep; onnxruntime.dll does). A `/NODEFAULTLIB`
link hack fixed debug but broke the release link (mainCRTStartup) — reverted. The key insight:
**release builds don't run that debug-heap check.** Verified end-to-end: `tauri build
--features moonshine` (release) launches, survives 60s idle, downloads + LOADS `moonshine-tiny-en`
(onnxruntime inits, model goes Active) with no crash. So: **build/run Moonshine in RELEASE**
(`moonshine-build.bat`), not the debug dev server (which still trips the harmless assertion).

**NOT yet verified:** a real Moonshine transcript (needs a human mic test) and the on-CPU
speed number. **Remaining to ship:** bundle `onnxruntime.dll`, `onnxruntime_providers_shared.dll`,
`sherpa-onnx-c-api.dll` (in `target/release`) into the NSIS installer via `tauri.conf.json`
(resources/externalBin) so a distributed installer finds them; the built `.exe` beside those
DLLs already works locally.

**UI:** toggles switched to an indigo accent (were invisible/black); native `<select>` popups
themed (were OS-black); active nav + Tap/Hold selection use an indigo glass frost (were muddy
brown `bg-accent`). Heavy Whisper models (`small`, `large-v3-turbo`) were added then removed —
too slow on CPU; rule saved: models must be light + fast + accurate (Moonshine is the path).

**Process:** run only ONE app instance (single-instance guard). The old installed copy at
`C:\Program Files\AuraScribe` is an out-of-date "first version" UI that surfaces if a build
isn't running — owner is uninstalling it via Windows Settings → Apps.

### Round 16 (2026-08-06) — Reverted heavy models; toggle + select theming fixed

- **Reverted the Round-15 heavy models.** `small-q5_1` / `large-v3-turbo-q5_0` were far too
  slow on CPU (the app even warned ~1 min for 30 s of speech). Removed. **Standing rule now
  recorded in memory (`models-must-be-light-fast-accurate`): every model must be light + low
  latency + accurate at once. Do not offer bigger Whisper models as an "upgrade." The path to
  better accuracy is a fast engine (Moonshine), not a heavier model.**
- **UI fixes (verified by screenshotting the running app).** The `Toggle` used `bg-foreground`
  for the checked track — light in dark/glass (invisible white-on-white) and solid black in
  light mode. Now indigo when on, subtle neutral when off: visible in every appearance. Native
  `<select>` option popups defaulted to OS black; now themed to the popover tokens, navy in
  glass. Verified: toggle renders indigo, model list shows only the light models.
- Verification method worth reusing: `tauri build --debug --no-bundle` for a fast standalone
  exe, then a PrintWindow (PW_RENDERFULLCONTENT=2) capture of the app window to see the real
  render. Only ONE app instance may run (single-instance guard) — stop others first.

### Round 15 (2026-08-06) — Multilingual Whisper models added; version-confusion cleared

Added `small-q5_1` (190 MB) and `large-v3-turbo-q5_0` (574 MB) to the Whisper catalogue —
both multilingual, both running through the existing whisper.cpp engine (no new native code,
no crash). They are the pragmatic "next version" accuracy/multilingual upgrade that works on
Windows now; the Moonshine speed engine remains blocked on the Round-14 CRT fix. On a CPU
these bigger models are more accurate but slower; the model list's per-clip wait/warning makes
the trade explicit. `cpu_cost` values are estimates pending a real benchmark.

**Process note / a scare worth recording.** While iterating, the running app was swapped
between builds (I stopped the running `target/release` exe to test the Moonshine dev build,
which crashed). With those gone, a **stale installed copy at `C:\Program Files\AuraScribe`**
surfaced — an older "first version" UI — and the owner reasonably thought the interface had
been reverted. Nothing was lost (git clean, all UI source intact); it was the old install
plus the app's single-instance guard colliding across multiple builds. **Fix going forward:
keep ONE app.** The owner should uninstall the Program Files copy (Settings → Apps); dev/test
should not run while another build is running. Also: the dark-glass only appears in
Settings → Appearance → **Glass** (it is an appearance mode, not the default), and a built exe
only reflects source as of its build time — the confusion started because the running exe
pre-dated the glass commit by an hour.

The app currently in front of the owner is a **debug bundle** (`tauri build --debug`,
`target/debug/aurascribe.exe`) — functional but slower than a release build; use `build.bat`
for a real release/benchmark.

### Round 14 (2026-08-06) — Moonshine engine built (feature-gated); dark-glass; history cleaned

Three things this round: the Moonshine engine from Round 13's plan is now actually built,
the Glass appearance was reworked for the owner's dark backdrop image, and the git history
was cleaned of the Claude co-author trailer.

**Moonshine engine — built and integrated, behind the `moonshine` Cargo feature.** Whisper
stays the v1 default engine, untouched; Moonshine is the new, faster, lower-latency option
layered on top via `sherpa-rs 0.6.8` (ONNX Runtime via sherpa-onnx). Landed as small commits,
each `cargo check`-verified:

1. `EngineKind {Whisper, Moonshine, Parakeet}` tagged onto every model + `ModelInfo`, mirrored
   in `src/lib/ipc.ts`. Additive; behaviour unchanged.
2. `sherpa-rs` optional dep + `moonshine` feature + feature-gated `moonshine.rs` (`MoonshineASR`).
   `download-binaries` fetches a prebuilt, cached sherpa-onnx + onnxruntime — no CMake fight.
3. Moonshine catalogue (`moonshine-tiny-en`, `moonshine-base-en`, int8 ONNX) + a downloader
   that pulls the five model files flat from HuggingFace (`csukuangfj/sherpa-onnx-moonshine-*`),
   no archive/unpack, reusing the existing reqwest streaming path.
4. `engine::Asr` facade — one type over both engines, routing list/download/load/transcribe/
   delete by `EngineKind`. `AppState.asr` is now `Arc<Asr>`. Compiles both with and without
   the feature, warning-clean.

Plus `moonshine-dev.bat` / `moonshine-build.bat` (mirror dev/build with `--features moonshine`).

**What is verified:** the code compiles in both configurations (`cargo check` default and
`--features moonshine`, both clean). The sherpa-onnx prebuilt libs download and link.

**RUNTIME FINDING (2026-08-06, found by running `moonshine-dev.bat`): the Moonshine build
crashes on startup — NOT usable yet.** The debug build compiled and linked
(`Finished ... 3m50s`), the app launched and served the UI (`GET / 200`), then aborted with
`exit code: 0x80000003` (STATUS_BREAKPOINT) and **no Rust panic** — i.e. a native abort. The
link step carried `LINK : warning LNK4098: defaultlib 'msvcrt' conflicts with use of other
libs`, which appears only with the `moonshine` feature. Diagnosis: a **CRT mismatch** between
the prebuilt sherpa-onnx / ONNX Runtime and whisper.cpp + Rust; the abort fires when the
startup auto-load of the Whisper model allocates across the mismatched CRT boundary (the
debug heap trips `__debugbreak`). This is a Windows native-linking issue, not an engine-code
bug — the Rust integration is correct and compiles.

**Two Windows-integration tasks remain before Moonshine runs/ships (next focused work):**
1. **Unify the CRT.** Determine which CRT the sherpa-onnx prebuilt uses (dumpbin on the libs
   in `~/.cargo`/the sherpa-rs-sys OUT_DIR, or sherpa-rs Windows docs) and match everything to
   it — either force whisper.cpp's CMake to that runtime (`CMAKE_MSVC_RUNTIME_LIBRARY` via a
   toolchain file) and/or set Rust `crt-static` accordingly. Verify the LNK4098 warning is
   gone AND the app runs without aborting. Do not guess the direction — inspect the prebuilt.
2. **Bundle `onnxruntime.dll`** (and any sherpa dll) into the Tauri bundle so the installed
   release can find it at runtime (`tauri.conf.json` resources/externalBin). In dev the build
   script drops the dll in `target/debug`, so dev "finds" it; the NSIS installer will not
   include it without config.

**Still NOT verified:** no real Moonshine transcript or benchmark — blocked by the crash
above. Once it runs, benchmark on an idle CPU and replace the `cpu_cost`/accuracy placeholders
in `moonshine.rs`.

**The open decision — installer size vs. shipping Moonshine.** `sherpa-onnx` links the ONNX
Runtime into the binary at build time, adding well over 10 MB. Enabling `moonshine` in the
default feature therefore breaks the ~4.6 MB "stay lightweight" non-negotiable. So it was
**deliberately left opt-in. Owner's decision (2026-08-06): keep it opt-in for now** — try it
via `moonshine-dev.bat` and confirm a real transcript + benchmark first, then revisit shipping.
Do not flip `moonshine` into `default` until that revisit. Later options remain: (a) ship
Moonshine by default with a larger installer; (b) ship two installers (lite vs. full).

**Still not done (deferred, not forgotten):**
- Silero VAD recovery (sherpa ships it) for auto-trim / auto-stop — Round 13 step 4.
- Parakeet + DirectML multilingual/GPU tier — Round 13's follow-on.
- A "New · Moonshine" badge in the Settings model list (the `engine` field is already on
  `ModelInfo`; the UI just doesn't surface it yet).
- `should_chunk` returns true for Moonshine via the facade, but Moonshine `cpu_cost` is an
  estimate until benchmarked.

**Dark-glass appearance.** The supplied `public/glass-bg.jpg` is a dark navy image; the old
Glass used dark text on a frosted-white veil, which assumed a bright backdrop and was
unreadable over it. Reworked the `.glass-bg` scope in `globals.css` to macOS-style dark
vibrancy: glass now rides on the dark token set (light text), the shell is a smoked-glass
veil, cards are darker frosted panes, with a gentle top-down darkening for contrast.
`page.tsx` adds the `dark` class in Glass mode. Previewed against the real image.

**Git history cleaned.** The owner did not want Claude listed as a GitHub contributor. All
25 commits + the `v0.3.0` tag were rewritten to drop the `Co-Authored-By: Claude` trailer;
the code tree is byte-identical to the pre-rewrite backup (`backup-pre-coauthor-rewrite`,
local). **The force-push was blocked by the sandbox — the owner must run
`git push --force origin master v0.3.0` themselves.** Going forward, commits in this repo
omit the trailer (recorded in the memory file `no-claude-coauthor-trailer`).

### Round 13 (2026-08-06) — Glass appearance corrected; the speed-engine plan (READ BEFORE NEXT BUILD)

**This round is mostly a plan.** The owner is continuing in a new chat to build the speed
engine. The next section is the brief for that work.

**Glass appearance, corrected.** It was wrong before — a shrunken box on a glow. Now it is
**full size like every other mode**; what changes is the *material*: a bluish backdrop fills
the whole window, the shell is a frosted veil, and every card is frosted glass (dark text
stays readable because the frost lightens the blue). Implemented entirely in the `.glass-bg`
scope of `globals.css`; the shell is always full-bleed in `page.tsx`. Selectable at
Settings → Appearance → **Glass** (4th option).

**`public/` folder created.** It did not exist (that is why the owner couldn't find it). Drop
a wide, calm, bluish image at `public/glass-bg.jpg` and it becomes the Glass backdrop
automatically (referenced as `/glass-bg.jpg`; CSS falls back to a blue gradient until then).
CSP already allows `img-src 'self'`, so a local image is fine. See `public/README.md`.

#### The speed engine — research answers + implementation brief

The owner's three questions, answered:

**1. Is Moonshine public or someone's private thing?**
Fully open source, **MIT license**, built by Useful Sensors (now "Moonshine AI"), on GitHub +
HuggingFace. Anyone can use the models and code freely. Handy uses this exact public model —
nothing stops us doing the same.

**2. Is anything faster than Moonshine for us?**
For **our exact case — Windows CPU, short English dictation — Moonshine is the fastest
practical option.** It is purpose-built for CPU/edge, its compute scales with clip length
(perfect for dictation, and it *helps* our chunking), ~5× faster than Whisper, WER better than
`tiny.en`/`base.en`. **Parakeet** posts huge throughput numbers (100–2000× RTFx) but those are
on **GPU / Apple Neural Engine**, not CPU; it is 600M params and heavier. Parakeet's real win
is *multilingual* + accelerator throughput. **SenseVoice Small** is a fast multilingual
alternative. Conclusion: **Moonshine for English speed; Parakeet/SenseVoice for multilingual.**

**3. If we use the same public model as competitors, how do we stand out? Should we build our own?**
Be clear-eyed here: **the models are commodities.** Whisper, Moonshine, Parakeet are all open,
and *every* competitor (Handy, VoiceInk, Spokenly, open-wispr) uses these same public models —
**none of them trained their own.** Training a competitive ASR model costs millions in
compute + data and would violate the free/lightweight promise; it is the one move that would
sink this project. **Differentiation is the product layer, not the model:** latency-hiding
(chunking + silence trim), the local cleanup pipeline (punctuation, question marks, fillers,
dictionary/snippets), injection reliability, the design, and being genuinely free + local +
open. That is where we already build and where we win. Use the best public model like
everyone else, and beat them on everything around it.

##### Implementation brief for the next chat

**Vehicle: the `sherpa-onnx` Rust crate** (k2-fsa). It runs Moonshine, Parakeet, SenseVoice,
Whisper **and Silero VAD** on **Windows x86_64 CPU** via ONNX Runtime, offline. Its build
script auto-downloads a prebuilt lib (no CMake/whisper-style native pain). crates.io:
`sherpa-onnx`; source: github.com/k2-fsa/sherpa-onnx.

Suggested steps, in order:

1. **Add `sherpa-onnx` as an optional engine behind a Cargo feature** (like `whisper`), so the
   existing Whisper path stays intact and shippable while the new one is built.
2. **Introduce an `Engine` abstraction** in `asr.rs`: a trait with `transcribe(&[f32], lang)`,
   implemented by the existing `WhisperASR` and a new `MoonshineASR` (sherpa-onnx). The
   command layer (`commands.rs::transcribe_chunk`) already calls one `asr.transcribe(...)` —
   keep that surface.
3. **Extend the model list** (`MODELS` in `asr.rs`) with an engine tag. Add Moonshine tiny/base
   (English) and one multilingual (Parakeet or SenseVoice). Download URLs are HuggingFace ONNX
   archives, not the ggml `.bin` path — the download logic needs a per-engine URL/format.
4. **Recover Silero VAD** (deleted in the rebuild; in git history as `vad.rs`). sherpa-onnx
   ships VAD, so prefer its built-in. Use it to auto-trim silence and (optionally) auto-stop on
   end of speech — less audio in, snappier feel, on every engine.
5. **Re-run the benchmark** (`tests/transcription.rs`, on an **idle** CPU — see Round 8) to get
   real Moonshine-vs-Whisper numbers on this machine, and update the model `cpu_cost` table +
   recommendation logic from measurement, not estimates.
6. Keep Whisper as the accuracy option; make **Moonshine `base` the default recommendation** on
   CPU once measured.

**Do not** attempt to train or build a bespoke ASR model. Integrate the best open one and win
on the product.

##### GPU acceleration for Parakeet — the correct mental model

The owner asked about integrating Parakeet "which enables their GPU", downloaded in the
background at install. One misconception to clear up first: **a model file does not enable a
GPU. The runtime does.** Parakeet is just weights; whether it runs on GPU depends on which
ONNX Runtime *execution provider* the app is built with.

- **Parakeet runs on CPU too** — it is not GPU-only, just faster with acceleration. So it can
  ship as a universal multilingual option even for GPU-less machines.
- **On Windows, use the DirectML execution provider**, not CUDA. DirectML works on *any*
  GPU (NVIDIA / AMD / Intel integrated) with no CUDA/toolkit install — the same "one build
  serves everyone" property we wanted from Vulkan, but for ONNX. `sherpa-onnx` exposes the
  provider choice.
- **Right architecture:** Moonshine (CPU, fast, default, works everywhere) + Parakeet as an
  opt-in multilingual/accurate engine that (a) downloads its ONNX model on demand and (b)
  uses DirectML when a GPU is present, silently falling back to CPU when not. Detect the GPU
  at runtime; never *require* one. This keeps the "works on every device" promise while
  giving GPU owners a speed/accuracy bump.

This is a follow-up to the Moonshine integration, not a prerequisite. Sequence: Moonshine
first (the universal CPU win), then Parakeet + DirectML as the GPU-accelerated tier.

### Round 12 (2026-08-06) — full-bleed shell, disk cleanup, competitor speed analysis

- **Redesign is full-bleed now.** The owner found the 28px "box on a glow" inset too boxed-in.
  The app fills the frameless window edge to edge; the floating-on-glow look became an opt-in
  **"Glass" appearance** (Settings → Appearance, a 4th option beside Light/Dark/System). Glass
  applies a `.glass-bg` glow to the backdrop and re-insets the panel; a background image
  dropped into `public/` later can replace the CSS gradient (the owner will supply images).
- **Reclaimed 20 GB.** `src-tauri/target/debug` (20 GB, only used by `dev.bat`) plus `.next`
  and `out` were deleted — all rebuildable caches. `target/release` (4.8 GB) is kept so
  `build.bat` stays fast. First `dev.bat` after this recompiles whisper.cpp once.

#### Competitor analysis — how they beat us on CPU speed, and the fix

The owner asked why the app is CPU-heavy/slow versus Handy, VoiceInk, Spokenly, open-wispr,
etc. The answer is concrete and actionable:

**We only ship Whisper, which is the *slowest* CPU option.** Handy (17–20k stars, and built
on the exact same Tauri + Rust + React stack we use) offers three engines:

| Engine | CPU speed | Notes |
|---|---|---|
| **Moonshine V2** | **~5× faster than Whisper** | English, 31–192 MB, WER *better* than `tiny.en`/`base.en`. Compute scales with audio length, not Whisper's fixed 30 s window. |
| **Parakeet V3** (NVIDIA) | ~5× real time, CPU-only | multilingual, auto language detect |
| Whisper | slowest on CPU | what we have today |

**Moonshine is the headline fix for the owner's exact complaint.** It runs via ONNX Runtime
(Rust: the `ort` crate) on CPU, is smaller than `base.en`, *more* accurate on English, and
—crucially— its compute scales with clip length, so it synergises with our chunking + silence
trimming instead of fighting them (Whisper's 30 s window is what made chunking wasteful for
slow models). A Moonshine engine + our existing chunking/trim would make CPU dictation feel
near-instant without a GPU.

**Recommended roadmap to compete (in order):**
1. **Add Moonshine (ONNX via `ort`) as a second engine**, selectable per the model list. This
   is the single biggest speed win and directly answers "too CPU-heavy". Large but well-trodden
   — Handy did exactly this in our stack.
2. **Recover Silero VAD** (was deleted as dead code in the rebuild; recover from git). Auto-trim
   silence and auto-stop on end-of-speech — less audio to process, snappier feel.
3. **Parakeet V3** as the multilingual fast engine, replacing the removed large models for
   non-English.
4. GPU (Vulkan) stays parked as the accuracy-at-speed option for machines that have one.

Sources: Handy (github.com/cjpais/Handy), Moonshine (github.com/moonshine-ai/moonshine).

**Not yet started** — all of the above is analysis + roadmap; no ASR-engine code was written
this round. The owner should decide whether to invest in the Moonshine backend next.

### Round 11 (2026-08-06) — "warm glass" visual redesign

Implemented the owner's redesign from a Claude Design project (`AuraScribe App Redesign.dc.html`,
pulled via the DesignSync tool). A full change of visual direction, from the austere
"instrument" to a warm, premium consumer surface — while keeping every screen wired to the
real IPC and honouring the product principles.

- **Look:** a cream glassmorphic panel floating on a deep indigo glow (pure CSS gradient, no
  image asset). Newsreader serif for display, IBM Plex Sans for UI, IBM Plex Mono for machine
  values. Indigo `#4C6FFF` accent replacing cyan; warm red for recording.
- **Frameless window** (`decorations:false`) with a custom titlebar: sidebar-collapse left,
  min/maximize/close right (wired via `@tauri-apps/api/window`), drag via
  `data-tauri-drag-region`. Added the four `core:window:*` permissions to capabilities.
- **New per-tab right widget rail** (`WidgetRail.tsx`) — contextual cards. Deliberately no
  fabricated usage numbers; anything numeric is real state or omitted.
- Restyled tokens (`globals.css`), shell (`page.tsx`), sidebar, shared components (`ui.tsx`),
  every view, and the signal meter.

**Two principled calls, both verified:**

- **Fonts are self-hosted via `next/font`, not the design's Google-CDN `<link>`.** That link
  would be a runtime cloud request — breaking local-first *and* the CSP. next/font downloads
  at build time and serves from origin. Verified: 22 woff2 embedded, zero runtime CDN
  references in the output HTML.
- **The glow is a CSS gradient, not `bg-glow.jpg`** — lighter, scalable, no CSP/asset issues.

Verified rendering in the browser preview (computed glass panel 1304×785 fills the window)
and in the real frameless build (window opens 1573×994, controls present). Default theme
changed to `light` so fresh installs get the cream look; existing installs keep their saved
theme (switch Appearance → Light to see the cream design).

**Open / unverified by a human:** borderless-window edge-resize and snap behaviour on Windows
(should work with `resizable:true`); the cream light theme in the *real* app (confirmed in
browser preview + the dark variant in the real app).

### Round 10 (2026-08-06) — model list trimmed to CPU-viable; product-overview PDF

- **Removed the `large-v3` family** (`large-v3`, `large-v3-turbo`, `large-v3-turbo-q5_0`). On a
  CPU they ran at 2.5×–15× the length of the speech and overheated the machine; a CPU-first
  free product should not list a model that needs a GPU to be usable. The list is now
  `tiny.en`, `base.en`, and `base` (multilingual) — all faster than real time on CPU, so
  dictating in other languages survives without the heavy models. They can be reinstated
  behind a `gpu_enabled()` check once `build-vulkan.bat` succeeds. README/TESTING tables
  updated to match.
- **`docs/AuraScribe-Product-Overview.pdf`** — an 8-page as-built reference for the redesign
  team: every tab, the navigation, layout, interaction states, the current visual system
  (documented honestly, including its deliberate austerity), the accessibility floor that must
  survive any redesign, the technical shape, and a free-vs-fixed table. Regenerate with
  `scratchpad/gen_overview.py` (ReportLab). The owner wants a warmer, more premium redesign
  (gradients, curves, better type) — legitimate, and not in tension with any product principle.

### Round 9 (2026-08-05) — sounds, sidebar, question marks; GPU parked

Three requested UX fixes, plus an honest stop on GPU.

- **Audible start/stop cue (`sound.rs`).** Soft two-note sine chirps — rising on start, falling
  on stop — synthesised with `cpal` (already a dependency, no new weight) rather than the
  harsh Win32 beep the owner said not to use. Plays from the *backend*, because the hotkey
  fires when no window is open, so a frontend sound would not play. The start cue is emitted
  *before* the mic stream opens so it is never captured into the recording. Toggle in
  Settings → Application (migration `005_sound_cues.sql`, default on).
- **Sidebar collapse jitter fixed.** Every row now centres its icon in a fixed 44px slot in
  both states, so collapsing only changes panel width and hides labels — the icons no longer
  slide sideways. The previous version swapped each row between left-padded and
  `justify-center`, which moved the icon's x-position during the width transition.
- **Question marks (`cleanup::fix_question_marks`).** Whisper's small models often emit no
  terminal punctuation, so cleanup was forcing `.` even on questions. It now upgrades a
  sentence's `.`→`?` when the sentence reads as a question: WH-word initial (who/what/why/…,
  excluding "how to"), or an auxiliary + a nearby subject pronoun ("is **this** working") so
  imperatives ("do the dishes") keep their period. High-precision by design — a wrong `?`
  reads worse than a missed one. It cannot split a run-on Whisper never punctuated, and makes
  no attempt at `!` (that needs reading intent, which is an LLM's job, which is banned).

**GPU parked, deliberately.** Five distinct Windows/CMake/Ninja build failures against
whisper-rs 0.16 / whisper-rs-sys 0.15's Vulkan backend; four were fixed (VULKAN_SDK not
inherited → passed explicitly; MSBuild can't build vulkan-shaders-gen → Ninja; CMake 4.4 too
new → VS-bundled CMake 3.31; compiler ABI probe → same). The fifth is an upstream
shader-generator/Ninja path bug in the pinned whisper. `build-vulkan.bat` captures all four
fixes for a one-command retry after a whisper dependency bump. The Vulkan SDK the owner
installed is not wasted. Decision: ship the fast CPU path (`base.en` + silence trimming);
GPU is a want, not the product. **`build-vulkan.bat` and the `vulkan`/`cuda`/`metal` cargo
features stay in the tree as the on-ramp.**

### Round 8 (2026-08-05) — chunking that respects physics, plus silence trimming

Round 7's chunking helped `base.en` but made `large-v3-turbo` and `large-v3` **worse** — the
owner watched turbo process for 13+ minutes. Two causes, both now fixed:

1. **Chunking cannot help a model slower than real time.** While you speak for 60s, turbo
   (~2.5–4×) needs 150–240s; it falls behind every second and the backlog is paid back after
   you stop. Splitting never drains it.
2. **Chunking made slow models *slower*.** whisper.cpp processes fixed 30-second windows, so
   twelve 15s chunks cost twelve windows where one pass costs ~six — roughly double the
   compute on `large-v3`.

**Fix:** live chunking is now gated on `asr::should_chunk(model)` — only models that keep up
(`realtime_factor ≤ 0.8`, i.e. `base.en`/`tiny.en` on CPU, everything with a GPU) are split
during recording. Slower models transcribe once at stop: still slow, but no longer *made*
slow by the extra windows. `MAX_CHUNK_SECS` dropped 24→15 and `MIN` 8→6 to shorten the final
chunk's wait for the models that do chunk.

**Silence trimming (`chunking::trim_silence`).** Whisper is charged for silence exactly like
speech, so leading/trailing gaps and long internal pauses (>600ms) are stripped before
transcription — collapsed to a 150ms pause so sentence rhythm survives. A universal win: less
audio in, less compute, less heat, on every model and every machine. Natural sub-600ms pauses
are preserved so accuracy is untouched. 4 unit tests.

**Warnings hardened.** Red threshold moved 5×→2×: `turbo-q5_0` at 2.5× (a 75-second wait for
30 seconds of speech) now shows red, not amber, and the text states that live processing is
off for models that slow and gives the concrete minute cost *before* download.

**The honest limit, stated plainly:** on a CPU, `large-v3` is a 15× operation. No algorithm
removes that — only a smaller model or a GPU does. "Works on every device" means the fast
models work everywhere; the large ones need a GPU. This is now what the UI communicates.

### Round 7 (2026-08-05) — chunked transcription, and speed measured honestly

**The speed complaint was two separate problems, and only one was about optimisation.**

The owner reported 5-8 minute waits and a laptop hot enough to smell. Their own transcript
history settled it:

| model | processing / speech length | source |
|---|---|---|
| `base.en` | 0.36x - 0.62x | 7 real dictations |
| `large-v3` | 8.8x, 16.6x, **27.2x** | 3 real dictations |

17 seconds of speech took **471 seconds** on `large-v3`. That is not a tuning problem; the
UI offered a 3.1 GB model with a 5/5 accuracy badge and no warning that it was unusable on a
CPU. The user picked the most accurate option, which is the reasonable thing to do.

**Fixes:**

- **Recommendations are computed for the machine**, not static — the most accurate model
  that still runs faster than speech. On CPU that is `base.en`. (`large-v3-turbo-q5_0` was
  wrongly marked "recommended" in Round 5c; at ~2.5x it is slower than speaking.)
- **Warnings shown before download**, carrying the real multiplier.
- **Threads cut from logical to physical cores** (16 -> 8 here). Inference is SIMD-bound, so
  SMT siblings contend for the same vector units: more heat, no more throughput.
- **Builds capped at 6 of 16 jobs** in `dev.bat`/`build.bat`. A thermally limited laptop
  throttles anyway, so the wall-clock cost is small and the machine stays far cooler.

**Chunked transcription (`chunking.rs`).** Audio is transcribed while the user is still
speaking, so the remaining wait is one chunk rather than the whole recording. Cuts are placed
in silence — splitting a word gives Whisper half of it on each side and it mis-transcribes
both. Minimum 8s, ceiling 24s, silence gap >= 250ms, latest qualifying gap preferred for
maximum context. Expected effect on a 30s dictation: ~15s wait becomes ~1-2s.

This is the *universal* answer, which is why it outranked GPU work. Chunking does not make
transcription faster; it removes the waiting, and it does so on any hardware. GPU offload
only helps machines that have a GPU.

**The audio-buffer lock is the hazard to respect.** The cpal callback takes it with
`try_lock` and silently discards samples on failure, so holding it across a transcription
would punch holes in the recording. The chunker drains into a local buffer and releases
before doing any work.

**Benchmarking lesson: this project must be benchmarked on an idle CPU.** Measured right
after a full rebuild, disabling temperature fallback looked like a 12% win. On an idle
machine it is consistently *slower* (~31s vs ~26s, three runs each). One contaminated run
came in at 190s against a true ~26s. Both that change and an AVX2 `CFLAGS` experiment (76s
vs 42s — `/O2` was filtered out while `/arch:AVX2` landed) were reverted.

**Injection now falls back both ways.** Paste is primary for long text, but the owner's
clipboard wedged system-wide mid-session — PowerShell's own `Set-Clipboard` failed too — and
a wedged clipboard would have made dictation silently fail. Paste falls back to typing and
typing to paste, plus retry-with-backoff on `OpenClipboard` for ordinary contention from
clipboard managers.

**Wire-format bug fixed (Round 6 carryover).** Rust serialised `Status`/`Settings` as
camelCase while `src/lib/ipc.ts` and every component read snake_case, so `is_model_loaded`
was permanently `undefined`. The Dictate screen showed "Add a voice model to begin" no matter
what was loaded — **no reinstall could have fixed it** — the sidebar never showed recording
state, and `save_settings` could not deserialise what the UI sent. One mismatch, four broken
features, no error anywhere. `invoke()` returns an unchecked shape, so TypeScript asserted
the type rather than verifying it; two tests now assert the wire field names.

**Still open:** runtime per-machine calibration (the cost table is anchored on one Ryzen and
would mis-recommend on a weak laptop), silence trimming, quantised low-end tier, Vulkan.

### Round 5 (2026-08-05) — the 404 overlay and the window size

The owner reported a **"404 — This page could not be found"** box appearing on top of
everything during dev testing. Root cause found and fixed:

- **`overlay.rs` asked for `overlay/index.html`.** That is correct for the exported bundle
  but wrong for `next dev`, which serves the route as `/overlay/` and returns **404** for
  `/overlay/index.html`. Verified directly against a running dev server:

  | Request | Dev server |
  |---|---|
  | `/overlay/index.html` | **404** |
  | `/overlay/` | 200 |
  | `/` | 200 |

  Next's 404 page then rendered inside a 220×56 transparent, undecorated, always-on-top
  window — which is exactly the undismissable box that was reported. The path is now chosen
  at runtime with `tauri::is_dev()`. Both branches verified: `/overlay/` returns 200 in dev,
  and `next build` emits `out/overlay/index.html` for release.

- **The "overlay refuses to display if its page failed to load" claim was not true.** The
  guard only checked for a localhost URL in a release build, so it caught bug #9 and nothing
  else — including this. Replaced with positive confirmation: the overlay page calls a new
  `overlay_ready` command on mount, and `overlay::show` returns early until that arrives.
  Only the real page can set that flag, so *any* failed load now fails silently instead of
  parking an error box on screen. This is the second time a broken overlay load reached the
  owner; the guard now matches what the docs claim.

- **Testing guidance corrected.** `npm run dev` is **not** the way to run this — it calls
  `tauri dev` without the MSVC / libclang / CMake environment that whisper-rs needs to
  compile. Use **`dev.bat`**. See `docs/TESTING.md` §0.

### Round 5b — the window opened at the wrong size

The owner reported having to drag the window bigger by hand on every launch. **Round 4's
"window is now 1080x720" change had never actually taken effect**, and reading the config
would never have revealed why:

`tauri-plugin-window-state` restored a persisted size on every launch, overriding both the
configured default *and* `minWidth`/`minHeight`. The saved file on the owner's machine held
`505x758` — below the declared 860 minimum — left over from when the default was 480x720.
Every subsequent config change appeared to do nothing, because the saved state always won.

**The plugin is now removed entirely** (dependency, plugin registration, and the
`window-state:default` capability). For a tray app whose settings window is opened and
hidden constantly it bought nothing, and its restored *position* also fought `center: true`
and could park the window off-screen after a monitor change. The window now opens at its
configured size, centred, every launch.

`%APPDATA%\dev.aurascribe.app\.window-state.json` is now unused. It is harmless, and
deleting it is optional.

**Lesson, same shape as the 404:** a declared config value is not an observed one. Round 4
recorded the window size as fixed on the strength of the config diff alone.

### Round 5c — window sized against a measured reference

With the override gone, the size itself was still wrong: 1080x720 was a guess. The owner
pointed at Wispr Flow as the layout reference, so its window was **measured** rather than
estimated from a screenshot — `EnumWindows` + `GetWindowRect` over the running process:

| Window | Physical rect |
|---|---|
| Flow "Hub" (the reference) | **1565x987** at (152, 27) |
| Flow "Status" (its small pill) | 556x660 |
| AuraScribe before | 1152x798 |

At the owner's 101 DPI (1.052x) that makes the reference **≈1488x938 logical** — 81% of a
1920px width, 91% of its height. The default is now **1480x936**.

A fixed default that suits 1080p is too large for a 1366x768 laptop, so `fit_to_screen` in
`main.rs` shrinks the window to the monitor's work area and re-centres when it doesn't fit.
It only ever shrinks; `minWidth`/`minHeight` still apply. This is what makes the size
*scalable* rather than merely large.

**`fit_to_screen` was wrong on its first attempt, and only running it showed that.** It
capped at 90% of the full screen height — a guess. The log said:

```
Window 1573x1025 doesn't fit 1920x1080 monitor; fitting to 1573x972
```

It was shrinking the window below its design size on an ordinary 1080p desktop for no
reason. The real constraint is `Monitor::work_area()` (tauri 2.11.5), the screen minus the
taskbar: **1920x1031** on that machine, which fits 1025 exactly. Now uses `work_area()`, so
the clamp only fires when a window genuinely would not fit.

Also added **`build.bat`**, the release counterpart to `dev.bat`. A bare `npm run build`
fails at `whisper-rs-sys`'s bindgen step with `Unable to find libclang` unless MSVC, libclang
and CMake are on `PATH`. (Watch the quoting: `set VAR=value && ...` in cmd captures the
trailing space into the value — `build.bat` uses the quoted `set "VAR=value"` form.)

Installer rebuilt and verified: **4.82 MB**, 2026-08-05 16:18.

**Note on the reference:** Flow is the commercial competitor this product is positioned
against. Matching window geometry and layout structure is fair; copying its visual identity
is not, and is also against `docs/DESIGN.md`'s deliberate "instrument" direction. See the
open question at the end of §6.

### Round 6 (2026-08-05) — the window wouldn't open, and injection was corrupting text

Two product-breaking bugs from the owner's first real dictation session.

**1. Clicking the app icon did nothing.** There was no single-instance guard, so launching
from the Start Menu while the app was already in the tray started a *second* process. That
process auto-loaded the model, concluded it was already set up, and — under the old
"only show the window if no model is loaded" rule — never showed a window. Two fixes:

- `tauri-plugin-single-instance` now surfaces the running window on a second launch.
- **The app always shows its window on launch.** Withholding it because a model happened to
  be loaded meant deliberately opening the app produced no window and no feedback. The tray
  is what keeps it alive after you close it; that is not a reason to refuse to open.
- `show_main_window` now logs its failures instead of discarding every `Result` with `let _ =`.
  "The window didn't open" was an unexplainable mystery precisely because of that.

Verified: with a model loaded — the exact case that used to fail — `EnumWindows` reports
`VISIBLE=True 1573x1025 at (173,7)`.

**2. Injected text was mangled.** Real captured output, against a two-minute dictation:

```text
7.cccchose my uuuuuu uuurself,MMMMMM…Mumbai.………………………………
```

The fragments appear *in the right order*, so Whisper was fine — the delivery was destroying
it. `inject_text` built one `SendInput` call carrying ~3,000 key events. Windows delivers
those asynchronously into the target's input queue; it overflows, KEYUPs get dropped, and the
key auto-repeats. Hence `cccc`, `MMMM`, and a tail of thousands of dots.

`injection.rs` was rewritten with two strategies:

- **Paste** (clipboard + Ctrl+V) for anything over 120 characters — instant regardless of
  length, and impossible to corrupt. The previous clipboard contents are restored afterwards.
- **Typing** (`SendInput`) for short text only, now in 40-event batches with a 1 ms gap.

Clipboard access also moved off `powershell -Command Set-Clipboard` — which cost hundreds of
milliseconds per dictation and broke on quotes and newlines — onto the Win32 API directly.
That is most of the "it takes forever" complaint: the old path typed 1,500 characters one
keystroke at a time *and* spawned PowerShell.

Two tests cover it: a clipboard round-trip over quotes, newlines and unicode, and a guard on
the paste/type threshold so a future edit can't route transcripts back onto the typing path.

**Repo hygiene, before the first push to GitHub:**

- **Deleted `SETUP_GUIDE.md`.** It was a survivor of the fake first version: it instructed
  users to get an **OpenRouter API key** for a cleanup feature that no longer exists, claimed
  an "encrypted database" (it is plain SQLite), and suggested backing up to "cloud storage".
  Publishing that would have been the exact "never claim more than the code does" failure
  this project keeps warning about.
- **Replaced `.github/workflows/ci-cd.yml`.** It could not have run: `path: *.msi` is a YAML
  alias and fails to parse, it triggered on `main`/`develop` (the branch is `master`),
  referenced the `msi` bundle target removed in bug #8, and used the retired
  `upload-artifact@v3`. The new `ci.yml` is frontend-only and its steps are verified to pass
  locally. No fake green ticks.
- README corrected: hotkey was still documented as `Ctrl+Space`, install still said
  `npm run dev`, and the model table listed `small.en`/`medium` at roughly half their real
  sizes — the same wrong-sizes bug Round 2 fixed in the UI but never here.
- `.gitignore` now covers `.claude/`, `*.local.json`, `*.log`, and `.window-state.json`.

**Known, not fixed:** `cargo check --no-default-features` fails — `asr.rs` imports
`whisper_rs` unconditionally, so the `whisper` feature flag gates nothing. It is decorative,
which is the same shape as the original fake build. Worth fixing; it is also what stops CI
from building the Rust side without a 10-minute native toolchain setup.

### Round 3 (2026-08-05) — models, UI, and the status bug

- **Upgraded whisper-rs 0.7 → 0.16.** The old crate bundled a 2023 whisper.cpp with no
  `large-v3-turbo`. Turbo is a distilled 4-layer decoder: multilingual, accuracy near
  `large-v3`, but a fraction of the runtime — it genuinely breaks the
  accuracy-versus-speed tradeoff rather than sitting on it.
- **Curated the model list** to `tiny.en`, `base.en`, `large-v3-turbo-q5_0` (recommended),
  `large-v3-turbo`, `large-v3`. **`small.en` and `medium` were removed on purpose**:
  turbo-q5_0 is smaller, faster *and* more accurate than `small.en`, so keeping the old
  tiers would only invite users to pick a strictly worse option. The owner independently
  reported `small.en` as "not working" — it worked, it was just slow for its quality.
- **Thread count now matches the machine.** whisper.cpp defaults to 4 threads regardless of
  hardware; using the real core count is a large, free CPU speedup.
- `use_gpu(true)` is requested. It is a no-op unless a GPU backend feature (`vulkan`,
  `cuda`) is compiled in — enabling one is a follow-up, and the single biggest remaining
  latency lever.
- **Full UI redesign** — sidebar app shell (Dictate / History / Words / Snippets /
  Insights / Settings) replacing the two-tab layout. Design direction is "instrument":
  cool graphite panels, hairline rules, one signal-cyan accent used *only* to mean live,
  monospace for technical readouts. Signature element is the **signal meter**, which is
  flat when idle, ticks while listening, and sweeps while transcribing.
- **Dictionary, Snippets, History and Insights now have real UIs.** The backend CRUD and
  the `transcripts` table already existed and were simply never surfaced.
- **Fixed the "still shows Setup Required" bug.** Status arrived only via `status-changed`
  events; a single missed event stranded the UI claiming no model was loaded while the
  backend had one. Status is now re-read on every view change, so that state is
  unrecoverable-by-design no more.
- Added `audio_ms` to transcripts (migration `004`) so words-per-minute reflects real
  speaking time rather than processing time.

### Round 4 (2026-08-05) — the desync, properly fixed

The "still shows Setup Required" bug survived two attempted fixes. Root cause and remedy:

- **`Status` now carries `loaded_model`.** The UI was deriving "is this model active?" from
  the *saved setting* plus a boolean. Those diverge the moment a load fails or is in
  flight, so every model could render as inactive while one was loaded. The backend now
  reports which model is genuinely in memory, and the UI trusts only that.
- **Status is polled every 1.5s**, not just pushed via events. A dropped `status-changed`
  previously left the UI permanently wrong with no user-recoverable path. `get_status` is
  an in-memory read, so this is cheap and makes the desync self-healing. Events remain the
  fast path.
- **Download progress no longer jitters.** Progress was emitted once per network chunk —
  thousands of IPC messages a second, which made the bar shake rather than advance. Now
  throttled to visible movement (0.5%).
- The active model is shown on the Dictate screen and in the sidebar rail, so "which model
  am I using?" is always answerable.

**Measured after upgrading to whisper-rs 0.16** (same 6.59s clip, same transcript):
1.98s (0.7 debug) → 1.68s (0.7 release) → **1.19s (0.16 debug)**. Roughly 5.5x realtime
before release optimisation, from the newer whisper.cpp plus using the machine's real core
count.

### Round 4 UI work

- Window default was **480x720** — far too small for a six-section app. Now **1080x720**,
  minimum 860x560.
- Custom scrollbars: slim, rounded, inset. The default Windows bar made an otherwise quiet
  interface look unfinished.
- **Collapsible sidebar** (212px ↔ 60px) with icon-only mode and tooltips.

---

## 1. What this is

A free, open-source, **local-first** voice dictation app. Press a hotkey, speak, and clean
punctuated text appears at your cursor in any application.

It exists because the market has a gap:

| | Cloud? | Free? | Cleanup built in? |
|---|---|---|---|
| **Wispr Flow** (commercial leader) | Yes | No — subscription | Yes |
| **Handy** (best OSS alternative) | No | Yes | **No — raw transcript** |
| **AuraScribe** | **No** | **Yes, forever** | **Yes, on by default** |

Nobody had shipped free + open source + local + a cleanup layer that's on by default and
fast. That combination is the entire product.

### Non-negotiable principles

1. **Local-first.** Audio and text never leave the machine. The *only* network call in the
   entire app is a one-time Whisper model download.
2. **Free forever.** No tiers, no word caps, no account. Donations never gate a feature.
3. **Lightweight.** 4.6 MB installer, ~40 MB idle RAM (~180 MB with a model loaded).
4. **Honest security posture.** No telemetry, no analytics. Claims must be checkable in
   source — never claim more than the code does.
5. **Cross-platform intent.** Windows works today; macOS/Linux are stubbed honestly.

### Explicit non-goals (v1)

No meeting transcription, no mobile app, no cloud option even opt-in, no team features, no
LLM "agent command" mode, no wake words, no paid tiers. These are v2+ conversations *after*
daily use is proven.

---

## 2. Current state — what actually works

Verified by running it, not by reading code:

| Capability | Status | Evidence |
|---|---|---|
| Local Whisper transcription | ✅ Working | `"The quick brown fox jumps over the lazy dog…"` transcribed exactly |
| Transcription speed | ✅ 1.68s for 6.59s audio (~3.9× realtime, release build) | integration test |
| Local cleanup pass | ✅ Working | 12 unit tests, incl. real captured output |
| Global hotkey (toggle + push-to-talk) | ✅ Registered | 4 real recording sessions in logs |
| Text injection at cursor (Windows) | ✅ `SendInput` w/ clipboard fallback | manual |
| Tray icon w/ 3 states | ✅ Built | manual |
| Recording overlay | ✅ Built | dev path fixed + guarded, Round 5 |
| Model download + auto-load on startup | ✅ Working | logs |
| Settings persistence | ✅ SQLite | verified across restarts |
| Dictionary / snippets / history | ✅ Real CRUD **and UI** | schema + commands + views |
| Usage insights (words, wpm, streak) | ✅ Computed from local history | `db::stats` |
| Production installer | ✅ 4.58 MB NSIS | `AuraScribe_1.0.0_x64-setup.exe` |
| macOS / Linux | ❌ Not implemented | returns explicit errors, never fake success |

### Measured numbers

- Installer: **4.58 MB** · release binary: **13.08 MB**
- RAM: **~40 MB** idle, **~180 MB** with `base.en` loaded (the model is ~140 MB of that)
- Transcription: **~3.9× realtime** (a 3-second phrase ≈ under a second)
- Cleanup: pure string ops, negligible next to transcription
- Full release build: **~4–6 min** (whisper.cpp compiles from source)

---

## 3. History — why the code looks like it does

The project had a **first attempt that never worked**, then a full rebuild.

### What the first attempt actually was

A polished UI shell over a backend that was mostly stubs:

- Whisper code **had never once compiled** — it called `WhisperContextParameters` and
  `new_with_params`, which don't exist in whisper-rs 0.7. The feature flag was off.
- The only working pipeline **uploaded audio to OpenRouter's cloud** and required an API
  key — the exact opposite of the stated product.
- Text injection only ran `Set-Clipboard`; it never pasted, so text never reached the cursor.
- Dictionary, snippets, history, permissions, model management were **hardcoded fakes**
  (`get_dictionary` → `[]`, `add_dictionary_entry` → always `1`).
- **No `capabilities/` directory existed at all**, so Tauri v2's ACL denied every core and
  plugin IPC call, including the `listen()` the UI depends on.
- The UI showed an "AES-256 encrypted" privacy card while storing the API key **in plaintext**.
- The README credited "Silero VAD" that was never implemented.

### The rebuild (2026-08-04 / 08-05)

Removed the entire cloud path (`llm.rs`, `ollama.ts`, `crypto.rs`, OpenRouter settings),
deleted dead modules (`vad.rs`, `models.rs`, `events.rs`, `db.ts`), and built the real
runtime: hotkey registration, local Whisper, local cleanup, real `SendInput` injection,
tray-first window model, overlay, and genuine DB-backed CRUD.

**Net −1,126 lines while adding functionality.**

### Bugs found only by actually running it

These are worth remembering — several were invisible to code review:

1. **CMake 4.x rejects whisper.cpp's `cmake_minimum_required < 3.5`.** Pinned via committed
   `src-tauri/.cargo/config.toml` so clones build without per-machine env setup.
2. **Migrations silently no-opped.** `CREATE TABLE IF NOT EXISTS settings` did nothing
   against a legacy table from an older architecture → app crashed on launch. Fixed with
   `002_settings_rebuild.sql`.
3. **Stale schema across a migration.** Pool connections opened *before* a schema-changing
   migration held an old schema → "no column found for name: hotkey". Migrations now run on
   a dedicated connection that is closed first.
4. **Models were written to Roaming AppData** — GB-sized files would sync on roaming
   profiles. Moved to Local.
5. **`load_model` returned `Ok(())` even when loading failed**, so clicking "Load" did
   nothing with no error shown. This is why models appeared un-loadable.
6. **App was invisible on first run** (`visible: false` + `skipTaskbar: true`) — no window,
   no taskbar entry, tray icon buried in Windows' overflow. Looked like a failed launch.
7. `normalize_punctuation` had an unreachable branch, so `"the store ."` kept its space.
8. Tauri's `msi` bundle target downloads the WiX toolset mid-build and **hung**. Removed;
   NSIS is the standard Tauri Windows installer.
9. **`cargo test --release` silently breaks the app.** Plain cargo rebuilds
   `target/release/aurascribe.exe` *without* embedding frontend assets, so the binary falls
   back to the dev-server URL. Running it then shows "localhost refused to connect" in every
   window — most visibly in the always-on-top overlay, which looks like a stuck error box
   the user can't dismiss. Always rebuild with `npm run build` afterwards.
10. **Dev server and static export disagree on page filenames.** `next dev` serves
    `/overlay/` and 404s on `/overlay/index.html`; the export only contains
    `overlay/index.html`. A hardcoded path is right in exactly one of the two. Any *new*
    secondary window must pick its path with `tauri::is_dev()` — see `overlay.rs`.
11. **`Ctrl+Space` is a bad default hotkey.** Windows IME claims it for input-language
    switching, so registration can silently do nothing. Default is now `Ctrl+Shift+Space`
    (what the PRD originally suggested), with migration `003` moving anyone still on the
    old default.

### Round 2 fixes (2026-08-05, after first real user test)

The owner's first hands-on test surfaced UX failures that testing-by-developer had missed:

- **"I can't see it as an open tab"** — the app was `visible: false` + `skipTaskbar: true`,
  so on first run there was no window, no taskbar entry, and the tray icon was buried in
  Windows' overflow chevron. It looked like the app hadn't launched. Now the settings window
  opens automatically when no model is loaded, and a taskbar entry appears when visible.
- **"I downloaded the model but it still says setup required"** — caused by bug #5
  (`load_model` returning `Ok` on failure). Download and load are now a single
  **"Download & Use"** action, and failures appear in red in the Settings panel.
- **"I don't understand what a Whisper model is"** — the UI now explains it in plain
  language and states that it downloads once and then runs offline free forever.
- Model sizes shown in the UI were roughly half the real download size (e.g. `base.en`
  listed as 74 MB, actually ~142 MB). Corrected.
- The overlay now refuses to display if its page failed to load, so a broken build can
  never again park an undismissable error box on screen.
- **Whisper's non-speech annotations were being typed into the user's document.** Real
  captured output included `[Music] [Music] [Music]`, `[typing sounds]`,
  `[indistinct chatter]` and `[BLANK_AUDIO]`. Whisper narrates silence and background
  noise this way; cleanup passed it straight through. Now stripped, and a recording that
  contains nothing but annotations injects nothing at all rather than typing junk at the
  cursor. Parenthesised spans are only removed when they look like audio descriptions, so
  a genuinely dictated aside like "(roughly ten)" survives.

**Quality note from that same session:** actual speech transcribed excellently —
*"Hi, hi, hello. This is a test run that I'm testing. So I hope this works perfectly."*
The engine was never the problem; presentation and edge cases were.

---

## 4. How to run it

### Prerequisites (Windows)

```bash
winget install LLVM.LLVM
```

```bash
winget install Kitware.CMake
```

Plus **Visual Studio Build Tools** with the C++ workload, Node 18+, and Rust stable.
Set `LIBCLANG_PATH` to `C:\Program Files\LLVM\bin`.

### Development

```bash
dev.bat
```

`dev.bat` sets up MSVC, libclang, and CMake, then runs `npx tauri dev`. First build takes
several minutes (whisper.cpp compiles from source); later builds are fast.

**Do not use `npm run dev`.** It runs `tauri dev` without that environment, so whisper-rs
fails to compile. `dev.bat` is the wrapper that makes the same command work.

### Production build

```bash
build.bat
```

Wrapper around `npm run build` that sets up the same toolchain `dev.bat` does. A bare
`npm run build` fails with `Unable to find libclang`.

Produces `src-tauri/target/release/bundle/nsis/AuraScribe_1.0.0_x64-setup.exe`.

### Tests

```bash
cargo test --manifest-path src-tauri/Cargo.toml
```

The real transcription test is `#[ignore]` by default (needs a model + sample audio):

```bash
cargo test --manifest-path src-tauri/Cargo.toml --test transcription -- --ignored --nocapture
```

Set `AURASCRIBE_TEST_WAV` to a 16 kHz mono WAV first.

---

## 5. How to use it (and what to tell users)

**"Whisper model" means:** the speech-recognition file that turns your voice into text.
It's downloaded **once** (~574 MB for the recommended `large-v3-turbo-q5_0`, or ~142 MB
for the lighter `base.en`), then everything runs
offline on your own machine, free, forever. Bigger models are more accurate but slower.

### First run

1. The settings window **opens automatically** when no model is installed.
2. Settings → Whisper Model → **Download & Use** on `large-v3-turbo-q5_0` (recommended),
   or `base.en` if you want a smaller download.
3. It downloads once and loads immediately — Home should then say **Ready**.
4. Close the window; the app keeps running in the system tray.

### Daily use

1. Click into any text field — Notepad, Chrome, VS Code, Slack, Word, anything.
2. Press **Ctrl+Space** (default), speak, press again to stop (toggle mode).
3. Cleaned text is typed at your cursor.

### Testing across applications

It works in any app that accepts keyboard input, because it synthesizes real keystrokes
via `SendInput`. Good things to try: Notepad, a browser address bar or textarea, VS Code,
Word, a chat app.

**Known limitation:** apps running *elevated* (as Administrator) reject synthetic input
from a non-elevated process. AuraScribe detects this, copies the text to your clipboard
instead, and tells you — paste with Ctrl+V. Run AuraScribe as admin if you need this.

### Where things live

- Database + settings: `%LOCALAPPDATA%\AuraScribe\aurascribe.db`
- Models: `%LOCALAPPDATA%\AuraScribe\models\`
- To fully reset: quit the app and delete that folder.

---

## 6. Roadmap

### Immediate next steps

- [ ] **Interactive verification by the owner** — hotkey in both modes, injection across
      several apps, tray state colors, overlay visibility. See `docs/TESTING.md`.
      **Overlay specifically:** run `dev.bat`, dictate, and confirm a "Listening…" pill
      appears bottom-centre — not a 404, and not nothing. Round 5 fixed the path and added
      a guard, but neither has been confirmed on screen by a human.
- [ ] Commit the rebuild (currently uncommitted — the whole rebuild plus docs).
- [ ] Daily-use trial: one week without switching back to another tool (the PRD's real
      definition of "v1 done").
- [ ] Consider installing via the NSIS installer rather than running the dev binary — it
      gives a Start Menu entry and avoids the dev-server class of problem entirely.

### Phase 2 (only after daily use is proven)

- [ ] **Personal dictionary** — DB table and CRUD commands already exist; needs to be
      applied to transcripts in `cleanup.rs` and exposed in the UI.
- [ ] **Per-app formatting rules** — `app_profiles` table exists; needs foreground-window
      detection (Windows `GetForegroundWindow`) and profile matching.
- [ ] **Dictation history UI** — `transcripts` table is already populated; needs a view and
      a "copy last" shortcut.
- [ ] Multilingual support (Whisper's multilingual models already download).

### Upgrades worth doing

- [ ] **GPU acceleration (Vulkan/CUDA).** whisper-rs is now on 0.16 (done in Round 3), and
      `use_gpu(true)` is already requested — but it is a no-op until a backend feature is
      compiled in. This is the single biggest remaining latency lever.
- [ ] **macOS support** — needs `CGEvent`-based injection and Accessibility permission
      handling. Interfaces already exist and return explicit errors.
      **Do this first:** the bundle identifier is `dev.aurascribe.app`, and Tauri warns that
      ending in `.app` conflicts with the macOS application bundle extension. Change it
      before any macOS build (and before wide distribution — changing it later makes
      existing installs look like a different app). Harmless on Windows, so it was left
      alone rather than forcing another release rebuild.
- [ ] Streaming/partial transcription for perceived latency.
- [ ] Auto-stop on silence (a VAD existed but was unused and removed; recover from git if
      wanted).

### Ideas for a richer UI (asked about; deliberately deferred)

A dashboard with dictation stats (words dictated, time saved, accuracy trends) is
appealing, but check it against the PRD's own warning: **scope creep is the single biggest
risk to finishing.** The app is a background utility, not something users stare at. Suggested
order if pursued: history view first (data already exists) → dictionary management → then
stats. Keep the settings window a single scrollable pane; multi-tab settings at this scope
would be over-engineering.

---

## 7. Things to be careful about

- **Never add a cloud fallback.** It breaks the core promise and the entire reason the
  product exists. The restrictive CSP in `tauri.conf.json` is deliberate so regressions are
  obvious.
- **Never claim more than the code does.** The previous build's fake "AES-256 encrypted"
  card is exactly the failure mode to avoid.
- **Don't fake success on unimplemented platforms.** Return an explicit error.
- **Route all status changes through `commands::emit_status`** — it is the single place
  that updates the tray icon, the overlay, and the frontend. Bypassing it desyncs them.
- **Don't edit an already-applied migration.** sqlx records a checksum; changing 001 breaks
  every existing install. Add a new migration instead.
- **All IPC goes through `src/lib/ipc.ts`** so the command surface stays auditable.
- Commands must **return `Err` on failure**, not log-and-return-`Ok` — bug #5 above.
- **New secondary windows must pick their page path with `tauri::is_dev()`.** `next dev`
  serves `/route/`; the export contains `route/index.html`. A hardcoded path is correct in
  exactly one of the two — bug #10 above.
- **Don't re-add `tauri-plugin-window-state`.** It was removed in Round 5b because it
  overrode the configured window size *and* the declared minimum, making config changes
  look like no-ops. If per-window persistence is ever genuinely wanted, restore position
  only — never size.
- **Never show a window before its page confirms it loaded.** Always-on-top, undecorated
  windows turn any load failure into an error box the user cannot dismiss. The overlay's
  `overlay_ready` handshake is the pattern to copy.
