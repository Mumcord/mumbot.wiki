# Examples

Ready-made Docker Compose setups in [`examples/`](https://github.com/Mumcord/mumbot/tree/main/examples).

| Example | Use it to |
|---|---|
| [`webhook/`](https://github.com/Mumcord/mumbot/tree/main/examples/webhook) | Run the webhook bot against the Mumble server you already have. |
| [`webhook-with-server/`](https://github.com/Mumcord/mumbot/tree/main/examples/webhook-with-server) | Try everything on one machine: bot plus a standard Mumble server. |
| [`ci-test-bot/`](https://github.com/Mumcord/mumbot/tree/main/examples/ci-test-bot) | Test a Mumble client in CI against a throwaway server. |
| [`bot.example.toml`](https://github.com/Mumcord/mumbot/blob/main/examples/bot.example.toml) | Config for the webhook bot as a plain binary. |
| [`loadtest.rs`](https://github.com/Mumcord/mumbot/blob/main/examples/loadtest.rs) | Load generator, see [Voice checks and load test](Voice-Checks-and-Load-Test). |

## Try it on one machine

    cd examples/webhook-with-server
    cp bot.example.toml bot.toml      # then set your own key
    docker compose up

Then post a message as shown in [Webhook](Webhook).

## Hardening in the examples

- The HTTP port is published to `127.0.0.1` only.
- Read-only root filesystem, no capabilities, `no-new-privileges`.
- The bot certificate lives on a volume.
- The CI example generates the SuperUser password per run and removes the server and its volumes afterwards.

Coming with their modules: music ([#3](https://github.com/Mumcord/mumbot/issues/3)), history ([#2](https://github.com/Mumcord/mumbot/issues/2)), multi-module ([#5](https://github.com/Mumcord/mumbot/issues/5)).
