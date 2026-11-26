# Phase 4 — Lesson 7: Reviewing the Active Firewall Rules

## Objective
Understand how to verify the active rules and recognize ownership warnings.

## Command inspected

```bash
sudo nft list ruleset
```

The user supplied the post-activation ruleset output. It included:

```text
# Warning: table ip filter is managed by iptables-nft, do not touch!
```

## Recorded observations
- IPv4 INPUT base chain had `policy drop`.
- OUTPUT base chain had `policy accept`.
- FORWARD base chain had `policy drop`.
- UFW's user-input chain contained a TCP destination-port 22 accept rule.
- The IPv4 SSH rule counter showed 1 packet and 44 bytes.
- The IPv6 SSH rule was present; its counter showed 0 packets and 0 bytes at that inspection.
- UFW IPv4 and IPv6 supporting chains were loaded.
- The successful fresh SSH login was consistent with the permitted SSH rule.

## Meaning of the warning
The iptables-nft compatibility layer manages the indicated table. Do not manually edit that table while UFW is managing the firewall, because separate tools can conflict or overwrite one another's rules.

## Verification lesson
A useful verification combines:
1. Firewall manager status and policy
2. Inspection of active kernel rules
3. A real new connection test

Counters can provide evidence that a rule matched, but a zero counter does not automatically prove that the rule is incorrect; the relevant traffic may not have traversed it during the observation period.
