# Network Security Monitoring Basics

## 1. Lab Environment

* **Operating system:** Ubuntu Server 24.04.5 LTS
* **Hostname:** `lab-base`
* **Linux account:** `atlas_admin`
* **Network interface:** `enp0s3`
* **VM IPv4 address:** `10.0.2.15`
* **VirtualBox networking:** NAT
* **SSH service:** TCP port `22`
* **Scope:** Read-only network and security monitoring.

> **Important:** No firewall, SSH, account, or service configuration was changed during this lesson.

---

## 2. Network Interface Monitoring

### Command
```bash
ip -s link show enp0s3
```
*The `-s` option displays network interface statistics.*

### Initial observed output
```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:28:02:80 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast
      80459691  286741      0       0       0     258
    TX:  bytes packets errors dropped carrier collsns
      16622643  149616      0       0       0       0
```

### Controlled network activity
* **Command:**
  ```bash
  ping -c 4 1.1.1.1
  ```
* **Observed result:**
  ```text
  4 packets transmitted, 4 received, 0% packet loss, time 3059ms
  rtt min/avg/max/mdev = 158.194/172.079/186.469/11.706 ms
  ```

*After the ping, the interface statistics were checked again.*

### Second observed output
```text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:28:02:80 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped  missed   mcast
      80540427  287814      0       0       0     258
    TX:  bytes packets errors dropped carrier collsns
      16673295  150166      0       0       0       0
```

### Counter comparison

| Counter | Before | After | Increase |
| :--- | :--- | :--- | :--- |
| **RX bytes** | 80,459,691 | 80,540,427 | 80,736 |
| **RX packets** | 286,741 | 287,814 | 1,073 |
| **TX bytes** | 16,622,643 | 16,673,295 | 50,652 |
| **TX packets** | 149,616 | 150,166 | 550 |
| **RX errors** | 0 | 0 | 0 |
| **RX dropped** | 0 | 0 | 0 |
| **TX carrier errors** | 0 | 0 | 0 |

### Interpretation
* Both received and transmitted traffic increased.
* The counters measure all traffic passing through the interface, not just the four ping requests and replies. Background SSH, DNS and other network activity also contribute.
* The error and dropped-packet counters remained at zero.

> **Security lesson:** Increased traffic does not automatically indicate suspicious activity. Counters alone cannot identify the application or remote system responsible.

---

## 3. Monitoring Active Network Connections

### Command
```bash
sudo ss -tunp
```

### Options
* `-t`: TCP sockets.
* `-u`: UDP sockets.
* `-n`: Numeric addresses and ports.
* `-p`: Associated processes.
* `sudo`: Provides access to additional process information.

### Actual observed output
```text
Netid               State               Recv-Q               Send-Q                             Local Address:Port                             Peer Address:Port               Process
tcp                 ESTAB               0                    0                                      10.0.2.15:22                                   10.0.2.2:55454               users:(("sshd",pid=10215,fd=4),("sshd",pid=10135,fd=4))
```

### Interpretation

| Field | Observed value | Meaning |
| :--- | :--- | :--- |
| **Protocol** | TCP | Connection-oriented protocol |
| **State** | ESTAB | Established connection |
| **Local address** | 10.0.2.15 | Ubuntu VM |
| **Local port** | 22 | SSH server |
| **Peer address** | 10.0.2.2 | Remote endpoint visible to Ubuntu |
| **Peer port** | 55454 | Temporary remote port |
| **Process** | sshd | SSH daemon |

* The two associated SSH processes had PIDs `10215` and `10135`.
* The address `10.0.2.2` is consistent with the VirtualBox NAT gateway.

> **Security lesson:** When an unfamiliar connection appears, identify the associated process and investigate the remote endpoint before deciding what action to take. An unfamiliar port number alone does not prove malicious activity.

---

## 4. Monitoring Listening Services

### Command
```bash
sudo ss -lntup
```

### Options
* `-l`: Listening sockets.
* `-n`: Numeric addresses and ports.
* `-t`: TCP.
* `-u`: UDP.
* `-p`: Associated processes.

### Actual observed output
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

### Interpretation
The VM had the following listening services:

| Service | Protocol | Port | Address |
| :--- | :--- | :--- | :--- |
| **DNS resolver** | UDP/TCP | 53 | 127.0.0.53 |
| **DNS resolver** | UDP/TCP | 53 | 127.0.0.54 |
| **DHCP client** | UDP | 68 | 10.0.2.15 |
| **SSH** | TCP | 22 | 0.0.0.0 |
| **SSH** | TCP | 22 | [::] |

