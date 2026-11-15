# History module

> Available since release 0.2.0. Locked-channel protection since 0.5.0.

Mumble servers keep no chat history: whoever was offline misses what was said. Mumcord clients fill those gaps among each other with **history sync**, but only while someone who saw the messages is online. The history module is that someone, around the clock. It records the chat of the channels you choose and answers Mumcord's history sync requests exactly like a Mumcord client with "Share my channel history" switched on. Nothing is installed or changed on the server.

Full reference: [docs/history.md](https://github.com/Mumcord/mumbot/blob/main/docs/history.md).

## Run it

```toml
[server]
host = "mumble.example.org"
name = "History"          # shown to everyone; pick a name that says what the bot does
channel = "Lobby"         # where the bot sits
server_cert_sha256 = "<SHA-256 of the Mumble server certificate>"   # recommended

[history]
channels = ["Lobby", "Raid"]
```

```bash
mumbot history --config bot.toml
mumbot run --config bot.toml --modules history,webhook   # with other modules, one bot user
```

- The server must be Mumble 1.4 or newer (plugin data and channel listeners).
- The bot sits in `server.channel` and **listens** to every other recorded channel, so it gets their chat without moving. It needs the "Listen" permission there (everyone has it by default).
- The channel list is resolved at every login; a channel created later is picked up after a restart.

## Privacy defaults

| What | Default |
|---|---|
| Channels recorded | Only the ones in `channels` (minus `exclude`); `["*"]` means every channel. |
| Private messages | Never recorded. |
| Voice | Never recorded. |
| Kept for | 7 days (`retention_days`, 1 to 7). |
| Kept per channel | The newest 5000 messages (`max_messages_per_channel`, 1 to 100000). |
| Database | `history.sqlite3` in the data folder, readable only by the bot's user. |
| Logs | Counts and errors only; no texts, names or certificate hashes. |

Each stored message holds the channel path, the time the bot received it, the sender's name, the sender's certificate hash and the message HTML. Messages larger than 8 KB (inline images) and messages from the server itself are not stored.

Old messages are deleted at start, every hour and when a channel exceeds its count. To delete everything at once, stop the bot and delete the database file and its `-wal` and `-shm` files.

## Transparency

After every login the bot sets its comment to a fixed notice: which channels it records, how long messages are kept, and that private messages and voice are never recorded. This notice cannot be turned off.

## Who gets the history

The bot follows Mumcord's own rules:

- Only people who currently receive the channel (in it or listening to it) can ask, and only for messages from before they started receiving it.
- At most 7 days back and 500 messages per request; Mumcord asks for more with "Load earlier messages".
- About one request every 5 seconds per person; plugin data stays below the server's default rate limit.

Official Mumble clients never ask, so they see the bot as an ordinary user with a comment.

Docker setup: [Docker and Compose](Docker-and-Compose#history).

## Locked channels

A channel is locked when it or a parent restricts entering (a channel password or an ACL that denies Enter). On a standard server everyone may listen to such a channel by default, so listening must not be enough to get its history: only people inside a locked channel get it, checked again before messages are sent. With channel passwords in `[[token]]`, the bot also asks Mumcord for a password proof and answers only while the server confirms that its own password is still current. To share a password channel's history, let the bot sit in it (`server.channel`). Older Mumcord versions do not answer the proof and get no history from a bot with passwords. Details: [docs/history.md](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#locked-channels).
