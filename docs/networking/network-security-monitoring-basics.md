# Network Security Monitoring Basics

## 1. Lab Environment

This document records a practical introduction to Linux network security monitoring using the Ubuntu Server virtual machine.

### 1.1 Environment details

| Item | Configuration |
| :--- | :--- |
| **Host operating system** | Windows 10 Pro 22H2 |
| **Virtualisation platform** | Oracle VirtualBox |
| **Guest operating system** | Ubuntu Server 24.04.5 LTS |
| **Hostname** | `lab-base` |
| **Linux account** | `atlas_admin` |
| **Network interface** | `enp0s3` |
| **VM IPv4 address** | `10.0.2.15` |
| **VirtualBox networking** | NAT |
| **SSH service** | TCP port `22` |
| **Monitoring scope** | Read-only network and security monitoring |

The VM uses VirtualBox NAT networking. Its guest-side network observations must therefore be interpreted in the context of the virtual network rather than as if the VM were directly connected to the physical LAN.

The address `10.0.2.2` appeared as the remote endpoint in several SSH records. This is consistent with the VirtualBox NAT gateway address visible to the guest. It should not automatically be treated as the original physical-network address of the Windows host.

### 1.2 Scope and safety

The purpose of this practical was to observe network activity, inspect active connections, examine listening services, review firewall state and correlate authentication records.

The following restrictions were observed:
- No firewall configuration was changed.
- No SSH configuration was changed.
- No account settings were changed.
- No services were disabled or stopped.
- No security controls were weakened.
- Commands were used for inspection and evidence collection.

This was an observational exercise, not a firewall-hardening exercise or penetration test.

---

## 2. Network Interface Monitoring

### 2.1 Purpose

A network interface maintains counters that record traffic passing through it.

These counters help an administrator understand whether an interface is transmitting and receiving data and whether the kernel has recorded certain network errors or packet drops.

They do not identify the applications or remote systems responsible for the traffic.

### 2.2 Initial inspection

* **Command:**
  ```bash
  ip -s link show enp0s3
  ```

* **Explanation:**
  - `ip` is the Linux utility for inspecting and managing network interfaces, addresses and routes.
  - `-s` requests interface statistics.
  - `link` specifies that the command should display link-layer information.
  - `show` requests the current information.
  - `enp0s3` identifies the interface being inspected.

This command is read-only.

### 2.3 Initial observed output
```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:28:02:80 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast
      80459691  286741      0       0       0     258
    TX:  bytes packets errors dropped carrier collsns
      16622643  149616      0       0       0       0
```

### 2.4 Understanding the interface information

The interface name is `enp0s3`.

The flags include:
- `BROADCAST`: the interface supports broadcast traffic.
- `MULTICAST`: the interface supports multicast traffic.
- `UP`: the interface is administratively enabled.
- `LOWER_UP`: the underlying link is operational.

The interface has an MTU of 1500 bytes.

The MAC address is:
```text
08:00:27:28:02:80
```
This address is consistent with a VirtualBox virtual network adapter.

The statistics are divided into two directions:

#### RX — Received traffic
- `bytes`: total received bytes.
- `packets`: total received packets.
- `errors`: receive errors recorded by the interface.
- `dropped`: received packets dropped.
- `missed`: packets missed by the device or receive processing.
- `mcast`: received multicast packets.

#### TX — Transmitted traffic
- `bytes`: total transmitted bytes.
- `packets`: total transmitted packets.
- `errors`: transmission errors.
- `dropped`: transmitted packets dropped.
- `carrier`: carrier-related transmission errors.
- `collsns`: collisions.

These are cumulative counters, not measurements of traffic speed.

### 2.5 Generating controlled network activity

To observe whether the counters changed, a small connectivity test was performed.

* **Command:**
  ```bash
  ping -c 4 1.1.1.1
  ```

* **Explanation:**
  - `ping` sends ICMP Echo Requests to a destination.
  - `-c 4` limits the test to four requests.
  - `1.1.1.1` is the destination IPv4 address.

* **Observed result:**
  ```text
  4 packets transmitted, 4 received, 0% packet loss, time 3059ms
  rtt min/avg/max/mdev = 158.194/172.079/186.469/11.706 ms
  ```

All four requests received replies. The reported packet loss was zero percent, and the average round-trip time was approximately 172 milliseconds.

### 2.6 Second interface inspection

After the connectivity test, the interface counters were inspected again.

* **Command:**
  ```bash
  ip -s link show enp0s3
  ```

