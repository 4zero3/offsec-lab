# Human factors and decision architecture

[← Portfolio](../README.md) · [Quarter-end case study](08_quarter_end_case_study.md) · [Defensive decision points](../methodology/defense/07_decision_points.md)

> **Verification must be normal, not heroic.**

A payment is due, the regular reviewer is unavailable and the next shift has taken over. Can the incoming analyst tell which checks are complete, who owns the next decision and whether the payment must stay on hold?

That is where I start a human factors review. I want to know what a person could see and do at the point of decision. A missing entry in a log tells me where the record ends. Explaining why it ends there takes more evidence.

## Start with the case

| Read | What you will find |
| --- | --- |
| [Quarter-end payment review](08_quarter_end_case_study.md) | A fictional handover, a decision and a proposed retest |
| [Verification Bands](07_applied_se_scenario_quarter_end.md) | Four patterns I use to review how a team verifies a decision |
| [Defensive decision points](../methodology/defense/07_decision_points.md) | Questions to carry into other approval workflows |

**Evidence status.** The case uses synthetic records. I developed the Verification Bands as a conceptual tool for discussing process design. Their reliability and predictive value have not been established. The model describes situations and makes no assessment of individual employees.

## Review notes

| Topic | Question |
| --- | --- |
| [Scope and intent](00_scope_and_intent.md) | Which decision are we reviewing, and what evidence would change our view? |
| [Cognitive biases](01_cognitive_biases_as_attack_surface.md) | What else could explain the same observation? |
| [Authority, trust and roles](02_authority_trust_and_role_exploitation.md) | Who can set a priority, and who can approve the action? |
| [Workload and decision fatigue](03_time_pressure_and_decision_fatigue.md) | What can we infer from the available research? |
| [Team norms and speaking up](04_identity_group_and_social_alignment.md) | Can someone raise a concern and get a response? |
| [Timing and handovers](05_timing_stress_and_context_windows.md) | Which checks survive a shift change? |
| [Ethics and boundaries](06_ethics_and_operational_boundaries.md) | What protects participants and limits the review? |

## Sources and further reading

The following sources inform the questions above. I use them as background for the examples and proposed controls. None of these sources validates the Verification Bands.

### Human-centered security

- NIST · [Human-Centered Cybersecurity](https://csrc.nist.gov/projects/human-centered-cybersecurity/about) and [ConnectCon 2024 workshop summary, SP 1332](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.1332.pdf)
- ENISA · [Cybersecurity Culture Guidelines — Behavioural Aspects of Cybersecurity](https://www.enisa.europa.eu/sites/default/files/publications/WP2018%20O.3.3.2.%20Review%20of%20Behavioural%20Sciences%20Research%20in%20the%20Field%20of%20Cybersecurity.pdf)
- UK NCSC · [Cyber security culture principles](https://www.ncsc.gov.uk/collection/cyber-security-culture-principles), [openness and reporting](https://www.ncsc.gov.uk/collection/cyber-security-culture-principles/principle-2) and [organisational phishing defenses](https://www.ncsc.gov.uk/guidance/phishing)

### Empirical work

- Zhuo et al. · [The Impact of Workload on Phishing Susceptibility](https://www.ndss-symposium.org/wp-content/uploads/usec2024-24-paper.pdf) · The [workload note](03_time_pressure_and_decision_fatigue.md) discusses the limits of applying this experiment to finance workflows.
- Vance et al. · [The Fog of Warnings](https://www.usenix.org/conference/soups2019/presentation/vance) · Repeated notifications and responses to warnings.
- Hartwig and Reuter · [Nudge or Restraint](https://peasec.de/paper/2021/2021_HartwigReuter_NudgingCybersecurityRepresentativeStudy_EuroUSEC.pdf) · Attitudes toward cybersecurity nudges in Germany.
- Van Bavel and Rodríguez-Priego · [Nudging Online Security Behaviour with Warning Messages](https://publications.jrc.ec.europa.eu/repository/bitstream/JRC103223/jrc103223.pdf) · Online experiment on warning messages.
- Egelman, Cranor and Hong · [An empirical study of browser phishing warnings](https://web.mit.edu/6.033/2014/wwwdocs/papers/youvebeenwarned.pdf) · Browser warning design and behavior.
