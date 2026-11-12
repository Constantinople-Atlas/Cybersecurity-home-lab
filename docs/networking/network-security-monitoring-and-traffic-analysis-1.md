# Network Security Monitoring and Traffic Analysis

## Phase 3 Portfolio Documentation

**Project:** Cybersecurity Home Lab\
**Operating system:** Ubuntu Server 24.04.5 LTS\
**Hostname:** `lab-base`\
**Lab account:** `atlas_admin`\
**Network interface:** `enp0s3`\
**Guest IPv4 address:** `10.0.2.15/24`\
**Virtual network mode:** VirtualBox NAT\
**SSH access:** Host loopback TCP port `2222` forwarded to guest TCP
port `22`\
**Phase status:** Completed\
**Documentation status:** Prepared from the practical evidence recorded
during the lessons

------------------------------------------------------------------------

## 1. Purpose and Scope

This phase developed practical skills for observing, capturing,
filtering, and interpreting network traffic on a Linux system. The work
combined packet-level evidence from `tcpdump` with host-level evidence
from socket tables, process information, systemd, cron, DNS
configuration, authentication logs, and APT activity.

The objective was not simply to collect packets. It was to learn how to
build a defensible explanation from several independent sources,
recognise normal system activity, identify the limits of available
evidence, and avoid labelling an event as malicious without sufficient
support.

The work covered:

1.  Packet-capture fundamentals and interface selection.
2.  `tcpdump` syntax and capture options.
3.  Filtering by protocol, address, and port.
4.  TCP flags and connection establishment.
5.  DNS query and response analysis.
6.  SSH session termination and FIN/RST investigation.
7.  Scheduled jobs and service investigation.
8.  Listening sockets and active connections.
9.  Correlating processes, sockets, routes, DNS, and packet evidence.
10. An end-to-end investigation of a short-lived outbound connection.

### 1.1 Investigation principles

The following principles guided the exercises:

-   **Observe before changing.** The phase was investigative. No
    firewall, SSH, routing, service, or other system configuration was
    changed as part of the exercises.
-   **Use multiple evidence sources.** A packet capture alone may not
    identify the process that created traffic. Process state alone may
    not explain what was transmitted. Logs and configuration provide
    additional context.
-   **Preserve uncertainty.** A plausible explanation is not the same as
    a confirmed attribution.
-   **Treat context as important.** A failed login, unusual service
    message, open port, or TCP reset is an event to investigate, not
    automatic proof of compromise.
-   **Capture safely.** Captures were performed on the isolated lab VM's
    NAT interface. The SSH payload was encrypted, and captures using a
    96-byte snapshot length deliberately limited captured packet data.
-   **Distinguish the guest's view from the host's view.** VirtualBox
    NAT changes the network endpoints visible inside the guest.

------------------------------------------------------------------------

## 2. Lab Environment

The practical work used the existing Ubuntu Server VM. It was not
necessary to create another VM or install a separate monitoring
platform.

  Component                  Observed configuration
  -------------------------- -----------------------------------
  Host operating system      Windows 10 Pro 22H2
  Virtualisation             Oracle VirtualBox
  Guest operating system     Ubuntu Server 24.04.5 LTS
  Guest hostname             `lab-base`
  Guest account              `atlas_admin`
  Guest interface            `enp0s3`
  Guest IPv4 address         `10.0.2.15/24`
  Default gateway            `10.0.2.2`
  Network mode               VirtualBox NAT
  SSH server port            TCP 22
  Host-side SSH forwarding   `127.0.0.1:2222` to guest port 22

### 2.1 Important NAT interpretation

The guest commonly observed `10.0.2.2` as the peer for SSH connections.
This is the VirtualBox NAT-side endpoint visible from inside the VM. It
is not necessarily the Windows host's physical LAN address.

For example, a Windows SSH client connection to:

``` powershell
ssh -o IdentitiesOnly=yes -i "$HOME\.ssh\lab_base_ed25519" -p 2222 atlas_admin@127.0.0.1
```

connects to the host's loopback address and forwarded port. Inside the
guest, the corresponding SSH peer was observed as `10.0.2.2` with a
translated source port. Do not interpret that guest-side address as
proof that the original Windows LAN address was `10.0.2.2`.

------------------------------------------------------------------------

## 3. Packet-Capture Fundamentals

### 3.1 Confirming the tcpdump version

Command:

``` bash
tcpdump --version
```

Observed:

``` text
tcpdump version 4.99.4
libpcap version 1.10.4 (with TPACKET_V3)
OpenSSL 3.0.13 30 Jan 2024
```

This confirmed that `tcpdump` and its packet-capture library were
installed and available.

### 3.2 Identifying network interfaces

Command:

``` bash
ip -brief link
```

The relevant observed interface was:

``` text
lo               UNKNOWN        00:00:00:00:00:00
enp0s3           UP             08:00:27:28:02:80
```

The `enp0s3` interface was the VM's active virtual Ethernet interface.
Its MAC address began with `08:00:27`, consistent with a VirtualBox
virtual network adapter.

Command:

``` bash
sudo tcpdump -D
```

This listed the interfaces available to `tcpdump`. The important choices
included:

-   `enp0s3`: the VM's network interface, used for the practical
    captures.
-   `any`: a Linux capture pseudo-interface that can observe traffic
    across interfaces.
-   `lo`: the loopback interface, used for traffic local to the guest.

For the external/NAT-facing exercises, `enp0s3` was selected so that the
capture scope was explicit.

### 3.3 Basic live capture

Command:

``` bash
sudo tcpdump -i enp0s3 -c 10
```

Option meanings:

-   `sudo`: runs the capture with the privileges needed to access the
    interface.
-   `tcpdump`: starts the packet-capture utility.
-   `-i enp0s3`: selects the interface.
-   `-c 10`: stops after ten matching packets have been captured.

The observed capture included SSH traffic between the NAT-side peer and
the guest SSH service. TCP flags included `[.]` (ACK) and `[P.]` (PSH
plus ACK). Some packets carried payload lengths such as 196 and 36
bytes.

The capture summary was:

``` text
10 packets captured
19 packets received by filter
0 packets dropped by kernel
```

The distinction between "captured" and "received by filter" is useful:
the capture stopped after the requested ten packets even though more
packets had reached the capture filter during the process.

### 3.4 Why SSH payload was not readable

The packet capture showed packet metadata such as addresses, ports,
flags, sequence information, acknowledgement information, and payload
length. It did not reveal the contents of the SSH session.

SSH encrypts the session data after the connection's cryptographic
negotiation. A packet analyser can still provide valuable traffic
metadata without being able to read the encrypted application content.

------------------------------------------------------------------------

## 4. Filtering Traffic with tcpdump

A capture filter limits which packets are selected. Filtering reduces
noise and makes a specific investigation easier.

### 4.1 DNS traffic by port

Command:

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'port 53'
```

Option meanings:

-   `-i enp0s3`: capture on the VM's network interface.
-   `-nn`: do not resolve IP addresses or port numbers into names. This
    keeps the output numeric and avoids extra name-resolution activity.
-   `-c 10`: stop after ten matching packets.
-   `'port 53'`: select packets where either the source or destination
    port is 53, the conventional DNS port.

A DNS lookup was generated with:

``` bash
resolvectl query example.com
```

Observed packet lines:

``` text
16:20:54.928167 IP 10.0.2.15.35515 > 192.168.0.1.53: 63356+ [1au] A? example.com. (40)
16:20:54.928261 IP 10.0.2.15.43207 > 192.168.0.1.53: 9884+ [1au] AAAA? example.com. (40)
16:20:55.017961 IP 192.168.0.1.53 > 10.0.2.15.35515: 63356 2/0/1 A 104.20.23.154, A 172.66.147.243 (72)
16:20:55.017961 IP 192.168.0.1.53 > 10.0.2.15.43207: 9884 2/0/1 AAAA 2606:4700:10::ac42:93f3, AAAA 2606:4700:10::6814:179a (96)
```

Capture summary:

``` text
4 packets captured
4 packets received by filter
0 packets dropped by kernel
```

Interpretation:

-   `10.0.2.15` was the guest making the DNS requests.
-   `192.168.0.1` was the DNS server shown in this capture.
-   Destination port `53` identified the DNS service.
-   The client used ephemeral source ports `35515` and `43207`.
-   `A?` requested IPv4 address records.
-   `AAAA?` requested IPv6 address records.
-   The query IDs `63356` and `9884` appeared in their corresponding
    responses, allowing each response to be associated with its query.
-   The response contained two IPv4 addresses for the A query and two
    IPv6 addresses for the AAAA query.

DNS commonly uses UDP, although DNS can also use TCP in appropriate
circumstances.

### 4.2 SSH traffic by port

Command:

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'tcp port 22'
```

