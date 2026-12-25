# TermChime — Roadmap and Delivery Plan

> **Status:** Draft for approval · **Date:** 2026-12-24
> **Sequencing rule:** Validate the highest-risk assumptions first (D-1), then build vertical slices. No broad horizontal layer is built until a user-visible path works end to end.
> **Estimate note:** D-1 has explicit timeboxes; implementation sizes are deliberately not promised until D-1 measurements exist. Tasks are small enough to finish and verify independently.

## 1. Decision gates before work starts

| Gate | Decision | Owner input needed |
|---|---|---|
| G0 | Approve product scope and architecture (`PRODUCT.md`, `ARCHITECTURE.md`) | User review |
| G1 (OD-1) | Target OpenCode V2 and approve an isolated test install/upgrade path; local CLI is currently V1 `1.19.5` | User approval |
| G2 (OD-2) | Choose license/TTS: **GPL-3.0-or-later + Piper** (recommended) or permissive license + Windows SAPI | User approval |
| G3 (OD-3/4/5) | Confirm STT tiers, toggle-to-talk (`F2`), and permission scope (`once`/`reject` only) | User approval |
| G4 | Accept D-1 results and confirmed performance gates; revise docs if a fallback is chosen | User review |

Do not scaffold the application, install dependencies, initialize git, or upgrade OpenCode until G0–G3 are approved.

## 2. D-1 — Validation spikes (timeboxed, throwaway)

**Purpose:** Replace desk-research hypotheses with target-machine evidence before committing the stack. Spike code is disposable and must not be merged as production code. Record results and decisions in `docs/VALIDATION.md` (created when spikes run) and update relevant ADRs.

### D-1a — OpenCode V2 reality check (highest risk; timebox 0.5–1 day)

**Prerequisite:** G1 approval. Use a dedicated test port and temporary test project so the user's normal sessions/config are untouched.

- [ ] **D1a-1** Identify how the approved V2 CLI starts on Windows (standalone zip or npm), its default local service, and how standalone `serve`/service mode registers URL/pid/password.
- [ ] **D1a-2** Connect with Basic auth and read `/api/info`; confirm version and loopback behavior. Test wrong password/connection-refused messages.
- [ ] **D1a-3** Read pending permissions and list/create sessions scoped to a temp project directory; capture exact request/response shapes.
- [ ] **D1a-4** Send a harmless prompt, consume `/api/event`, and map `session.execution.*`, `session.text.*`, tool/step events, and idle/completion signals. Capture sanitized fixtures and confirm when the turn is safely considered complete.
- [ ] **D1a-5** Trigger a benign permission request using an ask rule in the temp project only. Reply `once` and `reject` from HTTP; verify `permission.replied`, and verify a second client can resolve first.
- [ ] **D1a-6** Kill and restart the server/event stream while idle and during a turn. Verify live-only event loss behavior, message/permission resync from endpoints, and that `POST /api/session/{id}/prompt` with the same `id` does not duplicate a prompt.
- [ ] **D1a-7** Trigger a structured form; verify how to detect it and whether it blocks the turn; confirm a safe "resolve in OpenCode TUI" path and how to cancel/observe resolution. Confirm speech endpoints are not needed.
- [ ] **D1a-8** Measure adapter overhead (negligible expected) and record OpenCode version support range and unresolved issues.

**Exit criteria:** Endpoint/auth/discovery/session/prompt/event/permission/reconnect behavior is documented with fixtures; a safe no-auto-approve loop is proven feasible.  
**Stop rule:** If V2 cannot be run/discovered reliably on Windows without disrupting the user's setup, pause and present options (isolated install, wait, or explicit V1 scope change) instead of coding workarounds.

### D-1b — Speech benchmark and listening test (timebox 0.5–1 day)

