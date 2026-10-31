# Modules

mumbot is one bot built from modules. Each module is a job the bot does while it is online; you choose which ones run. Several modules in one process share **one Mumble connection**: one bot user, one client certificate, one reconnect loop.

> `mumbot run`, `[modules]` and the `peer`, `history` and `music` modules are available since release 0.2.0. Release 0.1.1 had `mumbot webhook` only.

| Module | What it does | Needs in `bot.toml` | Page |
|---|---|---|---|
| `webhook` | HTTP API that posts messages into channels. | `[http]`, at least one `[[keys]]` | [Webhook](Webhook) |
| `peer` | Announces a mumpeer relay to Mumcord clients and hands out relay tokens. | `[peer]`, `server.server_cert_sha256` | [Peer](Peer) |
| `history` | Records the chat of chosen channels and answers Mumcord's history sync. | `[history]` | [History](History) |
| `music` | HTTP API that plays MP3s as voice into a channel, with a queue. | `[music]` with a `media_dir` or URLs, at least one `[[music.keys]]` | [Music](Music) |

## Choosing modules

One module:

```bash
mumbot webhook --config bot.toml
mumbot peer --config bot.toml
mumbot history --config bot.toml
mumbot music --config bot.toml
```

Several modules on the command line:

```bash
mumbot run --config bot.toml --modules webhook,peer,history,music
MUMBOT_MODULES=webhook,peer,history,music mumbot run --config bot.toml   # same, handy in Docker
```

Or in the config file, then just `mumbot run --config bot.toml`:

```toml
[modules]
enabled = ["webhook", "peer", "history"]
```

## Rules

- The command line wins: `--modules`, `MUMBOT_MODULES` and the single-module commands (`mumbot webhook`, `mumbot peer`, `mumbot history`, `mumbot music`) replace the config's list.
- `mumbot run` without any choice stops with an error that names both ways to choose. An unknown module name is an error.
- Only the sections of the chosen modules are checked, so one `bot.toml` can hold settings for modules that do not run.
- When one module fails, the whole bot stops. In Docker, the restart policy brings it back.
- The music module moves the shared bot user into the channel of the track it plays and back to `server.channel` afterwards. The other modules work the same from any channel.
- `server.server_cert_sha256` is required with `peer`, optional with `history` and `music`, and then protects the shared connection. When `webhook` runs without `peer` or `history`, the key is rejected (the webhook module does not pin yet).

## In Docker

The image runs `webhook` by default, so existing webhook setups need no change. To run another module, set the container command (`["history"]`, `["music"]`, …); to run several, set the command to `["run"]` and list the modules in `MUMBOT_MODULES` or `[modules]`.

The image's health check asks the webhook module's `/health` on port 8080. When the webhook module does not run, disable the health check or replace it (the music module answers `/health` on its own port). Examples: [Docker and Compose](Docker-and-Compose).

## Voice

The music module (and the tester's `play` command) send voice. The bitrate and packet length come from `[voice]` and can be overridden per module and on the command line; see [Configuration](Configuration#voice-voice-bitrate).
