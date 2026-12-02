# Lab 15 — Linux Privilege Escalation: From User to Root

**Platform:** TechBiz Security Academy practice range  
**Environment:** Authorized browser-based simulation; no real systems contacted  
**Status:** In progress — supplied snapshot shows 8/11  
**Evidence:** [Selected transcript excerpts](evidence/observations.md)  
**Portfolio entry added:** 2 December 2026

This practice lab is separate from the numbered internship assignments. Lab 15 is not presented as internship Task 15.

## Objective and scope

Enumerate sudo permissions, SUID programs, scheduled jobs and writable paths; identify a potential privilege-escalation route; and record the defensive controls. This entry documents the enumeration and hardening advice visible in the learner-supplied transcript. Successful escalation, proof-file access and final completion are not evidenced.

## Confirmed workflow and observations

| Simulator command | Observed result | Interpretation |
| --- | --- | --- |
| `whoami` | student | The session remained a low-privilege user despite a root-looking prompt |
| `sudo -l` | (root) NOPASSWD: /usr/bin/find | An overly broad sudo permission is a potential escalation route |
| `suid` | passwd, sudo, mount and an unusually SUID-marked nmap | Investigate why nmap has elevated execution permissions; exploitability was not demonstrated |
| `writable` | /opt/backup.sh, root-owned and world-writable (-rwxrwxrwx) | Other users can modify a script intended for privileged execution |
| `crontab` | */5 * * * * root /opt/backup.sh | The simulator schedules that script as root every five minutes |
| `kernel` | Linux files01 4.15.0-112-generic, x86_64 | Environment information only; this does not establish an exploitable kernel vulnerability |
| `harden` | Recommendations displayed; hardening-advice objective marked complete | Advice was reviewed, not evidence that configuration changes were applied |

The five enumeration/hardening objectives are explicitly marked complete in the supplied transcript. The escalation objective is not.

## Why these findings matter

### Sudo permission

The rule allows student to run find as root without a password. Find has capabilities beyond listing filenames, including invoking other programs. A broad rule for such a utility can cross the intended privilege boundary. Removing the password exemption alone would not necessarily resolve an overly broad authorization.

### SUID program

SUID can cause a recognized executable to run with its owner's effective user ID. It does not automatically grant an interactive root shell. Legitimate tools may require special privileges; each finding needs its owner, purpose and behavior checked. Here, nmap is identified as unusual by the simulator; no successful SUID-based escalation is claimed.

### Writable scheduled script

The important combination is that a low-privilege user can modify a script and a root job executes it. Root ownership is insufficient if write permission remains available to everyone. In a real review, parent directories, called programs, configuration files and other dependencies would also need examination.

### Kernel information

A version string is a starting point for investigation, not proof of vulnerability. Distribution patches and exploit prerequisites matter. In this exercise, the visible configuration issues should be assessed before considering a kernel exploit.

## Command syntax and troubleshooting

The learner attempted several invalid forms while exploring the simulator. The help output identifies the grammar as a command followed by a vector argument. The available vector names are sudo-find, cron-backup and kernel; a hostname is not a vector. Angle brackets in usage text denote a placeholder rather than characters to type.

The mentor subsequently suggested the simulator command `exploit sudo-find`. No result from that command was supplied. It is not recorded here as executed or successful.

The commands suid, writable, kernel, exploit and harden are simulator controls, not general-purpose Linux shell commands. The simulator's bare crontab command displays a schedule; this behavior should not be assumed on a real Linux system.

## Hardening recommendations reviewed

| Finding | Recommended control | Implementation status |
| --- | --- | --- |
| Broad sudo access to find | Remove unnecessary authorization or replace it with a narrowly scoped, reviewed operation | Not applied or verified |
| Unnecessary SUID privilege | Remove the SUID bit where it is not required after assessing impact | Not applied or verified |
| World-writable root-run script | Restrict write access and verify ownership, parent directories and dependencies | Not applied or verified |
| Software exposure | Maintain supported, patched kernel and packages | Patch status not established |
| Excessive permissions across routes | Apply least privilege | Principle discussed |

Least privilege means granting only the permissions needed for a specific function. It addresses the common cause of the displayed misconfigurations. The mentor explained this as the likely q4 answer, but no subsequent accepted answer is shown.

## SOC takeaways and follow-up

- Verify effective identity rather than relying on prompt text.
- Distinguish discovery of an escalation opportunity, an attempted escalation and confirmed elevated execution.
- Correlate permission findings with who executes the affected resource.
- In an actual investigation, review available sudo, authentication, process-execution, file-integrity and scheduler telemetry. These sources were not collected in this simulation.
- Escalate suspected unauthorized privileged execution or modification of a root-run script according to the response playbook.
- Complete the simulator escalation, verify identity and record the outcome before marking the lab complete. Do not publish challenge flags.

## Evidence limitations

The source is pasted simulator output, not raw host telemetry or an independently reproduced test. Questions q1–q3 are visibly accepted; q4 remains incorrect/unconfirmed and q5 has no supplied flag. No successful root access, kernel exploitation, remediation or retest is claimed. The 8/11 indicator is a progress snapshot, not an 8/11 grade or completed status.

[Practice lab index](../README.md) · [Main portfolio](../../README.md)