* **Second observed output:**
  ```text
  2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
      link/ether 08:00:27:28:02:80 brd ff:ff:ff:ff:ff:ff
      RX:  bytes packets errors dropped  missed   mcast
        80540427  287814      0       0       0     258
      TX:  bytes packets errors dropped carrier collsns
        16673295  150166      0       0       0       0
  ```

### 2.7 Counter comparison

| Counter | Before | After | Increase |
| :--- | :--- | :--- | :--- |
| **RX bytes** | 80,459,691 | 80,540,427 | 80,736 |
| **RX packets** | 286,741 | 287,814 | 1,073 |
| **TX bytes** | 16,622,643 | 16,673,295 | 50,652 |
| **TX packets** | 149,616 | 150,166 | 550 |
| **RX errors** | 0 | 0 | 0 |
| **RX dropped** | 0 | 0 | 0 |
| **TX carrier errors** | 0 | 0 | 0 |

### 2.8 Interpretation

The counters increased in both directions. This is consistent with network activity occurring during the measurement interval. However, the increase cannot be attributed exclusively to the four ping requests and replies.

Other traffic could have contributed, including:
- SSH session traffic.
- DNS requests and responses.
- Background operating-system activity.
- Other network communications occurring during the measurement interval.

The error and dropped-packet counters remained at zero. This means that no errors or drops were recorded in those particular counters during the observed interval. It does not prove that every packet was delivered successfully or that all network traffic was benign.

> **Security lesson:** Network counters provide useful baseline information, but they cannot independently identify suspicious applications, destinations or traffic contents.

---

## 3. Monitoring Active Network Connections

### 3.1 Purpose

An active connection can reveal communication between the VM and another endpoint.

An analyst should examine:
- The protocol.
- The connection state.
- The local address and port.
- The peer address and port.
- The process associated with the socket.

This information helps establish which services are communicating and where their traffic is directed.

### 3.2 Command
```bash
sudo ss -tunp
```

### 3.3 Explanation
`ss` displays socket information.

Options:
- `-t`: display TCP sockets.
- `-u`: display UDP sockets.
- `-n`: display numeric addresses and port numbers rather than resolving names.
- `-p`: display associated process information.
- `sudo`: provides elevated access to process information that may otherwise be restricted.

### 3.4 Actual observed output
```text
Netid               State               Recv-Q               Send-Q                             Local Address:Port                             Peer Address:Port               Process
tcp                 ESTAB               0                    0                                      10.0.2.15:22                                   10.0.2.2:55454               users:(("sshd",pid=10215,fd=4),("sshd",pid=10135,fd=4))
```

### 3.5 Interpretation

| Field | Observed value | Meaning |
| :--- | :--- | :--- |
| **Protocol** | TCP | Connection-oriented transport protocol |
| **State** | ESTAB | Established connection |
| **Local address** | `10.0.2.15` | Ubuntu VM |
| **Local port** | `22` | SSH server port |
| **Peer address** | `10.0.2.2` | Remote endpoint visible to Ubuntu |
| **Peer port** | `55454` | Temporary remote-side port |
| **Process** | `sshd` | OpenSSH server process |

Two process entries were displayed:
- PID `10215`
- PID `10135`

Multiple `sshd` process entries associated with a socket do not necessarily indicate two independent SSH connections. OpenSSH uses multiple processes and inherited socket descriptors as part of its connection-handling architecture.

The output showed one established TCP connection. The peer address `10.0.2.2` is consistent with the VirtualBox NAT gateway.

### 3.6 Security interpretation

An established connection is not automatically suspicious. For example, an SSH connection is expected when an administrator remotely accesses the VM.

An unfamiliar connection should be investigated by examining:
1. Its protocol and state.
2. Its local and remote endpoints.
3. The process associated with the socket.
4. The process executable and ownership, where available.
5. Relevant service and authentication logs.
6. Whether the connection matches an expected administrative or operating-system activity.

A connection should not be blocked solely because its port number or destination is unfamiliar.

> **Security lesson:** Process, socket and log information should be correlated before deciding whether a connection is legitimate or suspicious.

---

## 4. Monitoring Listening Services

### 4.1 Purpose

A listening socket represents a service waiting for incoming network communication. Monitoring listening sockets helps identify services that accept connections or provide network functionality.

A listening service deserves attention because an unnecessarily exposed service can increase the system's attack surface. However, a listening socket does not automatically mean that the service is reachable from every network.

### 4.2 Command
```bash
sudo ss -lntup
```

