# TermChime — Consolidated Feature List

> **Status:** Derived from `PRODUCT.md` (scope/requirements) and `docs/ROADMAP.md` (sequencing/backlog). Source documents remain authoritative; update this file when they change.
> **Date:** 2026-12-24 · **Last updated:** 2026-12-24
> **Milestone legend:** 🟦 M1 (first spoken prompt) · 🟧 M2 (spoken reply) · 🟩 M3 (permissions/recovery) · 🟨 M4 (hardening/release) · ⬜ M0 (foundation) · ⏳ Post-MVP · ❌ Not planned

## 0. Progress tracker

**Status values** (used in every table below):

| Status | Meaning |
|---|---|
| ⬜ Not started | No work done |
| 🔵 In progress | Actively being worked on |
| ✅ Done | Implemented, tested, and verified per the Definition of Done (ROADMAP §8) |
| ⛔ Blocked | Cannot proceed; blocker noted in the row |
| ⏸️ Deferred | Postponed with a recorded reason |

**Overall:** 0 / 19 core features done · 0 / 9 M0 foundation items done · 0 / 9 milestones complete

**Update rule:** flip a row to ✅ only when its verification is passing (automated tests + required manual Windows check). Update the "Last updated" date and the counts above in the same edit.

## 1. Core MVP features

| ID | Feature | Description | Milestone | Status |
|---|---|---|---|---|
| F-01 | OpenCode V2 connection | Discover/configure local V2 server, Basic auth, `/api/info` version gate, loopback-only | 🟦 M1 | ⬜ Not started |
| F-02 | Session continuity | Select existing or create session in current project dir; reuse across turns; OpenCode owns history | 🟦 M1 | ⬜ Not started |
| F-03 | Toggle-to-talk capture | `F2` start/stop recording; in-memory audio only; elapsed time; max utterance length; `Esc` cancels | 🟦 M1 | ⬜ Not started |
| F-04 | Local transcription | Local STT (faster-whisper `small.en`/`base.en`), optional glossary hinting; lazy model load | 🟦 M1 | ⬜ Not started |
| F-05 | Transcript review | Show transcript before send: `Enter` send, `R` re-record, `E` edit, `Esc` discard — nothing sent without `Enter` | 🟦 M1 | ⬜ Not started |
| F-06 | Prompt send + streamed response | Idempotent prompt submission; streamed assistant text; tool activity lines without desync | 🟦 M1 | ⬜ Not started |
| F-07 | Visible state machine | `READY`, `LISTENING`, `TRANSCRIBING`, `READY TO SEND`, `THINKING`, `SPEAKING`, `APPROVAL REQUIRED`, `MUTED`, `ERROR` — text labels, non-color indicators | 🟦 M1 | ⬜ Not started |
| F-08 | Spoken responses | Concise sanitized TTS of assistant prose after turn completes; full text stays on screen; code/diffs/tool logs never read | 🟧 M2 | ⬜ Not started |
| F-09 | Speech sanitizer/projector | Markdown flattening, skip code blocks/diffs/tables/links, length cap, truncation cue | 🟧 M2 | ⬜ Not started |
| F-10 | Playback control | `Esc` stop speech ≤300 ms, `F3` mute/unmute persisted across turns; playback queue with cancel | 🟧 M2 | ⬜ Not started |
| F-11 | Permission relay (safe) | Render pending OpenCode permission requests; blocking panel; `Allow once` / `Reject` only via keyboard (`A`/`R` + `Enter`); voice can never approve; never auto-approve | 🟩 M3 | ⬜ Not started |
| F-12 | Cross-client permission handling | Reply from another client is authoritative; unsure outcome fails closed | 🟩 M3 | ⬜ Not started |
| F-13 | Cancel and recovery | `Esc` stops local recording/speech; deliberate control (`F4` confirm) interrupts agent; SSE reconnect with backoff + resync; prompts never duplicated | 🟩 M3 | ⬜ Not started |
| F-14 | Form limitation (safe) | Detect structured forms, block new prompts, direct user to OpenCode TUI; never auto-answer | 🟩 M3 | ⬜ Not started |
| F-15 | Preflight diagnostics | One-command launch; check audio devices, models, OpenCode reachability/version; actionable errors with next steps | 🟦 M1 (basic) / 🟩 M3 (`F1` help + diagnostics) | ⬜ Not started |
| F-16 | Plain line / accessibility mode | Full keyboard operation, `NO_COLOR`, `--plain` line mode, screen-reader-safe output, no color/motion-only meaning | 🟦 M1 (basic) / 🟨 M4 (full pass) | ⬜ Not started |
| F-17 | Model manager | Explicit install command for pinned STT/TTS models (URL + SHA-256, consent, atomic install); offline start; no mid-turn downloads | 🟦 M1 | ⬜ Not started |
| F-18 | Lightweight performance | Idle CPU ≤2%, idle RSS ≤250 MB, STT→transcript ≤4 s, first audio ≤1.5 s, combined working set ≤2.5 GB on target laptop | 🟨 M4 (measured sign-off) | ⬜ Not started |
| F-19 | Privacy by design | No raw audio to disk; buffers cleared after use; no prompts/transcripts/passwords in logs (metadata only) | ⬜ M0 (redaction) / 🟨 M4 (audit) | ⬜ Not started |

