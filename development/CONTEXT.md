# Development stages

Boal uses [Interpretable Context Methodology](https://arxiv.org/html/2603.16021v2#S3.SS3) for development. Proposed stages can be sketched in advance. Discuss their outcome, concrete deliverables, and completion evidence with the owner before implementation. Give each stage a numbered directory and a `CONTEXT.md` that points to its inputs and records those agreements. Keep reviewable handoffs under each stage's `output/` and link to the relevant source, tests, and CI evidence.

The [product brief](../docs/design/product-brief.md) records the initial discovery discussion. It is an input to the numbered stages. [Repository instructions](../AGENTS.md) apply across stages.

## Working with stage context

- State the overall outcome in terms of what a user or contributor should be able to do. List the specific deliverables and the evidence that shows they work. Mark examples, suggested approaches, and open decisions as such.
- Make routine, reversible implementation decisions as work proceeds. Adjust the approach when evidence warrants it, and record tradeoffs that affect later work.
- When the owner changes a previous decision, follow the new direction and revise the affected context and completion evidence in the same change. Bring unresolved choices that materially affect product scope, scientific interpretation, or public compatibility to the owner while continuing independent work.

## Stage index

| Stage | Status | Entry point |
| --- | --- | --- |
| 01 Foundation | Planning recorded | [Foundation context](01-foundation/CONTEXT.md) |
| 02 First batch | Proposed | [Stage context](02-first-batch/CONTEXT.md) |
| 03 Results and resume | Proposed | [Stage context](03-results-and-resume/CONTEXT.md) |
| 04 Model-guided selection | Proposed | [Stage context](04-model-guided-selection/CONTEXT.md) |
| 05 Retrospective comparison | Proposed | [Stage context](05-retrospective-comparison/CONTEXT.md) |
| 06 Validation and examples | Proposed | [Stage context](06-validation-and-examples/CONTEXT.md) |
| 07 Release | Proposed | [Stage context](07-release/CONTEXT.md) |

## Discussion order

Start with first-batch review and confirmation, then discuss result handling and recovery. These two stages turn the original campaign-state topic into observable user workflows. Building selection and prediction together gives the learning interface a real consumer. The retrospective runner then reuses the prospective workflow and introduces evaluation protocols when there are two policies to compare. Validation and public release each have their own review point.

During discussion, update the relevant context as decisions are made. Revisit stage boundaries when an increment becomes too large to review or two adjacent stages would produce the same evidence.
