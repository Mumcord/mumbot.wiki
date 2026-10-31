# Docker and Compose

## The images

| Image | Contains |
|---|---|
| `ghcr.io/mumcord/mumbot:<version>` | The main build: `webhook`, `peer`, `history`, `music`. |
| `ghcr.io/mumcord/mumbot-tester:<version>` | The same plus the test bot (from the next release). |

- Multi-arch (`linux/amd64`, `linux/arm64`), runs as uid 10001.
- `MUMBOT_CONFIG=/config/bot.toml`, `MUMBOT_DATA=/data`, `RUST_LOG=info`.
- Entrypoint `mumbot`, default command `webhook`. Set the command to `peer`, `history`, `music` or `run` for other modules.
- Health check: `GET http://127.0.0.1:8080/health` (the webhook module). Disable or replace it when the webhook module does not run.
- Keep `/data` on a volume: it holds the bot's client certificate (its identity) and the history database.

## Ready-made examples

All in [`examples/`](https://github.com/Mumcord/mumbot/tree/main/examples), each with a commented `bot.example.toml`, an `.env.example` and a README with the steps.

| Example | Use it to |
|---|---|
| [`webhook/`](https://github.com/Mumcord/mumbot/tree/main/examples/webhook) | Run the webhook bot against the Mumble server you already have. |
| [`webhook-with-server/`](https://github.com/Mumcord/mumbot/tree/main/examples/webhook-with-server) | Try everything on one machine: bot plus a standard Mumble server. |
| [`peer-with-relay/`](https://github.com/Mumcord/mumbot/tree/main/examples/peer-with-relay) | Peer bot with a mumpeer relay (`ghcr.io/mumcord/mumpeer:0.1.0`) and a standard Mumble server. |
| [`history/`](https://github.com/Mumcord/mumbot/tree/main/examples/history) | History bot against the Mumble server you already have. |
| [`music/`](https://github.com/Mumcord/mumbot/tree/main/examples/music) | Music bot with a read-only media folder. |
| [`ci-test-bot/`](https://github.com/Mumcord/mumbot/tree/main/examples/ci-test-bot) | A throwaway server plus the tester image for CI. |

> The peer, history and music modules need an image from the next release. Until then, build the image from the repository as [`examples/music/README.md`](https://github.com/Mumcord/mumbot/blob/main/examples/music/README.md) shows.

The examples harden the container: `read_only: true`, `cap_drop: [ALL]`, `no-new-privileges`, ports published to `127.0.0.1` only. Secrets come from the git-ignored `.env`.

## Webhook

```yaml
services:
  mumbot:
    image: ghcr.io/mumcord/mumbot:0.1.1
    restart: unless-stopped
    environment:
      SERVER_PASSWORD: ${SERVER_PASSWORD:-}
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ./bot.toml:/config/bot.toml:ro
      - mumbot-data:/data

volumes:
  mumbot-data:
```

`bot.toml` needs `[http] listen = "0.0.0.0:8080"` inside the container; the warning about a non-loopback listener is expected there.

## Peer with relay

Three services: a Mumble server, the mumpeer relay and the peer bot sharing the relay's network, so the relay API stays on loopback.

```yaml
  mumpeer:
    image: ghcr.io/mumcord/mumpeer:0.1.0
    environment:
      MUMPEER_API_SECRET: ${PEER_API_SECRET:?set PEER_API_SECRET in .env}
    ports:
      - "${RELAY_BIND:-127.0.0.1}:443:443/udp"
      - "${RELAY_BIND:-127.0.0.1}:443:443/tcp"
    volumes:
      - ./mumpeer.toml:/config/mumpeer.toml:ro
      - mumpeer-data:/var/lib/mumpeer

  mumbot:
    image: ghcr.io/mumcord/mumbot:<next release>
    command: ["peer"]
    network_mode: "service:mumpeer"
    environment:
      MUMBOT_PEER_API_SECRET: ${PEER_API_SECRET:?set PEER_API_SECRET in .env}
      SERVER_PASSWORD: ${SERVER_PASSWORD:-}
    volumes:
      - ./bot.toml:/config/bot.toml:ro
      - mumbot-data:/data
    healthcheck:
      disable: true
```

The bot's `bot.toml` points `[peer] api_url` at `http://127.0.0.1:7480` and pins the server with `server_cert_sha256`. Register the bot once before the first start:

```bash
docker compose run --rm mumbot --host mumble-server --name RelayBot register
```

Every step, including how to read the server's certificate fingerprint: [examples/peer-with-relay/README.md](https://github.com/Mumcord/mumbot/blob/main/examples/peer-with-relay/README.md).

## History

```yaml
services:
  mumbot:
    image: ghcr.io/mumcord/mumbot:<next release>
    command: ["history"]
    restart: unless-stopped
    environment:
      SERVER_PASSWORD: ${SERVER_PASSWORD:-}
    volumes:
      - ./bot.toml:/config/bot.toml:ro
      - mumbot-data:/data          # certificate and history.sqlite3
    healthcheck:
      disable: true                # no webhook module, so nothing answers on 8080

volumes:
  mumbot-data:
```

```toml
[server]
host = "mumble.example.org"
name = "History"
channel = "Lobby"

[history]
channels = ["Lobby"]
database = "/data/history.sqlite3"
```

## Music

```yaml
services:
  mumbot:
    image: ghcr.io/mumcord/mumbot:<next release>
    command: ["music"]
    ports:
      - "127.0.0.1:8081:8081"
    volumes:
      - ./bot.toml:/config/bot.toml:ro
      - ./media:/media:ro
      - mumbot-data:/data
    healthcheck:
      test: ["CMD-SHELL", "wget -q -O - http://127.0.0.1:8081/health | grep -q '\"connected\":true'"]
```

With `[music] listen = "0.0.0.0:8081"` and `media_dir = "/media"` in `bot.toml`.

## Several modules in one container

```yaml
services:
  mumbot:
    image: ghcr.io/mumcord/mumbot:<next release>
    command: ["run"]
    environment:
      MUMBOT_MODULES: webhook,history
      SERVER_PASSWORD: ${SERVER_PASSWORD:-}
    ports:
      - "127.0.0.1:8080:8080"
    volumes:
      - ./bot.toml:/config/bot.toml:ro
      - mumbot-data:/data
```

The webhook module runs, so the image's health check works unchanged. One bot user, one connection.

## Tester in CI

See [Tester and CI](Tester-and-CI).
