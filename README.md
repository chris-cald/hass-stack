# Home Assistant stack

Reviewed source for the Docker Compose stack running on `ssh home` at `/home/chris/stacks/hass-stack`.

| Service | Image | Runtime behavior |
| --- | --- | --- |
| Home Assistant | `ghcr.io/home-assistant/home-assistant:stable` | Host networking; `/config/hass` mounted at `/config`; do not restart or recreate without explicit maintenance approval. |
| MQTT | `eclipse-mosquitto:2.0.23` | TCP 1883; `mosquitto/mosquitto.conf` intentionally preserves the existing unauthenticated LAN broker. |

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
