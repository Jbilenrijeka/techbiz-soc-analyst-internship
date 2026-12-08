# Task 12 - SIEM Dashboards & Alerts

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 4  
**Activity date:** 8 December 2026 (Europe/Berlin, CET)  
**Evidence status:** Documented from the supplied nine-page report and its seven distinct screenshots. Academy submission, grading and mentor acceptance are not asserted.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and scope

Make the existing SIEM useful by converting searches into visualizations, saving a dashboard with two panels, configuring a suspicious-activity correlation rule and observing a triggered alert. This was guided practical work on owned laboratory systems using Wazuh.

The supplied assignment card lists 7 December 2026 at 22:00 PKT (18:00 CET, Europe/Berlin) as the deadline. The report records work on 8 December 2026; this portfolio does not claim an on-time submission.

## Tools and existing environment

- Wazuh manager `wazuhlab` in an Ubuntu VM.
- Monitored Windows laptop: Wazuh agent `ASUSwin11`, ID `001`.
- Wazuh Threat Hunting, dashboard visualizations and Ruleset Test.
- Alert index pattern: `wazuh-alerts-*`.
- Local correlation configuration: `/var/ossec/etc/rules/local_rules.xml`.
- PowerShell authentication test described in the report; no terminal screenshot is attached.

## Work performed and observed results

1. Reviewed an initial failed-logon search: five matching records for ASUSwin11 under rule 60122, level 5. This is an earlier search snapshot, not the controlled-test total.
2. Created an Area visualization using Count and a Date Histogram on `timestamp`. The initial unfiltered setup image is separated from the final failed-logon filter.
3. Saved **Windows Authentication Monitoring** with **Failed Windows Logins Over Time** and **Successful Windows Logins Count**.
4. Configured local rule 100101 to correlate repeated matches of rule 60122, using frequency 6 and timeframe 600 seconds.
5. Performed controlled failed authentication attempts and inspected the resulting live alert.
6. Recorded the alert details and separated the positive result from an earlier unsuccessful synthetic Ruleset Test.

| Search or panel | Recorded query or setting | Captured result |
| --- | --- | --- |
| Failed-logon visualization | `data.win.system.eventID:4625`; Count; Date Histogram on timestamp | Failed Windows Logins Over Time |
| Successful-logon panel | `data.win.system.eventID:4624` | Successful Windows Logins Count: 32 in the dashboard's Last 24 hours |
| Correlation-alert verification | `rule.id:100101`; agent 001; Last 15 minutes | One alert, level 10 |
| Alert document | Manager wazuhlab; EventChannel | 8 December 2026, 14:28:29.732 CET; frequency 6; firedtimes 1 |

The dashboard uses Last 24 hours; the correlation search uses Last 15 minutes. These snapshots are distinct. A correlation alert is separate from the individual authentication events that contribute to it, and `rule.firedtimes:1` is not a count of failed sign-ins.

## Recorded rule configuration

The report transcribes the following local configuration, which is also visible behind the Ruleset Test panel:

```xml
<group name="local,windows,authentication_failed,">
  <rule id="100101" level="10" frequency="6" timeframe="600">
    <if_matched_sid>60122</if_matched_sid>
    <description>Repeated Windows logon failures:
      six attempts within ten minutes.</description>
    <group>possible_brute_force,</group>
  </rule>
</group>
```

This records the configured intent. The positive test confirms that rule 100101 generated an alert during the controlled sequence; it does not independently establish every counting boundary or behavior across multiple agents.

## Test evidence and troubleshooting

The report records a successful rule syntax check with exit status 0, a manager restart and an active service before testing. It also records six local PowerShell LogonUser calls against the nonexistent account `SOC_Test_NoSuchUser`, one second apart; each returned `success=False` and `error=1326`. These details are report-based session observations, without attached terminal captures or the full test script.

The screenshots independently show the live rule 100101 alert and its details. An earlier synthetic JSON input labelled `SOC-LAB-SYNTHETIC` matched generic rule 1002, level 2. That troubleshooting attempt did **not** validate the intended correlation rule and is retained as such.

## Training evidence

[TryHackMe - Introduction to SIEM](https://tryhackme.com/room/introtosiem) is the room linked on the assignment card. Historical 100% completion evidence is already documented in [Task 10, report page 5](../task-10-siem-wazuh/evidence/report.pdf) and [Task 11, Figure 12](../task-11-siem-log-ingestion/evidence/report.pdf). The Task 12 PDF does not include a new room-completion screenshot. Reusing the historical evidence does not establish a new completion or mentor acceptance for Task 12.

## Interpretation and limitations

- The alert was explained by authorized laboratory testing; the `possible_brute_force` label is not proof of an actual attack.
- Below-threshold and outside-window negative tests were not performed. Exact threshold behavior remains unverified.
- No email or desktop notification was configured; the demonstrated result is alert visibility in Threat Hunting.
- The supplied evidence contains screenshots and a written report, without raw event exports, a configuration-file export or terminal captures.
- The two files named 134153.png and 134153(1).png were reported as byte-identical; their image appears once in the appendix.

For real SOC triage, investigate the account, source, logon type, timing and related successful logons. Unexplained repetition, privileged targets or suspicious successes require investigation and escalation under the relevant SOC procedures.

## What I learned

I practiced turning authentication searches into a dashboard and tracing a controlled test into a custom correlation alert. I learned to distinguish a rule's configuration from tested behavior, an individual failure from a correlation alert, and synthetic troubleshooting output from live collection evidence.

All practical tests were performed on owned or authorized lab systems. This GitHub publication does not submit the assignment to the Academy portal.
