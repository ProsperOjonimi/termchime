# TermChime — Terminal Design System

> **Status:** Draft for approval · **Date:** 2026-12-24
> **Scope:** Terminal-only visual language and interaction for the MVP. No web/GUI design system. This document proposes two directions and recommends **Chime Rail**.

## 1. Design goals

1. **Make the agent's work visible first.** Text, code, and diffs stay readable and copyable; voice is an input/output layer, not the only channel.
2. **Calm, low-density conversation.** One column, generous line breaks, quiet metadata. Status changes are obvious without turning the screen into a dashboard.
3. **Safety is legible.** Approval is the loudest thing on screen when present: double border, complete request details, focused default on Reject, and "Voice cannot approve."
4. **State never relies on color, motion, or sound.** Every state has a text label and a deterministic rail marker; color is accent only.
5. **Work at 80×24.** The full-screen UI fits the minimum terminal; plain line mode covers smaller, redirected, `NO_COLOR`, and screen-reader use.
6. **Earn the name, quietly.** A warm amber "chime" accent marks attention and focus; there are no literal chime sound effects or decorative animations in the MVP.

## 2. Recommended direction: **Chime Rail**

A vertical "rail" of state markers and role labels runs down the left edge of the conversation. Each turn is anchored to the rail; the footer carries the current state and key hints. The feel is a calm, well-typeset terminal conversation, not a control panel.

### 2.1 Conversation screen (80×24, dark theme; ASCII rail markers shown)

```text
┌ TermChime ───────────────────────────────────────────────────────────────────┐
│  Tech\TermChime · OpenCode 2.6.7 · ses_01J...                       VOICE ON │
├──────────────────────────────────────────────────────────────────────────────┤
│  *  YOU                                                                12:04 │
│     Let's work on the availability feature. Read my standard and             │
│     propose a plan.                                                          │
│     source: voice  ·  0:06                                                   │
│                                                                              │
│  +  AGENT                                                              12:04 │
│     I have identified three tasks. The first is to define the                │
│     data model for recurring availability.                                   │
│                                                                              │
│  ~  SPEAKING                                                           12:04 │
│     "I have identified three tasks. The first is to define the..."           │
│     Esc stop speech                                            Piper · local │
├──────────────────────────────────────────────────────────────────────────────┤
│  SPEAKING · Esc stop speech · F3 mute · F1 help · Ctrl+Q quit                │
└──────────────────────────────────────────────────────────────────────────────┘
```

- Top context row: project, OpenCode version, abbreviated session ID, voice status. Long project paths shorten from the left (`…\Tech\TermChime`); full path is shown in help/preflight.
- Role label row uses uppercase bold labels (`YOU`, `AGENT`, `VOICE`) and a right-aligned timestamp. The rail marker sits in column 2; body text is indented consistently.
- `source: voice · 0:06` is muted metadata confirming the transcript came from speech and how long the utterance was. Text-typed prompts, if present now/later, show `source: keyboard`.
- Spoken text is clearly distinct from the full on-screen reply: `VOICE` quotes the shortened script that is being read, so the user knows what was spoken and what was not. Full agent prose remains above it.
- Tool activity appears as quiet single lines (`TOOL read_file · path · completed`); never spoken verbatim.
- Footer always shows the current state first, then state-appropriate hints.

### 2.2 Listening, thinking, and review states

Listening replaces the footer/interaction strip with a focused capture block:

```text
├──────────────────────────────────────────────────────────────────────────────┤
│  ◉ LISTENING  00:07                                     F2 stop · Esc cancel │
│    "Let's work on the availability feature..."                 [mic]         │
│    Audio stays in memory until sent.                                         │
├──────────────────────────────────────────────────────────────────────────────┤
```

The partial line shows a live preview only if a lightweight on-device preview is available; if not, show `Speak now; the transcript appears after F2.` The `[mic]` label and elapsed time are always visible. No recording starts without F2.

