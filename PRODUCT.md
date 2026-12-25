# TermChime — Product Definition

> **Status:** Draft for approval · **Date:** 2026-12-24
> **Source brief:** `TermChime_Project_Brief (3).md`
> **Phase:** Project initiation only. No application code, project scaffold, dependency install, or commit has been made.

## 1. Product summary

**TermChime is a lightweight, local-first voice layer for terminal AI coding agents.** It lets a developer speak an instruction, review the transcript before sending it, watch the agent work in text, and hear a concise spoken version of the reply — while the coding agent keeps ownership of the session, tools, diffs, and permissions.

TermChime is **not** a coding agent and does not wrap or replace OpenCode's coding capabilities. It is a voice front-end that connects to an existing OpenCode session through OpenCode's supported server interface.

Example:

> **Developer (voice):** "Let's work on the availability feature. Read my engineering standard and propose a plan."
>
> **Agent (text + voice):** "I have identified three tasks. The first is to define the data model for recurring availability."
>
> **Developer (voice):** "Explain why you chose that model before we proceed."

## 2. User and problem

**Target user:** a developer who already uses a terminal coding agent locally and wants to discuss, explore, and review work by voice without giving up visible code, diffs, written transcripts, or approval control.

**Problem:** talking through a codebase with a terminal agent currently means typing long prompts and reading long terminal responses. Existing voice projects either require paid cloud speech, are Linux-first or heavy on RAM, or are not centered on a shared OpenCode session and explicit approval handling.

**Confirmed from brief**

- Windows-first; portability to macOS/Linux should stay possible.
- Local-first and free of paid services.
- Terminal interface only for the MVP; no web framework or graphical design system.
- The agent remains visible in text; voice is an additional channel, not a replacement for written output.
- The agent's permission boundaries must never be bypassed.

**Assumptions to confirm during spikes**

- A single developer uses one local TermChime process and one OpenCode session at a time.
- The developer has a working microphone, speakers/headphones, Python 3.12, and an OpenCode V2 installation (the installed V1-to-V2 upgrade is OD-1).
- English is the first supported spoken language; technical vocabulary such as file names and CLI flags may need prompt hints.
- The target performance machine is the available HP Pavilion x360: Intel Core i5-1135G7 (4 cores/8 threads), 8 GB RAM, Windows 11. Published benchmarks from other machines are evidence, not proof for this laptop.

## 3. Value and differentiation

The research found no reviewed project that is a low-memory, Windows-first, local voice layer for a shared OpenCode session:

| Reference | What it proves | Gap TermChime addresses |
|---|---|---|
| **Parlar** | Local continuous voice with endpointing and barge-in; native agent sessions through hooks/MCP | Active conversation memory was measured around 1.4 GB on a fast machine; OpenCode support is newer than its latest release; no approval relay or learning loop |
| **OpenMimir** | Multi-agent session reuse and a strict "destructive actions need a screen confirmation" safety tier | Voice is cloud-only OpenAI WebRTC (about `$0.05/min`); dormant since October 2026; Codex approvals unsupported |
| **Fono** | Broad local speech stack, on-demand models, calibration data, text-only fallback | GPL-3.0-only, Linux-first with experimental Windows support; mostly agent-initiated MCP tools rather than one shared continuous terminal conversation |

**Product opportunity:** be the simplest reliable Windows-first voice front-end that keeps the coding agent as the brain, stays light enough for an 8 GB laptop, shows every action in text, requires explicit approval, and leaves room for a local conversation/review learning loop later.

## 4. Intended first release (MVP)

### In scope

1. **One agent integration:** OpenCode V2 via its local HTTP/SSE server API (see open decision OD-1 about the installed V1 CLI).
2. **Voice input (toggle-to-talk):** press a terminal key to start and again to stop recording; in-memory capture; local speech-to-text; transcript shown for confirmation before sending.
3. **Spoken responses:** local text-to-speech of a concise, sanitized spoken projection of the assistant's reply; full written reply remains on screen.
4. **Conversation continuity:** attach to an existing OpenCode session in the current project directory or create a new one; OpenCode owns message history.
5. **Visible states:** clear `READY`, `LISTENING`, `TRANSCRIBING`, `READY TO SEND`, `THINKING`, `SPEAKING`, `APPROVAL REQUIRED`, `MUTED`, and `ERROR` states, always with text labels and non-color indicators.
6. **Explicit permission relay:** show OpenCode permission requests and reply only after an explicit keyboard choice; never auto-approve; voice cannot approve.
7. **Cancellation and recovery:** stop/cancel local recording or speech immediately; abort an agent run only through a deliberate control; reconnect and resync after OpenCode disconnects.
8. **Lightweight operation:** measure CPU, memory, and latency on the target laptop; models load lazily, stay local, and are downloaded only with the user's action.
9. **Basic setup and diagnostics:** one command to launch, a clear preflight check (audio devices, models, OpenCode connection/version), and error messages with next steps.

