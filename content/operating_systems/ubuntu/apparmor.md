---
title: "AppArmor"
date: 2026-11-24T10:40:00+11:00
draft: false
description: "An overview of AppArmor, basic usage commands, and how to diagnose and resolve kernel.apparmor_restrict_unprivileged_unconfined issues affecting k3s containers on Ubuntu 26.04 LTS."
tags:
  - linux
  - apparmor
  - ubuntu
  - kubernetes
  - k3s
  - security
categories:
  - Infrastructure
  - Security
---

An overview of AppArmor, basic usage commands, and how to diagnose and resolve `kernel.apparmor_restrict_unprivileged_unconfined` 
issues affecting k3s containers on Ubuntu 26.04 LTS.
<!--more-->

## What is AppArmor?

**AppArmor** ("Application Armor") is a Linux Security Module (LSM) that provides Mandatory Access Control (MAC) over 
individual programs. 
Unlike traditional Linux permissions—which restrict access based on user and group ownership (Discretionary Access Control)—AppArmor 
confines specific binaries to a strictly defined set of files, network ports, capabilities, and inter-process signals using per-program security profiles.

AppArmor comes pre-installed and enabled by default on Ubuntu and Debian systems, acting as a foundational layer of defense-in-depth for both host services and containerized workloads.

## What is AppArmor Used For?

* **Limiting Blast Radius:** If a network-facing application (such as a web server, database, or container runtime) is compromised, AppArmor prevents the attacker from reading sensitive host files (like `/etc/shadow` or SSH keys) or executing unauthorized binaries.
* **Container Isolation:** Container runtimes such as `containerd`, Docker, and `runc` automatically generate and apply default AppArmor profiles (e.g., `cri-containerd.apparmor.d`) to isolate container processes from the underlying host kernel and filesystem.
* **Zero-Day Mitigation:** Even when a software vulnerability allows arbitrary code execution within a service, strict file and capability rules prevent privilege escalation.

## Basic AppArmor Usage

AppArmor profiles live in `/etc/apparmor.d/` and operate in one of two modes:

* **Enforce mode:** Actively blocks unauthorized actions and logs denials to the kernel ring buffer (`dmesg`) and system audit logs.
* **Complain (learning) mode:** Permits all actions while logging violations, allowing administrators to observe application behavior before enforcing rules.

### Common Commands

```bash
# Check the current status of AppArmor and loaded profiles
sudo aa-status

# Set a specific profile to enforce mode
sudo aa-enforce /etc/apparmor.d/<profile-name>

# Set a specific profile to complain mode
sudo aa-complain /etc/apparmor.d/<profile-name>

# Reload all AppArmor profiles without rebooting
sudo systemctl reload apparmor

# View recent AppArmor denial messages in the kernel log
sudo dmesg -T | grep -i apparmor
```

---

## Troubleshooting `kernel.apparmor_restrict_unprivileged_unconfined` on Ubuntu 26.04 LTS

### What the Parameter Does

Starting in recent Ubuntu releases and enforced by default in **Ubuntu 26.04 LTS**, the kernel parameter `kernel.apparmor_restrict_unprivileged_unconfined` 
controls whether unprivileged processes—or processes inside user namespaces—are allowed to transition into an `unconfined` 
AppArmor profile state.

When set to `1` (the default on Ubuntu 26.04 LTS), the kernel blocks transitions to `unconfined` and instead converts them 
into **stacked AppArmor profiles** (combining the parent profile with the child transition).

### How It Breaks Containers (`gosu`, `su-exec`, and Process Signaling)

Many container images—including **CloudNativePG** (`cloudnative-pg`) and **Gogs** (`gogs`)—start as `root` inside the 
container and use lightweight privilege-dropping utilities such as `gosu`, `su-exec`, or process supervisors (`s6-overlay`) 
to step down to a non-root user (such as `postgres` or `git`) and manage child processes.

Under `kernel.apparmor_restrict_unprivileged_unconfined=1`:

1. When `runc` or the container entrypoint attempts a profile transition or privilege drop inside a namespace, AppArmor converts the transition to a stacked profile.
2. AppArmor strictly mediates **inter-process signals** (`operation="signal"`) across profile boundaries.
3. Because the parent and child processes end up under mismatched or stacked AppArmor labels, the container entrypoint or database supervisor is blocked from sending signals (such as `SIGTERM`, `SIGHUP`, or `SIGUSR1`) to its own child processes.
4. As a result, pods either hang during initialization, spin at 100% CPU with empty logs, or crash repeatedly while unrelated containers that do not perform internal profile transitions or cross-label signaling continue to run normally.

### Diagnosing Host Kernel & AppArmor Denials

When pods fail to start on an Ubuntu 26.04 LTS `k3s` node despite working properly on Ubuntu 22.04 LTS and 24.04 LTS, 
check the host kernel logs directly:

1. **Inspect `dmesg` for AppArmor `DENIED` events** immediately after a pod fails to start:
   ```bash
   sudo dmesg -T | grep -i apparmor
   ```
   Look for log lines containing `operation="signal"` or `info="change_profile unprivileged unconfined converted to stacking"` alongside `postgres`, `gosu`, or `gogs`.

2. **Verify the active sysctl value:**
   ```bash
   sysctl kernel.apparmor_restrict_unprivileged_unconfined
   ```

3. **Test temporarily disabling the restriction** to confirm it is the root cause:
   ```bash
   sudo sysctl -w kernel.apparmor_restrict_unprivileged_unconfined=0
   ```
   Once set to `0`, previously stuck pods will be able to complete their startup sequence.

### Permanent Solution

To persist this setting across node reboots on Ubuntu 26.04 LTS, write the configuration to `/etc/sysctl.d/` and apply the sysctl changes:

```bash
echo kernel.apparmor_restrict_unprivileged_unconfined=0 | sudo tee -a /etc/sysctl.d/90-apparmor.conf
sudo sysctl --system
```

*Note: Files in `/etc/sysctl.d/` prefixed with `90-` are evaluated late in the boot sequence, ensuring they override 
default system settings shipped in `/usr/lib/sysctl.d/`.*

---

## Handy Links

* [Ubuntu Server Documentation: AppArmor](https://documentation.ubuntu.com/server/how-to/security/apparmor/)
* [AppArmor Official Wiki & Documentation](https://gitlab.com/apparmor/apparmor/-/wikis/home)
* [Ubuntu Security: Unprivileged User Namespace Restrictions](https://ubuntu.com/blog/ubuntu-23-10-restricted-unprivileged-user-namespaces)
* [Kubernetes Documentation: Restrict a Container's Access to Resources with AppArmor](https://kubernetes.io/docs/tutorials/security/apparmor/)
* [CloudNativePG Documentation](https://cloudnative-pg.io/documentation/)