Thinking is shown in the agent turn; the footer state changes to `THINKING`:

```text
├──────────────────────────────────────────────────────────────────────────────┤
│  +  AGENT                                                              12:04 │
│    THINKING · 4.2s · reading project files                     F4 stop agent │
│    I found the availability module and I am checking the current tests.      │
│    TOOL read_file · src/availability.ts · completed                          │
├──────────────────────────────────────────────────────────────────────────────┤
```

Spinner/dots animate only when motion is allowed; otherwise the elapsed timer updates without animation. Tool status is informational; it does not shift scroll position unexpectedly.

Before anything is sent, the transcript review appears as a bordered bar above the footer:

```text
┌ READY TO SEND · voice transcript ────────────────────────────────────────────┐
│  "Let's work on the availability feature. Read my standard and               │
│   propose a plan."                                                           │
├──────────────────────────────────────────────────────────────────────────────┤
│  Enter Send   R Re-record   E Edit   Esc Discard                             │
└──────────────────────────────────────────────────────────────────────────────┘
```

`E` opens an inline edit field containing the transcript; `Enter` saves the edit back to the review bar (a second `Enter` sends), and `Esc` cancels the edit without sending. `R` discards audio/transcript and immediately starts a new recording. `Esc` discards the transcript and returns to READY. Nothing is sent until `Enter` in review mode.

### 2.3 Permission approval (double-border card; highest priority)

```text
╔ APPROVAL REQUIRED · OpenCode permission ═════════════════════════════════════╗
║ ACTION    shell                                                              ║
║ COMMAND   git push origin main                                               ║
║ PATTERNS  git push origin main                                               ║
║ SESSION   ses_01J...  ·  request per_01J...                                  ║
║                                                                              ║
║ › [ Reject ]     [ Allow once ]        ←→ select · Enter confirm             ║
║   Reject is focused by default. Voice cannot approve.                        ║
╚══════════════════════════════════════════════════════════════════════════════╝
```

- Double border and title contain `APPROVAL REQUIRED`; the accent/focus color is amber. The leading `›` and bold/inverse text show the focused choice (not color alone).
- **Default focus is `Reject`.** `Enter` alone therefore rejects. To approve, the user must select `Allow once` (`→`/`Tab`, or `A`) and press `Enter`. `R` also selects Reject.
- No letter key sends a reply by itself; selection and confirmation are separate. No timeout. No `Esc` dismissal. No mouse-only path. No voice path.
- The normal footer is replaced by the approval card. A prompt cannot be sent while it is open. After a decision, the card shows a brief `Sending…` disabled state and then waits for OpenCode's `permission.replied`/resync; if unresolved, it shows an unconfirmed state without auto-retrying.
- If another client answers, the card is replaced by a non-blocking notice: `Permission request was answered in another OpenCode client.`
- Fields are rendered as sanitized plain text; long commands wrap with hanging indent. If OpenCode supplies extra metadata, it appears below in a `DETAILS` block, never hidden. The UI never adds judgment labels such as "safe" to an action.
- `Always allow` is intentionally absent in the MVP.

### 2.4 Error, muted, and degraded states

```text
┌ ERROR ───────────────────────────────────────────────────────────────────────┐
│  ! Microphone unavailable.                                                   │
│    Windows Settings > Privacy & security > Microphone:                       │
│    allow desktop apps to access your microphone.                             │
│    R Retry   Esc Dismiss                          Agent replies stay visible │
└──────────────────────────────────────────────────────────────────────────────┘
```

- Muted strip: `■ MUTED · replies stay on screen · F3 unmute`. Spoken playback stops immediately on mute; state label and text remain the source of truth.
- Voice unavailable (no mic/no STT/TTS model) never blocks text display; show `VOICE OFF · <reason>` and point to setup/preflight. TTS failure is a non-fatal notice, not a modal.
- OpenCode disconnected: persistent `RECONNECTING` strip with attempt count; conversation stays visible; sending is disabled; no prompt is auto-sent after recovery.
- Errors use problem + concrete next action. No raw stack traces in the UI; the log path is shown by help/diagnostics.

