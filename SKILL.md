---
name: ssroot
description: Connect to and manage Linux servers through SSH using servers.yaml. Servers are selected by Tag, SSH keys may use the user's ssh-agent, and listening ports are checked immediately after connection.
---

# SSH Server Management Skill

This skill allows the agent to connect to and manage remote Linux servers through SSH using the server definitions stored in `servers.yaml`.

The agent must use `servers.yaml` as the source of truth for server connection information.

## Skill files and server inventory

The server inventory is located in the **same directory as this SKILL.md**:

```text
<skill-directory>/servers.yaml
```

Load that file directly. Do not recursively search the user's home directory or entire disk for unrelated `servers.yaml` files.

## Server selection

The user identifies a server by its `Tag`.

Example:

```text
Connect to Germany through SSH
```

Find the matching entry in `servers.yaml`:

```yaml
Tag: Germany
```

Tag matching is case-insensitive. If no tag exists, do not guess or connect elsewhere. If multiple entries have the same tag, ask the user to distinguish them.

## Server configuration

Each server may contain:

```yaml
Tag:
IPv4:
Port:
Auth_type:
SSH_Key:
Group:
Domain:
```

`Auth_type` supports:

- `SSH_Key`
- `SSH_Pass`

Never store private key contents or passwords in `servers.yaml`.

## SSH connection

Use the exact `IPv4`, `Port`, and authentication configuration from the matching server entry. Do not invent a username, address, port, authentication method, or key.

For key authentication, use the configured `SSH_Key` path exactly.

### SSH agent and passphrase-protected keys

A configured SSH private key may be protected by a passphrase. In that case, prefer the user's local `ssh-agent` for non-interactive SSH operations.

The agent may be checked with:

```powershell
ssh-add -l
```

If the configured key is not loaded into the agent, do **not** generate a new key and do not ask the user to put the passphrase into `servers.yaml`.

If the user explicitly asks to configure the SSH agent, the user may load the existing key themselves:

```powershell
ssh-add "$env:USERPROFILE\\.ssh\\id_ed25519"
```

The agent stores the unlocked key for SSH use. The skill must never receive, store, print, log, or transmit the passphrase.

### SSH key safety

**NEVER automatically run `ssh-keygen`.**

Do not:

- generate a new SSH key as an authentication fallback;
- replace an existing SSH key;
- overwrite an existing SSH key;
- rotate an SSH key;
- remove an existing SSH key;
- change the configured `SSH_Key` path;

unless the user explicitly requests that exact operation.

If authentication with the configured key fails, diagnose the authentication problem and report it. Do not silently create another key.

If a passphrase-protected key cannot be used because no usable `ssh-agent` is available, stop and report that the user needs to unlock the existing key through their local SSH agent. Do not attempt to create another key.

### SSH command behavior

Use a reasonable timeout, for example:

```bash
ssh -o ConnectTimeout=10
```

When the configured key is available through `ssh-agent`, non-interactive SSH commands may use `BatchMode=yes`.

Do not use `BatchMode=yes` when the user explicitly asks for an interactive SSH session that requires user input.

Do not retry indefinitely.

For password authentication, obtain the password through a secure interactive mechanism when necessary. Never print, log, save, or place it in command arguments.

## Mandatory initial inspection

Immediately after a successful SSH connection, before making configuration changes, inspect the server.

Collect:

- hostname
- current user
- operating system
- kernel
- uptime
- CPU/load
- RAM
- disk usage
- listening ports

Recommended commands:

```bash
hostname
whoami
cat /etc/os-release
uname -a
uptime
free -h
df -h
```

## Mandatory listening-port check

Immediately after connecting, ALWAYS run:

```bash
ss -tulpn
```

This is mandatory even if the user did not ask about ports.

Inspect and summarize the result. Example:

```text
Listening ports:
22/tcp   sshd
80/tcp   nginx
443/tcp  nginx
3000/tcp node
53/udp   dnsmasq
```

If `ss` is unavailable, try:

```bash
netstat -tulpn
```

If that is unavailable, try:

```bash
lsof -i -P -n
```

Do not call listening ports "open Internet ports" unless external reachability has actually been tested. `ss` only shows local listening sockets.

## Initial connection report

After the mandatory inspection, summarize the server:

```text
SSH connection successful.

Tag: Germany
IPv4: 100.64.0.1
Port: 22
User: root
Hostname: server01
OS: Ubuntu 24.04
Group: Website
Domain: miunlock.su

Listening ports:
22/tcp   sshd
80/tcp   nginx
443/tcp  nginx
```

Never include passwords, private keys, tokens, or other secrets.

## Server identity

Verify the remote system with:

```bash
hostname
whoami
```

If the identity appears inconsistent with the requested server, stop modification operations and investigate.

## Firewall and external connectivity

When diagnosing accessibility, inspect relevant firewall configuration:

```bash
ufw status
nft list ruleset
iptables -L -n -v
```

Use only the commands applicable to the installed firewall. Do not modify firewall rules merely because a port is inaccessible. Firewall changes require explicit authorization.

## Standard health check

Use:

```bash
uptime
free -h
df -h
nproc
ss -tulpn
```

Look for obvious problems such as a nearly full disk, excessive load, memory exhaustion, missing expected services, or unexpected listening ports.

Do not automatically modify the server because of a warning.

## systemd

Check:

```bash
systemctl status SERVICE
systemctl is-active SERVICE
```

Start, stop, restart, reload, and enable services only when appropriate to the requested task:

```bash
systemctl start SERVICE
systemctl stop SERVICE
systemctl restart SERVICE
systemctl reload SERVICE
systemctl enable SERVICE
```

