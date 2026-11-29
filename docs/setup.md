# Zazu Family System — Setup Guide

This guide walks you through setting up your own instance of the Zazu family assistant: a private, local-first AI that communicates over iMessage, manages household tasks, tracks calendar events from email, and keeps your family coordinated — all running on a Mac you already own.

**Estimated setup time:** 2–4 hours (mostly configuration, not code).

---

## Overview

You will end up with:

- An AI assistant ("Zazu") that your family texts via iMessage — no new app required
- A 7am daily brief delivered by text every weekday morning
- Automatic task creation from household emails (school newsletters, appointment confirmations, etc.)
- A family calendar that Zazu can read and write directly
- A local web board you can access from any device on your network (or remotely via Tailscale)
- Six scheduled background jobs that handle email scanning, digests, health checks, and nightly snapshots

**Design philosophy:** Everything stays on your Mac. Task data is a local JSON file. No cloud sync, no third-party task apps. The only data that leaves your home is what goes through the Anthropic API for LLM responses, and your Gmail credentials (stored locally, never committed to git).

---

## Prerequisites

| Requirement | Notes |
|---|---|
| Mac (macOS 13 Ventura or later) **[REQUIRED]** | A Mac mini or any Mac that stays on 24/7. The system uses macOS-specific tools (launchd, osascript, Messages.app). |
| Anthropic API key **[REQUIRED]** | Used by Claude Code. Get one at console.anthropic.com. claude-sonnet-4-5 or later recommended. |
| iPhones for the family **[REQUIRED]** | Existing iMessage numbers — no setup needed on the phone side. |
| Gmail account for Zazu **[REQUIRED]** | Create a dedicated Gmail (e.g., zazu-yourfamily@gmail.com) or repurpose an existing one. You will need a Gmail App Password (not your main password). |
| Node.js 18+ **[REQUIRED]** | Install via https://nodejs.org or `brew install node`. |
| Python 3.9+ **[REQUIRED]** | Comes with macOS or install via `brew install python`. |
| Claude Code CLI **[REQUIRED]** | Installed in Step 2. |
| Tailscale account (free tier) **[OPTIONAL]** | For remote access to the board web app from outside your home network. |
| Ollama **[OPTIONAL]** | For the local Hermes LLM bridge. Only needed if you want a fully local fallback LLM. |

---

## Step 1: Clone & Install

```bash
git clone https://github.com/[your-username]/nyche-family-board.git ~/Documents/src/family-board
cd ~/Documents/src/family-board
npm install
```

If a `scripts/requirements.txt` file is present (Python dependencies):

```bash
pip3 install -r scripts/requirements.txt
```

Verify the install:

```bash
node board-tools/board-read.js
# Should print current tasks or an empty board
```

---

## Step 2: Configure Claude Code + iMessage MCP

Claude Code is the runtime that powers Zazu. It runs persistently and handles iMessage via the iMessage MCP plugin.

### Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Verify:

```bash
claude --version
```

You will also need to authenticate Claude Code with your Anthropic API key the first time you run it:

```bash
claude
# Follow the prompt to enter your API key
```

### Install the iMessage Plugin

The iMessage plugin bridges Claude Code to Messages.app on your Mac. It reads and sends iMessages on your behalf.

```bash
claude plugin install imessage@claude-plugins-official
```

**How the iMessage access flow works:**

1. The first time you start the iMessage channel, Claude Code will generate a pairing request.
2. You approve the pairing once in your terminal session.
3. After approval, you explicitly allowlist the phone numbers that can send messages to Zazu.
4. Messages from non-allowlisted numbers are ignored — your assistant won't respond to random contacts.

---

## Step 3: Create Config Files

These files hold sensitive family data. They are listed in `.gitignore` and must never be committed to your repository.

### `~/.zazu-config` — family contact info

```bash
cat > ~/.zazu-config << 'EOF'
DAD_NUMBER="+1XXXXXXXXXX"
MOM_NUMBER="+1XXXXXXXXXX"
DAD_EMAIL_PRIMARY="dad@gmail.com"
MOM_EMAIL="mom@gmail.com"
ZAZU_EMAIL="zazu@gmail.com"
BOARD_BEARER_TOKEN="your-secret-token-here"
BOARD_GATE_PASSWORD="your-gate-password-here"
EOF
```