This selected TCP packets where source or destination port was 22. The
capture showed traffic between:

``` text
10.0.2.2:<ephemeral-port>
10.0.2.15:22
```

The packet flags included `[P.]` and `[.]`. Payload was present, but the
SSH content remained encrypted.

The capture summary was:

``` text
10 packets captured
13 packets received by filter
0 packets dropped by kernel
```

### 4.3 Filtering by host and direction

Commands used:

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'host 10.0.2.2'
```

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'src host 10.0.2.2'
```

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'dst host 10.0.2.2'
```

Meaning:

-   `host 10.0.2.2`: traffic to or from the specified host.
-   `src host 10.0.2.2`: packets whose source address is that host.
-   `dst host 10.0.2.2`: packets whose destination address is that host.

The first filter selected both directions. The second selected traffic
originating from the NAT-side endpoint. The third selected traffic going
to that endpoint.

### 4.4 Combining conditions

Command:

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'tcp and src host 10.0.2.2 and dst port 22'
```

This combines three conditions:

1.  The packet must be TCP.
2.  The source address must be `10.0.2.2`.
3.  The destination port must be 22.

This narrows the capture to TCP traffic from the NAT-side endpoint
towards the guest's SSH service.

A broader filter was also used:

``` bash
sudo tcpdump -i enp0s3 -nn -c 10 'port 53 or port 22'
```

The observed ten packets were SSH traffic. No DNS packets were generated
during that short capture window. This is an important distinction: a
filter can allow DNS and SSH while the actual captured sample contains
only SSH.

------------------------------------------------------------------------

## 5. Understanding TCP Flags and Connection Establishment

TCP flags describe control information in TCP headers. They are useful
when investigating connection setup, data transfer, and connection
termination.

### 5.1 Common flags encountered

  -----------------------------------------------------------------------
  tcpdump notation                    Meaning
  ----------------------------------- -----------------------------------
  `[S]`                               SYN: request to start a TCP
                                      connection

  `[S.]`                              SYN plus ACK: acknowledge the
                                      initial SYN and respond with a SYN

  `[.]`                               ACK: acknowledgement

  `[P.]`                              PSH plus ACK: data is being carried
                                      with acknowledgement

  `[F.]`                              FIN plus ACK: orderly TCP close
                                      request with acknowledgement

  `[R.]`                              RST plus ACK: reset the TCP
                                      connection
  -----------------------------------------------------------------------

### 5.2 Capturing SYN packets

Command:

``` bash
sudo tcpdump -i enp0s3 -nn -c 5 'tcp[tcpflags] & tcp-syn != 0'
```

This uses a TCP-header filter expression:

-   `tcp[tcpflags]` accesses the TCP flags field.
-   `& tcp-syn` performs a bitwise test for the SYN flag.
-   `!= 0` selects packets where the SYN bit is set.

Observed lines:

``` text
10:29:24.765719 IP 10.0.2.2.62395 > 10.0.2.15.22: Flags [S], seq 457152001, win 65535, options [mss 1460], length 0
10:29:24.765768 IP 10.0.2.15.22 > 10.0.2.2.62395: Flags [S.], seq 3315341357, ack 457152002, win 64240, options [mss 1460], length 0
```

The first packet was the client's SYN. The second packet was the
server's SYN-ACK.

The server's acknowledgement value was `457152002`, which is one greater
than the client's initial sequence number `457152001`. This is the
expected acknowledgement behaviour for the SYN.

The summary showed:

``` text
2 packets captured
3 packets received by filter
0 packets dropped by kernel
```

The capture filter matched both the initial SYN and the SYN-ACK because
both have the SYN bit set.

### 5.3 Selecting initial SYN packets only

Command:

``` bash
sudo tcpdump -i enp0s3 -nn -c 5 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'
```

This filter checks the SYN and ACK bits together and selects packets
where the result is SYN without ACK.

Observed packet:

``` text
10:35:37.659383 IP 10.0.2.2.62413 > 10.0.2.15.22: Flags [S], seq <sequence-number>, win 65535, options [mss 1460], length 0
```

The capture summary was:

``` text
1 packet captured
2 packets received by filter
0 packets dropped by kernel
```

The exact sequence number is not needed to understand the flag test. The
important observation is that the initial SYN matched, while the SYN-ACK
did not.

### 5.4 TCP three-way handshake

A normal TCP connection establishment sequence is:

1.  Client sends SYN.
2.  Server responds with SYN-ACK.
3.  Client sends ACK.

The first filter selected both the SYN and SYN-ACK because both contain
the SYN bit. The stricter filter selected the initial SYN without ACK.

A capture of only two packets does not prove that the entire handshake
was captured. It shows the two matching packets that appeared in that
capture.

------------------------------------------------------------------------

## 6. DNS Packet Analysis

This lesson investigated DNS queries and responses at packet level,
including transaction IDs, A and AAAA records, UDP, TTL values, and
capture truncation.

### 6.1 DNS query and response relationship

A DNS query includes a transaction ID. The response normally repeats
that ID. Matching IDs, along with the query name, record type,
endpoints, and timing, help correlate the response with the request.

The initial `example.com` capture showed:

-   A query ID `63356`.
-   AAAA query ID `9884`.
-   The response for the A query repeated `63356`.
-   The response for the AAAA query repeated `9884`.

This is stronger evidence of a request/response pair than simply
observing two DNS packets close together in time.

### 6.2 A second capture: avoiding DNS cache effects

A first attempt to capture DNS traffic for 15 seconds was:

``` bash
sudo timeout 15s tcpdump -i enp0s3 -nn -s 96 -w /tmp/dns-investigation.pcap 'port 53'
```

Observed summary:

``` text
0 packets captured
0 packets received by filter
0 packets dropped by kernel
```

This meant no matching packets were captured during that interval. It
did not mean DNS was broken. A lookup may have occurred before the
capture began, or a cached answer may have avoided a new upstream query.

A later attempt to run a background capture through `timeout` produced a
permission problem. The file was:

``` text
-rw-r--r-- 1 tcpdump tcpdump 24 Nov 12 15:08 /tmp/dns-investigation.pcap
```

A 24-byte file is consistent with a pcap global header without captured
packet records. The observed `Permission denied` message and the file
ownership indicated that the privilege behaviour of the background
`timeout`/`tcpdump` process needed attention. This attempt was not
treated as a successful packet capture.

### 6.3 Successful DNS capture using a second SSH session

The corrected method ran the capture in one SSH session:

``` bash
sudo tcpdump -i enp0s3 -nn -s 96 -c 10 -w /tmp/dns-investigation-2.pcap 'port 53'
```

A second SSH session generated DNS lookups:

``` bash
resolvectl query example.net
resolvectl query example.org
```

The `example.net` lookup reported that information came from
cache/network and completed quickly. The `example.org` lookup reported
network-sourced results. The capture was stopped with Ctrl+C after the
relevant packets had arrived.

Observed capture summary:

``` text
6 packets captured
6 packets received by filter
0 packets dropped by kernel
```

The capture was read after the capture process ended:

``` bash
sudo tcpdump -nn -tttt -r /tmp/dns-investigation-2.pcap
```

Observed packet lines:

``` text
2026-11-12 15:13:56.944515 IP 10.0.2.15.45042 > 192.168.0.1.53: 49296+ [1au] A? example.net. (40)
2026-11-12 15:13:56.954653 IP 192.168.0.1.53 > 10.0.2.15.45042: 49296 2/0/1 A 172.66.175.59, (72)
2026-11-12 15:15:02.128202 IP 10.0.2.15.59660 > 192.168.0.1.53: 43548+ [1au] A? example.org. (40)
2026-11-12 15:15:02.128308 IP 10.0.2.15.42423 > 192.168.0.1.53: 7629+ [1au] AAAA? example.org. (40)
2026-11-12 15:15:02.172633 IP 192.168.0.1.53 > 10.0.2.15.59660: 43548 2/0/1 A 104.20.26.136, (72)
2026-11-12 15:15:02.172633 IP 192.168.0.1.53 > 10.0.2.15.42423: 7629 2/0/1 AAAA [|domain]
```

Interpretation:

-   `example.net` A query ID: `49296`.
-   `example.org` A query ID: `43548`.
-   `example.org` AAAA query ID: `7629`.
-   The responses repeated the relevant transaction IDs.
-   The client source ports were ephemeral ports `45042`, `59660`, and
    `42423`.
-   The DNS server was `192.168.0.1`, destination/source port `53`.
-   The A response for `example.net` included `172.66.175.59`.
-   The A response for `example.org` included `104.20.26.136`.
-   The AAAA response was present, but some of its content was not
    displayed because the packet snapshot was limited.

### 6.4 Inspecting more packet detail

Command:

``` bash
sudo tcpdump -nn -vvv -r /tmp/dns-investigation-2.pcap 'port 53 and host 192.168.0.1'
```

Selected observed details:

``` text
IP (tos 0x0, ttl 64, id 7193, offset 0, flags [none], proto UDP (17), length 68)
    10.0.2.15.45042 > 192.168.0.1.53: ... 49296+ ... A? example.net.

IP (tos 0x0, ttl 64, id 27216, offset 0, flags [none], proto UDP (17), length 100)
    192.168.0.1.53 > 10.0.2.15.45042: ... 49296 ... A 172.66.175.59 ...

IP (tos 0x0, ttl 64, id 38744, offset 0, flags [none], proto UDP (17), length 68)
    10.0.2.15.59660 > 192.168.0.1.53: ... 43548+ ... A? example.org.

IP (tos 0x0, ttl 64, id 19203, offset 0, flags [none], proto UDP (17), length 68)
    10.0.2.15.42423 > 192.168.0.1.53: ... 7629+ ... AAAA? example.org.

IP (tos 0x0, ttl 64, id 37228, offset 0, flags [none], proto UDP (17), length 100)
    192.168.0.1.53 > 10.0.2.15.59660: ... 43548 ... A 104.20.26.136 ...

IP (tos 0x0, ttl 64, id 22441, offset 0, flags [none], proto UDP (17), length 124)
    192.168.0.1.53 > 10.0.2.15.42423: ... 7629 ... AAAA [|domain]
```

The output identified IP protocol number `17`, which is UDP.

### 6.5 Do not confuse IP TTL with DNS record TTL

Two different concepts appeared in the output:

-   The IP header showed `ttl 64`. This is the IP packet's Time To Live
    field, used to limit how many router hops a packet can traverse.
-   DNS answer details showed values such as `[37s]`, `[45s]`, and
    `[3m32s]`. These are DNS record TTL values, indicating remaining
    cache lifetime.

They are not interchangeable. The IP TTL is part of the IP header; a DNS
record TTL is part of DNS resource-record information.

### 6.6 Snapshot length and truncated DNS output

The capture used:

``` bash
-s 96
```

This sets the snapshot length to 96 bytes per packet. It limits how many
bytes of each packet are saved.

The later output contained:

``` text
[|domain]
```

This indicates that `tcpdump` could not decode the complete DNS field
because the captured snapshot ended before all required bytes were
available. It does not by itself mean that the original DNS packet was
malformed.

A limited snapshot can be useful for reducing capture size and avoiding
unnecessary collection of payload data. However, it can also prevent
full decoding of larger DNS responses.

### 6.7 UDP checksum warnings

The verbose output included messages such as:

``` text
[bad udp cksum 0xccf9 -> 0xf6b3!]
```

These appeared on outgoing packets captured on the virtual interface.
Checksum offloading can cause a packet capture taken before the network
interface or virtual networking layer completes checksum processing to
display a checksum that appears incorrect.

The warning was therefore treated as a possible capture/offload
artefact, not proof of packet corruption. A checksum warning should be
investigated in context and should not be labelled malicious or corrupt
without corroborating evidence.

------------------------------------------------------------------------

## 7. Investigating SSH Session Termination: FIN and RST

This investigation examined TCP termination behaviour for SSH sessions.
It combined packet captures, Windows OpenSSH client debug output, and
Ubuntu authentication logs.

### 7.1 Capture files and capture summaries

Three SSH packet captures were created:

  Capture file                         Packets captured   Received by filter   Dropped
  ---------------------------------- ------------------ -------------------- ---------
  `/tmp/ssh-fin-test.pcap`                          467                  467         0
  `/tmp/ssh-graceful-test.pcap`                     478                  478         0
  `/tmp/ssh-debug-correlated.pcap`                  428                  428         0

FIN-filter inspection did not return packet lines in any of the three
captures.

RST-filter inspection found one reset packet in each capture.

### 7.2 Observed RST packets

First capture:

``` text
2026-11-12 11:06:39.505946 IP 10.0.2.2.62572 > 10.0.2.15.22: Flags [R.], seq 739142087, ack 1458300828, win 65535, length 0
```

Second capture:

``` text
2026-11-12 11:35:39.418734 IP 10.0.2.2.62656 > 10.0.2.15.22: Flags [R.], seq 960645979, ack 474848069, win 65535, length 0
```

Third capture:

``` text
2026-11-12 11:51:31.532384 IP 10.0.2.2.62706 > 10.0.2.15.22: Flags [R.], seq 1082756647, ack 1304597449, win 65535, length 0
```

All three resets travelled from the NAT-side endpoint (`10.0.2.2`)
towards the guest SSH service (`10.0.2.15:22`).

### 7.3 Why live tcpdump output created a feedback loop

An early experiment displayed packet output in the same SSH terminal
whose traffic was being monitored.

The terminal output itself travelled over the SSH connection. The
capture then observed the packets carrying that output, and displaying
more output generated more SSH traffic. This produced repeated `[P.]`
and ACK packets and made the capture noisy.

The corrective approach was to write the capture to a file and inspect
it after the capture ended:

``` bash
sudo tcpdump -i enp0s3 -nn -s 96 -w /tmp/ssh-debug-correlated.pcap 'tcp port 22'
```

Then inspect the file separately:

``` bash
sudo tcpdump -nn -tttt -r /tmp/ssh-debug-correlated.pcap
```

This separated capture activity from terminal display and reduced the
feedback effect.

### 7.4 Correlated packet sequence from the third capture

The final packet sequence included:

``` text
11:51:31.202213 server -> client [P.] seq 6528:6564 ack 4190 length 36
11:51:31.204914 client -> server ACK 6564
11:51:31.235242 client -> server [P.] seq 4190:4226 ack 6564 length 36
11:51:31.235435 server -> client [P.] seq 6564:6600 ack 4226 length 36
...
11:51:31.484972 client -> server [P.] seq 4478:4550 ack 6852 length 72
11:51:31.485144 server -> client [P.] seq 6852:6888 ack 4550 length 36
11:51:31.485317 server -> client [P.] seq 6888:6940 ack 4550 length 52
11:51:31.485467 client -> server ACK 6940
11:51:31.486721 server -> client [P.] seq 6940:6984 ack 4550 length 44
11:51:31.487217 client -> server ACK 6984
11:51:31.490302 server -> client [P.] seq 6984:7160 ack 4550 length 176
11:51:31.490633 client -> server ACK 7160
11:51:31.524686 client -> server [P.] seq 4550:4586 ack 7160 length 36
11:51:31.525346 client -> server [P.] seq 4586:4646 ack 7160 length 60
11:51:31.525442 server -> client ACK 4646
11:51:31.532384 client -> server [R.] seq 4646 ack 7160
```

The capture showed data exchange and acknowledgements followed by a
reset from the client-side/NAT-side endpoint.

### 7.5 Windows OpenSSH client debug evidence

The correlated Windows SSH client debug output included:

``` text
receive packet: type 96
channel 0: rcvd eof
...
receive packet: type 98
client_input_channel_req: channel 0 rtype exit-status reply 0
receive packet: type 98
client_input_channel_req: channel 0 rtype eow@openssh.com reply 0
receive packet: type 97
channel 0: rcvd close
...
send close
send packet: type 97
...
send packet: type 1
Connection to 127.0.0.1 closed.
Transferred: sent 3956, received 6388 bytes, in 5.5 seconds
Exit status 0
```

Relevant SSH protocol message types:

    Message type Meaning
  -------------- ---------------------------
              96 `SSH_MSG_CHANNEL_EOF`
              98 `SSH_MSG_CHANNEL_REQUEST`
              97 `SSH_MSG_CHANNEL_CLOSE`
               1 `SSH_MSG_DISCONNECT`

