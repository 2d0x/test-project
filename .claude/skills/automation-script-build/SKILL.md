---
name: automation-script-build
description: Use this skill when the user wants to build a script that automates a repeating task — runs on a schedule, processes files, syncs data, or eliminates manual work. Triggers include "automate X", "make a script that does Y", "every day I do Z manually", "write a cron job", "scheduled task", "ETL", "sync data between A and B". In Russian — "автоматизируй", "сделай скрипт", "каждый день делаю руками", "выгружай раз в неделю". Pick the simplest tool that runs reliably — Python scripts on a schedule beat enterprise pipelines for most tasks.
---

# Automation Script Build

## Purpose

Build small reliable scripts that eliminate repetitive manual work.
Reliability matters more than elegance — a script that runs daily for
two years and never fails is the goal.

## When to use

- "Every Monday I download X, paste into Y, send to Z"
- "Sync data between two systems on a schedule"
- "Process files in a folder and produce a report"
- "Watch for changes and notify"
- "ETL: pull → transform → load"
- "Generate <thing> from <other thing> regularly"

## When not to use

- One-time data wrangling — just do it interactively in a notebook
- Real-time / streaming data — different beast (use `automation-script-build`
  inspired patterns but pick a streaming framework)
- Telegram-driven — use `telegram-bot-build`
- Human-in-the-loop UI — that's a web app, not a script

## Tool selection

### Language

| Lang | When |
|---|---|
| **Python** (recommended default) | CSV/JSON/Excel, web scraping, APIs, data processing, ML. Best ecosystem for automation. |
| **Node.js / TypeScript** | If JS already in the project. Good for web APIs, JSON. Less mature for data work. |
| **Bash** | When the entire job is "run these 5 CLI commands in order". Don't write 200 lines of bash. |
| Go / Rust | Only if you need a single binary and you already know the language. Overkill for most scripts. |

### Orchestrator (optional)

| Tool | When |
|---|---|
| **Plain Python script + cron / systemd timer** (recommended for most) | Single-machine, single-task, simple |
| **GitHub Actions schedule** | If you can run on GitHub's runners (free tier generous), no infra needed |
| **n8n** | Visual workflows, when many integrations need wiring, low-code preferred |
| **Apache Airflow / Prefect / Dagster** | Many DAG-style dependent tasks across data pipelines. Don't reach for it for one cron job. |
| **Cloudflare Workers / AWS Lambda** | Webhook-triggered, event-driven, no always-on machine |

For a course's typical needs: plain Python script + scheduler is
usually right.

### Scheduler

| OS | Tool |
|---|---|
| **Linux (incl. WSL)** | `cron` or `systemd timer` (timer is more debuggable) |
| **macOS** | `launchd` (or `cron` still works) |
| **Windows** | Task Scheduler (run inside WSL with cron is also fine) |
| **Cloud** | GitHub Actions cron / Vercel Cron / Cloudflare Cron Triggers |

## Process

### 1. Capture the manual workflow

Before automating: write down what the human does, step by step.

```
1. Open Wildberries seller portal
2. Click "Reports" → "Sales by SKU"
3. Set date range: last 7 days
4. Download CSV
5. Open CSV, filter rows where revenue > 1000
6. Copy filtered rows
7. Paste into a Google Sheet "Top SKUs"
```

The script does **exactly this**, in this order. Don't add features
the human doesn't do.

### 2. Identify inputs and outputs

| | Format | Source / destination |
|---|---|---|
| Input | CSV / JSON / API / file in folder | Where it comes from |
| Output | Email / sheet / DB / file / webhook | Where it goes |
| Schedule | Daily 9am / Mondays / on file create | When it runs |

### 3. Project structure

```
my-automation/
├── src/
│   ├── main.py            # entry point
│   ├── extract.py         # get raw data from source
│   ├── transform.py       # clean / reshape
│   ├── load.py            # send to destination
│   └── notify.py          # success / failure pings
├── data/                  # local cache, intermediate files (gitignored)
├── logs/                  # rotating logs (gitignored)
├── tests/
├── .env
├── .env.example
├── requirements.txt
├── README.md
└── run.sh                 # cron-friendly wrapper
```

