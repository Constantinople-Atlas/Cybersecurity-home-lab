Network Security Monitoring and Traffic Analysis

Phase 3 — Cybersecurity Home Lab

1. Introduction

This document records the practical work completed during Phase 3 of the Cybersecurity Home Lab curriculum.

The phase focused on network security monitoring, packet capture, traffic filtering, protocol analysis, TCP connection behaviour, DNS investigation, SSH traffic analysis and the investigation of unfamiliar outbound connections.

The primary objective was to develop the ability to observe network activity, interpret packet information, correlate network evidence with operating-system records and reach conclusions based on evidence rather than assumptions.

The practical used "tcpdump", "ss", "ip", "journalctl", "systemctl", "resolvectl" and other Linux utilities on an Ubuntu Server virtual machine.

An important principle throughout this phase was that an unfamiliar network event is not automatically malicious. An analyst must identify the event, understand the surrounding environment, examine relevant evidence and distinguish confirmed facts from plausible explanations.

---

2. Lab Environment

2.1 System configuration

Component| Configuration
Host operating system| Windows 10 Pro 22H2
Virtualisation platform| Oracle VirtualBox 7.2.x
Guest operating system| Ubuntu Server 24.04.5 LTS
Hostname| "lab-base"
Linux account| "atlas_admin"
Network interface| "enp0s3"
Guest IPv4 address| "10.0.2.15"
VirtualBox network mode| NAT
SSH service| TCP port 22
Packet capture utility| tcpdump 4.99.4
Packet capture library| libpcap 1.10.4
Scope| Controlled network monitoring and traffic analysis

2.2 Virtual network details

The VM used VirtualBox NAT networking.

The guest's IPv4 address was:

10.0.2.15/24

The default gateway was:

10.0.2.2

The guest's network interface MAC address was:

08:00:27:28:02:80

The gateway address "10.0.2.2" appeared as the peer address in several SSH connections and authentication records.

This is consistent with the VirtualBox NAT gateway. It is important not to assume that this guest-visible address necessarily identifies the original physical client address.

2.3 SSH administration path

The VM was administered from Windows through an SSH connection forwarded by VirtualBox NAT.

The Windows SSH command was:

ssh -o IdentitiesOnly=yes -i "$HOME\.ssh\lab_base_ed25519" -p 2222 atlas_admin@127.0.0.1

The host-side connection used:

127.0.0.1:2222

VirtualBox forwarded the connection to:

10.0.2.15:22

The guest observed the NAT-side peer address as "10.0.2.2".

This distinction became important when correlating packet captures, SSH logs and Windows-side SSH activity.

2.4 Safety and scope

The practical used controlled observations and harmless network activity.

No firewall configuration was changed during the monitoring investigation.

No SSH authentication settings were weakened.

No production systems or third-party systems were targeted.

Packet captures were saved to temporary files in "/tmp" for later inspection.

---

3. Phase 3 Learning Objectives

The phase covered the following nine lessons:

1. Packet capture fundamentals.
2. Introduction to tcpdump.
3. Capturing traffic on specific interfaces.
4. Filtering traffic by protocol, IP address and port.
5. Understanding packet headers and TCP flags.
6. Analysing DNS, TCP and ICMP traffic.
7. Recognising unusual network behaviour.
8. Investigating suspicious network connections.
9. Conducting an end-to-end monitoring investigation.

By the end of the phase, the practical work demonstrated how to:

- Identify network interfaces.
- Identify packet capture tools and versions.
- Capture live network traffic.
- Filter traffic using BPF expressions.
- Interpret TCP flags.
- Recognise DNS queries and responses.
- Correlate DNS transaction IDs.
- Inspect active connections and listening sockets.
- Investigate SSH connection termination.
- Correlate packet captures with authentication logs.
- Identify legitimate background system activity.
- Investigate an unfamiliar outbound connection.
- Document uncertainty and limitations.

---

PART I — PACKET CAPTURE FUNDAMENTALS

4. Understanding Packet Capture

4.1 What is packet capture?

Packet capture is the process of collecting network packets as they pass through a network interface or another available capture point.

A packet capture provides information about network communication, including:

- Source and destination addresses.
- Source and destination ports.
- Protocol information.
- Packet lengths.
- TCP flags.
- DNS query information.
- Packet timing.

Depending on the capture configuration, packet payloads may also be collected.

Packet capture is useful because it allows an analyst to examine network communication rather than relying exclusively on summaries from applications or system logs.

4.2 Important limitation

Packet capture does not automatically reveal the meaning of every packet.

For example, SSH encrypts its application data. A capture can reveal TCP communication between the client and server, but it cannot normally reveal the protected commands and terminal contents.

An analyst must distinguish visible network metadata from encrypted application content.

---

5. Identifying the Packet Capture Tool

Command

tcpdump --version

Explanation

- "tcpdump" is a command-line packet capture and analysis utility.
- "--version" displays the installed version and relevant library information.

Actual observed result

tcpdump version 4.99.4
libpcap version 1.10.4 (with TPACKET_V3)
OpenSSL 3.0.13

Interpretation

The VM had tcpdump 4.99.4 and libpcap 1.10.4 installed.

"libpcap" provides packet capture functionality used by tcpdump.

"TPACKET_V3" identifies a Linux packet capture mechanism used by the library.

This confirmed that the environment had the required packet capture utility.

---

6. Identifying Available Capture Interfaces

Command

ip -brief link

Explanation

- "ip" displays network configuration information.
- "-brief" produces concise output.
- "link" displays network interface information.

Observed interface information

The relevant interfaces were:

- "lo" — loopback interface.
- "enp0s3" — VM network interface.

The "enp0s3" interface had MAC address:

08:00:27:28:02:80

Additional command

sudo tcpdump -D

Explanation

- "sudo" provides the privileges required to access packet capture interfaces.
- "tcpdump" invokes the packet capture utility.
- "-D" lists available capture interfaces.

Observed result

Eight capture interfaces were listed.

The important interfaces for this practical were:

- "enp0s3"
- "any"
- "lo"

The "enp0s3" interface was used for most network monitoring exercises.

Interpretation

The correct interface must be selected before capturing traffic.

Capturing on the wrong interface may produce no relevant packets even when network communication is occurring elsewhere.

---

7. Initial Live Packet Capture

Command

sudo tcpdump -i enp0s3 -c 10

Explanation

- "sudo": provides the privileges needed for packet capture.
- "tcpdump": starts the packet capture utility.
- "-i enp0s3": selects the VM's network interface.
- "-c 10": stops after capturing ten matching packets.

Actual observations

The capture displayed SSH traffic between the VM and the NAT-side endpoint.

The packet output included TCP flags such as:

[.]
[P.]

It also showed packet data lengths, including:

length 196
length 36

The capture summary was:

10 packets captured
19 packets received by filter
0 packets dropped by kernel

Interpretation

The capture demonstrated that SSH communication was passing through "enp0s3".

The "[.]" notation represents ACK.

The "[P.]" notation represents PSH and ACK.

The packet data lengths describe the captured TCP payload length, not necessarily the size of the complete Ethernet frame.

SSH application data is encrypted, so packet payload sizes and timing were observable, but the protected terminal contents were not.

The difference between packets captured and packets received by the capture mechanism should also be understood: these counters describe capture processing, not necessarily the total number of packets transmitted by the remote application.

---

PART II — CAPTURING AND FILTERING NETWORK TRAFFIC

8. DNS Packet Capture

8.1 Objective

DNS translates hostnames into IP addresses.

The objective was to capture DNS queries and responses and identify:

- The client address.
- The DNS server address.
- The UDP source port.
- The DNS destination port.
- The query type.
- The DNS transaction ID.
- The returned records.

Command

sudo tcpdump -i enp0s3 -nn -c 10 'port 53'

Explanation

- "-i enp0s3": captures on the VM's network interface.
- "-nn": prevents hostname and service-name resolution.
- "-c 10": captures up to ten matching packets.
- "'port 53'": filters packets using source or destination port 53.

Port 53 is commonly used by DNS over UDP and TCP.

Actual captured packets

A controlled hostname lookup produced the following observed packets:

16:20:54.928167 IP 10.0.2.15.35515 > 192.168.0.1.53: 63356+ [1au] A? example.com. (40)
16:20:54.928261 IP 10.0.2.15.43207 > 192.168.0.1.53: 9884+ [1au] AAAA? example.com. (40)
16:20:55.017961 IP 192.168.0.1.53 > 10.0.2.15.35515: 63356 2/0/1 A 104.20.23.154, A 172.66.147.243 (72)
16:20:55.017961 IP 192.168.0.1.53 > 10.0.2.15.43207: 9884 2/0/1 AAAA 2606:4700:10::ac42:93f3, AAAA 2606:4700:10::6814:179a (96)

The capture summary was:

4 packets captured
4 packets received by filter
0 packets dropped by kernel

8.2 Packet interpretation

The first packet:

10.0.2.15.35515 > 192.168.0.1.53

represented an outbound DNS query.

- Source address: "10.0.2.15"
- Source port: "35515"
- Destination address: "192.168.0.1"
- Destination port: "53"
- DNS transaction ID: "63356"
- Query type: A
- Requested hostname: "example.com"

An A query requests IPv4 address records.

The second query:

10.0.2.15.43207 > 192.168.0.1.53

requested AAAA records.

An AAAA query requests IPv6 address records.