### 4.3 Explanation
- `sudo`: provides access to additional process information.
- `ss`: displays socket information.
- `-l`: displays listening sockets.
- `-n`: displays numeric addresses and port numbers.
- `-t`: displays TCP sockets.
- `-u`: displays UDP sockets.
- `-p`: displays associated processes.

### 4.4 Actual observed output
```text
Netid         State          Recv-Q         Send-Q                    Local Address:Port                   Peer Address:Port         Process
udp           UNCONN         0              0                            127.0.0.54:53                          0.0.0.0:*             users:(("systemd-resolve",pid=8732,fd=16))
udp           UNCONN         0              0                         127.0.0.53%lo:53                          0.0.0.0:*             users:(("systemd-resolve",pid=8732,fd=14))
udp           UNCONN         0              0                      10.0.2.15%enp0s3:68                          0.0.0.0:*             users:(("systemd-network",pid=8783,fd=23))
tcp           LISTEN         0              4096                         127.0.0.54:53                          0.0.0.0:*             users:(("systemd-resolve",pid=8732,fd=17))
tcp           LISTEN         0              4096                      127.0.0.53%lo:53                          0.0.0.0:*             users:(("systemd-resolve",pid=8732,fd=15))
tcp           LISTEN         0              4096                            0.0.0.0:22                          0.0.0.0:*             users:(("sshd",pid=8753,fd=3),("systemd",pid=1,fd=76))
tcp           LISTEN         0              4096                               [::]:22                             [::]:*             users:(("sshd",pid=8753,fd=4),("systemd",pid=1,fd=77))
```

### 4.5 Services identified

| Service | Protocol | Port | Listening address |
| :--- | :--- | :--- | :--- |
| **Local DNS resolver** | UDP | 53 | `127.0.0.53` |
| **Local DNS resolver** | UDP | 53 | `127.0.0.54` |
| **DHCP client** | UDP | 68 | `10.0.2.15` |
| **Local DNS resolver** | TCP | 53 | `127.0.0.53` |
| **Local DNS resolver** | TCP | 53 | `127.0.0.54` |
| **SSH** | TCP | 22 | `0.0.0.0` |
| **SSH** | TCP | 22 | `[::]` |

### 4.6 Understanding the listening addresses

#### `127.0.0.53` and `127.0.0.54`
These are loopback addresses used by the local DNS resolver. Loopback addresses refer to the local system. They are not ordinary addresses for accepting connections from other machines on the network. The `%lo` notation identifies the loopback interface.

#### `10.0.2.15`
This is the VM's IPv4 address. The DHCP-related UDP socket was bound to this address on interface `enp0s3`.

#### `0.0.0.0:22`
The IPv4 wildcard address means SSH is listening on all available IPv4 interfaces.

#### `[::]:22`
The IPv6 wildcard address means SSH is listening on the IPv6 wildcard address.

The displayed output does not by itself establish whether IPv4 and IPv6 traffic can reach the service from a particular external network. Actual accessibility depends on routing, network address translation, firewall rules and other network controls.

### 4.7 Security interpretation

The SSH service was listening on all IPv4 and IPv6 interfaces. That is an important observation because the service is not restricted to a single loopback address.

However, the VM was using VirtualBox NAT. The guest's listening address alone does not establish that the SSH service is publicly reachable. The host's NAT forwarding configuration and other network controls influence external reachability.

> **Security lesson:** Always distinguish between a service listening on an interface and a service being reachable through the surrounding network.

---

## 5. Firewall Inspection

### 5.1 Purpose

A firewall controls network traffic according to configured rules and policies. Inspecting firewall state helps an analyst understand which filtering controls are visible on the system.

This section records the observed state of several Linux firewall interfaces. All commands were read-only inspections. No firewall configuration was changed.

### 5.2 UFW status
* **Command:**
  ```bash
  sudo ufw status verbose
  ```
* **Actual output:**
  ```text
  Status: inactive
  ```
* **Interpretation:** UFW reported that it was inactive at the time of inspection. This means UFW was not enforcing its configured rules through its normal active state. It does not prove that every other filtering mechanism was absent.

### 5.3 nftables ruleset
* **Command:**
  ```bash
  sudo nft list ruleset
  ```
* **Actual result:** The command returned to the shell prompt without displaying any rules or an error.
* **Interpretation:** No rules were displayed in the loaded nftables ruleset. This is a narrower conclusion than saying that every possible network-filtering mechanism was absent.

### 5.4 IPv4 iptables policies
* **Command:**
  ```bash
  sudo iptables -S
  ```
* **Actual output:**
  ```text
  -P INPUT ACCEPT
  -P FORWARD ACCEPT
  -P OUTPUT ACCEPT
  ```
