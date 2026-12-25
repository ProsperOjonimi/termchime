# TermChime — Research Summary

> **Research/access date:** 2026-12-24 · **Status:** Desk research only; no packages installed and no runtime benchmarks run on the target laptop.
> Detailed working notes, raw evidence, and source lists are in `planning/research/` (local scratch; excluded from VCS later). This document is the decision-oriented summary.

## 1. Target environment observed locally

| Item | Observed value |
|---|---|
| Machine | HP Pavilion x360; Intel Core i5-1135G7, 4 cores / 8 threads; 8 GB RAM |
| OS / terminal | Windows 11 build `10.0.26300`; Windows Terminal `1.25.3551.0` |
| Python / pip | `3.12.10` / `25.0.1` |
| Node / npm | `22.18.0` / `10.9.3` |
| Git | `2.50.1.windows.1` |
| OpenCode CLI | `1.19.5` installed (V1 line); npm `opencode-ai` latest alias at `1.19.6`; current V2 release line at `2.6.7` |
| Not installed | `ffmpeg`, `uv`, Bun, PyInstaller |

No application dependencies were installed, no OpenCode server/session was started, and no user OpenCode config/data was modified during research.

## 2. Key findings and decisions

| Question | Finding | Proposed direction |
|---|---|---|
| Which OpenCode version/interface? | Local CLI is V1 `1.19.5`; official docs and new API are V2 (`2.6.7`). V1/V2 cannot normally be installed side by side. | **Target V2** through an isolated raw HTTP/SSE adapter; requires approval/upgrade (OD-1). |
| Which OpenCode transport? | V2 exposes HTTP + live-only SSE. No official Python SDK. Do not scrape terminal or drive `opencode run` for approvals. | `httpx` adapter for `/api/info`, sessions, prompts, messages, events, permissions. |
| Which runtime/TUI? | Python has the practical local audio stack; Textual is active and testable; Node 22 is below OpenTUI's required Node 26.4 and lacks a complete maintained audio stack. | Python 3.12 + Textual `8.2.8` + Rich; plain line-mode fallback. |
| Which STT? | faster-whisper `small.en` int8 offers the best researched accuracy/memory/latency balance; `base.en` is the lighter tier. | faster-whisper `1.2.1`, lazy load, `small.en` default, `base.en` fallback. |
| Which TTS? | Piper is fastest and lightest here, but engine is GPL-3.0-or-later. Windows SAPI is zero-install but legacy quality. Kokoro is heavier and its ONNX path bundles GPL espeak-ng components. | Piper + public-domain voice **if GPL is accepted**; otherwise Windows SAPI (OD-2). |
| Which input gesture? | Stock Textual on Windows does not deliver key-up events; hold-Space is unavailable in the recommended stack. | Toggle-to-talk for MVP; optional global hold hotkey deferred. |
| How to handle approvals? | OpenCode owns policy evaluation; a client sees pending asks and must reply. A voice "yes" is unsafe. | Explicit keyboard-only `Allow once` / `Reject`, fail closed, no `Always` in MVP. |
| What is the gap in existing projects? | No reviewed project is a Windows-first, 8 GB-friendly, local, terminal voice layer sharing one OpenCode session safely. | Agent-as-brain, lightweight local voice client, visible text, approval preservation. |

## 3. Reference projects

