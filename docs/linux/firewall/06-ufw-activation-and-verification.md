# Phase 4 — Lesson 6: UFW Activation and Verification

## Objective
Apply the approved policy and verify both firewall state and real SSH access.

## Change approval
The user explicitly approved these actions before execution.

### Add SSH permission

Command:

```bash
sudo ufw allow OpenSSH
```

Actual output captured:

```text
[sudo] password for atlas_admin:
Sorry, try again.
[sudo] password for atlas_admin:
Rules updated
Rules updated (v6)
```

The first sudo password attempt failed; the second succeeded. UFW added the rule for IPv4 and IPv6.

### Confirm the saved rule

Command:

```bash
sudo ufw show added
```

Actual output:

```text
Added user rules (see 'ufw status' for running firewall):
ufw allow OpenSSH
```

### Enable UFW

Command:

```bash
sudo ufw enable
```

Actual output:

```text
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```

The user confirmed the prompt.

## UFW status after activation

Command:

```bash
sudo ufw status verbose
```

Actual output:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
```

## Interpretation
UFW was active; incoming was denied by default; outgoing was allowed; forwarded traffic was disabled; SSH was allowed for IPv4 and IPv6. The user also successfully tested a fresh SSH connection.
