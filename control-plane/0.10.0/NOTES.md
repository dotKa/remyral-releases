# Remyral 0.10.0

### Changed

- The Claude Code runtime pin moved from Agent SDK 0.3.310 / CLI 2.1.310 to Agent SDK 0.3.335 / CLI 2.1.335. A live
  approval-mode switch that Claude Code answers with another permission mode than the one asked for is now reported
  as partial. Machines keep the Claude Code they have until the owner installs the new pin through a worker release;
  the previous pin (2.1.310) stays installable.
- The Codex runtime pin moved from 0.164.0 to 0.173.0; the vendored app-server protocol types were regenerated from
  the new binary. Machines keep the Codex they have until the owner installs the new pin through a worker release; the
  previous pin (0.164.0) stays installable.
- The OpenCode runtime pin moved from 1.19.4 to 1.19.6 (upstream fixes: a failed TUI worker request no longer
  hangs, oversized image histories and too-large request bodies no longer fail the turn). Machines keep the OpenCode
  they have until the owner installs the new pin through a worker release; the previous pin (1.19.4) stays
  installable.

### Security

- Web console build tooling: vite 8.3.7 instead of 8.3.4 (GHSA-p4f5-76q4-ffq7, critical: a network-exposed vite
  development server allowed remote code execution). Only `vite` dev/preview servers were affected; the console
  that the control plane serves is a static build and never ran vite. (#26)
- The Pi runtime pin moved from 1.4.0 to 1.6.0, which removes the undici and minimatch advisories of the Pi runtime,
  and the Claude Code runtime's lockfile takes the patched hono and @hono/node-server (its SDK and CLI pins are
  unchanged). Machines keep the Pi they have until the owner installs the new pin; the previous pin stays installable.
- The Pi runtime pin moved from 1.6.0 to 1.8.0, which removes the cross-spawn (critical) and minimatch advisories of
  the Pi runtime. Machines keep the Pi they have until the owner installs the new pin through a worker release; the
  previous pin (1.6.0) stays installable.
- The Pi 1.8.0 runtime now installs minimatch 11.0.10 instead of 11.0.9 (GHSA-3924-r96c-gp9w, low) through an npm
  override; Pi 1.8.0 itself requires 11.0.9 exactly. New Pi 1.8.0 installs get it from the next worker release; a
  machine that already has Pi 1.8.0 keeps 11.0.9 until the owner reinstalls Pi 1.8.0 on it.
- Development tooling: eslint 10.16.0 and typescript-eslint 8.74.0, which no longer pull in the vulnerable minimatch
  10.x.
