---
title: Persistent Storage
tags:
- apprise
- api
- notification
- docker
- kubernetes
---

The [Apprise](https://appriseit.com/) API server keeps saved configurations, per-key credentials, reminders, and cached service state (such as Matrix E2EE session keys) under the container's writable directories. Mounting these directories as volumes is what makes them survive container restarts and redeployments.
<!--more-->

## Writable directories

The Apprise API container treats most of its filesystem as ephemeral. Everything that needs to persist lives under one of these paths:

| Path      | Purpose                                                              | Persistent by default? |
|-----------|----------------------------------------------------------------------|------------------------|
| `/config` | Saved configurations (created via the API/UI) and the internal store  | No - must be mounted   |
| `/attach` | Uploaded file attachments                                             | No - mount or ephemeral |
| `/plugin` | Custom Apprise plugins                                               | No - only if used      |
| `/tmp`    | Temporary files, nginx/gunicorn/supervisord pids and sockets         | No - suitable for `tmpfs` |

Logs (nginx, gunicorn, supervisord) all go to stdout/stderr - no files are written under `/var/log`, so use `docker logs`, `kubectl logs`, or your log collector.

A single `/config` volume is normally sufficient: the internal persistent store lives under `/config/store`, below the configurations themselves.

## Stateful storage modes

`APPRISE_STATEFUL_MODE` controls how saved configuration `{KEY}`s are stored on disk:

| Mode       | Behaviour                                                                    |
|------------|------------------------------------------------------------------------------|
| `simple`   | Saves each config as a human-readable file at `/config/{KEY}.yaml`. Recommended for most users - and the only mode that lets each file be a declarative notification configuration. |
| `hash`     | (Default) Saves configs as indexed hashes. Efficient for high-volume deployments, but configs are no longer readable files. |
| `disabled` | Disables persistent storage entirely - stateless `/notify/` only.            |

In `simple` mode the key maps straight to a file, which makes it easy to drop declarative YAML configurations into the volume (see [Kubernetes deployment](./kubernetes)) instead of creating them through the API.

## Docker

Mount the persistent directories with `-v`:

```shell
docker run --name apprise \
  -p 8000:8000 \
  -v ./config:/config \
  -v ./attach:/attach \
  -e APPRISE_STATEFUL_MODE=simple \
  -e APPRISE_WORKER_COUNT=1 \
  -d caronc/apprise:latest
```

A Compose file with read-only root and ephemeral runtime directories looks like:

```yaml
services:
  apprise:
    image: caronc/apprise:latest
    read_only: true
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    ports:
      - "8000:8000"
    environment:
      APPRISE_STATEFUL_MODE: simple
      APPRISE_WORKER_COUNT: "1"
    volumes:
      - ./config:/config
      - ./attach:/attach
    tmpfs:
      - /tmp
```

## Kubernetes

Persist `/config` with a `PersistentVolumeClaim` so cached credentials and session state survive pod restarts; keep `/attach` and `/tmp` ephemeral:

```yaml
volumeMounts:
  - name: config          # persisted (e.g. Longhorn)
    mountPath: /config
  - name: attach          # ephemeral uploads
    mountPath: /attach
  - name: tmp             # ephemeral runtime files
    mountPath: /tmp
volumes:
  - name: config
    persistentVolumeClaim:
      claimName: apprise-config
  - name: attach
    emptyDir: {}
  - name: tmp
    emptyDir: {}
```

For a complete deployment see [Kubernetes](./kubernetes).

## Permission problems

`GET /status` reports write failures for the persistent directories as `CONFIG_PERMISSION_ISSUE`, `ATTACH_PERMISSION_ISSUE`, or `STORE_PERMISSION_ISSUE`. The container runs as user/group `1000` by default (`PUID`/`PGID`), so the host directory (or PVC with `fsGroup: 1000`) must be writable by that ID.

## Related pages

* [Apprise overview](../apprise)
* [Kubernetes deployment](./kubernetes)