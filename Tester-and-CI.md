# Tester and CI

The **tester build** is the main build plus the scripted test bot: a second participant for automated tests of Mumble servers and clients. Each command connects, runs one step (or a whole script) and exits. **Exit code 0 means the step passed**; a failure or timeout prints the reason and exits with 1.

| Get it | |
|---|---|
| Docker | `ghcr.io/mumcord/mumbot-tester:<version>` |
| Archive | `mumbot-tester-<version>-<target>` (the binary inside is still `mumbot`) |
| From source | `cargo build --release --features tester` |

> The tester build exists since release 0.2.0. In release 0.1.1 the test bot was part of the single `mumbot` build. Every command, flag and output stays the same; CI setups only change the archive or image name.

The main build answers a test command with a pointer to the tester build and exit code 2.

**Only point the test bot at local or throwaway servers**, never at public or third-party ones.

## What it can do

- Connection and user state: `connect`, `rename`, `register`, `avatar`, `comment`, `join`, `listen`, `mute`, `deaf`, …
- Chat: `say`, `say-sample`, `pm`.
- Admin steps (with `--superuser`): `moderate`, `move`, `deny-speak`, `allow-speak`, `deny-listen`, `allow-listen`, `describe`.
- Checks: `expect user`, `expect user-gone`, `expect message`, `expect denied`.
- Voice: `play`, `record`, `expect-audio`, `game-context`.
- `script`: several steps from stdin on one connection.
- History tests (next release): `msg-edit`, `history-change`, `history-forge`.

Details: [Test bot CLI](Test-Bot-CLI), [Voice checks and load test](Voice-Checks-and-Load-Test), full reference [docs/cli.md](https://github.com/Mumcord/mumbot/blob/main/docs/cli.md).

## A CI run with Docker Compose

[`examples/ci-test-bot/`](https://github.com/Mumcord/mumbot/tree/main/examples/ci-test-bot) starts a throwaway Mumble server and runs the tester image per step:

```bash
cd examples/ci-test-bot
printf 'SUPERUSER_PASSWORD=%s\n' "$(openssl rand -hex 16)" > .env
docker compose up -d --wait mumble-server

# Is the client under test in Root and unmuted? Exit code 0 = yes.
docker compose run --rm -T bot --name Observer --timeout 20 expect user MyClient --in Root --muted false

# Several steps on one connection, one per line.
printf '%s\n' 'say "<b>hello</b>"' 'expect message --from MyClient --contains hi' 'sleep 1' \
  | docker compose run --rm -T bot --name Bob script

docker compose --profile bot down -v
```

Ready to copy: [`smoke-test.sh`](https://github.com/Mumcord/mumbot/blob/main/examples/ci-test-bot/smoke-test.sh) and a [GitHub Actions workflow](https://github.com/Mumcord/mumbot/blob/main/examples/ci-test-bot/github-actions.yml).

## Good practice

- Generate the SuperUser password per run (`openssl rand -hex 16`) and remove the server with its volumes afterwards (`down -v`).
- End a script that sends something with `sleep 1`, or use `--hold`, so the server gets everything before the bot disconnects.
- Start `expect-audio` before the sender plays; only audio after the command counts.
- Voice from `play` uses the `[voice]` settings: `--bitrate`, `--frame-ms` or `MUMBOT_VOICE_BITRATE` (default 96000 bit/s, capped by the server's bandwidth limit).

## How Mumcord uses it

Mumcord's end-to-end and smoke tests play a second user with this bot and download a pinned release, checked against `SHA256SUMS`. Since release 0.2.0 it downloads the `mumbot-tester-…` archive.
