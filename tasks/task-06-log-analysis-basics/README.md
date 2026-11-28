# Task 06 — Understanding Logs & Log Analysis Basics

**Work type:** Theory, illustrative log analysis and guided training  
**Portfolio status:** Documented from report

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and work

I described five log categories and their sources, broke down an Apache Combined Log Format entry, compared ordinary-looking and suspicious HTTP request examples, and explained baselines for anomaly detection and SIEM tuning.

The report is dated 23 November 2026. Its sample log entries are educational illustrations, not collected production logs or evidence of a live attack.

## Analysis and learning outcomes

- Identify the client address, timestamp and UTC offset, HTTP method, requested path, protocol, response status, response size, Referer and User-Agent.
- An encoded SQL-like expression in a query parameter warrants investigation as a possible injection attempt.
- HTTP 500 indicates a server-side error; it does not establish a database error, its cause, successful SQL injection or compromise. Application and database logs would be needed.
- User-Agent and Referer are client-controlled. A sqlmap-labelled User-Agent is an investigation lead, not proof that the tool ran. A browser-like User-Agent and status 200 do not prove benign behavior.
- Establish normal activity over a suitable period, then correlate deviations with user, host and application context. An anomaly alone is not a confirmed incident.

## Training evidence

Page 1 contains 100% completion screenshots for Intro to Logs and Investigating Windows. These rooms also appear in earlier tasks; the evidence is reused and does not represent two additional unique room completions. The screenshots support completion status, not independent reproduction of every exercise.

## SOC relevance and limitations

This task demonstrates basic log interpretation and evidence-aware reporting. No raw Apache logs, application/database records or SIEM rule validation were supplied. No live SQL injection test or successful exploitation is claimed. Escalation would depend on corroborating evidence, affected assets and the authorized response process.

[Back to portfolio](../../README.md)
