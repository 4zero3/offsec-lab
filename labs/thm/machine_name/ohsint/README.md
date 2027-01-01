# OhSINT — investigation and retrospective

[← TryHackMe studies](../../README.md) · [Portfolio](../../../../README.md) · [Pre-assessment briefing](pre_pentest_briefing_ohsint.md)

**Passive OSINT · Information correlation · Training case**

| Context | Status |
| --- | --- |
| TryHackMe · OhSINT | Completed (7/7 questions) |
| Source material | A single image file |
| Date | 1 January 2027 |

> Public portfolio version. Personal information, identifiers, credentials, specific research paths and raw evidence are omitted. The complete lab documentation remains private.

## 1. Approach and methodology

The challenge demonstrated how individually unremarkable pieces of information can reveal a substantially more detailed picture when combined.

- Local image and metadata analysis.
- Evaluation of publicly supplied digital traces within the lab.
- Cross-checking findings from different sources and separating location assumptions from substantiated information.
- Review of unintentional exposure of sensitive information.

## 2. Constraints and workarounds

- **X/Twitter login wall:** Direct access to parts of the platform was restricted without login. Source availability was taken into account, and alternative evidence available within the challenge context supported cross-checking.
- **Wireless network data:** An isolated network finding does not establish a residence or current location on its own.
- **Unintentional disclosure on the blog:** Visual obscurity is not access control.
- **TryHackMe rate limit:** Rapid consecutive answer submissions triggered a temporary limit.

## 3. Findings

| Area of review | Lab observation | Security relevance |
| --- | --- | --- |
| Image metadata | Identity and location attributes were present | Unintentional linkability |
| Profile information | The avatar could be identified | Digital identity and recognition |
| Location data | Different sources provided location information | Location assumptions require cross-checking |
| Wireless network information | The network identifier could be correlated within the lab | Risks of unnecessary network information disclosure |
| Contact details | A public source contained an email address | Privacy and possible further exposure |
| Travel information | A post contained information about a stay | Unwanted disclosure of time-sensitive location data |
| Secret | A lab password had been unintentionally disclosed | Client-side presentation does not protect secrets |

## 4. Challenge completion

| Question | Result |
| --- | --- |
| Avatar | Cat |
| City | Confirmed |
| WLAN SSID | Confirmed |
| Personal email address | Confirmed |
| Website / source | GitHub |
| Travel destination | Confirmed |
| Password | Confirmed |

**TryHackMe: 7/7 solved, as recorded in the original lab documentation.**

## 5. Lessons learned

- **Information gain:** Combining individually unremarkable metadata and public content can create significant privacy risks.
- **Metadata limitations:** GPS information in an image does not automatically establish residence. Sources must be evaluated independently.
- **Reliability:** Platform changes, access restrictions and outdated content affect evidentiary value.
- **Protective measures:** Remove unnecessary metadata before publication, reduce unnecessary linkability across personal profiles, avoid disclosing network or real-time location information without consideration, and never include secrets in client-delivered content. Handle reported secret exposure in real environments according to the agreed procedure.

## 6. Documentation

The [pre-assessment briefing](pre_pentest_briefing_ohsint.md) records the intended approach and scope.

The original screenshots and unredacted illustration remain in the private evidence collection. This report is a public summary, not a substitute for the underlying evidence.
