# History module

> Available since release 0.2.0. Locked-channel protection since 0.5.0. **History v2** (the sections marked *since 0.7.0*: retention up to unlimited, pictures, search, edits and deletions, backfill after downtime, the fast link, clean shutdown) is available since [0.7.0](https://github.com/Mumcord/mumbot/releases/tag/v0.7.0). It needs Mumcord 0.11.0 or newer for the new parts; older Mumcord versions keep working as before.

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
| Kept for | 7 days (`retention_days`; since 0.7.0: `0` = no time limit, otherwise 1 to 36500). |
| Kept per channel | The newest 5000 messages (`max_messages_per_channel`; since 0.7.0: `0` = any number, otherwise up to 100000000). |
| Pictures | Next release: recorded with the message, each picture stored once (`record_images`, on). |
| Database | `history.sqlite3` in the data folder, readable only by the bot's user. |
| Logs | Counts and errors only; no texts, names or certificate hashes. |

Each stored message holds the channel path, the time the bot received it, the sender's name, the sender's certificate hash and the message HTML; a [backfilled](#filling-gaps-after-downtime-since-070) message also holds who supplied it. Messages from the server itself are not stored. Up to 0.6.1 messages larger than 8 KB (inline images) are not stored; from the next release, messages with inline pictures are recorded (text up to 8 KB, each picture up to 512 KB, 1 MB in all) unless `record_images = false`.

Old messages are deleted at start, every hour and when a channel exceeds its count. To delete everything at once, stop the bot and delete the database file and its `-wal` and `-shm` files.

## How long it is kept (since 0.7.0)

| Key | Default | Meaning |
|---|---|---|
| `retention_days` | `7` | Days a message is kept. `0` = no time limit, otherwise 1 to 36500. |
| `max_messages_per_channel` | `5000` | Newest messages kept per channel. `0` = any number, otherwise 1 to 100000000. |
| `read_back_days` | `0` | How many days back people may read, the same for everyone. `0` = everything the bot keeps. Limits reading, not keeping. |
| `max_database_mb` | `0` | Size cap of the database in MiB, `0` = no cap, otherwise at least 16. Over the cap the oldest messages of all channels are deleted. |

A bot whose config is not touched keeps 7 days and 5000 messages per channel, as before. Mumcord 0.11.0 and newer page back through everything the bot keeps (500 messages at a time); older Mumcord versions keep getting the last 7 days. For a history without an end, set `retention_days = 0` and `max_messages_per_channel = 0` and read [Disk usage](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#disk-usage) first: one million text messages take roughly 0.2 to 0.5 GB, plus about as much again for the search index.

## Search (since 0.7.0)

Mumcord 0.11.0 and newer can search what the bot recorded: up to 50 hits over the fast link, 20 over plugin data. Only what the person may read is searched (their channels, locked ones only from inside, only messages from before they joined, nothing older than `read_back_days`). Queries are never logged or stored. The index is built in the background for messages stored before the update. `search = false` keeps no index and refuses searches. Details: [Search](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#search).

## Edited and deleted messages (since 0.7.0)

Mumcord 0.11.0 lets people edit and delete their own messages. The bot applies a change only when it comes from the author's own certificate: a deleted message is removed with its text, search entry and pictures and is never served again, not even through backfill; an edited one is served with its new text, without earlier versions. An edit may not add or remove a picture. Changes the bot verified are served to Mumcord users who were away (`changes`, kept at least 90 days).

**Catching up after downtime:** the bot asks the Mumcord 0.11.0 users on the server for their change lists when it starts receiving a channel and when they say hello (at most every 10 minutes per person and channel). Only the author's own word changes a message. A deletion someone else passes on hides a message at once and erases it when the author confirms it or after `unconfirmed_deletion_days` (default 30); an edit someone else passes on never replaces a recorded text, and nothing passed on is served to others. Details: [Edited and deleted messages](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#edited-and-deleted-messages).

## Filling gaps after downtime (since 0.7.0)

While the bot is offline people keep chatting. When it is back, it asks the Mumcord users on the server for the messages of its recorded channels from exactly the time it was away (at most 7 days), the same way a Mumcord client asks another client. It asks 10 seconds after every login and again 10 minutes, 1 hour, 6 hours and 24 hours later. Locked channels are asked for only when the bot sits in them, with the password proof.

Backfilled messages keep their original send time (corrected for the supplier's clock) and are stored with the name and certificate hash of who supplied them. **They are second-hand and unsigned:** someone with a modified client could supply invented messages while the bot asks. `backfill = false` switches this off; the docs show how to list and delete what one person supplied: [Filling gaps after downtime](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#filling-gaps-after-downtime).

## Fast link: relay and direct (since 0.7.0)

Mumcord 0.11 and newer load the history over an end-to-end encrypted connection instead of plugin data (history sync v2): pages of 500 messages, up to 8 MB per answer, pictures included, instead of about 3 KB per second. Every request gets exactly what plugin data would give that person. `link` chooses the way:

| `link` | Meaning |
|---|---|
| `"relay"` (default, recommended) | Through a [mumpeer](https://github.com/Mumcord/mumpeer) relay on the server whose use list allows `history`. The bot opens no port and needs no public address. Run the peer module in the same bot (`modules = ["peer", "history"]`) or a separate peer bot. The bot must be registered (or in `allowed_groups`) like every relay user. |
| `"direct"` | Mumcord connects straight to UDP ports of the bot, set in `[history.direct]` (`addresses`, `ports`). |
| `"both"` | Either; the person's own Mumcord connection setting decides. |
| `"off"` | Plugin data only. |

`max_requesters` (default 8) sets how many people the bot serves over the fast link at once.

**Direct mode** needs the bot's public address(es) and a UDP port range:

```toml
[history]
channels = ["Lobby"]
link = "direct"                              # or "both"

[history.direct]
addresses = ["203.0.113.5", "2001:db8::5"]   # public IPv4 and/or IPv6
ports = "40000-40007"                        # one port per person connected at once
```

The bot binds a port only after an accepted offer, announces exactly the configured addresses, never dials anyone and never asks a router for a port mapping; only the asking person's certificate can connect, and an unused port closes after 10 seconds. Open the UDP range in the firewall, forward it on a home router (and name the router's public address), and in Docker publish it with the same numbers inside and outside (`-p 40000-40007:40000-40007/udp`). Details: [Fast link](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#fast-link-relay-and-direct).

## Stopping the bot (since 0.7.0)

On `SIGTERM` (`docker stop`, systemd) or Ctrl+C the bot exits with code 0 within 5 seconds. The history module first stores until when it received its channels, so the next start asks for exactly the time it was away, and writes everything into the database file.

## Transparency

After every login the bot sets its comment to a fixed notice: which channels it records, how long messages are kept, and that private messages and voice are never recorded. Since 0.7.0 it states the real limits of your config (including unlimited retention, `read_back_days` and stored pictures) and, unless `backfill = false`, that it asks Mumcord users for messages it missed. This notice cannot be turned off.

## Who gets the history

The bot follows Mumcord's own rules:

- Only people who currently receive the channel (in it or listening to it) can ask, and only for messages from before they started receiving it.
- At most 7 days back and 500 messages per request; Mumcord asks for more with "Load earlier messages". Next release: as far back as the bot keeps messages, or `read_back_days`; Mumcord before 0.11.0 still asks for 7 days only.
- About one request every 5 seconds per person; plugin data stays below the server's default rate limit.

Official Mumble clients never ask, so they see the bot as an ordinary user with a comment.

Docker setup: [Docker and Compose](Docker-and-Compose#history).

## Locked channels

A channel is locked when it or a parent restricts entering (a channel password or an ACL that denies Enter). On a standard server everyone may listen to such a channel by default, so listening must not be enough to get its history: only people inside a locked channel get it, checked again before messages are sent. With channel passwords in `[[token]]`, the bot also asks Mumcord for a password proof and answers only while the server confirms that its own password is still current. To share a password channel's history, let the bot sit in it (`server.channel`). Older Mumcord versions do not answer the proof and get no history from a bot with passwords. Details: [docs/history.md](https://github.com/Mumcord/mumbot/blob/main/docs/history.md#locked-channels).
