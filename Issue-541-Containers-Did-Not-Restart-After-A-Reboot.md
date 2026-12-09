# #541 - The containers did not start again after a reboot

**Reported** by @BeardedWookie in [#541](https://github.com/edmozley/freeitsm/issues/541), 8 December 2026. **Fixed** in 6.4.0.

## What you saw

After the server or VM running FreeITSM in Docker restarted, FreeITSM stayed down. Docker itself was running, but the `app` and `db` containers had to be started by hand (`docker compose up -d`).

## What was wrong

A container only starts again on its own if it has a **restart policy**. The default is `no`: Docker leaves it stopped after a reboot or a crash. FreeITSM's `docker-compose.yml` never set one, for either service.

## The fix

Both services now have:

```yaml
restart: unless-stopped
```

`unless-stopped` starts the container again after a reboot or a crash. The one exception is a container you stopped yourself (`docker compose stop`), which stays stopped, even across a reboot. The order is still safe: `app` has `depends_on: db: condition: service_healthy`, so after a reboot it waits until MySQL answers.

| File | Change |
|---|---|
| `docker-compose.yml` | `restart: unless-stopped` on `app` and `db`, with a comment saying why |

## How it was checked

`docker compose config` parses the file and shows `restart: unless-stopped` on both services.

## What this means for you

- **New installs:** nothing to do.
- **Existing Docker installs:** after updating, run `docker compose up -d` once. Compose sees the changed setting and recreates the containers with it. Your data is on volumes, so nothing is lost.
- **Docker must start at boot**, or there is nothing to restart the containers: on Linux `sudo systemctl enable docker`; in Docker Desktop, *Start Docker Desktop when you sign in*.
- If you keep your own copy of the compose file rather than the repository's, add the line to both services yourself, or put it in `docker-compose.override.yml`.

Related: [Installation - Docker](Installation#docker-recommended).
