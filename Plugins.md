# Plugins module

> Available since release 0.3.0.

Mumcord clients can run plugins (dice rollers, polls and more). A server community usually settles on a few of them, and newcomers should not have to ask which. The plugins module tells them: it sits on the server as an ordinary Mumble client and announces up to 8 plugins to every Mumcord client that joins. Mumcord shows them as a suggestion (Install, Details, Not now, Don't ask again for this server). The bot installs nothing, downloads nothing and never learns what users do with the suggestion. Nothing on the server is changed.

Full reference: [docs/plugins.md](https://github.com/Mumcord/mumbot/blob/main/docs/plugins.md).

## Run it

```toml
[server]
host = "mumble.example.org"
name = "Plugins"
server_cert_sha256 = "<SHA-256 of the Mumble server certificate>"   # required

[[plugins.announce]]
id = "dice"
min = "1.0.0"
source = "official"
for = "board game nights"

[[plugins.announce]]
id = "guild-calendar"
min = "0.9.0"
source = "https://plugins.nightowls.example/v1/index.json"
key = "<the repository's minisign public key>"
for = "raid sign-ups"
```

```bash
mumbot plugins --config bot.toml
mumbot run --config bot.toml --modules plugins,history   # with other modules, one bot user
```

- **Register the bot** on the Mumble server: Mumcord only accepts suggestions from a registered user and the module refuses to start for an unregistered bot.
- **Pin the server certificate** with `server.server_cert_sha256`; the module refuses to start without it.
- The server must be Mumble 1.4 or newer (plugin data).

## What is announced

Each `[[plugins.announce]]` entry is one suggestion: `id` (the plugin's id), `min` (lowest version, `MAJOR.MINOR.PATCH`), `source` (`official` or the `https://` address of a third-party repository's `index.json`), `key` (that repository's minisign public key; required for a third-party source, not allowed for `official`) and `for` (what it is used for, 1 to 40 characters). Every suggestion is "recommended"; there are no required plugins. The list is checked at start, and an invalid one stops the bot with a message that names the entry. See [Configuration](Configuration#plugins-the-plugins-module).

## How clients get it

- A Mumcord client whose hello lists `server-plugins` gets the list as plugin data, to that client only, at most once a minute. Official Mumble clients and older Mumcord versions get nothing.
- **Changing the list:** edit the config and restart the bot. The announcement counter grows when the list differs from the last one (kept in `plugins-seq.json` in the data folder), and Mumcord shows a suggestion the user put off with "Not now" again.

## Privacy

The bot logs only counts and errors: no user names, certificate hashes or message contents, and it keeps nothing about clients beyond the current connection.