* **Interpretation:**

| Chain | Policy | Meaning |
| :--- | :--- | :--- |
| **INPUT** | ACCEPT | Incoming packets accepted by default |
| **FORWARD** | ACCEPT | Forwarded packets accepted by default |
| **OUTPUT** | ACCEPT | Outgoing packets accepted by default |

No additional rules were displayed by this command. The three policies indicate permissive default handling for the displayed built-in chains.

### 5.5 IPv6 ip6tables policies
* **Command:**
  ```bash
  sudo ip6tables -S
  ```
* **Actual output:**
  ```text
  -P INPUT ACCEPT
  -P FORWARD ACCEPT
  -P OUTPUT ACCEPT
  ```
The IPv6 default policies were also `ACCEPT`. No additional rules were displayed by this command.

### 5.6 Firewall assessment

The combined observations were:
- UFW reported inactive.
- `nft list ruleset` displayed no rules.
- IPv4 iptables showed `ACCEPT` policies.
- IPv6 ip6tables showed `ACCEPT` policies.
- No additional rules were displayed by the two iptables commands.

These observations indicate that the inspected guest firewall interfaces did not show restrictive policies at the time of the practical. They should not be interpreted as a complete audit of every possible filtering mechanism. The results also do not establish the absence of network filtering outside the guest operating system.

### 5.7 VirtualBox NAT and network boundaries

VirtualBox NAT provides a separate virtual networking boundary between the guest and the host's external network. It can affect which incoming connections can reach the guest. However, NAT should not be treated as a replacement for a properly configured guest firewall.

A system can benefit from defence in depth:
1. Appropriate guest firewall rules.
2. Restricted listening services.
3. Secure authentication.
4. Appropriate host and virtual-network controls.
5. Monitoring and log review.

### 5.8 Security decision

No firewall changes were made during this monitoring exercise. Before exposing the VM beyond its current NAT arrangement, a separate firewall-hardening practical should be completed. That practical must include a recovery plan so that SSH access is not accidentally lost.

---

## 6. SSH Authentication Monitoring

### 6.1 Purpose

SSH authentication records help administrators identify successful and unsuccessful remote login attempts.

They can provide evidence about:
- Which account was targeted.
- Whether authentication succeeded.
- Which authentication method was used.
- The remote address visible to the server.
- When the session was opened or closed.

A failed login is an observable event, but it is not automatically evidence of compromise.

### 6.2 Inspecting SSH events from the last hour
* **Command:**
  ```bash
  sudo journalctl -u ssh --since "1 hour ago" --no-pager
  ```
* **Actual output:**
  ```text
  -- No entries --
  ```
* **Interpretation:** No matching SSH service journal entries were returned for the requested time range. This does not mean SSH was stopped. It also does not prove that no authentication-related activity occurred outside the queried journal scope.

### 6.3 Inspecting SSH events from the last 24 hours
* **Command:**
  ```bash
  sudo journalctl -u ssh --since "24 hours ago" --no-pager
  ```
* **Actual output:**
  ```text
  Nov 05 18:06:58 lab-base sshd[9751]: Accepted publickey for atlas_admin from 10.0.2.2 port 49687 ssh2: ED25519 SHA256:VZXkkZwcvxYIbP0VkRvZpU/j/22pfLBRICytAwj2cQE
  Nov 05 18:06:58 lab-base sshd[9751]: pam_unix(sshd:session): session opened for user atlas_admin(uid=1000) by atlas_admin(uid=0)
  Nov 06 09:02:20 lab-base sshd[10135]: Accepted publickey for atlas_admin from 10.0.2.2 port 55454 ssh2: ED25519 SHA256:VZXkkZwcvxYIbP0VkRvZpU/j/22pfLBRICytAwj2cQE
  Nov 06 09:02:20 lab-base sshd[10135]: pam_unix(sshd:session): session opened for user atlas_admin(uid=1000) by atlas_admin(uid=0)
  ```

### 6.4 Interpretation

Two successful public-key authentication events were recorded.

Both involved:
- Account: `atlas_admin`
- Remote address visible to the guest: `10.0.2.2`
- Authentication method: ED25519 public key
- SSH protocol: SSH2

Both successful authentication events were followed by PAM session-open records.

The same ED25519 key fingerprint appeared in both events:
```text
SHA256:VZXkkZwcvxYIbP0VkRvZpU/j/22pfLBRICytAwj2cQE
```
A key fingerprint is a compact identifier for a public key. It is useful for comparing authentication records without displaying the private key. The fingerprint is not the private key and does not reveal the private key's contents.

