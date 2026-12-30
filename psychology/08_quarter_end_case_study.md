# Quarter-end payment review

[← Human factors](README.md) · [Portfolio](../README.md)

**A fictional case study in approval controls** · Synthetic records · Proposed retest

> **Decision** · Keep payment Q-17 on hold. The available record confirms the business priority and an earlier approval. It does not establish approval for the current revision.

## The question at handover

A finance team is closing the quarter. The incoming analyst inherits a payment marked urgent. The dashboard says “approved,” while the handover note says the latest revision is awaiting review. Which record should determine whether the payment can proceed?

For this exercise, the organization requires an independent approval tied to the exact payment revision. Changes to the payment amount require a fresh review. The previous shift may hand over a pending item without releasing it.

## Evidence available to the incoming analyst

| Record | Entry | What it establishes |
| --- | --- | --- |
| Payment register | Q-17, revision 3, amount amended | Revision 3 is current. |
| Business queue | Priority confirmed for quarter-end | The business wants prompt handling. |
| Approval register | Decision A-41 approved revision 2. Review R-18 for revision 3 is pending. | The last completed approval covers the earlier amount. |
| Dashboard | Approved · A-41 | The dashboard repeats the earlier decision. |
| Shift handover | Hold Q-17 pending R-18. Incoming finance reviewer owns follow-up. | The open review has an owner and a recorded hold. |

## My assessment

The approval ID resolves the apparent contradiction. The dashboard and the register agree about A-41. Only the register makes it clear **which revision A-41 covers**.

I would report a display issue in this example. The summary presents an earlier approval without the revision needed to interpret it. The team could waste time reconciling records or act on an outdated status. The record gives no evidence that a payment was released, that the release control failed or that an employee made an error.

One question remains open. Does the release system independently check the current revision? The records shown here cannot answer it.

## Applying the Verification Bands

The [Verification Bands](07_applied_se_scenario_quarter_end.md) help separate the parts of this case that deserve different conclusions.

| Band | Assessment |
| --- | --- |
| **VB1** | R-18 is pending. The recorded hold preserves that unfinished check. |
| **VB2** | The dashboard could invite an assumption that A-41 covers revision 3. We have no evidence anyone made that assumption. |
| **VB3** | The deadline is real within the scenario. The handover preserved the hold, so the record does not show that urgency displaced review. |
| **VB4** | Two views refer to A-41. That is one approval. Whether anyone treated the views as independent confirmation is unknown. |

## Proposed change and retest

Show the revision and the decision together. Preserve the earlier approval in the history. Give the incoming reviewer the current status, the next responsible role and a way to leave the item on hold.

| Proposed check with synthetic data | Expected outcome |
| --- | --- |
| Open revision 3 while R-18 is pending. | The current view shows the hold and the outstanding review. A-41 is labeled as historical. |
| Hand the item to the incoming shift. | The hold persists and the receiving reviewer can identify the open decision and its owner. |
| Check release eligibility with only A-41 recorded. | Release stays unavailable for revision 3. |
| Record a valid independent approval for revision 3 with all other requirements met. | The item becomes eligible, and the decision history retains both revisions. |

These are acceptance criteria for a proposed design. No live system was tested and no retest results are claimed.

## What I would tell the process owner

**Verification must be normal, not heroic.** A reviewer should be able to answer “Approved for which revision?” from the same screen used to decide whether work can continue.

[Defensive decision points](../methodology/defense/07_decision_points.md) · [Assessment and reporting](../methodology/assessment-and-reporting.md)

---

[← Verification Bands](07_applied_se_scenario_quarter_end.md) · [Back to human factors](README.md)
