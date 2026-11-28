# Task 08 — Cyber Kill Chain + MITRE ATT&CK Intro

**Work type:** Theory and hypothetical mapping  
**Portfolio status:** Documented from report

[Report and embedded evidence](evidence/report.pdf) · [Evidence index](evidence/README.md)

## Objective and work

I reviewed the seven Cyber Kill Chain stages, the distinction between ATT&CK tactics and techniques, Brute Force (T1110), and a hypothetical invoice-attachment attack mapped onto the Kill Chain.

## Conceptual mapping

| Cyber Kill Chain stage | Hypothetical action |
| --- | --- |
| Reconnaissance | Identify an accounting employee and business email |
| Weaponization | Prepare an exploit-bearing invoice and payload |
| Delivery | Email the attachment |
| Exploitation | A vulnerable reader permits attacker code execution |
| Installation | Install a backdoor with a reboot-start mechanism |
| Command and Control | Establish communication for commands and results |
| Actions on Objectives | Copy financial documents and exfiltrate them |

This is an educational scenario that assumes exploitation succeeds. It was not executed, reconstructed from logs or observed in an organization. Brute Force was studied separately and is not inserted into this attachment scenario.

## ATT&CK learning

Tactics describe an adversary's purpose; techniques describe how behavior is carried out. The matrix is not a mandatory chronological sequence. The source report discusses T1110 under Credential Access and cites a documented campaign example separately from its own hypothetical mapping.

## Evidence and limits

The two-page report supports conceptual study and written mapping only. No Task 8 TryHackMe completion proof or practical artifacts were located. The saved listing supplies the task title, not expanded room requirements; complete assignment compliance is not asserted.

## Junior SOC takeaway

Use frameworks to organize evidence and communicate behavior. Do not assign a technique merely because a stage appears in a diagram. C2 describes the control channel; Actions on Objectives describes the outcome pursued through access.

## References recorded in the original work

- [Lockheed Martin — Cyber Kill Chain](https://www.lockheedmartin.com/en-us/capabilities/cyber/cyber-kill-chain.html)
- [MITRE ATT&CK — Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/)
- [MITRE ATT&CK — Brute Force, T1110](https://attack.mitre.org/techniques/T1110/)

These are references from the source report, not a claim that the pages were revalidated during portfolio preparation.

[Back to portfolio](../../README.md)
