# ADR-0003: Local speech stack (faster-whisper; Piper conditional on licensing)

- **Status:** Proposed (TTS engine depends on ADR-0005 / OD-2 approval; defaults to be confirmed by D-1b)
- **Date:** 2026-12-24
- **Related:** `ARCHITECTURE.md` §2–3.3, `docs/RESEARCH.md` §5–6, `planning/research/speech-to-text.md`, `planning/research/text-to-speech.md`

## Context

The brief requires free/local-first speech, Windows compatibility, a lightweight 8 GB laptop target, visible text, and immediate mute/stop. Research found:

- **STT:** faster-whisper `small.en` int8 (CTranslate2 cp312 Windows wheel) is the best researched accuracy/latency/memory balance for this class, with `base.en` as a lighter tier. Whisper.cpp full `small` is too slow on comparable Windows i5 CPU benchmarks; whisper.cpp `base.en` is a fallback. Vosk lacks punctuation/casing and has stale packaging. Parakeet has a Windows bug and no prompt biasing; optional pilot only.
- **TTS:** Piper `piper-tts 1.9.2` + public-domain `en_US-ljspeech-medium` is by far the lightest/fastest option (estimated ~350–550 MB RSS, ~0.2–0.5 s first sentence on target), but the engine is **GPL-3.0-or-later** and embeds espeak-ng (GPL). Windows SAPI is zero-install and zero model download but legacy quality. Kokoro-82M is higher-quality permissive weights, but heavier (~1.2–1.4 GB RSS estimate) and the `kokoro-onnx` route depends on `espeakng-loader`, which bundles GPL espeak-ng components; its licensing must not be described as wholly permissive without review.
- All performance figures are published benchmarks from other CPUs; none were measured on the i5-1135G7.

## Decision

### STT

- Use **faster-whisper 1.2.1 + CTranslate2 4.9.4**, Python 3.12, CPU int8, beam 1, VAD on, `condition_on_previous_text=False`, `word_timestamps=False`.
- Default tier **`small.en`** (approx. 486 MB download); fallback tier **`base.en`** (approx. 148 MB) if D-1b misses latency/memory gates or int8 instability appears.
- Lazy load in a worker thread on first use; keep the model resident for the session (cold load adds seconds); one model instance; no temp WAV—feed a NumPy float32 buffer; clear/drop buffer after use.
- Optional glossary via `initial_prompt`/`hotwords` from config/project name; verify no prompt leakage in D-1b.
- Zero-Python fallback if needed: whisper.cpp `base.en` q5_1/full; not in MVP default.
- Installed models are pinned to revisions and SHA-256 verified; explicit user install only; no auto-download during a turn.

### TTS (conditional)

- **If the project adopts GPL-3.0-or-later and the user approves Piper:** use `piper-tts 1.9.2` + `en_US-ljspeech-medium` (public domain, 22.05 kHz) or CC0 `en_US-joe-medium`; synthesize per sentence, play via `sounddevice`, stop with generation-token cancellation + stream abort. Never use `lessac` / Lessac-derived voices.
- **If a permissive project license is chosen:** use **Windows SAPI** (COM `SAPI.SpVoice`) as the default TTS, with no bundled GPL engine. Kokoro-82M may be evaluated only after resolving its `espeakng-loader`/espeak-ng GPL dependency and measuring RAM/latency on target.
- Regardless of engine, only finalized assistant prose is spoken; code/diffs/tables/tool output are skipped; no speech for permission requests; TTS failure is non-fatal (text continues).
- MVP timing: speak after turn completion, one response at a time, no barge-in; M2 implements and measures.

## Consequences

- Positive: strong local STT baseline; Piper gives a fast, light voice when GPL fits; SAPI gives a clean permissive fallback; all communication with speech engines stays behind `SttEngine`/`TtsEngine` interfaces.
- Negative: combined model working set (estimated ~1.5–2.3 GB with small.en + Piper) must be measured on 8 GB; Piper licensing drives project license; Kokoro path is heavier and has its own phonemizer licensing nuance; faster-whisper int8 had one third-party instability report.
- D-1b must test int8 stability, technical-vocabulary accuracy, model download/checksum, actual latency/RSS, stop-to-silence, and subjective listening quality. If gates miss: downshift STT tier, use SAPI/text-only, chunk TTS more finely, or revise scope—no paid services.

## Alternatives considered

| Alternative | Why not default |
|---|---|
| whisper.cpp `small.en` | Too slow on comparable Windows i5 benchmark; base.en q5_1 untested; CLI may encourage temp files |
| whisper.cpp `base.en` | Lower accuracy than faster-whisper base.en at comparable/less favorable speed; keep as zero-Python fallback |
| Parakeet TDT 0.6B v2 via sherpa-onnx | Fast on Windows benchmark, but CC-BY-4.0 weights, ~1.5–2 GB RAM, no prompt biasing, open Windows empty-output bug |
| Vosk | Lower accuracy, no punctuation/casing, stale PyPI/npm packages |
| Kokoro-82M as default | Estimated 2.5×+ Piper RAM, slower first audio, sentence splitting required, phonemizer GPL nuance |
| espeak-ng | Robotic quality; GPL; only emergency fallback |
| Windows SAPI as primary even under GPL | Zero install is appealing, but legacy synthetic quality is a poor first impression when Piper fits the target |
| Cloud STT/TTS | Violates zero-paid/local-first constraint and privacy goals |
