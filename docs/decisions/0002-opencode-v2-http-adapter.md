# ADR-0002: Integrate OpenCode through an isolated V2 HTTP/SSE adapter

- **Status:** Proposed (for approval; depends on user upgrading/testing OpenCode V2)
- **Date:** 2026-12-24
- **Related:** `ARCHITECTURE.md` §3.1, §4, `docs/RESEARCH.md` §4, `planning/research/opencode-integration.md`, `planning/research/opencode-openapi-v2.json`

## Context

- The target machine has **OpenCode V1 `1.19.5`** installed. npm's `opencode-ai`/`@opencode-ai/sdk` V1 line was `1.19.6` at research time.
- Official documentation now describes **OpenCode V2**; npm packages `@opencode/cli`, `@opencode/client`, `@opencode/sdk` were `2.6.7`. V1 and V2 use the same `opencode` command and cannot normally be installed side by side.
- V2 exposes a local HTTP API and SSE event stream, service registration, Basic auth, session create/prompt/message endpoints, approval endpoints, and permissions with durable `always`. There is no official Python SDK found.
- V2's event stream is **live-only**: no replay; disconnects miss events; the client must resubscribe, snapshot/resync, and deduplicate.
- V2 `always` saves patterns to the project; `reject` rejects other pending requests in that session. V2 docs state non-interactive clients must handle approval requests and configured deny rules remain enforced.
- V1 and V2 differ in paths, event names, permission config, approval semantics, and SDK. Supporting both in the MVP would double the risk and test surface.

## Decision

Target **OpenCode V2 only** for the MVP through an isolated `AgentAdapter` module:

- Use a raw async HTTP client (`httpx`) plus a small SSE parser; do not require Node at runtime and do not scrape the terminal/PTY or read OpenCode's database.
- Own URL/password discovery, Basic auth, loopback enforcement, per-request location/directory handling, version gating on `/api/info`, SSE reconnect, message/permission snapshots, and deduplication inside the adapter.
- Use `POST /api/session/{id}/prompt` with a stable idempotency `id`; on ambiguous timeout/disconnect, resync before any retry and never duplicate an accepted prompt.
- Map only needed operations to normalized events; unknown event types are ignored without crashing.
- Normalize discovery/connection/version failures to clear preflight errors; if version/schema is incompatible, fail closed (no sending, no permission replies).
- Do not spawn or upgrade OpenCode automatically. The user manages their OpenCode V2 service and test upgrade. The exact Windows discovery path and live event/approval behavior must be validated in D-1a before implementation foundation is approved.
- MVP permission decisions are only `once` and `reject`; `always` is deferred (see ADR-0004).
- Do not use the provider-backed experimental speech endpoints or depend on forms in the MVP.

## Consequences

- Positive: aligns with current docs and avoids building on a legacy surface; one adapter, one test target; Python runtime unaffected by Node 22/OpenTUI gaps.
- Negative: requires the user to approve and perform a V2 upgrade/test; V2 `/api/*` surface is still marked new/experimental in places, so adapter churn is a real risk; no official Python SDK means we own discovery/reconnect/schema handling.
- Requires building a contract fixture set from the live spike and pinning the tested OpenCode version range; upgrading OpenCode becomes an explicit test event.
- If V2 live behavior contradicts the downloaded OpenAPI or permission/form semantics are unsafe, stop at D-1a and re-evaluate rather than trusting the spec.

## Alternatives considered

| Alternative | Assessment |
|---|---|
| Target installed V1 `1.19.5` via legacy `/session`, `/event`, `/permission` | Lower immediate setup change, but builds on a legacy surface, abandons V2 durable permission changes/current docs, and guarantees a second migration later. Only revisit if the user explicitly rejects upgrading and accepts a migration path. |
| Spawn `opencode run` and parse output | `run` is non-interactive and auto-rejects permission asks unless dangerously auto-approved; its JSON stream is not the full server SSE. Unsuitable for shared sessions and permission relay. |
| Use `@opencode/client` in a Node sidecar | Official and viable fallback if Python adapter churn becomes expensive, but adds a second runtime/IPC surface for the MVP; keep as contingency. |
| OpenCode plugin | Runs inside OpenCode with its trust and install/config burden; not a clean external voice-client boundary. |
| ACP | More protocol surface than needed for a terminal voice layer sharing an existing server session; V2 server HTTP/SSE is the direct documented path. |