- [ ] **D1b-1** Create an isolated test environment with approved STT/TTS candidates only. Enumerate microphone/output devices and confirm Windows mic privacy allows access.
- [ ] **D1b-2** Record/collect 5 test utterances (5–15 s; normal speech plus technical terms such as `TermChime`, `sessionID`, `git diff`, `schema`, `permission`). Use non-sensitive content.
- [ ] **D1b-3** Benchmark faster-whisper `small.en` int8 beam 1 vs `base.en` int8 beam 1 for warm load time, per-clip latency, peak working set, transcript accuracy/punctuation, and prompt/glossary behavior. Repeat int8 runs to check stability. Test in-memory NumPy input.
- [ ] **D1b-4** Verify 16 kHz capture support vs device default; verify in-memory resampling path; measure capture/stop behavior.
- [ ] **D1b-5** Benchmark approved TTS choice (Piper `ljspeech-medium` or Windows SAPI per G2): model load, first audio for a short reply, full playback latency, peak working set, stop-to-silence, and basic listening quality. Test per-sentence chunking and cancellation.
- [ ] **D1b-6** Compare measured results against provisional gates, choose default/fallback tiers, and record recommended config plus measured evidence. Record disk footprints.

**Exit criteria:** Numbers measured on the target laptop; defaults chosen; PRODUCT/ARCHITECTURE performance gates confirmed or revised.  
**Stop rule:** If no approved combination fits workable limits on 8 GB (leaving room for OpenCode), pause with evidence and propose reduced scope (e.g., text-first MVP, SAPI, base.en, or no resident TTS) rather than hiding a miss.

### D-1c — Textual + audio + input spike (timebox 0.5 day)

- [ ] **D1c-1** Minimal Textual screen: F2 toggle, F3 mute, F4 confirm dialog, Esc semantics, state labels, plain mode flag. Verify in Windows Terminal on target.
- [ ] **D1c-2** Integrate `sounddevice` capture and chunked playback with a worker so TUI stays responsive; verify stop-to-silence, no lingering stream, device-absent error, and capture indicator.
- [ ] **D1c-3** Check 80×24 layout feasibility and `NO_COLOR` behavior; verify alt-screen exits cleanly and terminal is restored on error/quit.
- [ ] **D1c-4** Sanitizer smoke test: display text with Rich markup, ANSI/OSC escapes, tabs, wide/combining characters, and long unbroken strings without style injection or layout break.

**Exit criteria:** Interaction/threading model is proven; any Windows quirks are documented.

### D-1d — Install, models, and offline path (timebox 0.5 day)

- [ ] **D1d-1** Verify isolated install on target with pinned Python packages and console entry (no global/system changes).
- [ ] **D1d-2** Download one pinned STT model and one approved TTS asset from official hosts after explicit consent; record sizes/checksums; test checksum failure and resumable/clean retry behavior (at least clean re-download).
- [ ] **D1d-3** Launch offline and complete a fake/real test turn with local models; confirm no unexpected network calls and no temp audio writes.
- [ ] **D1d-4** Produce initial dependency/asset license table (including transitive GPL/LGPL/BSD/MIT/Apache obligations); confirm compatibility with G2.

**Exit criteria:** Repeatable install and offline speech path; license constraints understood before code distribution.

### D-1 gate (G4)

Review evidence with the user. Update ADRs, gates, or scope if needed. Proceed only when D-1a–D-1d exit criteria pass or an explicitly approved fallback is recorded.

## 3. M0 — Foundation and test harness

**Goal:** A clean, safe repository skeleton with tested boundaries, not features. No user-facing release yet.

| ID | Task | Verification |
|---|---|---|
| M0-1 | Initialize git repo (only when authorized); ignore `.venv`, `planning/`, model caches, logs, audio, `.env`, secrets; add license per G2 | `git status` contains no scratch/models/secrets; license file present |
| M0-2 | Add project metadata (`pyproject.toml`), `src/terminchime`, console entry, Python 3.12 constraint, pinned runtime requirements from D-1 | Fresh `.venv` install + `terminchime --version` / `--help` on Windows |
| M0-3 | Configure pytest, lint/type-check tooling, and Textual pilot test helper | One unit test and one async UI test run locally; commands documented |
| M0-4 | App paths/config module: `%APPDATA%\TermChime\config.toml`, `%LOCALAPPDATA%\TermChime\{models,logs}`, config parsing/validation, no secrets in output | Unit tests for paths/config/unknown keys; no network |
| M0-5 | Metadata-only logging + redaction filter; no prompts/replies/transcripts/commands/password; rotating local log | Unit test with secrets/content ensures not logged; timing metadata allowed |
| M0-6 | Terminal sanitizer utility for untrusted text (escape Rich/HTML-like markup, strip/escape ANSI/OSC/control chars, normalize unsafe whitespace) | Table-driven tests for markup, ESC/OSC, tabs, long tokens, Unicode; no style injection |
| M0-7 | Domain models + pure state reducer skeleton (execution state, permission overlay, connection state) | Unit tests for legal/illegal transitions and overlay precedence |
| M0-8 | OpenCode V2 contract fixtures from D-1a and a loopback fake server/SSE harness for tests | Fixtures load; fake SSE emits scripted frames; tests need no real OpenCode/network |
| M0-9 | ADRs finalized (Accepted/Rejected according to G0–G4) | ADR statuses no longer Proposed |
| M0-10 | `docs/VALIDATION.md` with D-1 evidence and confirmed performance gates | Doc committed, numbers traceable to test method/hardware |

