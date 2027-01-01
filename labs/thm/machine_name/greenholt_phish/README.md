# The Greenholt Phish — investigation and retrospective

[← TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md) · [Investigation playbook](playbook.md)

**Email forensics · SOC triage · Methodology review**

| Context | Status |
| --- | --- |
| Environment | TryHackMe — Phishing Analysis module |
| Date | 31 December 2026 |
| Scope | Authorized analysis of a supplied email sample |
| Room status | Completed · 360 points · 105-day streak (self-reported) |
| Execution time | Approx. 15 minutes, including the initial methodological detour |
| Assessment | Phishing / suspected BEC attempt, supported by the recorded findings |
| Evidence basis | Author's completion report; original sample not independently re-examined for this publication |

## Situation

A sales employee at Greenholt PLC reported an unusual email apparently sent by a known customer. A generic greeting, unexpected payment request and unsolicited attachment prompted escalation to the SOC. The objective was to examine the message, its reported origin and the attachment before reaching a conclusion about authenticity.

The working hypotheses included phishing, business email compromise and legitimate communication. The scenario's warning signs justified investigation, but did not by themselves establish which hypothesis was correct.

## Preparation vs. execution

Before starting the exercise, I prepared a detailed [investigation playbook](playbook.md) covering twelve evidence items plus original-message integrity (ID 00), command-line alternatives, DNS authentication, static attachment analysis and a final assessment.

The actual exercise was considerably simpler. I initially approached it as a command-line investigation, then recognized that the Thunderbird's raw message source already exposed much of the required information. Reading email headers is familiar work from IT operations. The room was completed in approximately 15 minutes, including that change of approach.

| Prepared approach | Actual workflow / evidence status |
| --- | --- |
| Parse email headers with command-line tools | Thunderbird raw message source (`Ctrl+U`) in the lab |
| Investigate the sending infrastructure | Online WHOIS lookup |
| Investigate SPF and DMARC policy | MXToolbox DNS lookups in the host browser |
| Extract, hash and identify the attachment | One terminal command (`sha256sum`) in the offline VM; VirusTotal hash lookup from the host, without uploading the file |
| Correlate findings and document a verdict | Phishing / suspected BEC attempt, based on the findings below |

The full CLI workflow was unnecessary: raw-source inspection, browser-based enrichment (WHOIS, DNS and hash reputation), and a single local hash command were sufficient. Planning time was not measured separately.

## Findings and interpretation

| Recorded finding (redacted) | Interpretation |
| --- | --- |
| Unexpected payment request and unfamiliar reply address on a different domain | Consistent with a phishing or payment-diversion attempt; confirm through an independent customer channel |
| Historical SPF failure and indeterminate DMARC result | The recorded transport authentication did not establish the claimed identity; inspect trusted receiving infrastructure and alignment |
| Current DNS lookup showed a quarantine DMARC policy | Current policy is not proof of the policy in force at delivery; the historical policy and any change date remain unverified |
| Attachment name suggested a document, while the actual format was an archive | A misleading filename warrants isolation and static review |
| WHOIS identified a hosting provider | Infrastructure context only; it does not identify the sender |

**Assessment:** The combined recorded indicators support classifying the sample as phishing and a suspected BEC/payment-diversion attempt. Account compromise, attacker identity and an actual financial loss are not established. The exact lab answers remain excluded. No original evidence hash was recorded in the supplied completion report.

## Kaizen — complexity is not a quality metric

The preparation was useful as a reference and contingency plan, but I had overestimated the complexity of this specific task. Starting with familiar command-line techniques before inspecting the simplest available evidence introduced unnecessary friction.

For future investigations:

- Read the objective and inspect the evidence already available before selecting tools.
- Prefer the shortest reliable route that meets the evidence and reporting requirements.
- Escalate to deeper analysis when a gap, inconsistency or additional risk actually requires it.
- Inspect the raw message source when a mail client exposes only selected headers; an internal relay identifier is not necessarily the relevant originating hop.
- Separate offline artifact handling from approved external text-based enrichment. The lab VM had no internet access, according to the completion report. In production, external indicator searches must also conform to data-handling rules.
- Distinguish the authentication result at delivery from current DNS policy.
- Treat platform-specific answer formats separately from professional evidence standards.

A comprehensive playbook is a set of options, not a requirement to execute every option.

## Defensive implications

For a real payment-related alert, pause the transaction and verify the request through an established independent customer contact channel. Preserve the message and relevant mail gateway records, distinguish apparent sender identity from authenticated transport, and keep suspicious attachments isolated. Escalate based on the evidence rather than the confidence of the initial report.

These are proposed professional controls, not actions performed against a live organization.

> **Publication boundary:** This entry records the learning exercise and the author's completion notes. It does not publish the original email, lab answers, hashes, addresses or private identifiers. Findings and verdict are based on the supplied report, not independent sample examination.

[Read the complete preparation and fallback playbook →](playbook.md)
