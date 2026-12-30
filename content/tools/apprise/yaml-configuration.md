---
title: YAML Configuration
tags:
- apprise
- yaml
- configuration
- notification
---

[Apprise](https://appriseit.com/) supports two portable configuration formats - line-based TEXT and structured YAML. Both work with the CLI, the API server, and the Python library without modification; YAML handles larger setups better and adds features like sub-keys for complex parameters and [template variables](./templates-and-secrets).
<!--more-->

## Basic syntax

Notification URLs are listed under `urls:`:

```yaml
urls:
  - json://localhost
  - slack://tokenA/tokenB/tokenC
```

Sub-keys written below a URL set plugin parameters with no URL encoding needed, which beats cramming special characters (`@`, `#`, spaces) into a single URL string:

```yaml
urls:
  - mailtos://example.com:
      password: "myP@ss#w0rd!"
      smtp: smtp.example.com
      from: "Joe User <joe@example.com>"
```

When everything is supplied as sub-keys the URL can be bare (`mailtos://`), and `to:` accepts a comma-separated string or a YAML list for multiple recipients. YAML tokens take priority over query parameters, which take priority over values in the URL path.

A child-indented list creates one service instance per entry:

```yaml
urls:
  - mailto://user:pass@gmail.com:
      - to: manager@example.com
        tag: boss
      - to: coworker@example.com
        tag: new-hire
```

## Tagging and grouping

Tags organize services into logical groups (`ops`, `personal`, `critical`) that clients target when sending, so destination URLs never change. A tag can be assigned per URL or at the root for every URL in the file, and `groups:` combines tags into a new identifier (including recursively):

```yaml
version: 1
tag: org-default
groups:
  critical: ops, after-hours
urls:
  - discord://webhook_id/webhook_token:
      tag: ops
  - mailto://user:password@gmail.com:
      tag: after-hours
```

When sending, a comma ANDs tags (`--tag "ops,critical"` = has both) and repeating the switch ORs them (`--tag ops --tag critical` = either). Two reserved tags exist: `always` (fires even when other tags are filtered) and `all` (ignores filters and notifies everything).

## Includes

The optional `include:` section imports other configurations - local files or remote Apprise API servers:

```yaml
include:
  - /etc/apprise/secrets.yml
  - https://my-config-server.com/get/my-key/
```

Note that the Apprise API server refuses to include files stored local to itself, for security.

## Asset configuration

YAML-only branding and defaults live under `asset:`, overriding the notification identity sent to upstream services:

```yaml
version: 1
asset:
  app_id: Operations
  app_desc: Infrastructure Alerts
  timezone: Australia/Sydney
urls:
  - discord://webhook_id/webhook_token
```

## Loading configurations

With the CLI, pass files with `--config` (repeatable); omitting it makes Apprise auto-load a default file from standard locations (`~/.apprise`, `~/.config/apprise`, `/etc/apprise`, and variants, plus `%APPDATA%\Apprise\` on Windows). The format is detected from the extension - `.yml`/`.yaml` are YAML, everything else defaults to TEXT unless valid YAML structure is detected.

The API server can also serve a saved configuration directly to the CLI:

```shell
apprise --body="test message" http://localhost:8000/get/{KEY}
```

## Related pages

* [Apprise overview](../apprise)
* [Templates and Secrets](./templates-and-secrets)
* [Basic API Usage](./api)