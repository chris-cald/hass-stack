# Home Assistant stack

Reviewed source for the Docker Compose stack running on `ssh home` at `/home/chris/stacks/hass-stack`.

| Service | Image | Runtime behavior |
| --- | --- | --- |
| Home Assistant | `ghcr.io/home-assistant/home-assistant:stable` | Host networking; `/config/hass` mounted at `/config`; do not restart or recreate without explicit maintenance approval. |
| MQTT | `eclipse-mosquitto:2.0.23` | TCP 1883; `mosquitto/mosquitto.conf` intentionally preserves the existing unauthenticated LAN broker. |

## Local voice (Wall Assist)

Keep a dedicated HA admin long-lived token in `~/.config/ha-speech-token` on `home` (mode 0600). Speech-to-Phrase needs admin-only exposed-entity and sentence APIs. Never log the token or enable speech debug logging. Recreate just `speech-to-phrase` after token rotation. Models download on first use; commands and speech run locally afterward.

```sh
docker compose config --quiet
docker compose up -d --no-deps speech-to-phrase piper
docker compose ps speech-to-phrase piper
```

In HA add Wyoming twice at `127.0.0.1`: port `10300` for Speech-to-Phrase, `10200` for Piper. Set Wall Assist to English, Home Assistant conversation, Speech-to-Phrase and Piper `en_US-lessac-medium`. Mark preferred. After changing exposed names, run `docker compose restart speech-to-phrase` to retrain. Roll back by restoring the previous preferred assistant, removing these Wyoming entries and stopping only the two voice services before restoring Compose.

On Android Companion 2026.2.3+ open **Settings → Companion app → Assist for Android**. Set Home Assistant as the default digital assistant, allow microphone access, and enable experimental **Wake word detection → Hey Nabu**. Detection runs on the tablet, not in the dashboard or on a server. Review exposed entities before enabling hands-free use, including while locked.

## Safe MQTT deployment

```sh
# From the live stack directory after the reviewed files are copied there.
docker compose config --quiet
docker compose up -d --no-deps --force-recreate mqtt
docker compose ps mqtt
```

Before the recreate, start the candidate broker without host ports and confirm it stays running. Afterward, verify an MQTT publish/subscribe and Home Assistant HTTP at `http://127.0.0.1:8123/`. Roll back with the previous reviewed commit or the saved compose file if behavior differs.

Do not use a broad `docker compose up -d` for this stack.

## Dashboards

Dashboards use Home Assistant's supported storage mode and are managed in the UI. Do not add dashboard `.storage` files or custom-card runtime assets to Git.
