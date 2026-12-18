# Task 17 - Hands-on Investigation: VPN Brute Force

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 6  
**Completed lab work:** 18 December 2026  
**Work type:** Simulated historical incident in LetsDefend and guided TryHackMe training  
**Evidence status:** Documented from the supplied 12-page report and 18 screenshots.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and investigation scope

Investigate a VPN brute-force alert, correlate authentication outcomes, assess available IP reputation, document an analyst verdict and complete the training platform's case workflow.

The incident data is historical, dated 21 June 2023. I investigated it in the training platform on 18 December 2026. Reputation screenshots were captured during that later investigation and do not establish the IP's reputation at the time of the simulated incident.

## Alert profile

| Field | Recorded value |
| --- | --- |
| Rule / severity | SOC210 - Possible Brute Force Detected on VPN / High |
| Platform event ID | 162 |
| Alert event time | 21 June 2023, 13:51:49 +03:00 |
| Source / destination IP | 37.19.221.229 / 33.33.33.33 |
| Destination port | 443 |
| Affected account | mane@letsdefend.io |
| Platform ATT&CK mapping | T1110 Brute Force; T1133 External Remote Services |

The destination address and accounts are recorded simulation values, not verified production assets.

## Work performed

1. Reviewed the trigger, L1 note, severity, affected account and network indicators.
2. Filtered LetsDefend Log Management and retrieved ten matching firewall events.
3. Inspected raw action and username fields, including invalid usernames, an incorrect password for a valid username and a subsequent successful login.
4. Reviewed VirusTotal and AbuseIPDB reputation evidence for the source IP.
5. Created the case, completed the investigation playbook and submitted an analyst note.
6. Closed the simulated alert as **True Positive**. The platform displayed a playbook score of **15** and **100% success**.

Ten matching firewall events are not presented as ten independently verified failed attempts.

## Authentication sequence and timing

| Log Management display time, 21 June 2023 | Recorded observation |
| --- | --- |
| 12:44:15 | Username zane@letsdefend.io |
| 12:45:00 | Username fane@letsdefend.io |
| 12:49:22 | Username mane@letsdefend.io |
| 12:50:53 | Correct username, incorrect password |
| 12:51:30 | Login Successful |

Raw log/platform feedback shows the successful login at 13:51. The display offset was not independently verified, so these time displays are not silently normalized into a single timezone.

The captured actions and platform feedback support a successful login for mane@letsdefend.io after failed authentication activity. They do not establish the exact credential-acquisition method or post-login behavior.

## Reputation findings captured on 18 December 2026

| Service | Captured result | Interpretation limit |
| --- | --- | --- |
| VirusTotal | 0 / 92 detections; VPN tag | A clean lookup does not override suspicious authentication behavior. |
| AbuseIPDB | 27% confidence; 88 reports from 60 reporters; Datacamp Limited, AS212238 | Third-party reputation context; brute-force reports were visible. These are later lookup values, not evidence of the 2023 reputation state. |

## Verdict, response and completion

**Training verdict: True Positive.** The authentication pattern is consistent with brute force and possible account compromise. The exact credential-acquisition method and full incident impact remain unconfirmed.

The completed work was case creation, playbook completion, analyst-note submission and closure inside LetsDefend. The 100% result is the platform's simulation outcome, not an Academy Task 17 grade or proof of independent real-world incident handling.

Proposed follow-up included terminating the suspicious VPN session, resetting the affected password, reviewing MFA, preserving logs, checking other targeted accounts and escalating for post-login investigation. Endpoint isolation would require assessment and authorization. Actual password resets, endpoint isolation or escalation outside the simulation are not evidenced.

## Required learning evidence

[TryHackMe - SOC L1 Alert Triage](https://tryhackme.com/room/socl1alerttriage) shows **Room completed: 100%** in Figure 18, report page 12.

## What I learned

I practiced combining usernames, authentication outcomes, timestamps and reputation context to reach an evidence-based verdict. I learned to preserve unresolved time-display differences, distinguish completed case actions from proposed containment, and investigate suspicious behavior even when an IP lookup has no detections.

The public PDF removes the student identifier. Academy portal submission, mentor acceptance and internship completion are not asserted.