The third packet was a response to the A query.

Its transaction ID was also "63356", matching the original request.

The fourth packet was a response to the AAAA query.

Its transaction ID was "9884", matching the second request.

8.3 DNS results

The A response contained:

104.20.23.154
172.66.147.243

The AAAA response contained:

2606:4700:10::ac42:93f3
2606:4700:10::6814:179a

8.4 Security significance

DNS captures help analysts identify hostname lookups and the DNS servers being used.

An unfamiliar DNS destination or unusual query pattern can justify further investigation.

However, a DNS query alone does not establish that the requested hostname is malicious.

Context, reputation, frequency and subsequent network activity must also be considered.

---

9. SSH Traffic Filtering

Command

sudo tcpdump -i enp0s3 -nn -c 10 'tcp port 22'

Explanation

- "tcp" restricts the capture to TCP traffic.
- "port 22" matches packets where the source or destination port is 22.
- "-nn" displays numeric addresses and ports.
- "-c 10" stops after ten matching packets.

Actual observations

The capture showed communication between:

10.0.2.15:22
10.0.2.2:55454

The displayed packets included:

[P.]
[.]

The capture summary was:

10 packets captured
13 packets received by filter
0 packets dropped by kernel

Interpretation

The VM was receiving and transmitting SSH traffic.

The packet flags indicated TCP acknowledgement and data-transfer behaviour.

The SSH payload was encrypted.

The capture could establish that communication was taking place, but it could not reveal the protected terminal commands.

---

10. Filtering by Host Address

Command

sudo tcpdump -i enp0s3 -nn -c 10 'host 10.0.2.2'

Purpose

This filter matches traffic where the specified IP address appears as either the source or destination.

The following filters were also explored:

'src host 10.0.2.2'

This selects packets originating from "10.0.2.2".

'dst host 10.0.2.2'

This selects packets destined for "10.0.2.2".

Interpretation

The direction of communication matters.

A filter for "host" captures both directions, while "src host" and "dst host" restrict the capture according to the packet's source or destination address.

This is useful when investigating communication between a specific client and server.

---

11. Combining Multiple Capture Filters

Command

sudo tcpdump -i enp0s3 -nn -c 10 'tcp and src host 10.0.2.2 and dst port 22'

Explanation

The expression combines three conditions:

1. "tcp": packet must use TCP.
2. "src host 10.0.2.2": packet source must be "10.0.2.2".
3. "dst port 22": destination port must be 22.

The conditions are combined using logical AND.

All three conditions must match.

Interpretation

This selects TCP packets travelling from the NAT-side endpoint toward the VM's SSH port.

Combining protocol, host and port filters makes captures more targeted and reduces unrelated traffic.

---

12. Combining Alternative Ports

Command

sudo tcpdump -i enp0s3 -nn -c 10 'port 53 or port 22'

Explanation

The expression uses logical OR.

A packet is selected if either:

- Its source or destination port is 53.
- Its source or destination port is 22.

Actual observation

The short capture returned ten SSH packets.

No DNS packets appeared during that particular capture.

Interpretation

A filter can be correct even if only one of its alternatives produces traffic during the capture window.

The absence of DNS packets in a short capture does not prove DNS communication never occurred.

A DNS lookup may need to be generated while the capture is running.

---

PART III — TCP FLAGS AND CONNECTION BEHAVIOUR

13. Understanding TCP Flags

TCP uses control flags to manage connection establishment, data transfer and connection termination.

Important flags include:

Flag| Meaning| Purpose
SYN| Synchronise| Starts connection establishment
ACK| Acknowledgement| Acknowledges received sequence space
PSH| Push| Requests prompt delivery of buffered data to the receiving application
FIN| Finish| Indicates that a sender has finished transmitting data
RST| Reset| Aborts or resets a TCP connection
URG| Urgent| Indicates urgent pointer information

A TCP packet may carry multiple flags simultaneously.

For example:

- "[S]" represents SYN.
- "[S.]" represents SYN and ACK.
- "[.]" represents ACK.
- "[P.]" represents PSH and ACK.
- "[F.]" represents FIN and ACK.
- "[R.]" represents RST and ACK.

---

14. Capturing TCP SYN Traffic

Command

sudo tcpdump -i enp0s3 -nn -c 5 'tcp[tcpflags] & tcp-syn != 0'

Explanation

This expression examines the TCP flags field.

- "tcp[tcpflags]" accesses the TCP flags byte.
- "&" performs a bitwise AND.
- "tcp-syn" represents the SYN flag.
- "!= 0" means the SYN bit is set.

This filter matches packets containing SYN, including SYN-ACK packets.

Actual output

10:29:24.765719 IP 10.0.2.2.62395 > 10.0.2.15.22: Flags [S], seq 457152001, win 65535, options [mss 1460], length 0
10:29:24.765768 IP 10.0.2.15.22 > 10.0.2.2.62395: Flags [S.], seq 3315341357, ack 457152002, win 64240, options [mss 1460], length 0

Capture summary:

2 packets captured
3 packets received by filter
0 packets dropped by kernel

Interpretation

The first packet was a client SYN.

The second packet was a server SYN-ACK.

The server acknowledged the client's initial sequence number plus one:

457152002

This is consistent with TCP connection establishment.

The filter matched both packets because both contained the SYN flag.

---

15. Filtering Only Initial SYN Packets

Command

sudo tcpdump -i enp0s3 -nn -c 5 'tcp[tcpflags] & (tcp-syn|tcp-ack) == tcp-syn'

Explanation

This expression checks both SYN and ACK bits.

- "tcp-syn|tcp-ack" represents the combination of SYN and ACK flags.
- "&" selects those bits from the TCP flags field.
- "== tcp-syn" requires the result to contain SYN but not ACK.

This excludes SYN-ACK packets.

Actual observation

The capture displayed one initial SYN packet:

10:35:37.659383 IP 10.0.2.2.62413 > 10.0.2.15.22: Flags [S], seq 457152001, win 65535, options [mss 1460], length 0

Capture summary:

1 packet captured
2 packets received by filter
0 packets dropped by kernel

Interpretation

The filter selected the initial SYN packet rather than the SYN-ACK response.

This distinction is important when investigating connection attempts.

A SYN-only filter can help identify initial connection requests without matching the server's SYN-ACK response.

---

16. FIN and RST Investigation

16.1 Objective

The next investigation examined how the SSH TCP connection appeared to terminate at the packet level.

The goal was to determine whether the observed connection endings contained FIN or RST flags.

It was important to distinguish TCP transport behaviour from SSH application-level session behaviour.

16.2 Initial FIN filter

Command:

sudo tcpdump -i enp0s3 -nn -c 5 'tcp[tcpflags] & tcp-fin != 0'

Actual result:

0 packets captured

No FIN packet was captured during that collection window.

16.3 SSH-specific FIN filter

Command:

sudo tcpdump -i enp0s3 -nn -c 10 'tcp port 22 and tcp[tcpflags] & tcp-fin != 0'

Actual result:

0 packets captured
1 packet received by filter

The capture did not produce a FIN packet.

This did not prove that the SSH session could never terminate with FIN. It only described the packets observed during that collection.

16.4 Saving a packet capture

To avoid losing evidence when the terminal display changed, a capture was saved to a file.

Command:

sudo timeout 20s tcpdump -i enp0s3 -nn -s 96 -w /tmp/ssh-fin-test.pcap 'tcp port 22'

Explanation

- "sudo": grants packet capture privileges.
- "timeout 20s": limits the capture process to approximately twenty seconds.
- "-i enp0s3": selects the network interface.
- "-nn": disables address and port-name resolution.
- "-s 96": captures up to 96 bytes of each packet.
- "-w": writes captured packets to a file.
- "/tmp/ssh-fin-test.pcap": output capture file.
- "'tcp port 22'": filters SSH TCP traffic.

Actual summary

467 packets captured
467 packets received by filter
0 packets dropped by kernel

The saved capture was inspected afterwards.

16.5 FIN filter against the saved capture

The FIN filter returned no packet lines.

16.6 RST filter against the saved capture

Command:

sudo tcpdump -nn -tttt -r /tmp/ssh-fin-test.pcap 'tcp port 22 and tcp[tcpflags] & tcp-rst != 0'

Actual observed packet:

2026-11-12 11:06:39.505946 IP 10.0.2.2.62572 > 10.0.2.15.22: Flags [R.], seq 739142087, ack 1458300828, win 65535, length 0

Interpretation

A TCP packet with RST and ACK flags was observed.

The direction was:

10.0.2.2:62572 → 10.0.2.15:22

The packet reset the TCP connection from the perspective of the receiver.

A reset is not the same as a graceful TCP FIN exchange.

However, a TCP reset alone does not prove an attack or identify the cause of the reset.

---

17. Repeating the SSH Termination Investigation

17.1 Second capture

Another controlled capture was collected:

sudo timeout 30s tcpdump -i enp0s3 -nn -s 96 -w /tmp/ssh-graceful-test.pcap 'tcp port 22'

Actual capture summary

478 packets captured
478 packets received by filter
0 packets dropped by kernel

The FIN filter again produced no packet lines.

The RST filter returned:

2026-11-12 11:35:39.418734 IP 10.0.2.2.62656 > 10.0.2.15.22: Flags [R.], seq 960645979, ack 474848069, win 65535, length 0

17.2 Isolating the final packets