The client debug output showed the SSH channel receiving EOF, receiving
an exit-status request, receiving channel-close, sending its own close,
and then sending a disconnect message. The client reported
`Exit status 0`.

This is application-level SSH evidence. It does not, by itself,
determine why the TCP reset appeared at the end of the packet capture.

### 7.6 Ubuntu SSH journal and authentication log

Command:

``` bash
sudo journalctl -u ssh --since "2026-11-12 11:51:20" --until "2026-11-12 11:51:40" --no-pager
```

Observed relevant lines:

``` text
Nov 12 11:51:26 lab-base sshd[7189]: Accepted publickey for atlas_admin from 10.0.2.2 port 62706 ssh2: ED25519 SHA256:...
Nov 12 11:51:26 lab-base sshd[7189]: pam_unix(sshd:session): session opened for user atlas_admin(uid=1000) by atlas_admin(uid=0)
```

Command:

``` bash
sudo grep 'sshd\[7189\]' /var/log/auth.log
```

Observed:

``` text
2026-11-12T11:51:26.647542+00:00 lab-base sshd[7189]: Accepted publickey for atlas_admin from 10.0.2.2 port 62706 ssh2: ED25519 SHA256:...
2026-11-12T11:51:26.653986+00:00 lab-base sshd[7189]: pam_unix(sshd:session) session opened for user atlas_admin(uid=1000) by atlas_admin(uid=0)
2026-11-12T11:51:31.529045+00:00 lab-base sshd[7189]: pam_unix(sshd:session) session closed for user atlas_admin
```

The PAM session-close timestamp was approximately 3.3 milliseconds
before the RST timestamp at `11:51:31.532384`.

### 7.7 Evidence-based conclusion

The combined evidence supports the following conclusions:

-   The SSH connection authenticated successfully using the configured
    ED25519 public key.
-   The SSH session opened and later closed according to the Ubuntu
    authentication log.
-   The Windows SSH client debug output showed an orderly SSH
    channel-level close sequence and reported exit status 0.
-   The packet capture showed a TCP RST from the NAT-side endpoint after
    the SSH session had closed.
-   No FIN packet was found in the three reviewed captures.

The exact reason for the TCP RST was **not established**. It may relate
to client socket shutdown or VirtualBox NAT behaviour, but neither
explanation was proven by the available evidence.

The appropriate classification is therefore:

> The SSH application session completed successfully and the server
> recorded the session closing. A TCP reset was then observed from the
> NAT-side endpoint. The cause of that reset remains undetermined.

This is a more defensible conclusion than claiming that the reset proves
an attack, a failed SSH session, or a specific VirtualBox defect.

### 7.8 Other observations and limits

-   The Windows OpenSSH client was observed as version
    `OpenSSH_for_Windows_9.5p1` (OpenSSH 9.5.4.1, LibreSSL 3.8.2).
-   The Ubuntu server reported `OpenSSH_9.6p1 Ubuntu-3ubuntu13.20`,
    OpenSSL 3.0.13.
-   A version difference alone does not establish the cause of the
    reset.
-   Windows `OpenSSH/Operational` contained 74 events, with the latest
    dated November 10; `OpenSSH/Admin` contained zero events. These were
    not sufficient to explain the specific client-side termination.
-   The original long-lived SSH administration connection was separately
    observed on the host as a connection to `127.0.0.1:2222`. It must
    not be confused with the short test connection.
-   The guest saw `10.0.2.2` as the remote endpoint because of NAT. This
    does not identify the Windows host's physical LAN address.

------------------------------------------------------------------------

## 8. Investigating Scheduled Jobs and Services

A monitoring investigation must understand legitimate background
activity. Systemd services, systemd timers, and cron jobs can generate
processes, logs, and network traffic without user interaction.

### 8.1 Authentication and system log review

Command:

``` bash
sudo tail -n 20 /var/log/auth.log
```

The observed output included `sudo` activity by `atlas_admin` and
CRON-related root sessions at times including 12:05, 12:15, 12:17,
12:25, 12:35, and 12:45.

The latest excerpt did not contain the failed SSH password events
previously discussed. The user had clarified that earlier invalid SSH
password attempts were intentionally generated during practice. Those
events should not be described as an attack.

A failed authentication event is an observable event requiring context.
It is not automatically an incident.

### 8.2 Systemd timers

Command:

``` bash
sudo systemctl list-timers --all
```

The observed output contained 17 timers. Examples included:

-   `sysstat-collect.timer`
-   `apt-daily.timer`
-   `apt-daily-upgrade.timer`
-   `logrotate.timer`
-   `man-db.timer`
-   `fstrim.timer`

At the time of inspection, `sysstat-collect.timer` showed a previous run
at approximately 12:50:10 and a next run at 13:00:00 UTC.

A systemd timer schedules a systemd unit. Cron is a separate scheduling
mechanism. A CRON log entry should not automatically be attributed to a
systemd timer merely because both are background scheduling systems.

### 8.3 Inspecting cron configuration

Command:

``` bash
sudo ls -la /etc/cron.d/
```

Observed:

``` text
total 20
drwxr-xr-x   2 root root 4096 Sep  9 06:44 .
drwxr-xr-x 109 root root 4096 Nov 12 09:36 ..
-rw-r--r--   1 root root  201 Apr  8  2024 e2scrub_all
-rw-r--r--   1 root root  102 Sep  9 06:44 .placeholder
-rw-r--r--   1 root root  396 Sep  9 06:44 sysstat
```

The `sysstat` cron file was inspected:

``` bash
sudo cat /etc/cron.d/sysstat
```

Observed:

``` text
# The first element of the path is a directory where the debian-sa1
# script is located
PATH=/usr/lib/sysstat:/usr/sbin:/usr/sbin:/usr/bin:/sbin:/bin

# Activity reports every 10 minutes everyday
5-55/10 * * * * root command -v debian-sa1 > /dev/null && debian-sa1 1 1

# Additional run at 23:59 to rotate the statistics file
59 23 * * * root command -v debian-sa1 > /dev/null && debian-sa1 60 2
```

Interpretation:

-   `5-55/10` means minute 5, then every ten minutes through minute 55.
-   The remaining asterisks mean every hour, every day of the month,
    every month, and every day of the week.
-   `root` is the account used to execute the job.
-   `command -v debian-sa1` checks whether the command is available.
-   `> /dev/null` discards standard output from that check.
-   `&&` means the command after it runs only if the preceding command
    succeeds.
-   `debian-sa1 1 1` collects system activity data.
-   The second entry runs at 23:59 to rotate statistics data.

The scheduled minutes 05, 15, 25, 35, 45, and 55 aligned with several
CRON timestamps seen in the authentication log. The earlier 12:17 event
did not match this schedule and was not explained by the `sysstat`
entry.

### 8.4 Enabled services are not the same as running services

An initial command was:

``` bash
systemctl list-unit-files --type=service --state=running
```

It returned:

``` text
UNIT FILE STATE PRESET

0 unit files listed.
```

This was a useful failed experiment. `list-unit-files` reports installed
unit files and their enablement/preset states. `running` is not the
appropriate state filter for that command.

The corrected command for currently running service units was:

``` bash
systemctl list-units --type=service --state=running
```

It returned 19 loaded running service units at the time of inspection:

``` text
cron.service                loaded active running Regular background program processing daemon
dbus.service                loaded active running D-Bus System Message Bus
fwupd.service               loaded active running Firmware update daemon
getty@tty1.service          loaded active running Getty on tty1
ModemManager.service        loaded active running Modem Manager
multipathd.service          loaded active running Device-Mapper Multipath Device Mapper Multipath Device Controller
polkit.service              loaded active running Authorization Manager
rsyslog.service             loaded active running System Logging Service
ssh.service                 loaded active running OpenBSD Secure Shell server
systemd-journald.service    loaded active running Journal Service
systemd-logind.service      loaded active running User Login Management
systemd-networkd.service    loaded active running Network Configuration
systemd-resolved.service    loaded active running Network Name Resolution
systemd-timesyncd.service   loaded active running Network Time Synchronization
systemd-udevd.service       loaded active running Rule-based Manager for Device Events and Files
udisks2.service             loaded active running Disk Manager
unattended-upgrades.service loaded active running Unattended Upgrades Shutdown
upower.service              loaded active running Daemon for power management
user@1000.service           loaded active running User Manager for UID 1000

19 loaded units listed.
```

The separate command:

``` bash
systemctl list-unit-files --type=service --state=enabled
```

listed 48 enabled service unit files.

