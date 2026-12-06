<p align="center"><img src="icon.png" width="96" alt="Lidnight icon"></p>

<h1 align="center">Lidnight</h1>
<p align="center"><b>The Mac menu bar app for AI coding agents: keep your MacBook awake with the lid closed while Claude Code, Codex, and local agents work, then let it sleep automatically.</b><br>
Claude Code · Codex · Antigravity · Gemini CLI · Kiro · Ollama · LM Studio and more · Apple Silicon · macOS 13+ (Intel Macs are not supported)</p>

<p align="center">
<a href="https://lidnight.app/en/?from=github"><b>Website</b></a> ·
<a href="https://lidnight.app/en/buy/?from=github"><b>Pricing</b></a> ·
<a href="https://lidnight.app/download/Lidnight.dmg">Download DMG</a> ·
<a href="https://lidnight.app/en/intel/?from=github">AI Agent News</a> ·
<a href="https://lidnight.app/en/security/?from=github">Security</a> ·
<a href="https://lidnight.app/en/guides/?from=github">Guides</a> ·
<a href="https://github.com/whereisdw/lidnight-mac/issues">Issues</a>
</p>

<p align="center"><a href="https://lidnight.app/en/?from=github"><img src="demo.jpg" width="720" alt="Lidnight menu bar app: close the lid, agents keep working, approve from your phone, and the Mac sleeps when work finishes"></a></p>

```bash
brew install whereisdw/tap/lidnight
```

Using Claude Code? The [Lidnight plugin](https://github.com/whereisdw/lidnight-claude-plugin) adds `/lidnight:awake`, `/lidnight:status`, and `/lidnight:sleep`:

```bash
claude plugin install lidnight --marketplace whereisdw/lidnight-claude-plugin
```

## Three Moments Overnight Runs Stop (Real v1.11.90 UI)

### 1. Close the lid, even on battery
Lidnight keeps Claude Code, Codex, Kiro, Gemini CLI, and Antigravity running with the lid closed, sleeps 10 minutes after work ends, and enforces 10% battery and 42°C/45°C thermal cutoffs.

![Lidnight v1.11.90 closed-lid awake menu bar and Power & protection settings](./assets/card-1-lid-closed.png)

### 2. Approval waits and encrypted phone approval
Blocked sessions surface in the menu bar, macOS notification, and notch. Approve or queue the next instruction in a mobile browser over AES-GCM `/remote/` (destructive commands stay Mac-only).

![Lidnight v1.11.90 menu bar approval card and encrypted mobile /remote/ screen](./assets/card-2-approval-remote.png)

### 3. Limit-reset auto-resume and temporary error auto-retry
Opt in per agent to continue once per 5-hour or weekly reset (with Mac and phone alert if sending fails), and opt in to auto-retry temporary Claude Code server or overload errors.

![Lidnight v1.11.90 Settings AI setup Behavior panel for limit-reset resume and service error retry](./assets/card-3-limit-resume-retry.png)

- Download & details: [lidnight.app](https://lidnight.app/en/?from=github)
- Install via Homebrew: `brew install --cask whereisdw/tap/lidnight`
- Trial: 14 days or 5 closed-lid runs (10+ min). Pro: $9.99 USD (1 Mac) or $14.99 USD (3 Macs) one-time plus tax, 14-day full refund.

## Catches the three moments overnight runs stop

Close a MacBook with no external display and macOS sleeps a few minutes in. `caffeinate` only blocks idle sleep, and manual `sudo pmset -a disablesleep 1` stays on until you remember to undo it. Lidnight stays on while agents are actually working, catches the three places unattended runs stall, and sleeps when they finish:

- **Closing the lid (even on battery):** keeps your MacBook awake while Claude Code, Codex, Kiro, Gemini CLI, or Antigravity run, sleeps 10 minutes after everything goes quiet, and cuts off at 10% battery or 45 °C (42 °C warning). A watchdog restores sleep settings if the app quits or after a power loss.
- **Approval waits:** flags every waiting session in the menu bar, Mac notification, or notch, and lets you approve or reply from your phone over AES-GCM (`/remote/`, Pro; destructive commands such as `rm -rf`, `git push`, and `sudo` stay Mac-only).
- **Limit stops and temporary service errors (Pro, opt-in):** when Claude Code or Codex stops on a 5-hour or weekly usage limit, opt-in per-agent limit resume continues the session once per reset window (logged to `ResumeLedger`, with a Mac and phone alert if sending fails). For Claude Code, opt-in error auto-retry retries temporary server or overload errors (`failed_server_error`, `failed_overloaded`) up to 3 times at 1, 5, and 15 minute intervals over the session socket while skipping auth, billing, or bad-request errors.

## What else is included

- **Knows when work is done:** tracks Claude Code and Codex via hooks, Antigravity and Gemini apps via local `~/.gemini` state, and other local coding tools from process and GPU activity.
- **Limits, usage & wake-up recap:** 5-hour and weekly usage limits, local tokens and estimated cost, a wake-up recap when you open the lid, and Mac CPU, memory, battery temperature, network, and temperature-based SMC fan control.
- **Dashboard (free with the lid open):** one window for every active session, zoomable timeline (1 hour to 30 days), service map (per-session CPU, memory, disk I/O, network, MCP servers, and sub-agents), AI setup view, usage by AI/model/project, and `⌘K` quick search.
- **Heads-ups that protect long runs:** alerts when Codex asks a question, when a usage limit is draining faster than its reset pace, or when finished Claude Code sessions leave idle processes eating memory.
- **AI Agent News (`The Late Edition`):** curated releases, outages, and advisories across AI coding tools in the menu bar, at [lidnight.app/en/intel/](https://lidnight.app/en/intel/?from=github), and via RSS.

<p align="center"><img src="menubar-approval.png" width="380" alt="Menu bar window with a Claude Code approval request"></p>

<p align="center"><img src="dashboard.png" width="720" alt="Lidnight dashboard overview with status, counts, timeline, and work by project"></p>

## Pricing & trial

- **Free tier (lid open):** open-lid keep-awake, active AI session and Mac resource monitoring, usage limits, local Mac notifications/approvals, and the dashboard. No admin password and no account required.
- **Pro (one-time license, no subscription):** closed-lid keep-awake on battery with thermal/battery safety cutoffs, phone alerts and encrypted `/remote/` approvals, notch approvals, opt-in limit-reset auto-resume, opt-in Claude Code error auto-retry, and SMC fan control. Closed-lid power and fan control ask for an admin password once to install a removable privileged helper.
- **Price & refund:** **$9.99 USD** (1 Mac) or **$14.99 USD** (3 Macs, $5.00/Mac), including 1.x updates and a **14-day full refund**.
- **Trial:** Every download includes a **14 days or 5 closed-lid runs (10+ min)** Pro trial, whichever comes first, with no payment card required.

Current pricing and checkout: https://lidnight.app/en/buy/?from=github

## Privacy & security

No account. Your code, prompts, and conversations never leave your Mac. Phone status is end-to-end encrypted on your Mac (AES-GCM) and remote commands use one-time HMAC signatures so the relay cannot read them. The app sends anonymous daily feature counts (no device ID, no code, no personal data), which can be turned off in Settings.

- Security architecture: https://lidnight.app/en/security/?from=github
- Privacy policy: https://dawonlabs.com/en/privacy/

## Support

Bug reports and feature requests: [open an issue](https://github.com/whereisdw/lidnight-mac/issues) or email `support@dawonlabs.com`.

This repository hosts the public README, releases, and issue tracker. Lidnight itself is a closed-source, Apple-notarized macOS app from Dawon Labs.
