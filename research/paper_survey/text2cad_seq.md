# Title
Text2CAD: Generating Sequential CAD Models from Beginner-to-Expert Level Text Prompts

## Venue / Year
NeurIPS 2024 Spotlight

## Links
- [Project page](https://sadilkhan.github.io/text2cad-project/)
- [arXiv](https://arxiv.org/abs/2409.17106)
- [Dataset](https://huggingface.co/datasets/SadilKhan/Text2CAD)

## One-line Summary
This paper introduces a multi-level text-to-parametric-CAD benchmark and model that can generate sequential CAD construction history from prompts ranging from abstract to expert detail.

## Problem They Solve
The paper addresses the lack of a structured text-to-CAD dataset and model that can handle prompt specificity at multiple levels of detail, from coarse shape descriptions to explicit parametric instructions.

## Approach
The authors build a data-annotation pipeline using LLaVA-NeXT and Mistral to annotate DeepCAD with abstract, beginner, intermediate, and expert prompts. They then train an end-to-end autoregressive transformer that maps text prompts to CAD sequences.

## Metrics Used
- F1 score for line primitives.
- F1 score for arc primitives.
- F1 score for circle primitives.
- F1 score for extrusion elements.
- Chamfer Distance for geometric alignment.
- Invalidity Ratio for reconstruction validity.
- GPT-4-based visual preference evaluation.
- Human preference evaluation.
- The project page explicitly reports win-rate breakdowns by prompt complexity for both GPT-4 and human judgment.

## Dataset Used and Size
- DeepCAD-derived CAD corpus.
- The paper and project materials describe roughly 170k CAD models and about 660k text annotations across multiple prompt levels.
- The released Hugging Face dataset page lists the dataset as under 1K visible files in the browser, but the underlying training corpus is much larger, with the paper materials describing the full multi-view annotation release.

## Limitations Admitted by Authors
- The annotation pipeline depends on LLM and VLM outputs, so prompt labels are only as good as those generators and the cleanup process.
- The authors note hallucination issues when raw JSON is passed directly to the LLM and therefore compress the metadata.
- The evaluation still relies heavily on reconstruction-level and preference-based metrics rather than engineering-specific constraint tests.

## What Their Metrics Miss Relative to This New Benchmark
- Chamfer Distance and Invalidity Ratio do not tell us whether a model survives dimensional edits while preserving relations, which parametric integrity testing would expose.
- Prompt evaluation is grouped by broad complexity levels, but not used as a controlled variable to isolate ambiguity effects.
- The metrics do not decompose failures into syntax, geometric, dimensional, relational, semantic, and parametric classes, so they remain too coarse for engineering diagnosis.
