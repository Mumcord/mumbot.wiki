# FAQ

**Do I need to install anything on my Mumble server?**
No. Every bot is an ordinary Mumble client with its own certificate. No plugin, no config change, no protocol extension. It works with any standard Mumble server (murmur / mumble-server); the `peer`, `history` and `plugins` modules need 1.4 or newer (plugin data).

**Do I need Mumcord?**
No. The webhook and music modules work for everyone in any client. The `peer`, `history` and `plugins` modules serve Mumcord clients; official Mumble clients simply ignore them.

**Main build or tester build?**
The main build (`mumbot`, `ghcr.io/mumcord/mumbot`) for bots on real servers. The tester build (`mumbot-tester`, `ghcr.io/mumcord/mumbot-tester`) adds the scripted test bot for CI. Both binaries are called `mumbot`. See [Getting started](Getting-Started).

**Can I run several modules at once?**
Yes: `mumbot run --modules webhook,history,music` or `[modules] enabled = [...]`. They share one connection and appear as one bot user. See [Modules](Modules).

**Which release has which module?**
Release 0.1.1 was webhook and test bot in one build. Release 0.2.0 added `peer`, `history`, `music`, `mumbot run`, `[voice]` and the separate tester build; 0.3.0 added `plugins`. Later releases extended `peer` (broadcasts, groups) and added the bot avatar and SBOMs. See the [changelog](https://github.com/Mumcord/mumbot/blob/main/CHANGELOG.md).

**Why does the peer bot refuse guests (`denied`)?**
By default the peer module hands out relay tokens only to registered users (`[peer] registered_only = true`). Certificates are free to create, so unregistered guests could otherwise pair their own sessions and use the relay as a bandwidth tunnel. Register the user on the Mumble server. Only set `registered_only = false` on a server where every guest is trusted. To allow only members of chosen server groups instead, use `allowed_groups`. See [Peer](Peer#who-gets-tokens).

**Which Rust version do I need to build mumbot?**
Rust 1.97 or newer (since 0.6.0; before it was 1.90) and CMake. The release binaries and Docker images are not affected.

**Is there a software bill of materials?**
Yes. Every release carries a CycloneDX 1.5 JSON file per variant and platform (`<variant>-<version>-<platform>.cdx.json`, also listed in `SHA256SUMS`) with the Rust crates and bundled C libraries (Opus, SQLite) in that binary. Since 0.6.0.

**Can I give the bot an avatar?**
Yes, with `server.avatar` (an `https` image URL or base64 PNG/JPEG). See [Configuration](Configuration).

**Does the history bot record private messages or voice?**
Never. Only channel messages of the channels you list, kept 7 days and at most 5000 per channel by default. Its comment tells everyone. Chat of locked channels goes only to people inside them, not to listeners. See [History](History).

**Can the history bot keep messages longer than 7 days?**
Up to 0.6.1: no. From the next release (in `main` now): yes, up to forever (`retention_days = 0`, `max_messages_per_channel = 0`). Mumcord 0.11.0 and newer page back through everything the bot keeps; older Mumcord versions still get the last 7 days. `read_back_days` limits how far back people may read, `max_database_mb` caps the disk use. See [History](History#how-long-it-is-kept-next-release).

**Does the history bot need an open port?**
No. Over plugin data it needs nothing; for the fast link of Mumcord 0.11 (next release) the default is a mumpeer relay, with only outgoing connections. Only `link = "direct"` needs an open UDP port range. See [History](History#fast-link-relay-and-direct-next-release).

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
