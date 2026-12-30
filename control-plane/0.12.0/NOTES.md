# Remyral 0.12.0

### Added

- Shared agent memory (ADR-0070): `remyral-worker memory-mcp` is a stdio MCP server, shipped in the signed
  worker bundle, that lets the agents you run on your own computer — Claude Code, Codex CLI, Gemini CLI — use
  Remyral's memory. `memory_context` gives them the same typed bundle a Remyral job gets (platform policy, global
  rules, your personal rules, project rules, decisions, facts, lessons; runtime lessons for Claude Code / Codex),
  rendered once by the master as one fenced data block; `memory_search` searches current records (semantic only where
  the project consented); `memory_propose` files a lesson / fact (rule / decision on request) as a memory suggestion
  through the unchanged pipeline (secret scan, de-duplication, auto-learning — rules and decisions always wait for a
  person), shown in the inbox as "Proposed by `<agent>` running outside Remyral". It uses your personal API token
  (token file must be `chmod 600`, or `REMYRAL_TOKEN`; never logged), never the machine's worker identity; the project
  comes from the git remote of the working folder or `--project`. New token scopes **Memory proposals**
  (`memory:propose`) and **My personal rules** (`memory:personal`, personal tokens only, default off — your own
  personal rules only); new routes `GET /memory/agent/context`, `GET /memory/agent/projects`,
  `POST /memory/agent/proposals` (5 items per request, 20 per token per hour, 100 per person per day; audited).
  Setup for each agent: docs/guide/en/shared-agent-memory.md. Migration 0226 (additive; before rolling the master back
  remove `external` suggestions, see the migration). Needs control plane 0.12.0 and worker 1.2.32.

### Changed

- `GET /context/bundle` called with an API token no longer includes the token owner's personal rules unless the token
  has the new `memory:personal` scope (console sessions unchanged).

### Fixed

- Usage limits, "Ask before switching runtime" (#60): a new job created while its own runtime is still at its usage
  limit is no longer placed on a fallback runtime without asking. With the setting on (project policy, else the
  workspace default) it stays queued and gets its own `runtime.fallback` approval card, opened once per job (not on
  every scheduling pass) and only when a fallback could take it now: approve → it starts on the fallback; reject or
  expiry → it waits for the reset; the reset first → the card is withdrawn and it starts on its own runtime. The queue
  screen says why it waits. Auto / autonomy modes still cannot grant it; with the setting off nothing changes. No
  migration and no worker change (docs/design/p11-usage-limit-fallback.md §13.3).
- Worker: four races behind load-flaky tests (issue #51). A CAPABILITIES snapshot taken before a change (an applied
  panel configuration, a runtime install) could be sent after the one taken afterwards, leaving the master with the old
  picture until the next re-send; an older snapshot is now dropped once a newer one was sent. A service's record writes
  now run in order, so a write from while the process still ran can no longer land after the shutdown's: the restarted
  worker read a stale pid and killed that process group, and a removed service's directory could be re-created. A
  service's first output lines (written while its record was being saved) no longer go missing from its log. Stopping
  the assistant host now waits (bounded) for turns that are still starting, which created their session after the stop
  and left it and its scratch directory behind.

### Security

- Dependency advisories patched: hono 4.13.28 instead of 4.13.22 in the Claude Code runtime's lockfile and its
  rollback pin (GHSA-fchq-xxfc-3c5m, low; SDK and CLI pins unchanged; the control plane already uses 4.13.28), and
  minimatch 11.0.30 instead of 11.0.10 (GHSA-p9q2-3w37-w9wr, moderate) in the Pi runtime's lockfile and its 1.6.0
  rollback pin and in the workspace's lint tooling. The runtime fixes reach workers with the next worker release; a
  machine that already has the same runtime version installed keeps the old packages until it is reinstalled.
