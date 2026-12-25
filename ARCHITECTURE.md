# TermChime — Architecture Proposal

> **Status:** Draft for approval · **Date:** 2026-12-24
> **Related:** `PRODUCT.md`, `docs/RESEARCH.md`, `docs/decisions/`
> Nothing in this document authorizes implementation; the stack and key interfaces are proposals pending approval and D-1 validation spikes.

## 1. Context and goals

TermChime is a **single-user, local CLI process** that adds local voice input and spoken output to an existing OpenCode session. OpenCode remains the system of record for sessions, messages, tool execution, provider credentials, and permission policy.

Architecture priorities, in order:

1. **Never weaken agent safety.** Permission boundaries stay with OpenCode; approvals are explicit, keyboard-only, and fail closed.
2. **Fit an 8 GB Windows laptop.** Lean Python + terminal UI with locally running speech components (license determined by OD-2); speech models loaded lazily; measured rather than assumed.
3. **Keep a testable core.** Protocol adapter, speech projection, state reducer, and UI are independently replaceable and unit-testable.
4. **Preserve privacy.** No audio writes, no transcript database, no content logging.
5. **Stay free at runtime.** No paid services; no silent fallback to a billed provider.
6. **Remain small.** One adapter, one session, toggle-to-talk, final-response speech for the MVP.

```text
┌─────────────┐   mic / speakers   ┌──────────────────────────────┐
│  Developer  │◄──────────────────►│  TermChime (local Python)   │
│  terminal   │   keyboard, text   │  TUI · state · audio · STT  │
└─────────────┘                    │  projector · local TTS       │
                                   └───────┬──────────────┬───────┘
                                           │ loopback HTTP│ local models
                                           │ + Basic auth │ (on disk)
                                           │ + SSE        │
                                   ┌───────▼──────────────┴───────┐
                                   │  OpenCode V2 server (user-   │
                                   │  managed, loopback)          │
                                   │  sessions · tools · policies │
                                   └───────┬──────────────┬───────┘
                                           │              │
                                  ┌────────▼──────┐ ┌─────▼───────────┐
                                  │ Agent provider│ │ Project files & │
                                  │ (user-owned,  │ │ shell, governed │
                                  │ may be free   │ │ by OpenCode     │
                                  │ tier/local)   │ │ permissions     │
                                  └───────────────┘ └─────────────────┘
```

**Trust boundaries:** OpenCode and its permission engine are authoritative. TermChime is an unprivileged client. Terminal text, permission payloads, and model output received from OpenCode are treated as untrusted display data and sanitized. Provider access is whatever the user already configured with OpenCode; TermChime neither sees nor stores provider credentials.

## 2. Proposed runtime and dependencies

**Runtime:** Python `3.12` (target machine: `3.12.10`), async `asyncio`, installed in an isolated environment via `pip`/`pipx` or a source checkout venv. Entry point: `terminchime`. Distribution path for the first release: source plus Python package on PyPI if the name is available; a versioned wheel/source archive on GitHub as fallback. No admin install, daemon, web server, database, or cloud account.

**Why Python rather than Node:** the local speech ecosystem is stronger and lighter here (faster-whisper/CTranslate2, Piper, sounddevice). Node 22.18 on the target is below OpenTUI's Node `>=26.4` requirement, and Node audio packages were sparse or poorly maintained in research. Python `Textual` provides a modern async TUI at low footprint.

