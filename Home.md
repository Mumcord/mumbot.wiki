<p align="center">
  <img src="https://raw.githubusercontent.com/Mumcord/mumbot/main/docs/assets/icon/mumbot-128.png" alt="mumbot icon" width="96" height="96" />
</p>

# mumbot

**Bots that join your Mumble server like a person would: post alerts, announce a relay, keep chat history, play music, drive tests.**

mumbot is one small binary (or Docker image) with headless bots for [Mumble](https://www.mumble.info/) voice chat. It is built from **modules**: run one, or several together as one bot user on one connection. Every bot logs in with its own client certificate, exactly like a person with a Mumble client, so it works with **any unmodified, standard Mumble server**: no server plugin, no server config change, no protocol extension.

mumbot comes from the makers of [Mumcord](https://github.com/Mumcord/mumcord/wiki), a modern Mumble client. You do not need Mumcord to use it; the `peer`, `history` and `plugins` modules add features for Mumcord users.

> **Release status.** Release 0.6.1 is current: the `webhook`, `peer`, `history`, `music` and `plugins` modules, `mumbot run`, `[voice]` settings, the separate `mumbot` and `mumbot-tester` builds and a CycloneDX SBOM with every release. The next release brings history v2 (see [History](History)). What changed in each release: the [changelog](https://github.com/Mumcord/mumbot/blob/main/CHANGELOG.md).

## Modules

| Module | What it does | Build | Page |
|---|---|---|---|
| `webhook` | Monitoring, CI or a script sends one HTTP request with an API key; the bot posts it into a channel. | main + tester | [Webhook](Webhook) |
| `peer` | Connects the server to a [mumpeer](https://github.com/Mumcord/mumpeer) relay: announces it to Mumcord clients, hands out short-lived relay tokens and sets up screen-share, camera and plugin-data broadcasts on the relay. | main + tester | [Peer](Peer) |
| `history` | Records the chat of the channels you choose and hands it to Mumcord clients that were offline; next release: longer retention, pictures, search, edits and deletions, backfill after downtime, fast link. | main + tester | [History](History) |
| `music` | Plays MP3s as voice into a channel, with a queue, skip, stop and volume over an HTTP API. | main + tester | [Music](Music) |
| `plugins` | Suggests the Mumcord plugins your community uses to every Mumcord client that joins. | main + tester | [Plugins](Plugins) |
| Test bot | A scripted second participant for automated tests: chat, user state, admin steps, checks, voice. | tester only | [Tester and CI](Tester-and-CI) |

How to combine them: [Modules](Modules).

## Where to start

- [Getting started](Getting-Started): main build or tester build, Docker or binary, first message in a minute.
- [Configuration](Configuration): every key of `bot.toml`.
- [Docker and Compose](Docker-and-Compose): ready-made setups.
- [Security and privacy](Security-and-Privacy): what the bots protect and what you must take care of.
- [Troubleshooting](Troubleshooting) and [FAQ](FAQ).

The full reference docs live in the [repository](https://github.com/Mumcord/mumbot/tree/main/docs); this wiki is the friendly overview.
