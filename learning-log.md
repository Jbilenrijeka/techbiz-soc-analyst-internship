# Learning log

This is a retrospective summary derived from the included reports, not a daily activity tracker. Dates below are report dates where explicitly stated; they do not claim dates of independent verification or mentor approval.

| Task | Recorded date | What I learned | Evidence limit |
| --- | --- | --- | --- |
| 01 | Not assigned here | Distinguish security principles and SOC responsibilities | Theory and guided rooms |
| 02 | 14 November 2026 | DNS resolution and a connection are separate; an unanswered traceroute probe does not prove an outage | Short diagnostics and a written traceroute observation |
| 03 | 16 November 2026 | Temporary interface changes differ from saved profiles | ICMP reachability at test time |
| 04 | Practical: 18 November; report: 20 November 2026 | Check logging configuration and group messages from the same attempt | Some guided answers assisted; no raw log archive |
| 05 | 21 November 2026 | Interpret logon type, status codes and context before labeling an attack | Photographs, not raw EVTX |
| 06 | 23 November 2026 | Interpret Apache fields and validate suspicious query patterns | Illustrative logs; no raw application or database evidence |
| 07 | 26 November 2026 | Detection signs require correlation; encryption does not establish exfiltration | Illustrative signals, no malware execution |
| 08 | 27 November 2026 | Separate tactics, techniques, C2 and objectives | Hypothetical mapping, no attack execution |
| 09 | 30 November 2026 | Isolate traffic, inspect HTTP fields and follow a TCP stream; cleartext visibility does not establish compromise | Six photographs; no raw PCAP independently reprocessed |
| 12 | 8 December 2026 | Convert searches into dashboard panels and distinguish a live correlation alert from synthetic troubleshooting output | Positive test only; no threshold-boundary tests or notification delivery; terminal details are report-based |
| 13 | Report: 9 December; practical evidence: 8-9 December 2026 | Combine sender, authentication and content findings; interpret historical URL intelligence and distinguish phishing from proven compromise | Five screenshots and guided room completion; no independent full-email parsing, current URL scan or verified downstream payload |
| 14 | 12 December 2026 | Interpret IP reputation, shared infrastructure and file-hash detections in context | External lookups only; no file execution, local compromise or association between the two indicators |
| 15 | 14 December 2026 | Correlate failed logons with successful RDP authentication and distinguish alert totals from unique events | Unique failure count and authorization remain unverified; no raw EVTX or post-login evidence |
| 16 | 16 December 2026 | Distinguish containment, eradication and recovery and prepare an L1-to-L2 handoff | Tabletop decisions only; no response control applied; separate training-completion screenshot |
| 17 | 18 December 2026 | Correlate VPN authentication outcomes and complete a simulated case workflow despite mixed reputation findings | Historical incident; display-time offset unresolved; no real-world containment or credential changes |

## Next documentation steps

- Confirm expanded assignment requirements where absent.
- Preserve available raw logs in future exercises with timezone and acquisition context.
- Continue adding numbered task folders using the template.

## Task 06 — Log interpretation

Reviewed log sources, Apache fields, illustrative suspicious HTTP requests and baselines. HTTP status and client-controlled headers require corroboration; illustrative requests are not live incident evidence.
