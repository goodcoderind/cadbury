# Title
Text-to-CadQuery: A New Paradigm for CAD Generation with Scalable Large Model Capabilities

## Venue / Year
arXiv preprint, 2025

## Links
- [arXiv](https://arxiv.org/abs/2505.06507)

## One-line Summary
This paper directly generates executable CadQuery code from natural language and shows that larger pretrained language models can scale symbolic CAD generation.

## Problem They Solve
The paper replaces custom CAD command sequences with direct Python/CadQuery generation so that the model can exploit pretrained code reasoning and spatial reasoning abilities.

## Approach
The system fine-tunes language models to emit executable CadQuery code. It evaluates scaling from small models to larger ones and compares their behavior against prior text-to-CAD sequence approaches.

## Metrics Used
- CAD generation accuracy, which is the paper's main comparison metric against Text2CAD-style baselines.
- Point-based F1 score between predicted and ground-truth meshes.
- Volumetric IoU between voxelized predicted and ground-truth shapes.
- Invalid Rate, reporting whether the generated code executes successfully.
- The paper also reports scaling trends across model sizes and compares the same metrics across backbones.

## Dataset Used and Size
- The accessible excerpt does not state a single canonical dataset size.
- The paper focuses on a fine-tuning corpus of text-to-CadQuery pairs, with additional evidence that 10k subsets were used in some ablations and that scale matters for training quality.

## Limitations Admitted by Authors
- Larger models can still underperform if the training data is insufficient.
- Better execution validity does not automatically imply better geometric accuracy.
- The paper explicitly notes a tradeoff between model capacity and data availability.

## What Their Metrics Miss Relative to This New Benchmark
- Even with F1, IoU, and Invalid Rate, the evaluation is still end-state based and does not test whether CAD constraints survive dimension changes.
- Prompt ambiguity is not treated as a benchmark variable.
- The paper does not separate syntax, geometric, dimensional, relational, semantic, and parametric failures into a structured taxonomy.