Replace all placeholder values with your actual numbers and emails. The `BOARD_BEARER_TOKEN` and `BOARD_GATE_PASSWORD` are secrets you invent — use a password manager to generate random strings.

### `~/.zazu-email-creds` — Gmail App Password

```bash
echo "your-gmail-app-password-here" > ~/.zazu-email-creds
chmod 600 ~/.zazu-email-creds
```

**How to create a Gmail App Password:**

1. Go to your Google Account (myaccount.google.com).
2. Navigate to Security → How you sign in to Google → 2-Step Verification (must be enabled).
3. Scroll to the bottom and click "App passwords".
4. Select "Mail" as the app and "Mac" as the device.
5. Copy the 16-character password and paste it into the command above.

Note: App passwords only work if 2-Step Verification is enabled on the Gmail account.

---

## Step 4: Customize the System Prompt

The system prompt defines Zazu's personality, what it knows about your family, and how it behaves.

```bash
cp setup/zazu-system-prompt.md ~/.claude/system-prompt.md
```

Open `~/.claude/system-prompt.md` in a text editor and update:

- **Family names and pronouns** — replace "Dad", "Mom", "AJ" with your family's names
- **Phone numbers** — replace the placeholder numbers with your actual iMessage numbers
- **Email addresses** — update Gmail address, family emails
- **Location** — city, state, timezone (the brief uses timezone-aware scheduling)
- **Vehicle info** — make/model/year if you want Zazu to help with car-related tasks
- **Home details** — address, relevant home info
- **Child section** — update name, age, school name, and school email sender pattern. If you have no children, remove this section entirely.
- **Calendar name** — the name of your shared iCloud calendar (default: "Family")

Take your time here. A well-tuned system prompt is what makes Zazu feel like it knows your family vs. a generic assistant.

---

## Step 5: Set Up the iMessage Channel

The iMessage channel is a persistent Claude Code session that listens for and responds to iMessages.

```bash
# Start the persistent iMessage channel in a tmux session
~/.claude/run-imessage-channel.sh
```

This script:
1. Creates (or attaches to) a tmux session named `claude-imessage`
2. Launches Claude Code with the iMessage plugin active
3. Keeps the session running even if your terminal closes

**First run:** You will be prompted to approve the iMessage pairing. Follow the on-screen instructions.

**Allowlisting family numbers:**

After the channel is running, add your family's numbers to the iMessage allowlist:

```bash
claude /imessage:access
```

Follow the prompts to add each family member's number. Only allowlisted numbers can reach Zazu.

**Test it:** Send a text from your iPhone: "Hey Zazu, what's on the board?" You should get a response within a few seconds.

---

## Step 6: Set Up Apple Calendar

Zazu writes events to a shared Apple Calendar using `osascript`. You need a calendar named "Family" (or whatever you set in your system prompt).

**Create and share the calendar:**

1. Open Calendar.app on your Mac.
2. File → New Calendar → iCloud → name it "Family" (or your chosen name).
3. Right-click the calendar → Share Calendar → invite your partner via iCloud.

**Test that osascript can create events:**

```bash
osascript -e 'tell application "Calendar" to tell calendar "Family" to make new event with properties {summary:"Zazu Test Event", start date:current date}'
```

If this fails with error -1712, Calendar.app may be unresponsive. Kill and restart it:

```bash
killall Calendar && open -a Calendar
```

Then run the test again. If you get a permissions prompt, approve it — Calendar needs to allow osascript access.

---

## Step 7: Configure Email Scanning

Two scripts handle email:

- `scripts/gmail-scan.sh` — scans for general household emails and creates board tasks
- `scripts/newsletter-scan.py` — scans for school/daycare newsletters and creates calendar events

Edit both scripts:

1. **Update the IMAP address and credentials path** — both scripts source `~/.zazu-config` and `~/.zazu-email-creds`. Confirm the paths are correct.
2. **Update the sender filter in `newsletter-scan.py`** — find the `SENDER` or `FROM_FILTER` variable and set it to your child's school's email sender (e.g., `noreply@school.com`). If you have no children, you can disable this script entirely by not loading its launchd plist.

**Test the email connection:**

```bash
python3 scripts/newsletter-scan.py
```

If authentication fails, the most common cause is using the main Gmail password instead of an App Password (see Step 3).

