# Security and privacy

What mumbot protects, what it does not (yet), and what you have to take care of. Full notes: [docs/security.md](https://github.com/Mumcord/mumbot/blob/main/docs/security.md).

## All modules

- **TLS always** to the Mumble server, with the bot's own client certificate. There is no plaintext mode.
- **The client certificate is the bot's identity.** Registrations and permissions are tied to it. Keep the data folder (`/data` in Docker) on a persistent volume, back it up like a password, never share or commit it.
- **Logs** hold request metadata only: no API keys, no passwords, no message texts, no certificates.
- **Docker**: non-root user (uid 10001); the examples add a read-only root filesystem, no capabilities and `no-new-privileges`.
- **Secrets** (`SERVER_PASSWORD`, `MUMBOT_PEER_API_SECRET`, API keys) belong in the environment, a git-ignored `.env` or a private `bot.toml`, never in Git.

## Server certificate checking

| Module | Checks the server certificate? |
|---|---|
| `peer` | Always: `server.server_cert_sha256` is required; any other certificate is refused. |
| `plugins` | Always: `server.server_cert_sha256` is required. |
| `history` | When `server_cert_sha256` is set. Set it: the bot hands out recorded chat. |
| `music` | When `server_cert_sha256` is set. |
| `webhook` (alone) | No. Run it on the same host or a trusted network as the server, or over a VPN. Pinning is planned. |
| Test bot | No. Only for local or throwaway servers. |

## Webhook

- Plain HTTP on `127.0.0.1:8080` by default. To reach it from other machines, put a TLS reverse proxy in front and keep the bot's port on loopback.
- One long random key per caller (`openssl rand -hex 32`), limited to its channels, rate-limited (20 per minute by default), compared in constant time. Keys are read at startup; rotate by adding the new key, restarting, switching the caller, removing the old key.
- Caller text is escaped: only a small Markdown subset and `http`/`https` links get through, never HTML.

## Peer

- Requires a pinned server certificate and refuses any other server.
- The relay's API secret (32+ characters) lives in a private file or `MUMBOT_PEER_API_SECRET`, never in `bot.toml`.
- Over `https` the relay API's certificate is pinned with `api_fp`; see below for plain `http`.
- Only registered users get relay tokens by default, as requester and as peer (`registered_only = true`). Setting it to `false` lets guests in and risks the relay becoming a bandwidth tunnel; the bot warns at start.
- Token requests are also limited per certificate (`cert_requests_per_minute`, `max_pairs_per_cert`), so reconnecting with the same certificate does not reset the budget.
- Plain `http` to a relay on another host stops the bot unless `allow_insecure_http = true`; an API secret with control characters or a secret file others can read is refused.
- The relay drops a certificate only when its last session leaves.
- `allowed_groups` limits tokens to the members of chosen server groups; the bot never falls back to allowing everyone, and refuses to start when it cannot read the groups.
- Broadcasts (screen share, camera, plugin data) check that sender and viewer are allowed, in the same channel and have a certificate; per-session rate limits and per-channel caps apply. The relay sees only certificate hashes, and the media is end-to-end encrypted.
- The module refuses to start when its bot user is not registered.
- Hands out short-lived relay tokens only; it never sees or relays voice.

## History: privacy defaults

- Records **only the channels you list**, never private messages, never voice.
- Keeps messages **7 days** (`retention_days`) and **the newest 5000 per channel** (`max_messages_per_channel`) by default. Up to 0.6.1 at most 7 days; from the next release both can be raised up to unlimited (`0`), with `read_back_days` for how far back people may read and `max_database_mb` as a size cap.
- The SQLite file is readable only by the bot's user; logs hold counts and errors, no texts, names or certificate hashes.
- Its comment tells everyone what it records, for how long, and that private messages and voice are not recorded. This cannot be turned off.
- Only people who currently receive a channel can load its history, and only from before they joined. For locked channels (a password or an ACL that restricts entering) only people inside the channel get it, not people who merely listen; with channel passwords in the config the bot also asks for a password proof first (since 0.5.0).
- Next release: search covers only what the person may read, and queries are never logged. Only the author's own certificate can edit or delete a message; a deletion passed on by someone else only hides the message until the author confirms it or `unconfirmed_deletion_days` pass.
- Next release: after downtime the bot asks Mumcord users for missed messages and stores who supplied them. These are second-hand and unsigned; `backfill = false` turns it off.
- Next release: the fast link is end-to-end encrypted and pinned to the certificates the server reports. In direct mode the bot binds a port only after an accepted offer, announces only the configured addresses, never asks a router for a port mapping, and only the asking person can connect.
- Tell the people on your server that a bot records the channel chat. To delete everything, stop the bot and delete the database file with its `-wal` and `-shm` files.

## Plugins

- Requires a pinned server certificate and a registered bot user.
- Only announces the configured list (up to 8 plugins); installs and downloads nothing and never learns what users do with the suggestion.
- At most once a minute per client. Logs hold counts and errors only.

## Releases

- Every release carries `SHA256SUMS` and a CycloneDX SBOM per variant and platform (since 0.6.0).

## Music

- Plain HTTP on `127.0.0.1:8081` by default, with its own API keys: a webhook key cannot play audio.
- Files only from `media_dir` (no absolute paths, `..` or symlinks leading out); mount it read-only.
- URLs are off by default, then only from listed hosts, never to private addresses unless `allow_private = true`, without redirects, with size, length and time limits.
- Logs show the key label, endpoint, status and a URL's host only.

## Test bot (tester build)

Only for local or throwaway test servers. Generate the SuperUser password per CI run and remove the server with its volumes afterwards. `superuser = true` and `--superuser` are never for production.
