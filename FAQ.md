# FAQ

**Do I need to install anything on my Mumble server?**
No. Every bot is an ordinary Mumble client with its own certificate. No plugin, no config change, no protocol extension. It works with any standard Mumble server (murmur / mumble-server); the `peer` and `history` modules need 1.4 or newer.

**Do I need Mumcord?**
No. The webhook and music modules work for everyone in any client. The `peer` and `history` modules serve Mumcord clients; official Mumble clients simply ignore them.

**Main build or tester build?**
The main build (`mumbot`, `ghcr.io/mumcord/mumbot`) for bots on real servers. The tester build (`mumbot-tester`, `ghcr.io/mumcord/mumbot-tester`) adds the scripted test bot for CI. Both binaries are called `mumbot`. See [Getting started](Getting-Started).

**Can I run several modules at once?**
Yes, since 0.2.0: `mumbot run --modules webhook,history,music` or `[modules] enabled = [...]`. They share one connection and appear as one bot user. See [Modules](Modules).

**Which release has which module?**
Release 0.1.1 was webhook and test bot in one build. Release 0.2.0 added `peer`, `history`, `music`, `mumbot run`, `[voice]` and the separate tester build. See the [changelog](https://github.com/Mumcord/mumbot/blob/main/CHANGELOG.md).

**Why does the peer bot refuse guests (`denied`)?**
Since 0.2.1 the peer module hands out relay tokens only to registered users (`[peer] registered_only = true`). Certificates are free to create, so unregistered guests could otherwise pair their own sessions and use the relay as a bandwidth tunnel. Register the user on the Mumble server. Only set `registered_only = false` on a server where every guest is trusted. Group-based access is planned: [mumbot#31](https://github.com/Mumcord/mumbot/issues/31). See [Peer](Peer#who-gets-tokens).

**Does the history bot record private messages or voice?**
Never. Only channel messages of the channels you list, kept at most 7 days and at most 5000 per channel by default. Its comment tells everyone. See [History](History).

**Can the history bot keep messages longer than 7 days?**
No. Mumcord's history sync never asks for older messages, so a longer retention is not offered.

**Can the music bot play YouTube, Spotify or radio streams?**
No. Direct MP3 files only: from the media folder, an upload, or a URL from a host you allow.

**Why does the music sound worse than configured?**
The server's bandwidth limit wins. The bot lowers the bitrate to fit and logs a warning. Murmur's default limit is 72000 bit/s including headers.

**Can a webhook key play music?**
No. Music uses its own `[[music.keys]]` and its own listener.

**Does the peer bot relay voice?**
No. It only tells Mumcord clients where the [mumpeer](https://github.com/Mumcord/mumpeer) relay is and fetches short-lived tokens. The relay carries the voice, and only for Mumcord clients that ask for it.

**Can I reach the HTTP APIs from other machines?**
They speak plain HTTP on loopback by default. Put a TLS reverse proxy in front and keep the bot's ports on loopback.

**What happens if I lose the data folder?**
The bot gets a new certificate and the server sees a new, unknown user: registrations and permissions are gone. Keep `/data` on a volume and back it up. The history database lives there too.

**Can I test against a public server?**
Never point the test bot at public or third-party servers. Use a local or throwaway server, like [`examples/ci-test-bot/`](https://github.com/Mumcord/mumbot/tree/main/examples/ci-test-bot).
