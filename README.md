# pi-telegram

![pi-telegram screenshot](screenshot.png)

> Full pi build session: [View the session transcript](https://pi.dev/session/#14acfe07b7844c8abec55ed9fbddc17f), which captures the full pi session in which `pi-telegram` was built.

Telegram DM bridge for pi with multi-bot support.

## Install

From git:

```bash
pi install git:github.com/rishi-ie/pi-telegram
```

Or for a single run:

```bash
pi -e git:github.com/rishi-ie/pi-telegram
```

## Configure

### Telegram

1. Open [@BotFather](https://t.me/BotFather)
2. Run `/newbot`
3. Pick a name and username
4. Copy the bot token

### pi

The extension stores config in:

```text
~/.pi/agent/telegram-bots.json
```

## Commands

### Create a bot

```bash
/telegram-create
```

Prompts for a bot name and token, then saves it to the config.

### Connect to a bot

```bash
/telegram-connect
```

Shows a list of available bots. Select one to connect. Only one bot can be connected per session.

### Disconnect

```bash
/telegram-disconnect
```

Disconnects from the currently connected bot.

### Delete a bot

```bash
/telegram-delete <name>
```

Removes a bot from the config. Can also be called without arguments to select from a list.

### Status

```bash
/telegram-status
```

Shows all configured bots and their connection status:

```
=== Telegram Bots ===
- my-bot: @MyBot [session-name]
- other-bot: @OtherBot (idle)
- project-bot: @ProjectBot (unpaired)

Current session: session-name
Connected: my-bot
```

## Pair your Telegram account

After connecting to a bot:

1. Open the DM with your bot in Telegram
2. Send `/start`

The first DM user becomes the allowed Telegram user for that bot. The bridge only accepts messages from that user.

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

## Notes

- Multiple pi sessions can each connect to their own Telegram bot independently
- Each session uses its own temp directory based on the session identifier (derived from current working directory)
- Replies are sent as normal Telegram messages, not quote-replies
- Long replies are split below Telegram's 4096 character limit
- Outbound files are sent via `telegram_attach`

## License

MIT