For tiny scripts (one file is enough) — don't over-structure. Start as
a single `script.py`, split out when it grows past ~200 lines.

### 4. Boilerplate that pays for itself

Every automation should have:

```python
import logging
import sys
from pathlib import Path
from datetime import datetime

# logging
LOG_DIR = Path(__file__).parent.parent / "logs"
LOG_DIR.mkdir(exist_ok=True)
log_file = LOG_DIR / f"{datetime.now():%Y-%m-%d}.log"

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s [%(levelname)s] %(message)s",
    handlers=[
        logging.FileHandler(log_file),
        logging.StreamHandler(sys.stdout),
    ],
)
logger = logging.getLogger(__name__)


def main():
    started = datetime.now()
    logger.info(f"started at {started.isoformat()}")
    try:
        # ... your code
        logger.info("completed successfully")
    except Exception as e:
        logger.exception(f"failed: {e}")
        sys.exit(1)
    finally:
        elapsed = datetime.now() - started
        logger.info(f"elapsed: {elapsed}")


if __name__ == "__main__":
    main()
```

### 5. Idempotency

A good automation can be re-run safely:

- "Process files in folder" — already-processed files are skipped or
  moved to `processed/`
- "Sync to Google Sheet" — write by row ID / key, not "append always"
- "Send email summary" — don't send the same date's summary twice
  (track sent dates in a state file)
- "Insert to DB" — `INSERT ... ON CONFLICT DO UPDATE` (Postgres) /
  `INSERT OR REPLACE` (SQLite)

If the script fails halfway, re-running shouldn't cause damage or
duplicates.

### 6. Error handling

- **Network calls** — wrap in retry with exponential backoff (use
  `tenacity` in Python, `p-retry` in Node)
- **API rate limits** — handle 429 responses specifically, sleep
  the requested duration
- **Bad data** — validate before processing, skip and log bad rows
  rather than crashing the whole job
- **Disk space** — for log/data writes, handle full-disk gracefully

```python
from tenacity import retry, stop_after_attempt, wait_exponential

@retry(
    stop=stop_after_attempt(5),
    wait=wait_exponential(multiplier=1, min=2, max=30),
)
def fetch_data(url):
    response = httpx.get(url, timeout=30)
    response.raise_for_status()
    return response.json()
```

### 7. Secrets

```bash
# .env
DATABASE_URL=postgresql://...
WB_API_TOKEN=...
NOTIFICATION_EMAIL=me@example.com
SMTP_PASSWORD=...
```

```python
from dotenv import load_dotenv
import os

load_dotenv()

API_TOKEN = os.environ["WB_API_TOKEN"]  # crashes early if missing — good
```

Never commit `.env`. Always commit `.env.example` with placeholders.

### 8. Notifications

When the script finishes — make sure **you know if it failed**.

Options:

| Method | When |
|---|---|
| **Telegram bot** ping | Fastest, always-on phone, free |
| **Email** | Easy if you already have SMTP |
| **Healthchecks.io** | Brilliant for "did the cron run?" — gives you SMS / email if a run is missed entirely |
| **Slack webhook** | If working in a team |
| **Sentry** | For error tracking with stack traces |

The minimum: **silent failure detection**. If the script doesn't run
at all (server down, cron broken), you need to know within a day.
Healthchecks.io is purpose-built for this.

### 9. Logging — for your future self

Log:
- Start time + parameters
- Each major step ("fetched 1247 rows", "filtered to 89 rows",
  "wrote to sheet 'Top SKUs'")
- Errors with full context (which row, which input)
- End time + total elapsed

Don't log:
- Full PII or full credit card numbers
- Tokens / passwords
- Megabytes of raw API responses (log a summary)

Logs in `logs/YYYY-MM-DD.log`. Rotate (keep last 30 days). When
something breaks 3 weeks from now, you'll thank yourself.

### 10. Testing

For automation: test the parts that have logic, skip the I/O glue.

- Unit-test transform / filter / parse functions with sample inputs
- Mock external APIs in tests (httpx_mock, responses, nock, msw)
- Have a `--dry-run` flag that does everything except the destructive
  step (writes to console instead of DB / sheet / email)