**Exit criteria:** Reproducible isolated environment, test harness, sanitizer, fake OpenCode server, and pure state/config/logging boundaries tested. No feature code yet beyond a placeholder CLI screen.

## 4. M1 — Vertical slice 1: “First spoken prompt”

**Goal:** On the target laptop, press F2, speak, review/edit the transcript, send it to a real OpenCode V2 session, and see the streamed response on screen. No TTS yet; any permission request blocks safely without auto-approval.

| ID | Task | Verification |
|---|---|---|
| M1-1 | Reusable SSE parser + reconnecting event-stream client with injectable HTTP transport | Unit tests: chunk boundaries, comments, multi-line data, malformed JSON, cancellation, backoff; auth header sent, password never logged |
| M1-2 | OpenCode V2 client: discovery/explicit config, Basic auth, `GET /api/info` version gate, loopback enforcement, safe errors | Tests against fake server for success/401/refused/404/non-loopback/version mismatch; no real network required |
| M1-3 | Session operations: select existing (`--session`/ID), create in project dir, fetch recent messages | Tests with fixtures; directory/location encoded correctly; IDs treated opaque |
| M1-4 | Event translation for execution/text/tool/idle/error/permission into normalized events; unknown event safe ignore | Fixture tests for all M1 event types; malformed required payload surfaces protocol error without crash |
| M1-5 | Subscribe → snapshot → replay/dedupe reconciliation skeleton (startup + reconnect), prompt idempotency key and ambiguous-result resync | Fake-server tests: race where event arrives during snapshot, duplicate event IDs, SSE drop during prompt, no duplicate prompt |
| M1-6 | Audio capture engine using `sounddevice`: start/stop/cancel, max duration, in-memory buffer, capture-rate handling, callback copy-only; injectable fake backend for tests | Fake tests for buffer lifecycle/overflow/cancel; manual target check enumerates default mic and records/returns no file; Windows mic privacy error handled |
| M1-7 | faster-whisper STT worker: lazy load, model path lookup, transcription call off UI thread, glossary input, errors; fake engine for tests | Unit tests with fake STT; manual target test on a short real clip; buffer cleared after use; model missing shows install guidance |
| M1-8 | Model manager + explicit install command for STT model: pinned URL/revision/SHA-256, user consent/size, atomic install, offline start; no auto-download mid-turn | Local-file fixture tests for checksum/atomic replace/failure cleanup; manual checksum fail + offline run; docs include license/source |
| M1-9 | Main TUI conversation screen (Chime Rail shell): context bar, rail turns, footer states, scrollback behavior, safe text rendering, 80×24 layout | Textual pilot tests for state labels, wrapping/overflow, 80-col key hints, hostile text sanitization; manual visual check at 80×24 |
| M1-10 | Transcript review flow: LISTENING → TRANSCRIBING → READY TO SEND; Enter sends, R re-records, E inline edit (Enter saves, Enter sends), Esc discards | Async tests with fake STT/audio for every branch; nothing sent before Enter; manual voice flow; mic stops on cancel |
| M1-11 | Prompt send + streaming display: sticky send state, show user turn, accumulate text snapshot/delta correctly, tool summary lines, finish/error state | Fake-server integration tests; order/dedup text; ambiguous send resync; error card shown; manual live OpenCode V2 turn |
| M1-12 | Minimal safe permission guard: recognize pending asks, set overlay blocking sends, show “Approval needed — use OpenCode” (no reply controls yet), never auto-answer | Fixture test proves no POST path to permission reply exists in M1; manual trigger with harmless ask rule shows blocked state; cross-client resolution clears via event |
| M1-13 | Preflight checks: Python/OS basics, audio devices, STT model present, OpenCode reachable/auth/version; structured results for UI | Unit tests per check; manual missing-model/no-mic/wrong-version scenarios show actionable messages |
| M1-14 | Basic plain line renderer for the M1 flow (state lines, transcript block with typed send/re-record/edit/discard, response lines) | Redirected/non-TTY behavior tested; `--plain` manual smoke; screen-reader order reviewed |