### 2.5 State and key reference

**States (footer/status label):** `READY`, `LISTENING`, `TRANSCRIBING`, `READY TO SEND`, `THINKING`, `SPEAKING`, `APPROVAL REQUIRED` (overlay), `MUTED` (companion indicator), `RECONNECTING`, `ERROR`.

| State | Unicode marker | ASCII fallback | Color token | Primary behavior |
|---|---|---|---|---|
| READY | `●` | `*` | text | F2 starts listening; prompt guidance |
| LISTENING | `◉` | `O` | listening teal | F2 stops and transcribes; Esc cancels |
| TRANSCRIBING | `…` | `...` | transcribing blue | wait; Esc cancels local transcription/result if safe |
| READY TO SEND | `✎` | `>` | text | Enter send; R re-record; E edit; Esc discard |
| THINKING | `◆` | `+` | thinking violet | wait; F4 asks to stop agent |
| SPEAKING | `♪` | `~` | speaking rose | Esc/F3 stop speech; text remains |
| APPROVAL REQUIRED | `▲` | `^` | accent amber | select + Enter; voice disabled as approval |
| MUTED | `■` | `x` | muted | F3 unmute; text continues |
| ERROR | `!` | `!` | error coral/red | R retry where meaningful; Esc dismiss |
| Success confirmations | `✓` | `+` | success green | transient nonessential feedback only |

Labels always accompany markers. If Unicode width is uncertain or `TERM` lacks UTF-8, use the ASCII fallback set and plain borders; never rely on glyphs alone.

| Key | Where active | Action |
|---|---|---|
| `F2` | READY / LISTENING | Start or stop recording (toggle-to-talk; remappable) |
| `Enter` | review / approval / edit | Send transcript / confirm focused approval choice / save edit |
| `E` | review | Edit transcript inline |
| `R` | review / error | Re-record / retry failed local action |
| `Esc` | listening / review / speaking / edit / nonblocking overlay | Cancel local step, stop speech, discard draft; never stops the agent or answers a permission |
| `F3` | global | Mute/unmute voice; muting also stops current playback |
| `F4` | THINKING | Open confirm dialog to interrupt running agent (default focus Continue) |
| `A` | APPROVAL REQUIRED | Move focus to `Allow once` (does not confirm) |
| `R` | APPROVAL REQUIRED | Move focus to `Reject` (does not confirm) |
| `Tab` / `←` `→` | APPROVAL REQUIRED | Move focus between choices |
| `F1` | global | Help: keys, model/device info, OpenCode connection, plain-mode tip |
| `Ctrl+Q` | global | Quit; if a turn is running or a permission is pending, confirm and state that quitting neither approves nor rejects it |

`F2` is chosen over `Ctrl+Space` because Windows IME/input-language shortcuts can intercept `Ctrl+Space`. The key is remappable in config; the footer always shows the configured key. `F4` is a two-step action (`Continue` default, select `Stop agent` then Enter) so a mistyped neighboring key cannot cancel work.

## 3. Alternative direction: **Signal Tape**

A dense, timeline-first event tape for developers who want every step visible: fixed two-column role/time rail, thin rules between events, inline tool steps, and stronger use of state color. It feels like a live trace more than a conversation.

```text
┌ Signal Tape ─────────────────────────────────────────────────────────────────┐
│ 12:04:02  YOU   │ Let's work on the availability feature. Read my standard ... │
│ 12:04:03  AGENT │ I have identified three tasks. The first is to define ...   │
│ 12:04:05  TOOL  │ read_file · src/availability.ts · running                    │
│ 12:04:08  AGENT │ I found the availability module and am checking tests.      │
│ 12:04:09  VOICE │ ♪ "I have identified three tasks..."              Esc stop     │
├──────────────────────────────────────────────────────────────────────────────┤
│ SPEAKING ●  Esc stop  F3 mute  F1 help                  4 events · 2 tools   │
└──────────────────────────────────────────────────────────────────────────────┘
```

