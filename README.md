# pi-telegram

![pi-telegram screenshot](screenshot.png)

> Full pi build session: [View the session transcript](https://pi.dev/session/#14acfe07b7844c8abec55ed9fbddc17f), which captures the full pi session in which `pi-telegram` was built.

Telegram DM bridge for pi with **multi-bot support**. Manage multiple Telegram bots and connect different sessions to different bots.

## Quick Install

Give this prompt to your pi agent:

```
Install the pi-telegram extension from git:github.com/rishi-ie/pi-telegram
```

Or for a single run:

```
pi -e git:github.com/rishi-ie/pi-telegram
```

Or manually:

```bash
pi install git:github.com/rishi-ie/pi-telegram
```

## Configure

### Telegram

1. Open [@BotFather](https://t.me/BotFather)
2. Run `/newbot`
3. Pick a name and username
4. Copy the bot token

### Create a bot in pi

```bash
/telegram-create
```

Prompts for:
- **Bot name** - a unique identifier (e.g., `project-a`, `work-bot`)
- **Bot token** - paste your Telegram bot token

The bot is validated against the Telegram API and saved to config.

### Connect to a bot

```bash
/telegram-connect
```

Shows a list of available bots:
```
1. project-a (@MyProjectBot)
2. work-bot (@WorkBot)
3. test-bot (@TestBot)
```

Select one to connect. Only one bot can be connected per session.

### Disconnect

```bash
/telegram-disconnect
```

### Delete a bot

```bash
/telegram-delete <name>
```

Or call without arguments to select from a list.

### Status

```bash
/telegram-status
```

Shows all bots and their connection status:

```
=== Telegram Bots ===
- project-a: @MyProjectBot [my-project-session]
- work-bot: @WorkBot (idle)
- test-bot: @TestBot (unpaired)

Current session: my-project-session
Connected: project-a
```

Status indicators:
- `[session-name]` - bot is connected in this session
- `(idle)` - bot is configured but not currently connected
- `(unpaired)` - bot needs Telegram account pairing

## Pair your Telegram account

After connecting to a bot:

1. Open the DM with your bot in Telegram
2. Send `/start`

The first DM user becomes the allowed Telegram user for that bot. The bridge only accepts messages from that user.

## Config Location

The extension stores config in:

```text
~/.pi/agent/telegram-bots.json
```

## Usage

Chat with your bot in Telegram DMs.

### Send text

Send any message in the bot DM. It is forwarded into pi with a `[telegram]` prefix.

### Send images and files

Send images, albums, or files in the DM.

The extension:
- downloads them to `~/.pi/agent/tmp/telegram-{session}`
- includes local file paths in the prompt
- forwards inbound images as image inputs to pi

### Ask for files back

If you ask pi for a file or generated artifact, pi should call the `telegram_attach` tool. The extension then sends those files with the next Telegram reply.

Examples:
- `summarize this image`
- `read this README and summarize it`
- `write me a markdown file with the plan and send it back`
- `generate a shell script and attach it`

### Stop a run

In Telegram, send:

```text
stop
```

or:

```text
/stop
```

That aborts the active pi turn.

### Queue follow-ups

If you send more Telegram messages while pi is busy, they are queued and processed in order.

## Streaming

The extension streams assistant text previews back to Telegram while pi is generating.

It tries Telegram draft streaming first with `sendMessageDraft`. If that is not supported for your bot, it falls back to `sendMessage` plus `editMessageText`.

## Multi-Session Support

Each pi session can connect to a different Telegram bot. The session is identified by the current working directory name.

Example workflow:
```
# Terminal 1 - Project A
cd ~/projects/project-a && pi
/telegram-connect  # select "project-a" bot

# Terminal 2 - Project B
cd ~/projects/project-b && pi
/telegram-create   # create a new bot
/telegram-connect # select "project-b" bot

# Now you have two independent sessions, each connected to its own bot
```

## Commands Reference

| Command | Description |
|---------|-------------|
| `/telegram-create` | Create a new bot instance |
| `/telegram-connect` | Connect to an existing bot |
| `/telegram-disconnect` | Disconnect from current bot |
| `/telegram-delete <name>` | Remove a bot from config |
| `/telegram-status` | Show all bots and their status |

## Notes

- Multiple pi sessions can each connect to their own Telegram bot independently
- Each session uses its own temp directory based on the session identifier (derived from current working directory)
- Replies are sent as normal Telegram messages, not quote-replies
- Long replies are split below Telegram's 4096 character limit
- Outbound files are sent via `telegram_attach`

## License

MIT