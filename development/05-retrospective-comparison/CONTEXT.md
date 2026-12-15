# Stage 05 — Retrospective comparison

Proposed scope for discussion.

## Outcome

A researcher can compare the baseline and model-guided policy using historical outcomes.

## Inputs and discussion

Use the [product brief](../../docs/design/product-brief.md) and the [preceding stage](../04-model-guided-selection/CONTEXT.md). When implementation begins, read that stage’s reviewed handoff.

Agree on permitted training data, shared starting conditions, budget, and progress measures. Decide whether the chosen methods need tuning.

## Proposed deliverables

Deliver a retrospective result source and reproducible comparison runner using the existing campaign operations. Document fitting and evaluation boundaries.

## Completion evidence and handoff

Run both policies from identical initial observations. Change unrevealed outcomes and verify that the next recommendation is unaffected with decision inputs and randomness held fixed. Report progress against consumed budget.

Record the delivered behavior, evidence, and consequential decisions in this stage’s `output/handoff.md` at review.