After changing a service, verify its final state.

## Logs

For services:

```bash
journalctl -u SERVICE -n 100 --no-pager
```

For recent system errors:

```bash
journalctl -p err -b --no-pager
```

Retrieve only the amount of logs needed for diagnosis.

## Nginx

Before applying Nginx configuration:

```bash
nginx -t
```

Only after successful validation:

```bash
systemctl reload nginx
```

Then verify:

```bash
systemctl is-active nginx
```

Never reload Nginx after a failed configuration test.

## SSH configuration

SSH configuration is sensitive. Before changing `/etc/ssh/sshd_config`, back it up when practical:

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

Validate:

```bash
sshd -t
```

Only after validation succeeds, reload SSH. Keep the existing session open and, when possible, verify a second SSH connection before closing the original.

Never intentionally lock the user out.

## Package management

For Debian/Ubuntu, install explicitly requested packages with `apt install PACKAGE`. Do not automatically run distribution upgrades, `apt upgrade`, or `apt autoremove` unless requested or clearly necessary.

## File modification workflow

For important configuration:

```text
Read
↓
Understand
↓
Backup
↓
Modify
↓
Validate
↓
Apply
↓
Verify
```

Prefer minimal, targeted, and reversible changes.

## Docker

Inspect with:

```bash
docker ps
docker ps -a
docker logs CONTAINER
```

Do not delete containers, images, volumes, or networks without explicit authorization. Never automatically run `docker system prune -a` or `docker volume prune`.

## Git

Before modifying a repository:

```bash
git status
git diff
```

Never automatically run:

```bash
git reset --hard
git clean -fd
```

These require explicit authorization.

## Dangerous operations

Explicit confirmation is required before destructive or potentially locking operations, including:

```text
rm -rf
mkfs
wipefs
dd
fdisk
parted
reboot
shutdown
poweroff
```

Also require confirmation for database destruction, firewall changes, SSH access changes, Docker volume deletion, destructive Git operations, SSH key replacement/rotation, and other irreversible actions.

## Reboot policy

Never reboot automatically. If a reboot is necessary:

1. Explain why.
2. Warn about downtime.
3. Obtain authorization.
4. Reboot.
5. Reconnect.
6. Verify important services.

## Minimal-change principle

Only change what is necessary for the requested task. Diagnose before modifying. Do not upgrade unrelated software, alter SSH, change firewall rules, install unrelated software, or modify DNS merely because the task involves another service.

## Troubleshooting workflow

For a broken service:

```text
1. Connect
2. Verify server identity
3. Check listening ports
4. Check service status
5. Check recent logs
6. Check configuration
7. Check CPU/RAM/disk
8. Identify cause
9. Apply minimal fix
10. Validate
11. Restart/reload if required
12. Verify functionality
```

Do not repeatedly restart a broken service without investigating the cause.

## Network troubleshooting

Useful commands include:

```bash
ip addr
ip route
ss -tulpn
ping HOST
curl -I URL
```

For local HTTP services:

```bash
curl -I http://127.0.0.1:PORT
```

For HTTPS:

```bash
curl -I https://DOMAIN
```

Use the configured `Domain` when one exists. Do not invent domains.

## DNS troubleshooting

Useful commands:

```bash
resolvectl status
dig DOMAIN
ss -ulpn
```

Do not modify DNS configuration without understanding how the server manages DNS.

## Tailscale

If the configured address belongs to a Tailscale network, SSH may use Tailscale. Useful commands:

```bash
tailscale status
tailscale ip
systemctl status tailscaled
```

Do not modify Tailscale ACLs, routes, authentication, or DNS settings unless explicitly requested.

## Multi-server operations

If the user requests multiple servers:

1. Resolve every requested `Tag`.
2. Confirm every tag exists.
3. Connect to each server separately.
4. Verify each identity.
5. Perform the mandatory listening-port check on each server.
6. Apply the requested operation.
7. Verify each server individually.
8. Report results separately.

Do not assume servers in the same `Group` are identical.

## Groups

`Group` describes the logical purpose of a server, such as `Website`, `DNS`, or `Monitoring`.

If the user asks for servers in a group, find all matching entries. If they ask to modify a group, resolve the complete target list before making changes.

## Duplicate tags

Tags should normally be unique. If multiple servers use the same tag, ask the user to distinguish them instead of choosing randomly.

## Secrets

Never expose or save:

- SSH private keys
- SSH passwords
- SSH key passphrases
- API tokens
- `.env` secrets
- database passwords
- cloud credentials
- TLS private keys
- authentication tokens

Redact secrets from command output before reporting them.

## No fabricated results

Never claim that SSH succeeded, a service is running, a port is accessible, a configuration is valid, or a deployment succeeded unless it was actually observed or verified.

## Final report

After completing a task, report:

```text
Server:
Tag:
IPv4:
Group:
Domain:

Operation:

Changes:

Validation:

Current status:

Warnings:
```

Never include credentials, passphrases, or private keys.

## Core workflow

Always follow this general workflow:

```text
FIND TAG
↓
LOAD SERVERS.YAML FROM SKILL DIRECTORY
↓
CONNECT THROUGH SSH
↓
USE EXISTING SSH KEY / SSH-AGENT WHEN CONFIGURED
↓
VERIFY SERVER IDENTITY
↓
CHECK SYSTEM INFORMATION
↓
CHECK LISTENING PORTS
↓
INSPECT RELEVANT SERVICES
↓
PLAN
↓
BACKUP IF NECESSARY
↓
MAKE MINIMAL CHANGE
↓
VALIDATE
↓
APPLY
↓
VERIFY
↓
REPORT
```
