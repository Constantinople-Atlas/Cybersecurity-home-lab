# Phase 4 — Lesson 1: Firewall Fundamentals

## Objective
Understand what a host firewall does, the basic packet decisions it makes, and why a firewall is one layer of system security.

## Core concepts
A firewall evaluates network traffic against rules and policies. Depending on the result, traffic may be accepted, dropped silently, or rejected with a response.

- **ACCEPT:** permit the packet.
- **DROP:** discard the packet without an explicit rejection response.
- **REJECT:** deny the packet and usually send a rejection response.

A firewall reduces network exposure. It does not replace secure service configuration, patching, account security, or monitoring.

## Stateful filtering
A stateful firewall uses connection tracking to recognize packets belonging to an existing connection. Rules commonly allow `ESTABLISHED` and `RELATED` traffic so replies to permitted connections can return without opening every port in both directions.

## Why default-deny incoming is useful
A deny-by-default incoming policy means unsolicited incoming traffic is not permitted unless a rule explicitly allows it. This follows the principle of least privilege: allow only the network access the host needs.

## Lab connection
The Ubuntu VM is a private VirtualBox NAT guest named `lab-base`. Its SSH service is needed for administration, but other unsolicited incoming services are not required by the agreed lab policy.

## Key takeaway
A firewall policy should be intentional and minimal. Do not open ports simply because a connection is inconvenient to troubleshoot.
