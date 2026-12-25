# TermChime

**A lightweight, local-first voice layer for terminal AI coding agents.**

Speak an instruction, review the transcript before it is sent, watch the agent work in text, and hear a concise spoken version of the reply — while the coding agent keeps full ownership of the session, tools, diffs, and permissions.

> **Project status: design & validation — no application code yet.**
> TermChime is currently documentation-only (`PRODUCT.md`, `ARCHITECTURE.md`, `docs/`). The implementation is sequenced in [`docs/ROADMAP.md`](docs/ROADMAP.md); feature tracking lives in [`docs/FEATURES.md`](docs/FEATURES.md). This README will be updated as milestones land.

```text
Developer (voice):   "Let's work on the availability feature. Read my
                     engineering standard and propose a plan."

Agent (text + voice):"I have identified three tasks. The first is to define
                     the data model for recurring availability."

Developer (voice):   "Explain why you chose that model before we proceed."
```

## Why TermChime

Talking through a codebase with a terminal agent means typing long prompts and reading long terminal responses. Existing voice projects either require paid cloud speech, are Linux-first or heavy on RAM, or are not centered on a shared agent session with explicit approval handling.

TermChime is:

- **Local-first and free** — no paid speech APIs, no subscriptions, no telemetry, no silent fallback to a billed provider.
- **Windows-first** — designed and measured on a modest laptop (Intel Core i5-1135G7, 8 GB RAM), with portability to macOS/Linux kept possible.
- **Terminal-only** — a Textual TUI; no web framework, no GUI, no daemon.
- **Text remains first-class** — voice is an additional channel, never a replacement for the visible transcript, diffs, or written reply.
- **Permission-safe** — OpenCode remains the authority for every approval. TermChime never auto-approves, never injects permissive rules, and voice can never approve an action.

TermChime is **not** a coding agent. It does not wrap, replace, or reimplement OpenCode's capabilities — it is a voice front-end connected through OpenCode's supported server interface.

## Features (MVP)

| | Capability |
|---|---|
| 🎙️ **Toggle-to-talk input** | Press `F2` to start and stop recording; audio stays in memory; local speech-to-text; the transcript is shown for confirmation *before* anything is sent |
| 🔊 **Spoken responses** | A concise, sanitized spoken projection of the assistant's reply via local TTS; the full written reply stays on screen; code blocks and diffs are never read aloud |
| 💬 **Conversation continuity** | Attach to an existing OpenCode session in the current project directory or create a new one; OpenCode owns the message history |
| 📟 **Visible states** | `READY`, `LISTENING`, `TRANSCRIBING`, `READY TO SEND`, `THINKING`, `SPEAKING`, `APPROVAL REQUIRED`, `MUTED`, `ERROR` — always with text labels, never color alone |
| 🔐 **Explicit permission relay** | Pending OpenCode permission requests appear as a blocking panel; only an explicit keyboard choice replies; **voice cannot approve** |
| ⏹️ **Cancellation & recovery** | `Esc` stops local recording or speech immediately; a deliberate `F4` control interrupts the agent; automatic reconnect with resync after a disconnect — never a duplicated prompt |
| 🪶 **Lightweight operation** | Models load lazily, run locally, and are downloaded only with your action; CPU/memory/latency are measured on the target laptop |
| 🩺 **Setup & diagnostics** | One command to launch, a clear preflight check (audio devices, models, OpenCode connection/version), and error messages with next steps |

The full, tracked feature list — including post-MVP backlog and explicit non-goals — is in [`docs/FEATURES.md`](docs/FEATURES.md).

## How it works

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

**Turn flow:**

1. `F2` → `LISTENING` → `F2` → `TRANSCRIBING` (local STT, in-memory audio)
2. Transcript shown → `READY TO SEND` — `Enter` sends, `R` re-records, `E` edits, `Esc` discards. **Nothing is sent without `Enter`.**
3. Prompt submitted to OpenCode (idempotency key prevents duplicates) → `THINKING` with streamed text
4. Turn completes → a deterministic sanitizer projects the reply into a short spoken script → `SPEAKING` (Piper TTS) → `READY`
5. If OpenCode asks permission → blocking `APPROVAL REQUIRED` panel → keyboard-only `Allow once` / `Reject`

