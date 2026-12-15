# Development stages

Boal uses [Interpretable Context Methodology](https://arxiv.org/html/2603.16021v2#S3.SS3) for development. Before creating a stage, agree with the project owner on the overall outcome, concrete deliverables, and evidence of completion. Give each stage a numbered directory and a `CONTEXT.md` that points to its inputs and records those agreements. Keep reviewable handoffs under each stage's `output/` and link to the relevant source, tests, and CI evidence.

The [product brief](../docs/design/product-brief.md) records the initial discovery discussion. It is an input to the numbered stages. [Repository instructions](../AGENTS.md) apply across stages.

## Working with stage context

- State the overall outcome in terms of what a user or contributor should be able to do. List the specific deliverables and the evidence that shows they work. Mark examples, suggested approaches, and open decisions as such.
- Make routine, reversible implementation decisions as work proceeds. Adjust the approach when evidence warrants it, and record tradeoffs that affect later work.
- When the owner changes a previous decision, follow the new direction and revise the affected context and completion evidence in the same change. Bring unresolved choices that materially affect product scope, scientific interpretation, or public compatibility to the owner while continuing independent work.

## Stage index

| Stage | Status | Entry point |
| --- | --- | --- |
| 01 Foundation | Planning recorded | [Foundation context](01-foundation/CONTEXT.md) |

The next discussion covers candidates, observations, and campaign state. Add its stage once the project owner and contributors agree on the deliverables and review boundaries.
