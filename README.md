# TechBiz Academy — SOC Analyst Internship Portfolio

Personal student portfolio by **Josip Bilen** · [GitHub: Jbilenrijeka](https://github.com/Jbilenrijeka)

I am documenting my learning during the TechBiz Academy SOC Analyst Internship, with a focus on skills relevant to Junior SOC Analyst and entry-level cybersecurity roles: interpreting logs, validating alerts, understanding networks and operating systems, and writing clear findings with evidence and limitations.

This repository contains educational work from my own virtual lab, guided TryHackMe exercises and conceptual study. It is my personal portfolio, not an official Academy repository, a professional employment record or a certificate of internship completion.

## Task index

| Task | Confirmed topic | Portfolio status | Work type |
| --- | --- | --- | --- |
| 01 | [Cyber Security Intro + What is a SOC?](tasks/task-01-soc-fundamentals/README.md) | Documented from report | Theory and guided training |
| 02 | [Networking Basics for Defenders](tasks/task-02-networking-basics/README.md) | Documented from report | Local diagnostics and guided training |
| 03 | [Lab Setup — VirtualBox + Kali/Ubuntu + Windows VM](tasks/task-03-virtual-lab-setup/README.md) | Documented from report | Own lab and guided training |
| 04 | [Linux Basics + Log Files (/var/log)](tasks/task-04-linux-logs/README.md) | Documented from report | Controlled own-lab tests and guided training |
| 05 | [Windows Logs & Event Viewer (Event IDs)](tasks/task-05-windows-event-logs/README.md) | Documented from report | Own-lab event review and guided training |
| 06 | [Understanding Logs & Log Analysis Basics](tasks/task-06-log-analysis-basics/README.md) | Documented from report | Theory, illustrative log analysis and guided training |
| 07 | [Malware Types & Common Attacks](tasks/task-07-malware-and-common-attacks/README.md) | Documented from report | Theory and illustrative scenarios |
| 08 | [Cyber Kill Chain + MITRE ATT&CK Intro](tasks/task-08-kill-chain-and-mitre-attack/README.md) | Documented from report | Theory and hypothetical mapping |
| 09 | [Network Traffic Analysis — Wireshark Basics](tasks/task-09-wireshark-basics/README.md) | Documented from report | Own-lab packet capture and guided training |
| 10 | [What is SIEM? + Install Wazuh](tasks/task-10-siem-wazuh/README.md) | Documented from report | Own-lab SIEM installation and guided training |
| 11 | [Ingest Logs into SIEM + Basic Searches](tasks/task-11-siem-log-ingestion/README.md) | Documented from report | Controlled Windows event, Wazuh searches and guided training |
| 12 | [SIEM Dashboards & Alerts](tasks/task-12-siem-dashboards-alerts/README.md) | Documented from report | Two-panel Wazuh dashboard and controlled correlation-alert test |
| 13 | [Phishing Email Analysis](tasks/task-13-phishing-email-analysis/README.md) | Documented from report | Training-email analysis, historical URL-report review and guided training |
| 14 | [Threat Intelligence & IOCs](tasks/task-14-threat-intelligence-iocs/README.md) | Documented from report | IP and file-hash reputation lookups and guided training |
| 15 | [Incident Detection](tasks/task-15-incident-detection/README.md) | Documented from report | Wazuh authentication-event investigation and guided training |
| 16 | [Incident Response Process](tasks/task-16-incident-response/README.md) | Documented from report | Tabletop malware-response scenario and guided training |
| 17 | [Hands-on Investigation - VPN Brute Force](tasks/task-17-vpn-brute-force-investigation/README.md) | Documented from report | Historical LetsDefend simulation, case playbook and guided training |

“Documented from report” means that a source report was reviewed and is included. It does not assert mentor acceptance or completion of every current assignment requirement. Reports for Tasks 1–17 are included. The initial evidence review was prepared on 28 November 2026; Task 9 was added on 30 November 2026, Task 10 on 3 December 2026, Task 11 on 5 December 2026, Task 12 on 8 December 2026, Task 13 on 9 December 2026, Tasks 14–16 on 16 December 2026, and Task 17 on 18 December 2026.

## Practical skills supported by the materials

- **Simulated alert investigation:** VPN authentication-log correlation, reputation checks, case notes and a completed LetsDefend investigation playbook (Task 17).
- **Threat-intelligence review:** IP reputation in AbuseIPDB, file-hash reports in VirusTotal and interpretation of confidence, shared infrastructure and attribution limits (Task 14).
- **Authentication investigation:** correlating failed logons with later successful RDP authentication, building a timeline and distinguishing alert totals from unique events (Task 15).
- **Phishing triage:** examining a training email's sender identity, recorded SPF/DKIM/DMARC results and HTML lure; extracting defanged indicators and assessing historical VirusTotal findings (Task 13).
- **Dashboards and alert validation:** two-panel Windows authentication dashboard, a local Wazuh correlation rule and a live alert from controlled failed authentication attempts (Task 12).
- **Network diagnostics:** Windows ICMP tests and interpretation of incomplete traceroute output (Task 2).
- **Virtual lab configuration:** VirtualBox internal networking, static IPv4 addressing, adapter identification and NetworkManager persistence troubleshooting (Task 3).
- **Linux log analysis:** journal queries, text exports, case-insensitive searching and live observation of controlled authentication failures (Task 4).
- **Guided log collection:** rsyslog service checks and an sshd collection rule in a training environment (Task 4).
- **Windows event review:** Event Viewer filtering and contextual interpretation of failed interactive logons, service logons, DNS timeouts and an application error (Task 5).
- **Web log interpretation:** Apache request fields, suspicious query patterns and limitations of HTTP status and client-supplied headers (Task 6).
- **SIEM ingestion and investigation:** correlating a controlled Windows failed logon with its Wazuh alert; filtering three searches by agent, manager and time range (Task 11).
- **SIEM deployment:** Wazuh all-in-one installation on Ubuntu Server, SSH administration, LVM storage expansion and dashboard validation (Task 10).
- **Packet analysis:** Wireshark capture, DNS/HTTP/IP display filters, packet-layer inspection and Follow TCP Stream (Task 9).
- **Analyst writing:** separating observations from hypotheses, stating limitations and identifying follow-up and escalation conditions (Tasks 4–5).

Task 16 adds **tabletop incident-response planning**: containment choices, recovery criteria and L1-to-L2 escalation. These are discussed decisions, with no malware execution or response controls applied during the exercise.

Tools evidenced in these tasks include LetsDefend Monitoring, Log Management and Case Management, AbuseIPDB, Wazuh Threat Hunting, GitHub source-text viewing, VirusTotal report review, Wireshark, Firefox, VirtualBox, Windows CMD, Event Viewer, Linux Bash, NetworkManager, journalctl, grep, head, cat, tail, su, SSH, nano, systemctl and rsyslog. They are learning tools used within the scope described in each task. Malware triage examples, Cyber Kill Chain mapping and ATT&CK concepts are documented as study, not live incident handling.

## TryHackMe completion evidence

| Room | Associated task | Evidence |
| --- | --- | --- |
| [Security Principles](https://tryhackme.com/room/securityprinciples) | [01](tasks/task-01-soc-fundamentals/README.md), reused in 07 | Task 1 report, page 5: final 100% |
| [Pentesting Fundamentals](https://tryhackme.com/room/pentestingfundamentals) | [01](tasks/task-01-soc-fundamentals/README.md), reused in 07 | Task 1 report, page 5: final 100% |
| [What is Networking?](https://tryhackme.com/room/whatisnetworking) | [02](tasks/task-02-networking-basics/README.md) | Task 2 report, page 3: all five task rows checked |
| [Introductory Networking](https://tryhackme.com/room/introtonetworking) | [02](tasks/task-02-networking-basics/README.md) | Task 2 report, page 3: 100% banner |
| [DNS in Detail](https://tryhackme.com/room/dnsindetail) | [02](tasks/task-02-networking-basics/README.md) | Task 2 report, page 4: banner and completed checklist |
| [Windows Fundamentals 1](https://tryhackme.com/room/windowsfundamentals1xbx) | [03](tasks/task-03-virtual-lab-setup/README.md), reused in 05 | Task 3 report, page 3: 100% |
| [Linux Fundamentals Part 1](https://tryhackme.com/room/linuxfundamentalspart1) | [04](tasks/task-04-linux-logs/README.md) | Task 4 report, page 6: 100% |
| [Intro to Logs](https://tryhackme.com/room/introtologs) | [04](tasks/task-04-linux-logs/README.md) | Task 4 report, page 7: 100% |
| Investigating Windows | [05](tasks/task-05-windows-event-logs/README.md) | Task 5 report, page 10: 100%; original room URL not verified in supplied sources |
| [Traffic Analysis Essentials](https://tryhackme.com/room/trafficanalysisessentials) | [09](tasks/task-09-wireshark-basics/README.md) | Task 9 report, page 5: 100% |
| [Network Traffic Basics](https://tryhackme.com/room/networktrafficbasics) | [09](tasks/task-09-wireshark-basics/README.md) | Task 9 report, page 5: 100% |
| [Introduction to SIEM](https://tryhackme.com/room/introtosiem) | [10](tasks/task-10-siem-wazuh/README.md), [16](tasks/task-16-incident-response/README.md) | Task 10 report, page 5; Task 16 report, page 4: 100% |
| [Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe) | [13](tasks/task-13-phishing-email-analysis/README.md) | Task 13 report, page 8 (E5): Room completed: 100% |
| [Threat Intelligence Tools](https://tryhackme.com/room/threatinteltools) | [14](tasks/task-14-threat-intelligence-iocs/README.md) | Task 14 report, page 5: 100% |
| [Intro to Cyber Threat Intel](https://tryhackme.com/room/cyberthreatintel) | [14](tasks/task-14-threat-intelligence-iocs/README.md) | Task 14 report, page 5: 100% |
| [Investigating Windows](https://tryhackme.com/room/investigatingwindows) | [15](tasks/task-15-incident-detection/README.md) | Task 15 report, page 19: 100%; exact room URL visible |
| [Juicy Details](https://tryhackme.com/room/juicydetails) | [15](tasks/task-15-incident-detection/README.md) | Task 15 report, page 18: 100% |
| [SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) | [17](tasks/task-17-vpn-brute-force-investigation/README.md) | Task 17 report, page 12 (Figure 18): 100% |

Repeated evidence is not counted as a new room completion. Some later Task 4 answers were walkthrough-assisted; completion does not imply independent reproduction of every exercise. This table records historical evidence, not current room availability or access tiers.

## Lab environment

The documented lab reused Kali Linux and Windows 11 VMs in Oracle VirtualBox. The internal network **soc-lab** used **192.168.77.0/24**, with Kali at **192.168.77.10** and Windows at **192.168.77.20**. Both guests also had NAT and Host-only adapters. No default gateway was configured on the internal interface. Connectivity tests were successful at the time recorded in Task 3; this is not a live environment status check.

For Task 10, the Ubuntu Server VM was reinstalled with Ubuntu 24.04.5 LTS and assigned 4096 MB RAM. The root filesystem was expanded to approximately 54 GB. Wazuh 4.14.11 was installed and the dashboard accessed from Windows over HTTPS. No endpoint agents were registered in the captured Task 10 dashboard; the earlier networking description above is historical.

Task 11 documents the Windows host agent ASUSwin11 (001) collecting Security events. A controlled Event ID 4625 was correlated with Wazuh rule 60122. Three captured searches returned 1, 13 and 7 matching alerts in their respective 24-hour windows; these are alert counts, not counts of unique sign-ins.

Task 12 reuses this Wazuh lab to visualize failed and successful Windows logons and inspect a triggered level-10 correlation alert. The positive test is documented; exact threshold boundaries and notification delivery were not tested.

Task 15 reviews Windows authentication records for source 192.168.56.105 and target ASUSwin11. Task 16 uses the existing Windows endpoint and Ubuntu-hosted Wazuh architecture as the setting for a hypothetical response discussion.

Hands-on exercises took place in my own or authorized training environments. Controlled test events are identified as such. Hypothetical scenarios and illustrative detection signals are explicitly separated from observed events. This repository contains no malware samples or executable attack tooling.

## Additional practice labs

[TechBiz Security Academy practice labs](labs/README.md) document separate simulated exercises. [Lab 15 — Linux Privilege Escalation](labs/15-linux-privilege-escalation/README.md) covers confirmed enumeration and reviewed hardening advice; root access and lab completion remain unconfirmed.

Additional internship practice reports: [Cross-Site Scripting — Filters & Bypasses](labs/05-cross-site-scripting/README.md) (completed in the simulator) and [Password Cracking — Hashes and Wordlists](labs/password-cracking/README.md) (two results confirmed; remaining objective unverified). Both are guided simulations with defensive lessons and evidence limits.

## Evidence and continued learning

- [Evidence review and documentation gaps](documentation-review.md)
- [Learning log](learning-log.md)
- [Template for future tasks](task-template.md)
- [Source integrity manifest](evidence-manifest.json)

Public copies of the reports are included under each task's evidence directory, with the student identifier removed. They are historical student submissions; the task READMEs make their scope and limitations easier to review. Future tasks will use the same numbered structure and will enter the index only with an accurate work type and evidence status.
