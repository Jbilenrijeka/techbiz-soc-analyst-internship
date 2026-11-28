# Task 05 — Windows Logs & Event Viewer (Event IDs)

**Work type:** Own-lab event review and guided training  
**Portfolio status:** Documented from report

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and work

I reviewed Security, System and Application events in my Windows VirtualBox VM and documented selected fields using photographs of Event Viewer. The local VM review is separate from the guided Investigating Windows room.

## Findings

| Evidence | Observation | Supported assessment |
| --- | --- | --- |
| Pages 3–5, Figures 1–3 | Filter for 4625 returned five records. Selected event: User, Logon Type 2, source 127.0.0.1, Status 0xC000006E, Sub Status 0xC0000071 | Selected interactive login failed because the password expired; five matching records do not prove five malicious attempts |
| Page 6, Figure 4 | Filter for 4624 returned 745 records; selected event has Logon Type 5 | Service logon; target New Logon account is not visible, so it cannot be linked to the failed User login |
| Page 7, Figure 5 | DNS Client warning 1014 reports a resolution timeout | Connectivity or resolver issue requires follow-up; this is not evidence of DNS poisoning |
| Page 8, Figure 6 | Application Error 1005 names VMware Tools Core Service | Full error details and root cause are not visible |

The selected 4625 timestamp is 16 November 2026, 05:45:49 AM. The selected 4624 timestamp is 20 November 2026, 01:42:26 AM. These are VM-displayed times with an unverified timezone; the events are not presented as a single failed-then-successful attack sequence.

## Conclusion and follow-up

The available local evidence does not establish malicious activity or compromise. Follow-up would include reviewing the remaining failures, collecting EVTX files, checking target accounts and logon types, and correlating service and network context. Escalate if further evidence indicates unauthorized access, suspicious persistence or repeated unexplained failures.

## Guided training evidence

Windows Fundamentals 1 and Investigating Windows display 100% completion on pages 9 and 10. Completion supports platform progress; the supplied photographs do not document every investigation step or answer. No findings from the training scenario are attributed to my local VM.

## Evidence limitations

Eight photographs are available within the report. No raw EVTX files were independently examined. The source report contains an inconsistent student identifier. Student identifiers have been removed from the public PDF copies and are not used to establish identity.

## Junior SOC takeaway

Read the event fields and context. An event ID or a failed-login count is not a complete investigation.

[Back to portfolio](../../README.md)