- semver 7.8.6 instead of 7.8.5 (GHSA-rfgr-cjwv-66j6, moderate, ReDoS). Master: bullmq 6.3.11 → 6.7.14, which
  requires semver 7.8.6; fastify 5.12.8 now resolves semver 7.8.6 as well. The Pi 1.8.0 runtime installs semver
  7.8.6 through an npm override (Pi 1.8.0 to 1.10.0 require 7.8.5 exactly); as with minimatch, new Pi 1.8.0 installs
  get it from the next worker release, and a machine that already has Pi 1.8.0 keeps 7.8.5 until it is reinstalled. (#23)
- Dependencies with published advisories were updated to their patched releases: cross-spawn 7.0.6 to 7.1.2
  (GHSA-ghv9-86vm-4v8m, critical; also in the Claude Code runtime's lockfile, whose SDK and CLI pins are unchanged),
  react-router 8.4.0 to 8.5.3 in the web console (GHSA-2rq8-3rm6-2w8f, GHSA-qhgm-jj2j-75wj, high) and ws 8.22.0 to
  8.23.1 in the master and the worker (GHSA-37g9-w4hg-h9qr, high). (#11)
- Regular expressions that ran on untrusted text (the link checker's page and stylesheet scanner, workflow template
  parsing, protocol text helpers, usage-limit reset times, memory statements and Turkish suffix handling) could
  backtrack for seconds on crafted input; they are now linear, with tests on pathological input. Regular expressions
  built from a node id or a group name escape every metacharacter, npm scoped package names encode every `/`, and
  a draft summary labels an HTTP output "Slack" only for slack.com or one of its subdomains. (#8)

### Fixed

- Worker: the first CAPABILITIES of a session no longer wait for the container engine CLI (`docker version`, up to
  15 s) to decide on code-node support; the last answer is sent at once and CAPABILITIES are re-sent when the
  background check changes it. Job admission still waits for the check. (#14)
- Worker (Windows): the worker connects without waiting for the PowerShell job runner self-test, which took 5 to 19 s
  on a cold PowerShell, so a machine booting no longer stays offline that long. Host jobs are declined until the
  self-test answers, then CAPABILITIES are re-sent. (#15)
- Worker: stopping the worker no longer leaves background work running that writes into the data directory after the
  worker counts as stopped. The runtime rebuild after a new panel configuration (or a vault credential change), the
  runtime account folder sync, the first runtime probes, the package cache and kept-workspace sweeps, and a tool
  detection, disk clean-up, login check or usage probe already under way now finish before the worker stops (bounded
  at 15 s); nothing new starts once it stops, the delayed first usage probe is cancelled, and a line logged after the
  stop no longer re-creates `logs/worker.log`. (#25)
- Worker (Windows): stopping the worker while its startup job runner self-test was still running left that PowerShell
  process behind, holding `remyral-jobrun.ps1` in the data directory open. The worker's stop now cancels the
  self-test and waits until its process has exited (and for a per-job account self-test already under way).
- Machines: a finished login Check (or login / logout) now stores the runtime's new login state before the operation
  reads as finished, so the machine page no longer briefly shows the old state (for example Unknown) right after a
  Check completes.
- Recovery: when a worker reconnected while the master was reconciling one of its lost jobs, the master could retry
  the job instead of resuming the attempt the worker was still running; the worker then declined the retry ("another
  attempt of this job is running here"). The reconciler now decides on one consistent view of the worker's report.
- Git flow: merges approved together ("Birleştirmeleri birlikte onayla") could run in a different order than they
  were approved, so a later merge of the same file could land first and the earlier one was refused with
  "conflicts: …". Merges into one target now always run in approval order (migration 0223 records it). (#4)
- Ops chat: when an answer ended (done, stopped or failed), the conversation could briefly show no running turn
  before the answer or its error line was stored; a message sent in that moment was placed before the answer it
  followed, and Retry could see the user's message as the last one. The end of a turn and its answer or error line
  are now stored together, and the turn shows as running until they are.
- Services: the `service.url_up` / `service.healthy` / `service.down` / `service.removed` events of a stored change
  were emitted only after a further read, so a reader could already see the new state without its events, and a
  concurrent change could make one event compare the wrong rows. They are now computed from the row before and after
  the same statement and emitted as it returns.
- Worker: stopping the daemon did not wait for an update health-file write that a heartbeat had just started, so the
  write could still land in the data directory after the daemon reported it had stopped. The stop now waits for it.
- Runtime capability verification ("Doğrula"): a cancel that reached the worker just after every check had been
  decided was answered as accepted, yet the verification still reported "succeeded". Once a cancel is accepted the
  verification now ends "cancelled"; its complete evidence is still delivered and stored.
- Console (English): the chat composer's command chips and `/` list showed the Turkish commands and hints
  (`/iş New job`, `/yayınla Deploy`), and a command was sent with a Turkish intent line. The English console now uses
  English commands (`/job`, `/deploy`, `/approvals`, `/limits`, `/machine`, `/cancel`, `/rerun`) with English hints
  and intent lines; the Turkish console keeps `/iş`, `/yayınla`, … Both languages' commands (and the ASCII forms
  such as `/is`) are accepted in either language, so typed habits and saved texts keep working.