---

## Step 8: Install launchd Jobs

macOS launchd manages all scheduled background jobs. The `launchd/` directory contains six plist files.

### Copy and configure the plists

```bash
# Copy all plists to your user LaunchAgents directory
cp launchd/*.plist ~/Library/LaunchAgents/

# Replace the hardcoded username "zazunyche" with your Mac username
sed -i '' "s|zazunyche|$(whoami)|g" ~/Library/LaunchAgents/com.zazu.*.plist
```

### Load all agents

```bash
for plist in ~/Library/LaunchAgents/com.zazu.*.plist; do
  launchctl load "$plist"
  echo "Loaded: $plist"
done
```

### Verify they loaded

```bash
launchctl list | grep zazu
```

You should see six entries. A `0` in the exit code column means the job has run successfully or is idle. Any non-zero code indicates an error (see Troubleshooting).

### What each job does

| Job | Schedule | What it does |
|---|---|---|
| `com.zazu.board-briefing` | 7am weekdays | Generates the daily task brief and sends it via iMessage |
| `com.zazu.gmail-scan` | Every 2 hours | Scans Gmail for household emails, creates board tasks |
| `com.zazu.newsletter-scan` | Daily | Scans for school/daycare newsletters, creates calendar events |
| `com.zazu.aj-weekly` | Fridays | Compiles weekly digest of child's daycare activity |
| `com.zazu.connectivity-watchdog` | Every 15 min | Checks network + service health, alerts on failure |
| `com.zazu.deadman-heartbeat` | 3am daily | Nightly git snapshot + system health log |

---

## Step 9: Start the Board Web Server

The board web app gives you a visual view of all tasks, their status, and history.

```bash
# Start the server
npm run start
# Or directly:
node server.js
```

The board is available at http://localhost:3000.

**Authentication:** The board uses the `BOARD_BEARER_TOKEN` and `BOARD_GATE_PASSWORD` values from `~/.zazu-config`. Set these before starting the server.

**Remote access via Tailscale (optional):**

1. Install Tailscale on your Mac: https://tailscale.com/download
2. Install Tailscale on your phone/laptop.
3. Sign in to the same Tailscale account on all devices.
4. Access the board at `http://[your-mac-tailscale-ip]:3000` from anywhere.

No port forwarding or firewall rules needed — Tailscale handles the VPN tunnel.

---

## Step 10: Run the Health Check

```bash
./scripts/health-check.sh
```

This runs 11 automated checks covering:

- board-data.json integrity
- board-tools availability
- launchd job status
- iMessage channel status
- Gmail IMAP connectivity
- Calendar.app osascript access
- Log file freshness

**Target:** 11/11 tests passing, no data issues. If any tests fail, the output will describe what is wrong.

---

## Step 11: Keep It Running (tmux)

The iMessage channel must stay alive for Zazu to respond to texts. The `run-imessage-channel.sh` script uses tmux to keep the session alive across terminal closes and reboots.

```bash
# Check the channel is running
tmux ls | grep claude-imessage

# Reattach to the session if needed
tmux attach -t claude-imessage

# If the session is missing, restart it
~/.claude/run-imessage-channel.sh
```

**To auto-start on login:** Add `~/.claude/run-imessage-channel.sh` to your Mac's Login Items (System Settings → General → Login Items), or create a launchd plist that starts it at login.

---

## Step 12: Customize for Your Family

Once the basics are working:

- **Brief schedule:** Edit `launchd/com.zazu.board-briefing.plist` to change the time (default: 7am weekdays). `Hour`, `Minute`, and `Weekday` keys control timing.
- **Email filters:** Add more sender patterns to `gmail-scan.sh` to catch emails from your specific services (utilities, HOA, pediatrician, etc.).
- **Child digest:** Edit `scripts/aj-weekly.py` — rename "AJ" to your child's name and update the ProCare/school email pattern.
- **Finance pipeline:** The `finance/` directory contains a 6-phase Python pipeline. Configure it with your bank's CSV export format.
- **Learning content:** The `learning/` directory contains a 50-day AI curriculum. Remove or repurpose if not relevant to you.
- **Recurring tasks:** Send Zazu a message: "Add a recurring task: take out trash every Tuesday evening."

---

## Configuration Reference

