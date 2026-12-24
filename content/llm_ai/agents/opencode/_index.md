---
title: "OpenCode"
tags:
- agent
- skills
- opencode
---

[OpenCode](https://opencode.ai/) is an open source coding agent. 
<!--more-->
You can use it in a desktop app, in a terminal, on your phone or from your own code with an SDK.

## Topic Specific Pages

{{% children sort="title" description="true" %}}

## Configuration

The OpenCode configuration files reside in `~\.config\opencode\`

### Windows Directory Layout

On Windows, the OpenCode CLI follows XDG-style directory layouts under your user profile rather than standard `%APPDATA%` folders:

* **Global configuration & CLI settings:** `%USERPROFILE%\.config\opencode\` (contains `opencode.json` / `opencode.jsonc`, `cli.json` for terminal UI settings, plus `agents/`, `commands/`, `skills/`, and `plugins/`)
* **Application data, sessions, auth & logs:** `%USERPROFILE%\.local\share\opencode\` (contains `auth.json`, session history, the local database, `log/`, and project data)
* **Machine-wide / system configuration:** `%ProgramData%\opencode\` (overrides or provides defaults for all users on the machine)
* **Project-local config:** `<project-root>\opencode.json(c)` or `<project-root>\.opencode\opencode.json(c)`

If you want to verify the exact resolved paths on your machine—including cache, state, temp, and database locations—run:

```powershell
opencode debug paths
```

*(You can also pass a specific selector like `config`, `data`, `db`, `cache`, `state`, `log`, `bin`, or `tmp` to print just that single path.)*


## Models

### Local llama.cpp Models

```jsonc
{
    "providers": {
        "llamacpp": {
          "name": "llama.cpp (local)",
          "package": "@opencode/ai/providers/openai-compatible",
          "settings": {
            "baseURL": "http://127.0.0.1:8080/v1",
            "apiKey": "<YOUR_API_KEY>"
          },
          "models": {
            "Qwen3.5-2B": {},
            "gemma-4-E4B": {},
            "Qwen3.5-9B": {},
            "Qwen3.6-35B-A3B": {},
            "Qwen4-35B-A3B": {}
          }
        }
      },
    "model": "llamacpp/Qwen3.6-35B-A3B"
}
```

For more information see [Models - Local - Compatible](https://opencode.ai/docs/models/#compatible)

### Default Model

Set `model` in `opencode.json` or `opencode.jsonc` to choose the default model for new work:
```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-5-5",
}
```

### Block Free Online Models

To deny the signed-out free tier of online model. Everything else still works, but the online models are hidden, and you 
can connect to your own providers and accounts.

```jsonc
{
    "policies": [{ "action": "integration.use", "resource": "opencode", "effect": "deny" }],
}
```

For more information see [Block Free Models](https://opencode.ai/docs/enterprise#block-free-models).