| Component | Proposed choice | Version evidence | License | Role |
|---|---|---|---|---|
| TUI | Textual + Rich (Textual dependency) | Textual `8.2.8` | MIT | Async terminal UI, keys, widgets, CSS, snapshots |
| Audio I/O | `sounddevice` + NumPy (already required by STT stack) | `0.5.6` | MIT / BSD-3-Clause | In-memory capture and playback via PortAudio |
| STT | `faster-whisper` + CTranslate2 | `1.2.1` / `4.9.4` | MIT | Local transcription, int8 CPU |
| STT model | `small.en`; fallback `base.en` | approx. 486 MB / smaller checkpoint | MIT (Whisper weights) | English default; tech-term accuracy vs speed/memory |
| TTS | `piper-tts` + `en_US-ljspeech-medium` voice | `1.9.2`; voice public domain | **GPL-3.0-or-later** engine | Low-latency local speech |
| HTTP/SSE | `httpx` async client + small SSE line parser | pin current release at foundation | BSD-3-Clause | OpenCode V2 requests and event stream |
| OpenCode V2 | `@opencode/cli` / server `2.6.7` at research time | client independent of npm package | MIT | Agent runtime; **user-managed, not bundled** |
| Stdlib | `asyncio`, `tomllib`, `json`, `dataclasses`, `getpass`, `logging`, `urllib.parse`, `pathlib` | Python 3.12 | PSF | Config, state, logging, typing |

Transitive dependencies (CTranslate2, PyAV, tokenizers, huggingface-hub, onnxruntime, NumPy, piper-phonemize/onnxruntime, etc.) must be inventoried with licenses during foundation. `sounddevice` requires a PortAudio binary, supplied in its wheel; verify on Windows in D-1.

**If OD-2 chooses the permissive route**, Piper is replaced behind the same `TtsEngine` interface by **Windows SAPI** (zero-install, `SAPI.SpVoice` COM via `pywin32` or a PowerShell process — implementation chosen in D-1). Kokoro-82M should not be treated as a clean permissive drop-in: its `kokoro-onnx` path depends on `espeakng-loader`, which bundles GPL espeak-ng components, and it is much heavier; reconsider it only after resolving that licensing and passing D-1b performance checks. The rest of the architecture is unaffected.

## 3. Component responsibilities

```text
src/terminchime/                 (proposed layout; not created yet)
  __main__.py                    entry point, --plain/--diagnose/--session flags
  app.py                         composition root, Textual app, lifecycle, shutdown
  config.py                      read config.toml / env; app paths; no secrets in logs
  domain/
    models.py                    Transcript, Turn, PermissionRequest, AgentInfo, ...
    state.py                     pure state reducer + events/effects
  adapters/
    base.py                      AgentAdapter protocol / normalized events
    opencode_v2/
      discovery.py               server URL + password discovery (loopback only)
      client.py                  HTTP calls, auth, SSE subscription, reconnect
      translate.py               OpenCode DTOs/events → normalized AgentEvent
  speech/
    stt.py                       SttEngine protocol + faster-whisper implementation
    tts.py                       TtsEngine protocol + Piper implementation
    playback.py                  chunk queue, generation token, immediate stop
    projector.py                 pure SpeechProjector (deterministic, no LLM)
    models.py                    model paths, install state, checksums
  audio/
    capture.py                   sounddevice input stream, in-memory buffer, resample
  ui/
    text.py                      sanitize untrusted text, Rich/markup escaping
    main_screen.py               conversation, status rail, review bar
    approval.py                  blocking permission panel
    plain.py                     line-oriented mode / NO_COLOR fallback
  diagnostics.py                 preflight, metadata-only logging, timing stats
tests/                           unit, fixtures, Textual snapshots, opt-in live tests
scripts/                         benchmark and manual verification helpers (later)
docs/                            approved planning documents and ADRs
```

### 3.1 `AgentAdapter` boundary (OpenCode V2 only in MVP)

The rest of the app knows only normalized domain types, not OpenCode JSON.

```python
class AgentAdapter(Protocol):
    async def connect(self) -> AgentInfo: ...
    async def create_session(self, directory: Path) -> SessionRef: ...
    async def get_session(self, session_id: str) -> SessionRef: ...
    async def list_messages(self, session_id: str, limit: int = 50) -> list[AgentMessage]: ...
    async def send_prompt(self, session_id: str, text: str, idempotency_key: str) -> None: ...
    async def interrupt(self, session_id: str) -> None: ...
    async def list_pending_permissions(self, directory: Path) -> list[PermissionRequest]: ...
    async def reply_permission(self, permission: PermissionRequest, decision: Literal["once", "reject"]) -> None: ...
    def events(self) -> AsyncIterator[AgentEvent]: ...
```

