# Boal product brief

Boal is a Python package for deciding which candidates to evaluate next from a finite screening library. Its first users are researchers who can work in Python and need to run, inspect, and resume campaigns involving expensive measurements or simulations. BOLA inspired the project. Boal's campaign model applies across domains.

## First-release boundary

- A campaign starts with a fixed pool of candidates, stable candidate identifiers, and one scalar objective with an explicit maximize or minimize direction.
- Researchers can start with a library alone or load prior measurements. A campaign with zero observations can propose an initial batch using seeded sampling. A model-based policy can use observations as they accumulate.
- The package exposes a Python API. A runnable notebook guides users through reviewing candidates, confirming a batch, submitting results, plotting progress, and resuming saved work.
- A seeded random baseline and a model-based policy support retrospective comparison. The first release should document how a user can substitute a predictor or a selection policy.

Multi-objective optimization, changing pool membership, variable evaluation costs, deliberate replicate measurements, automated tuning, distributed execution, and external experiment integrations are deferred. Synthetic proof of concept and an AGILE-based user journey are planned. Exact datasets and benchmark protocols will be decided in later discussions.

## Retrospective study

The researcher compares two policies from the same initial observations and under the same evaluation budget. Each policy receives only the candidate inputs and observations available at the time of its decision. A separate result source reveals outcomes after selection. The campaign history shows what each policy selected, which information it had, and the budget it used.

## Prospective campaign

1. Import a screening library as a CSV with one row per candidate. Select the input and output columns and choose one output to optimize. Populated output cells supply prior observations and null output cells represent unmeasured values. A missing value in the selected output makes a candidate eligible when its campaign status permits selection. Boal assigns each candidate a stable ID for the campaign and keeps any supplied ID as source metadata.
2. Choose how many candidates to propose. Review a readable table with candidate identifiers, relevant attributes, and any available selection information. Use the notebook controls to remove suggestions or manually enter eligible candidate IDs, and confirm a smaller list if fewer evaluations are possible.
3. Revise settings and regenerate the proposal or edit the candidate list directly. Confirm the final list. Only confirmed candidates become pending and ineligible for reselection. Keep both the original proposal and the confirmed list in the campaign history.
4. Evaluate the selected candidates externally. Submit results as they arrive, including partial or out-of-order results and failed attempts. A repeated submission leaves observations and budget intact. A failed attempt records what happened without supplying an objective value.
5. Review progress and continue. Show the best measured objective over completed evaluations and counts of available, pending, completed, and failed candidates. Save and resume both an unfinished review and a confirmed batch awaiting results.

The initial design assumes one open batch at a time. A new batch can be requested once each evaluation in the open batch has a result or another recorded disposition. The campaign-state discussion will settle when an attempt consumes budget and when a failed or cancelled candidate becomes eligible again.

## Completion evidence

- A documented retrospective example compares two policies under shared starting conditions and budget. A check demonstrates that the decision workflow cannot see unrevealed outcomes.
- From a fresh install, a user follows the notebook to revise and confirm a batch, submit partial results, save, and resume with the correct pending candidates and progress history.
- The public GitHub release has verified installation instructions, runnable examples, extension guidance, and documented reproducibility limits.
