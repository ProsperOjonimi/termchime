# ADR-0004: Permission safety — explicit keyboard relay, fail closed

- **Status:** Proposed (for approval; safety-critical)
- **Date:** 2026-12-24
- **Related:** `ARCHITECTURE.md` §4, `PRODUCT.md` FR-7, `docs/DESIGN_SYSTEM.md` §2.3, `docs/RESEARCH.md` §4.3

## Context

OpenCode's permission system blocks tool calls until a client answers when the user's effective rules say `ask`. A client can view pending requests and reply. The local server is privileged IPC: without a password, any local process/web page that can reach it could answer permissions. Multiple clients (TUI plus TermChime) may see the same request; the first reply wins. V2 `always` saves the tool's proposed patterns for the project; `reject` also rejects other pending requests in that session.

A voice layer adds new failure modes: a spoken or transcribed "yes" could be mistaken for consent; buffered dictation or key repeat could select a button; a disconnected client might retry a reply blindly; an assistant response could contain misleading permission-like text. Reference projects reinforce the safety principle: OpenMimir requires a non-voice screen confirmation for destructive actions; Parlar/Fono leave native approvals in force and forbid voice authorization of destructive actions.

## Decision

1. **OpenCode is the sole policy authority.** TermChime never auto-approves, never launches OpenCode with auto-approve/yolo flags, never injects permissive rules/env/config, never toggles tools, never uses `POST /api/session/{id}/prompt` to override policy, and never answers a permission except in direct response to a fresh human keyboard decision. Configured deny rules remain enforced by OpenCode.
2. **Only prompts from OpenCode create approval UI.** Display only pending requests from the API/events for the active project/session scope (plus clearly flagged child-session asks per D-1a). Never derive a permission request from assistant prose or terminal text.
3. **Voice can never approve.** TTS/dictation is not wired to approval controls. The UI states `Voice cannot approve` and blocks new prompts while an approval is pending.
4. **Two-step explicit keyboard decision in the TUI.**
   - The double-border card shows sanitized action, resources/command, patterns, session/request identifiers, and raw details defensively.
   - Focus starts on **Reject**. `A` selects `Allow once`; `R` selects `Reject`; `Tab`/arrows move focus; **`Enter` confirms the focused choice**. A single letter never submits.
   - No timeout, no default approve, no `Esc` dismissal, no mouse-only approval, no auto-focus on Allow. Key repeat/early buffered keys must not submit; the card is rendered before input is accepted.
   - Plain mode uses typed `A`/`R` + Enter on an interactive stdin only; EOF/non-TTY never approves.
5. **MVP choices are `once` and `reject` only.** `Always allow` is omitted because V2 saves the pattern to the project and the user can choose it in the OpenCode TUI. For the MVP, `reject` is sent without a custom message; note that OpenCode also rejects other pending asks in that session.
6. **Fail closed on uncertainty.** Disable controls while submitting. After reply, wait for `permission.replied` or resync pending requests. On timeout/disconnect/404, do not auto-retry; show outcome unconfirmed, refetch, and require a fresh explicit choice if still pending. If another client replied, treat `permission.replied` as authoritative and dismiss with an "answered elsewhere" notice.
7. **Reconnect never answers.** Permission lists from snapshots are displayed as pending only; a restart or reconnect cannot replay a previous decision.
8. **Credentials and display hygiene.** Require Basic auth + loopback; never log password; sanitize commands/resources for terminal escape/markup injection; never label actions as safe/recommended.

## Consequences

- Positive: preserves native safety boundary; clear human accountability; no accidental approval from voice, timeout, retry, or another client's race; minimal implementation surface (`once`/`reject`).
- Negative: approval cannot be completed hands-free; users who want durable approvals must use OpenCode's own TUI; a `reject` from TermChime may also reject other pending asks in the session (must be documented).
- Requires careful state handling and live tests with a harmless ask rule; any inability to prove fail-closed behavior blocks release.

## Alternatives considered

| Alternative | Rejected because |
|---|---|
| Spoken/voice "yes" to approve | Misrecognition, replay, ambient audio, and assistant-generated speech make consent ambiguous; violates safe precedent |
| Single-letter immediate approval (`A` replies at once) | Too close to accidental activation from buffered keystrokes/key repeat; two-step select+Enter with Reject default is safer |
| Include `Always allow` in MVP | Durable project-scoped policy change has larger blast radius; keep in OpenCode TUI for now and revisit post-MVP with explicit warning |
| Auto-approve low-risk actions | TermChime cannot reliably judge risk; would weaken OpenCode's policy ownership and is not requested |
| Auto-retry ambiguous reply | Could approve after the user thought it failed or after another client acted; fail closed instead |
| Show request without reply ability | Safest minimal option, but blocks the agent until the user switches to OpenCode TUI; unnecessary once explicit keyboard relay is implemented |