| File | Variable | Description | Example |
|---|---|---|---|
| `~/.zazu-config` | `DAD_NUMBER` | Dad's iMessage number (E.164 format) | `+16175551234` |
| `~/.zazu-config` | `MOM_NUMBER` | Mom's iMessage number | `+16175555678` |
| `~/.zazu-config` | `DAD_EMAIL_PRIMARY` | Dad's primary email | `dad@gmail.com` |
| `~/.zazu-config` | `MOM_EMAIL` | Mom's email | `mom@gmail.com` |
| `~/.zazu-config` | `ZAZU_EMAIL` | Zazu's Gmail address (for IMAP scanning) | `zazu-family@gmail.com` |
| `~/.zazu-config` | `BOARD_BEARER_TOKEN` | API auth token for board web server | Random 32-char string |
| `~/.zazu-config` | `BOARD_GATE_PASSWORD` | UI gate password for board web app | Random password |
| `~/.zazu-email-creds` | *(whole file)* | Gmail App Password (single line) | 16-character App Password |
| `~/.claude/system-prompt.md` | *(whole file)* | Zazu's persona, family info, behavior rules | See setup/zazu-system-prompt.md |
| `~/.claude/channels/imessage/access.json` | `allowFrom` | Allowlisted iMessage numbers | `["+16175551234"]` |

---

## Troubleshooting

**iMessage not delivering**

Messages.app can get into a stuck state where outgoing messages queue but never send.

```bash
killall Messages && sleep 2 && open -a Messages
```

Then reattach to the tmux session and confirm the iMessage channel reconnected.

**launchd job not firing**

Check the exit code:

```bash
launchctl list | grep zazu
```

- Exit code `0`: job is healthy or idle.
- Exit code `78` (displayed as `19968`): TCC (privacy permission) error. This usually means the job is trying to write logs to `~/Documents` or another protected path. Ensure all log paths in the plist point to `/tmp/` or `~/Library/Logs/`.
- Exit code `1`: general script error. Check the log file for that job in `logs/`.

To run a job manually for debugging:

```bash
launchctl start com.zazu.board-briefing
```

**IMAP authentication failure**

```
imaplib.error: [AUTHENTICATIONFAILED]
```

Your Gmail App Password may have expired or been revoked. Regenerate it (Google Account → Security → App passwords) and update `~/.zazu-email-creds`.

Confirm you are using an App Password (16 characters, no spaces), not your main Gmail password.

**Calendar osascript fails (-1712)**

Error -1712 means Calendar.app timed out or is unresponsive.

```bash
killall Calendar && sleep 2 && open -a Calendar
```

Wait for Calendar to fully open and sync, then retry. If the error persists, check System Settings → Privacy & Security → Automation — "Terminal" (or the script runner) must have permission to control Calendar.

**Brief not generating**

Check the log:

```bash
cat logs/board-briefing.log
```

Run the brief script manually to see errors in real time:

```bash
bash scripts/board-briefing.sh
```

Common causes: board-data.json is malformed (run `node board-tools/board-read.js` to validate), or the iMessage channel is not running when the brief tries to send.

**Board web server not starting**

Confirm Node.js version is 18+:

```bash
node --version
```

Confirm `~/.zazu-config` exists and has the required variables:

```bash
source ~/.zazu-config && echo "Token: $BOARD_BEARER_TOKEN"
```

---

## Privacy & Security Notes

- **Task data is local.** `board-data.json` is not synced to any cloud service. It lives only on your Mac.
- **iMessage content passes through Anthropic's API.** When Zazu reads and responds to iMessages, the message content is sent to the Anthropic API for LLM processing. Review Anthropic's privacy policy if this is a concern for your family.
- **Gmail credentials are local only.** `~/.zazu-email-creds` stores your App Password in plain text on your Mac. It is listed in `.gitignore`. Never commit it. Restrict its permissions with `chmod 600`.
- **Config file is local only.** `~/.zazu-config` contains phone numbers, emails, and auth tokens. Never commit it.
- **Tailscale for remote access.** If you use Tailscale, your board traffic is tunneled over Tailscale's encrypted VPN — no open ports, no need to expose your Mac to the public internet.
- **iMessage allowlist.** Only numbers in `access.json` can reach Zazu. Messages from non-allowlisted numbers are silently ignored.
