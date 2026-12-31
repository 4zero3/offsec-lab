# The Greenholt Phish — investigation & retrospective

[← TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md) · [Investigation playbook](playbook.md)

**Email forensics · SOC triage · Methodology review**

| Context | Status |
| --- | --- |
| Environment | TryHackMe — Phishing Analysis module |
| Date | 31 December 2026 |
| Scope | Authorized analysis of a supplied email sample |
| Room status | Completed (self-reported) |
| Execution time | Approx. 15 minutes, including the initial methodological detour |
| Published material | Investigation plan and retrospective, without room answers |

## Situation

A sales employee at Greenholt PLC reported an unusual email apparently sent by a known customer. A generic greeting, unexpected payment request and unsolicited attachment prompted escalation to the SOC. The objective was to examine the message, its reported origin and the attachment before reaching a conclusion about authenticity.

The working hypotheses included phishing, business email compromise and legitimate communication. The scenario's warning signs justified investigation, but did not by themselves establish which hypothesis was correct.

## Preparation vs. execution

Before starting the exercise, I prepared a detailed [investigation playbook](playbook.md) covering twelve evidence items, command-line alternatives, DNS authentication, static attachment analysis and a final assessment.

The actual exercise was considerably simpler. I initially approached it as a command-line investigation, then recognized that the available email view already exposed much of the required information. Reading email headers is familiar work from IT operations. The room was completed in approximately 15 minutes, including that change of approach.

| Prepared approach | Actual workflow / evidence status |
| --- | --- |
| Parse email headers with command-line tools | Read the available header information directly in the browser-based lab |
| Investigate the sending infrastructure | Online WHOIS lookup |
| Investigate SPF and DMARC policy | Online DNS lookups |
| Extract, hash and identify the attachment | Room completed; the exact tools and case-specific results were not retained in this public record |
| Correlate findings and document a verdict | Room completed; no independently reproducible verdict is published |

WHOIS and DNS lookup were the only additional online lookup tools I identified as necessary in my retrospective. The prepared command-heavy workflow was not needed in full. Planning time was not measured separately.

## Kaizen — complexity is not a quality metric

The preparation was useful as a reference and contingency plan, but I had overestimated the complexity of this specific task. Starting with familiar command-line techniques before inspecting the simplest available evidence introduced unnecessary friction.

For future investigations:

- Read the objective and inspect the evidence already available before selecting tools.
- Prefer the shortest reliable route that meets the evidence and reporting requirements.
- Escalate to deeper analysis when a gap, inconsistency or additional risk actually requires it.
- Treat platform-specific answer formats separately from professional evidence standards.

A comprehensive playbook is a set of options, not a requirement to execute every option.

## Defensive implications

For a real payment-related alert, pause the transaction and verify the request through an established independent customer contact channel. Preserve the message and relevant mail gateway records, distinguish apparent sender identity from authenticated transport, and keep suspicious attachments isolated. Escalate based on the evidence rather than the confidence of the initial report.

These are proposed professional controls, not actions performed against a live organization.

> **Publication boundary:** This entry records the learning exercise and the author's retrospective. It does not publish the original email, lab answers, hashes, addresses, or an unverified incident verdict.

[Read the complete preparation and fallback playbook →](playbook.md)