### Important address meanings
* `127.0.0.53` and `127.0.0.54` are local loopback addresses.
* `0.0.0.0:22` means SSH listens on all IPv4 interfaces.
* `[::]:22` means SSH listens on the IPv6 wildcard address.

> **Security lesson:** A listening service is not automatically reachable from every network. Actual accessibility depends on routing, NAT and firewall filtering.

---

## 5. Firewall Inspection

*All firewall commands in this section were read-only inspections. No firewall configuration was changed.*

### 5.1 UFW status
* **Command:**
  ```bash
  sudo ufw status verbose
  ```
* **Actual output:**
  ```text
  Status: inactive
  ```
* **Interpretation:** UFW was inactive during the inspection. This does not prove that every other firewall or network-filtering mechanism is absent.

### 5.2 nftables ruleset
* **Command:**
  ```bash
  sudo nft list ruleset
  ```
* **Actual result:** The command returned to the shell prompt without displaying any rules or an error.
* **Interpretation:** No rules were displayed in the loaded nftables ruleset.

### 5.3 IPv4 iptables policies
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

*No additional rules were displayed.*

### 5.4 IPv6 ip6tables policies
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
*The IPv6 default policies were also set to `ACCEPT`.*

### Firewall assessment
* Our observations:
  * UFW was inactive.
  * No nftables rules were displayed.
  * IPv4 iptables default policies were `ACCEPT`.
  * IPv6 ip6tables default policies were `ACCEPT`.
  * No additional rules were displayed by the two iptables commands.
* This indicates that the inspected guest firewall interfaces did not show restrictive policies at the time.
* However, these commands do not constitute a complete audit of every possible filtering mechanism.
* VirtualBox NAT provides a separate network boundary, but it should not be treated as a replacement for a properly configured guest firewall.

> **Important:** No firewall settings were changed during this lesson. A separate firewall-hardening practical should be planned before exposing the VM beyond its current NAT arrangement.

---

## 6. SSH Authentication Monitoring

### 6.1 Last one-hour inspection
* **Command:**
  ```bash
  sudo journalctl -u ssh --since "1 hour ago" --no-pager
  ```
* **Actual output:**
  ```text
  -- No entries --
  ```
* **Interpretation:** There were no matching SSH service journal entries in that one-hour period. This does not mean SSH was stopped or that there were no earlier login events.

### 6.2 Last 24 hours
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
* **Interpretation:** Two successful SSH public-key authentications were recorded for `atlas_admin`. Both were followed by session-open records.

### 6.3 Last seven days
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
* **Interpretation:**
  * Six matching events were found:
    * Three invalid username attempts involving `admin`.
    * Three successful public-key logins involving `atlas_admin`.
  * The successful login records showed the same ED25519 key fingerprint.
  * The three invalid username attempts occurred between 08:47 and 08:48 on November 5.
  * The source address was `10.0.2.2` in all six records. This address is consistent with the VirtualBox NAT gateway. The guest-side logs alone cannot establish the original client behind that gateway.

> **Security conclusion:** The invalid username attempts deserve investigation, but they do not establish that the VM was compromised.

---

## 7. Successful Login History

### Command
```bash
last -ai | head -10
```

### Actual output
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

### Interpretation
* `pts/0`, `pts/1` and `pts/2` identify pseudo-terminal sessions.
* `still logged in` indicates a session without a recorded logout.
* `10.0.2.2` is the recorded remote address.
* `last` reads successful login accounting records.
* The username appears shortened as `atlas_ad` in this output.
* The November 5 and November 6 login times correspond to successful SSH events in the journal. This is an example of event correlation.

---

## 8. Failed Login History

### Command
```bash
sudo lastb -ai | head -10
```

### Actual output
```text
admin    ssh:notty    Thu Nov  5 08:48 - 08:48  (00:00)     10.0.2.2
admin    ssh:notty    Thu Nov  5 08:47 - 08:47  (00:00)     10.0.2.2
admin    ssh:notty    Thu Nov  5 08:47 - 08:47  (00:00)     10.0.2.2

btmp begins Thu Nov  5 08:47:32 2026
```

### Interpretation
* Three failed login-accounting records were found for the username `admin`.
* The records correspond with the three invalid username events found in the SSH journal.
* `lastb` reads failed-login accounting records, commonly stored in `/var/log/btmp`.