### Out of scope for the MVP

- Additional coding-agent adapters (Claude Code, Codex, etc.).
- Hands-free/wake-word listening, continuous voice activity detection, or barge-in during speech.
- Cloud or paid speech providers and any automatic paid fallback.
- Voice-guided diff/code review, richer status notifications, or a persistent review/learning journal.
- Storing raw microphone audio or a separate transcript database.
- Structured OpenCode `form` answering — the MVP must not silently answer or ignore a blocking form; this is a documented limitation and may be addressed after the core loop.
- Installing or upgrading OpenCode itself; TermChime documents the prerequisite and fails clearly if unavailable.
- GUI, web UI, mobile, multi-user hosting, or a hosted backend.
- Packaging as a signed single executable in the first release; source + isolated Python environment is the initial distribution path.

## 5. Requirements

### Functional

- **FR-1 Connect:** resolve a local OpenCode V2 server via explicit configuration or the service registration file; authenticate with Basic auth; verify `/api/info` version before enabling prompts.
- **FR-2 Session:** select/create an OpenCode session for the current project directory; show session title/ID; reuse the same session across turns.
- **FR-3 Capture:** record only after an explicit user action; display elapsed time; enforce a max utterance length; discard on cancel; keep audio in memory.
- **FR-4 Transcribe:** run local STT with optional project glossary hinting; display transcript; require `Enter` to send, with re-record/edit/discard options.
- **FR-5 Send:** submit prompt text to OpenCode idempotently; show user message; display streamed assistant text; reflect tool activity/status without inventing content.
- **FR-6 Speak:** convert only assistant prose into a concise spoken form; skip code blocks, raw diffs, paths where impractical, and tool logs; keep the complete text on screen; offer a way to stop or mute.
- **FR-7 Permissions:** render pending permission requests from events and resync; display action, resources, save patterns, session, and relevant metadata; support explicit keyboard `Allow once` and `Reject`; treat replies from another client as authoritative.
- **FR-8 Cancel/recover:** `Esc` stops local recording/speech; a separate deliberate control interrupts the agent; reconnect SSE with backoff and resync messages/permissions; never duplicate an already-sent prompt because of a reconnect.
- **FR-9 Accessibility:** full keyboard operation; `NO_COLOR` respected; plain line-mode output for screen readers/redirected terminals; no information conveyed by color or motion alone.
- **FR-10 Diagnostics:** show actionable error states for microphone permission/device, missing models, model download failure, OpenCode unavailable/version mismatch/auth failure, event stream loss, and agent/provider errors.

### Safety and privacy

- OpenCode evaluates all permission rules. TermChime never calls auto-approve flags, never injects permissive rules, never enables tools, and never replies to a permission request without a fresh explicit keyboard decision.
- Voice input, transcripts of speech, or a spoken "yes" cannot approve an action. The approval surface is keyboard-only and clearly labelled.
- No raw audio written to disk by default; clear in-memory buffers after transcription; no microphone capture until the user starts it; visible capture indicator.
- Do not log prompts, replies, transcripts, permission payloads, or the OpenCode password. Log only metadata needed for diagnosis.
- Bind only to local OpenCode; never enable mDNS/LAN exposure. Treat the OpenCode password as a secret.
- The optional `Always allow` reply is **not** part of the MVP because OpenCode V2 saves durable project-scoped approvals; that choice stays in the OpenCode TUI for now.

### Cost

- No paid speech API, subscription, inference credit, mandatory billing account, free trial, hosted database, or required backend.
- Every runtime component must be local-free or an optional existing free tier with a documented no-cost fallback; see `ARCHITECTURE.md` §9.
- Free model-provider quotas for the coding agent can change or run out. TermChime detects the error, shows it, and pauses; it never switches silently to a paid model.

### Performance hypotheses to validate on the target laptop

These are provisional gates, not measured results. D-1 will confirm or adjust them before feature work.

| Measure | Provisional target |
|---|---|
| Idle app CPU after startup | ≤ 2% average on target laptop |
| Idle RSS before speech models load | ≤ 250 MB |
| End of speech → transcript shown (5–15 s utterance, warm model) | ≤ 4 s typical; ≤ 6 s worst case |
| Response complete → first spoken audio | ≤ 1.5 s |
| Mute/stop → silence | ≤ 300 ms |
| Working set with STT + TTS loaded | ≤ 2.5 GB (to leave room for OpenCode and Windows) |

If a gate fails, the first response is to downshift the model tier or choose the documented fallback — not to add a paid service.

