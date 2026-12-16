# Task 14 - Threat Intelligence & IOCs

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 5  
**Investigation date:** 12 December 2026  
**Evidence status:** Documented from a five-page report with five figures.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and work performed

Investigate an IP address with AbuseIPDB and a file hash with VirusTotal, document the captured findings and assess them in context. I reviewed IP, domain, URL and hash IOC types, examined existing online reports, and completed two guided TryHackMe rooms.

This was a reputation-lookup exercise. The malware was not downloaded or executed, and the two indicators were investigated separately.

## IP reputation findings

| Field | Captured value |
| --- | --- |
| Indicator, defanged | `185[.]220[.]101[.]1` |
| Abuse confidence score | 100%, displayed as Critical |
| Reports / distinct reporters | 7,438 / 901 |
| Infrastructure | Tor exit node; ASN AS60729; Artikel10 e.V.; Berlin, Germany |
| Hostname, defanged | `berlin01.tor-exit.artikel10[.]org` |
| Report timestamp noted in the source | 12 December 2026, 05:37:21 UTC |

The captured report lists web application attacks, brute-force activity, hacking and port scanning. Community comments describe backup-file probing, unauthorized VPN login attempts and WordPress authentication attacks. These are third-party reports that I did not reproduce.

**Assessment:** high-risk reputation supporting investigation of related traffic. The platform score is not proof that every connection is malicious. Tor is shared infrastructure, and the report does not identify a particular user or operator.

## File-hash findings

| Field | Captured value |
| --- | --- |
| SHA-256 | `ed01ebfbc9eb5bbea545af4d01bf5f1071661840480439c6e5babe8e080e41aa` |
| Displayed filename / size | diskpart.exe / 3.35 MB |
| VirusTotal result | 65 / 69 vendors flagged the file |
| Popular threat label | ransomware.wannacry/wannacryptor |
| Threat categories | ransomware, trojan |

**Assessment:** the vendor agreement and consistent ransomware labels support a malicious verdict with high confidence for the investigated file. Its familiar filename does not establish legitimacy. The captured report displayed a last-analysis age of one day; this was an existing-report lookup, not an execution test.

## SOC interpretation and proposed follow-up

Reputation is an investigation lead. A listed IP or external file report alone does not demonstrate compromise of my endpoint.

In an operational SOC, correlate these indicators with firewall, proxy, DNS, endpoint and SIEM records. Check traffic direction, destination port, frequency and authorization. If the hash is found locally, preserve evidence and escalate for investigation of execution and scope. Blocking, file quarantine and containment would follow approved procedures.

These actions are recommendations. No blocking, quarantine or containment is claimed here.

## Training evidence

Both rooms show **Room completed: 100%** in the report, page 5:

- [Threat Intelligence Tools](https://tryhackme.com/room/threatinteltools)
- [Intro to Cyber Threat Intel](https://tryhackme.com/room/cyberthreatintel)

## What I learned and limitations

I practiced combining external intelligence with internal-investigation questions, distinguishing platform confidence metrics from incident conclusions and qualifying attribution on shared infrastructure.

The figures record the lookup state on 12 December 2026. Reputation and detection counts can change. No association between the Tor IP and the ransomware file was established, and file behavior was not independently tested. These findings do not establish one campaign.

The public PDF removes the student identifier. Academy submission, grading and mentor acceptance are not asserted.
