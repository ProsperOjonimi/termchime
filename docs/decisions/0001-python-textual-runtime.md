# ADR-0001: Python 3.12 + Textual runtime for the MVP

- **Status:** Proposed (for approval)
- **Date:** 2026-12-24
- **Decision owner:** Project owner
- **Related:** `ARCHITECTURE.md` §2–3, `docs/RESEARCH.md` §7, `docs/DESIGN_SYSTEM.md`

## Context

TermChime needs a Windows-first, lightweight terminal UI plus microphone capture, speaker playback, local STT/TTS integration, and a reconnecting HTTP/SSE adapter. The target laptop has Python `3.12.10`, Node `22.18.0`, no Bun/uv/PyInstaller, and 8 GB RAM. Research evidence:

- `sounddevice 0.5.6` ships PortAudio in its Windows wheel and supports raw capture/playback with immediate stop.
- Python has the practical local speech stack (faster-whisper/CTranslate2 cp312 Windows wheel, Piper, sounddevice); Node 22 has no built-in audio output and no complete, maintained capture + playback + TUI stack found.
- The only complete Node TUI+audio candidate found (`@opentui/core 0.9.19`) requires Node `>=26.4` with `--experimental-ffi` or Bun `>=1.3.14`, neither installed.
- Stock Textual `8.2.8` on Windows does not deliver terminal key-release events, and Textual has no documented built-in full screen-reader mode. `NO_COLOR` only suppresses color.

## Decision

Use **Python 3.12** in an isolated environment with:

- **Textual 8.2.8 + Rich** for the full-screen TUI, keyboard/state UI, and pilot tests;
- a separately implemented **plain line-mode renderer** for non-TTY, `--plain`, `TERM=dumb`, `NO_COLOR`, and screen-reader use;
- **`sounddevice` + NumPy** for raw in-memory capture/playback;
- `httpx` (or equivalent small async HTTP client) for the isolated OpenCode V2 adapter;
- **toggle-to-talk** for input (see ADR-0006);
- initial distribution as source/isolated Python environment; single-executable packaging is deferred.

## Consequences

- Positive: fastest path to a complete local audio + TUI loop on the actual machine; mature audio path; good test hooks; one runtime.
- Negative: Textual lacks terminal key-up on Windows and a documented screen-reader mode; plain mode must be a first-class deliverable, not a stub. Python packaging and native wheels (PortAudio, CTranslate2, ONNX Runtime) must be verified on Windows and may inflate install size.
- Accessibility: plain mode with semantic labels and typed confirmations is a release gate; manual Windows screen-reader testing is required.
- Portability: design keeps UI-independent state and adapter boundaries; no intentional Windows-only lock-in in the domain/state modules.

## Alternatives considered

| Alternative | Why not chosen for the MVP |
|---|---|
| Node 22 + Ink 8 + HTTP client | Ink has better built-in screen-reader/Kitty key-release support, but no audio; would require extra native audio modules and/or external player, and TTS path was weaker |
| OpenTUI 0.9.19 + Node 26.4/Bun | Complete Node TUI+audio candidate, but requires runtime upgrade, 0.x API, no built-in screen reader, and native package LGPL notes; more risk before core validation |
| Rust (as Parlar/Fono) | Strong native footprint examples, but much slower to iterate for a lightweight side-project MVP and would duplicate an existing heavy voice stack; not justified by validated requirements |
| Python + prompt_toolkit/Typer only | Simpler, but less structure for a live conversation, panels, and Textual's pilot tests; plain mode remains necessary regardless |

## Revisit triggers

- D-1c shows Textual cannot deliver the required keyboard/audio integration reliably on the target terminal.
- Screen-reader support becomes a hard requirement that plain mode cannot satisfy; revisit Ink 8 (with an audio spike/runtime decision).
- Packaging or dependency footprint proves unacceptable on 8 GB even after model-tier changes.