Normalized events: `ExecutionStarted`, `TextStarted/Delta/Ended`, `ToolUpdated`, `PermissionAsked/Replied`, `SessionIdle`, `ExecutionEnded(status)`, `StreamDisconnected`, `ProtocolError`. Unknown event types are ignored with a debug-level count, never crash the loop.

**OpenCode V2 mapping (validated against the downloaded OpenAPI document):**

| Operation | Call | Notes |
|---|---|---|
| Health/version | `GET /api/info` | Preflight; reject incompatible major/version explicitly |
| Create session | `POST /api/session` with `location.directory` | Session ID is the continuity handle |
| Prompt | `POST /api/session/{id}/prompt` | Body `{text, id}`; `id` is the idempotency key; prompt schema is text-only |
| Messages snapshot | `GET /api/session/{id}/message` | Returns user and assistant messages; assistant `content[]` distinguishes text, reasoning, tool |
| Interrupt agent | `POST /api/session/{id}/interrupt` | Deliberate user action only, never automatic |
| Events | `GET /api/event` | One global live-only SSE stream; client filters by session ID/location |
| Pending permissions | `GET /api/permission/request?location[directory]=...` | Used at startup, reconnect, and fallback resync |
| Permission reply | `POST /api/session/{id}/permission/{requestID}/reply` | `decision` restricted to `once` or `reject` for MVP |

Auth: HTTP Basic (`opencode` + server password). URL and credential source are configurable; password should come from OpenCode's shared credential/environment or an interactive prompt, not the repo. Only loopback URLs are accepted by default.

**Connection sequence (handles the live-only stream race):**

1. `GET /api/info` → verify supported OpenCode V2 version and capabilities.
2. Open the SSE connection first and buffer normalized events.
3. Snapshot pending permissions for the project directory and recent messages for the selected session.
4. Apply the snapshot, then replay buffered events with deduplication by durable sequence/event ID.
5. On disconnect: show non-blocking reconnect state, back off with jitter, and repeat subscribe → snapshot → replay. **Never resend a prompt** because of a reconnect. If a prompt POST result is ambiguous, resync messages using the same idempotency key before retrying.

While streaming, accumulate `TextStarted/Delta/Ended` by assistant message ID and ordinal; final `TextEnded` text and the message snapshot are authoritative for spoken projection. A turn is complete only on normalized execution completion/idle evidence, not merely an idle timeout.

**Discovery:** OpenCode V2 offers explicit server URL/port and a background-service registration mechanism. The exact Windows registration path/password field must be verified in D-1; until then, explicit URL + password source is the supported fallback. Discovery never scans the LAN. Standalone test servers use a dedicated temp directory/port during tests.

### 3.2 Speech projection (deterministic, no LLM)

`SpeechProjector.project(turn_text_blocks) -> SpokenPlan` is pure and unit-tested. It receives only finalized assistant prose content (never reasoning or tool payloads) and produces a short spoken script:

- Strip Markdown formatting while preserving readable prose and list lead-ins.
- Skip fenced code blocks, diff blocks, tables, and tool output. If there is no speakable prose, say: *"OpenCode finished. The details are on screen."*
- Replace URLs with "link on screen"; keep short inline code only when part of a spoken sentence.
- Cap length at roughly 4 sentences / 60–90 spoken words; truncate at a sentence boundary and add *"The rest is on screen."* Never imply the spoken version is complete when truncated.
- Never read permission requests, commands, diffs, or errors as if they were normal assistant prose. Errors are shown in the error state; optional short spoken notice ("There is an error on screen") is post-MVP.
- Default is speak only after the turn is done (MVP); sentence streaming is post-MVP. Default can be toggled off (muted) and persists in config.

### 3.3 Audio and speech pipeline

