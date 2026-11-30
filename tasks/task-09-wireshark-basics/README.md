# Task 09 — Network Traffic Analysis — Wireshark Basics

**Work type:** Own-lab packet capture and guided training  
**Portfolio status:** Documented from report  
**Report date:** 30 November 2026

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and environment

I captured and reviewed network traffic using Wireshark in my existing Kali Linux VirtualBox VM on a Windows host. Firefox generated browser traffic inside Kali; Wireshark captured on eth0. The client address shown is 10.0.2.15. This was an educational exercise in my own lab and authorized TryHackMe training.

## Work performed

1. Started a capture on eth0 and generated browser traffic.
2. Stopped the capture and applied DNS, HTTP and client-IP display filters.
3. Inspected frame 6145 across Ethernet, IPv4, TCP and HTTP.
4. Used Follow TCP Stream to read the request and response.
5. Completed Traffic Analysis Essentials and Network Traffic Basics.

The screenshots show 11,553 captured packets. A display filter changes the visible subset; it does not remove other packets from the capture.

| Display filter recorded in the report | Purpose | Visible result |
| --- | --- | --- |
| `dns` | DNS queries and replies | 237 packets |
| `http` | Packets dissected as HTTP | 4 packets |
| `ip.addr == 10.0.2.15` | IPv4 traffic to or from Kali | 11,532 packets |
| `tcp.stream eq 25` | Conversation selected through Follow TCP Stream | HTTP request and response |

These are historical filters, not instructions to run a new capture.

## Selected HTTP exchange

| Field | Observation |
| --- | --- |
| Frame / interface | 6145 / eth0 |
| Frame length | 364 bytes |
| Client | 10.0.2.15:59526 |
| Server | 151.101.5.91:80 |
| Method / version | GET / HTTP/1.1 |
| Request target | /success.txt?ipv4 |
| Host | detectportal.firefox.com |
| User-Agent | Identifies Firefox 140.0 on Linux x86_64 |
| Stream | 25 |
| Response | HTTP/1.1 200 OK; Content-Type: text/plain; declared Content-Length: 8; visible body text: success |

The packet list includes SYN, SYN/ACK and ACK before the request. The HTTP-filter screenshot also includes IPv6 traffic; its selected frame 6149 is a response, distinct from the IPv4 request analyzed above.

## Assessment and SOC relevance

The selected hostname, path and response are consistent with Firefox connectivity or captive-portal checking. This assessment applies to the selected exchange, not the entire capture. No password or malicious payload is visible in the supplied stream, and no compromise is established.

The request headers and response body are readable because the exchange uses cleartext HTTP. A hypothetical exposed password or authentication header would require identifying the client, destination, time and stream, correlating endpoint and proxy evidence, and escalating confirmed credential exposure through the authorized incident-response process. Credential exposure was discussed, not observed in this exercise.

A 200 OK response does not prove that content is trustworthy. DNS records alone do not establish malicious activity, and an HTTP display filter does not decrypt HTTPS.

## Training evidence

| Room | Evidence |
| --- | --- |
| [Traffic Analysis Essentials](https://tryhackme.com/room/trafficanalysisessentials) | Report page 5, Figure 5: Room completed: 100% |
| [Network Traffic Basics](https://tryhackme.com/room/networktrafficbasics) | Report page 5, Figure 6: Room completed: 100% |

These are guided training rooms. Completion status does not establish independent reproduction of every exercise.

## Evidence limits and lessons learned

The report contains six supplied photographs, cropped to relevant screen areas. No raw PCAP was supplied or independently reprocessed for this portfolio. Screenshot counts and fields describe the displayed state; they are not a fresh analysis of every captured packet. The capture timezone and cross-system clock alignment were not independently verified.

I learned to connect packet fields with conversation context, isolate relevant traffic without altering the capture, distinguish HTTP visibility from HTTPS encryption, and separate an observed fact from a suspected threat.

[Back to portfolio](../../README.md)