## 6. Acceptance criteria for the MVP

1. On the target Windows laptop, a developer can launch TermChime in a project directory, see a successful preflight (audio, local models, OpenCode V2 connection/version), and reach `READY`.
2. With an existing OpenCode session selected (or a new session created), a spoken request produces a visible transcript before anything is sent; `R` re-records, `E` edits, `Esc` discards, `Enter` sends.
3. The prompt appears in OpenCode and TermChime under the same session ID; a follow-up turn in the same session has prior context because OpenCode retains it.
4. While OpenCode works, streamed assistant text is visible with a `THINKING` state; tool activity does not crash or desynchronize the UI.
5. On completion, TermChime speaks a short sanitized version of the reply, leaves the full written reply on screen, and never reads code blocks or tool output verbatim. `Esc` stops playback within the measured target; mute persists across turns.
6. When OpenCode asks permission, the request is shown with action/resources/metadata and a blocking approval panel. No voice phrase or automatic action approves it. Focus starts on `Reject`; the user selects a choice (`A` selects Allow once, `R` selects Reject, or arrows/Tab move focus) and `Enter` confirms it. A reply from another OpenCode client dismisses the panel; if TermChime is unsure of the decision outcome it fails closed and shows the uncertainty.
7. Killing/restarting the OpenCode server or losing the event stream shows `ERROR`/reconnecting, restores state after reconnect, and does not resend an already-accepted prompt.
8. No raw audio file is created during normal use (verified by checking the temp/config locations and instrumenting file writes). No password, transcript, or audio content appears in logs.
9. Plain line mode works with `NO_COLOR=1` and non-TTY output; every state and permission choice is operable from the keyboard and understandable without color.
10. Measured latency, CPU, and memory results on the i5-1135G7/8 GB laptop are recorded and compared with the provisional targets before release.

## 7. Post-MVP backlog (not requirements now)

- Additional agent adapters behind the same adapter interface.
- Hands-free conversation / optional VAD and barge-in.
- Sentence-streamed TTS during response generation.
- Voice-focused review mode (diff summaries, "explain this hunk", spoken follow-up review).
- Optional local review/learning journal linking decisions and preferences across sessions.
- `Always allow` with an explicit two-step expanded confirmation and clear "saved to project" warning.
- Structured form/question answering.
- Optional global hold-to-talk hotkey.
- Multilingual speech and code-switching.
- Per-user model selection/tier UI, offline model bundle/installer, single-executable packaging, macOS/Linux support.

## 8. Confirmed decisions, assumptions, and open questions

### Confirmed

- Product positioning, MVP scope, principles, and hard zero-paid-service constraint from the brief.
- Target Windows first; terminal UI only; OpenCode first; local-first speech; no raw audio retention; preserve native permissions.

### Open decisions requiring approval

- **OD-1 — OpenCode version:** Target **OpenCode V2** (recommended; current official docs and API) even though this machine currently has V1 `1.19.5`, or pin the MVP to the installed V1 line? Recommendation: V2 only, with a preflight that explains the required upgrade; V1 support is not in the MVP.
- **OD-2 — Project license and TTS:** Recommended **GPL-3.0-or-later** + Piper (best RAM/latency fit, voice is public domain). Alternative: permissive code license (MIT/Apache-2.0) with **Windows SAPI** as the clean zero-install TTS route. Kokoro-82M (Apache-2.0 weights) is heavier (~1.2–1.4 GB RAM estimate) and its `kokoro-onnx` path bundles GPL-licensed espeak-ng components, so consider it only after resolving that dependency. See `docs/decisions/0005-project-license.md`.
- **OD-3 — MVP speech engine confirmation:** Proposed STT is faster-whisper `small.en` int8 with `base.en` fallback; TTS/voice depends on OD-2. D-1 benchmarks decide final defaults.
- **OD-4 — Talk-key interaction:** Recommended toggle-to-talk (`F2` start, `F2` stop, `Esc` cancel; remappable) because stock Textual on Windows does not receive key-up events and `Ctrl+Space` can collide with IME/input-language switching. Hold-to-release/global hotkey is deferred.
- **OD-5 — MVP permission choices:** Recommended only `Allow once` and `Reject`; `Always allow` deferred to the OpenCode TUI. Confirm this narrower surface is acceptable.

### Other questions to settle before or during D-1

- Exact Windows path of OpenCode V2's service registration file and whether discovery works reliably when launched from PowerShell/Windows Terminal.
- Whether the target laptop's microphone device opens at 16 kHz directly or needs in-memory resampling.
- Final spoken-response length and truncation wording after a listening test on real replies.
- PyPI/GitHub package-name availability for `termchime` has not been checked yet.
