# Agent rules

- Work Git-first: one bounded change, inspect the diff, validate, commit, and push before changing `home`.
- The live stack is `/home/chris/stacks/hass-stack` on `ssh home`; it is not a Git checkout. Never use `git reset`, `clean`, `stash`, or `pull` there.
- Preserve availability: do not recreate or restart `homeassistant`. For MQTT-only changes, validate the rendered Compose file and an isolated broker first, then recreate only `mqtt` with `docker compose up -d --no-deps --force-recreate mqtt`.
- Do not add secrets, databases, `.storage`, HACS/custom-component contents, or frontend runtime assets to Git.
- Before deployment, retain the prior file/commit for rollback. After deployment, verify service status, HA HTTP, and the changed behavior.
- `hass check` exits 0 but currently disables five legacy items with missing device IDs. Report that baseline; do not change it during unrelated work.