**Exit criteria (must all pass on target laptop):**

1. Launch → preflight → READY; missing prerequisites show clear next steps.
2. F2 capture → F2 stop → transcript appears (no temp audio file; in-memory only).
3. Transcript can be sent, re-recorded, edited, or discarded; no send without explicit Enter.
4. Prompt runs in the selected/created OpenCode V2 session; streamed response is visible; tool lines don't crash UI.
5. Disconnect/reconnect does not duplicate the prompt; pending permission blocks safely and is never auto-answered.
6. Kill app or cancel during capture/transcription leaves terminal restored and no lingering capture process.

## 5. M2 — Vertical slice 2: “Spoken reply that yields to the user”

**Goal:** After the turn completes, TermChime speaks a concise sanitized version and stops instantly on Esc/F3, with the full reply still readable.

| ID | Task | Verification |
|---|---|---|
| M2-1 | Implement pure `SpeechProjector` per ARCHITECTURE §3.2 (markdown flattening, skip code/diffs/tables/tool content, link handling, length cap, no-prose message, truncation cue) | Extensive table tests: code-only, diff, table, markdown emphasis, long lists, URLs, inline code, empty/short/long, truncated wording; no input-dependent exceptions |
| M2-2 | TTS engine boundary + approved engine (Piper or Windows SAPI per G2): lazy load, per-sentence synthesis/playback in worker or direct-output with cancel, error if model/voice missing; fake engine tests | Unit tests with fake engine; manual single-sentence and multi-sentence synthesis on target |
| M2-3 | TTS asset installer (if needed) with pinned revision/checksum/license; no auto-download during turn | Failure paths tested with local fixture; manual offline start |
| M2-4 | Playback queue with generation token, immediate stop/abort, chunk discard, completion; no overlap with new turns | Fake playback tests for cancel/stale chunk drop/queue drain; manual stop-to-silence measurement on target |
| M2-5 | Integrate post-turn speaking into app state: THINKING → SPEAKING → READY; VOICE rail turn quoting spoken script; TTS failures nonfatal and text remains | Async tests with fake adapter/TTS/player; no speech before turn complete; error path returns READY with text intact |
| M2-6 | Esc stop speech and F3 mute/unmute; persist mute setting; mute stops current audio; mute works across sessions | Unit/pilot tests + manual target check; muted turns show MUTED and no playback; preference persists |
| M2-7 | Apply confirmed D-1 performance defaults (`small.en`/`base.en`, chunk sizes) and add basic timing metadata logs | Manual benchmark confirms first audio and stop-to-silence against gates; logs contain durations only, no content |
| M2-8 | Plain line mode: print spoken script as `VOICE (spoken)` text and note stop/mute controls when interactive; never required for content | Snapshot/line tests; no ANSI; screen reader order preserved |

**Exit criteria:** A real reply is spoken only after turn completion; code/diffs/logs are never read; full written reply remains visible; Esc/F3 stops playback within the measured gate; TTS unavailable leaves text flow fully usable; no audio written to disk.

## 6. M3 — Vertical slice 3: “Permissions and recovery”

**Goal:** Make the approval relay and reconnect behavior complete and demonstrably safe.