### 6.5 Inspecting SSH authentication events from the last seven days
* **Command:**
  ```bash
  sudo journalctl -u ssh --since "7 days ago" --no-pager | grep -E 'Failed password|Invalid user|Accepted publickey'
  ```
* **Actual output:**
  ```text
  Nov 05 08:47:32 lab-base sshd[7572]: Invalid user admin from 10.0.2.2 port 56139
  Nov 05 08:47:37 lab-base sshd[7599]: Invalid user admin from 10.0.2.2 port 56140
  Nov 05 08:48:08 lab-base sshd[7731]: Invalid user admin from 10.0.2.2 port 56143
  Nov 05 08:49:36 lab-base sshd[8340]: Accepted publickey for atlas_admin from 10.0.2.2 port 56153 ssh2: ED25519 SHA256:VZXkkZwcvxYIbP0VkRvZpU/j/22pfLBRICytAwj2cQE
  Nov 05 18:06:58 lab-base sshd[9751]: Accepted publickey for atlas_admin from 10.0.2.2 port 49687 ssh2: ED25519 SHA256:VZXkkZwcvxYIbP0VkRvZpU/j/22pfLBRICytAwj2cQE
  Nov 06 09:02:20 lab-base sshd[10135]: Accepted publickey for atlas_admin from 10.0.2.2 port 55454 ssh2: ED25519 SHA256:VZXkkZwcvxYIbP0VkRvZpU/j/22pfLBRICytAwj2cQE
  ```

### 6.6 Important context: controlled invalid username attempts

The three invalid `admin` username attempts were intentionally generated by the lab operator as part of the practical. They were not unexplained external login attempts. This context matters when interpreting the logs.

The records show that the SSH server received authentication attempts for a username that was not a valid account. They demonstrate how SSH records invalid usernames and how an analyst can identify those events. The three attempts occurred between 08:47 and 08:48 on November 5. They were followed by a successful public-key login for `atlas_admin` at 08:49:36.

The successful login does not mean the invalid username attempts succeeded. They are separate events.

### 6.7 Evidence summary

| Event type | Count | Interpretation |
| :--- | :--- | :--- |
| **Invalid username "admin"** | 3 | Intentionally generated lab tests |
| **Successful public-key authentication** | 3 | Successful logins for `atlas_admin` |

All six records showed the remote address `10.0.2.2`. This address is consistent with the VirtualBox NAT gateway as seen by the guest. The guest-side logs alone cannot establish the original client address behind that gateway.

### 6.8 Security lesson

Authentication logs must be interpreted with operational context. A failed login may result from:
- A mistyped username.
- An administrator testing authentication behaviour.
- An automated service using an incorrect account.
- A legitimate user making a mistake.
- An unauthorised attempt.

The event must be investigated before its significance is determined.

---

## 7. Successful Login History

### 7.1 Purpose

Linux maintains login accounting records that can be examined to understand historical successful login sessions. The `last` command reads these records and displays session information.

### 7.2 Command
```bash
last -ai | head -10
```

### 7.3 Explanation
- `last` displays login history.
- `-a` places the remote hostname or address at the end of each output line.
- `-i` displays numeric IP addresses.
- `|` pipes the results to another command.
- `head -10` displays the first ten lines.

### 7.4 Actual output
```text
atlas_ad pts/0        Fri Nov  6 09:02   still logged in    10.0.2.2
atlas_ad pts/1        Thu Nov  5 18:06 - 18:12  (00:05)     10.0.2.2
atlas_ad pts/0        Thu Nov  5 08:49 - 18:31  (09:41)     10.0.2.2
atlas_ad pts/0        Fri Oct 30 08:40 - 17:28  (08:48)     10.0.2.2
atlas_ad pts/2        Thu Oct 29 16:11 - 18:24  (02:12)     10.0.2.2
atlas_ad pts/1        Thu Oct 29 11:33 - 16:25  (04:51)     10.0.2.2
atlas_ad pts/0        Thu Oct 29 09:19 - 18:24  (09:04)     10.0.2.2
atlas_ad pts/0        Tue Oct 27 14:19 - 16:24  (02:04)     10.0.2.2
atlas_ad pts/0        Fri Oct 23 20:14 - 20:51  (00:37)     10.0.2.2
atlas_ad pts/2        Fri Oct 23 18:29 - 20:16  (01:46)     10.0.2.2
```

### 7.5 Interpretation

The output includes several fields:

#### Username
`atlas_ad` is the shortened username displayed in the output. The actual Linux account is `atlas_admin`.

#### Terminal
- `pts/0`
- `pts/1`
- `pts/2`

These identify pseudo-terminal sessions. A pseudo-terminal is commonly associated with an interactive terminal session, including an SSH login.

#### Login time
The date and time indicate when the session began.

#### Session status
`still logged in` indicates that the accounting record has no recorded logout time. Other records show the start and end times and the calculated session duration.

#### Remote address
`10.0.2.2` is the address recorded for the remote endpoint.

### 7.6 Correlating successful login records

The November 5 and November 6 login records correspond to successful SSH authentication events found in the journal. This is an example of event correlation across different evidence sources.

The SSH journal provides authentication and session events, while `last` provides login-accounting history. Using both sources gives a more complete picture than relying on either one alone.

> **Security lesson:** Correlating authentication logs with login accounting records helps verify whether successful authentication events resulted in recorded user sessions.

---

## 8. Failed Login History

### 8.1 Purpose

The `lastb` command displays failed login accounting records. These records are commonly stored in `/var/log/btmp`. They can be useful when investigating unsuccessful login attempts.

### 8.2 Command
```bash
sudo lastb -ai | head -10
```

### 8.3 Explanation
- `sudo` provides the privileges required to read the failed-login accounting database.
- `lastb` displays failed login records.
- `-a` places the remote address at the end of the output line.
- `-i` displays numeric IP addresses.
- `|` pipes the output to another command.
- `head -10` limits the displayed output to ten lines.

### 8.4 Actual output
```text
admin    ssh:notty    Thu Nov  5 08:48 - 08:48  (00:00)     10.0.2.2
admin    ssh:notty    Thu Nov  5 08:47 - 08:47  (00:00)     10.0.2.2
admin    ssh:notty    Thu Nov  5 08:47 - 08:47  (00:00)     10.0.2.2

btmp begins Thu Nov  5 08:47:32 2026
```

### 8.5 Interpretation

Three failed login-accounting records were found for the username `admin`. The records correspond with the three invalid username events found in the SSH journal.

`ssh:notty` indicates that the records were associated with SSH authentication attempts without an established pseudo-terminal session. The `btmp begins` line indicates the beginning timestamp of the available failed-login accounting records.

### 8.6 Evidence correlation

| Evidence source | Finding |
| :--- | :--- |
| **SSH journal** | Three invalid `admin` attempts |
| **lastb** | Three failed login records |
| **SSH journal** | Three successful public-key logins |
| **last** | Corresponding successful login sessions |
| **Remote address** | `10.0.2.2` |

The two sources corroborate the three invalid username events. Because the attempts were intentionally generated during the lab, their presence is expected and does not establish malicious activity.

> **Security lesson:** Multiple evidence sources improve confidence in an investigation, but the analyst must also understand how the events were generated.

---

## 9. Inspecting Security Log Permissions

### 9.1 Purpose

Login accounting files contain information about user sessions and failed login attempts. Their permissions matter because unauthorised modification could affect the reliability of security investigations.

### 9.2 Command
```bash
ls -l /var/log/btmp /var/log/wtmp
```

### 9.3 Actual output
```text
-rw-rw---- 1 root utmp  1152 Nov  5 08:48 /var/log/btmp
-rw-rw-r-- 1 root utmp 14592 Nov  6 09:02 /var/log/wtmp
```

### 9.4 Interpretation

| File | Owner | Group | Permissions |
| :--- | :--- | :--- | :--- |
| `/var/log/btmp` | root | utmp | `-rw-rw----` |
| `/var/log/wtmp` | root | utmp | `-rw-rw-r--` |

#### Understanding the permission string
The first character indicates the file type:
- `-` means regular file.

The remaining nine characters represent permissions for:
1. The owner.
2. The group.
3. Other users.

#### `/var/log/btmp`
Permissions: `-rw-rw----`
- Owner `root`: read and write.
- Group `utmp`: read and write.
- Other users: no permissions.

#### `/var/log/wtmp`
Permissions: `-rw-rw-r--`
- Owner `root`: read and write.
- Group `utmp`: read and write.
- Other users: read only.

### 9.5 Security interpretation

The permissions restrict which users can read or modify the accounting files. Group membership is important when assessing access. A user who belongs to `utmp` may have permissions that an ordinary unprivileged user does not.

The output alone does not identify every account with access. That would require a separate inspection of group membership and any applicable access-control lists.

No permissions were changed during this practical.