The final packets of the captured connection included:

11:35:39.417304 server -> client Flags [P.] seq 7904:8080 ack 5882 length 176
11:35:39.417535 client -> server ACK 8080
11:35:39.418208 client -> server Flags [P.] seq 5882:5918 ack 8080 length 36
11:35:39.418208 client -> server Flags [P.] seq 5918:5978 ack 8080 length 60
11:35:39.418734 client -> server Flags [R.] seq 5978 ack 8080 length 0

Interpretation

The capture showed data transfer followed by a reset packet from the client-side NAT endpoint.

The packet sequence demonstrates that TCP data was being exchanged before the reset.

It does not reveal the encrypted SSH application contents.

The absence of FIN packets in this capture is an observation about this particular captured connection, not proof that SSH always terminates using RST.

---

18. Correlating SSH Application Events with TCP Reset

18.1 Third capture

A further capture was saved:

sudo timeout 30s tcpdump -i enp0s3 -nn -s 96 -w /tmp/ssh-debug-correlated.pcap 'tcp port 22'

Actual capture summary

428 packets captured
428 packets received by filter
0 packets dropped by kernel

The FIN filter again returned no matching packet lines.

The RST filter returned:

2026-11-12 11:51:31.532384 IP 10.0.2.2.62706 > 10.0.2.15.22: Flags [R.], seq 1082756647, ack 1304597449, win 65535, length 0

18.2 Isolated connection packets

The connection included the following packet sequence:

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

Interpretation

The connection exchanged multiple data packets before the reset.

The repeated small payload lengths were observable at the TCP layer.

Windows OpenSSH verbose output also showed keystroke timing obfuscation beginning with an interval of approximately 20 milliseconds.

The packet timing and sizes are consistent with the presence of regular SSH client traffic, but the encrypted capture does not prove the contents or purpose of each payload.

18.3 TCP connection establishment

The same capture included the connection's initial SYN exchange:

2026-11-12 11:51:23.127127 client 10.0.2.2.62706 > server 10.0.2.15.22 Flags [S], seq 1082752001
2026-11-12 11:51:23.127169 server > client Flags [S.], seq 1304590289, ack 1082752002

The connection was established before the later data exchange and reset.

---

19. Correlating the Reset with Windows SSH Logs

19.1 Windows OpenSSH verbose output

The Windows SSH client was run with verbose logging during a controlled session.

The relevant output included:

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

19.2 SSH protocol interpretation

The relevant SSH protocol message types were:

Message type| Meaning
96| SSH_MSG_CHANNEL_EOF
98| SSH_MSG_CHANNEL_REQUEST
97| SSH_MSG_CHANNEL_CLOSE
1| SSH_MSG_DISCONNECT

The Windows client reported:

Exit status 0

This is evidence that the SSH command or session completed successfully at the application layer.

The client received an EOF, processed the exit-status request, received channel closure and sent its own close and disconnect messages.

19.3 SSH service journal

The following command was used:

sudo journalctl -u ssh --since "2026-11-12 11:51:20" --until "2026-11-12 11:51:40" --no-pager

Actual relevant output

Nov 12 11:51:26 lab-base sshd[7189]: Accepted publickey for atlas_admin from 10.0.2.2 port 62706 ssh2: ED25519 SHA256:...
Nov 12 11:51:26 lab-base sshd[7189]: pam_unix(sshd:session): session opened for user atlas_admin(uid=1000) by atlas_admin(uid=0)

The SSH session was authenticated successfully using a public key.

19.4 Authentication log

The following command was used:

sudo grep 'sshd\[7189\]' /var/log/auth.log

Actual output

2026-11-12T11:51:26.647542+00:00 lab-base sshd[7189]: Accepted publickey for atlas_admin from 10.0.2.2 port 62706 ssh2: ED25519 SHA256:...
2026-11-12T11:51:26.653986+00:00 lab-base sshd[7189]: pam_unix(sshd:session) session opened for user atlas_admin(uid=1000) by atlas_admin(uid=0)
2026-11-12T11:51:31.529045+00:00 lab-base sshd[7189]: pam_unix(sshd:session) session closed for user atlas_admin

19.5 Correlation

The PAM session closed at:

11:51:31.529045

The TCP reset was captured at:

11:51:31.532384

The difference was approximately 3.3 milliseconds.

This is strong temporal evidence that the SSH application session ended before the reset was observed in the packet capture.

The Windows client also reported an exit status of zero.

19.6 Final assessment

The combined evidence supports these findings:

- SSH public-key authentication succeeded.
- The SSH session opened.
- The application-level session completed successfully.
- The Windows SSH client reported exit status zero.
- The Linux PAM session closed.
- A TCP RST packet was subsequently observed from the client-side NAT endpoint.
- No FIN packet was observed in the three examined captures.

However, the exact reason the TCP reset was generated was not established.

Possible explanations could involve client socket shutdown behaviour or the VirtualBox NAT path, but neither explanation was proven by the collected evidence.

Final conclusion: The SSH session completed successfully at the application layer, while the captured TCP connection ended with an RST packet. The cause of the reset remains unresolved. There is no evidence in this investigation that it represented malicious activity.

---

20. Important Capture Troubleshooting

Several experiments revealed practical limitations and problems that are important to document.

20.1 Live packet capture feedback loop

During an early investigation, tcpdump was run interactively in the same SSH session whose traffic was being monitored.

This caused a feedback loop.

The terminal output produced by tcpdump travelled through SSH. Because the SSH traffic itself was being captured, the capture displayed more SSH packets.

This resulted in repeated patterns of:

[P.]
[.]

The terminal's output was generating traffic that the capture then displayed.

This made live terminal inspection noisy and difficult to interpret.

Correction

The capture was saved to a file instead of continuously printed to the monitored SSH terminal.

For example:

sudo tcpdump -i enp0s3 -nn -s 96 -w /tmp/ssh-debug-correlated.pcap 'tcp port 22'

The saved file could then be inspected after capture completion.

This reduced the feedback loop caused by displaying the capture over the same SSH connection.

Lesson: When monitoring an SSH connection, saving packets to a file and inspecting them afterwards is often preferable to displaying every packet in the same terminal.

20.2 No FIN packets captured

Several FIN filters produced no matching packets.

This was initially unexpected because FIN is commonly associated with graceful TCP termination.

The investigation then saved full short captures and inspected the RST packets separately.

The result was three captures with RST packets and no observed FIN packets.

This did not prove that all SSH sessions terminate this way.

It only described the captured sessions.

Lesson: An empty filter result must be interpreted within the capture's time window and scope.

20.3 DNS capture returned zero packets

An initial DNS capture used:

sudo timeout 15s tcpdump -i enp0s3 -nn -s 96 -w /tmp/dns-investigation.pcap 'port 53'

Actual output

tcpdump: listening on enp0s3, link-type EN10MB (Ethernet), snapshot length 96 bytes
0 packets captured
0 packets received by filter
0 packets dropped by kernel

Interpretation

No matching DNS packets were captured during that fifteen-second interval.

A possible explanation was that the DNS lookup had occurred before the capture began or that a cached result avoided a new external DNS query.

An empty capture does not prove that DNS was unavailable.

20.4 Background capture and permission error

A subsequent attempt used a background capture:

sudo timeout 20s tcpdump -i enp0s3 -nn -s 96 -w /tmp/dns-investigation.pcap 'port 53' &
capture_pid=$!
sleep 2
resolvectl query example.net
wait "$capture_pid"

The terminal input was pasted awkwardly during the experiment.

The capture process reported:

Permission denied

The output file was inspected with:

ls -l /tmp/dns-investigation.pcap

Actual output:

-rw-r--r-- 1 tcpdump tcpdump 24 Nov 12 15:08 /tmp/dns-investigation.pcap

The 24-byte file was consistent with a pcap global header without captured packet records.

Interpretation and correction

The use of "timeout" can result in tcpdump dropping privileges to its configured capture account.

In this experiment, the file was created but the background capture did not successfully collect the intended packets.

Rather than assuming the capture was working, the permissions error was investigated and the method was changed.

20.5 Successful DNS capture method

The corrected method used tcpdump directly in the first SSH session:

sudo tcpdump -i enp0s3 -nn -s 96 -c 10 -w /tmp/dns-investigation-2.pcap 'port 53'

The capture waited for matching packets.

A second SSH session was then used to generate DNS queries:

resolvectl query example.net
resolvectl query example.org

The first lookup reported that the result was available from cache/network.

The second lookup for "example.org" returned address records and took approximately 47.1 milliseconds.

The first capture session was stopped with Ctrl+C after the relevant traffic had been collected.

Actual capture summary

6 packets captured
6 packets received by filter
0 packets dropped by kernel

This approach successfully collected the DNS packets.

Lesson: Start the capture before generating the activity being investigated. Verify that the capture has actually received packets before interpreting an empty or incomplete file.

---

21. DNS Packet Analysis

21.1 Reading the saved capture

The successful DNS capture was inspected using:

sudo tcpdump -nn -tttt -r /tmp/dns-investigation-2.pcap

Explanation

- "-nn": keeps addresses and ports numeric.
- "-tttt": displays detailed date and time timestamps.
- "-r": reads an existing packet capture file.

Actual observed output

