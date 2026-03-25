# Title
Query2CAD: Generating CAD models using natural language queries

## Venue / Year
arXiv preprint, 2024

## Links
- [arXiv](https://arxiv.org/abs/2406.00144)
- [DBLP record](https://dblp.org/rec/journals/corr/abs-2406-00144.html)

## One-line Summary
An early prototype that turns natural-language CAD requests into automated FreeCAD macro execution and reports simple task-completion accuracy across difficulty levels.

## Problem They Solve
The paper tackles the lack of a natural-language interface for creating CAD objects directly in FreeCAD, especially for users who want a textual request translated into an executable CAD workflow without manually authoring macros.

## Approach
The system uses GPT-4 Turbo as the language model for generation and refinement, then automates FreeCAD through PyAutoGUI to open, execute, screenshot, and close macros. The authors create a small experimental query set grouped into easy, medium, and hard prompts.

## Metrics Used
- Task completion / accuracy by difficulty bucket.
- Reported accuracies: 95.23% on easy prompts, 70% on medium prompts, and 41% on hard prompts.
- No formal geometric similarity metric, constraint metric, or parametric-consistency metric is described in the accessible evaluation section.

## Dataset Used and Size
- A manually curated experimental set of 57 queries.
- Breakdown: 21 easy, 20 medium, 16 hard.
- The authors explicitly state that there was no pre-existing dataset for the task.

## Limitations Admitted by Authors
- The dataset is ad hoc and small.
- The workflow relies on LLM prompting and FreeCAD automation rather than a standardized benchmark.
- The evaluation is coarse and mostly accuracy-based, with no deeper geometric or engineering validation.

## What Their Metrics Miss Relative to This New Benchmark
- No parametric integrity test: the paper does not perturb dimensions and verify whether relational constraints remain valid.
- No prompt ambiguity variable: the same object is not evaluated at controlled levels of linguistic specificity.
- No failure taxonomy: results are collapsed into coarse correctness rather than separated into syntax, geometric, dimensional, relational, semantic, and parametric failures.

