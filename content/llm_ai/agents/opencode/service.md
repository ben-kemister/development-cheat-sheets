---
title: "Service & Local Network"
tags:
- opencode
- service
- network
- mobile
---

Configure the OpenCode background service for local network access and mobile app pairing without exposing your machine to the internet.
<!--more-->

## Service Configuration

OpenCode uses a background service that handles sessions, configuration, and integrations. The service configuration lives at:

- **Windows:** `%USERPROFILE%\.config\opencode\service.json`
- **macOS/Linux:** `~/.config/opencode/service.json`

### Basic Configuration

```json
{
  "hostname": "0.0.0.0",
  "port": 28894,
  "password": "<YOUR_PASSWORD>"
}
```

| Field | Purpose | Default |
|-------|---------|---------|
| `hostname` | Network interface to bind | `0.0.0.0` for LAN, `127.0.0.1` for localhost only |
| `port` | TCP port for the service | Windows: `28894`, macOS/Linux: `49374` |
| `password` | Server authentication password | Auto-generated if omitted |

### Service Commands

```powershell
# Check current service status
opencode service status

# Start the service
opencode service start

# Restart after config changes
opencode service restart

# Enable auto-start on boot (Windows)
opencode service enable

# Disable the service
opencode service set disabled true
```

## Local Network Setup

### Bind to All Interfaces

To allow mobile devices on your local network to connect:

```powershell
opencode service set hostname 0.0.0.0
opencode service start
```

**Security note:** Setting `hostname` to `0.0.0.0` binds to all network interfaces. Ensure your firewall allows connections only from trusted local networks.

### Pair with Mobile App

Once the service is running and bound to `0.0.0.0`:

```powershell
opencode pair
```

This generates a one-time link and QR code (expires in 5 minutes). Scan with the OpenCode mobile app or paste the link into the server address field.

**Important:** Do not use `--remote` unless you need internet access. Running `opencode pair` without `--remote` keeps the connection local.

### Manual Connection

If pairing fails or you prefer manual setup:

1. **Server URL:** `http://<your-local-ip>:<port>`
2. **Username:** `opencode`
3. **Password:** The password from `service.json` or set with `opencode service set password`

Example:
```
http://192.168.1.100:28894
```

## Web UI Access

The OpenCode web UI is served from the same server as the API:

```
http://<your-local-ip>:<port>
```

Browser sessions use cookies and remain authenticated for up to 400 days. Changing the server password signs out all sessions.

## Windows Auto-Start

To ensure the service starts automatically on reboot:

```powershell
opencode service enable
```

Verify auto-start is active:

```powershell
opencode service status
```

If your `service.json` is in a custom location, ensure the auto-start entry knows about it, or move it to the default location: `%USERPROFILE%\.config\opencode\service.json`

## Standalone Server

For dedicated or shared servers, use standalone mode:

```powershell
opencode serve --hostname 0.0.0.0 --port 4096
```

Standalone mode:
- Runs in the foreground (suitable for systemd, Docker, or supervisors)
- Does not use the shared background service
- Requires manual client connection with `--server`

Connect a client:

```powershell
opencode --server http://192.168.1.100:4096
```

## Security Best Practices

1. **Never expose to the internet without authentication**
   - Always use a strong password
   - Avoid `opencode pair --remote` unless necessary
   - Use OpenTunnel or Cloudflare Tunnel for remote access instead of port forwarding

2. **Firewall configuration**
   - Allow connections only from trusted local networks
   - Block external access to the service port
   - Use Windows Firewall or your OS firewall to restrict by source IP

3. **Network isolation**
   - Use `127.0.0.1` if only local access is needed
   - Use Tailscale for private network access without public exposure
   - Keep service on trusted Wi-Fi networks

4. **Password management**
   - Set a unique password with `opencode service set password`
   - Rotate passwords periodically (signs out all sessions)
   - Never commit `service.json` to version control

## Troubleshooting

### Service Not Reachable

```powershell
# Check what's listening
netstat -ano | findstr 28894

# Verify service status
opencode service status

# Check firewall rules
Get-NetFirewallRule | Where-Object {$_.DisplayName -like "*opencode*"}
```

### Mobile App Cannot Connect

1. Ensure `hostname` is `0.0.0.0`, not `127.0.0.1`
2. Verify both devices are on the same network
3. Check firewall allows connections from the mobile device
4. Try manual connection instead of QR pairing

### Service Won't Start

```powershell
# Check for port conflicts
netstat -ano | findstr :28894

# View service logs
opencode debug paths log
# Then examine the latest log file
```

## Related Documentation

- [OpenCode Web CLI](https://opencode.ai/docs/cli/web/)
- [OpenCode Mobile](https://opencode.ai/mobile)
- [Remote Access Guide](https://getopencode.app/docs/remote-access/)