reading from file /tmp/dns-investigation-2.pcap, link-type EN10MB (Ethernet), snapshot length 96
2026-11-12 15:13:56.944515 IP 10.0.2.15.45042 > 192.168.0.1.53: 49296+ [1au] A? example.net. (40)
2026-11-12 15:13:56.954653 IP 192.168.0.1.53 > 10.0.2.15.45042: 49296 2/0/1 A 172.66.175.59, (72)
2026-11-12 15:15:02.128202 IP 10.0.2.15.59660 > 192.168.0.1.53: 43548+ [1au] A? example.org. (40)
2026-11-12 15:15:02.128308 IP 10.0.2.15.42423 > 192.168.0.1.53: 7629+ [1au] AAAA? example.org. (40)
2026-11-12 15:15:02.172633 IP 192.168.0.1.53 > 10.0.2.15.59660: 43548 2/0/1 A 104.20.26.136, (72)
2026-11-12 15:15:02.172633 IP 192.168.0.1.53 > 10.0.2.15.42423: 7629 2/0/1 AAAA [|domain]

21.2 Packet interpretation

The first query:

10.0.2.15.45042 > 192.168.0.1.53

was an A query for "example.net".

Its transaction ID was:

49296

The response used the same transaction ID:

49296

The returned A record was:

172.66.175.59

The second hostname generated two queries.

The A query:

10.0.2.15.59660 > 192.168.0.1.53

had transaction ID:

43548

The AAAA query:

10.0.2.15.42423 > 192.168.0.1.53

had transaction ID:

7629

Their responses used the corresponding transaction IDs.

The A response returned:

104.20.26.136

The AAAA response was partially truncated in the capture output.

21.3 DNS transaction IDs

The transaction ID helps associate a DNS response with the query that initiated it.

It is important when several DNS queries are in progress simultaneously.

The matching transaction IDs in this capture provided evidence that the displayed responses corresponded to the observed requests.

21.4 DNS response lifetime

A later verbose capture displayed DNS record lifetimes:

[37s]
[45s]
[3m32s]

These values represent remaining DNS record TTL information.

TTL means Time To Live.

In DNS, TTL describes how long a record may remain cached before it should be refreshed.

It must not be confused with the IP packet's TTL field.

21.5 DNS over UDP

The packet output showed IPv4 DNS packets.

IPv4 protocol number 17 represents UDP.

DNS commonly uses UDP for ordinary queries and responses, although DNS can also use TCP.

UDP is connectionless. It does not establish a TCP-style connection with SYN, SYN-ACK and ACK.

---

22. Verbose DNS Analysis and Capture Limitations

Command

sudo tcpdump -nn -vvv -r /tmp/dns-investigation-2.pcap 'port 53 and host 192.168.0.1'

Explanation

- "-nn": numeric addresses and ports.
- "-vvv": very verbose packet decoding.
- "-r": read the saved capture.
- "port 53": DNS traffic.
- "host 192.168.0.1": traffic involving the DNS server.

Actual observations

The verbose output included:

IP (tos 0x0, ttl 64, id 7193, offset 0, flags [none], proto UDP (17), length 68)

It also included:

IP (tos 0x0, ttl 64, id 27216, offset 0, flags [none], proto UDP (17), length 100)

And for the "example.org" queries:

IP (tos 0x0, ttl 64, id 38744, offset 0, flags [none], proto UDP (17), length 68)
IP (tos 0x0, ttl 64, id 19203, offset 0, flags [none], proto UDP (17), length 68)

The output showed the DNS queries and responses.

22.1 IP header fields

The verbose output provided several IPv4 header fields.

Field| Example| Meaning
TOS| "0x0"| Type of Service / differentiated services field
TTL| "64"| IP packet Time To Live
ID| "7193"| IPv4 identification field
Offset| "0"| Fragment offset
Flags| "[none]"| No IPv4 fragmentation flags displayed
Protocol| "UDP (17)"| Transport protocol
Length| "68"| Total IPv4 packet length

22.2 UDP checksum warnings

The capture also displayed warnings similar to:

[bad udp cksum 0xccf9 -> 0xf6b3!]

This was observed on outgoing DNS packets.

A likely explanation is checksum offload behaviour in the virtual networking path.

Checksum offloading can mean that a packet capture observes an outgoing packet before the network adapter or virtual networking layer has completed checksum calculation.

Therefore, an apparent outgoing checksum mismatch in a local capture is not automatically proof of packet corruption or malicious activity.

The capture alone did not establish the precise cause of the warning.

22.3 Snapshot length and DNS truncation

The capture used:

-s 96

This limited the captured packet snapshot to 96 bytes.

Some DNS responses were therefore partially truncated.

The output included:

[|domain]

This indicates that tcpdump could not decode the complete DNS portion because the captured data ended before the full structure was available.

It does not necessarily indicate that the original DNS packet was malformed.

Lesson: Capture length affects the evidence available for analysis. A short snapshot may be sufficient for header and flag inspection but insufficient for complete DNS payload analysis.

---

PART IV — NETWORK BASELINE AND SYSTEM CONTEXT

23. Active Connections and Listening Sockets

During the end-to-end investigation, the VM's active sockets were inspected again.

Command

sudo ss -tulpen

Actual observed output

udp UNCONN 0 0 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=16)) uid:992 ino:6048 sk:1001 cgroup:/system.slice/systemd-resolved.service
udp UNCONN 0 0 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=14)) uid:992 ino:6046 sk:1002 cgroup:/system.slice/systemd-resolved.service
udp UNCONN 0 0 10.0.2.15%enp0s3:68 0.0.0.0:* users:(("systemd-network",pid=464,fd=21)) uid:998 ino:7175 sk:1003 cgroup:/system.slice/systemd-networkd.service
tcp LISTEN 0 4096 0.0.0.0:22 0.0.0.0:* users:(("sshd",pid=708,fd=3),("systemd",pid=1,fd=86)) ino:6778 sk:2 cgroup:/system.slice/ssh.socket
tcp LISTEN 0 4096 127.0.0.53%lo:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=15)) uid:992 ino:6047 sk:3 cgroup:/system.slice/systemd-resolved.service
tcp LISTEN 0 4096 127.0.0.54:53 0.0.0.0:* users:(("systemd-resolve",pid=437,fd=17)) uid:992 ino:6049 sk:4 cgroup:/system.slice/systemd-resolved.service
tcp LISTEN 0 4096 [::]:22 [::]:* users:(("sshd",pid=708,fd=4),("systemd",pid=1,fd=87)) ino:7179 sk:5 cgroup:/system.slice/ssh.socket

Interpretation

The output showed:

- Local DNS resolver sockets on "127.0.0.53" and "127.0.0.54".
- DHCP-related UDP socket on "10.0.2.15:68".
- SSH listening on IPv4 wildcard address "0.0.0.0:22".
- SSH listening on IPv6 wildcard address "[::]:22".
- SSH socket activation associated with "ssh.socket".

The "cgroup" field helped associate sockets with system services.

The presence of both "sshd" and PID 1 in the SSH listener output was consistent with systemd socket activation.

This does not imply that two independent SSH servers were running.

---

24. Firewall and Network Interface Observations

24.1 UFW

Command:

sudo ufw status verbose

Actual result:

Status: inactive

24.2 nftables

Command:

sudo nft list ruleset

Actual result:

The command returned without displaying any rules.

24.3 Network interface statistics

Command:

ip -s link show enp0s3

Actual output:

2: enp0s3: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP mode DEFAULT group default qlen 1000
    link/ether 08:00:27:28:02:80 brd ff:ff:ff:ff:ff:ff
    RX:  bytes packets errors dropped missed mcast
         5351804 43598 0 0 0 52
    TX:  bytes packets errors dropped carrier collsns
         3041394 24166 0 0 0 0

24.4 Interpretation

The interface was operational.

The counters showed no recorded errors or drops in the displayed snapshot.

These counters were cumulative and could not independently establish whether traffic was legitimate.

---

25. IP Address and Routing Inspection

Command

ip -brief address show enp0s3

Actual output

enp0s3 UP 10.0.2.15/24 metric 100 fd17:625c:f037:2:a00:27ff:fe28:280/64 fe80::a00:27ff:fe28:280/64

Interpretation

The interface had:

- IPv4 address "10.0.2.15/24".
- IPv6 unique local address "fd17:625c:f037:2:a00:27ff:fe28:280/64".
- IPv6 link-local address "fe80::a00:27ff:fe28:280/64".

Routing table

Command:

ip route

Actual output

default via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100
10.0.2.0/24 dev enp0s3 proto kernel scope link src 10.0.2.15 metric 100
10.0.2.2 dev enp0s3 proto dhcp scope link src 10.0.2.15 metric 100
192.168.0.1 via 10.0.2.2 dev enp0s3 proto dhcp src 10.0.2.15 metric 100

Interpretation

The default route used gateway:

10.0.2.2

The VM's directly connected IPv4 subnet was:

10.0.2.0/24

The physical LAN router address "192.168.0.1" was reached through the VirtualBox NAT gateway.

The guest was not directly attached to the physical LAN subnet.

This is important when interpreting remote addresses and network exposure.

---

26. Neighbour Table Inspection

Command

ip neigh show

Actual output

10.0.2.2 dev enp0s3 lladdr 52:54:00:12:35:00 REACHABLE
fe80::2 dev enp0s3 lladdr 52:54:00:12:35:00 router STALE
fd17:625c:f037:2::3 dev enp0s3 lladdr 52:54:00:12:35:00 router STALE
fd17:625c:f037:2::2 dev enp0s3 lladdr 52:54:00:12:35:00 router STALE

