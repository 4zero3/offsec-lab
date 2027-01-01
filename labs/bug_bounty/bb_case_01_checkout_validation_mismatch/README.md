# Address consistency failure — bug bounty case

[← Labs](../../README.md) · [Portfolio](../../../README.md)

## Context

Real black-box investigation against private e-commerce checkout workflow.

Narrow question:

> Does the system enforce one logically consistent address state across editing, preview, order completion, and stored order data?

Answer: no.

## Core finding

Contradictory address state was:

- introduced through normal interaction
- accepted by backend-supported workflow  
- visible in checkout preview
- carried through order completion
- persisted in final order data

**introduced → accepted → propagated → persisted**

## Structure

- `01_scope.md` → target surface, question, constraints
- `02_praxis.md` → execution path, transitions  
- `03_results.md` → result chain, conclusion
- `04_dead-ends.md` → rejected interpretations
- `05_defense-identification.md` → control failure
- `06_defense-improvement.md` → prevention
- `07_kaizen.md` → operator lesson

## Central pivot

Decisive transition: contradictory state moved from local form anomaly → accepted workflow state.

Preview, completion, persistence then evaluated against backend-accepted state.

## Evidence logic

**UI signal** → **workflow propagation** → **persistence**

Full chain makes the case report-worthy.

## Key lesson

> Contradictory state survived workflow transitions → became stored business data.
