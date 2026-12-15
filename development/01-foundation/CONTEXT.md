# Stage 01 — Installable foundation

## Inputs

- The [product brief](../../docs/design/product-brief.md) supplies the first-release goals and user journeys.
- The [repository instructions](../../AGENTS.md) supply the Git and review conventions.

## Work and deliverables

1. Establish an importable `boal` package under `src/boal/` with metadata and tool configuration in `pyproject.toml`. Use Hatchling to build wheels and source distributions, and `uv` to set up the contributor environment. Document a standard `pip` installation path for users.
2. Use Ruff for linting and formatting and `pytest` for tests. Document the setup and check commands in the README and provide contributor guidance.
3. Configure GitHub Actions on GitHub-hosted runners to run pull-request checks, build the distributions, and install the wheel in a fresh environment. Run a small import example against the installed package.
4. Keep base dependencies small. Add notebook and plotting dependencies when the tutorial needs them. Record the supported Python range and public license in the repository once decided.

The import example is evidence that the distribution works. Candidates, observations, confirmation, and campaign recovery are the subject of the next design discussion.

## Checks

- Follow the contributor instructions from a clean checkout and run the documented Ruff and pytest checks.
- Build a wheel and source distribution and verify that the wheel installs in a fresh environment.
- Run the import example from outside the checkout using the installed wheel.
- Verify that the GitHub-hosted checks and wheel smoke run pass on the foundation pull request.

## Outputs and handoff

Keep the package, tests, CI workflow, and contributor instructions in their standard repository locations. At implementation review, write `output/handoff.md` in this stage with links to the delivered files and CI evidence, the commands and results of the checks, and the decisions or open items that matter to campaign-state work. Review the handoff in the foundation pull request.