Interpretation

The IPv4 gateway entry was:

10.0.2.2

Its state was "REACHABLE".

The IPv6 entries were marked "STALE".

"STALE" means the cached neighbour information has not recently been confirmed. It does not automatically mean the neighbour is offline or suspicious.

The same MAC address appeared for these gateway-related entries:

52:54:00:12:35:00

This was consistent with the virtual networking environment.

Lesson: Neighbour state should be interpreted according to the meaning of the state rather than assuming that a stale entry is an attack indicator.

---

PART V — DNS AND PROCESS CORRELATION

27. Active DNS Socket Inspection

Command

sudo ss -unp

Actual output

Recv-Q Send-Q Local Address:Port Peer Address:Port Process
0 0 10.0.2.15:54595 192.168.0.1:53 users:(("systemd-resolve",pid=437,fd=22))

Interpretation

The socket represented DNS communication from:

10.0.2.15:54595

to:

192.168.0.1:53

The local port "54595" was an ephemeral source port.

The destination port "53" was the DNS service port.

The process was:

systemd-resolve

with PID:

437

UDP is connectionless. The "ss" output does not represent a TCP-style established session, even when a UDP socket is displayed with a peer endpoint.

---

28. Inspecting the DNS Process

Command

ps -fp 437

Actual output

UID          PID    PPID  C STIME TTY          TIME CMD
systemd+     437       1  0 09:29 ?        00:00:00 /usr/lib/systemd/systemd-resolved

Interpretation

Field| Value| Meaning
UID| "systemd+"| Dedicated system account, shortened for display
PID| "437"| Process ID
PPID| "1"| Parent process is systemd
C| "0"| CPU utilisation field
TTY| "?"| No controlling terminal
CMD| "systemd-resolved"| DNS resolver daemon

This supported the identification of the DNS socket as belonging to the system resolver.

The process-to-socket relationship had already been established in the socket output; this command provided additional process identity information.

---

29. DNS Resolver Configuration

Command

resolvectl status

Actual output

Global
         Protocols: -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  resolv.conf mode: stub

Link 2 (enp0s3)
    Current Scopes: DNS
         Protocols: +DefaultRoute -LLMNR -mDNS -DNSOverTLS DNSSEC=no/unsupported
  Current DNS Server: fd17:625c:f037:2::3
         DNS Servers: 192.168.0.1 fd17:625c:f037:2::3
          DNS Domain: tail8dae02.ts.net lan

Interpretation

The resolver was operating in stub mode.

The configured DNS servers included:

192.168.0.1
fd17:625c:f037:2::3

The selected DNS server at the time of this observation was the IPv6 address:

fd17:625c:f037:2::3

The resolver configuration showed:

- LLMNR disabled.
- mDNS disabled.
- DNS-over-TLS disabled.
- DNSSEC reported as no/unsupported.

This information is useful when investigating how DNS requests are resolved and whether encrypted DNS transport or DNSSEC validation is enabled.

Important distinction

DNSSEC and DNS encryption are different mechanisms.

DNSSEC concerns authentication and integrity of DNS data.

DNS-over-TLS concerns encryption of DNS transport.

The displayed configuration did not show DNS-over-TLS enabled or DNSSEC validation available.

---

30. Controlled DNS Query

Command

resolvectl query example.com

Actual output

example.com: 172.66.147.243 -- link: enp0s3
             104.20.23.154 -- link: enp0s3
             2606:4700:10::ac42:93f3
             2606:4700:10::6814:179a

-- Information acquired via protocol DNS in 84.6ms.
-- Data is authenticated: no; Data was acquired via local or encrypted transport: no
-- Data from: network

Interpretation

The lookup returned IPv4 and IPv6 records.

The resolver reported that the data was not authenticated and was not acquired through local or encrypted transport.

The result was acquired from the network.

This provided additional context for the DNS packet capture investigation.

---

PART VI — SYSTEM SERVICES AND LEGITIMATE BACKGROUND ACTIVITY

31. Enabled Services

Initial command

systemctl list-unit-files --type=service --state=enabled

Actual result

The command listed 48 enabled service unit files.

The output included services such as:

apparmor.service                       enabled enabled
cron.service                           enabled enabled
rsyslog.service                        enabled enabled
ssh.service                            enabled enabled
sysstat.service                        enabled enabled
systemd-networkd.service               enabled enabled
systemd-resolved.service               enabled enabled
systemd-timesyncd.service              enabled enabled
ufw.service                            enabled enabled
unattended-upgrades.service            enabled enabled

The full observation included 48 enabled service unit files.

Important distinction

An enabled service unit file is configured to be started through its associated activation mechanism.

It does not necessarily mean that the service is currently running.

---

32. An Incorrect Service Inspection Attempt

The following command was initially used:

systemctl list-unit-files --type=service --state=running

Actual output

UNIT FILE STATE PRESET

0 unit files listed.

Why this happened

"list-unit-files" lists installed unit files and their enablement states.

"running" is a runtime service state, not an ordinary unit-file enablement state.

The command therefore did not provide the intended list of running services.

Corrected command

systemctl list-units --type=service --state=running

This queries loaded service units and filters for running state.

Actual result

The corrected command listed 19 running service units.

The output included:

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

The command reported:

19 loaded units listed.

Interpretation

The comparison demonstrated the difference between:

- Enabled service unit files.
- Loaded service units.
- Currently running services.

A service may be enabled but not running at the moment of inspection.

Some services may be static or socket-activated rather than enabled in the ordinary way.

Lesson: Select the correct systemd inspection command for the state being investigated.

---

33. Investigating ModemManager

Command

systemctl status ModemManager.service --no-pager

Observations

The service was:

- Loaded.
- Enabled.
- Active and running.
- Started at approximately 09:29:57 UTC.
- Running with PID 702.
- Using approximately 8.1 MB of memory.
- Showing 336 milliseconds of CPU time.

The log included:

couldn't check support for device '/sys/devices/pci0000:00/0000:00:03.0': not supported by any plugin

Hardware identification

Command:

lspci -nn -s 00:03.0

Actual output

00:03.0 Ethernet controller [0200]: Intel Corporation 82540EM Gigabit Ethernet Controller [8086:100e] (rev 02)

Interpretation

The device was an Intel 82540EM Ethernet controller, consistent with a VirtualBox virtual network adapter.

ModemManager had encountered hardware that was not supported by any of its plugins.

This did not establish that the system contained an unexpected modem or malicious network component.

Security lesson: Service log warnings must be interpreted alongside hardware and system context.

---

34. Investigating multipathd

Command

systemctl status multipathd.service --no-pager

Observations

The service was:

- Loaded and enabled.
- Active and running.
- Started at approximately 09:29:52 UTC.
- Running with PID 357.
- Using approximately 21.7 MB of memory.
- Associated with "multipathd.socket".

The service logs included:

modprobe dm-multipath
reconfigure: setting up paths and maps

Additional inspection

sudo multipath -ll

Actual result

The command returned no output.

Interpretation

No configured multipath maps were displayed.

This did not prove that the service was compromised or necessarily unnecessary.

The service state and the absence of displayed maps are separate observations.

---

35. Investigating fwupd

Command

systemctl status fwupd.service --no-pager

Observations

The service was:

- Loaded as a static unit.
- Active and running.
- Started at approximately 10:13:31 UTC.
- Running with PID 5932.
- Using approximately 33.1 MB of memory.
- Showing a peak memory value of approximately 216 MB.
- Showing approximately 6.19 seconds of CPU time.

Detailed log inspection

systemctl status fwupd.service --no-pager -l

Actual log excerpt

Nov 12 10:13:30 lab-base systemd[1]: Starting fwupd.service - Firmware update daemon...
Nov 12 10:13:31 lab-base fwupd[5932]: 10:13:31.435 FuEngine failed to add device /sys/devices/pci0000:00/0000:00:01.1/ata1/host0/target0:0:0/0:0:0:0/block/sr0: failed to subclass open: failed to open /dev/sr0: Operation not permitted
Nov 12 10:13:31 lab-base fwupd[5932]: 10:13:31.448 FuEngine failed to add device /sys/devices/pci0000:00/0000:00:01.1/ata1/host0/target0:0:0/0:0:0:0/block/sr0: failed to subclass open: failed to open /dev/sr0: Operation not permitted
Nov 12 10:13:31 lab-base fwupd[5932]: 10:13:31.586 FuMain fwupd 2.0.20 ready for requests (locale en_US.UTF-8)
Nov 12 10:13:31 lab-base systemd[1]: Started fwupd.service - Firmware update daemon.

Interpretation

The device path ended in:

/dev/sr0

This is associated with an optical drive.

fwupd could not open that device, but the daemon subsequently reported that it was ready for requests.

The service successfully started according to systemd.

The warning was not proof of system compromise.

Security lesson: A service can log a device-access warning and still start successfully. Logs must be interpreted in their full sequence and context.

---

36. Cron Activity and Background Jobs

36.1 Authentication log inspection

Command:

sudo tail -n 20 /var/log/auth.log

Actual observations

The log included:

- Several sudo commands executed by "atlas_admin".
- Root CRON sessions around 12:05, 12:15, 12:17, 12:25, 12:35 and 12:45 UTC.

These were background activity records.

A CRON session should not automatically be classified as suspicious.

