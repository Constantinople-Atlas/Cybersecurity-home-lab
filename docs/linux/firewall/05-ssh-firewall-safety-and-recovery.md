# Phase 4 — Lesson 5: SSH Firewall Safety and Recovery

## Objective
Protect remote administration while enabling a firewall and know how to recover if access fails.

## SSH configuration context
- Guest SSH listener: TCP 22
- VirtualBox host forwarding: TCP 2222 → guest TCP 22
- Public-key authentication: enabled
- Password authentication: disabled
- Recovery method: VirtualBox VM console

## Why allow SSH first?
An incoming default-DROP policy can block new SSH connections unless a matching allow rule exists. Installing the OpenSSH rule first reduces the risk of locking out remote administration.

## Fresh connection test
After UFW was enabled, the user created a fresh SSH connection from Windows and successfully logged in. This is stronger verification than relying only on an existing session: an established connection may continue even when new connections are blocked.

Command used:

```powershell
ssh -o IdentitiesOnly=yes -i "$HOME\.ssh\lab_base_ed25519" -p 2222 atlas_admin@127.0.0.1
```

## Recovery principle
If SSH fails, use the already-confirmed VirtualBox console. Diagnose the service, address, forwarding, network, and firewall state before changing policy. Do not immediately reset UFW or allow every port.
