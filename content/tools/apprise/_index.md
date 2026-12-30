---
title: Apprise
tags:
- apprise
- notification
- monitoring
- alerts
---

[Apprise](https://github.com/caronc/apprise) is an open source library and REST API that sends notifications to 100+ services - email, Slack, Discord, Matrix, Telegram, ntfy, and many more - through one consistent URL-based interface. It runs as a Python library, a CLI tool, or the containerized [Apprise API](https://github.com/caronc/apprise-api) server.
<!--more-->

## Components

| Component | Description |
|-----------|-------------|
| Core library (`pip install apprise`) | Python interface for building and sending notifications |
| CLI (`apprise` command) | Command-line wrapper around the core library |
| [Apprise API](https://github.com/caronc/apprise-api) (`caronc/apprise` Docker image) | Django/gunicorn/nginx container exposing a REST endpoint plus an optional web UI |
| Apprise Mobile | Android/iOS companion app that talks to a running API server |

## How it works

Every notification target is described by an Apprise URL, e.g. `mailto://user:pass@gmail.com` or `matrixs://user:pass@matrix.example.com/#general`. Services are grouped with tags so you can notify only the ones that need to know:

```python
import apprise

obj = apprise.Apprise()
obj.add('mailto://user:pass@gmail.com')
obj.add('slack://TokenA/TokenB/TokenC')

obj.notify(
    body='Hello World!',
    title='Test Notification',
)
```

The API server can operate in two modes:

* **Stateless** - URLs supplied in the request payload (or from `APPRISE_STATELESS_URLS`), nothing stored
* **Stateful** - configurations saved under a `{KEY}` and reused by key (`POST /notify/{KEY}`)

Key endpoints are `/status` (health check), `/notify/`, `/notify/{KEY}`, `/add/{KEY}`, and `/get/{KEY}`. Configurations themselves are portable [YAML](./yaml-configuration) files that work with the CLI, API server, and library alike.

## Related Pages

The child pages cover basic API usage, persistent storage, configuration formats, Kubernetes deployment, and specific services:

{{% children sort="title" description="true" %}}

## Handy Links

* [Apprise Documentation](https://appriseit.com/)
* [Supported services list](https://github.com/caronc/apprise/tree/master/apprise/plugins)
* [URL Builder](https://github.com/caronc/apprise/wiki)