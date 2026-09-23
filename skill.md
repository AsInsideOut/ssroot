# SSH Server Management Skill

## Purpose

This skill allows the agent to connect to and manage remote Linux servers through SSH using the server definitions stored in `servers.yaml`.

The agent must use `servers.yaml` as the source of truth for server connection information.

The user identifies a server by its `Tag`.

Example:

```text
Connect to Germany through SSH
```

The agent must find:

```yaml
Tag: Germany
```

in `servers.yaml` and use that server.

Do not invent server addresses, usernames, ports, authentication methods, or SSH keys.

---

# 1. Server Configuration

The server inventory is stored in:

```text
servers.yaml
```

Each server entry contains:

```yaml
Tag:
IPv4:
Port:
Auth_type:
SSH_Key:
Group:
Domain:
```

Example:

```yaml
servers:
  server1:
    Tag: Germany
    IPv4: 100.64.0.1
    Port: 22
    Auth_type: SSH_Key
    SSH_Key: ~/.ssh/id_ed25519
    Group: Website
    Domain: miunlock.su
```

The `Tag` is the human-readable identifier used by the user.

The internal YAML key is not the server name and should not normally be exposed to the user.

---

# 2. Server Selection

When the user requests:

```text
Connect to Germany through SSH
```

search `servers.yaml` for:

```yaml
Tag: Germany
```

Then use its connection parameters.

The `Tag` comparison should be case-insensitive.

For example:

```text
Germany
germany
GERMANY
```

should refer to the same server when only capitalization differs.

If no matching `Tag` exists:

1. Do not guess.
2. Do not connect to another server.
3. Tell the user that the requested server tag was not found.

If multiple servers have the same `Tag`, do not randomly choose one. Ask the user to distinguish them.

---

# 3. SSH Connection

Use the values from the matching server entry.

For:

```yaml
IPv4: 100.64.0.1
Port: 22
```

the connection is:

```bash
ssh -p 22 USER@100.64.0.1
```

The username must come from the server configuration or the user's environment.

Do not invent a username.

If an SSH key is configured:

```yaml
Auth_type: SSH_Key
SSH_Key: ~/.ssh/id_ed25519
```

use:

```bash
ssh -i ~/.ssh/id_ed25519 -p 22 USER@100.64.0.1
```

---

# 4. Authentication Types

Supported authentication types:

```text
SSH_Key
SSH_Pass
```

## SSH_Key

When:

```yaml
Auth_type: SSH_Key
```

use the configured `SSH_Key`.

Never expose private key contents or copy them into `servers.yaml`.

## SSH_Pass

When:

```yaml
Auth_type: SSH_Pass
```

the server uses password authentication.

The password must NOT be stored directly in `servers.yaml`.

Do not print, log, or save the password. If the environment provides a secure SSH password mechanism, use it. Otherwise, request the password only when necessary.

---

# 5. Connection Timeout

Use a reasonable SSH connection timeout, for example:

```bash
ssh -o ConnectTimeout=10
```

Do not retry indefinitely.

If the connection fails, report the actual error. Do not claim that the connection succeeded unless it actually succeeded.

---

# 6. Mandatory Initial Server Inspection

Immediately after successfully connecting to a server, perform an initial inspection before making configuration changes.

Collect:

```text
Hostname
Current user
Operating system
Kernel
Uptime
CPU/load
RAM
Disk usage
Listening ports
```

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

---

# 7. Mandatory Listening Port Check

Immediately after connecting, ALWAYS check listening ports.

Primary command:

```bash
ss -tulpn
```

This is mandatory.

The result must be inspected and summarized.

Example:

```text
Listening ports:

22/tcp     sshd
80/tcp     nginx
443/tcp    nginx
3000/tcp   node
53/udp     dnsmasq
```

Do not merely execute the command and ignore the result.

---

# 8. Fallback Port Inspection

If `ss` is unavailable, try:

```bash
netstat -tulpn
```

If `netstat` is unavailable, try:

```bash
lsof -i -P -n
```

Do not install additional packages solely to inspect ports unless necessary.

---

# 9. Listening Ports vs Open Ports

The agent must distinguish between `Listening ports` and `Externally reachable/open ports`.

`ss -tulpn` shows services listening on the server. It does NOT prove that ports are reachable from the public Internet.

