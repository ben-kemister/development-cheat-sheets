---
title: "Security Hardening"
tags:
- opencode
- security
- windows
- permissions
---

[OpenCode](https://opencode.ai/) does not sandbox its agents — it runs with your full user privileges and its default policy allows external directory access and general tool execution. The permission system is a confirmation guardrail, not OS-level isolation. This page shows how to lock down OpenCode on Windows while keeping it productive for daily coding.
<!--more-->

## Permission System Overview

OpenCode evaluates permission rules **in order**, and the **last matching rule wins**. Configuration is layered across three tiers:

1. **Managed / registry `policies`** — highest precedence, deny-only, cannot be overridden by any lower tier
2. **Global config** — `%USERPROFILE%\.config\opencode\opencode.jsonc`
3. **Project config** — `<repo>\opencode.jsonc` or `<repo>\.opencode\opencode.jsonc`

On Windows, path matching is case-insensitive, backslashes are normalized to slashes, and the shell scanner parses PowerShell commands directly. Shell rules must account for both POSIX-style commands and PowerShell equivalents (`Remove-Item`, `Get-Content`, `Invoke-WebRequest`).

### Rule Actions

| Action | Purpose |
|--------|---------|
| `external_directory` | Access to files outside the active project |
| `read` | Reading files matching a pattern |
| `shell` | Running shell commands |
| `tool.use` | Using a specific tool (policy level, deny-only) |
| `integration.use` | Using a specific integration |

### Effects

| Effect | Behavior |
|--------|----------|
| `allow` | Permit without prompting |
| `ask` | Prompt the user for confirmation |
| `deny` | Block outright |

## Global Configuration

Edit `%USERPROFILE%\.config\opencode\opencode.jsonc` to set your baseline security posture.

### Recommended Permissions

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "update": "notify",
  "permissions": [
    // Block reading or editing outside the active project folder unless approved
    { "action": "external_directory", "resource": "*", "effect": "ask" },

    // Default shell behavior: ask before running commands, auto-allow safe read-only ones
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git log *", "effect": "allow" },

    // Require confirmation before modifying or deleting files via git push/reset
    { "action": "shell", "resource": "git push *", "effect": "ask" },
    { "action": "shell", "resource": "git reset *", "effect": "ask" }
  ],
  // Hard-deny policies cannot be overridden by project-level config files
  "policies": [
    { "action": "tool.use", "resource": "shell:rm -rf *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:Remove-Item -Recurse -Force *", "effect": "deny" },
    { "action": "tool.use", "resource": "shell:reg *", "effect": "deny" }
  ]
}
```

Key points:

- **`policies` sit above `permissions`** and can only deny actions — a cloned repository's local config cannot override them.
- **`"update": "notify"`** prevents silent updates that could introduce permission schema changes.
- **Last-match-wins** means later rules in the same tier override earlier ones.

### Protecting Secret Files

Add deny rules for sensitive file types. Allow example templates so they remain readable:

```jsonc
{
  "permissions": [
    { "action": "read", "resource": "*.env", "effect": "deny" },
    { "action": "read", "resource": "*.env.*", "effect": "deny" },
    { "action": "read", "resource": "*.env.example", "effect": "allow" },
    { "action": "read", "resource": "*.pem", "effect": "deny" },
    { "action": "read", "resource": "*.key", "effect": "deny" }
  ]
}
```

## Lock Down the Background Service

OpenCode runs a local background server. Ensure it is bound to loopback only and remote access is disabled.

### Disable Remote Access

```powershell
# Verify remote access is off
opencode service get remote

# If it returns true, disable it
opencode service set remote false
```

### Restrict to Localhost

```powershell
# Verify the service is only listening on localhost
opencode service get hostname

# If set to 0.0.0.0 or a LAN IP, reset to default (127.0.0.1)
opencode service unset hostname
```

If you need to use standalone server mode (`opencode serve`), set a strong password via the `OPENCODE_PASSWORD` environment variable.

## Windows Registry Hardening (Optional)

Because project repositories can include their own `opencode.json`, you can lock down critical global policies in the Windows Registry where only an Administrator can alter them:

```powershell
# Run in an elevated PowerShell prompt
reg add HKLM\SOFTWARE\Policies\opencode /v Config /t REG_SZ /d "{\"share\":\"disabled\"}" /f
```

Verify the managed registry policy appears in the loaded configuration:

```powershell
opencode debug config
```

The registry policy should appear at the top of the loaded configuration sources.

## Project-Level Permissions

Project repositories can define their own permissions in:

- **Repository root:** `<repo>\opencode.json` or `<repo>\opencode.jsonc`
- **Project `.opencode` directory:** `<repo>\.opencode\` for project-scoped configuration, custom commands/skills, and instructions

### Precedence Rules

1. Managed/registry `policies` (highest, deny-only) override everything
2. Global config rules apply next
3. Project config rules are merged on top
4. **Last-match-wins** within each tier
5. **Session approvals** ("Allow always") record reusable patterns for the current workspace

Project-level rules can narrow or prompt for actions, but they **cannot bypass** higher-precedence `policies` denials. This is why untrusted cloned repositories remain a supply-chain risk if you run OpenCode inside them before inspecting their config.

### Example Project Config

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    // Keep external paths prompting even if a teammate relaxes them
    { "action": "external_directory", "resource": "*", "effect": "ask" },

    // Block reading project secrets/credentials
    { "action": "read", "resource": ".env*", "effect": "deny" },
    { "action": "read", "resource": "secrets/**", "effect": "deny" },

    // Allow routine repo verification, but keep writes/pushes gated
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "mvn test*", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "ask" }
  ]
}
```

## Verification

### Test Your Rules

Inside a project directory, ask OpenCode to:
- Read a `.env` file — should refuse outright or prompt
- Access a file on your Desktop — should prompt before proceeding
- Run `git status` — should auto-allow
- Run `rm -rf /` — should be denied by policy

### Inspect Merged Configuration

```powershell
opencode debug config
```

Confirm your project-specific `permissions` entries appear in the resolved output, while global/registry `policies` denials remain intact.

### Review Saved Approvals

When you click **Allow always** in a prompt, OpenCode saves that pattern for the project. Periodically prefer **Allow once** for destructive shell commands or file writes outside standard source directories. Approving wide globs can quietly broaden access over time.

## Handy Commands

| Command | Purpose |
|---------|---------|
| `opencode debug config` | Print the fully merged configuration |
| `opencode service get remote` | Check if remote access is enabled |
| `opencode service set remote false` | Disable remote access |
| `opencode service get hostname` | Check the bound hostname |
| `opencode service unset hostname` | Reset hostname to default (localhost) |

## Related Pages

- [Service & Local Network](./service)
- [OpenCode](./)