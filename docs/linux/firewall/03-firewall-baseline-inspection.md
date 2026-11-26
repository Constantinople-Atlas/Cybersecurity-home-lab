# Phase 4 — Lesson 3: Inspecting the Firewall Baseline

## Objective
Learn why the existing firewall must be inspected before any policy changes.

## Baseline findings recorded
Before UFW activation:

- UFW was installed but inactive.
- `/etc/ufw/ufw.conf` contained `ENABLED=no` and `LOGLEVEL=low`.
- UFW defaults were incoming `DROP`, outgoing `ACCEPT`, forwarded `DROP`.
- UFW IPv6 support was enabled (`IPV6=yes`).
- `iptables` used the `nf_tables` backend.
- The nftables service was inactive/dead and disabled at that time.
- The native `/etc/nftables.conf` contained a skeleton including `flush ruleset`.
- Before UFW activation, iptables filter policies were ACCEPT and no user filter rules were listed.
- SSH listened on guest TCP port 22.
- The OpenSSH UFW application profile specified `22/tcp`.
- Public-key SSH authentication was enabled and password authentication disabled.
- VirtualBox console recovery access had been confirmed.

## Saved configuration versus active state
A file existing on disk does not mean its rules are active. A service enabled at boot is not necessarily running now. Inspect the live firewall separately from saved configuration.

## Safety warning
The native nftables configuration contained `flush ruleset`. Loading such a file can remove the current ruleset. Do not casually apply, start, or reload it while UFW is managing the active firewall.

## Integrity note
This lesson's baseline is summarized from recorded findings. Where a complete raw terminal transcript was not retained, this document does not fabricate it.
