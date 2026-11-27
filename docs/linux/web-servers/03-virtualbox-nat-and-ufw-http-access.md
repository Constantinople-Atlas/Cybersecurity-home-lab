# VirtualBox NAT and UFW HTTP Access

## Lesson overview

This lesson records how the Nginx service running inside the Ubuntu guest was made reachable from the Windows host using VirtualBox NAT port forwarding and a narrowly scoped UFW rule.

## Learning objectives

- Explain host-to-guest NAT port forwarding.
- Identify the host and guest endpoints in a forwarding rule.
- Understand the source address seen by the guest.
- Create and interpret a source-restricted UFW HTTP allowance.
- Distinguish a listening service from a reachable service.

## Lab network details

| Component | Value |
|---|---|
| Windows host URL | `http://127.0.0.1:8080` |
| Host bind address | `127.0.0.1` |
| Host TCP port | `8080` |
| Ubuntu guest address | `10.0.2.15` |
| Guest TCP port | `80` |
| VirtualBox NAT gateway/source observed by guest | `10.0.2.2` |

## 1. Configure VirtualBox NAT forwarding

A VirtualBox NAT forwarding rule was added with these values:

| Setting | Value |
|---|---|
| Name | `Nginx-HTTP` |
| Protocol | TCP |
| Host IP | `127.0.0.1` |
| Host port | `8080` |
| Guest IP | `10.0.2.15` |
| Guest port | `80` |

The mapping is:

```text
Windows host 127.0.0.1:8080
        |
        | VirtualBox NAT port forwarding
        v
Ubuntu guest 10.0.2.15:80
        |
        v
Nginx
```

The existing SSH forwarding used host TCP port 2222 to guest TCP port 22.

The HTTP rule specified the guest IP explicitly. The SSH rule had a blank guest IP and still worked. Leaving the guest IP blank allows VirtualBox to use the guest address associated with that NAT context. An explicit guest IP makes the intended destination clear, but may need updating if the guest address changes.

The host bind address `127.0.0.1` is loopback. It allows the Windows host to access the forwarded service locally and is not the same as binding the host port to every host network interface.

## 2. Restrict HTTP access with UFW

Before the HTTP rule was added, UFW was active and allowed SSH.

The HTTP rule used was:

```bash
sudo ufw allow from 10.0.2.2 to any port 80 proto tcp
```

The verified UFW status included:

```text
Status: active

To                         Action      From
--                         ------      ----
OpenSSH                    ALLOW       Anywhere
80/tcp                     ALLOW       10.0.2.2
OpenSSH (v6)               ALLOW       Anywhere (v6)
```

The verbose status included:

```text
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp (OpenSSH)           ALLOW IN    Anywhere
80/tcp                     ALLOW IN    10.0.2.2
22/tcp (OpenSSH (v6))      ALLOW IN    Anywhere (v6)
```

### Understand the rule

- `allow` creates an allow rule.
- `from 10.0.2.2` limits the source address.
- `to any` applies to any local destination address on the guest.
- `port 80` selects the HTTP destination port.
- `proto tcp` restricts the rule to TCP.

The default incoming policy remained `deny`. The existing SSH allowance was retained.

## 3. Why the source address matters

The guest's Nginx access log showed browser requests arriving from `10.0.2.2`. That was the VirtualBox NAT gateway address visible to the guest for the forwarded traffic.

The firewall rule was based on the observed network path rather than assuming the source would be the Windows host's loopback address.

## 4. Test access from Windows

The user opened the following URL in the Windows browser:

```text
http://127.0.0.1:8080
```

The Nginx welcome page appeared successfully.

This confirmed the combined path:

1. Windows connected to host loopback TCP port 8080.
2. VirtualBox forwarded the connection to guest TCP port 80.
3. UFW permitted the forwarded source address.
4. Nginx handled the HTTP request and returned the page.

## Security considerations

- A host forwarding rule bound to `127.0.0.1` is limited to host-local access.
- UFW restricted guest HTTP access to the NAT gateway source address.
- Nginx listening on all guest interfaces does not by itself establish public reachability.
- Review the host firewall, guest firewall, NAT configuration, and any upstream network controls before exposing a service beyond an isolated lab.
- SSH remained allowed so that administration was not interrupted.

## Review questions

1. What does VirtualBox forward from the host to the guest?
2. Why does the browser use port 8080 while Nginx listens on port 80?
3. What source address did the guest observe for forwarded browser requests?
4. What does the UFW rule restrict?
5. Why is `127.0.0.1` significant in the host forwarding rule?
