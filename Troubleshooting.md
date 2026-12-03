# Troubleshooting

Turn on more logging with `RUST_LOG=info` (the Docker image's default) or `RUST_LOG=debug`. Without `RUST_LOG` the binary logs errors only.

## Start-up errors

| Message or symptom | Cause and fix |
|---|---|
| `` `say` is not a command of this build `` (exit code 2) | Test commands are only in the tester build. Use `ghcr.io/mumcord/mumbot-tester` or the `mumbot-tester-…` archive. |
| `mumbot run` stops with an error about choosing modules | Name the modules with `--modules`, `MUMBOT_MODULES` or `[modules] enabled`. |
| An unknown key or section | Every key is checked; look for a typo. See [Configuration](Configuration). |
| `server.server_cert_sha256 is only used with the peer or history module` | The webhook module does not pin yet. Remove the key, or run it together with `peer` or `history`. |
| The peer bot wants `server.server_cert_sha256` | The peer module requires the pin: `openssl x509 -in <server cert> -noout -fingerprint -sha256` on the server host. |
| `voice frame_ms … is not supported: use 10 or 20` | 40 and 60 ms packets are not supported. |
| A bitrate outside 6000 to 510000 | Out-of-range values stop the start. |
| The music module will not start | It needs at least one `[[music.keys]]` and a `media_dir` or `[music.urls] enabled = true`. |
| The bot ignores a config change | The file is read once; restart the bot. |

## Connection

- **The server refuses another certificate.** With `server_cert_sha256` set, the bot only joins the server with exactly that certificate. After a planned certificate change on the server, update the value.
- **The bot is a new, unknown user after a restart.** The data folder was lost. Keep `/data` on a volume; the certificate is the bot's identity.
- **Connect password.** Set `SERVER_PASSWORD` in the environment (empty counts as unset).

## Docker

- **Container is "unhealthy".** The image's health check asks the webhook module on port 8080. For `peer`, `history`, `music` or `plugins` alone, disable the health check or point it at the music module's `/health` on 8081. See [Docker and Compose](Docker-and-Compose).
- **`listening outside loopback over plain HTTP` warning.** Expected inside a container (`0.0.0.0`); publish the port to `127.0.0.1` only.
- **Permission denied reading `bot.toml`.** The container runs as uid 10001; the mounted file must be readable for it (`chmod 644`, or ownership).
- **`peer`, `history`, `music` or `plugins` is not a command.** These modules need release 0.2.0 or newer (`plugins`: 0.3.0); release 0.1.1 had `webhook` only.

## Webhook

- `401`: missing or unknown `X-API-Key`. `403`: the channel is not in this key's list. `429`: rate limit (`http.rate_limit_per_minute`).
- The message arrives without formatting: only a small Markdown subset is supported; HTML is always escaped.

## Peer

- **Mumcord clients do not use the relay.** The bot must be a registered user (`mumbot … register`), the server must be 1.4 or newer, and the relay must answer (`peer: relay status failed` in the log).
- **Tokens fail with `relay-down` or `relay-full`.** Check the relay; with `rate-limited`, a client asked more than 6 times a minute.

## History

- **`history: configured channel not found, skipped`.** A name in `channels` does not exist (yet). Channels are resolved at login; restart after creating one.
- **Nothing recorded from another channel.** The bot needs the "Listen" permission there, and enough channel listeners if the server limits them.
- **Official Mumble users see no history.** History sync is a Mumcord feature; official clients never ask.
- **Mumcord 0.11 loads the history slowly (next release).** It falls back to plugin data when no fast link is possible: the relay does not list the use `history`, the bot is not registered (or not in the relay's `allowed_groups`), `link = "off"`, all `max_requesters` slots are busy, or with `link = "direct"` the UDP ports are not reachable. See [History](History#fast-link-relay-and-direct-next-release).
- **The bot refuses to start with `link = "direct"`.** It needs a `[history.direct]` section with `addresses` and `ports`.

## Music

- **Track plays but nobody hears it.** The bot needs "Speak" in that channel; a server that mutes or suppresses the bot drops the voice silently. Without "Enter" the track fails with a log line.
- `403` for a URL: URLs are disabled, the host is not in `allow_hosts`, or it resolves to a private address.
- `502`: the download timed out, did not answer 200, or redirected (redirects are not followed).
- `409`: queue full. `413` / `422`: track too large or too long.
- **The log says `voice bitrate lowered to fit the server's bandwidth limit`.** The server allows less bandwidth than configured; the bot adapts. Raise the server's limit or lower `bitrate`.
