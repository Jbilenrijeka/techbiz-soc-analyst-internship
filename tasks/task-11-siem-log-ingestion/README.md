# Task 11 - Ingest Logs into SIEM + Basic Searches

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 4  
**Practical work date:** 5 December 2026  
**Evidence status:** Documented from the final report; portal submission and mentor acceptance are not asserted.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective

Validate Windows log ingestion into Wazuh, perform three SIEM searches, apply time-range filters and document results with evidence. The existing lab was reused.

## Tools and environment

- Windows 11 host: local Security event log, administrator PowerShell and Wazuh agent ASUSwin11 (001).
- Wazuh manager wazuhlab, dashboard at 192.168.56.108.
- Windows EventChannel collection and windows_eventchannel decoder.
- Wazuh Threat Hunting searches and alert details.
- [TryHackMe - Introduction to SIEM](https://tryhackme.com/room/introtosiem): historical 100% completion evidence is included as Figure 12.

The agent IP 192.168.56.1 is distinct from the tested event's loopback source address 127.0.0.1. Historical screenshots show an earlier manager address, 192.168.56.107; they are not current configuration evidence.

## Work performed

1. Queried the local Security log; initially no Event ID 4625 records matched.
2. Checked Logon auditing, which already enabled Success and Failure; no policy change was required.
3. Locked the owned Windows host and deliberately failed one sign-in.
4. Verified the resulting Event ID 4625 locally in PowerShell.
5. Located and examined its corresponding Wazuh alert.
6. Completed three searches with manager.name = wazuhlab and agent.id = 001, using Last 24 hours.
7. Documented queries, counts, time ranges, evidence and investigation limits.

## Searches and results

| Search | Executed query | Captured result | Evidence |
| --- | --- | --- | --- |
| Failed logon | Free text: 4625 | 1 matching alert | Figure 1 |
| Local logon | rule.id: "67022" | 13 matching alerts, level 3 | Figures 13-14 |
| Special privileges | rule.id: "67028" | 7 matching alerts, level 3 | Figure 15 |

Each capture has its own 24-hour window. Counts describe matching alert records, not unique user actions. Multiple records may occur within milliseconds. Counts are not combined across views.

## Controlled-event correlation

| Field | Verified value |
| --- | --- |
| Windows event / record | 4625 / 4362721 |
| Source time | 5 December 2026, 10:29:18.7888802 UTC / 11:29:18.7888802 CET |
| Wazuh timestamp | 5 December 2026, 11:29:19.357 CET |
| Computer / agent | LAPTOP-4I2PI8B5 / ASUSwin11 (001) |
| Logon type / source | 2 / 127.0.0.1 |
| Authentication | User32; Negotiate |
| Status / substatus | 0xC000006D / 0xC0000380 |
| Wazuh rule / level | 60122 / 5 |

The source record and alert agree on time, event type and authentication fields. This supports correlation with the controlled local test. The Wazuh title "Logon Failure - Unknown user or bad password" is a classification, not an independently established exact failure cause.

## Analysis and limitations

- The evidence validates ingestion and alert visibility for this one controlled event.
- A zero-result query alone does not establish a broken agent or absence of all security events.
- Windows Event ID 4625 and Wazuh rule ID 60122 are different identifiers.
- Special privileges assigned to a new logon do not by themselves prove unauthorized privilege escalation.
- The alert's MITRE T1531 tag does not establish that Account Access Removal occurred.
- No brute force, remote attack, compromise or complete monitoring coverage is claimed.
- Unexplained repetition, remote sources, privileged targets or suspicious subsequent successes would require further investigation and escalation under SOC procedures.

## What I learned

I practiced checking the source before blaming collection, generating a known test event and tracing it into the SIEM. I learned to interpret searches within their filters and time ranges and to separate alert classifications from conclusions supported by evidence.

## Evidence

The 12-page report contains 15 figures, including three SIEM searches, event and rule details, historical setup captures and required training evidence. The public copy removes the student identifier; agent authentication fields were already redacted in the source report. Original submission material is retained separately.

All practical tests were performed on owned lab systems. This GitHub publication does not submit the assignment to the Academy portal.