These commands answer different questions:

-   **Enabled** means a unit is configured to be started automatically
    through its enablement relationships.
-   **Running** means the unit is currently active in the running state.
-   A service may be enabled but not currently running.
-   A static or socket-activated service may run without being enabled
    in the ordinary way.

Neither list alone establishes whether a service is legitimate or
suspicious. Each service must be assessed in context.

### 8.5 ModemManager investigation

Command:

``` bash
systemctl status ModemManager.service --no-pager
```

The service was loaded, enabled, and active/running. Its log contained:

``` text
couldn't check support for device '/sys/devices/pci0000:00/0000:00:03.0': not supported by any plugin
```

The hardware was checked:

``` bash
lspci -nn -s 00:03.0
```

Observed:

``` text
00:03.0 Ethernet controller [0200]: Intel Corporation 82540EM Gigabit Ethernet Controller [8086:100e] (rev 02)
```

The device was consistent with the VM's virtual Ethernet hardware.
ModemManager had encountered a device that none of its plugins
supported. The message did not prove the presence of a modem or malware.

### 8.6 multipathd investigation

Command:

``` bash
systemctl status multipathd.service --no-pager
```

The service was loaded, enabled, and active/running. The status
indicated that `multipathd.socket` could trigger the service. The log
included:

``` text
reconfigure: setting up paths and maps
```

The module check was performed:

``` bash
sudo modprobe dm-multipath
```

The multipath map inspection:

``` bash
sudo multipath -ll
```

returned no output.

This meant no configured multipath maps were displayed. It did not prove
that the service was malicious, broken, or necessarily safe to disable.
No service was disabled or reconfigured.

### 8.7 fwupd investigation

Command:

``` bash
systemctl status fwupd.service --no-pager
```

The service was loaded as a static unit and was active/running at the
time of inspection.

A more detailed status view was requested:

``` bash
systemctl status fwupd.service --no-pager -l
```

Observed log excerpt:

``` text
Nov 12 10:13:30 lab-base systemd[1]: Starting fwupd.service - Firmware update daemon...
Nov 12 10:13:31 lab-base fwupd[5932]: 10:13:31.435 FuEngine failed to add device /sys/devices/pci0000:00/0000:00:01.1/ata1/host0/target0:0:0/0:0:0:0/block/sr0: failed to subclass open: failed to open /dev/sr0: Operation not permitted
Nov 12 10:13:31 lab-base fwupd[5932]: 10:13:31.448 FuEngine failed to add device /sys/devices/pci0000:00/0000:00:01.1/ata1/host0/target0:0:0/0:0:0:0/block/sr0: failed to subclass open: failed to open /dev/sr0: Operation not permitted
Nov 12 10:13:31 lab-base fwupd[5932]: 10:13:31.586 FuMain fwupd 2.0.20 ready for requests (locale en_US.UTF-8)
Nov 12 10:13:31 lab-base systemd[1]: Started fwupd.service - Firmware update daemon.
```

The `sr0` device is an optical drive. fwupd could not open it, but the
daemon subsequently reported that it was ready for requests and systemd
reported that it had started.

The correct interpretation is that fwupd logged an access failure for
the optical device but still started. The message did not prove
compromise or total service failure.

------------------------------------------------------------------------

## 9. Listening Sockets, Active Connections, and Network Context

A listening socket is waiting for incoming connections. An established
socket represents an active communication relationship. UDP does not use
TCP's connection-state model, although tools may display a UDP socket
with a peer as `ESTAB` in some circumstances.

### 9.1 Detailed listening socket inspection

Command:

``` bash
sudo ss -tulpen
```

Selected observed output:

``` text
udp UNCONN 0 0 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=16)) uid:992 ino:6048 sk:1001 cgroup:/system.slice/systemd-resolved.service
udp UNCONN 0 0 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=14)) uid:992 ino:6046 sk:1002 cgroup:/system.slice/systemd-resolved.service
udp UNCONN 0 0 10.0.2.15%enp0s3:68 0.0.0.0:* users:(("systemd-network",pid=464,fd=21)) uid:998 ino:7175 sk:1003 cgroup:/system.slice/systemd-networkd.service
tcp LISTEN 0 4096 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=708,fd=3),("systemd",pid=1,fd=86)) ino:6778 sk:2 cgroup:/system.slice/ssh.socket
tcp LISTEN 0 4096 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=15)) uid:992 ino:6047 sk:3 cgroup:/system.slice/systemd-resolved.service
tcp LISTEN 0 4096 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=17)) uid:992 ino:6049 sk:4 cgroup:/system.slice/systemd-resolved.service
tcp LISTEN 0 4096 [::]:22 [::]:* users:(("sshd",pid=708,fd=4),("systemd",pid=1,fd=87)) ino:7179 sk:5 cgroup:/system.slice/ssh.socket v6only:1
```

Option meanings:

-   `-t`: TCP sockets.
-   `-u`: UDP sockets.
-   `-l`: listening sockets.
-   `-p`: process information.
-   `-e`: extended socket information.
-   `-n`: numeric addresses and ports.

Interpretation:

-   SSH was listening on `0.0.0.0:22`, meaning all IPv4 interfaces.
-   SSH was also listening on `[::]:22`, meaning the IPv6 wildcard
    address.
-   The DNS stub listeners were on loopback addresses `127.0.0.53` and
    `127.0.0.54`.
-   DHCP-related UDP port 68 was bound to the guest interface.
-   The SSH socket output showed both `sshd` and systemd, consistent
    with socket activation through `ssh.socket`.

A wildcard listener does not, by itself, prove that a service is
reachable from the public internet. Reachability depends on the VM
network mode, host forwarding, routing, and any firewall controls.

### 9.2 Firewall inspection

Commands:

``` bash
sudo ufw status verbose
```

Observed:

``` text
Status: inactive
```

Command:

``` bash
sudo nft list ruleset
```

It returned no output.

These observations mean UFW was inactive and the nftables command
displayed no ruleset entries. They do not prove that every possible
network control in the host, hypervisor, or network path was absent.

The VM was using VirtualBox NAT. The hypervisor's NAT behaviour is
separate from the guest's UFW status. No firewall configuration was
changed during this phase.

### 9.3 Interface counters

Command:

``` bash
ip -s link show enp0s3
```

Observed:

``` text
2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:28:02:80 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped missed mcast
       5351804 43598 0 0 0 52
    TX:  bytes packets errors dropped carrier collsns
       3041394 24166 0 0 0 0
```

The interface was operational. At the time of this observation, the
counters showed zero recorded receive errors, drops, missed packets,
transmit errors, carrier errors, and collisions.

These counters are cumulative since the interface statistics were
initialised. They are not traffic rates, and zero recorded errors do not
prove that all traffic was benign.

### 9.4 Address and route inspection

Command:

``` bash
ip -brief address show enp0s3
```

Observed:

``` text
enp0s3 UP 10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:fe28:280/64 fe80::a00:27ff:fe28:280/64
```

The guest had:

-   IPv4 address `10.0.2.15/24`.
-   IPv6 unique-local address `fd17:625c:f037:2:a00:27ff:fe28:280/64`.
-   IPv6 link-local address `fe80::a00:27ff:fe28:280/64`.

Command:

``` bash
ip route
```

Observed:

``` text
default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
192.168.0.1 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
```

The default gateway was `10.0.2.2`, the VirtualBox NAT gateway. The
physical LAN router address `192.168.0.1` was reached through that
gateway rather than being directly attached to the guest's `10.0.2.0/24`
network.

### 9.5 Neighbour table

Command:

``` bash
ip neigh show
```

Observed:

``` text
10.0.2.2 dev enp0s3 lladdr 52:54:00:12:35:00 REACHABLE
fe80::2 dev enp0s3 lladdr 52:54:00:12:35:00 router STALE
fd17:625c:f037:2::3 dev enp0s3 lladdr 52:54:00:12:35:00 router STALE
fd17:625c:f037:2::2 dev enp0s3 lladdr 52:54:00:12:35:00 router STALE
```

`REACHABLE` indicates that the neighbour entry had recently been
confirmed reachable. `STALE` means the cached link-layer mapping had not
recently been reconfirmed. A STALE entry is not automatically an offline
host or suspicious device.

The shared MAC address was consistent with the virtual gateway
environment.

### 9.6 Active TCP and UDP connections

Command:

``` bash
sudo ss -tnp
```

One observed established SSH connection was:

