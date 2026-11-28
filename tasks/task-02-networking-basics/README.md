# Task 02 — Networking Basics for Defenders

**Work type:** Local diagnostics and guided training  
**Portfolio status:** Documented from report

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and work

I documented the OSI layers, TCP and UDP, ten common service ports, DNS resolution, and an illustrative normal-versus-suspicious traffic comparison. I also ran Windows CMD network diagnostics.

## Practical observations

| Test recorded in the report | Observation | Interpretation |
| --- | --- | --- |
| Initial ping to the training-referenced domain | One IPv6 reply from four probes; 75% loss | A short ICMP sample, not proof of a persistent fault |
| IPv4 ping | Four replies, 0% loss, 37 ms average | IPv4 ICMP reachability at test time |
| Traceroute to TryHackMe | Last captured reply at hop 10; hop 4 timed out but hop 5 replied | Missing replies do not alone establish a forwarding failure; the capture did not show destination completion |

These historical diagnostics did not include exploitation or scanning. Their results are recorded in the original report, page 2; ping output is pictured on page 5. A separate raw traceroute capture is not included in the available report.

## Training evidence

- What is Networking?: all five task rows checked, page 3.
- Introductory Networking: 100% completion banner, page 3.
- DNS in Detail: completion banner and task checklist, page 4.

## SOC relevance and limits

DNS resolution does not prove that a subsequent connection occurred. Periodic outbound connections can warrant investigation but can also be legitimate update traffic. The traffic example is hypothetical; no packet capture or malicious beacon was investigated here.

[Back to portfolio](../../README.md)
