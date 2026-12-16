# Task 15 - Incident Detection

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 5  
**Report date:** 14 December 2026  
**Focus:** Repeated failed logins followed by successful RDP authentication  
**Evidence status:** Documented from the latest supplied 19-page review report, with 14 evidence figures.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and method

Investigate repeated Windows authentication failures in Wazuh, check subsequent successful authentication from the same source, identify account and host context, and build an evidence-based timeline.

I reviewed supplied Wazuh screenshots and notes, filtered Windows Event IDs 4625 and 4624, inspected event and rule details, and documented investigation limits. The source description does not establish whether the recorded access was authorized or a controlled simulation; no attack execution or unauthorized compromise is claimed.

## Environment

| Field | Recorded value |
| --- | --- |
| Target agent / ID | ASUSwin11 / 001 |
| Windows computer / agent IP | LAPTOP-4I2PI8B5 / 192.168.56.1 |
| Source IP / workstation | 192.168.56.105 / WINDEV2407EVAL |
| Target account | test |
| Manager / dashboard | wazuhlab / 192.168.56.108 |
| Log source | Windows Security / EventChannel |

## Searches and results

| Search | Captured result | Evidence limit |
| --- | --- | --- |
| Initial Event ID 4625 search | 11 alert documents across the selected day | Broad result before source filtering |
| Event ID 4625 and source IP 192.168.56.105 | 9 alert documents, including a correlation alert | Not a verified count of unique failed attempts |
| Event ID 4624 and the same source IP | 3 successful-authentication alert documents | Not proof of three distinct RDP sessions |

The student notes report eight failed attempts. This remains provisional until Windows EventRecordID values are deduplicated. A correlation alert may represent the triggering Windows event rather than another attempt. The rule's firedtimes value is not a deduplicated source-IP attempt count.

## Inspected evidence

- Failure: Event ID 4625, rule 60122, level 5, source 192.168.56.105 and logon type 3. Status `0xc000006d` with substatus `0xc000006a` supports an incorrect-password failure for that record.
- Correlation: rule 100101, level 10, with the description "Repeated Windows logon failures: six attempts within ten minutes." The description does not independently validate the counting logic.
- Success: Event ID 4624 records include Network logon type 3 with NTLM and RemoteInteractive logon type 10.
- RDP: rule 92653 and the inspected type-10 event support successful RDP authentication for account test from the same source.
- Rule 92657 uses possible pass-the-hash wording. That is a detection hypothesis, not proof of the technique.

## Recorded timeline

Times reproduce Wazuh alert timestamps, presented as CET in the student notes. Windows source-event systemTime should be checked for precise event timing.

| 14 December 2026 | Observation |
| --- | --- |
| 12:39:05 | First failure reported in notes; not independently visible in the supplied list excerpt |
| 12:39:33.200 | Visible rule 60122 failed-logon alert |
| 12:39:39.929 | Rule 100101 correlation alert, level 10 |
| 12:39:57.513 | Visible failed-logon alert |
| 12:40:27.061 | Visible failed-logon alert |
| 12:40:48.115 | Latest visible failed-logon alert |
| 12:42:33.207 and 12:42:53.963 | Successful remote-logon alerts, rule 92657 |
| 12:42:57.471 | RDP alert, rule 92653; inspected record has logon type 10 |

Three failure alerts are visible after the correlation alert. The report therefore does not retain an earlier six-before/two-after count.

## Assessment and recommended response

The pattern is consistent with **suspected password guessing followed by confirmed successful RDP authentication**. The screenshots do not prove that the password was guessed or that access was unauthorized.

In an operational SOC, first verify authorization with the system owner. If unexplained, escalate promptly, preserve Security and RDP records, review active sessions and post-login activity, and coordinate approved source restriction, session termination and credential response. MFA, restricted RDP access and account-lockout policy are proposed preventive controls.

No containment or remediation action was performed or verified in this report. Raw EVTX, a complete event list, the task's correlation-rule XML and post-login evidence were not supplied.

## Training evidence and learning

- [Juicy Details](https://tryhackme.com/room/juicydetails): 100%, report page 18.
- [Investigating Windows](https://tryhackme.com/room/investigatingwindows): 100%, report page 19.

I practiced event filtering, source and account correlation, timeline construction, and separating alert documents from unique Windows events. I learned to verify rule hypotheses and authorization before labeling activity as confirmed compromise.

The public PDF removes the student identifier. This internship task is separate from the [Linux Privilege Escalation practice lab](../../labs/15-linux-privilege-escalation/README.md). Academy submission, grading and mentor acceptance are not asserted.
