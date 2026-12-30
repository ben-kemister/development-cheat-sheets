---
title: Matrix Service
tags:
- apprise
- matrix
- notification
- chat
---

Apprise can deliver notifications to [Matrix](https://matrix.org/) rooms and direct messages via the official Matrix Client API - including room aliases, v12 room IDs, access tokens, attachments, and end-to-end encryption. The Matrix plugin supports plain text, HTML, and Markdown bodies with a conservative 65,000-character limit (40,000 when E2EE is active).
<!--more-->

## URL syntax

By default Apprise talks directly to your homeserver using the Client API. Use `matrixs://` for HTTPS (port 443) and `matrix://` for HTTP (port 80):

```text
# Username + password
matrixs://{user}:{password}@{hostname}/#{room_alias}
matrixs://{user}:{password}@{hostname}/!{room_id}

# Pre-generated access token (for SSO-only servers, no username needed)
matrixs://{token}@{hostname}/#{room_alias}

# Token as a query parameter
matrixs://{hostname}/#{room_alias}?token={token}
```

Targets are prefixed by type and can be freely mixed in one URL (separate multiples with `/`):

| Prefix | Target | Example |
|--------|--------|---------|
| `#`    | Room alias   | `#general` or `#general:example.com` |
| `!`    | Room ID      | `!HcTu...CezkNEJBofheCFmoIY5mAro` |
| `@`    | Direct message to a user | `@alice` or `@alice:otherhost.com` |

Without credentials the server's automatic-registration flow may be invoked - always supply `{user}:{password}` or a token in production. If no target is given at all, Apprise notifies every room the account has joined.

## Room IDs and the `hsreq` parameter

Matrix identifiers can include a `:hostname` component (`#general:example.com`, `!abc123:example.com`). By default (`hsreq=yes`) Apprise appends the authenticated homeserver to any room identifier missing one, so `!abc123` becomes `!abc123:localhost`.

Matrix **v12 room IDs** (and some self-hosted servers) break when a domain suffix is appended - the join fails with a `404 M_UNKNOWN: No known servers`. Adding `?hsreq=no` makes Apprise use room identifiers exactly as provided:

```shell
# Room ID target with hsreq disabled
apprise -vv -t "Test Message Title" -b "Test Message Body" \
  "matrixs://nuxref:abc123@matrix.example.com/!abc123?hsreq=no"

# DM targets can also benefit when delivery fails
apprise -vv -t "Test" -b "Body" \
  "matrixs://nuxref:abc123@matrix.example.com/@bob?hsreq=no"
```

A real-world example posting to a matrix.org v12 room from an [Apprise API](./api) deployment, with credentials supplied via [template variables](./templates-and-secrets):

```yaml
template:
  - matrix_id
  - matrix_pw
urls:
  - "matrixs://${MATRIX_ID}:${MATRIX_PW}@matrix.org/!HcTu...CezkNEJBofheCFmoIY5mAro?hsreq=no"
```

When debugging, run the CLI with `-vv` and check the Matrix request path: with `hsreq=no` the `/join/` path should end with the room ID (`%21HcTu...CezkNEJBofheCFmoIY5mAro`) and contain no appended `%3Amatrix.org`.

Notes:

- If you are on an Apprise release old enough not to support `hsreq=no`, upgrade - there is no other way to stop the room ID mutation without adding a room alias.
- Most deployments never need this; only add `?hsreq=no` when joins/DMs return 404 errors.

## End-to-end encryption (E2EE)

E2EE (Olm/Megolm) is **enabled by default** when the `cryptography` Python package is installed and a `matrixs://` (HTTPS) connection is used - on plain `matrix://` it is silently skipped:

| Parameter | Default | Description |
|-----------|---------|-------------|
| `e2ee` | `yes` | Auto-detects per-room encryption and encrypts messages/attachments accordingly. `no` always sends unencrypted. |
| `autoverify` | `no` | Automatic SAS device verification; implies `e2ee=yes`. The first notification waits up to two minutes for you to verify the Apprise session in another client (a three-number code is logged). |

Rooms that Apprise creates with `e2ee=yes` are encrypted from creation (`m.room.encryption` state event); encryption is irreversible, so pre-create unencrypted rooms yourself if non-E2EE clients must read them. If a room's encryption config changes after the first send, clear the Apprise persistent storage to force a fresh key exchange - see [Persistent Storage](./persistent-storage).

## Other useful parameters

| Parameter | Description |
|-----------|-------------|
| `port` | Server port; `matrixs://` defaults to 443, `matrix://` to 80 |
| `format` | Output format: `text`, `html`, or `markdown` (default `text`) |
| `msgtype` | `text` or `notice` |
| `v` / `version` | Matrix Client API version, 2 or 3 (default 3). v2 is required for attachments in some deployments |
| `thumbnail` | Show a type icon before each notification (default no) |
| `discovery` | Use `.well-known/matrix/client` to find the homeserver (default yes; `no` connects directly to the URL hostname) |

## Related pages

* [Apprise overview](../apprise)
* [Templates and Secrets](./templates-and-secrets)