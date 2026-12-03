# Getting started

## Main build or tester build?

Every release ships two variants (since 0.2.0). Both binaries are called `mumbot`; only the archive and image names differ.

| | **mumbot** (main) | **mumbot-tester** |
|---|---|---|
| Contains | The production modules `webhook`, `peer`, `history`, `music`, `plugins`. No test code. | The same plus the scripted test bot (test commands, voice checks, samples). |
| Use it for | Bots on real servers. | Testing Mumble servers and clients in CI, against throwaway servers. |
| Archive | `mumbot-<version>-<target>` | `mumbot-tester-<version>-<target>` |
| Docker image | `ghcr.io/mumcord/mumbot:<version>` | `ghcr.io/mumcord/mumbot-tester:<version>` |

Targets: `linux-x86_64` and `linux-aarch64` (static, `.tar.gz`), `windows-x86_64` (`.zip`), `macos-universal` (`.tar.gz`, Apple Silicon and Intel). Check downloads against `SHA256SUMS` from the same release; the SBOMs (`*.cdx.json`) are listed there too. Images are multi-arch (`linux/amd64`, `linux/arm64`), run as a non-root user and have a health check on `/health`. Stable releases also get `latest`; pin a version tag.

A test command such as `say` in the main build prints a pointer to the tester build and exits with code 2. `register` is in both builds.

> Release 0.1.1 was a single build with the webhook bot and the test bot. The split into main and tester builds starts with 0.2.0.

## First message with Docker (webhook)

```bash
KEY=$(openssl rand -hex 32)
cat > bot.toml <<EOF
[server]
host = "mumble.example.org"
channel = "Lobby"

[http]
listen = "0.0.0.0:8080"

[[keys]]
key = "$KEY"
label = "quickstart"
channels = ["Lobby"]
EOF
chmod 644 bot.toml

docker run -d --name mumbot -p 127.0.0.1:8080:8080 \
  -v "$PWD/bot.toml:/config/bot.toml:ro" -v mumbot-data:/data \
  ghcr.io/mumcord/mumbot:0.7.0

curl -s -H "X-API-Key: $KEY" http://127.0.0.1:8080/channels   # find the channel id
curl -s -X POST http://127.0.0.1:8080/message -H "X-API-Key: $KEY" \
  -d '{"channel": 1, "message": "**deploy** finished"}'
# {"delivered":true}
```

The image runs `webhook` by default. The `mumbot-data` volume keeps the bot's client certificate, which is its identity on the server. `chmod 644` lets the container user (uid 10001) read the mounted file.

No server at hand? [Docker and Compose](Docker-and-Compose) has a setup that starts a standard Mumble server next to the bot.

## Binary

```bash
curl -LO https://github.com/Mumcord/mumbot/releases/download/v0.6.0/mumbot-0.6.0-linux-x86_64.tar.gz
curl -LO https://github.com/Mumcord/mumbot/releases/download/v0.6.0/SHA256SUMS
sha256sum -c SHA256SUMS --ignore-missing && tar xzf mumbot-0.6.0-linux-x86_64.tar.gz
./mumbot webhook --config bot.toml
```

Each archive holds `mumbot` (`mumbot.exe` on Windows) at the top level, next to the licence, the README, the changelog and a commented `bot.example.toml`. Without `--config` the bot reads the path in `MUMBOT_CONFIG`.

## Running the other modules

```bash
mumbot peer --config bot.toml
mumbot history --config bot.toml
mumbot music --config bot.toml
mumbot plugins --config bot.toml
mumbot run --config bot.toml --modules webhook,history   # several, one bot user
```

Each module needs its own section in `bot.toml`; see [Modules](Modules) and [Configuration](Configuration).

## Tester build

For CI, use the tester build (`ghcr.io/mumcord/mumbot-tester` or the `mumbot-tester-…` archive) next to a throwaway server: [Tester and CI](Tester-and-CI).

## From source

Rust 1.97 or newer and CMake (the build compiles Opus, which the music module and the voice checks use):

```bash
git clone https://github.com/Mumcord/mumbot.git && cd mumbot
cargo build --release                     # mumbot (main build)
cargo build --release --features tester   # mumbot-tester
```

The binary lands in `target/release/mumbot`.