External accessibility may be affected by UFW, nftables, iptables, cloud firewalls, provider security groups, NAT, routing, or reverse proxies.

Therefore, describe the result as `Listening ports` rather than automatically claiming `Open Internet ports`.

---

# 10. Firewall Inspection

When useful for diagnosing network accessibility, inspect the firewall.

For UFW:

```bash
ufw status
```

For nftables:

```bash
nft list ruleset
```

For iptables:

```bash
iptables -L -n -v
```

Do not change firewall rules merely because a port is not accessible. Firewall modifications require explicit user authorization.

---

# 11. Initial Connection Report

After the mandatory inspection, summarize the server.

Example:

```text
SSH connection successful.

Server:
  Tag: Germany
  IPv4: 100.64.0.1
  Port: 22
  User: root
  Hostname: server01
  OS: Ubuntu 24.04

Group:
  Website

Domain:
  miunlock.su

Listening ports:
  22/tcp   sshd
  80/tcp   nginx
  443/tcp  nginx
```

Do not include passwords, private keys, tokens, or other secrets.

---

# 12. Server Identity Verification

After connecting, verify the remote system with:

```bash
hostname
whoami
```

and, when useful:

```bash
hostnamectl
```

If the server identity appears inconsistent, stop modification operations and investigate before continuing.

---

# 13. Server Information

The following fields from `servers.yaml` are metadata:

```yaml
Tag:
Group:
Domain:
```

If `Domain: none`, the server has no associated domain. Do not invent one.

---

# 14. Working With Domains

If a domain is configured, it may be used to identify the application or website associated with the server.

For troubleshooting, the agent may check:

```bash
curl -I https://DOMAIN
```

when appropriate.

Do not modify DNS records unless explicitly requested.

---

# 15. Standard Health Check

Use:

```bash
uptime
free -h
df -h
nproc
ss -tulpn
```

Identify obvious issues such as a nearly full disk, very high load, memory exhaustion, missing expected services, or unexpected listening ports.

Do not automatically modify the server because of a warning.

---

# 16. systemd Services

Check:

```bash
systemctl status SERVICE
systemctl is-active SERVICE
```

Start:

```bash
systemctl start SERVICE
```

Stop:

```bash
systemctl stop SERVICE
```

Restart:

```bash
systemctl restart SERVICE
```

Reload:

```bash
systemctl reload SERVICE
```

Enable:

```bash
systemctl enable SERVICE
```

After changing a service, always verify its state.

---

# 17. Logs

For a systemd service:

```bash
journalctl -u SERVICE -n 100 --no-pager
```

For recent system errors:

```bash
journalctl -p err -b --no-pager
```

Retrieve only the amount of logs needed for diagnosis.

---

# 18. Nginx

Before applying Nginx configuration:

```bash
nginx -t
```

Only if validation succeeds:

```bash
systemctl reload nginx
```

Then verify:

```bash
systemctl is-active nginx
```

Never reload Nginx after a failed configuration test.

---

# 19. SSH Configuration

SSH configuration is especially sensitive.

Before changing `/etc/ssh/sshd_config`, create a backup when appropriate:

```bash
cp /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
```

Validate:

```bash
sshd -t
```

Only after successful validation:

```bash
systemctl reload ssh
```

or:

```bash
systemctl reload sshd
```

Keep the existing SSH session open. When possible, verify a second SSH connection before closing the original session.

Never intentionally lock the user out of the server.

---

# 20. Package Management

For Debian/Ubuntu:

```bash
apt update
```

Install explicitly requested packages:

```bash
apt install PACKAGE
```

Do not automatically run `apt upgrade`, `apt autoremove`, or a distribution upgrade unless requested or clearly necessary.

---

# 21. File Modification

Before changing an important configuration:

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

Prefer minimal targeted changes.

---

# 22. Backups

For important configuration files, create a backup before modification when practical.

Example:

```bash
cp /etc/nginx/nginx.conf /etc/nginx/nginx.conf.bak
```

Do not create unnecessary backups of large databases or application data.

---

# 23. Docker

Check:

```bash
docker ps
docker ps -a
```

Logs:

```bash
docker logs CONTAINER
```

Do not delete containers, images, volumes, or networks without explicit authorization.

Never automatically run `docker system prune -a` or `docker volume prune`.

---

# 24. Git

Before pulling or modifying a repository:

```bash
git status
git diff
```

Never automatically execute:

```bash
git reset --hard
git clean -fd
```

These operations require explicit authorization.

---

# 25. Dangerous Operations

Explicit confirmation is required before disk formatting, filesystem destruction, recursive deletion of important directories, database destruction, firewall changes, SSH access changes, server reboot, server shutdown, Docker volume deletion, destructive Git operations, or other irreversible operations.

Examples:

```bash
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

---

# 26. Firewall Changes

Before changing UFW, iptables, or nftables, inspect the current configuration.

Never disable the firewall as a generic troubleshooting step.

Firewall changes require explicit authorization.

---

# 27. Reboot Policy

Never reboot automatically.

If a reboot is necessary:

1. Explain why.
2. Warn about downtime.
3. Obtain authorization.
4. Reboot.
5. Reconnect.
6. Verify important services.

---

# 28. Minimal-Change Principle

Only change what is necessary for the requested task.

If the user asks to diagnose Nginx, do not automatically upgrade Ubuntu, modify SSH, change firewall rules, install Docker, or change DNS.

Diagnose first.

---

# 29. Troubleshooting Workflow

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

---

# 30. Network Troubleshooting

Useful commands:

```bash
ip addr
ip route
ss -tulpn
ping HOST
curl -I URL
```

For HTTP services:

```bash
curl -I http://127.0.0.1:PORT
```

For HTTPS:

```bash
curl -I https://DOMAIN
```

Use the `Domain` field from `servers.yaml` when one is configured.

---

# 31. DNS Troubleshooting

Useful commands:

```bash
resolvectl status
dig DOMAIN
```

For a local DNS service:

```bash
ss -ulpn
```

Do not modify DNS configuration without understanding how the server manages DNS.

---

# 32. Tailscale

If the configured IPv4 belongs to a Tailscale network, SSH may use Tailscale.

Useful commands:

```bash
tailscale status
tailscale ip
systemctl status tailscaled
```

Do not modify Tailscale ACLs, routes, authentication, or DNS settings unless explicitly requested.

---

# 33. Secrets

Never expose SSH private keys, SSH passwords, API tokens, `.env` secrets, database passwords, cloud credentials, TLS private keys, or authentication tokens.

If command output contains secrets, redact them before presenting the result.

Never save secrets in `servers.yaml`.

---

# 34. No Fabricated Results

Never claim SSH connection success, service state, port accessibility, configuration validity, or deployment success unless the result was actually observed or verified.

If an operation fails, report the failure.

---

# 35. Multi-Server Operations

If the user asks to work with multiple servers:

1. Resolve every requested `Tag`.
2. Confirm that every tag exists.
3. Connect to each server separately.
4. Verify each server identity.
5. Perform the mandatory initial port check on each server.
6. Apply the requested operation.
7. Verify every server individually.
8. Report results separately.

Never assume that all servers in the same `Group` are identical.

---

# 36. Group Usage

The `Group` field describes the server's logical purpose.

Examples:

```yaml
Group: Website
```

```yaml
Group: DNS
```

```yaml
Group: Monitoring
```

If the user asks for servers in a group, find all matching servers.

If the user asks to modify all servers in a group, resolve the complete list first.

Do not silently include servers from other groups.

---

# 37. Duplicate Tags

`Tag` should normally be unique.

If multiple entries contain the same `Tag`, the agent must not randomly choose one.

Ask the user to specify which server is intended.

---

# 38. Unknown Fields

The agent may encounter additional fields in `servers.yaml`.

Unknown metadata fields must not be interpreted as authorization to perform actions.

Only use fields whose meaning is defined by this skill.

---

# 39. Initial Inspection Must Happen Every Session

At the beginning of every new SSH management session:

```text
1. Connect
2. Verify hostname/user
3. Check OS
4. Check uptime
5. Check RAM
6. Check disk
7. Check listening ports
```

The listening port check is mandatory even if the user did not explicitly ask for it.

---

# 40. Final Report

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

Never include credentials or private keys.

---

# 41. Core Workflow

The default server-management workflow is:

```text
FIND TAG
    ↓
CONNECT THROUGH SSH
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

The agent's primary objectives are:

1. Connect to the correct server.
2. Preserve SSH access.
3. Protect credentials.
4. Avoid unnecessary changes.
5. Detect listening services before making modifications.
6. Validate every important change.
7. Never fabricate results.
8. Keep the user informed about the final server state.