**Planned technology** (proposed in [`ARCHITECTURE.md`](ARCHITECTURE.md), pending validation spikes):

| Component | Choice | License |
|---|---|---|
| Runtime | Python 3.12 + `asyncio` | PSF |
| TUI | Textual + Rich | MIT |
| Audio I/O | `sounddevice` + NumPy (PortAudio) | MIT / BSD-3-Clause |
| Speech-to-text | `faster-whisper` (`small.en`, fallback `base.en`), int8 CPU | MIT |
| Text-to-speech | `piper-tts` + `en_US-ljspeech-medium` — *or* Windows SAPI, pending license decision | GPL-3.0-or-later / MIT |
| HTTP + SSE | `httpx` + a small SSE line parser | BSD-3-Clause |
| Agent | **OpenCode V2** — user-managed, never bundled | MIT |

## Key map (planned)

| Key | Action |
|---|---|
| `F2` | Toggle recording (start / stop) — remappable |
| `Enter` | Send the reviewed transcript |
| `R` / `E` / `Esc` | Re-record / edit / discard the transcript |
| `F3` | Mute / unmute spoken output (persists) |
| `Esc` | Stop speech or cancel local capture — *never* interrupts the agent, *never* dismisses a permission |
| `F4` | Interrupt the agent (confirmation dialog) |
| `A` + `Enter` | Approve a permission — **Allow once** |
| `R` + `Enter` | Reject a permission (focus starts on Reject) |
| `F1` | Help / diagnostics |

## Safety and permissions

OpenCode evaluates every permission rule. TermChime's only write path is replying to an already-issued pending request.

- **Never auto-approve.** No auto-approve flags, no injected permissive rules, no enabled tools, no timeout approvals.
- **Voice cannot approve.** Approvals are keyboard-only, explicitly labelled ("Voice cannot approve"), and require selecting a choice + `Enter`.
- **Focus starts on `Reject`**, so a reflexive `Enter` cannot approve.
- **`Allow once` and `Reject` only** — `Always allow` is deferred to OpenCode's own TUI because V2 saves durable project-scoped approvals.
- **Fail closed.** If the outcome of a reply is ambiguous (timeout/disconnect), TermChime shows uncertainty and requires a fresh explicit choice.
- **Another client wins.** A reply from a different OpenCode client dismisses the panel immediately.
- **No shell execution.** TermChime never runs commands, applies patches, or touches project files. OpenCode alone runs tools.
- **Loopback only.** Non-loopback OpenCode URLs are refused; the password is never logged.

## Privacy