**When it is useful:** power users scanning long agent runs, or a future `--compact`/`--verbose` view that shows every tool transition. It handles long sessions well if events are collapsible.

**Why it is not the MVP default:**
- High density makes prose replies, the main value, harder to read; role/time columns consume width at 80 columns.
- Inline tool activity competes with the actual answer, increasing visual noise and the temptation to expose logs that should stay quiet.
- Stronger color blocking increases dependence on color and reduces calm; approval could be less distinct when everything is already a highlighted event.
- More filtering/expansion/collapse controls than the MVP needs.

Keep its useful ideas — explicit timestamps, single-line tool summaries, and an event count — as optional details in Chime Rail (metadata muted, tools collapsed by default). Revisit Signal Tape as an explicit compact/diagnostic mode after the core loop is validated.

## 4. Visual language and tokens

### 4.1 Color palette

Semantic tokens only; UI code never uses raw hex values. All text colors meet WCAG AA (≥4.5:1) on both background and panel in both themes; ratios below are calculated WCAG contrast values.

| Token | Dark | Light | Dark contrast (on bg / panel) | Light contrast (on bg / panel) | Use |
|---|---|---|---|---|---|
| `bg` | `#0F1419` | `#F7F4EC` | — | — | Main conversation canvas |
| `panel` | `#161D24` | `#FFFDF8` | — | — | Cards, review bar, approval panel |
| `text` | `#E7EEF5` | `#1E2A32` | 15.82 / 14.53 | 13.34 / 14.42 | Body, labels, full replies |
| `muted` | `#9FB0BF` | `#55636F` | 8.32 / 7.64 | 5.62 / 6.07 | Timestamps, metadata, secondary hints |
| `accent` | `#FFC66D` | `#8A5A00` | 11.94 / 10.97 | 5.39 / 5.83 | Brand tick, focus, `APPROVAL REQUIRED`, primary selection |
| `listening` | `#63D8C4` | `#00695C` | 10.71 / 9.84 | 6.02 / 6.51 | Listening state/marker/indicator |
| `transcribing` | `#86BFFF` | `#1F5FA8` | 9.62 / 8.83 | 5.86 / 6.34 | Transcribing state |
| `thinking` | `#C9B0FF` | `#5B3FA6` | 9.82 / 9.02 | 7.06 / 7.63 | Agent working/tool activity state |
| `speaking` | `#FF9FC5` | `#9B2C63` | 9.71 / 8.92 | 6.51 / 7.04 | Speaking state and voice tag |
| `error` | `#FF8A80` | `#B3261E` | 8.11 / 7.45 | 5.95 / 6.43 | Error markers and error text emphasis |
| `success` | `#86E3A9` | `#1B6E3A` | 11.97 / 10.99 | 5.72 / 6.19 | Transient success confirmations only |

Neutral borders use `#2E3C49` (dark) / `#C8C0B2` (light) at the layout level. Focus and selection use accent + leading `›` + bold/inverse rather than a new fill color; body text stays `text`.

Rules:
- Color is redundant with labels and markers. Test in monochrome and with color-vision deficiency simulation.
- Accent amber is reserved for brand/focus/approval; it is not a general highlight or decorative stripe.
- `thinking` color applies to the state/marker and tool summary only, not tinting the entire assistant message body.
- Error red means an actual error/failure, not "reject" button styling (Reject is a neutral focused option).
- Theme defaults to dark; `--light`/config switches to light. `NO_COLOR` uses monochrome text attributes only.

### 4.2 Type, spacing, and borders

