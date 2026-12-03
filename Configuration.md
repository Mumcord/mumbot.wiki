# Configuration

The modules read one TOML file, `bot.toml` (in Docker `/config/bot.toml`), given with `--config <file>` or the `MUMBOT_CONFIG` environment variable. Modules that run together share the `[server]` section and its connection. The test bot (tester build) needs no file; it takes command-line options ([Test bot CLI](Test-Bot-CLI)).

Full reference: [docs/configuration.md](https://github.com/Mumcord/mumbot/blob/main/docs/configuration.md). Commented starting point: [`examples/bot.example.toml`](https://github.com/Mumcord/mumbot/blob/main/examples/bot.example.toml).

Rules for the whole file:

- An unknown key or section is an error, so a typo is reported at startup instead of ignored.
- The file is read once at startup. After a change, restart the bot.
- Values do not expand environment variables. Only the connect password has an environment fallback (`SERVER_PASSWORD`).
- `bot.toml` holds API keys and passwords: keep it private and never commit it.

> `[modules]`, `[peer]`, `[history]`, `[music]` and `[voice]` came with release 0.2.0, `[plugins]` with 0.3.0, `server.avatar` and the peer keys `allowed_groups`, `group_channel` and `max_cameras_per_channel` with 0.5.0. Release 0.1.1 knew `[server]`, `[http]`, `[[keys]]` and `[[token]]`.

## `[modules]`: which modules `mumbot run` starts (optional)

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | list of `"webhook"`, `"peer"`, `"history"`, `"music"`, `"plugins"` | `[]` | Modules for `mumbot run`. `--modules`, `MUMBOT_MODULES` and the single-module commands replace it. Only the sections of the chosen modules are checked. |

## `[server]`: the Mumble server and the bot's identity

| Key | Type | Default | Meaning |
|---|---|---|---|
| `host` | string | `"127.0.0.1"` | Server address. |
| `port` | integer | `64738` | Server port (TCP and UDP). |
| `name` | string | `"Mumbot"` | User name people see. |
| `cert_name` | string | `name`, other characters than `A-Z a-z 0-9 - _` replaced by `_` | Name of the persistent client certificate. Keep it stable to keep the bot's identity. |
| `channel` | string | root channel | Channel to join at login: a name (`Lobby`) or a path (`Root/Ops/Alerts`). |
| `password` | string | none | Connect password. Prefer the `SERVER_PASSWORD` environment variable. |
| `data_dir` | path | `MUMBOT_DATA`, else `MUMCORD_BOT_DATA`, else `$XDG_DATA_HOME/mumbot`, else `~/.local/share/mumbot` | Folder for the client certificate (and the history database). Docker: `/data` on a volume. |
| `server_cert_sha256` | string | none | SHA-256 of the server's certificate (64 hex digits, colons allowed). Required with `peer` and `plugins`, optional with `history` and `music`; a server with another certificate is refused. Rejected when `webhook` runs without `peer`, `history` or `plugins`. |
| `superuser` | boolean | `false` | Log in as `SuperUser` with `SUPERUSER_PASSWORD`. Local test servers only. |
| `avatar` | string | none | The bot's avatar: an `https` image URL or a base64 string of a PNG or JPEG (no file path, no plain `http`). Loaded once at startup (10 s timeout, at most 2 MiB), checked, scaled to Mumble's 600 x 60 pixel limit and set as the bot's user texture. If that fails the bot logs a warning and runs without an avatar until the next start. |

## `[http]` and `[[keys]]`: the webhook module

| Key | Type | Default | Meaning |
|---|---|---|---|
| `http.listen` | `"ip:port"` | `"127.0.0.1:8080"` | Listener. Any non-loopback address logs a plain-HTTP warning. In Docker use `"0.0.0.0:8080"` and publish the port to `127.0.0.1`. |
| `http.rate_limit_per_minute` | integer | `20` | Requests per minute per key (`429` beyond). |
| `http.delivery_timeout_secs` | integer | `3` | How long `POST /message` waits for a possible denial. |

One `[[keys]]` block per caller, at least one:

| Key | Meaning |
|---|---|
| `key` | The secret for the `X-API-Key` header (`openssl rand -hex 32`). |
| `label` | Name used in the log instead of the key. |
| `channels` | Channels this key may write to, names and ids mixed: `["Lobby", 42]`. |

## `[[token]]`: channel passwords (optional)

| Key | Meaning |
|---|---|
| `channel` | Channel name or id. |
| `password` | The channel password (presented at login as a Mumble access token). Never logged. |

`[[tokens]]` is accepted as well.

## `[peer]`: the peer module

| Key | Default | Meaning |
|---|---|---|
| `api_url` | required | Base URL of the mumpeer relay's API, for example `"http://127.0.0.1:7480"`. |
| `api_secret_file` | none | File with the API secret on its first line. `MUMBOT_PEER_API_SECRET` wins when set; one of both is required, at least 32 characters. |
| `api_fp` | none | SHA-256 of the relay API's TLS certificate. Required for `https`. |
| `allow_insecure_http` | `false` | Allows plain `http` to a relay on another host anyway, for example inside a private container network; logs a warning. Without it the bot stops. |
| `registered_only` | `true` | Only registered users get relay tokens. `false` lets guests in and logs a warning at start. **Risk:** anyone can then use the relay as a bandwidth tunnel. |
| `cert_requests_per_minute` | `10` | Token requests per certificate and minute, across all its sessions (besides 6 per session). At least 1. |
| `max_pairs_per_cert` | `4` | Open relay pairs per certificate. At least 1. |
| `allowed_groups` | none | Instead of every registered user, only the members of these Mumble groups get tokens (both users of a pair). The bot reads the members through an ACL query, which a standard server answers only for people with the **Write** permission on `group_channel`; without it, or with a group the channel does not define, the bot refuses to start. |
| `group_channel` | `Root` | Channel whose ACL defines `allowed_groups`. |
| `max_cameras_per_channel` | `9` | Cameras one channel may run at the same time; one more gets `room-full`. At least 1. |

Also needs `server.server_cert_sha256`. See [Peer](Peer).

## `[history]`: the history module

| Key | Default | Meaning |
|---|---|---|
| `channels` | required | Channels to record (names, `Root/Paths` or ids); `["*"]` means every channel. Private messages never. |
| `exclude` | `[]` | Channels never recorded; wins over `channels`. |
| `retention_days` | `7` | Days a message is kept. Up to 0.6.1: 1 to 7. Next release: `0` = no time limit, otherwise 1 to 36500. |
| `max_messages_per_channel` | `5000` | Newest messages kept per channel. Up to 0.6.1: 1 to 100000. Next release: `0` = any number, otherwise 1 to 100000000. |
| `database` | `history.sqlite3` in the data folder | SQLite file, created readable only by the bot's user. One per server. |

New in the next release (in `main` now):

| Key | Default | Meaning |
|---|---|---|
| `read_back_days` | `0` | How many days back people may read, the same for everyone; `0` = everything the bot keeps, otherwise 1 to 36500. Limits reading, not keeping. |
| `max_database_mb` | `0` | Size cap in MiB; `0` = no cap, otherwise at least 16. Over the cap the oldest messages of all channels are deleted. |
| `backfill` | `true` | After downtime, ask Mumcord users for the messages the bot missed. `false`: never ask, ignore every answer. |
| `record_images` | `true` | Record messages with inline pictures; each picture is stored once. `false`: only messages of at most 8 KB, as before. |
| `search` | `true` | Keep a full-text index so Mumcord users can search what they may read. `false`: no index, searches refused. |
| `unconfirmed_deletion_days` | `30` | 1 to 365. A message hidden because someone other than its author passed on its deletion is erased after this many days without the author's confirmation. |
| `link` | `"relay"` | Fast link for Mumcord 0.11 and newer: `"relay"` (through a mumpeer relay that allows history, no open port), `"direct"` (UDP ports of `[history.direct]`), `"both"` or `"off"` (plugin data only). |
| `max_requesters` | `8` | People served over the fast link at the same time, 1 to 64. |

### `[history.direct]`: direct connections (next release)

Required when `link` is `"direct"` or `"both"`.

| Key | Default | Meaning |
|---|---|---|
| `addresses` | required | The public IP addresses (IPv4 and/or IPv6, 1 to 8) people reach the bot at; announced exactly as given. Behind a router: the router's public address. No host names, no `0.0.0.0` or `::`. |
| `ports` | required | UDP port (`40000`) or range (`"40000-40007"`). One port per person connected directly at once, so make the range at least `max_requesters`. Open it in the firewall; in Docker publish it with the same numbers. |

See [History](History) and the full reference [docs/configuration.md](https://github.com/Mumcord/mumbot/blob/main/docs/configuration.md#history-the-history-bot).

## `[music]`, `[music.urls]`, `[[music.keys]]`: the music module

| Key | Default | Meaning |
|---|---|---|
| `listen` | `"127.0.0.1:8081"` | The music API's own listener. |
| `channel` | the bot's current channel | Where a track plays when the request names no channel. |
| `media_dir` | none | Folder that `{"file": …}` plays from. |
| `return_home` | `true` | Move back to `server.channel` when the queue is empty. |
| `volume` | `60` | Start volume in percent (0–100). |
| `max_queue` | `10` | Waiting tracks (`409` beyond). |
| `max_track_mb` | `20` | Size cap (`413`). |
| `max_track_secs` | `900` | Length cap (`422`). |
| `rate_limit_per_minute` | `30` | Requests per key (`429`). |
| `bitrate`, `frame_ms` | from `[voice]` | The music's voice settings. |

`[music.urls]`: `enabled` (`false`), `allow_hosts` (`[]`, `"*.example.com"` allows subdomains; required when enabled), `allow_private` (`false`), `timeout_secs` (`20`).

`[[music.keys]]`: `key`, `label`, `channels`, like `[[keys]]`, at least one. The channels are the ones the key may play into. See [Music](Music).

## `[plugins]`: the plugins module

One `[[plugins.announce]]` entry per suggested plugin, 1 to 8 entries, in the order Mumcord shows them. Needs `server.server_cert_sha256` and a registered bot user. The whole announcement must fit into 1000 bytes; everything is checked at start.

| Key | Meaning |
|---|---|
| `id` | Plugin id from its manifest: 3 to 32 characters (lowercase letters, digits, `-`), starting with a letter. Each id once. |
| `min` | Lowest version the community uses, `MAJOR.MINOR.PATCH`. |
| `source` | `official`, or the `https://` address of a third-party repository's `index.json`. |
| `key` | The third-party repository's minisign public key. Required for a third-party source, not allowed for `official`. |
| `for` | What the community uses the plugin for, 1 to 40 characters, shown to users. |

See [Plugins](Plugins).

## `[voice]`: voice bitrate

For every module that sends voice: the music module and the tester's `play` command.

| Key | Default | Environment | Meaning |
|---|---|---|---|
| `bitrate` | `96000` | `MUMBOT_VOICE_BITRATE` | Opus bitrate in bit/s, 6000 to 510000. Mumcord's default. |
| `frame_ms` | `20` | `MUMBOT_VOICE_FRAME_MS` | Packet length: `10` or `20` ms. |

```toml
[voice]
bitrate = 64000
frame_ms = 20
```

Precedence, highest first: `--bitrate` / `--frame-ms`, the environment variable, the module's own section (`[music]`), `[voice]`, the default. **The server's bandwidth limit wins:** the bot lowers the bitrate to fit (counting packet headers) and logs `voice bitrate lowered to fit the server's bandwidth limit`. It never sends below 6000 bit/s.

## Environment variables

| Variable | Meaning |
|---|---|
| `MUMBOT_CONFIG` | Config file path when `--config` is not given. The image sets `/config/bot.toml`. |
| `MUMBOT_MODULES` | Modules for `mumbot run`, comma-separated. |
| `MUMBOT_DATA` | Data folder (certificate, history database). The image sets `/data`. `MUMCORD_BOT_DATA` is the older name. |
| `SERVER_PASSWORD` | Connect password of the server. |
| `SUPERUSER_PASSWORD` | SuperUser password for `--superuser` or `superuser = true`. |
| `MUMBOT_PEER_API_SECRET` | The relay's API secret; wins over `peer.api_secret_file`. |
| `MUMBOT_VOICE_BITRATE`, `MUMBOT_VOICE_FRAME_MS` | Voice settings, see above. |
| `MUMBOT_TESTENV_DIR` | Folder whose `.env` is a fallback for the two passwords (default `./testenv`); `MUMCORD_TESTENV_DIR` is the older name. |
| `RUST_LOG` | Log level: `error`, `warn`, `info` (the image's default) or `debug`. Without it the binary logs errors only. |

## A combined example

```toml
[modules]
enabled = ["webhook", "history"]

[server]
host = "mumble.example.org"
name = "Ops Bot"
channel = "Root/Ops"
server_cert_sha256 = "REPLACE-WITH-THE-SERVER-CERTIFICATE-SHA256"

[http]
listen = "127.0.0.1:8080"

[[keys]]
key = "REPLACE-WITH-A-LONG-RANDOM-KEY"
label = "ci"
channels = ["Ops"]

[history]
channels = ["Ops", "Lobby"]
```

The connect password comes from `SERVER_PASSWORD` in the environment. Webhook plus history may carry the server pin, since the history module uses it.