``` text
ESTAB 0 0 10.0.2.15:22 10.0.2.2:62033 users:(("sshd",pid=5868,fd=4),("sshd",pid=5812,fd=4))
```

This represented the active SSH administration connection. The two
`sshd` process entries were consistent with OpenSSH's process
architecture. They were not, by themselves, evidence of two unrelated
clients.

Command:

``` bash
sudo ss -unp
```

Observed:

``` text
Recv-Q Send-Q Local Address:Port Peer Address:Port Process
0 0 10.0.2.15:54595 192.168.0.1:53 users:(("systemd-resolve",pid=437,fd=22))
```

This showed a UDP DNS socket owned by `systemd-resolved`, using local
ephemeral port `54595` to communicate with DNS server `192.168.0.1:53`.

UDP is connectionless. A peer may be displayed for a socket that has a
configured or recently used destination, but UDP does not perform the
TCP three-way handshake or maintain TCP connection states.

### 9.7 Correlating the DNS socket with its process

Command:

``` bash
ps -fp 437
```

Observed:

``` text
UID          PID    PPID  C STIME TTY          TIME CMD
systemd+     437       1  0 09:29 ?        00:00:00 /usr/lib/systemd/systemd-resolved
```

The process information supported the socket attribution:

-   PID `437` was `systemd-resolved`.
-   Parent PID was `1`, systemd.
-   It had no controlling terminal.
-   The process command line was `/usr/lib/systemd/systemd-resolved`.

This was a useful example of joining socket evidence with process
evidence. It was not necessary to repeat this attribution exercise for
every previously identified service; the main end-to-end investigation
instead focused on a new, short-lived outbound connection.

### 9.8 DNS resolver configuration

Command:

``` bash
resolvectl status
```

Observed relevant output:

``` text
Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub

Link 2 (enp0s3)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  Current DNS Server: fd17:625c:f037:2::3
         DNS Servers: 192.168.0.1 fd17:625c:f037:2::3
          DNS Domain: tail8dae02.ts.net lan
```

This showed that both IPv4 and IPv6 DNS servers were configured. At that
moment the selected server was the IPv6 address `fd17:625c:f037:2::3`.

The output also indicated:

-   DNS-over-TLS was not enabled.
-   DNSSEC was reported as no/unsupported.
-   `/etc/resolv.conf` was operating in stub mode.

### 9.9 Testing DNS resolution

Command:

``` bash
resolvectl query example.com
```

Observed:

``` text
example.com: 172.66.147.243 -- link: enp0s3
             104.20.23.154 -- link: enp0s3
             2606:4700:10::ac42:93f3
             2606:4700:10::6814:179a

-- Information acquired via protocol DNS in 84.6ms.
-- Data is authenticated: no; Data was acquired via local or encrypted transport: no
-- Data from: network
```

The query returned IPv4 and IPv6 addresses. The resolver reported that
the data was not authenticated and was not acquired through local or
encrypted transport. The result came from the network.

------------------------------------------------------------------------

## 10. End-to-End Investigation of an Unfamiliar Outbound Connection

This was the final investigation. Its purpose was to combine the skills
from the earlier lessons and decide what could responsibly be concluded
about an unfamiliar outbound connection.

### 10.1 Establishing the baseline

The investigation baseline time was recorded with:

``` bash
date -u
```

Observed:

``` text
Thu Nov 12 03:22:44 PM UTC 2026
```

The active sockets were then inspected:

``` bash
sudo ss -tunap
```

The output included the following relevant entries:

``` text
udp ESTAB 0 0 10.0.2.15:32775 192.168.0.1:53 users:(("systemd-resolve",pid=437,fd=22))
udp UNCONN 0 0 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=16))
udp UNCONN 0 0 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=14))
udp UNCONN 0 0 10.0.2.15%enp0s3:68 0.0.0.0:* users:(("systemd-network",pid=464,fd=21))
tcp LISTEN 0 4096 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=708,fd=3),("systemd",pid=1,fd=86))
tcp LISTEN 0 4096 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=15))
tcp LISTEN 0 4096 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=17))
tcp ESTAB 0 0 10.0.2.15:22 10.0.2.2:62033 users:(("sshd",pid=5868,fd=4),("sshd",pid=5812,fd=4))
tcp ESTAB 0 0 10.0.2.15:52574 91.189.92.24:80 users:(("http",pid=8217,fd=3))
tcp ESTAB 0 0 10.0.2.15:22 10.0.2.2:63760 users:(("sshd",pid=7732,fd=4),("sshd",pid=7652,fd=4))
tcp LISTEN 0 4096 [::]:22 [::]:* users:(("sshd",pid=708,fd=4),("systemd",pid=1,fd=87))
```

The new connection of interest was:

``` text
10.0.2.15:52574 -> 91.189.92.24:80
```

It was a TCP connection from the guest to remote port 80, with the
process name `http` and PID `8217` displayed by `ss`.

The name `http` was a process name shown by the socket inspection. It
was not sufficient on its own to identify the executable, package, or
exact request.

### 10.2 Attempting to identify the process

Command:

``` bash
sudo readlink -f /proc/8217/exe
```

It returned no output and no error.

A follow-up check:

``` bash
sudo ss -tnp | grep '91.189.92.24'
```

also returned no output.

The socket had disappeared before the process could be attributed. This
is a common challenge when investigating transient connections: the
evidence may no longer exist by the time a second command is run.

The investigation therefore did not claim that PID 8217 had been
conclusively identified.

### 10.3 Checking APT service timing

The system logs were checked for APT activity:

``` bash
sudo journalctl -u apt-daily.service -u apt-daily-upgrade.service --since today --no-pager
```

Observed:

``` text
Nov 12 09:35:45 lab-base systemd[1]: Starting apt-daily-upgrade.service - Daily apt upgrade and clean activities...
Nov 12 09:35:53 lab-base apt.systemd.daily[1046]: /usr/bin/unattended-upgrade:567: DeprecationWarning: This process (pid=1046) is multi-threaded, use of fork() may lead to deadlocks in the child.
Nov 12 09:35:53 lab-base apt.systemd.daily[1046]:   pid = os.fork()
Nov 12 09:36:12 lab-base systemd[1]: apt-daily-upgrade.service: Deactivated successfully.
Nov 12 09:36:12 lab-base systemd[1]: Finished apt-daily-upgrade.service - Daily apt upgrade and clean activities.
Nov 12 09:36:12 lab-base systemd[1]: apt-daily-upgrade.service: Consumed 26.798s CPU time.
Nov 12 15:22:30 lab-base systemd[1]: Starting apt-daily.service - Daily apt download activities...
Nov 12 15:25:09 lab-base apt-daily.service: Deactivated successfully.
Nov 12 15:25:09 lab-base systemd[1]: Finished apt-daily.service - Daily apt download activities.
Nov 12 15:25:09 lab-base apt-daily.service: Consumed 1min 6.694s CPU time.
```

The unfamiliar connection was observed at approximately 15:22:44 UTC.
The `apt-daily.service` began at 15:22:30 and ended at 15:25:09.

The timing made APT activity a plausible explanation. However, timing
alone does not prove that the specific socket belonged to APT.

The earlier 09:35 activity was a separate `apt-daily-upgrade.service`
run. It should not be confused with the 15:22 `apt-daily.service`
download activity.

### 10.4 Inspecting configured APT repositories

Command:

``` bash
apt-cache policy
```

The output showed configured Ubuntu archive origins including:

-   `http://security.ubuntu.com/ubuntu`
-   `http://ng.archive.ubuntu.com/ubuntu`
-   `http://archive.ubuntu.com/ubuntu`

The output also showed repository suites such as `noble-security`,
`noble-backports`, `noble-updates`, and `noble`.

APT pin priorities such as 500 and 100 are package-selection priorities.
They are not security ratings.

The configured source URI lines were inspected with:

``` bash
grep -RhsE '^[[:space:]]*(deb |URIs:)' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null
```

Observed:

``` text
URIs: http://ng.archive.ubuntu.com/ubuntu/
URIs: http://security.ubuntu.com/ubuntu/
URIs: http://archive.ubuntu.com/ubuntu/
URIs: http://security.ubuntu.com/ubuntu/
```

This confirmed that the VM had configured Ubuntu repository sources
using those hostnames.

### 10.5 Resolving repository hostnames

Command:

``` bash
getent ahostsv4 ng.archive.ubuntu.com archive.ubuntu.com security.ubuntu.com
```

The returned IPv4 addresses included:

