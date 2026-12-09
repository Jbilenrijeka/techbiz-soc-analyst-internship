# Task 13 - Phishing Email Analysis

**Author:** Josip Bilen  
**Programme:** TechBiz Academy SOC Analyst Internship, Week 5  
**Report date:** 9 December 2026  
**Practical evidence:** 8-9 December 2026  
**Evidence status:** Documented from the supplied eight-page report and five screenshots. Academy submission, grading and mentor acceptance are not asserted.

[Read the PDF report](evidence/report.pdf) | [Evidence notes](evidence/README.md) | [Back to portfolio](../../README.md)

## Objective and scope

Analyze a suspicious training email, identify sender and content red flags, review available URL intelligence and write a reasoned SOC assessment.

This is educational analysis of a public laboratory sample, `sample3.eml`, viewed as source text in the `jacobdcook/Phishing-Analysis-Lab` repository. The sample analysis is separate from the completed TryHackMe room. Findings are based on the captured headers, HTML source and historical VirusTotal views; the complete original email was not independently parsed or authenticated for the report.

## Tools and work performed

- Reviewed email headers and HTML source through GitHub.
- Compared the claimed PayPal identity with the actual sender, Return-Path and Reply-To.
- Recorded the sample's SPF, DKIM and DMARC results.
- Identified the financial lure, urgency and shortened destination link.
- Reviewed a historical VirusTotal URL report and its captured intermediary page.
- Completed [TryHackMe - Phishing Analysis Fundamentals](https://tryhackme.com/room/phishingemails1tryoe); E5 shows **Room completed: 100%** at that exact room URL.

No attachment execution, new sandbox detonation or live mail-server authentication check is evidenced.

## Observations and interpretation

| Evidence | Observed finding | Interpretation and limit |
| --- | --- | --- |
| E1: sender identity | PayPal Billing Department; `accounting@paypaI-resolution[.]com` in From and Return-Path; `dispute-center@paypaI-resolution[.]com` in Reply-To | Lookalike branding; the report transcribes an uppercase I after paypa. Matching From and Return-Path does not authenticate PayPal. |
| E1: authentication | Recorded SPF fail, DKIM fail and DMARC fail; DMARC includes `p=NONE dis=NONE` | Supporting context from the training sample, not newly verified receiving-server results or evidence of enforced quarantine. |
| E2: message content | Claimed USD 849.99 payment, Geek Squad subscription reference, urgent dispute request and PayPal branding | Financial pressure and impersonation support the phishing assessment. |
| E2-E3: shortened link | TinyURL link obscures the destination | The final downstream payload is not established by the captures. |
| E3: historical URL report | 3 / 93 checks flagged the URL | Supporting vendor findings, not a probability of maliciousness or a new December scan. |
| E4: captured page | TinyURL intermediary with a Google Maps preview; report header also shows a reCAPTCHA URL | Does not demonstrate a PayPal login page, credential theft or malware download. |
| E5: training | Required room URL visible with 100% completion | Evidence of guided room completion, separate from the sample analysis. |

## Indicators for investigation

All indicators below are **defanged** and reproduced as sample observations.

| Indicator | Recorded role | Limit |
| --- | --- | --- |
| `paypaI-resolution[.]com` | Lookalike sender and reply domain | The uppercase I is preserved from the report's transcription. |
| `87[.]120[.]37[.]118` | Sending IP in the sample's Received header | Ownership and current reputation were not verified. |
| `hxxps://tinyurl[.]com/y6b3kw8e` | Link in the HTML and captured lookup | A final malicious destination is unconfirmed. |

The visible `multipart/mixed` header and `cid:paypal-logo` reference do not establish an attachment filename, hash or malicious file. No such result is claimed.

## Historical VirusTotal review

E3 was captured on 8 December 2026. Its displayed report date is **24 October 2026, 18:55:17 UTC**.

| Vendor | Displayed classification |
| --- | --- |
| Chong Lua Dao | Malicious |
| SafeToOpen | Phishing |
| SOCRadar | Phishing |

The result supports the combined assessment but is not conclusive in isolation. The observed intermediary and report header do not establish the exact redirect chain. Changes over time are possible explanations, not verified findings. Shared providers such as Google and TinyURL are not classified as malicious as a whole.

## Assessment and recommended SOC response

**Verdict: phishing - PayPal impersonation in a training sample.** The combined lookalike identity, financial lure, urgency, recorded authentication failures and historical URL detections support the report's high-confidence classification. This is not evidence that a real mailbox or endpoint was compromised.

For a real incident, recommended follow-up would be to preserve the original email, quarantine it under policy, search mail logs for related messages and correlate proxy, DNS, endpoint and identity logs. Credential entry, file execution or suspicious sign-ins would require escalation under the incident procedure. Any blocking should be narrowly scoped and validated.

These response actions were **recommendations**, not actions performed during this exercise.

## What I learned

I practiced checking actual sender details rather than trusting a display name, combining authentication results with message content, recording defanged indicators and qualifying URL-intelligence findings. I learned to separate a phishing verdict from unproven claims about attachments, downstream payloads or user compromise.

## Sources and evidence limits

- Supplied report: eight pages, with five screenshots mapped in the [evidence notes](evidence/README.md).
- [Original sample location](https://github.com/jacobdcook/Phishing-Analysis-Lab/blob/main/samples/sample3.eml), as identified in the report. The screenshots are the reviewed evidence; the source was not re-downloaded during portfolio preparation.
- [Required TryHackMe room](https://tryhackme.com/room/phishingemails1tryoe): completion shown in E5.
- VirusTotal results are historical screenshots, not a current threat-intelligence lookup.
- The evidence does not establish whether the user opened the destination; no claim is made either way.

This is a personal student portfolio documenting authorized training work. The public PDF removes the student identifier. Publishing here does not submit the assignment to the Academy portal.
