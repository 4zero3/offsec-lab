# Scope and intent

[← Human factors](README.md) · [Portfolio](../README.md)

**What would a careful person need in order to make this decision well?**

In operations, a request can be genuine, the work can be urgent and the approval can still be outstanding. I start by separating those three facts. This keeps the review focused on the decision the system asks someone to make.

## Define the unit of review

For the [quarter-end case](08_quarter_end_case_study.md), the unit is one payment release. The review starts when the payment enters the approval queue and ends when an authorized reviewer releases it or records a hold. The employee's personality is outside that scope.

| Review question | Evidence I would look for |
| --- | --- |
| What should happen? | The applicable approval rule and its version |
| What could the reviewer see? | The task view and the status of each required check |
| What choices were available? | Approval, hold and escalation options for that role |
| What happened? | A dated decision record tied to this version of the request |
| What remains uncertain? | Missing records, conflicting accounts or incomplete coverage |

## Keep three statements separate

**Observation.** The handover record contains no second approval.

**Hypothesis.** The incoming reviewer may have lacked a way to see the approval status. A delayed update could produce the same record.

**Decision.** Under the example policy, the payment stays on hold until the required approval can be confirmed. The cause of the missing entry remains open.

The distinction matters because a later audit record could change the explanation without changing what the reviewer was justified in doing at the time.

This approach draws on [NIST's human-centered cybersecurity work](https://www.nist.gov/programs-projects/human-centered-cybersecurity). The payment example and review questions are my own.

---

[Overview](README.md) · [Cognitive biases →](01_cognitive_biases_as_attack_surface.md)
