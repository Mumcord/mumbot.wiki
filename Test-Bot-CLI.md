# Test bot CLI

Every `mumbot` subcommand except `webhook` drives the **scripted test bot**: it connects, runs a step (or a whole script) and exits. **Exit code 0 means the step passed**; an error or timeout prints the reason on stderr and exits with 1.

Use it only against local or throwaway test servers. Full reference: [docs/cli.md](https://github.com/Mumcord/mumbot/blob/main/docs/cli.md).

## Global options

| Option | Default | Meaning |
|---|---|---|
| `--host`, `--port` | `127.0.0.1`, `64738` | Server. |
| `--name` | `Bot` | User name. |
| `--cert` | the name | Persistent certificate name; reuse to keep the identity. |
| `--superuser` | off | Log in as SuperUser (admin steps). |
| `--timeout` | `10` | Seconds for login and each wait. |
| `--hold` | `0` | Seconds to wait before exiting (see [#14](https://github.com/Mumcord/mumbot/issues/14)). |

## Subcommands

| Group | Subcommands |
|---|---|
| Connection and user | `connect`, `rename`, `register`, `avatar`, `comment`, `join`, `listen`, `unlisten`, `mute`, `deaf` |
| Chat | `say`, `say-sample` (bold, link, image, rich, script, external-image), `pm` |
| Admin (need `--superuser`) | `moderate`, `move`, `deny-speak`, `allow-speak`, `deny-listen`, `allow-listen`, `describe` |
| Expect (checks) | `expect user`, `expect user-gone`, `expect message`, `expect denied` |
| Voice | `play`, `record`, `expect-audio`, `game-context` (see [Voice checks](Voice-Checks-and-Load-Test)) |
| Script | `script` (steps from stdin), `sleep` |

`expect user` checks: `--in`, `--muted`, `--deaf`, `--listening`, `--not-listening`, `--registered`, `--comment-contains`, `--has-avatar`, `--avatar-file`, `--cert-hash`. `expect message` checks: `--from`, `--contains`, `--private`, `--channel`.

## Examples

```bash
# Is Alice in "Raid" and unmuted? Exit code 0 = yes.
mumbot --port 44738 --name Observer expect user Alice --in Raid --muted false

# One connection, several steps, one per line.
printf '%s\n' 'join Lobby' 'say "<b>hello</b>"' 'expect message --from Alice --contains hi' \
  | mumbot --port 44738 --name Bob script
```

End a script that sends something with `sleep 1`, so the server receives it before the bot disconnects.

## How Mumcord uses it

Mumcord's end-to-end and smoke tests play a second user with this bot. It moves into channels, mutes, chats and sends voice, while the test checks what the Mumcord client shows. Failures show up as a non-zero exit code. The bot was carried over from Mumcord's own repository, so both share the same behaviour.
