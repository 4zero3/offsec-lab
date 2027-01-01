# Address consistency failure — practice

[← Case study](README.md) · [Portfolio](../../../README.md)

## Step 1 — UI baseline
Contradictory country/address combination introduced.

Observed:
- frontend validation error triggered
- mismatch indication shown

## Step 2 — workflow continuation
Workflow continued without correction.

Observed:
- state remained usable
- no immediate blocking

## Step 3 — preview behavior
Checkout preview reached.

Observed:
- contradictory invoice / delivery representation visible
- no normalization applied

## Step 4 — completion path
Workflow continued through completion.

Observed:
- no blocking condition triggered
- flow reached final state

## Step 5 — persistence check
Order state reviewed after completion.

Observed:
- contradictory data in stored order view
- contradiction persisted
