# Password Cracking — Hashes and Wordlists

**Program:** TechBiz Academy SOC Analyst Internship — supplementary practice lab  
**Environment:** Authorized TechBiz simulated practice range  
**Status:** In progress — two account results confirmed; final objective and q4 acceptance unverified  
**Method:** Guided exercise using built-in hints and mentor assistance  
**Documentation added:** 2 December 2026

## Objective
Identify a supplied hash format, perform dictionary-based candidate testing and understand its limitations. The exercise simulates recovered records from a preceding SQL injection lab. No real accounts were targeted.

## Work performed and confirmed results

| Step | Evidence in supplied transcript | Assessment |
| --- | --- | --- |
| Enumerate records | hashes listed three synthetic account labels: admin, jsmith, finance | Records available within simulation |
| Identify a sample | Length: 32 characters; Most likely: MD5; hashcat -m: 0 | Simulator identified MD5; q1 and q2 accepted |
| First dictionary attempt | Cracked status for admin; admin objective completed | One simulated result confirmed; q3 accepted |
| Second dictionary attempt | Cracked status for jsmith; second-account objective completed | Second simulated result confirmed; q5 accepted |
| Attempt finance record | No result supplied | Final practical objective pending |
| Explain protection | Hint and mentor discussion of a per-user salt | Accepted q4 response not supplied |

## Tools and syntax
The simulator provides hashes and identify helpers plus a simplified Hashcat interface. It displayed Hashcat v6.2.6 and a rockyou.txt dictionary containing 14,344,391 words. These are scenario output, not independent confirmation of installed software, GPU use or actual wordlist processing.

Observed enumeration command:
```text
hashes
```

Redacted command structure:
```text
hashcat -m 0 REDACTED_HASH rockyou.txt
```

The second block is a redacted historical pattern, not a runnable command. The mode value selects MD5, followed by the target value and the candidate wordlist. Original hashes, recovered passwords and the flag are omitted from this public report.

Initial attempts included misspellings, literal placeholder characters and an omitted mode value. The learner corrected the syntax using hints. The identify helper expects an actual value without placeholder brackets.

## Evidence and interpretation
The transcript explicitly shows two Cracked results and accepted answers q1, q2, q3 and q5. It does not show LAB COMPLETE or an attempt against finance.

Hash cracking compares computed candidate hashes with a target; it does not decrypt the hash. A 32-character hexadecimal format alone is not unique proof of MD5; the classification here is based on the simulator's response and accepted answers.

No cracking duration was independently measured. The summary flag is not a timing benchmark. The finance hint calls its password strong, but no supplied result establishes its resistance. Failure to find a match in one wordlist would not prove password strength.

## What I learned
- Separate algorithm identification from successful candidate recovery.
- Supply the correct numeric hash mode.
- Distinguish offline dictionary testing from online authentication attempts.
- Report the actual result rather than infer success or resistance from a hint.
- A root-looking prompt does not prove root identity: whoami returned student; pwd and ls were unavailable in this simulator.

## Defensive and SOC takeaways
The mentor explained salt as the four-character answer suggested by q4. A distinct random salt per password reduces reuse of precomputed lookups; it does not prevent individual candidate testing or make fast MD5 appropriate for password storage. Password-specific hashing, suitable work factors, strong passwords and MFA address different risks. No controls were implemented or tested here.

An exposed credential store would require authorized incident response, assessment of affected accounts and review of subsequent activity. This simulation does not establish a successful login, account takeover or production compromise.

## Remaining work and evidence limits
- Supply the accepted q4 response.
- Attempt the finance record and document the actual result.
- Confirm the final all-objectives-complete message.

This report is grounded in pasted simulator output, not independently executed Hashcat workloads. A flag was revealed after two results, but this alone does not establish all-objective completion. The internal banner says LAB 05; a descriptive directory avoids conflict with the XSS page's inconsistent numbering.

[Practice lab index](../README.md) · [Main portfolio](../../README.md)
