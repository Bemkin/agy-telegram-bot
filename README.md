# agy-telegram-bot

Talk to a [Google Antigravity](https://antigravity.google) coding agent on your own computer from Telegram. You can also run the dev server, get screenshots of your app, open a preview link on your phone, and check git.

Unofficial: not made or endorsed by Google or Telegram. One install serves one person.

> **Read this first.** The agent can edit files and run shell commands on your computer without asking you. Plan mode tells the agent not to edit, but no code enforces it. Use this only with projects you trust, on a computer you can afford to have changed.

## Commands

| Command | What it does |
|:--|:--|
| any text | Sends the message to the agent |
| `/plan <task>` | Asks for a written plan and saves it. A button then tells the agent to carry it out |
| `/mode` | Switches between plan and direct mode. Approving a plan also switches to direct mode, and it stays there |
| `/app` | Opens the Mini App: chat, plan, history, diff summary, dev server logs |
| `/preview [port] [/path] [mobile]` | Sends a screenshot of a page on localhost |
| `/tunnel [port]`, `/tunnel stop` | Opens or closes a public link to your dev server |
| `/dev [start\|stop\|restart\|logs]` | Controls the dev server. `/dev start <command>` runs any command you give it |
| `/git [diff\|push\|pull\|log]` | Status, change summary, push, pull with rebase, recent commits |
| `/project <path>`, `/projects` | Switches project |
| `/model <name>` | Switches the Gemini model |
| `/status`, `/audit`, `/reset`, `/menu`, `/help` | State, saved log, new conversation, buttons, help |

## Setup

You need Python 3.12 or newer, a [Gemini API key](https://aistudio.google.com/) and a Telegram account.

```bash
git clone https://github.com/Bemkin/agy-telegram-bot.git
cd agy-telegram-bot
python -m venv .venv
source .venv/bin/activate           # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python -m playwright install chromium
python -m pycloudflared --version   # downloads cloudflared, needed for /app and /tunnel
cp .env.example .env
```

1. Create a bot with [@BotFather](https://t.me/BotFather) and get your numeric id from [@userinfobot](https://t.me/userinfobot).
2. In `.env`, fill in `TELEGRAM_BOT_TOKEN`, `AUTHORIZED_USER_ID` and `GEMINI_API_KEY`. Set `DEFAULT_PROJECT_DIR` and `PROJECTS_ROOT` to real folders.
3. Run `python bot.py` and send `/start` to your bot.

## How it works

- `bot.py` gets Telegram messages by long polling, so you don't open a port on your router.
- `agent_bridge.py` runs the agent through the Antigravity Python SDK.
- `server.py` serves the Mini App on `127.0.0.1:9090`. A public Cloudflare tunnel to it opens every time the bot starts.

## Security

**Who can use it.** Every Telegram command checks your user id. Every Mini App API request must carry data signed by Telegram. The server checks the signature, refuses data older than 24 hours, and accepts only your user id (`webapp_auth.py`).

**What it doesn't protect you from:**

- The agent runs as you. Its shell commands can reach anything your account can, including this bot's `.env`. Text inside a repository or web page can mislead it.
- `/tunnel` links have no login. Anyone with the link can open your dev server.
- For a plain HTML project, `/dev start` serves the whole folder, including `.env` and `.git`, to your local network. Don't tunnel a folder that holds secrets.
- Your dev server receives the bot's environment variables, including the bot token and the Gemini key.
- Prompts and replies are saved as plain text in `logs/` and in `.agent/` inside your project. Add `.agent/` to that project's `.gitignore`.

Use the bot in a private chat, not in a group.

## Known problems

- If the main model hits its rate limit, the switch to the backup model can hang the bot. Restart it.
- If the Mini App tunnel drops, the bot doesn't reopen it. Restart the bot.
- After you switch projects, plans are still saved in the first one. Set `DEFAULT_PROJECT_DIR` and restart before using `/plan` there.
- "Commit & Push" in the Mini App only pushes, and it reports success even if the push fails.
- After an approved plan runs in the Mini App, the saved report says "Verified & Completed" even if the agent failed.
- Voice notes don't work.
- `stop_bot.bat` can also stop other `cloudflared` tunnels on the same computer.

## Tests

```bash
python tests/run_all_tests.py
```

There are 25 tests. They cover the Mini App login and API, plans, logs and message formatting, with a fake agent. They don't cover the Telegram commands, the tunnel or a real agent run.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). The most useful change now is real approval: a Telegram button before each edit or command, using the SDK's `ask_user` policy.

## License

[MIT](LICENSE)