The scheduled task responsible for an event should be investigated where possible.

36.2 Systemd timers

Command:

sudo systemctl list-timers --all

Observations

The system displayed 17 timers.

Examples included:

- "sysstat-collect.timer"
- "apt-daily.timer"
- "apt-daily-upgrade.timer"
- "logrotate.timer"
- "man-db.timer"
- "fstrim.timer"

The "sysstat-collect.timer" entry showed a scheduled collection at approximately 13:00 UTC, with the previous activation at 12:50:10 UTC.

Important distinction

Systemd timers and cron jobs are different scheduling mechanisms.

A CRON record must not automatically be attributed to a systemd timer.

Their schedules and associated services should be inspected separately.

36.3 Inspecting cron.d

Command:

sudo ls -la /etc/cron.d/

Actual output

total 20
drwxr-xr-x   2 root root 4096 Sep  9 06:44 .
drwxr-xr-x 109 root root 4096 Nov 12 09:36 ..
-rw-r--r--   1 root root  201 Apr  8  2024 e2scrub_all
-rw-r--r--   1 root root  102 Sep  9 06:44 .placeholder
-rw-r--r--   1 root root  396 Sep  9 06:44 sysstat

36.4 Inspecting the sysstat schedule

Command:

sudo cat /etc/cron.d/sysstat

Actual output

# The first element of the path is a directory where the debian-sa1
# script is located
PATH=/usr/lib/sysstat:/usr/sbin:/usr/sbin:/usr/bin:/sbin:/bin

# Activity reports every 10 minutes everyday
5-55/10 * * * * root command -v debian-sa1 > /dev/null && debian-sa1 1 1

# Additional run at 23:59 to rotate the statistics file
59 23 * * * root command -v debian-sa1 > /dev/null && debian-sa1 60 2

36.5 Understanding the schedule

The first cron expression:

5-55/10 * * * *

means every ten minutes beginning at minute 5 and ending at minute 55 of every hour.

The scheduled minutes are:

05, 15, 25, 35, 45, 55

The second entry:

59 23 * * *

runs at 23:59 every day.

36.6 Understanding the command

The first command:

command -v debian-sa1

checks whether the executable is available in the command search path.

The redirection:

> /dev/null

discards standard output.

The operator:

&&

means that the command after it runs only if the command before it succeeds.

The scheduled command:

debian-sa1 1 1

collects system performance statistics.

36.7 Correlation

The observed CRON entries at minutes 05, 15, 25, 35 and 45 aligned with the sysstat schedule.

The entry at 12:17 did not match that schedule.

It was therefore not attributed to sysstat.

This is an important example of avoiding unsupported attribution.

Security lesson: Scheduled background activity is common on Linux. Analysts should inspect schedules and associated commands before deciding whether a background event is unusual.

---

PART VII — END-TO-END INVESTIGATION

37. Investigation Objective

The final investigation aimed to identify and assess an unfamiliar outbound network connection observed on the Ubuntu VM.

The process was not to immediately block the destination or label it malicious.

Instead, the investigation examined:

1. The active socket.
2. The associated process information.
3. The timing of the connection.
4. APT background activity.
5. Configured Ubuntu repository sources.
6. DNS resolution of repository hostnames.
7. Available APT log evidence.

The final result had to distinguish confirmed observations from the most plausible explanation.

---

38. Establishing the Investigation Time

Command

date -u

Actual output

Thu Nov 12 03:22:44 PM UTC 2026

The investigation baseline was approximately:

2026-11-12 15:22:44 UTC

This timestamp was used when correlating the socket observation with system logs.

---

39. Inspecting Active Connections

Command

sudo ss -tunap

Actual observed output

Netid         State          Recv-Q         Send-Q                    Local Address:Port                   Peer Address:Port          Process
udp           ESTAB          0              0                             10.0.2.15:32775                   192.168.0.1:53             users:(("systemd-resolve",pid=437,fd=22))
udp           UNCONN         0              0                            127.0.0.54:53                          0.0.0.0:*              users:(("systemd-resolve",pid=437,fd=16))
udp           UNCONN         0              0                         127.0.0.53%lo:53                          0.0.0.0:*              users:(("systemd-resolve",pid=437,fd=14))
udp           UNCONN         0              0                      10.0.2.15%enp0s3:68                          0.0.0.0:*              users:(("systemd-network",pid=464,fd=21))
tcp           LISTEN         0              4096                            0.0.0.0:22                          0.0.0.0:*              users:(("sshd",pid=708,fd=3),("systemd",pid=1,fd=86))
tcp           LISTEN         0              4096                      127.0.0.53%lo:53                          0.0.0.0:*              users:(("systemd-resolve",pid=437,fd=15))
tcp           LISTEN         0              4096                         127.0.0.54:53                          0.0.0.0:*              users:(("systemd-resolve",pid=437,fd=17))
tcp           ESTAB          0              0                             10.0.2.15:22                         10.0.2.2:62033          users:(("sshd",pid=5868,fd=4),("sshd",pid=5812,fd=4))
tcp           ESTAB          0              0                             10.0.2.15:52574                  91.189.92.24:80             users:(("http",pid=8217,fd=3))
tcp           ESTAB          0              0                             10.0.2.15:22                         10.0.2.2:63760          users:(("sshd",pid=7732,fd=4),("sshd",pid=7652,fd=4))
tcp           LISTEN         0              4096                               [::]:22                             [::]:*              users:(("sshd",pid=708,fd=4),("systemd",pid=1,fd=87))

39.1 Baseline classification

The output contained several familiar services.

DNS

10.0.2.15:32775 → 192.168.0.1:53

The process was "systemd-resolve", PID 437.

Local DNS resolver

The VM had DNS sockets bound to:

127.0.0.53:53
127.0.0.54:53

DHCP

The VM had a UDP socket on port 68 associated with "systemd-network", PID 464.

SSH listeners

SSH was listening on IPv4 and IPv6 wildcard addresses.

Administrative SSH sessions

Two SSH connections were visible:

10.0.2.15:22 → 10.0.2.2:62033
10.0.2.15:22 → 10.0.2.2:63760

These were the administrative sessions used during the practical.

They were not terminated as part of the investigation.

39.2 Unfamiliar outbound connection

The new connection was:

10.0.2.15:52574 → 91.189.92.24:80

The socket was associated with:

http
PID 8217

This was the main subject of the investigation.

The destination port was TCP port 80, commonly used for HTTP.

However, the port number alone did not identify the application purpose.

---

40. Attempting to Inspect the Process

Command

sudo readlink -f /proc/8217/exe

Actual result

The command returned no output and no error.

Interpretation

The process may have exited between the original socket snapshot and the executable inspection.

The command did not provide a verified executable path.

No executable identity was invented or assumed.

Second inspection

sudo ss -tnp | grep '91.189.92.24'

Actual result

No output was returned.

Interpretation

The connection was no longer present when the second socket inspection occurred.

This demonstrated an important limitation of investigating short-lived connections.

A process and its socket can disappear before an analyst has time to collect additional evidence.

The original observation remains valid, but the later absence of the connection does not reveal its contents or initiating activity.

---

41. Inspecting APT Background Activity

The next step was to examine package-management service activity around the observation time.

Command

sudo journalctl -u apt-daily.service -u apt-daily-upgrade.service --since today --no-pager

Actual output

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

41.1 Interpretation

Two different APT services appeared in the logs.

apt-daily-upgrade.service

This service performed daily upgrade and clean activities.

It ran at approximately 09:35 UTC and completed successfully.

The log included a Python deprecation warning concerning "fork()" in a multithreaded process.

The warning did not prevent the service from completing successfully.

apt-daily.service

This service performed daily package download activities.

It started at:

15:22:30 UTC

It completed at:

15:25:09 UTC

The unfamiliar connection was observed at approximately:

15:22:44 UTC

The timing was therefore consistent with the APT download activity.

However, timing alone cannot establish that the specific connection belonged to APT.

---

42. Inspecting Configured Package Repositories

Command

apt-cache policy

Actual output

Package files:
 100 /var/lib/dpkg/status
     release a=now
 500 http://security.ubuntu.com/ubuntu noble-security/multiverse amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-security,n=noble,l=Ubuntu,c=multiverse,b=amd64
     origin security.ubuntu.com
 500 http://security.ubuntu.com/ubuntu noble-security/universe amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-security,n=noble,l=Ubuntu,c=universe,b=amd64
     origin security.ubuntu.com
 500 http://security.ubuntu.com/ubuntu noble-security/restricted amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-security,n=noble,l=Ubuntu,c=restricted,b=restricted,b=amd64
     origin security.ubuntu.com
 500 http://security.ubuntu.com/ubuntu noble-security/main amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-security,n=noble,l=Ubuntu,c=main,b=amd64
     origin security.ubuntu.com
 100 http://ng.archive.ubuntu.com/ubuntu noble-backports/multiverse amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-backports,n=noble,l=Ubuntu,c=multiverse,b=amd64
     origin ng.archive.ubuntu.com
 100 http://ng.archive.ubuntu.com/ubuntu noble-backports/universe amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-backports,n=noble,l=Ubuntu,c=universe,b=amd64
     origin ng.archive.ubuntu.com
 100 http://ng.archive.ubuntu.com/ubuntu noble-backports/main amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-backports,n=noble,l=Ubuntu,c=main,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble-updates/multiverse amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-updates,n=noble,l=Ubuntu,c=multiverse,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble-updates/universe amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-updates,n=noble,l=Ubuntu,c=universe,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble-updates/restricted amd64 Packages
     release v=24.04,o=Ubuntu,a=noble-updates,n=noble,l=Ubuntu,c=restricted,b=restricted,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble-updates/main amd64 Packages
     release v=24.04,o=Ubuntu,a=noble,n=noble,l=Ubuntu,c=main,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble/multiverse amd64 Packages
     release v=24.04,o=Ubuntu,a=noble,n=noble,l=Ubuntu,c=multiverse,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble/universe amd64 Packages
     release v=24.04,o=Ubuntu,a=noble,n=noble,l=Ubuntu,c=universe,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble/restricted amd64 Packages
     release v=24.04,o=Ubuntu,a=noble,n=noble,l=Ubuntu,c=restricted,b=restricted,b=amd64
     origin ng.archive.ubuntu.com
 500 http://ng.archive.ubuntu.com/ubuntu noble/main amd64 Packages
     release v=24.04,o=Ubuntu,a=noble,n=noble,l=Ubuntu,c=main,b=amd64
     origin ng.archive.ubuntu.com
 Pinned packages:

