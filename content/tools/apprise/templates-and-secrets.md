---
title: Templates and Secrets
tags:
- apprise
- yaml
- configuration
- secrets
- environment-variables
---

[Apprise](https://appriseit.com/) template variables let a configuration YAML hold `${NAME}` markers that are filled in at send time, keeping credentials out of stored config files. Each marker is backed by an environment variable (`APPRISE_TEMPLATE_<NAME>`), so secrets can live in a Kubernetes Secret or a protected `.env` file instead of in the configuration itself.
<!--more-->

## Defining a template

Declare each name under `template:`, then use `${NAME}` inside a URL or one of its settings. A mapping may include defaults, or names can be listed bare and always supplied at send time:

```yaml
template:
  recipient        # must be supplied when sending
  smtp_host: smtp.example.com   # has a default, may be overridden

urls:
  - mailtos://user:${MATRIX_PW}@example.com/:
      to: ${RECIPIENT}
      smtp: ${SMTP_HOST}
```

Names can also be declared as a plain YAML list; both forms behave the same.

Rules to know:

- Only names declared under `template:` are replaced; undeclared `${NAME}` text is left unchanged.
- The service name before `://` cannot be a template (`${SERVICE}://...` is invalid).
- `tag:`/`tags:` cannot contain markers.
- Names are case-insensitive (letters, numbers, underscores), up to 32 characters; values up to 1,024 characters.
- Values are substituted once - a supplied value containing `${OTHER}` is not expanded again.
- If a matching entry still lacks a value it is skipped; all missing yields `FAILURE`, some sent yields `PARTIAL`.

## Where values come from

Apprise picks the first available value, in this order:

1. A value supplied **with the notification** (API `template` object, form fields, or header)
2. The **default** declared in `template:`
3. The **environment variable** `APPRISE_TEMPLATE_<NAME>`

So the environment-variable pattern is: config file references `${MATRIX_PW}`, deployment provides `APPRISE_TEMPLATE_MATRIX_PW`. Blank notification and environment values are ignored; only an explicit empty YAML string (`name: ""`) counts as a valid default.

### CLI

```shell
export APPRISE_TEMPLATE_RECIPIENT=admin@example.com
apprise --config apprise.yml --tag alerts --body "Backup complete"

# Or supply values per invocation (repeatable)
apprise --config apprise.yml \
  --template-var recipient=admin@example.com \
  --template-var matrix_pw=... \
  --dry-run    # report missing values without sending
```

### API server

For a stateful request, supply values as a JSON `template` object (or form fields `template[name]`, or the `X-Apprise-Template` header):

```shell
curl -X POST \
  -H "Content-Type: application/json" \
  -d '{
    "body": "Backup complete",
    "template": {"recipient": "admin@example.com"}
  }' \
  http://localhost:8000/notify/my-alerts
```

Stored YAML configurations may use templates when `APPRISE_ALLOW_TEMPLATES=yes` (the default).

## Keeping secrets out of configs

The usual pattern for an API deployment is to reference credentials as markers in the mounted config, and populate the `APPRISE_TEMPLATE_*` variables from a Secret:

```yaml
# Stored configuration - no secrets in this file
template:
  - matrix_id
  - matrix_pw
urls:
  - "matrixs://${MATRIX_ID}:${MATRIX_PW}@matrix.org/${ROOM}?hsreq=no"
```

In Kubernetes, wire each marker to a `secretKeyRef` (see [Kubernetes](./kubernetes)):

```yaml
env:
  - name: APPRISE_TEMPLATE_MATRIX_ID
    valueFrom:
      secretKeyRef:
        name: matrix-apprise-credentials
        key: MATRIX_ID
  - name: APPRISE_TEMPLATE_MATRIX_PW
    valueFrom:
      secretKeyRef:
        name: matrix-apprise-credentials
        key: MATRIX_PW
```

## Cautions

- `APPRISE_TEMPLATE_<NAME>` is shared by **every** stored configuration on the server - use unique names for values that must not be leaked between configs.
- Markers directly in a URL are substituted verbatim; characters like `/`, `?`, `&` can become new URL parts. For untrusted senders, prefer placing markers under named YAML settings so each value stays within one parameter.
- Set `APPRISE_ALLOW_TEMPLATES=no` to disable templates entirely.

## Related pages

* [Apprise overview](../apprise)
* [YAML Configuration](./yaml-configuration)