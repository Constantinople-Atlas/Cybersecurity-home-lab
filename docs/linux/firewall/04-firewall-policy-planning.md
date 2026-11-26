# Phase 4 — Lesson 4: Planning a Host Firewall Policy

## Objective
Create a least-privilege policy before applying firewall changes.

## Agreed policy

| Direction | Policy | Reason |
|---|---|---|
| Incoming | Deny by default | Reduce unsolicited access |
| Outgoing | Allow by default | Support normal VM activity |
| Forwarded | Deny/disabled | This VM is not intended to route traffic |
| SSH | Allow guest TCP 22 | Preserve administration |
| IP versions | IPv4 and IPv6 | Apply deliberate protection to both |

## Host port versus guest port
The Windows host connects to `127.0.0.1:2222`. VirtualBox NAT forwards host TCP 2222 to guest TCP 22. UFW runs inside Ubuntu, so its SSH rule correctly allows **guest port 22**, not the host-side forwarding port 2222.

## Why order matters
With incoming traffic denied by default, the SSH permission must be installed before enabling enforcement. Otherwise, new remote SSH connections may be blocked.

## Approval and change control
The user explicitly approved the SSH rule and UFW activation before either firewall-changing command was executed. No changes were made merely because a plan was discussed.