42.1 Interpretation

The VM used Ubuntu repository sources associated with:

- "security.ubuntu.com"
- "ng.archive.ubuntu.com"

The "noble" release name corresponds to Ubuntu 24.04.

The repositories included components such as:

- "main"
- "universe"
- "restricted"
- "multiverse"
- "backports"
- "updates"
- "security"

The displayed priority values, such as 500 and 100, are APT pin priorities.

They are not security ratings.

The output established which repository metadata sources APT knew about, but did not identify which individual server connection was responsible for the earlier socket.

---

43. Inspecting Repository Source Definitions

Command

grep -RhsE '^[[:space:]]*(deb |URIs:)' /etc/apt/sources.list /etc/apt/sources.list.d/ 2>/dev/null

Explanation

- "grep" searches text.
- "-R" searches recursively through directories.
- "-h" suppresses filenames in the output.
- "-s" suppresses certain error messages.
- "-E" enables extended regular expressions.
- The expression matches traditional "deb" entries and deb822 "URIs:" fields.
- "2>/dev/null" redirects standard error to "/dev/null".

Actual output

URIs: http://ng.archive.ubuntu.com/ubuntu/
URIs: http://security.ubuntu.com/ubuntu/
URIs: http://archive.ubuntu.com/ubuntu/
URIs: http://security.ubuntu.com/ubuntu/

Interpretation

The configured source definitions included:

- "ng.archive.ubuntu.com"
- "security.ubuntu.com"
- "archive.ubuntu.com"

The security repository appeared in two source definitions.

This did not automatically indicate a problem. Separate source definitions can reference the same repository hostname.

The URLs used HTTP rather than HTTPS.

HTTP does not encrypt the transport.

APT nevertheless has repository metadata authentication and package-signature verification mechanisms designed to protect package integrity and authenticity.

The presence of HTTP alone does not establish that a repository is untrusted or compromised.

---

44. Resolving Ubuntu Repository Hostnames

Command

getent ahostsv4 ng.archive.ubuntu.com archive.ubuntu.com security.ubuntu.com

Explanation

- "getent" queries the system's configured name-service databases.
- "ahostsv4" requests IPv4 address information.
- The three arguments are the repository hostnames being investigated.

Actual observed output

91.189.91.81    STREAM ng.archive.ubuntu.com
91.189.91.81    DGRAM
91.189.91.81    RAW
91.189.91.83    STREAM
91.189.91.83    DGRAM
91.189.91.83    RAW
185.125.190.81  STREAM
185.125.190.81  DGRAM
185.125.190.81  RAW
91.189.91.82    STREAM
91.189.91.82    DGRAM
91.189.91.82    RAW
91.189.92.23    STREAM
91.189.92.23    DGRAM
91.189.92.23    RAW
91.189.92.22    STREAM
91.189.92.22    DGRAM
91.189.92.22    RAW
91.189.92.24    STREAM
91.189.92.24    DGRAM
91.189.92.24    RAW
185.125.190.83  STREAM
185.125.190.83  DGRAM
185.125.190.83  RAW
185.125.190.82  STREAM
185.125.190.82  DGRAM
185.125.190.82  RAW
91.189.92.23    STREAM archive.ubuntu.com
91.189.92.23    DGRAM
91.189.92.23    RAW
91.189.92.24    STREAM
91.189.92.24    DGRAM
91.189.92.24    RAW
91.189.91.83    STREAM
91.189.91.83    DGRAM
91.189.91.83    RAW
185.125.190.82  STREAM
185.125.190.82  DGRAM
185.125.190.82  RAW
91.189.90.11    STREAM
91.189.90.11    DGRAM
91.189.90.11    RAW
91.189.91.82    STREAM
91.189.91.82    DGRAM
91.189.91.82    RAW
91.189.90.13    STREAM
91.189.90.13    DGRAM
91.189.90.13    RAW
91.189.91.81    STREAM
91.189.91.81    DGRAM
91.189.91.81    RAW
185.125.190.83  STREAM
185.125.190.83  DGRAM
185.125.190.83  RAW
91.189.92.22    STREAM
91.189.92.22    DGRAM
91.189.92.22    RAW
91.189.90.12    STREAM
91.189.90.12    DGRAM
91.189.90.12    RAW
185.125.190.81  STREAM
185.125.190.81  DGRAM
185.125.190.81  RAW
91.189.92.23    STREAM security.ubuntu.com
91.189.92.23    DGRAM
91.189.92.23    RAW
185.125.190.81  STREAM
185.125.190.81  DGRAM
185.125.190.81  RAW
91.189.91.81    STREAM
91.189.91.81    DGRAM
91.189.91.81    RAW
91.189.91.82    STREAM
91.189.91.82    DGRAM
91.189.91.82    RAW
91.189.90.11    STREAM
91.189.90.11    DGRAM
91.189.90.11    RAW
185.125.190.82  STREAM
185.125.190.82  DGRAM
185.125.190.82  RAW
91.189.90.13    STREAM
91.189.90.13    DGRAM
91.189.90.13    RAW
91.189.92.24    STREAM
91.189.92.24    DGRAM
91.189.92.24    RAW
185.125.190.83  STREAM
185.125.190.83  DGRAM
185.125.190.83  RAW
91.189.91.83    STREAM
91.189.91.83    DGRAM
91.189.91.83    RAW
91.189.92.22    STREAM
91.189.92.22    DGRAM
91.189.92.22    RAW
91.189.90.12    STREAM
91.189.90.12    DGRAM
91.189.90.12    RAW

44.1 Critical comparison

The unfamiliar connection destination was:

91.189.92.24

The DNS lookup returned that same address for:

- "ng.archive.ubuntu.com"
- "archive.ubuntu.com"
- "security.ubuntu.com"

This was an important correlation.

The address was not merely an arbitrary IP address. It was among the addresses returned for the configured Ubuntu repository hostnames.

44.2 DNS load balancing and multiple addresses

Each repository hostname returned multiple IPv4 addresses.

This illustrates that a hostname does not necessarily correspond to one fixed IP address.

A repository service can use multiple servers or distributed infrastructure.

Consequently:

- A hostname may resolve to multiple addresses.
- Different lookups may return different addresses.
- The same IP may be returned for more than one related hostname.
- A single IP should not be treated as a permanent identity for a service.

The result is consistent with the use of distributed Ubuntu archive infrastructure.

---

45. APT Log Investigation

45.1 Inspecting package-management logs

Command:

sudo grep -hE 'https?://' /var/log/apt/term.log /var/log/apt/history.log 2>/dev/null

Actual result

No output was returned.

Interpretation

The searched APT terminal and history logs did not contain matching HTTP or HTTPS URL strings.

This did not prove that APT had made no network connections.

These files are not necessarily complete HTTP connection logs.

45.2 Searching for download-related output

Command:

sudo grep -hE '^(Get:|Hit:|Ign:|Err:)' /var/log/apt/term.log /var/log/apt/history.log 2>/dev/null

Actual result

No output was returned.

Interpretation

The searched files did not contain lines matching the selected APT output prefixes.

The absence of those lines did not disprove the APT hypothesis.

It only meant that these particular log files did not provide the requested download details.

45.3 Evidence limitation

The investigation did not recover:

- The exact executable path for PID 8217.
- The original HTTP request.
- The resource requested from the remote server.
- A packet capture of the original outbound HTTP connection.
- A direct process-to-APT attribution record.

This evidence was unavailable because the process and connection disappeared before further inspection.

No missing details were invented.

---

46. Final Outbound Connection Assessment

46.1 Confirmed observations

The investigation established:

1. An established TCP connection was observed.
2. The local endpoint was "10.0.2.15:52574".
3. The remote endpoint was "91.189.92.24:80".
4. The socket was associated with a process displayed as "http", PID 8217.
5. The connection was no longer present during a subsequent inspection.
6. APT daily download activity started at 15:22:30 UTC.
7. The connection was observed at approximately 15:22:44 UTC.
8. Ubuntu repository source definitions included three relevant hostnames.
9. DNS resolution returned "91.189.92.24" for those repository hostnames.
10. The searched APT terminal and history logs did not provide direct connection-level attribution.