-   `ng.archive.ubuntu.com`: `91.189.91.81`, `91.189.91.83`,
    `185.125.190.81`, `91.189.91.82`, `91.189.92.23`, `91.189.92.22`,
    `91.189.92.24`, `185.125.190.83`, and `185.125.190.82`.
-   `archive.ubuntu.com`: `91.189.92.23`, `91.189.92.24`,
    `91.189.91.83`, `185.125.190.82`, `91.189.90.11`, `91.189.91.82`,
    `91.189.90.13`, `91.189.91.81`, `185.125.190.83`, `91.189.92.22`,
    `91.189.90.12`, and `185.125.190.81`.
-   `security.ubuntu.com`: `91.189.92.23`, `185.125.190.81`,
    `91.189.91.81`, `91.189.91.82`, `91.189.90.11`, `185.125.190.82`,
    `91.189.90.13`, `91.189.92.24`, `185.125.190.83`, `91.189.91.83`,
    `91.189.92.22`, and `91.189.90.12`.

The remote IP `91.189.92.24` appeared among the returned addresses for
all three repository hostnames.

This strengthened the hypothesis that the connection could be related to
Ubuntu repository activity. It did not prove which hostname was used for
that particular connection at the earlier timestamp, nor did it identify
the process that opened the socket.

DNS answers can change over time and a hostname can resolve to multiple
addresses. A later DNS lookup is useful corroborating context, not a
substitute for a packet capture or process attribution at the time of
the event.

### 10.6 Checking APT logs for exact download evidence

Commands:

``` bash
sudo grep -hE 'https?://' /var/log/apt/term.log /var/log/apt/history.log 2>/dev/null
```

``` bash
sudo grep -hE '^(Get:|Hit:|Ign:|Err:)' /var/log/apt/term.log /var/log/apt/history.log 2>/dev/null
```

Both returned no matching lines.

The absence of matching lines in these particular logs meant that the
investigation did not obtain an exact per-download URL or a direct
record tying the remote IP to the observed socket.

### 10.7 Final assessment of the outbound connection

**Observed facts:**

1.  `ss` showed a short-lived TCP connection from `10.0.2.15:52574` to
    `91.189.92.24:80`.
2.  The socket output associated the connection with a process name
    `http`, PID `8217`.
3.  The process executable could not be recovered before the
    process/socket disappeared.
4.  `apt-daily.service` ran during the same time window.
5.  The VM had configured Ubuntu archive repository sources.
6.  `91.189.92.24` appeared in DNS results for the configured Ubuntu
    archive hostnames.
7.  The available APT logs did not provide an exact download URL or
    direct process-to-socket correlation.

**Conclusion:**

> The connection was an unattributed transient outbound HTTP connection.
> Its timing coincided with `apt-daily.service`, and its destination IP
> matched addresses returned for configured Ubuntu archive hostnames.
> APT activity is therefore a plausible, and reasonably likely,
> explanation. However, the exact process and request were not confirmed
> because the process and socket disappeared before attribution, and the
> available logs did not contain a direct per-connection record. The
> available evidence is insufficient to classify the connection as
> malicious or to claim confirmed APT attribution.

This conclusion demonstrates an important investigation skill: state
what the evidence supports, what it suggests, and what remains unknown.

------------------------------------------------------------------------

## 11. Failed Experiments, Troubleshooting, and Lessons

The unsuccessful attempts were part of the practical learning process
and are retained here rather than being hidden.

  -------------------------------------------------------------------------------------------------
  Attempt or observation                            What happened           Lesson
  ------------------------------------------------- ----------------------- -----------------------
  `timeout`-based DNS capture                       No packets were         A capture window may
                                                    captured in the         contain no new DNS
                                                    15-second window.       traffic, especially if
                                                                            the lookup happened
                                                                            earlier or a cached
                                                                            answer is used.

  Background `timeout` capture                      `tcpdump` reported      Privilege handling can
                                                    `Permission denied`;    change when a command
                                                    the output file was     is launched through
                                                    only 24 bytes.          another process. Verify
                                                                            capture summaries and
                                                                            file contents before
                                                                            treating a capture as
                                                                            successful.

  Live packet output in the monitored SSH terminal  Displaying capture      Monitoring over the
                                                    output generated more   same channel being
                                                    SSH traffic, which was  monitored can create
                                                    captured again.         feedback. Write to a
                                                                            pcap file and inspect
                                                                            it after capture.

  `systemctl list-unit-files ... --state=running`   Returned zero unit      `list-unit-files`
                                                    files.                  reports unit-file
                                                                            enablement states; use
                                                                            `list-units` to inspect
                                                                            currently
                                                                            loaded/running units.

  FIN filter on three SSH captures                  No FIN packet lines     Do not assume a
                                                    were returned.          graceful TCP FIN
                                                                            exchange occurred just
                                                                            because the SSH
                                                                            application reported a
                                                                            successful exit.
                                                                            Interpret the actual
                                                                            capture.

  RST packet after SSH channel close                A reset was observed,   Correlate packet
                                                    but the exact cause was evidence with client
                                                    not established.        and server logs; do not
                                                                            invent a cause.

  DNS response displayed `[|domain]`                Some DNS answer bytes   A limited snapshot
                                                    were not available to   length can truncate
                                                    the decoder.            data required for full
                                                                            protocol decoding.

  UDP checksum warning                              Outgoing packets        Checksum offload can
                                                    displayed a             affect packet captures.
                                                    bad-checksum warning in A warning is not proof
                                                    the capture.            of corruption.

  Transient outbound connection                     The process and socket  Short-lived connections
                                                    disappeared before      require faster or
                                                    attribution.            continuous evidence
                                                                            collection. A later
                                                                            process lookup cannot
                                                                            reconstruct process
                                                                            state that no longer
                                                                            exists.
  -------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 12. Security Concepts and Key Lessons

### 12.1 Monitoring requires context

A port, process name, service, or log line cannot be judged in
isolation. A useful investigation considers:

-   The local and remote addresses.
-   The source and destination ports.
-   The protocol.
-   The process and executable, where available.
-   Whether the socket is listening or active.
-   The route and network mode.
-   DNS configuration and name resolution.
-   Service and scheduled-job activity.
-   Authentication and system logs.
-   The time at which each item was observed.

### 12.2 A packet capture and a socket table answer different questions

`tcpdump` records packets observed on an interface. `ss` reports socket
state and can associate sockets with processes while they exist.

A packet capture can show that a connection exchanged packets, but may
not identify the process. A socket table can show a process association,
but a short-lived socket may disappear before it can be inspected.

The strongest analysis combines both sources and records their
timestamps.

### 12.3 Encryption does not make traffic invisible

SSH payload content was encrypted, but metadata remained observable:

-   Source and destination IP addresses.
-   Source and destination ports.
-   Packet direction.
-   TCP flags.
-   Sequence and acknowledgement information.
-   Packet sizes and timing.
-   Connection establishment and termination patterns.

Encryption protects content; it does not eliminate all network metadata.

### 12.4 A reset is not automatically an attack

A TCP RST is a control packet that resets a TCP connection. It can occur
for multiple reasons. Its presence alone does not establish malicious
activity.

In this lab, the SSH application logs showed a successful session close,
while the packet capture showed a later reset. The correct result was to
document both and leave the exact cause unresolved.

### 12.5 A failed login is not automatically an incident

The user intentionally generated invalid SSH authentication attempts
during earlier practice. Those events were useful for learning how
failed logins appear in logs.

The investigation must distinguish controlled test activity from
unexplained events. A failed login should be evaluated using source,
frequency, timing, account name, surrounding successful sessions, and
whether the activity was expected.

### 12.6 Enabled, running, listening, and reachable are different states

These terms should not be used interchangeably:

-   **Enabled service:** configured to start automatically.
-   **Running service:** currently active.
-   **Listening socket:** waiting for a connection.
-   **Reachable service:** can actually be reached from a particular
    source through the network path and security controls.

A service can be enabled but stopped. A service can be running without
listening on a network port. A socket can listen on a wildcard address
while NAT or firewall rules prevent external reachability.

### 12.7 Evidence quality and uncertainty

A good investigation records:

-   The exact command.
-   The time of the observation.
-   The actual output.
-   What the output proves.
-   What it suggests.
-   What it does not prove.
-   Any failed attempts or collection limitations.

This prevents assumptions from becoming false facts in a security
report.

------------------------------------------------------------------------