- **Capture:** only after the talk key (`F2` by default; remappable). Open a `sounddevice` input stream mono; prefer device-supported 16 kHz, otherwise capture at device rate and resample to 16 kHz float32 **in memory** (via PyAV's audio resampler or verified PortAudio conversion; choose in D-1). Enforce a maximum utterance (e.g., 60 s) to bound RAM and costs (zero). Buffer exists only until transcription completes, then is overwritten/dropped. No temp WAV files.
- **STT:** faster-whisper `WhisperModel("small.en", device="cpu", compute_type="int8")`, `vad_filter=True`, `beam_size=1`, loaded lazily in a worker thread on first transcription. Optional `initial_prompt` built from current project name and a small user glossary/config list. Transcription runs off the UI thread; only one request at a time. If load fails or memory pressure is excessive, offer/fallback `base.en`.
- **TTS:** Piper voice loaded lazily once. Synthesize per sentence/short chunk in a worker thread so first audio starts before the whole reply is synthesized. Playback via `sounddevice.OutputStream` at voice sample rate. An engine may instead own direct speaker output (e.g., SAPI); the `TtsEngine` boundary then exposes an equivalent immediate `stop()`. A playback **generation token** plus `sd.stop()`/stream abort (or engine cancel) guarantees that `Esc`/mute drops queued chunks immediately; stale synthesis results are discarded. Playback is asynchronous so the TUI stays responsive.
- **Model install:** explicit user-invoked step (e.g., `terminchime models install` / preflight prompt). Pins model revisions and verifies SHA-256 before use; download from official public model hosts only with user consent. Never auto-install during a conversation. Models live under `%LOCALAPPDATA%\TermChime\models\` and run offline after install.

### 3.4 State model

Separate **execution state** from the **permission overlay** to avoid losing where the turn was when a permission popup resolves.

```text
BOOT → READY
READY ──talk──► LISTENING ──talk/stop──► TRANSCRIBING ──► REVIEW
REVIEW ──Enter send──► THINKING ──turn done──► SPEAKING ──done──► READY
REVIEW ──R──► LISTENING   REVIEW ──E──► (inline edit)   REVIEW ──Esc──► READY
(REVIEW is displayed as READY TO SEND; saving an inline edit returns to REVIEW)
THINKING ──interrupt/error──► READY (text state shown)
SPEAKING ──Esc/mute──► READY
any operational state ──unrecoverable local error──► ERROR ──retry──► READY
PermissionOverlay: IDLE ⇄ APPROVAL REQUIRED (blocks new send; independent of execution)
```

Rules: one in-flight input capture/transcription at a time; no new recording while `TRANSCRIBING` or `APPROVAL REQUIRED`; `Esc` stops local microphone/speech or discards a draft, never interrupts agent execution, and does not dismiss the permission overlay; agent interrupt requires the separate `F4` confirmation dialog with visible label. Creating a new session is explicit, not an `Esc` side effect.

### 3.5 TUI and plain mode

Textual app with a single conversation screen, top identity/session bar, transcript, state rail/command bar, inline transcript review, and a double-border modal approval card. Full design is proposed in `docs/DESIGN_SYSTEM.md` (“Chime Rail”).

- Render conversation with selection-friendly text (user may want to copy code/diffs); preserve code blocks verbatim visually after sanitization; enable mouse selection/copy where terminal supports it.
- Treat all OpenCode content as untrusted: escape Rich markup, strip/escape ANSI/OSC/control sequences before rendering. Never construct terminal output by embedding raw strings into markup. Same sanitizer feeds plain mode and logs.
- `--plain`, non-TTY stdout, `TERM=dumb`, or `NO_COLOR` select a line-oriented renderer that prints state transitions and messages without cursor addressing or color. In plain mode keyboard approval remains available when interactive; when piped/non-interactive, TermChime never auto-approves and exits with a clear message instead of hanging on invisible input.
- Startup preflight runs before declaring `READY`: OS/terminal, OpenCode V2 reachable/auth, session selected, audio devices present, models installed. Problems are shown as actionable errors, not crashes.

## 4. Permission safety design

OpenCode owns permission evaluation. TermChime's only write path is replying to an already-issued pending request.

1. Requests arrive via `permission.asked` events and `GET /api/permission/request?location[directory]=...`; merge/dedupe by request ID. Show only requests for this project/session scope; never infer permissions from assistant prose.
2. The approval card shows trusted fields from the request: action/tool, resource/command/path, save patterns (if shown by OpenCode), session/message source, and request ID. Sanitize control characters; wrap long commands. Unknown fields are shown verbatim as data, clearly separated from UI labels.
3. Focus starts on **Reject**, so a reflexive `Enter` cannot approve. `A` selects Allow once, `R` selects Reject, or `Tab`/arrow keys move focus; `Enter` confirms the focused choice. There is no voice path, timeout, auto-selection, or remote answer; `Esc` does not dismiss the card. The card always displays "Voice cannot approve." The plain-mode renderer uses an equivalent typed-letter-plus-Enter prompt.
4. Submit reply once, disable buttons while awaiting result, then wait for `permission.replied` or refetch pending permissions. If the outcome is ambiguous (timeout/disconnect), fail closed: show "allow/reject not confirmed", resync, and require a fresh explicit choice if the request is still pending. Never auto-retry a decision. If `permission.replied` from another client arrives, dismiss immediately and do not reply.
5. `always` is intentionally absent from the MVP. Users who want durable approval use OpenCode's own TUI. TermChime never launches OpenCode with auto-approve flags, edits OpenCode config, or bypasses rules.
6. Pending permission overlay blocks sending new prompts. It is not cleared by `Esc`; only an explicit reply or authoritative resolution clears it. On shutdown with pending requests, show a clear notice (shutdown does not approve anything).

## 5. Data ownership, storage, and privacy

| Data | Owner / location | Retention by TermChime |
|---|---|---|
| Sessions, transcripts, tool calls, diffs, permissions | OpenCode | Not persisted; displayed only |
| Provider credentials and models | OpenCode / provider | Never accessed or stored |
| Microphone audio | TermChime process RAM | Discarded immediately after transcription; deleted on cancel; never written |
| TTS audio chunks | TermChime process RAM | Played/dropped; never written |
| Preferences (mute, voice on/off, key choice, server URL, model paths) | `%APPDATA%\TermChime\config.toml` | Persistent, non-sensitive |
| Downloaded speech models | `%LOCALAPPDATA%\TermChime\models\` | Persistent, sourced from pinned revisions with checksums |
| Operational logs | `%LOCALAPPDATA%\TermChime\logs\` | Rotated, metadata only (timings, error codes, event type counts); no prompts, replies, transcripts, commands, or passwords |
| Logs/config in repo | none | No secrets, audio, transcripts, or downloaded models in VCS |

No telemetry. Tracebacks are logged only with a content-redaction filter and opt-in debug flag; default user-facing errors show safe messages and a log path. `planning/` is local research scratch and will be ignored by VCS once implementation starts.

## 6. Failure handling

| Failure | Behavior |
|---|---|
| OpenCode not running / auth fails / wrong version | `ERROR` with exact remediation (start/upgrade OpenCode, check password source); no retry storm |
| SSE disconnects | Show reconnecting; backoff with jitter; re-subscribe and resync; keep visible conversation; never duplicate prompts |
| Permission reply times out | Fail closed, resync pending list, show unconfirmed; explicit user retry only if still pending |
| Mic missing/busy/permission denied | Actionable error (device selection hint, Windows microphone privacy path); no capture starts; conversation stays visible; `R` retries |
| STT model missing/corrupt/OOM | Do not crash; point to install command/checksum reset; offer smaller model after freeing memory |
| STT/transcribe failure | Error + retry/re-record; in-memory audio discarded; never send partial/empty transcript |
| TTS model missing/fails | Text continues normally; voice state shows unavailable; no auto-download mid-turn |
| Output device lost while speaking | Stop playback, report brief error, text remains |
| Agent/provider error or interrupt | Show error/interrupted status in text; do not speak fabricated success; allow next turn or reconnect |
| Form/question event | Display "structured question requires OpenCode TUI" notice and block new prompts until resolved/cancelled in OpenCode; exact handling confirmed in D-1 |
| Unexpected event/schema | Log event type/count only, ignore unknown type, keep running; surface protocol error if a required field is malformed |

## 7. Security and threat notes

- **Terminal injection:** all agent-originated text, tool output, permission fields, and STT transcripts pass through one sanitizer before rendering; never trust Rich markup; strip non-printing control sequences.
- **Loopback only:** refuse non-loopback OpenCode URLs in the MVP (explicit config override may be future). Do not log the password; prefer OpenCode's shared secret mechanism or prompt with hidden input.
- **No autonomous approval:** permission approval requires human keyboard input in an interactive session; `--plain` piped mode cannot approve; no timeouts approve; voice cannot approve.
- **No command execution:** TermChime never executes shell commands, applies patches, or touches project files beyond reading OpenCode metadata and its own config/model directories. OpenCode alone runs tools.
- **Model supply chain:** pin model revisions and verify SHA-256; only download after explicit consent; document model licenses/sources. Do not load arbitrary model directories without clear user direction.
- **Prompt/STT risk:** misrecognition is mitigated by mandatory transcript review; re-record/edit available. A spoken agent response cannot trigger actions or approvals.
- **Resource exhaustion:** cap utterance duration and TTS input length; truncate loaded history; single worker per model; friendly errors on OOM.

## 8. Test and verification strategy

- **Unit (fast, no hardware/network):** state reducer transitions; SpeechProjector cases (code-only, diff-only, mixed prose, long output, URLs/tables, markdown injection); untrusted-text sanitizer; SSE parser framing; OpenCode event translation; permission merge/race reducer; idempotency/dedup logic; config/paths; plain-mode renderer.
- **Contract:** fixtures from the OpenAPI schema and recorded synthetic SSE streams; optional live test against a **local test OpenCode V2 server** in a temp directory/port with a harmless ask-rule to verify real permission round trips. Never test auto-approval or destructive commands.
- **UI:** Textual `run_test`/snapshot coverage for key screens; accessibility checks (labels present, no color-only meaning, `NO_COLOR`, plain mode); manual keyboard-only pass.
- **Audio:** deterministic file-injected unit tests around projector/player queue with a fake output; real microphone/speaker checks are a manual checklist on Windows. Windows audio behavior is not assumed from Linux CI.
- **Performance:** a repeatable benchmark (scripted utterances/transcript, warm/cold load, first-audio, stop-to-silence, working set) run on the target laptop; results stored in validation notes, not committed as sensitive data.
- **Release gates:** PRODUCT.md §6 acceptance criteria + provisional performance gates, verified on target hardware.

## 9. Cost inventory and fallback

| Item | Runtime cost | Development/setup cost | If unavailable / limit hit | Paid fallback? |
|---|---|---|---|---|
| TermChime + Textual + Python libs | Free, local | Free, open source | Local source install | None |
| faster-whisper/Piper models | Free, local after download | Free download (approx. 550 MB) | User downloads separately/offline; fallback smaller/local engine | None |
| OpenCode server | Free, local (MIT) | Free install | User upgrades/starts it; TermChime errors clearly | None |
| Coding-agent model/provider | Depends on user's OpenCode config; must be free/local for project goal | Free tier or local model | Show provider error; pause. No silent provider switch | **Forbidden** |
| GitHub repo/releases/issues | Free for public repo | Free account | Local git bundle / other free host; release tarball | None required |
| PyPI package hosting | Free | Free account | Install from source/wheel on GitHub | None |
| GitHub Actions CI | Free tier for public repos, subject to change | Free account | Run local pytest/bench script; manual release checklist | None |
| Model download hosting (Hugging Face) | Free | Free account not required for public download | Manual download from allowed source, checksum verify | None |

Capability impact: if no free coding-agent model access exists in the user's OpenCode setup, TermChime cannot provide agent replies (text or voice) until the user configures a free/local model; the terminal UI, permissions and diagnostics still function. We will not add a paid speech provider to “fix” this.

## 10. Validation spikes (D-1) before foundation

Timeboxed, disposable research scripts outside the eventual production structure; record measured results and update decisions.

1. **D-1a OpenCode V2 reality check (highest risk):** after approval to upgrade/test, run an isolated local V2 server on a test port/directory; discover credentials; create/reuse session; send a prompt and consume events; kill/reconnect SSE; trigger a benign permission request and reply `once` and `reject`; verify `permission.replied`; check form behavior; measure overhead. Output: verified discovery path, version range, event payload fixtures, open issues. *Stop condition:* if V2 cannot be run/discovered reliably on Windows without disruptive changes, pause and present options (e.g., V1 target) instead of coding around it.
2. **D-1b Speech benchmark on the i5-1135G7/8 GB:** record 3–5 utterances (5–15 s, including technical terms); measure model download/install, cold/warm load, transcription time and memory; compare `small.en` vs `base.en`; compare Piper vs Windows SAPI per OD-2 for first-audio, stop-to-silence, peak RAM and perceived quality. Output: chosen defaults and confirmed/adjusted performance gates.
3. **D-1c Textual + audio I/O on Windows:** verify toggle key handling, sounddevice capture and playback inside/alongside Textual, Esc stops immediately, no UI freeze, plain mode/`NO_COLOR`. Output: audio configuration and threading approach.
4. **D-1d Packaging/model acquisition:** verify isolated install/run, pinned model download with checksum, offline start, license inventory. Output: foundation dependency pins and install path.

## 11. Risks and mitigations

| Risk | Likelihood/impact | Mitigation |
|---|---|---|
| OpenCode V2 API/behavior differs from OpenAPI docs or changes | Medium / high | D-1a first; adapter isolation; pin tested version; fail clear preflight; fixtures |
| Local OpenCode is V1 and upgrade disrupts user workflow | High / high | Explicit OD-1 approval; isolated test install/port where possible; do not touch user sessions/config until approved |
| Permission race/timeout leads to accidental approval | Low / critical | Fail closed; explicit keyboard only; no auto-retry; resync; no voice approval; `once`/`reject` only |
| 8 GB RAM pressure with OpenCode + models | Medium / high | Lazy load, tiers, single copies, streaming playback, measure; fallback base.en/SAPI |
| Piper GPL conflicts with desired license | Certain if Piper used / high | Decide OD-2 before coding; adapter boundary supports Windows SAPI as the clean permissive alternative |
| STT inaccuracies on tech terms | Medium / medium | Review-before-send, edit/re-record, glossary hint, test real terminology |
| Windows audio/mic privacy quirks | Medium / medium | D-1c; actionable errors; no hidden capture; manual checklist |
| Terminal escape/markup injection through agent text | Medium / high | Central sanitizer; no raw markup; tests |
| Model download is slow/large or host unavailable | Medium / low | Explicit install, size shown, manual download + checksum, smaller fallback |
| Free coding-agent tier changes | Medium / medium | Clearly user-owned; show error; no paid fallback; local model option user-configured |
| Scope creep beyond one adapter / one session | Medium / medium | MVP non-goals and ADRs; post-MVP backlog |

## 12. Proposed ADRs

- `docs/decisions/0001-python-textual-runtime.md`
- `docs/decisions/0002-opencode-v2-http-adapter.md`
- `docs/decisions/0003-local-speech-stack.md`
- `docs/decisions/0004-permission-safety.md`
- `docs/decisions/0005-project-license.md`
- `docs/decisions/0006-toggle-to-talk-mvp.md`