46.2 Evidence supporting the APT hypothesis

The following observations support the possibility that the connection was related to package management:

- The connection used TCP port 80.
- Its destination IP appeared in DNS results for configured Ubuntu repository hostnames.
- APT daily download activity was running at approximately the same time.
- The process name displayed by "ss" was "http".

Taken together, these observations make legitimate repository-related activity a plausible explanation.

46.3 What remains unconfirmed

The following were not established:

- Whether PID 8217 was definitely an APT process.
- The exact executable associated with the process.
- The HTTP request or downloaded object.
- Whether the specific connection was initiated by "apt-daily.service".

The process name "http" is not sufficient to prove that the executable was APT.

The DNS result also does not prove that this specific connection used one particular repository hostname.

46.4 Analyst conclusion

Classification: Consistent with legitimate Ubuntu repository activity; exact process attribution unresolved.

The evidence supports an APT-related explanation, but the connection cannot be conclusively attributed to APT.

There was insufficient evidence to classify the connection as malicious.

This is an example of an investigation where the correct conclusion is qualified rather than absolute.

---

PART VIII — LESSONS, SECURITY IMPLICATIONS AND RECOMMENDATIONS

47. Important Security Lessons

47.1 Establish a baseline

Understanding normal network activity makes unusual behaviour easier to identify.

A baseline should include:

- Network interfaces.
- IP addresses.
- Routes.
- DNS servers.
- Listening services.
- Expected active connections.
- Scheduled background activity.
- Normal administrative access paths.

47.2 Understand the capture point

A packet capture only records traffic visible at its capture point.

A VM behind NAT does not necessarily observe the same endpoint information as the Windows host or physical LAN.

Network architecture must be considered when interpreting source and destination addresses.

47.3 Correlate different evidence sources

Packet captures show network-level activity.

Socket information shows active endpoints and associated processes.

System logs show service and authentication events.

Process information provides details about running programs.

Combining these sources produces a stronger investigation than relying on one command.

47.4 Understand encryption

SSH traffic can be visible at the TCP layer while its application contents remain encrypted.

An analyst can still investigate:

- Connection establishment.
- Packet direction.
- Sequence numbers.
- Acknowledgements.
- Payload lengths.
- Timing.
- Connection termination.

Encryption limits content visibility, not all network-level analysis.

47.5 Understand packet capture limitations

Capture length, interface selection, capture timing, privilege handling and traffic generation can all affect results.

A zero-packet capture does not prove that a protocol is unused.

A truncated packet does not necessarily mean that the original packet was malformed.

A checksum warning does not automatically prove corruption.

47.6 Do not overinterpret TCP resets

An RST packet indicates TCP reset behaviour.

It does not independently identify the cause.

Application-level logs and packet captures must be correlated before deciding whether a reset represents a failed operation, client shutdown, network issue or malicious activity.

47.7 Distinguish expected background activity

Linux performs routine tasks through cron, systemd timers and background services.

An analyst should inspect scheduled jobs and service logs before classifying background activity as suspicious.

47.8 Record failed experiments

Failed attempts are part of the investigation record.

The DNS capture permission error, empty capture and SSH FIN filter results demonstrated real operational limitations.

Recording these experiments shows how the investigation method was corrected and why the final evidence was considered more reliable.

47.9 State uncertainty honestly

A strong security report does not require every question to have a definitive answer.

It must explain:

- What was observed.
- What was verified.
- What explanation is supported.
- What remains unknown.
- What additional evidence would be required.

---

48. Evidence Handling and Cleanup

48.1 Temporary capture files

The practical created capture files under "/tmp".

The known capture filenames included:

/tmp/dns-investigation.pcap
/tmp/dns-investigation-2.pcap
/tmp/ssh-fin-test.pcap
/tmp/ssh-graceful-test.pcap
/tmp/ssh-debug-correlated.pcap

These files were used as temporary investigation evidence.

48.2 Why captures should be handled carefully

Packet captures can contain sensitive information, including:

- IP addresses.
- DNS queries.
- Network metadata.
- Unencrypted application data.
- Internal service details.

SSH application data was encrypted in the captures used during this practical, but packet metadata was still visible.

Capture files should not be published publicly without review.

48.3 Safe cleanup procedure

Before deleting any capture, verify which files exist:

ls -lh /tmp/dns-investigation.pcap /tmp/dns-investigation-2.pcap /tmp/ssh-fin-test.pcap /tmp/ssh-graceful-test.pcap /tmp/ssh-debug-correlated.pcap 2>/dev/null

If the files are no longer needed, they may be removed individually:

sudo rm -i /tmp/dns-investigation.pcap

Repeat for each file that exists and is no longer needed.

The "-i" option requests confirmation before removal.

Do not delete evidence that is still required for further investigation or documentation verification.

No system service or network configuration needs to be changed as part of this cleanup.

---

49. Rebuilding the Practical

The exercises can be reproduced on the same lab VM without creating another virtual machine.

49.1 Verify the environment

hostnamectl
ip -brief address
ip route

Confirm the hostname, interface and network addressing.

49.2 Verify tcpdump

tcpdump --version
sudo tcpdump -D

49.3 Capture DNS traffic

Start the capture in one terminal:

sudo tcpdump -i enp0s3 -nn -s 96 -c 10 -w /tmp/dns-rebuild.pcap 'port 53'

Use a second terminal to generate DNS activity:

resolvectl query example.org

After capture completion, inspect the file:

sudo tcpdump -nn -tttt -r /tmp/dns-rebuild.pcap

49.4 Capture SSH traffic

sudo tcpdump -i enp0s3 -nn -s 96 -c 20 -w /tmp/ssh-rebuild.pcap 'tcp port 22'

Generate a controlled SSH session from the Windows host.

Inspect the saved capture afterwards.

49.5 Inspect active connections

sudo ss -tunap

Compare active sockets with the expected DNS, SSH and DHCP activity.

49.6 Inspect listening services

sudo ss -lntup

Identify the listening services and their associated processes.

49.7 Inspect system services

systemctl list-units --type=service --state=running

49.8 Inspect authentication records

sudo journalctl -u ssh --since "24 hours ago" --no-pager
last -ai | head -10
sudo lastb -ai | head -10

49.9 Rebuilding safely

The exercises should be performed with:

- The existing VM.
- The current NAT arrangement.
- Controlled DNS lookups.
- The existing administrative SSH access.
- Short, bounded packet captures.
- Temporary capture files.

Do not expose the VM publicly merely to reproduce the monitoring exercises.

Do not change SSH or firewall settings unless a separate practical explicitly requires it and the consequences have been explained and approved.

---

50. Phase 3 Final Assessment

Phase 3 successfully demonstrated practical network security monitoring and packet traffic analysis.

50.1 Practical achievements

The following skills were exercised:

- Identifying capture interfaces.
- Inspecting tcpdump and libpcap versions.
- Capturing live network traffic.
- Filtering by protocol, host and port.
- Understanding TCP SYN, SYN-ACK, ACK, PSH, FIN and RST flags.
- Analysing DNS A and AAAA queries.
- Matching DNS transaction IDs.
- Interpreting IPv4 header fields.
- Understanding DNS TTL.
- Recognising packet snapshot truncation.
- Investigating checksum warnings.
- Inspecting active sockets and listening services.
- Understanding VirtualBox NAT observations.
- Correlating SSH packet captures with Windows and Linux logs.
- Investigating legitimate system background activity.
- Investigating an unfamiliar outbound HTTP connection.
- Recording uncertainty and evidence limitations.

50.2 Investigation outcomes

Two important investigations were completed.

SSH termination investigation

The SSH application session completed successfully, and the Windows client reported exit status zero.

A TCP RST was subsequently observed in the capture.

The precise cause of the reset remains unknown.

Outbound HTTP investigation

The connection to "91.189.92.24:80" coincided with APT daily download activity.

The same IP address was returned for configured Ubuntu repository hostnames.

This strongly supported a legitimate repository-related explanation, but the exact process attribution remained unconfirmed.

Neither investigation produced evidence of malicious activity.

50.3 Final learning outcome

The most important result of Phase 3 was not simply learning tcpdump commands.

It was learning how to investigate network activity systematically.

A security analyst must be able to collect evidence, understand its limitations, correlate different sources and make conclusions that are supported by the available facts.

---

51. GitHub Portfolio Information

Repository

"Cybersecurity-home-lab"

Repository URL:

https://github.com/Constantinople-Atlas/Cybersecurity-home-lab.git

Branch

main

Document filename

network-security-monitoring-and-traffic-analysis.md

Repository location

docs/networking/network-security-monitoring-and-traffic-analysis.md

Suggested commit message

Add network security monitoring and traffic analysis documentation

Publication checklist

- [ ] Review this document against the recorded practical outputs.
- [ ] Verify command syntax and interpretations.
- [ ] Confirm that actual outputs are distinguished from explanations.
- [ ] Confirm that failed experiments and troubleshooting are included.
- [ ] Confirm that no private keys, passwords or sensitive capture contents are published.
- [ ] Review the revised Phase 2 monitoring document.
- [ ] Confirm both documents are saved in the correct repository locations.
- [ ] Check Git status and inspect the staged changes.
- [ ] Commit both documents together.
- [ ] Push the completed portfolio documentation to "main".

Publication status: Prepared for review. Do not commit or push until both Phase 2 and Phase 3 documents have been reviewed and approved.