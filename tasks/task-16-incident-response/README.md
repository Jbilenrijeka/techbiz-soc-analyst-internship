# Task 16 - Incident Response Process

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 6  
**Report date:** 16 December 2026  
**Work type:** Tabletop exercise and guided training  
**Evidence status:** Documented from a four-page report with one room-completion screenshot.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and exercise setting

Explain the task's six teaching steps, compare short-term and long-term containment, and decide when a SOC L1 analyst should escalate to L2.

The discussion used my existing lab architecture as its setting: Windows endpoint ASUSwin11 monitored by Wazuh in an Ubuntu VM. The hypothetical scenario begins with a malicious email attachment and a suspicious-process alert, then assumes that analysis confirms execution.

**No malware execution, isolation, removal or recovery was performed or verified during this task.** Scenario actions are proposed decisions, not observed incident results.

## Six teaching steps applied to the scenario

| Step | Proposed decision or work |
| --- | --- |
| Preparation | Maintain asset and contact lists, verify required logging and clock synchronization, prepare evidence procedures and restore-capable backups. |
| Detection & Analysis | Record alert, host, user and file context; inspect available process, email and network evidence; assess execution and scope. |
| Containment | Escalate confirmed execution and use approved isolation or network restrictions; verify the effect and preserve required management connectivity and evidence. |
| Eradication | Have the response team remove the threat and persistence, address the entry point, or rebuild from a trusted source when necessary. |
| Recovery | Validate system trust, business functionality and security controls; obtain approval for staged reconnection and monitor for recurrence. |
| Lessons Learned | Review the entry point, decisions and delays; assign owners and deadlines to control and playbook improvements. |

The report distinguishes the task's six-step teaching structure from the NIST framework revisions it references. It does not present these six steps as the current NIST phase model. See the framework note and references in the PDF.

## Containment decisions

| Aspect | Short-term | Long-term |
| --- | --- | --- |
| Purpose | Interrupt immediate harm | Maintain safe restrictions during investigation and remediation |
| Example discussed | Approved isolation of ASUSwin11 and restrictions on validated malicious destinations | Restricted network segment, scoped access and a clean replacement endpoint if needed |
| Verification | Check that isolation took effect and preserve evidence and management access | Review business impact, watch for spread and keep restrictions until release criteria are met |

Isolation restricts communication. It does not itself remove malware. The exercise emphasized authorization and verification of each action.

## L1-to-L2 escalation and handoff

The tabletop discussion identified confirmed malware execution and credible signs of ransomware, command-and-control activity, credential exposure, data theft, lateral movement or multiple affected devices as escalation conditions under the relevant playbook.

The proposed handoff includes the alert and available exports, endpoint and user context, file/hash details if available, process tree, email metadata, network observations, actual timestamps and time zone, known scope, actions taken and the specific assistance requested. No event times or incident results were generated for this exercise.

L1 validates and documents available evidence and performs pre-authorized actions. Deeper scope and root-cause analysis and disruptive response decisions follow the organization's response authority and approval process.

## Recovery criteria discussed

Before reconnection, the response owner would check that the threat and entry point are addressed, the system is trusted, required controls work and restoration tests pass. Residual risk and approval would be documented, with continued monitoring. A single clean scan would not independently establish system trust.

These are proposed criteria, not completed recovery checks.

## Training evidence

[TryHackMe - Introduction to SIEM](https://tryhackme.com/room/introtosiem) is shown at **100% completion** on report page 4. The screenshot was captured on 15 December 2026. It supports training completion, not execution of the malware scenario, and is not counted as a new distinct room in the portfolio.

## What I learned

I distinguished containment from eradication, recognized the need to validate a system before reconnection and chose to notify L2 after confirmed execution in the scenario. I practiced documenting response decisions without inventing evidence or claiming that hypothetical actions were applied.

The public PDF removes the student identifier. Academy submission, grading and mentor acceptance are not asserted.
