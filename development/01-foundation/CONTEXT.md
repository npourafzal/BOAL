# Stage 01 — Installable foundation

## Inputs

- The [product brief](../../docs/design/product-brief.md) supplies the first-release goals and user journeys.
- The [repository instructions](../../AGENTS.md) supply the Git and review conventions.

## Outcome

A contributor can start from a clean checkout, set up the development environment, and reproduce the repository checks. A user can install the built package in a fresh environment and run a small example.

## Specific deliverables

1. An importable `boal` package under `src/boal/`, project metadata in `pyproject.toml`, and buildable wheel and source distributions.
2. README and contributor instructions covering development setup, quality checks, and installation with `pip`.
3. A GitHub Actions workflow on GitHub-hosted runners that runs pull-request checks, builds the distributions, and exercises a small example against the installed wheel.
4. A record of the supported Python range and public license once those decisions are made.

## Current implementation direction

Use the agreed foundation tools as the starting point. Hatchling builds the distributions, `uv` manages the contributor environment, Ruff handles linting and formatting, and `pytest` runs tests. Keep base dependencies small and add notebook and plotting dependencies as the tutorial needs them. Choose implementation details as work proceeds and apply the [stage revision guidance](../CONTEXT.md#working-with-stage-context) when direction changes.

The import example is evidence that the distribution works. Candidates, observations, confirmation, and campaign recovery are the subject of the next design discussion.

## Completion evidence

- Follow the contributor instructions from a clean checkout and run the documented Ruff and pytest checks.
- Build a wheel and source distribution and verify that the wheel installs in a fresh environment.
- Run the import example from outside the checkout using the installed wheel.
- Verify that the GitHub-hosted checks and wheel smoke run pass on the foundation pull request.

## Outputs and handoff

Keep the package, tests, CI workflow, and contributor instructions in their standard repository locations. At implementation review, write `output/handoff.md` in this stage with links to the delivered files and CI evidence, the commands and results of the checks, and the decisions or open items that matter to campaign-state work. Review the handoff in the foundation pull request.