- First production run: run with `--dry-run`, eyeball output, then
  remove flag

```python
import argparse

parser = argparse.ArgumentParser()
parser.add_argument("--dry-run", action="store_true")
args = parser.parse_args()

if args.dry_run:
    logger.info("DRY RUN: would have written %d rows", len(rows))
else:
    db.insert(rows)
```

### 11. Scheduling

#### cron (Linux / macOS / WSL)

```bash
crontab -e
```

Add:
```cron
# m  h  dom mon dow  command
0  9  *   *   *    /home/user/my-automation/run.sh >> /home/user/my-automation/logs/cron.log 2>&1
```

`run.sh`:
```bash
#!/usr/bin/env bash
set -e
cd "$(dirname "$0")"
source .venv/bin/activate
python src/main.py
```

#### systemd timer (more debuggable than cron on modern Linux)

`/etc/systemd/system/my-automation.service`:
```ini
[Unit]
Description=My Automation

[Service]
Type=oneshot
WorkingDirectory=/home/user/my-automation
ExecStart=/home/user/my-automation/.venv/bin/python src/main.py
EnvironmentFile=/home/user/my-automation/.env
```

`/etc/systemd/system/my-automation.timer`:
```ini
[Unit]
Description=Run my automation daily at 9am

[Timer]
OnCalendar=*-*-* 09:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable: `sudo systemctl enable --now my-automation.timer`
View runs: `journalctl -u my-automation.service`

#### GitHub Actions (no server needed)

`.github/workflows/automation.yml`:
```yaml
name: Daily automation
on:
  schedule:
    - cron: "0 9 * * *"
  workflow_dispatch:  # manual trigger button

jobs:
  run:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: pip install -r requirements.txt
      - env:
          API_TOKEN: ${{ secrets.API_TOKEN }}
        run: python src/main.py
```

GitHub free tier: 2000 min/month for private repos. Plenty for daily
scripts.

### 12. Pre-launch checklist

- [ ] `--dry-run` works without touching the destination
- [ ] Manual run from a clean shell succeeds end-to-end
- [ ] `.env.example` lists all required vars
- [ ] All errors log to file with stack traces
- [ ] Idempotent: ran twice in a row, no duplicates / damage
- [ ] Rate limits handled (or unreachable for your scale)
- [ ] Failure notification works (test by intentionally breaking it)
- [ ] Schedule registered (cron / systemd / Actions)
- [ ] First scheduled run logs match expectation
- [ ] Logs rotate (don't fill the disk in 6 months)
- [ ] README has: what / inputs / outputs / how to run manually /
      how to troubleshoot

## Output template

```markdown
# Automation: <n>

## Goal
<one sentence — what manual task is replaced>

## Schedule
<daily 9am / hourly / on file change / etc.>

## Inputs
- ...

## Outputs
- ...

## Stack
- Python 3.12 + httpx + pandas (or...)
- Scheduler: cron (or...)
- Notifications: Telegram bot / Healthchecks.io

## Files
- src/main.py — entry
- src/extract.py — pull from <source>
- src/transform.py — clean
- src/load.py — push to <destination>

## Env vars
- ...

## Pre-launch
- [ ] dry-run works
- [ ] notification on failure works
- [ ] scheduled
```

## Anti-patterns

- One-shot script that has to be re-run by hand if it fails halfway —
  no idempotency
- Hardcoded paths that work on your laptop but not on the server
  (`/Users/yourname/Downloads/...`)
- No logs → "I think it ran yesterday, but I'm not sure"
- No failure notification → silent breakage for weeks
- Catching all exceptions and continuing as if nothing happened
- `print` instead of `logging` (no timestamps, no levels, no file output)
- Reaching for Airflow / Dagster / Prefect for one cron job
- Bash with 300 lines and 5 levels of nested `if`
- API tokens in shell scripts in plaintext
- Cron job that runs every minute "just in case"
- No `--dry-run` mode → first prod run writes wrong data and you
  can't undo
- Running on macOS laptop that goes to sleep (use a server / cloud)
- "I'll add tests later" — automation that breaks silently is exactly
  what tests prevent
