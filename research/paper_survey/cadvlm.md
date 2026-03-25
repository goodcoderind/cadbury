# Title
CadVLM: Bridging Language and Vision in the Generation of Parametric CAD Sketches

## Venue / Year
arXiv preprint, 2024

## Links
- [arXiv](https://arxiv.org/abs/2409.17457)

## One-line Summary
CadVLM uses a vision-language approach to generate parametric CAD sketches and reports strong results on SketchGraphs-style sketch generation tasks.

## Problem They Solve
The paper targets parametric CAD sketch generation, where a model must produce primitives and constraints that satisfy engineering sketch structure rather than just generate pixels or point clouds.

## Approach
CadVLM combines language and vision for CAD sketch generation on the SketchGraphs ecosystem. The source text emphasizes CAD autocompletion and autoconstraint as the core tasks, and the method is positioned against prior transformer and message-passing baselines.

## Metrics Used
- Task-level performance on CAD autocompletion.
- Task-level performance on autoconstraint.
- The accessible paper text does not expose every per-metric table entry in the excerpt, so the exact internal scoring breakdown is not fully recoverable here.
- Dataset-level comparisons are reported on SketchGraphs, which the paper describes as containing 15 million parametric CAD sketches.

## Dataset Used and Size
- SketchGraphs, reported as 15 million parametric CAD sketches.
- The paper also references a large Onshape-derived sketch dataset with more than 4.7 million parametric sketches.

## Limitations Admitted by Authors
- The broader CAD sketch literature still lacks consistent quantitative comparison, which the paper itself notes.
- Prior methods often model constraint graphs without directly outputting primitive coordinates, which limits downstream utility.

## What Their Metrics Miss Relative to This New Benchmark
- Autocompletion and autoconstraint do not directly test whether a generated sketch remains valid after dimension edits, which is the core of parametric integrity testing.
- The benchmark does not vary prompt ambiguity, because the task is not organized around controlled natural-language specificity.
- The evaluation is task-based rather than failure-taxonomy-based, so syntax, geometric, dimensional, relational, semantic, and parametric error types are not separated.

