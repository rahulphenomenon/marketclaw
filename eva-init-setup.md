# Eva — Setup & Capabilities

## Host Machine
- **OS:** Linux 6.17.0-14-generic (x64)
- **Machine:** HP ENVY x360 Convertible 15-cn1xxx
- **Node:** v22.22.0
- **User:** clawdbot
Rahul can access this machine through his personal machine via ssh (ssh clawdbot) which connect to the separate machine via Tailscale.

## OpenClaw
- **Version:** 2026.2.25 (stable channel)
- **Gateway:** local loopback (127.0.0.1:54148), systemd service, always running
- **Default model:** claude-opus-4-6 (Anthropic)
- **Context window:** 200k tokens
- **Channel:** Telegram (primary comms with Rahul)
- **Heartbeat:** every 1 hour
- **Workspace:** ~/.openclaw/workspace/

## Accounts & Auth

### Gmail (via `gog` CLI, OAuth authenticated)
- **Account:** evaclawdbot@gmail.com
- **Permissions:** Read, search, modify labels (mark read/unread). Rahul's personal email (rmenon1998@gmail.com) forwards here.
- **Restriction:** NEVER send emails. Read-only access only.
- **Commands:** `gog gmail search`, `gog gmail read`, `gog gmail thread modify`

### GitHub (via `gh` CLI, authenticated)
- **Access:** Rahul's repos (e.g. rahulphenomenon/careermax, rahulphenomenon/aplus)
- **Permissions:** Read issues/PRs, create branches, open PRs, comment
- **Restriction:** NEVER push to main/master. Always branch + PR. Global git pre-push hook enforces this.

## Installed Tools & CLIs
- **gog** (v0.10.0) — Google CLI (Gmail, Calendar, Drive, Docs, etc.)
- **gh** (v2.86.0) — GitHub CLI
- **openclaw** — Agent framework CLI (cron, gateway, sessions)
- **node/npm** — Node.js runtime
- Standard Linux tools (curl, git, python3, etc.)

## OpenClaw Skills Available
coding-agent, gh-issues, github, healthcheck, skill-creator, weather, and 50+ more (TTS, browser, canvas, discord, slack, etc.)

## Cron Jobs (Active)
| Name | Schedule | Purpose |
|------|----------|---------|
| morning-briefing | 8 AM IST daily | Tasks + email summary |
| nightly-reflection | 9 PM IST daily | Interactive reflection flow |
| nightly-memory-maintenance | 11 PM IST daily | Memory distillation + OpenClaw update check |
| weekly-inbox-cleanup | 10 AM IST Sundays | Inbox hygiene |

## Repos
- All repos live in **~/Desktop/Codebot/** on the linux machine. 

## Key Restrictions
- No sending emails (read-only)
- No pushing to main/master branches
- No external-facing actions without Rahul's explicit approval
- Confirm/Cancel buttons on Telegram before any state-changing action
- No exposing private data in external comms
