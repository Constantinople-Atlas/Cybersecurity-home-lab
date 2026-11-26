# Phase 4 — Lesson 9: Security Assessment and Completion

## Objective
Consolidate the phase's security reasoning and record the completed assessment.

## Assessment result
The user completed the final 15-question objective assessment with **15/15 correct answers**.

The assessment covered:
- INPUT, OUTPUT, and FORWARD chains
- Netfilter, nftables, iptables, and UFW
- Default policies and explicit rules
- VirtualBox host-to-guest port forwarding
- Fresh SSH connection verification
- Reading UFW status
- The iptables-nft table-ownership warning
- Troubleshooting before rollback
- Disable versus reset
- Least privilege and defense in depth

## Security conclusions
1. Deny-by-default incoming policy reduces unnecessary exposure.
2. Only required services should be permitted inbound.
3. IPv4 and IPv6 both require deliberate policy.
4. SSH keys and disabled password authentication remain important even when a firewall is active.
5. A firewall does not replace software updates, account security, service hardening, or monitoring.
6. Recovery access should be confirmed before changing remote-access policy.
7. Avoid managing the same firewall tables with conflicting tools.
8. Verify the policy and test an actual connection.

## Final recorded state
- UFW active and enabled at startup
- Incoming: deny by default
- Outgoing: allow by default
- Routed: disabled
- SSH guest TCP 22 allowed for IPv4 and IPv6
- Fresh SSH connection succeeded
- VirtualBox console available for recovery

**Phase 4 — Linux Firewall Fundamentals and Secure Host Configuration: Completed.**

## Documentation integrity
The lesson files use actual command output retained in the learning record. Baseline findings are summarized where a complete transcript was not available; missing output is not invented.
