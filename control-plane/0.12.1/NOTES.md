# Remyral 0.12.1

### Added

- Shared agent memory, "one memory" (ADR-0070 amendment 2026-12-31): `remyral-worker memory-mcp` now also works in
  folders no Remyral project is bound to (no git remote, or no project you can see uses it). `memory_context` then
  returns the platform policy, the global rules and — with **My personal rules** (`memory:personal`) — your personal
  rules, never any project's items, in the same block whose header says no project is bound and how to bind one
  (the project's repository in the console, or `--project`); `memory_search` searches your global and personal
  records by keywords. Proposals still need a project ("Not filed: bind a project to propose" — there is no personal
  suggestions inbox yet; no migration). New route `GET /memory/agent/search` (`project` optional);
  `GET /memory/agent/context` accepts no `project` (answer `project: null`). An ambiguous remote (several projects)
  is still an error. Needs control plane 0.12.1 and worker 1.2.33.

### Changed

- `memory_search` of `remyral-worker memory-mcp` calls `GET /memory/agent/search` instead of `GET /context/search`
  (same results with a project). A repository set on a project while the server runs is picked up by the next call
  (only a match is cached).

### Fixed

- `GET /memory/agent/context`, `GET /memory/agent/search` and `POST /memory/agent/proposals` with a project that does
  not exist or that you cannot see answer `404 project_not_found` (the same for both). Before, a made-up project id
  silently returned only the global and personal rules (owners and admins), and an owner / admin could file
  suggestions under it; the MCP tools now report the unknown project plainly.

- Shared agent memory: `remyral-worker memory-mcp` could not find the project from the working folder's git remote (the
  master answered `400 invalid_repository`), because it sent the bare `host/path` the master does not accept as a
  remote. It now sends it as an `https://` URL (still without any credential from the remote). Worker only.

### Security

- ws 8.23.1 → 8.23.4 in the master and the worker (GHSA-25qv-j4h4-x525, GHSA-8862-65x6-997w, GHSA-rx28-c24h-x234,
  GHSA-w7p6-25gg-jppr; high, denial of service while parsing WebSocket frames), also in the Pi runtime image lock.
