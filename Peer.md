# Peer module

> Ships with the next release (on `main` today).

The peer module connects a Mumble server to a [mumpeer](https://github.com/Mumcord/mumpeer) relay. Two Mumcord clients that cannot reach each other directly (strict NAT, blocked UDP) can then meet on the relay, and users can hide their IP address from the other person. The bot only tells Mumcord clients where the relay is and fetches short-lived tokens for them. It never relays voice itself, and the Mumble server stays unmodified. Official Mumble clients ignore it.

Full reference: [docs/peer.md](https://github.com/Mumcord/mumbot/blob/main/docs/peer.md).

## Run it

```bash
mumbot peer --config bot.toml
mumbot run --config bot.toml --modules peer,webhook   # with other modules, one bot user
```

```toml
[server]
host = "mumble.example.org"
name = "RelayBot"
server_cert_sha256 = "<SHA-256 of the Mumble server certificate>"

[peer]
api_url = "http://127.0.0.1:7480"
api_secret_file = "/run/secrets/mumbot_peer_api_secret"
# api_fp = "<SHA-256 of the relay API certificate>"   # required for https
```

## Before you start

- **Register the bot** on the Mumble server. Mumcord clients only trust a relay announced by a registered user. `register` is in both builds; use the bot's name and certificate name from `bot.toml`:

  ```bash
  mumbot --host mumble.example.org --name RelayBot --cert RelayBot register
  ```

- **Pin the server certificate.** The module refuses to start without `server.server_cert_sha256` and refuses any server with another certificate. On the server host: `openssl x509 -in <server cert> -noout -fingerprint -sha256`.
- **The relay's API secret**, at least 32 characters (`openssl rand -hex 32`), in a file only the bot can read (`chmod 600`) or in `MUMBOT_PEER_API_SECRET`. Never in `bot.toml` or Git.
- The server must be Mumble 1.4 or newer (plugin data).

## How it works

- Mumcord clients greet every user with a hello over plugin data. When the hello says the client supports peer connections, the bot answers that client with the relay's address, ports and certificate fingerprint (data id `mumcord.peer`).
- The bot checks the relay's status every 30 seconds. When the relay restarts, changes its address or certificate, goes down (two failed checks) or comes back, every Mumcord client gets the new announcement.
- A client that wants a relayed connection to one other person asks the bot; the bot asks the relay for a token for both certificates and sends it to both. Errors: `denied`, `peer-gone`, `peer-not-mumcord`, `rate-limited` (more than 6 requests a minute), `relay-down`, `relay-full`.
- When a client leaves, the bot tells the relay to drop its certificate.

## Relay API

The bot calls `GET /v1/status`, `POST /v1/pairs` and `DELETE /v1/peers/{cert hash}` on the relay with `Authorization: Bearer <secret>`, each with a 5-second timeout. Over `https`, the relay's self-signed certificate is pinned with `api_fp` (TLS 1.3). Plain `http` is meant for a relay on the same host or container network; any other host over plain HTTP logs a warning.

## Logs

The log shows when the bot connected, when the relay became reachable, changed or went down, and failed API calls. No user names, sessions, certificate hashes, tokens or the secret.

Setup with server, relay and bot: [Docker and Compose](Docker-and-Compose#peer-with-relay).
