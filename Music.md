# Music module

> Ships with the next release (on `main` today).

The music module plays MP3 files as normal Mumble voice into a channel, so everyone there hears them, in any client. Scripts, CI jobs or people control it over an HTTP API with an API key: play, queue, skip, stop, volume. Nothing is installed on the server.

Full reference: [docs/music.md](https://github.com/Mumcord/mumbot/blob/main/docs/music.md).

## Run it

```bash
mumbot music --config bot.toml
mumbot run --config bot.toml --modules music,webhook   # with others, one bot user
```

```toml
[server]
host = "mumble.example.org"
name = "Music"
channel = "Lobby"            # joined at login; the bot returns here when the queue is empty

[music]
listen = "127.0.0.1:8081"    # its own listener, loopback by default
channel = "Lobby"            # where a track plays when the request names no channel
media_dir = "/srv/music"     # what {"file": …} may play
bitrate = 96000              # overrides [voice]

[[music.keys]]
key = "REPLACE-WITH-A-LONG-RANDOM-KEY"   # openssl rand -hex 32
label = "jukebox"
channels = ["Lobby", 7]
```

The module refuses to start without a key, or with neither a `media_dir` nor URLs switched on. Music keys are separate from the webhook's `[[keys]]`.

## Sources

- **A file** from `media_dir`: `{"file": "jingle.mp3"}`. Nothing outside the folder, also not through symlinks.
- **An upload**: the MP3 as the request body with `Content-Type: audio/mpeg`, options as query parameters.
- **A URL**: `{"url": "https://…"}`, only when `[music.urls] enabled = true` and the host is in `allow_hosts`. Private addresses are refused, redirects are not followed. Direct MP3 files only; streaming services do not work.

## Endpoints

| Endpoint | Key | Body | Answer |
|---|---|---|---|
| `POST /play` | yes | JSON `file` or `url`, optional `channel` (id), `interrupt`; or an `audio/mpeg` upload with `?channel=&interrupt=` | `queued`, `id`, `position`, `title` |
| `GET /queue` | yes | – | `now_playing`, `queue`, `volume` |
| `GET /now-playing` | yes | – | `now_playing` |
| `POST /skip` | yes | – | `skipped` |
| `POST /stop` | yes | – | `stopped`, `dropped` |
| `POST /volume` | yes | `{"volume": 0–100}` | `volume` |
| `GET /health` | no | – | `connected`, `uptime_seconds`, `server` |

```bash
curl -s -X POST http://127.0.0.1:8081/play -H "X-API-Key: $KEY" -d '{"file": "jingle.mp3"}'
# {"queued":true,"id":1,"position":0,"title":"Artist – Jingle"}

curl -s -X POST "http://127.0.0.1:8081/play?channel=7" -H "X-API-Key: $KEY" \
  -H "Content-Type: audio/mpeg" --data-binary @song.mp3

curl -s -X POST http://127.0.0.1:8081/volume -H "X-API-Key: $KEY" -d '{"volume": 40}'
```

The bot moves into the track's channel, shows `Now playing: <title>` as its comment, plays the queue and, when it is empty, goes back to `server.channel` (`return_home = false` turns that off). One player per bot: any music key can skip, stop or change the volume; a key can only play into its own channels. Error codes: [docs/music.md](https://github.com/Mumcord/mumbot/blob/main/docs/music.md#endpoints).

## Limits

| Setting | Default |
|---|---|
| `max_track_mb` | 20 |
| `max_track_secs` | 900 |
| `max_queue` | 10 |
| `rate_limit_per_minute` | 30 per key |
| `[music.urls] timeout_secs` | 20 |

## Sound and permissions

- MP3 only; mixed to mono, resampled to 48 kHz and encoded as Opus like a Mumble client. Volume is linear, without loudness normalisation.
- Bitrate: see [Configuration](Configuration#voice-voice-bitrate). The server's bandwidth limit lowers it, with a warning.
- The bot needs "Enter" and "Speak" in the channels it plays into.

Docker setup: [Docker and Compose](Docker-and-Compose#music).
