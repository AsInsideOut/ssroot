# SSRoot

SSH server management skill for Antigravity.

## Files

- `skill.md` — instructions and safety rules for SSH server management.
- `servers.yaml` — server inventory and connection metadata.

## Server identification

Servers are identified by their `Tag`.

Example:

```text
Connect to Germany through SSH
```

The agent resolves `Germany` through `servers.yaml`.

## Mandatory initial inspection

After every new SSH management session, the agent verifies the server identity and collects basic system information. It also checks listening TCP/UDP ports using:

```bash
ss -tulpn
```

The skill distinguishes listening ports from ports that are externally reachable through the Internet.

## Security

Do not store passwords or private SSH key contents in `servers.yaml`. Destructive operations and potentially disruptive firewall/SSH changes require explicit authorization.
