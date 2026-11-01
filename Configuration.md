# Configuration

The modules read one TOML file, `bot.toml` (in Docker `/config/bot.toml`), given with `--config <file>` or the `MUMBOT_CONFIG` environment variable. Modules that run together share the `[server]` section and its connection. The test bot (tester build) needs no file; it takes command-line options ([Test bot CLI](Test-Bot-CLI)).

Full reference: [docs/configuration.md](https://github.com/Mumcord/mumbot/blob/main/docs/configuration.md). Commented starting point: [`examples/bot.example.toml`](https://github.com/Mumcord/mumbot/blob/main/examples/bot.example.toml).

Rules for the whole file:

- An unknown key or section is an error, so a typo is reported at startup instead of ignored.
- The file is read once at startup. After a change, restart the bot.
- Values do not expand environment variables. Only the connect password has an environment fallback (`SERVER_PASSWORD`).
- `bot.toml` holds API keys and passwords: keep it private and never commit it.

> `[modules]`, `[peer]`, `[history]`, `[music]` and `[voice]` take effect since release 0.2.0. Release 0.1.1 knew `[server]`, `[http]`, `[[keys]]` and `[[token]]`.

## `[modules]`: which modules `mumbot run` starts (optional)

| Key | Type | Default | Meaning |
|---|---|---|---|
| `enabled` | list of `"webhook"`, `"peer"`, `"history"`, `"music"` | `[]` | Modules for `mumbot run`. `--modules`, `MUMBOT_MODULES` and the single-module commands replace it. Only the sections of the chosen modules are checked. |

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
| `server_cert_sha256` | string | none | SHA-256 of the server's certificate (64 hex digits, colons allowed). Required with `peer`, optional with `history` and `music`; a server with another certificate is refused. Rejected when `webhook` runs without `peer` or `history`. |
| `superuser` | boolean | `false` | Log in as `SuperUser` with `SUPERUSER_PASSWORD`. Local test servers only. |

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
| `allow_insecure_http` | `false` | Allows plain `http` to a relay on another host anyway, for example inside a private container network; logs a warning. Without it the bot stops. Since 0.2.1. |
| `registered_only` | `true` | Only registered users get relay tokens. `false` lets guests in and logs a warning at start. **Risk:** anyone can then use the relay as a bandwidth tunnel. Since 0.2.1. |
| `cert_requests_per_minute` | `10` | Token requests per certificate and minute, across all its sessions (besides 6 per session). At least 1. Since 0.2.1. |
| `max_pairs_per_cert` | `4` | Open relay pairs per certificate. At least 1. Since 0.2.1. |

Also needs `server.server_cert_sha256`. See [Peer](Peer). Group-based access is planned: [mumbot#31](https://github.com/Mumcord/mumbot/issues/31).

## `[history]`: the history module

| Key | Default | Meaning |
|---|---|---|
| `channels` | required | Channels to record (names, `Root/Paths` or ids); `["*"]` means every channel. Private messages never. |
| `exclude` | `[]` | Channels never recorded; wins over `channels`. |
| `retention_days` | `7` | Days a message is kept, 1 to 7. |
| `max_messages_per_channel` | `5000` | Newest messages kept per channel, 1 to 100000. |
| `database` | `history.sqlite3` in the data folder | SQLite file, created readable only by the bot's user. One per server. |

See [History](History).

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
