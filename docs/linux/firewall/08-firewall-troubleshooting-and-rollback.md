# Phase 4 — Lesson 8: Firewall Troubleshooting and Rollback

## Objective
Troubleshoot safely and understand the consequences of rollback commands.

## Suggested diagnostic order
If SSH access fails after a firewall change:

1. Confirm the target address and host-side forwarded port.
2. Confirm SSH is running and listening on the guest.
3. Check guest network configuration and connectivity.
4. Inspect UFW status and the relevant rule.
5. Review relevant logs if needed.
6. Use the VirtualBox console if remote access is unavailable.
7. Make the smallest correction supported by the evidence.
8. Test a new SSH connection.

## Rollback commands studied
These commands were discussed conceptually and **were not executed** during this phase.

### Disable enforcement

```bash
sudo ufw disable
```

Turns off UFW enforcement while retaining saved rules.

### Delete the SSH allow rule

```bash
sudo ufw delete allow OpenSSH
```

Removes the SSH permission. With incoming deny-by-default, new SSH connections may be blocked.

### Reset UFW

```bash
sudo ufw reset
```

Resets UFW's rules and configuration toward defaults. This is more destructive than disabling and should not be used casually.

## Safety rule
Diagnose first, then make the smallest necessary correction. A rollback must be planned and explicitly approved; do not change a working firewall simply to demonstrate a command.