## 13. Safe Reproduction and Optional Cleanup

The following commands can be used to repeat selected observations. They
are read-only except for creating capture files.

### 13.1 Repeat a short DNS capture

In one SSH session:

``` bash
sudo tcpdump -i enp0s3 -nn -s 96 -c 10 -w /tmp/dns-recheck.pcap 'port 53'
```

In a second SSH session, generate a query:

``` bash
resolvectl query example.org
```

After the capture stops, inspect it:

``` bash
sudo tcpdump -nn -tttt -r /tmp/dns-recheck.pcap
```

If the query is served from cache, a new upstream DNS packet may not
appear. Use a different test hostname if appropriate, and verify the
capture summary rather than assuming packets were recorded.

### 13.2 Repeat a listening-socket inspection

``` bash
sudo ss -tulpen
```

### 13.3 Repeat an active-connection inspection

``` bash
sudo ss -tunap
```

### 13.4 Repeat a route and interface inspection

``` bash
ip -brief address
ip route
ip neigh show
ip -s link show enp0s3
```

### 13.5 Optional capture-file inventory

The practical exercises created files under `/tmp`. Their current
existence was not rechecked as part of this document, so do not assume
every file is still present.

To inspect them:

``` bash
sudo ls -lh /tmp/*.pcap
```

Relevant capture names created during the lessons included:

``` text
/tmp/ssh-fin-test.pcap
/tmp/ssh-graceful-test.pcap
/tmp/ssh-debug-correlated.pcap
/tmp/dns-investigation.pcap
/tmp/dns-investigation-2.pcap
```

If the captures are no longer needed and you have reviewed or preserved
any evidence you want to retain, they can be removed deliberately:

``` bash
sudo rm -i /tmp/ssh-fin-test.pcap \
  /tmp/ssh-graceful-test.pcap \
  /tmp/ssh-debug-correlated.pcap \
  /tmp/dns-investigation.pcap \
  /tmp/dns-investigation-2.pcap
```

The `-i` option asks for confirmation for each file. Review each prompt
before agreeing. Do not run the removal command if you still need the
captures for further analysis. This cleanup is optional; no claim is
made that it has already been performed.

No service, firewall, SSH, or network configuration changes are required
to reproduce the read-only checks in this document.

------------------------------------------------------------------------

## 14. Command Reference

  ------------------------------------------------------------------------------------------------------
  Command                                                            Purpose
  ------------------------------------------------------------------ -----------------------------------
  `tcpdump --version`                                                Display tcpdump and libpcap
                                                                     versions

  `ip -brief link`                                                   List network interfaces briefly

  `sudo tcpdump -D`                                                  List capture interfaces

  `sudo tcpdump -i enp0s3 -c 10`                                     Capture ten packets on the
                                                                     interface

  `sudo tcpdump -i enp0s3 -nn -c 10 'port 53'`                       Capture DNS-port traffic

  `sudo tcpdump -i enp0s3 -nn -c 10 'tcp port 22'`                   Capture SSH TCP traffic

  `sudo tcpdump -i enp0s3 -nn -c 10 'host 10.0.2.2'`                 Capture traffic to/from a host

  `sudo tcpdump -i enp0s3 -nn -c 10 'src host 10.0.2.2'`             Capture traffic sourced by a host

  `sudo tcpdump -i enp0s3 -nn -c 10 'dst host 10.0.2.2'`             Capture traffic destined for a host

  `sudo tcpdump -i enp0s3 -nn -c 5 'tcp[tcpflags] & tcp-syn != 0'`   Capture TCP packets with SYN set

  `sudo tcpdump -nn -tttt -r file.pcap`                              Read a capture with full timestamps

  `sudo tcpdump -nn -vvv -r file.pcap`                               Read a capture with more protocol
                                                                     detail

  `sudo ss -tulpen`                                                  Inspect listening TCP/UDP sockets
                                                                     with details

  `sudo ss -tunap`                                                   Inspect TCP/UDP sockets and
                                                                     processes

  `ip -s link show enp0s3`                                           Inspect interface counters

  `ip -brief address`                                                Inspect interface addresses

  `ip route`                                                         Inspect IPv4 routing table

  `ip neigh show`                                                    Inspect neighbour cache

  `resolvectl status`                                                Inspect resolver configuration

  `resolvectl query example.com`                                     Perform a DNS lookup

  `systemctl list-timers --all`                                      Inspect systemd timers

  `systemctl list-units --type=service --state=running`              List running service units

  `systemctl list-unit-files --type=service --state=enabled`         List enabled service unit files

  `systemctl status SERVICE --no-pager`                              Inspect a service

  `sudo journalctl -u ssh --since today --no-pager`                  Review SSH service journal entries

  `sudo tail -n 20 /var/log/auth.log`                                Inspect recent authentication log
                                                                     entries

  `sudo ufw status verbose`                                          Inspect UFW status

  `sudo nft list ruleset`                                            Display nftables ruleset

  `date -u`                                                          Record UTC time for evidence
                                                                     correlation

  `apt-cache policy`                                                 Inspect APT repository origins and
                                                                     package policy

  `getent ahostsv4 HOSTNAME`                                         Resolve a hostname to IPv4
                                                                     addresses
  ------------------------------------------------------------------------------------------------------

------------------------------------------------------------------------

## 15. Final Assessment

The final end-to-end knowledge check was completed with the answers:

``` text
1. B
2. B
3. B
```

All three answers were correct.

The assessment tested whether the investigation could:

1.  Use timing and repository configuration as supporting evidence for a
    plausible explanation of an outbound connection.
2.  Recognise that the observed destination IP appeared among the
    resolved Ubuntu archive addresses.
3.  Avoid claiming confirmed process attribution when the socket and
    process disappeared before they could be identified.

Earlier knowledge checks on tcpdump, TCP flags, DNS transaction IDs,
cron syntax, service states, and service-log interpretation were also
completed successfully.

### 15.1 Phase 3 completion statement

Phase 3 --- Network Security Monitoring and Traffic Analysis --- is
complete.

The practical work demonstrated the ability to:

-   Select interfaces and capture packets with `tcpdump`.
-   Filter by port, host, direction, protocol, and TCP flags.
-   Recognise TCP SYN and SYN-ACK behaviour.
-   Interpret DNS A and AAAA queries and correlate responses by
    transaction ID.
-   Distinguish IP TTL from DNS record TTL.
-   Understand snapshot truncation and checksum-offload caveats.
-   Correlate SSH packet captures with client debug output and server
    authentication logs.
-   Investigate TCP FIN/RST behaviour without overstating the cause.
-   Review cron jobs, systemd timers, enabled services, running
    services, and service logs.
-   Inspect listening sockets, active connections, interface counters,
    routes, neighbours, and DNS settings.
-   Investigate a transient outbound connection using socket, process,
    service, repository, and DNS evidence.
-   Report uncertainty and distinguish a plausible explanation from
    confirmed attribution.

The most important outcome was not simply recognising packet types. It
was learning to build a careful, evidence-based account of system and
network behaviour without turning incomplete evidence into an
unsupported security conclusion.

------------------------------------------------------------------------

## 16. GitHub Portfolio Location and Review

Suggested repository path:

``` text
docs/networking/network-security-monitoring-and-traffic-analysis.md
```

Repository:

``` text
https://github.com/Constantinople-Atlas/Cybersecurity-home-lab
```

The Phase 2 monitoring document is maintained separately at:

``` text
docs/networking/network-security-monitoring-basics.md
```

Both documents are intended to be reviewed together before they are
committed and pushed. Do not commit the Phase 2 and Phase 3 documents
separately if the agreed plan is to publish them together after the
final review.

Suggested review checklist:

-   [ ] Save this document at the Phase 3 path shown above.
-   [ ] Confirm the Phase 2 monitoring document is still present.
-   [ ] Review both documents for formatting and consistency.
-   [ ] Check that observed output is clearly distinguished from
    explanations.
-   [ ] Confirm that no private keys, passwords, tokens, or other
    secrets have been included.
-   [ ] Confirm that the final investigation conclusion preserves the
    unresolved process attribution and TCP RST cause.
-   [ ] Review the Git diff for both files.
-   [ ] Commit both documents together after review.
-   [ ] Push the commit to the repository's `main` branch.

**Documentation note:** This file records the evidence supplied during
the practical lessons. Timestamps, counters, process IDs, ephemeral
ports, DNS answers, and service states are point-in-time observations
and may differ when the exercises are repeated.
