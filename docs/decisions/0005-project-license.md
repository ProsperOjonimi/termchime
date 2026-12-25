# ADR-0005: Project license and TTS licensing trade-off

- **Status:** Proposed (requires user decision; not legal advice)
- **Date:** 2026-12-24
- **Related:** `PRODUCT.md` OD-2, ADR-0003, `docs/RESEARCH.md` §6

## Context

TermChime is intended to be open source and free to run. Two viable TTS routes have materially different licensing and resource profiles:

- **Piper (`piper-tts 1.9.2`)** is the best fit for the 8 GB target (estimated first sentence ~0.2–0.5 s, ~350–550 MB RSS, 63.5 MB public-domain `en_US-ljspeech-medium` voice), but the engine is **GPL-3.0-or-later** and its wheel embeds espeak-ng (GPL) components. Distributing TermChime with Piper as a dependency has GPL obligations; running an externally installed Piper process may reduce coupling but is a legal question that would need review.
- **Windows SAPI (`SAPI.SpVoice`)** requires no download/model, is built into Windows under the Windows EULA, and keeps a permissive TermChime code license straightforward, but voice quality is legacy/synthetic and availability varies by Windows installation.
- **Kokoro-82M** has Apache-2.0 weights and `kokoro-onnx` is MIT, but `kokoro-onnx` depends on `espeakng-loader`, which bundles GPL espeak-ng components/data; RAM/latency estimates are also much higher (~1.2–1.4 GB RSS, first audio ~0.7–1.5 s with fp32). It is not an unqualified "permissive" route without reviewing/replacing that phonemizer dependency.

Reference-project licenses: Parlar `MIT OR Apache-2.0`, OpenMimir MIT, Fono `GPL-3.0-only` (reference only; no code to be copied). Faster-whisper, CTranslate2, Textual, sounddevice, httpx and related components are permissively licensed; an automated/manual inventory of transitive dependencies is still required at foundation.

## Decision

**Recommended:** license TermChime under **GPL-3.0-or-later** and use **Piper** as the default TTS, with `en_US-ljspeech-medium` (public domain), keeping Fono/Piper-only code as reference unless license-compatible. The repository will include the license text, source, and third-party notices; the exact distribution obligations must be reviewed before any packaged release.

**Alternative if permissive licensing is required:** license TermChime under **MIT** or **Apache-2.0** (owner's choice) and default to **Windows SAPI** TTS, keeping the TTS engine behind an interface. Do not bundle Piper or any GPL phonemizer in the permissive distribution. Kokoro/other engines may be considered later only after resolving their espeak-ng/GPL dependency or confirming compliance.

**No code license file or dependency set is committed until the owner chooses.** The chosen license must be recorded as Accepted in this ADR before scaffold/distribution.

## Option comparison

| Criterion | GPL-3.0-or-later + Piper (recommended) | MIT/Apache-2.0 + SAPI | MIT/Apache-2.0 + Kokoro (conditional) |
|---|---|---|---|
| Fit to open-source side project | Strong; matches Fono/Piper ecosystem; derivatives stay open | Strong; maximum reuse/adoption flexibility | Strong permissive intent, but phonemizer GPL issue unresolved |
| First-audio / RAM on 8 GB | Best estimated (~0.2–0.5 s first audio; ~350–550 MB RSS) | Fast/zero-model, OS-managed; quality lower | Heavier (~0.7–1.5 s first audio; ~1.2–1.4 GB RSS) |
| Voice quality | Good neural medium voice; public-domain voice | Clearly synthetic/legacy | Better objective proxies than Piper in one small test; needs listening test |
| Install/download | ~35 MB wheel + ~64 MB voice; model install required | Zero extra install/model | 136 MB int8–337 MB fp32 + runtime; model install required |
| Licensing burden | GPL source/notice obligations for distributed app; embedded espeak-ng; review before packaging | Windows EULA applies to OS component; no bundled engine | Must resolve espeakng-loader/espeak-ng GPL; otherwise similar obligation |
| Maintenance risk | Releases active but project seeks maintainers | OS component, stable but old API | Official repo stale; runtime active; phonemizer dependency |

## Consequences

- Choosing GPL + Piper gives the best lightweight voice experience now, at the cost of copyleft distribution obligations and a less permissive project license.
- Choosing permissive + SAPI keeps licensing simple and removes a model download, but sets a lower voice-quality bar and might need revisiting if SAPI voices are unavailable/unsatisfactory on a machine.
- Switching TTS later is bounded by the `TtsEngine` interface but affects install size, performance gates, notices, and possibly the project license if a GPL engine were reintroduced.
- Not legal advice: confirm GPL/espeak-ng, voice-dataset, and Windows SAPI obligations before distributing binaries/installers.