| Project | License / activity | Approach | Measured footprint (published) | What to borrow / avoid |
|---|---|---|---|---|
| [Parlar](https://github.com/agent-sh/parlar) | `MIT OR Apache-2.0`; v0.1.10 (2026-10-04), active | Local continuous voice via Rust; Silero VAD, echo cancellation, barge-in; MCP/hooks and newer OpenCode plugin | ~20 MB idle, ~1.4 GB active on Core Ultra 9 275HX; 1–2 s recognition; 0.3–0.5 s first audio | Borrow interaction semantics and session preservation. Avoid heavy resident full-duplex stack for 8 GB; OpenCode support newer than latest release |
| [OpenMimir](https://github.com/openmimir/openmimir) | MIT; v0.5.0 (2026-10-19), no commits for ~2 months at research date | Cloud OpenAI Realtime voice; drives OpenCode 2 over HTTP/SSE, Claude, Codex; foreman thread | Client-light; voice about `$0.05/min` plus API account | Borrow native-session reuse and hard "screen confirmation" tier for destructive actions. Reject cloud/WebRTC paid voice; Codex approvals unsupported |
| [Fono](https://github.com/bogdanr/fono) | `GPL-3.0-only`; v0.24.0 (2026-12-23), very active | Rust dictation/assistant/bridge; local Whisper/LLM/TTS; MCP tools and ACP delegation; Windows x64 experimental, Linux first | Native binary ~72 MB Windows; optional local assistant model ~3.2 GB; TTS default off, text-only fallback | Borrow local-first on-demand model tiers, text-only fallback, privacy rigor. Avoid GPL-only code reuse and heavy assistant LLM; MCP integration is mostly agent-initiated |

**Positioning:** TermChime is not an orchestrator or a second LLM. OpenCode remains the brain; TermChime handles speech capture, local transcription, a reviewed prompt, spoken projection, and explicit permission relay. A future local review/learning loop is an unverified opportunity, not part of the MVP.

## 4. OpenCode integration research

### 4.1 V1 vs V2 — material conflict resolved

- **Locally installed:** `opencode 1.19.5` (V1).
- **V1 line:** npm `opencode-ai` and `@opencode-ai/sdk` at `1.19.6`; V1 docs live under `/v1/docs/` and carry a legacy banner.
- **V2 line:** npm `@opencode/cli`, `@opencode/client`, `@opencode/sdk` at `2.6.7`; docs at `/docs/`; `/api/*` HTTP API; different permission config shape (`permissions` array) and durable `always` behavior.
- **Cannot install side-by-side by default:** both use the `opencode` command. Adopting V2 means an explicit upgrade decision.
- **Research recommendation:** build to the current **V2** API with a version gate and adapter tests rather than start on the legacy V1 surface. Keep the adapter isolated in case V2 churn becomes costly. D-1a validates the installed/running V2 service before foundation work.

### 4.2 V2 API contract relevant to TermChime

Validated against the downloaded OpenAPI document (`planning/research/opencode-openapi-v2.json`) and official client/API docs; **not yet live-tested on this machine**.

| Need | Endpoint | Notes |
|---|---|---|
| Health/version | `GET /api/info` | Unauthenticated probe returns name/version. V2 Windows default local service port `28894`; also standalone `opencode serve --port 4096` |
| Auth | HTTP Basic, username `opencode`, password from `OPENCODE_PASSWORD` / service registration | A registration file holds service URL/pid/password; inspect exact Windows path in D-1a |
| Discovery | `@opencode/client/service` `discover()` reads registration (`~/.local/state/opencode/service.json` fallback in inspected source; optional id/version/url/pid/password) | Windows-specific path unverified; explicit URL+password fallback needed |
| Create session | `POST /api/session` with `location.directory` | Session ID is the shared continuity handle |
| Send prompt | `POST /api/session/{id}/prompt` | Body requires `text`; optional `id` acts as idempotency key. Returns when queued, not when finished |
| Read messages | `GET /api/session/{id}/message` | Returns user messages (`text`) and assistant messages with `content[]` of text/reasoning/tool blocks; supports resync |
| Events | `GET /api/event` | Global, live-only SSE with durable sequence metadata and location/session data; client filters by session/directory |
| Interrupt | `POST /api/session/{id}/interrupt` | Explicit user action only |
| Pending permissions | `GET /api/permission/request?location[directory]=...` | Resync pending asks; each has action/resource/patterns/session info |
| Reply to permission | `POST /api/session/{id}/permission/{requestID}/reply` | `decision: once | always | reject`. V2 `always` saves project-scoped rules durably; `reject` also rejects other pending asks in the session |

**Events to consume:** `session.execution.started|succeeded|failed|interrupted`, `session.text.started|delta|ended`, session tool/step events, `permission.asked|replied`, `session.idle`, and form events. Because the stream is live-only with no replay, the client must subscribe, snapshot messages/permissions, replay buffered events with deduplication, and resync on every reconnect.

**Forms/questions:** V2 exposes structured form endpoints/events. Answering forms is out of MVP scope. A blocking form must be surfaced clearly with a pointer to the OpenCode TUI; never auto-answer or silently ignore it. Exact behavior to verify in D-1a.

**Experimental speech endpoints:** V2 includes provider-backed speech/voice APIs. Rejected for MVP: they depend on configured provider credentials, not guaranteed free/local speech.

### 4.3 Permissions — non-negotiable design constraints

- OpenCode evaluates rules and enforces `deny`; TermChime only displays pending asks and returns an explicit decision.
- Never spawn with auto-approve flags (`--auto`, yolo-style flags), never inject permissive rules/config/env, never override tools, never answer automatically on reconnect/timeout.
- The server needs a password and loopback binding; an unauthenticated local server lets any local process approve requests.
- Another attached client (e.g., OpenCode TUI) can answer first; treat `permission.replied` as authoritative.
- Voice/dictation cannot approve. The approval card requires a keyboard decision. MVP supports only `once` and `reject`; `always` stays in the OpenCode TUI because V2 persists it to the project.
- V2 docs: "Non-interactive clients must decide how to handle approval requests; configured deny rules always remain enforced." [OpenCode V2 permissions](https://opencode.ai/docs/permissions/)

## 5. Speech-to-text research

**Recommendation:** `faster-whisper 1.2.1` + CTranslate2 `4.9.4` (cp312 win_amd64 wheel exists), `small.en` int8, `beam_size=1`, VAD on, glossary via `initial_prompt`/`hotwords`, model resident after lazy first load, NumPy input for an all-in-memory path. Fallback tier: `base.en` int8 (~148 MB). Zero-Python fallback if needed: whisper.cpp `base.en` q5_1 (~60 MB) or full base (~142 MiB), Windows pre-release binary/build caveat.

| Engine/model | Code/weights license | Download | Windows i5-1035G1 speed | 2-vCPU i7-10700 accuracy (60 clips) | Mean latency / RAM | Verdict |
|---|---|---|---|---|---|---|
| faster-whisper `small.en` int8, beam 1 | MIT code; Systran weights MIT, upstream OpenAI weights Apache-2.0 | ~486 MB | Not in that benchmark | 4.77% WER | 2.21 s / 789 MB | **Primary** |
| faster-whisper `base.en` int8, beam 1 | same | ~148 MB | Not in that benchmark | 7.98% WER | 0.95 s / 523 MB | **Low-memory fallback** |
| whisper.cpp `base.en` (full) | MIT code/model repo; upstream weights Apache-2.0 | ~142 MiB | 6.50 s for 11 s (RTF 0.591) | 8.91% WER (1.65 s); 9.33% with audio-ctx 768 | 1.65 s / 288 MB (2-vCPU) | **Fallback**; quantized q5_1 unmeasured |
| whisper.cpp `small.en` (full) | same | ~466 MiB | 21.26 s for 11 s (RTF 1.93) | 5.08% WER | 6.04 s / 706 MB | **Do not default** on this laptop class |
| sherpa-onnx + Parakeet TDT 0.6B v2 | Apache-2.0 code; **CC-BY-4.0** weights | ~660 MB | **1.24 s for 11 s** (RTF 0.113), punctuated | Not in same test (v3 was 3.94% WER) | Open Windows empty-output bug #3767; no prompt biasing | Optional speed pilot only |
| Moonshine Tiny/Base via sherpa | MIT | ~125 / ~290 MB | 435 / 534 ms for 11 s | Not scored | Accuracy/punctuation unproven for technical speech | Future fast mode |
| Vosk small | Apache-2.0 (some community models AGPL) | ~40 MB | — | 14.09% WER | 0.88 s / 249 MB; lowercase, no punctuation; stale packaging | Not primary |
| Windows built-in speech | Proprietary | built-in | untimed | — | WinRT requires package identity; legacy deprecated | Not viable for unpackaged CLI |

**Evidence caveats:**
- The closest published Windows timing test used an i5-1035G1/8 GB (VoicePing, 2026-09-21, 11 s clip, speed only). Accuracy/latency/RAM numbers come from a **2-vCPU Linux VM** i7-10700 test (Big Iron, 2026-11-17, 60 LibriSpeech 3–15 s clips) — not Windows, not the target CPU, and not technical vocabulary.
- **Target estimate (unverified):** ~1.5–4 s warm latency for `small.en` int8 beam 1 on 5–30 s audio and ~0.8–1.0 GB RAM. Whisper pads to 30 s, so latency is not proportional to clip length.
- **int8 caution:** one third-party smoke test reported nondeterministic garbage with faster-whisper int8 on a shared Xeon host (float32 stable). Test int8 stability on the target in D-1b; fallback to float32/whisper.cpp if observed.
- Keep the model resident (cold start adds seconds); VAD/energy gate avoids hallucination on silence; flatten whitespace; run in a worker thread so the TUI stays responsive.
- `initial_prompt`/glossary needs testing for leakage on silence; `condition_on_previous_text=False` for independent utterances.

Sources: [faster-whisper](https://github.com/SYSTRAN/faster-whisper) · [whisper.cpp models](https://github.com/ggml-org/whisper.cpp/blob/master/models/README.md) · [VoicePing Windows benchmark](https://voiceping.net/en/blog/research-offline-speech-transcription-benchmark/) · [Big Iron PTT benchmark](https://www.bigiron.cc/guides/local-push-to-talk-dictation-on-linux-and-windows-measured) · [sherpa-onnx issue #3767](https://github.com/k2-fsa/sherpa-onnx/issues/3767) · [Vosk models](https://alphacephei.com/vosk/models)

## 6. Text-to-speech research

**Recommendation if GPL accepted:** `piper-tts 1.9.2` + `en_US-ljspeech-medium` (public-domain voice; 63.5 MB; 22.05 kHz mono 16-bit), synthesize per sentence, play via `sounddevice`, stop immediately by aborting playback and cancelling synthesis.

**If permissive license required:** Windows SAPI (`SAPI.SpVoice` COM) as the clean zero-download fallback. Kokoro-82M via `kokoro-onnx 0.6.1` (MIT runtime, Apache-2.0 weights) is **not** an unqualified permissive path: it depends on `espeakng-loader`, which bundles GPL espeak-ng components, and it has much higher RAM/latency. Treat Kokoro as conditional on resolving that dependency and passing listening/target benchmarks.

| Engine/voice | License | Disk | Desktop benchmark (i9-13900K, Linux/WSL2) | Target i5 estimate (unverified) | Key risk |
|---|---|---|---|---|---|
| **Piper `ljspeech-medium`** | **Engine GPL-3.0-or-later**; voice public domain; embeds GPL espeak-ng | ~64 MB voice + ~35 MB wheel | RTF 2.1% (4 threads); first audio 180–283 ms (1 thread); peak RSS 503 MB | RTF ~4–8%; first sentence ~0.2–0.5 s; ~350–550 MB RSS | GPL; project seeks maintainers though 1.9.2 shipped 2026-12-15 |
| **Kokoro-82M `af_heart`** | Weights Apache-2.0; kokoro-onnx MIT; runtime bundles GPL espeak-ng via `espeakng-loader` | 109 MB int8 / 310 MB fp32 + 27 MB voices | RTF 17.2% (4 threads); peak RSS 1,246 MB; first audio 1.5 s for 44 chars on 1 thread because whole call is synthesized at once | RTF ~30–50%; first chunk ~0.7–1.5 s; ~1.2–1.4 GB RSS | Much heavier; caller must split sentences; int8 slower than fp32 on tested CPU; GPL phonemizer dependency unresolved for permissive distribution |
| **Windows SAPI / OneCore** | Windows EULA (OS component) | 0 | Not benchmarked | ~0.1–0.5 s estimate; legacy synthetic quality | Voice availability varies; OneCore needs WinRT/WAV path; SAPI COM stop is straightforward |
| espeak-ng 1.52.0 | GPL-3.0-or-later | ~10–15 MB | Not benchmarked; very fast | Tiny; robotic | Naturalness poor; GPL |

**Piper licensing detail:** `piper-tts` PyPI metadata is GPL-3.0-or-later and its wheel embeds espeak-ng GPL components. Voice licenses are per-voice; avoid `lessac` and Lessac-derived voices (non-commercial/research). `en_US-ljspeech-medium` is public domain; `en_US-joe-medium` is CC0 male alternate. Running externally installed Piper as a separate process may reduce coupling, but that is a legal question requiring review before distribution. The project license decision must be made before code (OD-2 / ADR-0005).

Quality proxies: Paradee paper (2026-10-05) reports Kokoro UTMOS 4.52 / Whisper WER 5.7% versus Piper `lessac-medium` UTMOS 4.36 / WER 8.8%; automatic metrics, no human MOS and not the same voice. Kokoro official runtime/repo has been stale since 2025; `kokoro-onnx` (`0.6.1`, 2026-08-19) and `sherpa-onnx 2.0.4` are active. Piper's speech uses `sounddevice`; no need for `ffmpeg`, `winsound` file playback, or extra players.

Sources: [Piper1-GPL](https://github.com/OHF-Voice/piper1-gpl) · [Piper voices](https://huggingface.co/rhasspy/piper-voices) · [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) · [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx) · [VoxRT small-TTS benchmark](https://huggingface.co/blog/VoxRT/small-cpu-text-to-speech-models-compared-piper-kok) · [Paradee paper](https://arxiv.org/abs/2610.06817) · [Loudness.ai Piper voice ranking](https://loudness.ai/research/piper-tts-voices-ranked/) · [Windows SAPI COM](https://learn.microsoft.com/en-us/previous-versions/windows/desktop/ms720892(v=vs.85))

## 7. Runtime, TUI, audio I/O, and input

| Option | Evidence | Decision |
|---|---|---|
| Python 3.12 + Textual `8.2.8` | Already installed; MIT; Windows Terminal support; `run_test`/Pilot/pytest snapshots; `NO_COLOR` filters | **Chosen** |
| Plain line mode | Textual has no documented full screen-reader/ARIA mode; `NO_COLOR` only suppresses color | **Required fallback** for accessibility/redirected output |
| `sounddevice 0.5.6` | MIT; Windows wheel bundles PortAudio; RawInputStream/RawOutputStream; stop/abort | **Primary audio I/O** |
| `miniaudio 1.73` | MIT fallback; WASAPI/DSOUND/WINMM; stop-callback migration TODO | Fallback only |
| `pynput 1.8.2` | Global press/release; LGPLv3; cannot see keys sent to elevated apps unless TermChime is elevated | Optional post-MVP, separately installed/disabled by default |
| Node 22 + Ink 8 | Ink has screen-reader/Kitty key-release, but no audio | Rejected unless accessibility/hold-to-talk later outweighs audio fit |
| OpenTUI `0.9.19` | Node `>=26.4` + `--experimental-ffi` or Bun `>=1.3.14`; native audio; no built-in screen-reader mode | Requires runtime upgrade; not chosen |
| Terminal hold-to-talk | Stock Textual Windows driver processes only `bKeyDown`; no key-up event | **Toggle-to-talk for MVP**; `F2` start/stop proposed (remappable; avoids `Ctrl+Space` IME conflicts), `Esc` cancels/stops speech |
| Single executable | PyInstaller not installed; native PortAudio/TTS assets; LGPL/GPL packaging review | Start with isolated Python environment; packaging spike later |

`sounddevice` input handling detail: open audio stream at 16 kHz mono if the device supports it; otherwise capture at device rate and convert/resample in memory (PyAV is already a faster-whisper dependency). Callback copies audio only; no STT/disk/network/UI inside the callback.

Sources: [Textual](https://textual.textualize.io/getting_started/) · [Textual testing](https://textual.textualize.io/guide/testing/) · [sounddevice](https://python-sounddevice.readthedocs.io/en/latest/) · [pynput UIPI note](https://github.com/moses-palmer/pynput/issues/375) · [Ink 8](https://github.com/vadimdemedes/ink/blob/v8.0.0/readme.md) · [OpenTUI runtime support](https://opentui.com/docs/getting-started/runtime-support/)

## 8. Target-hardware interpretation (hypotheses, not measurements)

| Budget | Research-based estimate |
|---|---|
| App + Textual + audio idle | Likely small; target ≤250 MB RSS, ≤2% idle CPU — **must measure** |
| STT (`small.en` resident) | Planning estimate ~0.8–1.0 GB RSS including app/runtime; ~1.5–4 s after speech ends |
| TTS (Piper resident) | Planning estimate ~0.35–0.55 GB additional; ~0.2–0.5 s to first audio |
| Combined STT + TTS loaded | Estimate ~1.5–2.3 GB; gate ≤2.5 GB to leave room for OpenCode and Windows |
| Disk models | ~550 MB download (`small.en` ~486 MB + Piper voice ~64 MB); verify on disk |
| Laptop caveat | Thin laptop may throttle; forecasts extrapolated from desktop/other-CPU benchmarks. Published full-duplex projects are heavier (Parlar ~1.4 GB active; Fono assistant model ~3.2 GB; Kokoro ~1.2–1.4 GB). |

D-1b will replace these estimates with measured cold/warm load, transcription time, accuracy on technical utterances, first-audio latency, stop-to-silence, and working set. If gates fail: use `base.en`, reduce max utterance/chunk size, choose SAPI/text-only TTS, or revisit scope — never add a paid service.

## 9. Security and privacy findings

- **Local OpenCode server is privileged IPC.** Require a password and loopback binding. Use `Authorization: Basic` header, not query-string tokens. Never log the password.
- **No terminal scraping/PTY injection.** Use the supported HTTP/SSE API so OpenCode's session, diffs, and policy remain authoritative.
- **No voice approval.** OpenMimir's hard screen-confirmation tier validates the design. Approvals are keyboard-only; no timeout approval; fail closed on uncertainty.
- **Live-only event gap:** V2 event consumption requires subscribe-first + snapshot + replay/dedupe and resync after reconnect. Never auto-resend prompts or permission replies.
- **Untrusted terminal content:** agent output and permission resources may contain control sequences/Rich markup; sanitize before rendering and never treat displayed text as UI markup.
- **Audio privacy:** explicit capture action, visible indicator, in-memory audio only, zero buffers after use, no content logs, no telemetry. Optional transcripts/history stay post-MVP and opt-in.
- **Model supply chain:** download only after user action from official hosts, pin revisions and checksums, document licenses.
- **Model-download/API uncertainty:** exact Windows OpenCode V2 discovery path and permission/form event payloads are unverified live; D-1a must confirm and record fixtures.

## 10. Open research questions mapped to validation

| Question | How resolved |
|---|---|
| Does local Windows OpenCode V2 support the required discovery/auth/prompt/events/permissions? | D-1a isolated live server spike, including permission `once`/`reject`, reconnect, forms |
| What are actual STT latency/accuracy/RAM on i5-1135G7? | D-1b recorded technical utterances, `small.en` vs `base.en`, int8 stability |
| What are actual Piper/SAPI latency/RAM/quality? | D-1b listening test and timings; pick per OD-2 |
| Does Textual + sounddevice capture/playback/cancel work smoothly on Windows? | D-1c keyboard/UI/audio integration spike + plain-mode/`NO_COLOR` check |
| Can models be installed reliably and run offline? | D-1d install/checksum/offline test |
| Package name availability, exact dependency license inventory, packaging path | Foundation prep; not checked yet |

## 11. Full research notes

- `planning/research/reference-projects.md` — full sources, licenses, footprints, architectures for Parlar, OpenMimir, Fono.
- `planning/research/opencode-integration.md` — V1 source-level findings, V2 API/auth/permissions details, raw endpoints and quotes.
- `planning/research/opencode-openapi-v2.json` — downloaded OpenCode V2 OpenAPI contract.
- `planning/research/speech-to-text.md` — benchmark tables, candidate details, model sizes, integration notes.
- `planning/research/text-to-speech.md` — Piper/Kokoro/SAPI/espeak evidence, voice licensing, audio playback options.
- `planning/research/runtime-and-io.md` — Textual/key-release evidence, Python/Node audio stack review, validation spikes.