- Terminal-native monospace font only; no font loading or custom glyph dependency.
- Role/state labels: uppercase, bold. Body: regular weight, never dim for main prose. Italics and underline are not used for meaning.
- No blinking text. Dim is limited to timestamps and nonessential metadata (`muted` token).
- Turn spacing: one blank line between turns; two-space rail gutter plus body indentation; no more than one blank line between sections.
- Conversation canvas: fills the terminal up to a readable maximum width of 100 cells (centered when wider); at 80 columns uses the full width; below 72 columns or 20 rows, the TUI shows a resize/plain-mode hint instead of a broken half-layout.
- Prose wraps at word boundaries. Code blocks preserve content and use horizontal scroll or continuation markers rather than altering code; they remain selectable/copyable. Long inline code wraps.
- Borders: single-line for structural boxes (header/footer/transcript review); double-line **only** for `APPROVAL REQUIRED`; no heavy box around every turn. ASCII fallback uses `+ - |` borders.
- Max density: tool activity is one muted line per completed/running tool step, collapsed/trimmed to recent relevant steps; full details remain available in OpenCode or via debug/future expansion. No full tool logs in the transcript.

### 4.3 Voice and feedback cues

- No earcons/chimes by default; the product name is expressed through the amber accent and rail, not sound effects. Optional spoken cues remain off.
- State changes update the footer label immediately. Only `LISTENING` and `THINKING` may show an optional progress animation; both include static text/timers so nothing is lost if motion is disabled.
- `--reduced-motion` disables spinners/progress animation; `NO_COLOR` disables color; `--plain` selects line mode.
- Confirmations (`✓ Message sent`) are inline, brief, and announced without stealing focus.

## 5. Plain line mode (accessibility and fallback)

Plain mode activates with `--plain`, when stdout is not a TTY, when `TERM=dumb`, or as a user preference. It does not use the alternate screen, cursor addressing, or color. Output is chronological and line-oriented so screen readers, logs, and pipes can follow it.

```text
[12:04:02] READY OpenCode 2.6.7 connected · voice on · models ready
[12:04:05] LISTENING 0:07 (F2 stop, Esc cancel)
[12:04:12] YOU (voice, 0:07)
           Let's work on the availability feature. Read my standard and propose a plan.
[12:04:12] SENDING
[12:04:13] THINKING
[12:04:14] TOOL read_file src/availability.ts running
[12:04:22] AGENT
           I have identified three tasks. The first is to define the data model...
[12:04:22] SPEAKING (Esc stops speech)
[12:04:25] APPROVAL REQUIRED action=shell
           command="git push origin main"
           patterns="git push origin main"
           request=per_01J...
           Voice cannot approve. Type A + Enter to allow once, R + Enter to reject:
[12:04:29] PERMISSION REPLIED reject
[12:04:30] READY
```

- Review in plain mode: print the transcript block with `Send, re-record, edit, discard` prompts; typed input is read via standard input lines (standard terminal line editing is available).
- Approval: typed letter only (`A` or `R`) plus Enter; newline confirmation is required; `always` is not offered; EOF/piped stdin never approves and exits with an unresolved-permission notice.
- Speech output is optional; all content is printed, so muting/degrading audio loses nothing. State labels do not depend on punctuation glyphs.
- Plain mode still requires an interactive stdin to answer permissions; if stdin is not interactive, TermChime refuses to answer pending permissions.

## 6. Content and microcopy

- Use short, literal status labels (`LISTENING`, `READY TO SEND`, `APPROVAL REQUIRED`) and sentence-case explanations.
- Show the actual key in hints (`F2`) matching the configured binding.
- Never claim spoken output is complete when truncated: use *"The rest is on screen."*
- Approval copy is factual and neutral: show action, command/resources, patterns, session/request reference; never label a command "safe" or "recommended." State clearly: `Voice cannot approve.`
- Errors state **what failed**, **why if known**, and **what to do next**; include a settings path or command where useful. Do not blame the user or expose raw stack traces.
- Avoid anthropomorphic chatty filler from the UI shell; the agent's own written voice is preserved verbatim on screen.
- Sensitive values: never echo the OpenCode password, tokens, or raw transcript content into logs or plain-mode hints.

