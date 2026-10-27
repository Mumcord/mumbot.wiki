# Installation

Current release: **0.1.0**. See the [releases page](https://github.com/Mumcord/mumbot/releases).

## Binary

| Platform | Archive |
|---|---|
| Linux x86_64 (static) | `mumbot-<version>-linux-x86_64.tar.gz` |
| Linux arm64 (static) | `mumbot-<version>-linux-aarch64.tar.gz` |
| Windows x86_64 | `mumbot-<version>-windows-x86_64.zip` |
| macOS (Apple Silicon and Intel) | `mumbot-<version>-macos-universal.tar.gz` |

Check the download against `SHA256SUMS` from the same release:

    curl -LO https://github.com/Mumcord/mumbot/releases/download/v0.1.0/mumbot-0.1.0-linux-x86_64.tar.gz
    curl -LO https://github.com/Mumcord/mumbot/releases/download/v0.1.0/SHA256SUMS
    sha256sum -c SHA256SUMS --ignore-missing && tar xzf mumbot-0.1.0-linux-x86_64.tar.gz
    ./mumbot --version

Each archive holds `mumbot` (`mumbot.exe` on Windows) next to the licence, README, changelog and `bot.example.toml`.

## Docker

    docker pull ghcr.io/mumcord/mumbot:0.1.0

- Multi-arch (`linux/amd64`, `linux/arm64`), non-root (uid 10001), health check on `/health`.
- Config at `/config/bot.toml`, the bot's certificate in the `/data` volume.
- Pin a version tag rather than `latest`.
- Ready-made setups: [Examples](Examples).

## From source

    git clone https://github.com/Mumcord/mumbot && cd mumbot
    cargo build --release          # Rust 1.90+, CMake (builds Opus)
    target/release/mumbot --help

## Next

[Configuration](Configuration), then [Webhook](Webhook) or the [Test bot CLI](Test-Bot-CLI).
