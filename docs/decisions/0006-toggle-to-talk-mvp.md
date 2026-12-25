# ADR-0006: Toggle-to-talk for the MVP

- **Status:** Proposed (for approval)
- **Date:** 2026-12-24
- **Related:** `PRODUCT.md` OD-4, `ARCHITECTURE.md` §3.4, `docs/DESIGN_SYSTEM.md` §2.5, `docs/RESEARCH.md` §7

## Context

The brief asks for one shortcut to begin voice capture and stop/send, a visible recording state, and clean cancellation. The researched Python/TUI stack has a platform limitation:

- Textual `8.2.8`'s Windows driver reads `ReadConsoleInputW` and only processes key-down events; its `Key` event has no release type. Terminal hold-to-release inside Textual is therefore unavailable on Windows without unsupported customization or a different UI stack.
- Windows Terminal supports Kitty keyboard protocol releases, and Ink 8/OpenTUI expose key-release events, but those would require a different runtime or Node `>=26.4`/Bun.
- Global hold-to-talk via `pynput 1.8.2` delivers press/release but is LGPLv3, adds OS hook/elevation caveats (cannot see keys sent to elevated apps unless elevated), and can have hotkey conflicts/stuck-key states.
- `Ctrl+Space` was considered as the talk key but can collide with Windows IME/input-language shortcuts.

## Decision

Use **terminal-scoped toggle-to-talk** for the MVP:

- **`F2`** starts recording; pressing `F2` again stops capture and begins transcription. The binding is remappable in config; the footer always shows the active key.
- `Esc` during recording cancels and discards audio. Audio exists only in memory; no capture starts without F2.
- After transcription, the prompt is not auto-sent: review mode shows the transcript; `Enter` sends, `R` re-records, `E` edits inline, `Esc` discards.
- `Esc` stops spoken playback; `F3` mutes/unmutes; `F4` opens a confirm dialog (default `Continue`) before interrupting the agent. Keys are distinct from talk to prevent accidents.
- Approval uses a separate modal with Reject-focused two-step selection (`A`/`R` select, `Enter` confirms); the talk key has no role there.
- Plain mode uses equivalent typed commands/letters on interactive stdin; no key-release behavior is assumed.
- Global hold-to-talk and terminal key-up are deferred. If added later, they live behind an optional, disabled-by-default input interface with stuck-key/focus-loss safety, explicit enablement, and LGPL review.

## Consequences

- Positive: works in stock Textual and plain mode on Windows without elevation, OS hooks, IME conflicts, or extra dependencies; predictable one-handed key; safe separation between recording, review, and send.
- Negative: does not offer press-and-hold feel in the MVP; user must press F2 again to finish (elapsed timer and visible state mitigate this). Some users expect a single key to both record and send; the explicit review step is intentional because ASR mistakes in developer commands are costly.
- If user research shows toggle-to-talk plus review is unacceptable, revisit input stack (Ink/OpenTUI or optional pynput global hold), but not before the core OpenCode/speech loop is validated.

## Alternatives considered

| Alternative | Why not chosen for MVP |
|---|---|
| Hold F2/space in terminal and send on release | Stock Textual on Windows cannot receive key-up; requires UI stack/runtime change or custom unsupported driver modification |
| `Ctrl+Space` toggle | Potential IME/input-language conflict on Windows; `F2` is safer and equally simple |
| Spacebar toggle | Conflicts with scrolling and accidental activation while reading; harder to discover safely |
| Global hold hotkey via `pynput` | Adds LGPL dependency, elevation edge cases for elevated apps, focus-loss/stuck-key complexity; optional post-MVP |
| Voice activity detection / hands-free auto-send | Higher privacy risk, accidental sends, background noise, VAD complexity; not in MVP scope |
| Single key press stops and immediately sends without confirmation | Fast but unsafe for technical prompts and permission-adjacent instructions; review is a key product safeguard |
