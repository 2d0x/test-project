---
name: telegram-bot-build
description: Use this skill when the user wants to build a Telegram bot. Triggers include "build a Telegram bot", "make a tg bot", "create a bot for X", "I need a bot that does Y", "automate something via Telegram". In Russian — "сделай телеграм-бота", "напиши бота для X", "бот который Y". Pick the right framework for the task — long polling for prototypes, webhooks for production, with secrets always in env vars and a clear deploy path.
---

# Telegram Bot Build

## Purpose

Build a working Telegram bot end-to-end: from `@BotFather` token to
running in production. Pick the simplest stack for the task.

## When to use

- "Bot that sends me daily X"
- "Bot that lets users register / pay / subscribe"
- "Bot that integrates with API Y"
- Any Telegram automation, channel admin, or chat-driven workflow

## When not to use

- Pure CLI script with no Telegram surface — use
  `automation-script-build`
- Web app with a Telegram login button — that's a webapp with auth,
  not a bot
- Telegram Web Apps / Mini Apps — separate tech, this skill covers
  the bot side only

## Pre-flight: get a token

1. Open Telegram, search `@BotFather`
2. `/newbot` → follow prompts → copy token
3. Save token in **password manager**, then put in `.env`:
   ```
   TELEGRAM_BOT_TOKEN=8123456789:AAH...
   ```
4. **Never** commit the token. `.env` is in `.gitignore`.

If the bot was created earlier and token is lost — `/mybots` →
select bot → `API Token` → `Revoke current token`.

## Framework selection

Pick by **language preference + task complexity**.

### Python

| Framework | When |
|---|---|
| **`aiogram` v3** (recommended) | Async, modern, FSM built in. Best default for new Python bots. |
| `python-telegram-bot` | Mature, large community. Slightly heavier API. |
| `pyTelegramBotAPI` (telebot) | Simplest API. Good for tiny bots, weak typing. |

### Node.js / TypeScript

| Framework | When |
|---|---|
| **`grammy`** (recommended) | Modern, TypeScript-first, plugin ecosystem. |
| `Telegraf` | Mature, large community, slightly older API style. |
| `node-telegram-bot-api` | Low-level, do everything yourself. Avoid for new projects. |

### Default picks for this skill

- Python project → **aiogram v3**
- Node/TS project → **grammy**

## Polling vs webhooks

| | Long polling | Webhooks |
|---|---|---|
| Setup | Trivial | Needs HTTPS endpoint |
| Hosting | Any (laptop OK for dev) | Needs publicly reachable URL |
| Reliability | OK | Better for prod (push, no delay) |
| Multiple instances | Conflicts (only one polls) | Telegram retries |
| When to use | Dev, prototype, internal bots | Production, high-traffic |

**Default for prototypes: polling.**
**Default for production: webhooks (Cloudflare Workers / Railway /
small VPS / serverless).**

Switch from polling to webhooks is a small code change — start with
polling, switch when going live.

## Project structure

### Python (aiogram)

```
my-bot/
├── bot/
│   ├── __init__.py
│   ├── main.py            # entry point — bot startup
│   ├── handlers/          # message / command handlers
│   │   ├── __init__.py
│   │   ├── start.py
│   │   └── ...
│   ├── keyboards/         # inline / reply keyboards
│   ├── middlewares/       # logging, throttling, db session
│   ├── states/            # FSM states (registration, etc.)
│   └── services/          # business logic, API calls
├── data/                  # storage (SQLite, JSON, etc.)
├── tests/
├── .env                   # gitignored
├── .env.example
├── requirements.txt       # or pyproject.toml
└── README.md
```

### Node/TS (grammy)

```
my-bot/
├── src/
│   ├── index.ts           # entry point
│   ├── handlers/
│   │   ├── start.ts
│   │   └── ...
│   ├── keyboards/
│   ├── middlewares/
│   ├── conversations/     # multi-step flows
│   ├── services/
│   └── types.ts
├── data/
├── tests/
├── .env
├── .env.example
├── package.json
└── README.md
```

