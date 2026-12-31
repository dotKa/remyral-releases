# Remyral 0.12.2

### Changed

- Runtime pins moved to the newest releases (each older than the 24 h minimum release age): Claude Code Agent SDK
  0.3.335 / CLI 2.1.335 → 0.3.358 / 2.1.358, Codex 0.173.0 → 0.180.0, Pi 1.8.0 → 1.12.0; OpenCode stays at 1.19.6
  (still the newest). Behaviour to know: Claude Code 2.1.347+ asks for approval of "read-only" shell commands that
  use shell syntax (`$`, brackets, assignments, comments) and refuses them in jobs whose policy denies without asking.
  Machines keep the runtimes they have until the owner installs the new pins through a worker release; the previous
  pins (2.1.335, 0.173.0, 1.8.0) stay installable.
- Model catalog 2026.12.31-1: Claude Opus 5.6 (`claude-opus-5-6`), Claude Sonnet 5.6 (`claude-sonnet-5-6`) and
  Claude Fable 5.2 (`claude-fable-5-2`) are listed for Claude Code, and Opus / Sonnet 5.6 for Pi; the Claude Code
  aliases `opus` and `best` now resolve to Opus 5.6, `sonnet` to Sonnet 5.6, `fable` to Fable 5.2 (as the pinned CLI
  resolves them on the Anthropic API). Codex gains GPT-6.3-Astra (its new default), GPT-6.2-Sol, GPT-6.2-Astra and
  GPT-6.1 Terra; GPT-6.1-Sol's context window is corrected to 500K. Older models stay listed. Needs control plane 0.12.2
  (catalog shown in the console) and worker 1.2.34 (Claude Code aliases a machine reports).

### Security

- The Pi runtime image no longer overrides semver: Pi 1.12.0 depends on the fixed 7.8.6 itself
  (GHSA-rfgr-cjwv-66j6). The minimatch 11.0.30 override stays (Pi 1.12.0 still requires 11.0.13).