> **Security lesson:** Protecting security records includes controlling who can read and modify them. Log integrity is important because investigations depend on trustworthy evidence.

---

## 10. Investigation Methodology

The practical introduced a repeatable approach to basic network security monitoring. An analyst should avoid jumping directly from an unfamiliar observation to a security conclusion.

A more reliable process is:

### Step 1: Establish the observation
Record exactly what was seen. Examples:
- An established TCP connection.
- A listening service.
- Increased interface traffic.
- An invalid username event.
- A failed login-accounting record.

Record timestamps and relevant command output where possible.

### Step 2: Identify the system context
Understand:
- The host and guest operating systems.
- The network interface.
- The IP address.
- The network mode.
- The intended services.
- The administrative access method.

A connection from a NAT gateway must be interpreted differently from a connection observed directly from a physical LAN address.

### Step 3: Identify the relevant process or service
Where possible, correlate a socket with its process using:
```bash
sudo ss -tunp
```
and:
```bash
sudo ss -lntup
```
Process identification helps distinguish expected operating-system activity from unknown applications.

### Step 4: Inspect relevant logs
Use the appropriate records for the event being investigated.
* For SSH authentication:
  ```bash
  sudo journalctl -u ssh --since "24 hours ago" --no-pager
  ```
* For successful login history:
  ```bash
  last -ai
  ```
* For failed login history:
  ```bash
  sudo lastb -ai
  ```

### Step 5: Correlate independent evidence
Compare records from different sources, such as:
- SSH journal authentication event.
- PAM session-open record.
- Successful login accounting record.
- Failed-login accounting record.

Matching timestamps and account information can strengthen an assessment.

### Step 6: Evaluate alternative explanations
Consider legitimate explanations such as:
- Administrator activity.
- Background system services.
- DNS resolution.
- Package-management activity.
- Expected network connections.
- Controlled tests performed during the lab.

Do not classify an event as malicious merely because it is unfamiliar.

### Step 7: State the conclusion and limitations
Separate:
- Confirmed observations.
- Evidence-supported interpretations.
- Unconfirmed explanations.
- Missing evidence.

This allows another analyst to understand and independently assess the conclusion.

---

## 11. Limitations of the Evidence

Monitoring commands provide snapshots of system activity. Their output is limited by the time, scope and privileges of the inspection.

### 11.1 Network counters
Interface counters are cumulative. They show how much traffic has passed through an interface but do not identify individual applications or destinations.

### 11.2 Socket inspection
A command such as `sudo ss -tunp` shows sockets that exist at the time of inspection. A short-lived connection may disappear before an analyst can inspect its associated process. An empty result does not prove that no connection existed earlier.

### 11.3 Listening sockets
A listening socket identifies a service waiting for traffic. It does not independently prove external reachability. Routing, NAT, firewall rules and other network controls must also be considered.

### 11.4 Firewall inspection
The commands in this practical inspected UFW, nftables, iptables and ip6tables. They did not constitute an exhaustive examination of every possible host, hypervisor or network-level filtering mechanism.

### 11.5 Authentication logs
A journal query is limited to the selected time range and matching service records. A lack of matching entries does not establish that no relevant event occurred elsewhere.

### 11.6 Login accounting
`last` and `lastb` rely on accounting records. Their output is useful for correlation, but an analyst should not treat a single accounting source as infallible.

### 11.7 Context and attribution
A remote address observed inside a NAT-connected VM may represent a translated or gateway-side endpoint. The guest-side address alone may not reveal the original machine behind the connection.

### 11.8 General lesson
No single command provides a complete security assessment. Reliable analysis comes from combining multiple observations, understanding their limitations and avoiding unsupported assumptions.

---

## 12. Important Security Concepts Learned

1. Network interface counters include all traffic passing through the interface.
2. Increased traffic does not automatically indicate an attack.
3. RX and TX statistics help establish a basic network baseline.
4. Active connections should be investigated by identifying their associated processes.
5. TCP connection states help describe the lifecycle of a connection.
6. Listening services are not necessarily reachable from every network.
7. IPv4 and IPv6 can have separate firewall policies.
8. An inactive UFW service does not establish that every network-filtering mechanism is absent.
9. VirtualBox NAT affects how guest-side remote addresses should be interpreted.
10. Authentication logs help identify successful and unsuccessful login attempts.
11. `last` displays successful login history.
12. `lastb` displays failed login history.
13. Comparing multiple evidence sources helps build a more reliable assessment.
14. An invalid username attempt is not proof of a successful compromise.
15. Security logs and their permissions are important evidence to protect.
16. A missing log entry does not prove an event never happened.
17. Analysts must distinguish observed facts from plausible explanations and confirmed findings.

