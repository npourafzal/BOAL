# Development stages

Boal uses [Interpretable Context Methodology](https://arxiv.org/html/2603.16021v2#S3.SS3) for development. Proposed stages can be sketched in advance. Discuss their outcome, concrete deliverables, and completion evidence with the owner before implementation.

The [product brief](../docs/design/product-brief.md) records the initial discovery discussion. It is an input to the numbered stages. [Repository instructions](../AGENTS.md) apply across stages.

## Five context layers

The numbered directories are BOAL's development stages. The paper's five layers describe where an agent gets its context when working on any one stage. [ICM architecture](https://arxiv.org/html/2603.16021v2#S3.SS2)

| Layer | Role | BOAL location |
| --- | --- | --- |
| 0 | Repository instructions | Root `AGENTS.md` |
| 1 | Route work to the relevant stage | `development/CONTEXT.md` |
| 2 | Define the stage's inputs, work, and outputs | The numbered stage's `CONTEXT.md` |
| 3 | Supply stable guidance and reference material | Linked shared files and stage-local `references/` as needed |
| 4 | Supply working artifacts for the current task | Linked inputs such as a preceding stage's reviewed `output/handoff.md` |

Start with layers 0–2 to locate and understand the stage. Use its input links to read the references and working artifacts relevant to the current task. Write reviewable outputs to the current stage's `output/` and use the reviewed versions when later work consumes them.

## Stage folder layout

- Give each stage a numbered directory with a `CONTEXT.md` that names its inputs, the work to do, and the outputs to review. Add links there as the stage acquires reference material or produces outputs.
- Add `references/` when a stage needs its own durable reference material, such as a design note, template, or specification. For material used across stages, link to its existing location. Add a shared `development/_config/` folder if the development workflow needs shared configuration of its own.
- Create `output/` when there is work to review or pass on. Put the handoff at `output/handoff.md`, link to the relevant source, tests, and CI evidence, and have the consuming stage point to that handoff in its inputs.

## Working with stage context

- State the overall outcome in terms of what a user or contributor should be able to do. List the specific deliverables and the evidence that shows they work. Mark examples, suggested approaches, and open decisions as such.
- Make routine, reversible implementation decisions as work proceeds. Adjust the approach when evidence warrants it, and record tradeoffs that affect later work.
- When the owner changes a previous decision, follow the new direction and revise the affected context and completion evidence in the same change. Bring unresolved choices that materially affect product scope, scientific interpretation, or public compatibility to the owner while continuing independent work.

## Stage index

| Stage | Status | Entry point |
| --- | --- | --- |
| 01 Foundation | Planning recorded | [Foundation context](01-foundation/CONTEXT.md) |
| 02 First batch | Planning recorded | [Stage context](02-first-batch/CONTEXT.md) |
| 03 Results and resume | Proposed | [Stage context](03-results-and-resume/CONTEXT.md) |
| 04 Model-guided selection | Proposed | [Stage context](04-model-guided-selection/CONTEXT.md) |
| 05 Retrospective comparison | Proposed | [Stage context](05-retrospective-comparison/CONTEXT.md) |
| 06 Validation and examples | Proposed | [Stage context](06-validation-and-examples/CONTEXT.md) |
| 07 Release | Proposed | [Stage context](07-release/CONTEXT.md) |

## Discussion order

Start with first-batch review and confirmation, then discuss result handling and recovery. These two stages turn the original campaign-state topic into observable user workflows. Building selection and prediction together gives the learning interface a real consumer. The retrospective runner then reuses the prospective workflow and introduces evaluation protocols when there are two policies to compare. Validation and public release each have their own review point.

During discussion, update the relevant context as decisions are made. Revisit stage boundaries when an increment becomes too large to review or two adjacent stages would produce the same evidence.