| Data | Retention by TermChime |
|---|---|
| Sessions, messages, tool calls, diffs, permissions | Not persisted — displayed only (owned by OpenCode) |
| Provider credentials | Never accessed or stored |
| Microphone audio | Process RAM only; discarded immediately after transcription; **never written to disk** |
| TTS audio chunks | Process RAM only; played and dropped |
| Preferences (mute, keys, server URL, model paths) | `%APPDATA%\TermChime\config.toml` — non-sensitive |
| Downloaded models | `%LOCALAPPDATA%\TermChime\models\` — pinned revisions with SHA-256 |
| Logs | `%LOCALAPPDATA%\TermChime\logs\` — rotated, **metadata only** (timings, error codes, event counts); no prompts, replies, transcripts, commands, or passwords |

No telemetry. No transcript database. No microphone capture until you start it — with a visible capture indicator.

## Cost

**Zero at runtime.** Every component is local and free:

- Speech models are free downloads (~550 MB total) and run offline after install.
- OpenCode is free and local; your existing model/provider configuration is yours — if it's free-tier or local, TermChime adds no cost. If your provider fails or its quota runs out, TermChime shows the error and pauses; **it never switches silently to a paid model.**
- No paid speech API, subscription, inference credit, billing account, hosted database, or backend — ever.

## Requirements (planned)

- **OS:** Windows 11 (target); macOS/Linux possible later
- **Python:** 3.12+
- **OpenCode:** a running local **V2** server (V1 is not supported in the MVP; a preflight check explains any required upgrade)
- **Hardware:** a working microphone and speakers/headphones
- **Disk:** ~550 MB for speech models (installed explicitly, with checksum verification)
- **RAM:** target is an 8 GB machine alongside OpenCode — models load lazily

## Installation

> ⚠️ Not available yet. Until M1 lands there is nothing to install. The planned path:

```bash
# Planned quickstart — not yet functional
git clone https://github.com/ProsperOjonimi/termchime.git
cd termchime
uv sync                      # isolated environment, pinned dependencies
uv run terminchime models install   # explicit, consent-based model download
uv run terminchime           # preflight → READY
```

Models are never downloaded automatically mid-conversation; installation is always an explicit, consented step with pinned URLs and SHA-256 verification.

## Repository layout

```text
TermChime/
├── PRODUCT.md               # Product definition, requirements, acceptance criteria
├── ARCHITECTURE.md          # Proposed architecture, interfaces, failure handling
├── README.md
├── docs/
│   ├── ROADMAP.md           # Decision gates, validation spikes (D-1), milestones M0–M4
│   ├── FEATURES.md          # Consolidated feature list with status tracking
│   ├── DESIGN_SYSTEM.md     # "Chime Rail" TUI design and accessibility rules
│   ├── RESEARCH.md          # Reference-project and ecosystem research
│   └── decisions/           # ADRs (0001–0006)
├── src/terminchime/         # (planned) application code
└── tests/                   # (planned) unit, contract, and UI tests
```

## Roadmap

Detailed in [`docs/ROADMAP.md`](docs/ROADMAP.md):

| Phase | Theme |
|---|---|
| **Gates G0–G3** | Approve product scope, OpenCode V2 target, license/TTS choice, interaction defaults |
| **D-1** | Timeboxed validation spikes: OpenCode V2 reality check, speech benchmark on target hardware, TUI/audio spike, install/offline path |
| **M0** | Foundation: repo scaffold, test harness, sanitizer, config, logging, fake OpenCode server |
| **M1** | Vertical slice: first spoken prompt (capture → transcript → send → streamed text) |
| **M2** | Spoken reply with instant stop/mute |
| **M3** | Permissions and recovery |
| **M4** | Hardening, performance sign-off, MVP release |

## Known limitations (MVP)

- Structured OpenCode `form`/question events are **not answerable** from TermChime — they are surfaced with a clear "answer in OpenCode TUI" notice.
- No `Always allow` — use OpenCode's TUI for durable approvals.
- English-only speech; technical vocabulary may need glossary hints.
- One agent adapter (OpenCode), one session, toggle-to-talk only — no wake word, no continuous listening, no barge-in.
- No sentence-streamed TTS during response generation (speaks after the turn completes).
- Source install only — no signed single executable in the first release.

## Documentation

| Document | Contents |
|---|---|
| [`PRODUCT.md`](PRODUCT.md) | Product definition, FR-1…FR-10 requirements, acceptance criteria |
| [`ARCHITECTURE.md`](ARCHITECTURE.md) | Components, adapter contract, state model, security, failure handling |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Gates, spikes, milestones, Definition of Done |
| [`docs/FEATURES.md`](docs/FEATURES.md) | Feature list with implementation status |
| [`docs/DESIGN_SYSTEM.md`](docs/DESIGN_SYSTEM.md) | TUI design, states, microcopy, accessibility |
| [`docs/decisions/`](docs/decisions/) | Architecture Decision Records |

## Contributing

TermChime is in the design/validation phase. Contributions of substance are best discussed first — open an issue describing the proposal. Once implementation begins:

- Read `PRODUCT.md` and `ARCHITECTURE.md` before touching code.
- Follow the roadmap's Definition of Done: small reviewable changes, tests that protect behavior, no secrets/audio/transcripts in commits.
- Never propose changes that weaken the permission model (auto-approve, voice approval, permissive rule injection) — those are hard non-goals.

## License

**Pending** — the license decision (GPL-3.0-or-later with Piper, vs a permissive license with Windows SAPI) is open decision **OD-2** in [`docs/decisions/0005-project-license.md`](docs/decisions/0005-project-license.md). A `LICENSE` file will be added when that gate is approved.

---

*Built for developers who want to talk through code with their terminal agent — without giving up visible diffs, written transcripts, or approval control.*