## Process

### 1. Clarify scope (one question max)

If goal is vague — ask one question:

> "Один вопрос: бот будет один-на-один (личка) или для группового
> чата / канала? Это влияет на структуру."

### 2. Set up the project

Python:
```bash
mkdir my-bot && cd my-bot
python3 -m venv .venv
source .venv/bin/activate
pip install aiogram python-dotenv
pip freeze > requirements.txt
```

Node/TS:
```bash
mkdir my-bot && cd my-bot
pnpm init
pnpm add grammy dotenv
pnpm add -D typescript tsx @types/node
npx tsc --init
```

### 3. Minimum viable bot — `/start` works

**Python (aiogram v3):**
```python
import asyncio
import logging
import os
from dotenv import load_dotenv
from aiogram import Bot, Dispatcher, types
from aiogram.filters import CommandStart

load_dotenv()
logging.basicConfig(level=logging.INFO)

bot = Bot(token=os.environ["TELEGRAM_BOT_TOKEN"])
dp = Dispatcher()

@dp.message(CommandStart())
async def cmd_start(message: types.Message):
    await message.answer(f"Привет, {message.from_user.first_name}!")

async def main():
    await dp.start_polling(bot)

if __name__ == "__main__":
    asyncio.run(main())
```

**Node/TS (grammy):**
```typescript
import { Bot } from "grammy";
import "dotenv/config";

const bot = new Bot(process.env.TELEGRAM_BOT_TOKEN!);

bot.command("start", (ctx) =>
  ctx.reply(`Привет, ${ctx.from?.first_name}!`)
);

bot.start();
```

Run, send `/start` to your bot. Confirm reply. **Then** add features.

### 4. Add commands one at a time

Each new command:
1. Add handler in its own file
2. Register in main file
3. Test the command live
4. Commit
5. Next

Don't add 5 commands and only test the last one.

### 5. State (FSM) — for multi-step flows

If your bot asks user a sequence of questions (registration, ordering,
config wizard) — use FSM:

- aiogram v3: `aiogram.fsm.state.State`, `StatesGroup`, store in
  memory for dev (`MemoryStorage`), Redis for prod
- grammy: `@grammyjs/conversations` plugin

Avoid hand-rolled "remember last message_id and check next message"
logic — that's exactly what FSM is for.

### 6. Storage

Pick by data needs:

| Data | Storage |
|---|---|
| Just user IDs and counters | SQLite |
| User profiles, settings | SQLite or Postgres |
| Lots of writes, ranking, real-time | Redis + Postgres |
| Tiny bot, <100 users | JSON file (only if you commit to backups) |

For SQLite in Python: built-in `sqlite3` or SQLAlchemy.
For SQLite in Node: `better-sqlite3`.

Don't reach for Postgres on a hobby bot. SQLite handles thousands of
users fine.

### 7. Send messages — a few rules

- **Don't spam.** Telegram limits: ~30 messages/second across all
  users, ~1 message/second to the same chat.
- For broadcasts to many users — queue them, sleep 50-100ms between
  sends, handle 429 responses with backoff.
- Always handle `BotBlocked` / `ChatNotFound` — user blocked the bot
  or deleted the chat. Don't let it crash your worker.
- Use HTML or MarkdownV2 mode consistently. Pick one and stick.
- **Escape user input** before putting it into formatted text. Both
  modes have escape rules.

### 8. Payments (if needed)

Telegram supports native payments via `sendInvoice` (Stripe / YooKassa
through Telegram). For Russian audience — YooKassa via Telegram works.
For international — Stripe via Telegram works.

If selling subscriptions / digital goods — consider Telegram Stars
(in-app currency, no external processor needed for digital).

Don't roll your own payment flow if Telegram-native works for your
case.

### 9. Webhooks (production)

When ready to deploy:

