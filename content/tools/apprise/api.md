---
title: Basic API Usage
tags:
- apprise
- api
- notification
- curl
---

The [Apprise](https://appriseit.com/) API lets you send notifications over HTTP. Requests can be **stateless** (URLs supplied in the request, or via the `APPRISE_STATELESS_URLS` environment variable) or **stateful** (a pre-saved configuration `{KEY}`), and every request style works on both endpoints.
<!--more-->

The API server listens on port `8000` by default, with these key endpoints:

| Path        | Method | Description                                                    |
|-------------|--------|----------------------------------------------------------------|
| `/status`   | GET    | Server health check (used for Kubernetes probes)               |
| `/notify/`  | POST   | Stateless notification                                         |
| `/notify/{KEY}` | POST | Notification through a saved configuration                   |
| `/add/{KEY}`    | POST | Save a YAML or TEXT configuration to the store             |
| `/get/{KEY}`    | POST | Retrieve a saved configuration (usable by the CLI)         |

## Sending a notification

### Stateless - URLs in the request

```shell
# Form encoded
curl -X POST \
  -d "urls=mailto://user:pass@gmail.com&body=test message" \
  http://localhost:8000/notify

# JSON
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"urls": "mailto://user:pass@gmail.com", "body": "test message"}' \
  http://localhost:8000/notify
```

### Stateless - server defaults

When `urls` is omitted, the `APPRISE_STATELESS_URLS` environment variable is used instead:

```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"body": "Backup completed"}' \
  http://localhost:8000/notify
```

### Stateful - saved configurations

Save a configuration once with `POST /add/{KEY}`, then notify by key:

```shell
# Save the configuration under the key 'my-alerts'
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"config": "...apprise YAML config...", "format": "yaml"}' \
  http://localhost:8000/add/my-alerts

# Send through it (only untagged URLs are notified when no tag is given)
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{"body": "Backup completed"}' \
  http://localhost:8000/notify/my-alerts

# Send to only the URLs tagged 'devops'
curl -X POST \
  -d "tag=devops" \
  -d "body=Database connection lost" \
  http://localhost:8000/notify/my-alerts
```

## Plain text requests

Clients that cannot build JSON can send the message as the whole request body, with `Content-Type` selecting the format (`text/plain`, `text/html`, or `text/markdown`). A plain text body read as Markdown uses `?format=markdown`:

```shell
curl -X POST \
  -H "Content-Type: text/plain" \
  --data-raw "Deployment completed" \
  http://localhost:8000/notify/my-alerts

curl -X POST \
  -H "Content-Type: text/markdown" \
  --data-raw "**Backup** completed" \
  http://localhost:8000/notify
```

These headers work with every request format, including JSON and forms:

| Header             | Sets                                                        |
|--------------------|-------------------------------------------------------------|
| `X-Apprise-Title`  | The title                                                   |
| `X-Apprise-Type`   | The type: `info`, `success`, `warning`, or `failure` (default `info`) |
| `X-Apprise-Tag`    | The tag expression                                          |
| `X-Apprise-Template` | Template values as URL-encoded pairs                     |

## Attachments

File attachments are sent with multipart form requests (`attach=` is an alias of `attachment=`; multiple attachments use `attach1=`, `attach2=`, ...). Remote URLs can be supplied too, and the server downloads them:

```shell
# Local file
curl -X POST \
  -F "body=See attached log" \
  -F "attach=@/var/log/syslog" \
  http://localhost:8000/notify/my-alerts

# Remote URL attachment (server downloads it)
curl -X POST \
  -F "urls=mailto://user:pass@gmail.com" \
  -F "attachment=https://i.redd.it/my2t4d2fx0u31.jpg" \
  http://localhost:8000/notify
```

The body is optional when an attachment is provided. Uploads are limited by `APPRISE_ATTACH_SIZE` (default 200 MB; `0` disables attachments), and remote downloads reject localhost addresses via `APPRISE_ATTACH_REJECT_URL`.

## Response formats

Endpoints return `text/plain` by default. Send `Accept: application/json` for a JSON response, or `?stream=yes` (or `Accept: text/event-stream`) to receive Server-Sent Events as each service is notified:

```shell
curl -N -X POST \
  -H "Content-Type: application/json" \
  -d '{"body": "Backup completed successfully.", "title": "System Status"}' \
  "http://localhost:8000/notify?stream=yes"
```

## Health checks

`GET /status` returns HTTP 200 with `OK` when healthy, including details of what it can write:

```shell
curl -X GET http://localhost:8000/status

# JSON variant
curl -X GET -H "Accept: application/json" http://localhost:8000/status
```

Issues reported in the response (or via HTTP 417) include `ATTACH_PERMISSION_ISSUE`, `CONFIG_PERMISSION_ISSUE`, and `STORE_PERMISSION_ISSUE` - usually a volume permission problem. This endpoint is what [Kubernetes](./kubernetes) deployments use for startup, liveness, and readiness probes.

## Third party webhook payloads

When a tool sends payload fields Apprise does not expect, remap them with colon-prefixed query arguments instead of rewriting the sender:

```shell
# Map the incoming 'subject'/'payload' fields to Apprise's 'title'/'body'
curl -X POST \
  -F "subject=Message Title" \
  -F "payload=Message Body" \
  "http://localhost:8000/notify/{KEY}?:subject=title&:payload=body"
```

Nested objects use dot notation (`:event.title=title`) and arrays use bracket notation (`:items[0].title=title`).

## Authentication

The API is open by default. To require authentication, start the server with `APPRISE_AUTH_REQUIRED=yes`, `APPRISE_USER`, and `APPRISE_PASSWORD`, then send Basic Auth with each request. Individual configurations can additionally have per-key credentials (`POST /auth/{KEY}`). Basic Auth does not encrypt credentials - use HTTPS (a reverse proxy) whenever the server is reachable outside a trusted network.

## Related pages

* [Apprise overview](../apprise)
* [Persistent Storage](./persistent-storage)
* [YAML Configuration](./yaml-configuration)
* [Templates and Secrets](./templates-and-secrets)