| ID | Task | Verification |
|---|---|---|
| M3-1 | Permission inbox reducer: merge/dedupe snapshot + `permission.asked`, scope by project/session, handle `permission.replied` from any client, track request status (`pending/replying/unconfirmed/resolved`) | Unit tests for duplicate snapshots, out-of-order events, multi-request queues, other-client reply, session filter, permission in child/other session surfaced or safely flagged per D-1a |
| M3-2 | Double-border approval card per DESIGN_SYSTEM: sanitized metadata/details wrapping, default focus `Reject`, selection (`A`/`R`/arrows/Tab) + Enter only, “Voice cannot approve”, no Esc dismissal/timeout | Textual pilot tests for key sequences (`A` alone does nothing; Right+Enter = once; Enter alone = reject), buffered/repeated keys, focus marker; visual 80×24 check |
| M3-3 | Permission reply client methods `reply_once` / `reject` only (no `always`), disabled while submitting, outcome waits for `permission.replied`/refetch; ambiguous outcome shows unconfirmed and requires fresh user choice if still pending | Fake-server tests for success, 404 already resolved, timeout, disconnect, reply from other client; assert no auto-retry/approval; live test with harmless ask rule |
| M3-4 | Plain-mode typed approval (`A`/`R` + Enter, interactive stdin only); non-interactive mode cannot approve and exits with notice | Subprocess tests for valid/invalid/EOF/closed stdin; no auto-answer; screen-reader-friendly output |
| M3-5 | Complete reconnect/resync loop: SSE subscribe-first, snapshot, replay buffer, dedupe; events lost gap detection/notice; pending permission list revalidated; prompts never auto-resent | Fake-server tests for stream drop mid-turn, restart, lost reply, prompt POST timeout with accepted prompt; manual live OpenCode restart test |
| M3-6 | F4 interrupt confirmation dialog (Continue focused default; select Stop agent + Enter) wired to `POST /api/session/{id}/interrupt`; Esc never interrupts | Pilot tests for default/cancel/confirm; fake-server call count; manual live turn interruption |
| M3-7 | Quit confirmation when turn running or permission pending; Ctrl+Q quits without approving/rejecting; terminal restored and capture stopped | Tests for dialog paths and cleanup; manual check that pending request remains pending/visible to OpenCode client |
| M3-8 | Form/question event handling: detect, block new prompts, show explicit “answer in OpenCode TUI” notice; refresh/clear on resolution; never auto-answer | Fixture tests + live benign form check if available; documented limitation in README/help |
| M3-9 | Error/notice states and recovery actions: OpenCode down/auth/version, SSE lost, permission unresolved, form pending, reconnecting strip, session ended | UI tests for each state; manual target scenarios; hints use actual configured keys |
| M3-10 | Preflight/setup diagnostics (`F1` help + diagnostics): show key map, engine/device info, OpenCode URL/version, log path; never show password | Tests assert secret not present in rendered output/log; manual verification |

**Exit criteria:** With a harmless ask rule, live `once` and `reject` decisions work only after explicit selection + Enter; voice cannot answer; another client can resolve; disconnects/timeouts fail closed; interrupts and quits are deliberate; no duplicate prompts; forms produce a clear safe limitation.

## 7. M4 — Hardening, performance sign-off, and MVP release

| ID | Task | Verification |
|---|---|---|
| M4-1 | Full visual/accessibility pass: 80×24, wider terminals, `NO_COLOR`, `--plain`, non-TTY, `TERM=dumb`, `--reduced-motion`, ASCII fallback set, long commands/wrapping, contrast check | `docs/DESIGN_SYSTEM.md` §8–9 checklist; Windows Narrator plain-mode pass; no clipped hints; no color-only meaning |
| M4-2 | Security review: sanitizer across all text paths, no Rich markup injection, loopback enforcement, no password/log/token leakage, no shell execution/shell-out with user text, no auto-approve paths, idle/capture indicators, no raw audio writes | Code review + tests for log redaction/secret handling/escape sequences; grep audit for forbidden flags/endpoints; manual privacy check of temp/cache/log dirs |
| M4-3 | Data-lifecycle verification: zeroed/dropped audio buffers after use/cancel; no temp WAV/audio files; no transcript/content logs; config/log/model directories documented | Instrumented run or file-system audit before/after a full turn; tests around logging; docs list all files created |
| M4-4 | Error-flow completion: mic missing/busy/privacy denied, output device lost, model corrupt/missing/OOM, TTS failure, agent/provider error, auth failure, version mismatch, drop during reply | Manual/simulated matrix; every error names problem + next action; no crash/unhandled traceback in UI |
| M4-5 | Run repeatable performance benchmark on target: cold/warm start, idle CPU/RSS, STT latency, first audio, stop-to-silence, peak working set; compare with G4 gates; optimize or apply approved fallback | Results recorded in `docs/VALIDATION.md` or `docs/PERFORMANCE.md`; gate pass/fail and chosen tier documented |
| M4-6 | Model/setup UX: preflight guidance, explicit install/verify command, checksum failure recovery, offline run; size/download explained; no automatic model fetch | Manual clean-user simulation on target; docs match commands/output |
| M4-7 | Packaging/install path: pinned dependencies, wheel build or source install via isolated env, entry point, no models/secrets/logs/planning in artifact; include LICENSE/NOTICE/third-party notices per G2 | Build artifact inspect; fresh venv install + launch on target; license inventory complete; no committed secrets |
| M4-8 | Documentation: README (what it is, prerequisites incl. OpenCode V2, quickstart, key map, permissions model, privacy, cost, known limitations, troubleshooting), CONTRIBUTING if desired, ADRs, design/architecture evaluated against implementation | New-user walkthrough on target from README only; all placeholders removed; limitation list includes forms/no always/no streamed TTS/no extra adapters |
| M4-9 | Final acceptance test matrix mapped to PRODUCT §6, ARCHITECTURE failure table, `docs/DESIGN_SYSTEM.md` §8–9; fix defects and re-run | All acceptance items checked and evidenced; unresolved issues listed and accepted by user |
| M4-10 | Release candidate review: confirm no paid/network speech dependencies, no Windows elevation needed, no surprise startup actions, check git status/artifacts; tag/release only with explicit user instruction | Clean status; release checklist signed off in review; no unapproved commit/release/publish |