```python
# aiogram v3
from aiogram.webhook.aiohttp_server import SimpleRequestHandler, setup_application
from aiohttp import web

WEBHOOK_PATH = "/webhook"
WEBHOOK_URL = f"https://yourdomain.com{WEBHOOK_PATH}"

async def on_startup(bot: Bot):
    await bot.set_webhook(WEBHOOK_URL, secret_token=os.environ["WEBHOOK_SECRET"])

# ... rest of webhook setup
```

```typescript
// grammy on Cloudflare Workers / Vercel / Express
import { webhookCallback } from "grammy";
// app.use("/webhook", webhookCallback(bot, "express"));
```

Use a secret token (`X-Telegram-Bot-Api-Secret-Token` header) to
verify requests come from Telegram, not random scanners.

### 10. Deployment

| Platform | Best for | Notes |
|---|---|---|
| **Railway** | Hobby + small prod bots | Easiest deploy, free tier, supports both polling and webhooks |
| **Fly.io** | Same | Free tier, global edge |
| **Cloudflare Workers** | Webhook bots | Cold-start instant, very cheap, no long polling |
| **Small VPS** (Beget / Timeweb / Hetzner) | Long-running bots, full control | systemd service, ~5$/mo |
| **PythonAnywhere** | Tiny Python bots | Easy for absolute beginners, limits on outbound |
| **Vercel / Netlify** | Webhook bots only | Stateless, no long polling |

For new bots: **Railway** for Node/Python, **Cloudflare Workers** for
TypeScript-first webhook bots.

Set env vars in the platform's dashboard, never in code.

### 11. Logging and monitoring

- Log every command and error to stdout (the platform aggregates them)
- Don't log full user messages (PII)
- Set up an error notification: bot DMs you when something explodes
  (use a separate "admin" Telegram user ID stored in env)
- Health-check endpoint if using webhooks

## Output template

```markdown
# Telegram Bot: <name>

## Goal
<one sentence — what does the bot do>

## Stack
- Language: Python aiogram v3 / Node grammy
- Mode: long polling (dev) → webhooks (prod)
- Storage: <SQLite / Postgres / Redis / JSON>
- Hosting: <Railway / Fly / VPS / CF Workers>

## Commands
- /start — ...
- /help — ...
- /<command> — ...

## Files
- bot/main.py — entry point
- bot/handlers/<n>.py — handlers
- ...

## Env vars
- TELEGRAM_BOT_TOKEN
- DATABASE_URL (if applicable)
- ADMIN_CHAT_ID
- WEBHOOK_SECRET (if webhooks)

## Pre-launch checklist
- [ ] /start works
- [ ] Token in env, not in code
- [ ] Errors caught, bot doesn't crash on bad input
- [ ] Logs to stdout
- [ ] BotFather settings: description, about, commands list
- [ ] Webhook secret configured (if production)
```

## BotFather settings — don't forget

In `@BotFather` after creating the bot:
- `/setdescription` — short text shown above the chat with new users
- `/setabouttext` — text shown on the bot's profile page
- `/setuserpic` — profile picture
- `/setcommands` — list of slash commands shown in `/` menu:
  ```
  start - Запустить бота
  help - Помощь
  ...
  ```
- `/setjoingroups` — allow / disallow adding to groups
- `/setprivacy` — `Disabled` if bot needs to read all messages in
  groups (otherwise it only sees commands and replies)

## Anti-patterns

- Token in code, committed to git ("I'll move it to env later")
- One giant `main.py` with 50 if-elif blocks for commands
- No FSM — bot "remembers" via global dict that resets on restart
- `requests` / `urllib` in async handlers (blocks the event loop) —
  use `aiohttp` / `httpx` async
- Sleeping in handler instead of scheduling background task
- Storing all users' data in one giant JSON file rewritten on every
  message
- No try/except around message sends — bot crashes when one user
  blocks it
- `bot.send_message(chat_id=user_id)` for 10000 users in a loop with
  no rate limiting — Telegram bans you for an hour
- Hardcoded chat IDs — hardcode admin chat ID in env, not in code
- Logging full message text including PII
- Skipping webhook secret verification — anyone can POST to your
  webhook URL
