# Cross-Site Scripting — Filters & Bypasses

**Program:** TechBiz Academy SOC Analyst Internship — supplementary practice lab  
**Environment:** Authorized TechBiz simulated practice range  
**Status:** Completed — all objectives and questions confirmed in supplied transcript  
**Method:** Guided exercise using built-in hints and mentor explanations  
**Documentation added:** 2 December 2026

## Objective
Understand reflected and stored XSS, evaluate a limited input filter and escape an HTML attribute context. This practice lab is separate from the numbered internship assignments.

## Work performed and confirmed results

| Input | Context reported by simulator | Test and outcome |
| --- | --- | --- |
| search | Input echoed directly into page body | Script payload execution reported; reflected classification accepted |
| comment | Only script tags stripped | Image error-handler payload execution reported; storage objective confirmed |
| profile | Input inside value="..." without encoding | Initial script payload rendered as text; quote-and-tag breakout subsequently executed |

Historical simulator commands, each run inside the TechBiz practice range:

```text
xss search <script>alert(1)</script>
```

The simulator reported alert execution in the reflected search response.

```text
xss comment <img src=x onerror=alert(1)>
```

The error handler bypassed a filter that only stripped script tags. The simulator stated that the payload was stored and runs for every visitor. A separate second-user browser session was not independently observed.

```text
xss profile <script>alert(1)</script>
```

This initial attempt stayed inside the quoted value attribute according to the simulator, with no execution.

```text
xss profile "><script>alert(1)</script>
```

The leading quote closes the attribute value and the greater-than sign closes the opening tag, allowing a new script element. Execution and the attribute-breakout objective were reported.

These are simulator controls, not commands for a real Bash shell. No external website was tested.

## Evidence excerpts

Selected lines from the learner-supplied transcript:
```text
[+] Objective complete — Get a payload to execute in the search field
[+] Objective complete — Bypass the tag filter on the comment field
[+] Objective complete — Confirm the comment payload is stored
[+] Objective complete — Break out of the attribute context in profile
████ LAB COMPLETE ████
All objectives met and all questions answered.
```

Answers q1–q5 were accepted. The returned challenge flag is omitted.

## What I learned
- Reflected content is returned immediately; stored content persists for later rendering.
- Rendering context determines how a test input is interpreted.
- Stripping script tags alone does not remove all executable HTML contexts.
- An unsuccessful payload does not demonstrate that a field is safe.
- Attribute breakout alone does not establish DOM-based XSS; the transcript does not identify a client-side source-to-sink implementation.

## Defensive and SOC takeaways
Use context-appropriate output encoding, safe text APIs for plain content and a maintained sanitizer when HTML is intentionally permitted. CSP can limit execution when correctly configured but does not replace safe rendering. These controls were discussed, not implemented or retested.

During an actual investigation, distinguish an injection attempt, browser execution and demonstrated impact. Correlate requests, stored changes, affected responses and user activity. No credential theft, real-user impact or account compromise was demonstrated here.

## Limitations and numbering
Evidence is pasted simulator output, not raw HTTP traffic, source code or an independent browser trace. The page heading labels the exercise 05, while its internal banner says LAB 04; the directory follows the page heading. Completion is supported by the final simulator message, not an independently verified numeric grade.

[Practice lab index](../README.md) · [Main portfolio](../../README.md)