**Exit criteria:** All MVP acceptance criteria pass on the target laptop; measured gates pass or an approved fallback is documented; security/privacy/licensing/accessibility checks complete; README enables repeatable use; release candidate approved by the user.

## 8. Definition of Done (every task)

- Change is small, reviewable, and within MVP scope.
- Automated tests cover new behavior and failure paths; no skipped tests without a documented reason.
- UI/audio changes include a manual Windows check (pilot tests don't prove hardware behavior).
- New user-facing text is sanitized and follows DESIGN_SYSTEM microcopy/accessibility rules.
- No secrets, prompts, replies, transcripts, audio, models, or logs added to git or logs.
- Docs/ADRs updated when behavior, keys, dependencies, models, or gates change.
- Lint/type checks and full local test suite pass before moving on.
- Commits occur only when the user requests them.

## 9. Post-MVP backlog (ordered for review, not commitments)

1. **Streamed TTS during agent response** (sentence-level chunks, optional barge-in) after measuring UX benefit.
2. **Single-executable/installer packaging** after LGPL/GPL obligations (pynput, Piper/espeak) are reviewed; source install is the initial path.
3. **`Always allow` for a request** with explicit two-step confirmation and a prominent “saved to this project” warning, if users still want it after trying the TUI path.
4. **Structured forms** in TermChime once V2 form semantics are stable and tested.
5. **Additional agent adapters** behind `AgentAdapter` (Claude Code, Codex, etc.) — only after OpenCode path is solid.
6. **Optional local review/learning journal** (explicit opt-in, retention controls, no raw audio) linking decisions/preferences across sessions.
7. **Global hold-to-talk** via optional separately installed `pynput` (LGPL, elevation caveats).
8. **Signal Tape / compact diagnostic view** and tool-step expansion.
9. **Multilingual speech** and code-switching after `.en`-only baseline is validated.
10. **Model comparison UI / tuning** if D-1 shows users need to switch tiers often.

## 10. Explicitly not planned unless scope changes

- Paid cloud speech, paid orchestration, or automatic paid fallback.
- Always-on wake-word listening or cloud voice in the MVP.
- Direct OpenCode database access, terminal scraping, or PTY injection.
- Automatic permission approval, permissive config injection, or voice-only approvals.
- Web/GUI dashboard, mobile app, multi-user service, or hosted backend.
- Bundling OpenCode or model weights in the package by default.

## 11. Risk checkpoints

| Checkpoint | Stop and ask if… |
|---|---|
| After D-1a | V2 discovery/auth/event/permission flow is unreliable, needs disruptive install, or live behavior contradicts fixtures |
| After D-1b | Approved speech stack misses memory/latency gates badly or has no workable fallback on the target |
| After D-1d | Install/model/license path is not reproducible or conflicts with the chosen license |
| During M1 | Streaming/idempotency/resync cannot prevent duplicate prompts or unsafe permission behavior |
| During M3 | Any ambiguity permits an approval without fresh explicit keyboard selection + Enter, or any auto-retry of a permission decision |
| Before release | Any acceptance criterion or confirmed gate fails without an approved scope/fallback decision |
