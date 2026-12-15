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

## Lovelace

`ui/ui-lovelace.yaml` is the YAML-mode dashboard. It replaces the generated output from the retired `lovelace-gen.py`; copy it to `/config/hass/ui-lovelace.yaml` and copy `ui/lovelace/js/` to `/config/hass/www/lovelace/`.

Install the HACS `lovelace_gen` integration (its custom-component files are intentionally not tracked here), then add this to `/config/hass/configuration.yaml`:

```yaml
lovelace_gen:
lovelace:
  mode: yaml
```

Each included view begins with `# lovelace_gen`; do not add that marker to `ui-lovelace.yaml`. A Home Assistant restart is required after installing the integration or changing `configuration.yaml`; refresh the dashboard after updating a view.
