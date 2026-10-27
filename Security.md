# Security

Full notes: [docs/security.md](https://github.com/Mumcord/mumbot/blob/main/docs/security.md).

| Area | State |
|---|---|
| Connection to the Mumble server | Always TLS, with the bot's own client certificate. |
| Server certificate check | **Not done yet:** the bot accepts any server certificate. |
| HTTP API | Plain HTTP, loopback by default; API keys in a header, compared in constant time. |
| Secrets in files | `bot.toml`, `.env` and certificates are git-ignored. |
| Logs | Request metadata only: no keys, passwords or message texts. |
| Docker | Non-root (uid 10001); examples add read-only filesystem and no capabilities. |

## API keys

- Long random keys (`openssl rand -hex 32`), one per outside system, each with only the channels it needs.
- Keep `bot.toml` private; never commit it. On the calling side use CI secrets.
- Rate limit (default 20 per minute per key) and size limits (20 KB body, 5000 characters) cap the damage of a leaked key.

## HTTP listener

- Plain HTTP: anyone who can watch the traffic sees the key.
- Binds to `127.0.0.1:8080` by default; any other address logs a warning.
- To reach it from other machines, put a TLS reverse proxy (Caddy, nginx, Traefik) in front.

## Client certificate

- The bot's certificate is its identity: registrations and permissions are tied to it.
- Keep the data folder on a persistent volume, back it up like a password, never share it. It is never logged.

## Server certificate is not checked yet

The bot core comes from Mumcord's test bot, which only talked to self-signed local servers. So the bot accepts any server certificate, without pinning or warning. Someone who can intercept the network path could impersonate the server.

Until pinning exists, run the bot on the same host or private network as the server, or over a VPN. Pinning on first use is planned (see [Roadmap](Roadmap)).

## Message content

Text from callers is escaped; callers cannot inject HTML, scripts or remote images.

## Test bot

Only for local or throwaway test servers. `--superuser` is for local test servers only.