### Evidence correlation

| Evidence source | Finding |
| :--- | :--- |
| **SSH journal** | Three invalid `admin` attempts |
| **lastb** | Three failed login records |
| **SSH journal** | Three successful public-key logins |
| **last** | Corresponding successful login sessions |
| **Remote address** | 10.0.2.2 |

*This is stronger evidence than relying on one log source alone.*

---

## 9. Inspect Security Log Permissions

### Command
```bash
ls -l /var/log/btmp /var/log/wtmp
```

### Actual output
```text
-rw-rw---- 1 root utmp  1152 Nov  5 08:48 /var/log/btmp
-rw-rw-r-- 1 root utmp 14592 Nov  6 09:02 /var/log/wtmp
```

### Interpretation

| File | Owner | Group | Permissions |
| :--- | :--- | :--- | :--- |
| `/var/log/btmp` | root | utmp | `-rw-rw----` |
| `/var/log/wtmp` | root | utmp | `-rw-rw-r--` |

* **`btmp` permissions:**
  * Root can read and write.
  * Members of group `utmp` can read and write.
  * Other users have no permissions.
* **`wtmp` permissions:**
  * Root can read and write.
  * Members of group `utmp` can read and write.
  * Other users can read but cannot write.

> **Important:** These permissions restrict modification of important login-accounting records. Do not change these permissions casually.

---

## 10. Important Security Concepts Learned

1. Network interface counters include all traffic passing through the interface.
2. Increased traffic does not automatically mean an attack.
3. Active connections should be investigated by identifying their associated processes.
4. Listening services are not necessarily reachable from every network.
5. IPv4 and IPv6 can have separate firewall policies.
6. An inactive UFW service does not establish that every network-filtering mechanism is absent.
7. Authentication logs help identify successful and unsuccessful login attempts.
8. `last` displays successful login history.
9. `lastb` displays failed login history.
10. Comparing multiple evidence sources helps build a more reliable security assessment.
11. An invalid username attempt is not proof of a successful compromise.
12. Security logs and their permissions are important evidence to protect.

---

## 11. Commands Reference

```bash
# Network interface statistics
ip -s link show enp0s3

# Controlled connectivity test
ping -c 4 1.1.1.1

# Active TCP and UDP connections
sudo ss -tunp

# Listening services
sudo ss -lntup

# UFW status
sudo ufw status verbose

# nftables rules
sudo nft list ruleset

# IPv4 firewall policies
sudo iptables -S

# IPv6 firewall policies
sudo ip6tables -S

# SSH events from the last hour
sudo journalctl -u ssh --since "1 hour ago" --no-pager

# SSH events from the last 24 hours
sudo journalctl -u ssh --since "24 hours ago" --no-pager

# Filter SSH authentication events
sudo journalctl -u ssh --since "7 days ago" --no-pager | grep -E 'Failed password|Invalid user|Accepted publickey'

# Successful login history
last -ai | head -10

# Failed login history
sudo lastb -ai | head -10

# Login accounting file permissions
ls -l /var/log/btmp /var/log/wtmp
```

---

## 12. Final Assessment

The lab successfully completed a practical introduction to Linux network security monitoring.

### Actual observations included
* Successful external connectivity testing.
* Increased network interface counters.
* An established SSH connection.
* DNS, DHCP and SSH listening sockets.
* Inactive UFW.
* No nftables rules displayed.
* Permissive default IPv4 and IPv6 iptables policies.
* Three invalid SSH username attempts.
* Three successful public-key SSH logins.
* Corroborating failed and successful login accounting records.
* Inspection of login-accounting file permissions.

### Important follow-up
Before exposing this VM beyond its current NAT arrangement, complete a separate firewall-hardening exercise.

That exercise should include:
1. Reviewing the intended SSH access path.
2. Planning firewall rules.
3. Understanding recovery procedures in case SSH access is interrupted.
4. Getting approval before applying configuration changes.
5. Verifying that intended access still works afterward.

> **Note:** No firewall or service changes were made during this monitoring lesson.

---

## 13. GitHub Portfolio Location

* **Save this document as:** `docs/networking/network-security-monitoring-basics.md`
* **Suggested commit message:** `Add network security monitoring documentation`
* **Repository:** [Cybersecurity-home-lab.git](https://github.com/Constantinople-Atlas/Cybersecurity-home-lab.git)
* **Branch:** `main`
