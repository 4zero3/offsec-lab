# SOC investigation playbook — The Greenholt Phish

[← Case study](README.md) · [TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md)

**Pre-assessment · Planning · Evidence validation**

This is the public adaptation of the detailed preparation developed before the room. It preserves the twelve assessment objectives, the additional original-message integrity check (ID 00), and the intended decision logic. It is a reusable reference, not a log claiming that each proposed step was executed.

## 01 · Sprint briefing

**Role:** SOC analyst.  
**Scope:** Supplied `challenge.eml`, authorized lab environment, passive infrastructure and reputation lookups, static attachment analysis.  
**Hypothesis:** Phishing or business email compromise; a legitimate message or compromised legitimate account must also be considered.

Establish what the message claims, what the available evidence actually supports, and what remains unresolved. Do not interact with suspicious links, reply to the sender, or execute the attachment.

## 02 · Assessment backlog

| ID | Evidence item | Why it matters | Preferred source |
| :---: | --- | --- | --- |
| 00 | Original email SHA-256 | Establish evidence integrity before analysis | Local hash of the unmodified EML |
| 01 | Transfer reference | Associate the message with the claimed transaction | Subject |
| 02 | Display name | Identify the claimed sender identity | From |
| 03 | Sender address | Distinguish the address from the display name | From |
| 04 | Reply address | Identify discrepancies in the intended reply destination | Reply-To |
| 05 | Originating IP | Establish the earliest supportable sending hop | Received headers and trusted gateway context |
| 06 | IP registration organization | Identify the registered infrastructure operator | WHOIS / RDAP |
| 07 | SPF record | Review the authorized sending policy | DNS TXT for the envelope-sender domain |
| 08 | DMARC record | Review authentication policy and alignment | DNS TXT for the relevant domain (lab-specific distinction below) |
| 09 | Attachment filename | Identify the declared attachment | MIME metadata |
| 10 | SHA-256 | Obtain a reproducible fingerprint of the attachment bytes | Local static hashing |
| 11 | File size | Compare local evidence and reputation metadata | Local byte count / hash lookup |
| 12 | Actual file type | Detect disagreement between declared name, MIME type and actual format | Static identification / hash lookup |

Case-specific answers are deliberately omitted. The actual workflow is documented in the [retrospective](README.md).

## 03 · Planned workflow and alternatives

### P0 · Evidence handling

Preserve the original message and its metadata. Record the acquisition context, timestamp and a hash of the original before analysis. Work on a separate copy in an isolated environment, with remote content and active attachments disabled. Use a unique working directory and avoid overwriting existing evidence. Where appropriate, verify the working copy against the original hash; filesystem read-only permissions are not a substitute for evidence integrity.

For a real incident, maintain provenance and chain of custody according to the organization's evidence-handling policy.

### P1 · Header analysis (01–04)

Start with the message's visible fields and expanded header view. Use Thunderbird's raw message source (`Ctrl+U`), a complete raw-header viewer or a MIME-aware parser if the interface omits a field, or if encoded values and folded headers need interpretation. Preserve the raw representation alongside the interpreted values.

A display name or From address is a claim, not proof of identity. Differences between From, Reply-To and Return-Path can be relevant, but legitimate mail services can also produce differences.

### P2 · Source analysis (05–06)

Review the Received chain in chronological context. Identify the trust boundary established by the receiving infrastructure and corroborate the earliest trustworthy hop rather than assuming the bottom-most header is always authentic. Use WHOIS or RDAP for the registered network organization.

A network registration result identifies infrastructure ownership or allocation, not the identity of the person who sent the message. Relays, forwarding and shared providers limit attribution.

### P3 · Authentication analysis (07–08)

Read Return-Path and authentication results recorded by a trusted receiving service. Check the SPF DNS record for the relevant envelope-sender domain. Examine DMARC policy and whether the authenticated SPF or DKIM identifier aligns with the visible From domain.

**Room-specific requirement:** the exercise requests SPF and DMARC lookups for the Return-Path domain. Follow the specified answer format for the room, while keeping the actual DMARC assessment of the visible From domain separate.

Current DNS policy is not proof of the configuration at delivery time. A permissive DMARC policy, or a successful authentication check, is not a verdict about message legitimacy.

### P4 · Static attachment analysis (09–12)

Read the MIME metadata without opening the attachment. Where extraction is necessary, use an approved tool in an isolated directory; treat attachment names as untrusted input, prevent path traversal and overwrites, and retain the original. Use exclusive file creation in a fresh directory without symlinks; a single collision check followed by a normal write does not guarantee no overwrite. Compute the hash from the decoded attachment bytes. Compare the exact byte size and format identification with available reputation metadata.

The room specifies SHA-256 using `sha256sum`, followed by a VirusTotal hash search. Search by hash only; do not upload the sample or confidential mail contents. A missing reputation result does not establish that a file is safe. Do not execute the sample.

### P5 · Final assessment

Correlate the reported behavior, header evidence, trusted authentication results, infrastructure context and static attachment findings. Record contradictory observations, distinguish facts from hypotheses, and state remaining uncertainty. In a real SOC, use the resulting confidence level and business impact to decide on containment, escalation and customer verification.

## 04 · Tool selection

| Requirement | First option | Alternative if required |
| --- | --- | --- |
| Header and MIME review | Built-in message source viewer | Read-only MIME-aware parsing |
| Registered IP organization | Online WHOIS / RDAP | Local WHOIS client |
| DNS records | Online DNS lookup | `dig` / `nslookup` |
| Fingerprint | Local `sha256sum` | Approved equivalent hash utility, if permitted |
| Size and format | Existing hash metadata | Local `stat` / `file` for static cross-checking |

Choose tools for evidence quality, scope and efficiency—not for the sake of using a particular interface.

## 05 · Training-platform constraints

Training platforms can prescribe a specific tool or exact answer format, and their lab environments may restrict available utilities. These constraints should be recorded separately from professional assessment requirements. Examples from other training contexts include limited VM tooling and incomplete coverage of network-discovery techniques. They are not established limitations of this email exercise.

Whether alternative valid methods incur a score penalty in this room is **UNKNOWN**.

## 06 · Definition of done

For an independently reproducible investigation, retain:

- Original EML hash (ID 00), preservation record and all twelve requested evidence items with sources and acquisition context.
- A distinction between claimed sender identity and supported transport origin.
- An interpretation of authentication, policy and alignment.
- Static attachment identification and any permitted reputation cross-checks.
- An evidence-supported conclusion, with unresolved questions clearly marked.
- A retrospective documenting material deviations from the plan.

**Status distinction:** Room completion, approximate duration, findings and the actual tool sequence are documented in the [retrospective](README.md). Original-message hashing and independent verification of the full evidence chain were not established by the completion notes.

## Reference

[TryHackMe — Phishing Analysis module](https://tryhackme.com/module/phishing)

[Assessment and reporting principles](../../../../methodology/assessment-and-reporting.md)