## 7. Screen inventory for the MVP

| Screen/component | Required content | Notes |
|---|---|---|
| Preflight / startup | Project, OpenCode URL/version status, model readiness, mic/output status, session selection (`--session` or new) | Compact checklist; failures show actionable fixes; no voice enabled until checks relevant to current action pass |
| Conversation | Context bar, rail turns, tool lines, voice metadata, footer state/hints | Main screen; scrollable; new output does not yank user away from reading unless at bottom |
| Listening strip | `[mic]`, elapsed, current key, cancel hint, privacy note | No hidden capture; visible from start to stop |
| Transcript review | Verbatim transcript, send/re-record/edit/discard | Mandatory before sending voice prompts |
| Inline edit | Editable text, cursor, save/cancel hints | Enter saves to review; does not send |
| Approval card | Action/resources/patterns/session/request, focused choice, voice notice | Default Reject; blocking; no timeout |
| Interrupt confirm | Warning that running turn will stop; focused Continue default, Stop agent selectable | Triggered only by F4 |
| Help overlay (F1) | Key map, voice settings, model/device names, OpenCode version/URL, log path, plain-mode tip | No secrets |
| Error/notice cards | Problem, next action, retry/dismiss if applicable | Non-fatal notices never block reading |
| Muted/reconnecting indicators | Persistent state label + what still works | Text output remains usable |

## 8. Accessibility checklist

- [ ] Full keyboard operation for every action; no mouse-only controls.
- [ ] Every state has a visible text label and non-color marker; palette passes ≥4.5:1 text contrast in both themes.
- [ ] Focus is always visible with a non-color cue (`›` + bold/inverse), and approval default focus is Reject.
- [ ] `NO_COLOR`, `--plain`, non-TTY, `TERM=dumb`, and `--reduced-motion` paths work and are documented.
- [ ] Plain mode preserves reading order, avoids alternate screen, and allows typed approval from an interactive stdin only.
- [ ] Minimum 80×24 layout verified; narrower/smaller terminals degrade to a clear message or plain mode without clipped key hints.
- [ ] Speech/TTS is never required to read or operate the app; all spoken content (except intentionally skipped code/diff/logs) is visible in text.
- [ ] No essential motion, flashing, sound, or timed dismissal; permission requests never time out.
- [ ] Sanitization strips ANSI/OSC/control sequences and untrusted Rich markup before display; test with hostile-looking text containing markup and escape sequences.
- [ ] Manual check with Windows Narrator in Windows Terminal/PowerShell plain mode before release.
- [ ] Long permission resources wrap without hiding the command head; key hints stay visible at 80 columns.

## 9. Design QA scenarios

1. 80×24 terminal: full turn + speaking footer; listening strip; approval card; error card all fit without clipped hints.
2. 120-column terminal: canvas centers at max 100 cells; conversation remains readable.
3. Code-heavy reply: fenced code/diff displays on screen unmodified (sanitized only), horizontal overflow is navigable/copyable, and spoken projection skips it.
4. Malicious agent text with `[bold]`, escape sequences, or 300-character unbroken token: displays as plain safe text, wraps, does not style or corrupt the UI.
5. Permission with long command and many patterns: wraps, all fields reviewable, default focus is Reject, single letter never sends, voice input has no effect.
6. Permission answered by another OpenCode client: card dismisses and displays the resolved-elsewhere notice.
7. `NO_COLOR=1` and `--plain`: all states and both approval choices are clear by label/text; `A`/`R` alone do not send in TUI, typed letter + Enter works in plain mode.
8. Screen reader reading plain-mode startup through approval: order is logical, no alternate screen, no color dependence.
9. Lost audio device mid-speech: playback stops, muted/nonfatal notice appears, text remains scrollable.
10. F4 with running agent: confirmation defaults to Continue; only selecting Stop agent + Enter interrupts.
