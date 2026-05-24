# Telegram Bridge for pi

Connect your Telegram bots to pi sessions. Manage multiple bots, each running in its own session.

## What is this?

A pi extension that bridges Telegram Direct Messages with your pi coding agent. Send messages to your bot on Telegram → they appear in pi with a `[telegram]` prefix. Replies stream back to Telegram in real-time.

Supports multiple bots across multiple sessions.

## Installation

Give this to your pi agent:

```
Install the pi-telegram extension from git:github.com/rishi-ie/pi-telegram
```

Or manually:

```bash
pi install git:github.com/rishi-ie/pi-telegram
```

## Setup

### 1. Create a Telegram bot

1. Open [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot`
3. Follow the prompts to name and create your bot
4. Copy the bot token

### 2. Add the bot to pi

```bash
/telegram-create
```

You'll be prompted for:
- **Bot name** - a short identifier (e.g., `work`, `personal`, `client-x`)
- **Bot token** - paste the token from BotFather

### 3. Connect

```bash
/telegram-connect
```

Select your bot from the list.

### 4. Pair your account

Send `/start` to your bot in Telegram. Your account is now paired - the bot will only accept messages from you.

## Usage

Send messages to your bot on Telegram. They appear in pi as user messages prefixed with `[telegram]`.

### Text

Just type normally. Your message goes to pi with the `[telegram]` prefix.

### Files

Send images, documents, audio, or videos directly. They're downloaded and the file paths are included in your prompt. Images are sent as image content.

### Get files back

Ask pi to generate something:

```
Write a script that does X and send it back to me
```

pi uses the `telegram_attach` tool and the file arrives in your Telegram chat.

### Stop a run

```
stop
```

Abort the current pi turn.

### Queue messages

Send multiple messages while pi is busy. They're queued and processed in order.

## Commands

| Command | What it does |
|---------|--------------|
| `/telegram-create` | Add a new bot |
| `/telegram-connect` | Connect to a bot |
| `/telegram-disconnect` | Disconnect current bot |
| `/telegram-delete <name>` | Remove a bot |
| `/telegram-status` | Show all bots and status |

## Multiple Sessions

Each session connects to one bot. Different terminals, different bots.

```
Terminal 1:
  cd ~/work/projects/api && pi
  /telegram-connect  → selects "api-bot"

Terminal 2:
  cd ~/work/projects/web && pi
  /telegram-create   → creates "web-bot"
  /telegram-connect  → selects "web-bot"
```

Both bots work independently.

## File Storage

Incoming files go to:

```
~/.pi/agent/tmp/telegram-{session}/
```

Where `{session}` is your current working directory name.

Bot configuration:

```
~/.pi/agent/telegram-bots.json
```

## Example Config

```json
{
  "bots": [
    {
      "name": "work",
      "token": "123456:ABC-DEF...",
      "username": "MyWorkBot",
      "allowedUserId": 12345678
    }
  ]
}
```

## License

MIT