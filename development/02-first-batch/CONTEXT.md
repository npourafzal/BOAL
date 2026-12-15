# Stage 02 — First batch

Proposed scope for discussion.

## Outcome

A researcher can import a fixed library, request a seeded proposal of a chosen size, and confirm a manually edited list that may be smaller than the proposal.

## Inputs and discussion

Use the [product brief](../../docs/design/product-brief.md) and the [preceding stage](../01-foundation/CONTEXT.md). When implementation begins, read that stage’s reviewed handoff.

The researcher provides a CSV with one row per candidate and columns for its inputs and outputs. Load populated output cells as existing observations and treat null output cells as unmeasured. This applies per output and includes libraries with no measurements. Attach the imported observations to the candidate from the same row.

Boal assigns each imported candidate a unique, stable ID, including candidates that arrive with an ID. Use the Boal ID in review, manual selection, confirmation, and result matching. Preserve any supplied ID as source metadata for display and traceability. Keep assigned IDs stable as candidates are sorted, filtered, or reloaded.

Discuss how the researcher identifies input and output columns, chooses the campaign's single objective from the output columns, and handles selection eligibility when a row is partially measured.

Prototype the notebook controls when implementing the example. A count slider or numeric selector and a candidate selector or ID entry field are options.

## Proposed deliverables

Deliver CSV import, validation, a seeded baseline, and draft and confirmation operations through the installed Python API. Let the researcher choose a proposal count, review the suggested IDs, then remove suggestions or manually enter eligible IDs. Show the final count before confirmation and record both the original proposal and the confirmed list. Only the confirmed IDs become pending. Give the notebook example an interactive count and selection control backed by those same operations.

## Completion evidence and handoff

Request 25 candidates, remove suggestions and manually enter at least one eligible replacement using its Boal ID, then confirm a final list of 20. Verify that exactly those 20 become pending, dropped suggestions remain eligible, and the original proposal and actual confirmed count are recorded. Import candidates with missing and duplicate source IDs and verify that each receives a distinct Boal ID. Verify that reordering an imported library preserves the assigned IDs. Exercise a CSV with all outputs blank and one with both missing and measured outputs, including a measured zero and a partially measured row.

Record the delivered behavior, evidence, and consequential decisions in this stage’s `output/handoff.md` at review.