---

## 13. Commands Reference

The following commands were used during the practical.

### Network interface monitoring
```bash
# Display interface statistics
ip -s link show enp0s3

# Generate four ICMP Echo Requests
ping -c 4 1.1.1.1
```

### Active connections and listening sockets
```bash
# Display active TCP and UDP sockets with process information
sudo ss -tunp

# Display listening TCP and UDP sockets with process information
sudo ss -lntup
```

### Firewall inspection
```bash
# Display UFW status
sudo ufw status verbose

# Display loaded nftables rules
sudo nft list ruleset

# Display IPv4 iptables chains and rules
sudo iptables -S

# Display IPv6 iptables chains and rules
sudo ip6tables -S
```

### SSH journal inspection
```bash
# SSH events from the last hour
sudo journalctl -u ssh --since "1 hour ago" --no-pager

# SSH events from the last 24 hours
sudo journalctl -u ssh --since "24 hours ago" --no-pager

# Filter selected SSH authentication events from the last seven days
sudo journalctl -u ssh --since "7 days ago" --no-pager | grep -E 'Failed password|Invalid user|Accepted publickey'
```

### Login history
```bash
# Display recent successful login history
last -ai | head -10

# Display recent failed login history
sudo lastb -ai | head -10
```

### Login accounting file permissions
```bash
# Inspect ownership, group and permissions
ls -l /var/log/btmp /var/log/wtmp
```

---

## 14. Final Assessment

The lab successfully completed a practical introduction to Linux network security monitoring.

### 14.1 Actual observations
The practical produced the following evidence:
- Successful external connectivity testing using ICMP.
- Increased network interface RX and TX counters.
- Zero recorded interface errors and drops in the compared snapshots.
- An established SSH TCP connection.
- DNS resolver listening sockets.
- A DHCP-related UDP socket.
- SSH listening on IPv4 and IPv6 wildcard addresses.
- UFW reported inactive.
- No nftables rules were displayed.
- Permissive default IPv4 and IPv6 iptables policies.
- Three intentionally generated invalid SSH username attempts.
- Three successful public-key SSH authentication events.
- Corroborating failed and successful login accounting records.
- Inspection of `/var/log/btmp` and `/var/log/wtmp` permissions.

### 14.2 Security assessment
The observations provided a useful baseline of the VM's network and authentication behaviour. The practical also demonstrated why context matters.

The three invalid username attempts were intentional tests. Without that context, an analyst might incorrectly describe them as unexplained external activity. Similarly, the SSH listener on wildcard addresses was an important exposure observation, but it did not prove that the service was publicly reachable through the VM's NAT arrangement.

The firewall inspections showed permissive policies in the inspected guest firewall interfaces. This should be considered before changing the VM's network exposure.

### 14.3 Follow-up: firewall hardening
Before exposing this VM beyond its current NAT arrangement, complete a separate firewall-hardening practical.

That exercise should include:
1. Reviewing the intended SSH access path.
2. Identifying which interfaces and services require access.
3. Planning appropriate firewall rules.
4. Understanding the consequences of restrictive default policies.
5. Preparing recovery procedures in case SSH access is interrupted.
6. Obtaining approval before applying configuration changes.
7. Applying changes in a controlled manner.
8. Verifying that intended access still works.
9. Inspecting the resulting firewall rules and service accessibility.

No firewall settings were changed during this monitoring lesson.

### 14.4 Overall lesson
Effective network security monitoring is not simply about collecting traffic or finding unfamiliar addresses.

It requires an analyst to:
- Understand the environment.
- Establish a baseline.
- Collect evidence.
- Identify processes and services.
- Correlate independent records.
- Investigate unusual observations.
- Recognise limitations.
- Make conclusions proportional to the available evidence.

This established the foundation for more advanced packet capture and network traffic analysis.

---

## 15. GitHub Portfolio Information

* **Document filename:** `network-security-monitoring-basics.md`
* **Repository path:** `docs/networking/network-security-monitoring-basics.md`
* **Repository:** [Cybersecurity-home-lab](https://github.com/Constantinople-Atlas/Cybersecurity-home-lab.git)
* **Branch:** `main`
* **Suggested commit message:** `Add network security monitoring documentation`

### Publication status
This document is prepared for portfolio review. It must remain uncommitted until the Phase 3 documentation has also been completed and reviewed. The Phase 2 and Phase 3 monitoring documents will then be committed and pushed together, as planned.
