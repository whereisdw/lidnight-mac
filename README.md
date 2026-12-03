<p align="center"><img src="icon.png" width="96" alt="Lidnight icon"></p>

<h1 align="center">Lidnight</h1>
<p align="center"><b>The Mac menu bar command center for AI coding agents — every session, 429 quota cooldown, cost and Mac resource in one place. Close the lid and the work keeps going.</b><br>
Claude Code · Codex · Antigravity · Gemini CLI · Kiro · Ollama · LM Studio and 45+ more · Apple Silicon · macOS 13+</p>

<p align="center">
<a href="https://lidnight.app/en/"><b>Website</b></a> ·
<a href="https://lidnight.app/download/Lidnight.dmg">Download (free)</a> ·
<a href="https://lidnight.app/en/team/">Team Control Plane</a> ·
<a href="https://lidnight.app/en/intel/">AI Agent News</a> ·
<a href="https://lidnight.app/en/security/">Security</a> ·
<a href="https://lidnight.app/en/guides/">Guides</a> ·
<a href="https://github.com/whereisdw/lidnight-mac/issues">Issues</a>
</p>

<p align="center"><a href="https://lidnight.app/en/"><img src="demo.jpg" width="720" alt="30-second demo: close the lid, Claude Code keeps working, approve from your phone, the Mac sleeps when it's done"></a></p>

```bash
brew install whereisdw/tap/lidnight
```

Using Claude Code? The [Lidnight plugin](https://github.com/whereisdw/lidnight-claude-plugin) adds `/lidnight:awake`, `/lidnight:status` and `/lidnight:sleep`:

```text
/plugin marketplace add whereisdw/lidnight-claude-plugin
/plugin install lidnight@lidnight
```

## Why

Close a MacBook with no external display and macOS sleeps — and your Claude Code / Codex run stalls a few minutes in. `caffeinate` only blocks *idle* sleep, and `sudo pmset -a disablesleep 1` works but stays on until you remember to undo it (heat, drained battery, a hot bag).

Lidnight turns lid-closed sleep prevention **on while agents are actually working, and off when they're done**.

## What it does

- **Lid closed, even on battery** — through a small helper that only runs a fixed list of power commands. A watchdog restores sleep settings if the app quits; after a power loss they're restored at the next boot.
- **Knows when the work is done** — Claude Code and Codex precisely via their hooks; Antigravity and Gemini apps via local `~/.gemini` session logs and SQLite state; 45+ other tools (Gemini CLI, Aider, Kiro CLI, Ollama, LM Studio…) from process and GPU activity. Sleeps 10 minutes after everything goes quiet.
- **Continue after a limit reset** — when Claude Code or Codex stops on a 5-hour or weekly limit, choose per agent whether it picks the task back up after the reset. Claude Code continues on its own after a 5-hour reset and Lidnight keeps the Mac awake until then; when an agent wouldn't continue on its own (weekly limit, long sleep), Lidnight sends a one-line "please continue" via Claude Code's official session messaging or `codex queue`.
- **Antigravity & Gemini quotas without extra API calls** — reads local `~/.gemini/antigravity*/log/cli-*.log` for active 429 cooldowns (`Resets in ...`) and `~/.gemini/antigravity*/conversations/*.db` (`gen_metadata`) + Gemini CLI `.jsonl` transcripts for today's tokens and API cost estimates. Also available standalone via MIT open-source [`lid-check --team-summary`](https://github.com/whereisdw/lid-check).
- **AI Agent News (`The Late Edition`)** — curated daily releases, outages, and security advisories across AI coding tools built right into the menu bar, on [lidnight.app/en/intel/](https://lidnight.app/en/intel/), and via RSS at [`feed.xml`](https://lidnight.app/en/intel/feed.xml).
- **Approve from anywhere** — answer Claude Code permission prompts from a Mac notification, the menu bar, a bunny next to the notch, or your phone (end-to-end encrypted; `rm -rf` / `git push` / `sudo` stay Mac-only).
- **Heads-ups that save a run** — a ping the moment Codex asks you a question (it may go ahead with its suggested answer if you don't reply), a warning when a usage limit drains fast enough to run out before the reset, and a nudge when finished Claude Code sessions leave processes eating memory (Clean up ends only those).
- **Safety** — alert at 42 °C, sleep at 45 °C or at a battery floor you set.
- **Limits & usage** — Claude/Codex 5-hour and weekly limits, tokens and estimated cost, a bunny per agent in the menu bar.
- **Dashboard** (free) — one window for every agent session: a one-line status, a zoomable timeline (1 hour to 30 days) and work by project; a **service map** with each session's CPU, memory, disk I/O and network (child processes included), the Codex runs, MCP servers and sub-agents it started, and lines for messages between sessions such as an orchestrator and its workers (only sender and recipient are read, never the content); monitors with stated rules; AI setup (MCP servers, plugins, skills, hooks, permissions); usage and cost by AI, model and project; Mac resources. ⌘K to find anything. Everything stays on the Mac.

<p align="center"><img src="menubar-approval.png" width="380" alt="Menu bar window with a Claude Code approval request"></p>

<p align="center"><img src="dashboard.png" width="720" alt="Lidnight dashboard overview with status, counts, a timeline and work by project (sample data)"></p>

## Pricing & Teams

Free with the lid open: AI Auto mode, battery & heat protection, limits, approvals on the Mac.
Personal Pro (one-time, no subscription) keeps going with the lid closed, including on battery, plus auto-start, phone alerts and approvals, notch approvals and more: $9.99 for 1 Mac · $14.99 for 3. Every download includes a free trial of everything in Pro (5 lid-closed runs or 14 days, whichever comes first), no payment details needed. 14-day refund. Current prices: https://lidnight.app/en/buy/

Engineering teams (5+ seats) can audit spend locally with [`lid-check --team-summary`](https://github.com/whereisdw/lid-check) and apply for the planned **$19/seat/mo Team Control Plane** (zero-code-egress spend caps, centralized approval policy, pooled licensing): https://lidnight.app/en/team/

## Privacy

No account. Your code and conversations never leave the Mac. The app sends only five anonymous daily counts (like "purchase screen opened", no device or ID), and you can turn that off in Settings. Phone status is encrypted on the Mac (AES-GCM) and commands are one-time HMAC signatures — the relay can't read them. Details: https://lidnight.app/en/security/

## Support

Bug reports and feature requests: [open an issue](https://github.com/whereisdw/lidnight-mac/issues) or email support@dawonlabs.com.
This repository hosts the README and issue tracker; Lidnight itself is a closed-source, notarized app from Dawon Labs.