## 2. Foundation (M0, no user-facing features)

| ID | Item | Status |
|---|---|---|
| M0-a | Git repo init, license file, `.gitignore` for venv/models/logs/secrets | ⬜ Not started |
| M0-b | `pyproject.toml`, Python 3.12, console entry point, pinned deps | ⬜ Not started |
| M0-c | Test harness: pytest, lint/type-check, Textual pilot helper | ⬜ Not started |
| M0-d | Config module (`%APPDATA%\TermChime\config.toml`) with validation | ⬜ Not started |
| M0-e | Metadata-only logging with redaction filter | ⬜ Not started |
| M0-f | Terminal sanitizer utility (Rich/ANSI/OSC/Unicode hostile text) | ⬜ Not started |
| M0-g | Domain models + pure state reducer | ⬜ Not started |
| M0-h | OpenCode contract fixtures + fake SSE server for tests | ⬜ Not started |
| M0-i | ADRs finalized; `docs/VALIDATION.md` with D-1 evidence | ⬜ Not started |

## 3. Delivery milestones

| Milestone | Theme | Key outcomes | Status |
|---|---|---|---|
| D-1a | OpenCode V2 reality check | Prove discovery/auth/events/permissions/idempotency on Windows | ⬜ Not started |
| D-1b | Speech benchmark | Choose STT/TTS tiers against performance gates | ⬜ Not started |
| D-1c | Textual + audio spike | Prove TUI interaction/threading on Windows Terminal | ⬜ Not started |
| D-1d | Install/offline path | Reproducible isolated install + offline model run | ⬜ Not started |
| M0 | Foundation | Tested boundaries, fake server, sanitizer — no features | ⬜ Not started |
| M1 | First spoken prompt | F2 → speak → review → send → streamed text response | ⬜ Not started |
| M2 | Spoken reply | Sanitized TTS after turn; instant stop/mute | ⬜ Not started |
| M3 | Permissions & recovery | Safe approval relay, reconnect, interrupt, forms | ⬜ Not started |
| M4 | Hardening & release | A11y, security/privacy audit, perf sign-off, docs, RC | ⬜ Not started |

## 4. Post-MVP backlog (ordered, not commitments)

1. Streamed TTS during response (sentence chunks, optional barge-in)
2. Single-executable/installer packaging
3. `Always allow` with two-step confirmation + "saved to project" warning
4. Structured form/question answering
5. Additional agent adapters (Claude Code, Codex, etc.)
6. Optional local review/learning journal (opt-in, no raw audio)
7. Global hold-to-talk hotkey (optional `pynput`)
8. Signal Tape diagnostic view / tool-step expansion
9. Multilingual speech and code-switching
10. Model comparison UI / tier tuning
11. Hands-free VAD / wake word / barge-in
12. Voice-focused review mode (diff summaries, "explain this hunk")
13. macOS/Linux support

## 5. Explicitly not planned (unless scope changes)

- Paid cloud speech or automatic paid fallback of any kind
- Always-on listening / cloud voice in the MVP
- Direct OpenCode database access, terminal scraping, PTY injection
- Auto-approve permissions, permissive rule injection, voice-only approvals
- Web/GUI dashboard, mobile, multi-user, hosted backend
- Bundling OpenCode or model weights in the package
- Storing raw microphone audio or a separate transcript database
