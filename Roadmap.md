# Roadmap

Source: [specs/roadmap.md](https://github.com/Mumcord/mumbot/blob/main/specs/roadmap.md). Everything stays client-only: nothing on the server is ever required or modified.

## Epics

| Epic | What | Status |
|---|---|---|
| 0 | Test bot: scripted CLI, `expect` checks, voice checks, load generator | Released (0.1.0); tester-only build since 0.2.0 |
| 1 | Webhook bot: messages from outside systems into a channel | Released (0.1.0) |
| 2 | Peer module: announces a mumpeer relay to Mumcord clients ([#8](https://github.com/Mumcord/mumbot/issues/8)) | Released (0.2.0) |
| 3 | Modular bot and two release builds ([#5](https://github.com/Mumcord/mumbot/issues/5), [#16](https://github.com/Mumcord/mumbot/issues/16)) | Released (0.2.0) |
| 4 | History module: records channel chat for Mumcord's history sync ([#2](https://github.com/Mumcord/mumbot/issues/2)) | Released (0.2.0) |
| 5 | Music module: plays MP3s as voice over an HTTP API ([#3](https://github.com/Mumcord/mumbot/issues/3)) | Released (0.2.0) |
| 6 | Plugins module: suggests the Mumcord plugins a community uses ([#20](https://github.com/Mumcord/mumbot/issues/20)) | Released (0.3.0) |
| 7 | Peer module, access and broadcasts: `allowed_groups` ([#31](https://github.com/Mumcord/mumbot/issues/31)), screen-share, plugin-data and camera broadcasts, named refusal reasons ([#57](https://github.com/Mumcord/mumbot/issues/57)) | Released (0.5.0, 0.5.3) |
| 4 (follow-up) | History backfill: after downtime the history module asks Mumcord clients for the messages it missed ([#90](https://github.com/Mumcord/mumbot/issues/90)) | Built, in `main` (next release) |
| 4 (follow-up) | History v2 holder: retention up to unlimited with `read_back_days`, a fast link over a relay or direct ports, pictures, search, edits and deletions ([#89](https://github.com/Mumcord/mumbot/issues/89), [#91](https://github.com/Mumcord/mumbot/issues/91)) | Built, in `main` (next release) |
| 8 | Release SBOMs ([#75](https://github.com/Mumcord/mumbot/issues/75)) and FreeBSD builds ([#64](https://github.com/Mumcord/mumbot/issues/64)) | Released (0.6.0) |

Also released: configurable voice bitrate ([#7](https://github.com/Mumcord/mumbot/issues/7), 0.2.0), the bot avatar (`server.avatar`, 0.5.0), the bot hello that shows the bot as a bot in Mumcord (0.4.0) and the move to the `mumble-client-protocol` crate and the published Mumcord 0.9 crates (0.6.0). Current release: 0.6.1; history backfill and history v2 are in `main` for the next release; see the [changelog](https://github.com/Mumcord/mumbot/blob/main/CHANGELOG.md).

## Open ideas

- Interactive bot that reads chat and answers commands.
- Text-to-speech or alert sounds.
- Multi-server bot.
- Richer delivery: whispers, whole channel trees.
- Operations: runtime key rotation, key generation command, built-in TLS, IP allowlists, systemd unit.
- **Server certificate check for the webhook module:** pin on first use and refuse a changed certificate. See [Security and privacy](Security-and-Privacy).
