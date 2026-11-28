# Task 04 — Linux Basics + Log Files (/var/log)

**Work type:** Controlled own-lab tests and guided training  
**Portfolio status:** Documented from report

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and work

I navigated Linux log locations, viewed and searched a text export, generated controlled authentication failures in my own Kali VM, and observed newly generated records through live monitoring. I also completed guided TryHackMe training, with walkthrough assistance for some later answers.

## Local observations

The Kali listing did not contain auth.log or syslog, but did contain a journal directory. I used journalctl rather than assuming traditional text log files existed. An SSH-specific query returned no entries; a broader query confirmed that journal records were available.

| Evidence | Observation | Assessment |
| --- | --- | --- |
| Report page 4, Figure 1 | Deliberately incorrect password; su authentication failure at 15:16:42, followed by FAILED SU at 15:16:44 | Controlled local test, not an external attack |
| Report page 5, Figure 2 | A second controlled attempt produced new records at 15:34:36 and 15:34:39 | Separate test; multiple messages for one PID must not be counted as separate login attempts |

Times above are reproduced from 18 November 2026 as displayed by Kali; its timezone was not independently verified. The file task4-auth.log was a journal export, not the original system auth.log. A static export does not update itself: a separate journal-following process appended events while tail followed the file.

## Tools recorded in the source

Linux navigation and file tools, grep, journalctl, su, tail, SSH, nano, systemctl and rsyslog. Commands in the source report document historical work; no new test was run while preparing this portfolio.

## Guided log collection exercise

In Intro to Logs, I checked rsyslog status and configured an sshd collection destination. The report records repeated rejected SSH attempts for an invalid account. This is consistent with automated guessing in the supplied training environment, but does not show successful access. A broader time window and accepted-login records would be needed to assess compromise.

## Training evidence and limits

Linux Fundamentals Part 1 and Intro to Logs display 100% completion on report pages 6 and 7. Some later room answers used a supplied walkthrough. Independent validation of SIEM forwarding, cron settings and logrotate settings is not claimed. Original journal files and the exported text file were not available for this portfolio review. The cause of additional pam_winbind errors was not investigated.

## Junior SOC takeaway

Verify the logging configuration first, search for the wording actually present, and correlate related messages by process, account, terminal and time. Escalation would be appropriate if additional evidence established unauthorized access or unexplained sustained authentication activity.

[Back to portfolio](../../README.md)
