# Roadmap

Source: [specs/roadmap.md](https://github.com/Mumcord/mumbot/blob/main/specs/roadmap.md). Everything stays client-only: nothing on the server is ever required or modified.

## Epics

| Epic | What | Status |
|---|---|---|
| 0 | Test bot: scripted CLI, `expect` checks, voice checks, load generator | Released (0.1.0); tester-only build from the next release |
| 1 | Webhook bot: messages from outside systems into a channel | Released (0.1.0) |
| 2 | Peer module: announces a mumpeer relay to Mumcord clients ([#8](https://github.com/Mumcord/mumbot/issues/8)) | On `main`, next release |
| 3 | Modular bot and two release builds ([#5](https://github.com/Mumcord/mumbot/issues/5), [#16](https://github.com/Mumcord/mumbot/issues/16)) | On `main`, next release |
| 4 | History module: records channel chat for Mumcord's history sync ([#2](https://github.com/Mumcord/mumbot/issues/2)) | On `main`, next release |
| 5 | Music module: plays MP3s as voice over an HTTP API ([#3](https://github.com/Mumcord/mumbot/issues/3)) | On `main`, next release |

Also on `main`: configurable voice bitrate ([#7](https://github.com/Mumcord/mumbot/issues/7)).

## Open ideas

- Webhook: send message cards ([#13](https://github.com/Mumcord/mumbot/issues/13)).
- Interactive bot that reads chat and answers commands.
- Text-to-speech or alert sounds.
- Multi-server bot.
- Richer delivery: whispers, whole channel trees.
- Operations: runtime key rotation, key generation command, built-in TLS, IP allowlists, systemd unit.
- **Server certificate check for the webhook module:** pin on first use and refuse a changed certificate. See [Security and privacy](Security-and-Privacy).
