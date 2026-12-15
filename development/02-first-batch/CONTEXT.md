# Stage 02 — First batch

Planning decisions recorded.

## Outcome

A researcher can import a fixed library, request a seeded proposal of a chosen size, and confirm a manually edited list that may be smaller than the proposal.

## Inputs and import behavior

Use the [product brief](../../docs/design/product-brief.md) and the [preceding stage](../01-foundation/CONTEXT.md). When implementation begins, read that stage’s reviewed handoff.

The researcher provides a CSV with one row per candidate and columns for its inputs and outputs. Load populated output cells as existing observations and treat null output cells as unmeasured. This applies per output and includes libraries with no measurements. Attach the imported observations to the candidate from the same row.

Boal assigns each imported candidate a unique, stable ID, including candidates that arrive with an ID. Use the Boal ID in review, manual selection, confirmation, and result matching. Preserve any supplied ID as source metadata for display and traceability. Keep assigned IDs stable as candidates are sorted, filtered, or reloaded.

The researcher chooses one output column as the campaign objective and specifies whether to maximize or minimize it. A candidate with a null value in that column is eligible if its campaign status permits selection, even when it has measurements for other outputs. Keep those measurements as observations. Use only the selected output as the target for the campaign.

Ask the researcher to explicitly name the input and output columns. Show a CSV preview in the notebook so they can review the mapping and select the objective from the declared outputs. Let them leave other columns as metadata. Use the same named-column mapping in the Python API and retain it with the campaign for reproducibility.

Validate the mapping before creating the campaign. Report duplicate or missing column names, overlapping input and output roles, and an objective outside the declared outputs. Require populated objective values to be finite numbers and identify the CSV column and row when reporting invalid values. Preserve declared missing objective values as unmeasured.

Prototype the notebook controls when implementing the example. A count slider or numeric selector and a candidate selector or ID entry field are options.

## Deliverables

Deliver CSV import, validation, a seeded baseline, and draft and confirmation operations through the installed Python API. Let the researcher choose a proposal count, review the suggested IDs, then remove suggestions or manually enter eligible IDs. Show the final count before confirmation and record both the original proposal and the confirmed list. Only the confirmed IDs become pending. Give the notebook example an interactive count and selection control backed by those same operations.

## Completion evidence and handoff

Request 25 candidates, remove suggestions and manually enter at least one eligible replacement using its Boal ID, then confirm a final list of 20. Verify that exactly those 20 become pending, dropped suggestions remain eligible, and the original proposal and actual confirmed count are recorded. Import candidates with missing and duplicate source IDs and verify that each receives a distinct Boal ID. Verify that reordering an imported library preserves the assigned IDs. Exercise a CSV with all outputs blank and one with both missing and measured outputs. Verify that a measured zero in the selected objective counts as observed and a row measured only on another output remains eligible.

Record the delivered behavior, evidence, and consequential decisions in this stage’s `output/handoff.md` at review.

Exercise the same CSV mapping through the notebook and Python API. Verify that metadata stays outside the model inputs and that an invalid mapping or invalid objective value reports the problem before a campaign is created.
