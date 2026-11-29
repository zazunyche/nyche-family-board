# Nyche Family System

*Private, local-first AI-powered family assistant*

Zazu is a personal AI assistant that runs on the family Mac mini and communicates through iMessage — no new app, no new accounts. Text it like a person: add tasks, ask what's on the calendar, get a morning brief. Everything stays on your Mac: no cloud task storage, no third-party sync. The AI brain (Claude) processes messages, the Mac handles scheduling, and your family stays coordinated.

---

## ✨ What it does

- **📱 Communicate naturally via iMessage** — no new app. Dad, Mom, and other family members text Zazu directly from their existing iPhones.
- **📋 Daily 7am task brief** — a weekday morning summary of open tasks, today's calendar events, and anything time-sensitive. Delivered by text with one-tap reply codes.
- **🏫 Tracks your child's daycare automatically** — ProCare/Primrose email integration: daily reports and newsletters parsed into calendar events and weekly digests.
- **📅 Keeps the family calendar up to date** — Zazu reads and writes Apple Calendar directly. Add events by text; it handles the rest.
- **📬 Scans household email** — monitors Gmail for appointment confirmations, school notices, utility alerts, and creates board tasks automatically.
- **🔒 All data stays on your Mac** — `board-data.json` is a local file. No Notion, no Todoist, no cloud task storage.
- **📊 Finance analytics pipeline** — a 6-phase Python pipeline for household finance tracking and reporting.
- **🌐 Board accessible from any device** — a local web app shows all tasks and history. Add Tailscale for remote access from anywhere.
- **🔁 Self-healing** — a connectivity watchdog checks health every 15 minutes and alerts on failure. A nightly deadman job takes a git snapshot and logs system state.

---

## 🏗️ Architecture

Zazu is a loop: iMessages come in, Claude processes them with access to board tools and Apple APIs, results write to local storage, and scheduled jobs push outputs back out as texts or calendar events.

```
Dad/Mom iMessage
       |
       v
  Claude AI  <---->  ~/.claude/system-prompt.md
  (Claude Code +           (persona + family config)
   iMessage MCP)
       |
       v
  board-tools/          board-data.json
  (11 CLI tools)   <-->  (central task store)
       |
       v
  launchd (6 jobs)
  - board-briefing  → iMessage (7am brief)
  - gmail-scan      → board-data.json (new tasks from email)
  - newsletter-scan → Apple Calendar (school events)
  - aj-weekly       → iMessage (weekly child digest)
  - connectivity-watchdog → iMessage (alerts)
  - deadman-heartbeat     → git snapshot + health log
       |
       v
  Gmail (IMAP)  |  Apple Calendar (osascript)
```

Full architecture documentation — component diagrams, data flow maps, and user scenario walkthroughs — is in [docs/architecture/](docs/architecture/).

---

## 🗂️ Project Structure

```
family-board/
├── board-data.json         # Central task store (atomic JSON)
├── server.js               # Board web app (Node.js, port 3000)
├── board-tools/            # 11 CLI tools (add/read/update/move/brief/archive...)
├── scripts/                # 29 automation scripts
│   ├── board-briefing.sh   # Morning brief generator
│   ├── aj-weekly.py        # Weekly child daycare digest
│   ├── newsletter-scan.py  # School emails → Apple Calendar events
│   ├── gmail-scan.sh       # Gmail inbox → board tasks
│   ├── health-check.sh     # 11-point system health check
│   └── ...
├── launchd/                # macOS scheduled job configs (6 agents)
│   ├── com.zazu.board-briefing.plist
│   ├── com.zazu.gmail-scan.plist
│   ├── com.zazu.newsletter-scan.plist
│   ├── com.zazu.aj-weekly.plist
│   ├── com.zazu.connectivity-watchdog.plist
│   └── com.zazu.deadman-heartbeat.plist
├── finance/                # Household analytics pipeline (6-phase Python)
├── learning/               # AI curriculum delivery (50-day course)
├── docs/
│   ├── architecture/       # HTML docs + SVG system diagrams
│   │   ├── index.html
│   │   ├── components.html
│   │   ├── data-flows.html
│   │   └── user-scenarios.html
│   └── setup.md            # Step-by-step setup guide
├── logs/                   # Operational logs (one file per job)
└── setup/
    └── zazu-system-prompt.md  # Base system prompt template
```

**Config files (not in repo — created locally):**

```
~/.zazu-config              # Family phone numbers, emails, auth tokens
~/.zazu-email-creds         # Gmail App Password
~/.claude/system-prompt.md  # Zazu's persona + family-specific instructions
~/.claude/channels/imessage/access.json  # iMessage allowlist
```

---

## 🚀 Quick Start

See [docs/setup.md](docs/setup.md) for the full step-by-step setup guide — from cloning the repo to your first morning brief.

**Prerequisites:** Mac (macOS 13+), Anthropic API key, iPhones, Gmail account for Zazu, Node.js 18+, Python 3.9+.

---

## 📖 Documentation

- [Architecture Overview](docs/architecture/index.html)
- [System Components](docs/architecture/components.html)
- [Data Flows](docs/architecture/data-flows.html)
- [User Scenarios](docs/architecture/user-scenarios.html)
- [Setup Guide](docs/setup.md)

---

## 🔧 Key Design Decisions

- **iMessage over a custom app.** Zero friction for the family. Everyone already uses iMessage. No install, no login, no learning curve. The AI meets the family where they already are.

- **Apple Calendar over Google Calendar.** The family calendar already lives in iCloud and is shared natively. Zazu writes to it directly via `osascript` — no OAuth, no API keys, no sync delay.

- **Deterministic email parsing over cloud LLM calls.** ProCare daily summaries and Primrose newsletters are parsed with IMAP + regex, not sent to an LLM. This is faster, cheaper, more reliable, and keeps daycare data off external servers.

- **launchd over cron.** macOS launchd is native, integrates with the TCC permission system, respects system sleep/wake, and loads automatically on login without any extra tooling. Cron on modern macOS has TCC issues that launchd handles cleanly.

---

## 📊 Current Status (Nov 2026)

- ✅ 11/11 health checks passing
- ✅ 6 launchd agents running and healthy
- ✅ Board in steady state: all core automation live
- ✅ iMessage channel: active, responding
- ✅ Email scanning: gmail-scan and newsletter-scan operational
- ✅ AJ weekly digest: active
- ✅ Nightly git snapshots: running

---

## 🤝 Running Your Own Instance

This system is designed to be reproduced. The core logic is family-agnostic; the customization is in a handful of config files and the system prompt.

**Key things to change for your family:**

- Phone numbers (`~/.zazu-config`, system prompt)
- Email addresses (Zazu Gmail, family emails)
- Child's name, age, school name, and school email sender pattern (or remove the AJ section entirely)
- Apple Calendar name (default: "Family")
- Location and timezone
- System prompt persona and family details

See [docs/setup.md](docs/setup.md) for the full walkthrough.

---

## License / Credits

Built by Nana Essilfie-Conduah, 2026. Personal project — not affiliated with Anthropic.
