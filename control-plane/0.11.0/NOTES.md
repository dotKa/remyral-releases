# Remyral 0.11.0

### Added

- Try-it mode: `remyral-ctl try up` runs the control plane on one computer at `http://127.0.0.1:8787` from the same
  signed release and digest-pinned images as a server install — macOS, Linux or Windows in WSL 2, with Docker Desktop or
  Docker Engine, without root, a domain or TLS, published on the loopback interface only. Create the owner with the
  printed setup token, open the console and pair a worker on the same computer (`ws://127.0.0.1:<port>/v1/worker`);
  `try status | token | down | remove-data --confirm-delete` manage it. The console shows a "Try-it mode … not for
  production" band. The master's `REMYRAL_TRY_LOCAL` switch is refused unless the console origin is loopback http; in
  it the master answers only requests addressed to 127.0.0.1 / localhost (421 otherwise) and sends the session cookies
  as `remyral-try-*` without Secure (Safari drops Secure cookies on `http://localhost`). Releases now ship
  `compose.try.yaml` and `try-proxy.yml`; `remyral-ctl install` keeps refusing macOS and Windows and now also refuses
  Docker Desktop (docs/ops/try-it-local.md, ADR-0069, issue #53).
- Documentation: the first English end-user guides, under `docs/guide/en/`: installing the console as a phone app with
  push notifications (`mobile-app.md`), what a job does at a usage limit (`usage-limit-fallback.md`) and the
  master-managed merge of several agents' branches into one PR (`merging.md`). They follow the current console (its
  English labels) where the Turkish originals had fallen behind, and the Turkish originals are corrected to match
  (Turkish console labels; OpenCode can open sub-jobs; the Web Push key can be generated in Settings → Server settings);
  `docs/guide/README.md` lists them and says how to add more translations.
- Worker: when a job continues after a usage limit on a fallback runtime (or with another account, or in a fresh
  session), the new runtime now gets a handoff from the previous one instead of only a short continuation note: the
  files changed so far (`git diff --stat` against the job's base commit), the plan steps of its last TODO list with
  the finished ones marked, its last message (never the provider's limit text) and the earlier progress — fenced as
  untrusted data and bounded to 16 KiB. The facts are kept with the parked attempt; no master change
  (docs/design/p11-usage-limit-fallback.md §13.1).
- Usage limits: an optional "Ask before switching runtime" setting in the project usage-limit policy and the workspace
  default (off by default). When on, a job that would move to a fallback runtime after a usage limit waits for the
  reset instead and opens an approval card (`runtime.fallback`) showing the limit, the target runtime and the handoff
  (files changed, plan steps, last message). Approve: it continues on the fallback in the same workspace at once.
  Reject or expiry: it keeps waiting for the reset. If the reset comes first, the card is withdrawn. Autonomy and auto
  mode cannot grant it. The job page's pause card links to the open card. Needs migration 0225 and, for the handoff on
  the card, the new worker (docs/design/p11-usage-limit-fallback.md §13.2).

### Fixed

- Worker: an `ops.cancel` that reached the worker right after it accepted a cancellable remote operation (runtime
  install / verify / capability verify, tool install, MCP install, code image prepare), while it was still writing
  its replay-protection state, was refused `not_running` and the operation then ran to completion ("Cancel did
  nothing"). The operation's abort controller now exists from the moment the command is accepted: the cancel is
  answered `succeeded` and the operation ends `cancelled` without starting. (#27)
- Worker: a runtime verification (`runtime.verify`) cancelled after its candidate was staged (during the self-test,
  the adapter probe or the cleanup) was answered "cancelled" and still ended `succeeded`, so the master could record
  the version as a verified candidate. Once the worker accepted the cancel, the operation now ends `cancelled`; the
  complete report is still delivered. Same rule as the capability verification. (#28)
- Linux worker: every CAPABILITIES message (the Sandbox card's status and the sandbox readiness) waited for the
  container engine (`docker info`, 15 s timeout, plus an image check per enabled runtime, the status asking each
  runtime twice), so a slow or still-starting engine delayed the machine's first CAPABILITIES by up to 15 s per
  check. CAPABILITIES now carry the last answer (or "checking the container engine") at once, one background check
  runs at a time, and CAPABILITIES are re-sent when the answer changes; a sandbox Prepare makes it ask again. Job
  admission still waits for the real check. Off Linux the container engine is no longer asked for the status at
  all. (#30)
- Control plane: a job waiting for a runtime re-login (`jobs.loginWaitMinutes`, default 30) restarted its wait whenever
  the machine dropped off for a dispatch pass and came back still signed out, so a machine that disconnected at least
  once per wait period kept the job queued forever. The wait now starts at the first pass that found the runtime
  signed out and survives passes that store other reasons, until the job is placed (migration 0224 adds
  `job_schedule_status.login_wait_since`). (#29)

### Security

- The Pi 1.6.0 rollback pin (the previous pin, kept installable as the one allowed downgrade) now installs
  `cross-spawn` 7.1.2, `minimatch` 11.0.10 and `semver` 7.8.6 instead of 7.0.6, 11.0.3 and 7.8.5 (GHSA-ghv9-86vm-4v8m,
  critical; GHSA-m6qr-m48x-3xhh, GHSA-w3gc-668g-rf8f, GHSA-cf2h-pxjq-68xw, high; GHSA-c859-jr93-m5j4,
  GHSA-hqmv-qgp3-jx75, GHSA-rfgr-cjwv-66j6, moderate), the versions the current Pi 1.8.0 install already uses. A
  rollback to Pi 1.6.0 gets them from the next worker release; a machine that still has a Pi 1.6.0 install keeps the
  old versions until Pi 1.6.0 is reinstalled on it.
- Worker: an `ops.cancel` for a runtime install that had already activated the new version was answered `succeeded`
  although it could no longer change anything; the install then ended `succeeded` and the console showed a cancel
  that had no effect. From the activation step on the cancel is now refused (`not_running`, "can no longer be
  cancelled") and the install still ends `succeeded`. A cancel that lands before activation, also after the last
  download, still cancels the install. (#48)
