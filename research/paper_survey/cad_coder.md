# Title
CAD-Coder: Automated Text-to-CAD Generation

## Venue / Year
arXiv preprint, 2025

## Links
- [arXiv](https://arxiv.org/abs/2505.19713)
- [Hugging Face dataset card](https://huggingface.co/datasets/gudo7208/CAD-Coder)

## One-line Summary
CAD-Coder samples multiple CadQuery candidates and uses chain-of-thought plus geometric reward optimization to improve executable text-to-CAD generation.

## Problem They Solve
The paper targets automated generation of CAD code from text while improving both geometric fidelity and code-format reliability.

## Approach
The method samples multiple CadQuery scripts per prompt, executes them, compares the resulting mesh to ground truth, and trains with GRPO-style reinforcement learning. The accessible summary describes a geometric reward built from Chamfer Distance and a format reward that checks for chain-of-thought and code-block structure.

## Metrics Used
- Chamfer Distance for geometric comparison.
- Geometric reward derived from CD thresholds and scaling.
- Format reward for the presence of the expected reasoning/code structure.
- Invalid Rate for executable code quality.
- F1 and IoU are also reported in the accessible summary material for shape fidelity.

## Dataset Used and Size
- The Hugging Face dataset card lists the corpus in the `100K - 1M` size band.
- The card also indicates train, validation, and test JSON splits plus CoT-oriented subsets.
- The exact paper-level sample count is not exposed in the snippet I could access, so I am preserving the dataset-size range rather than inventing a precise number.

## Limitations Admitted by Authors
- The accessible summary says the 7B model can still underperform smaller models when data is limited.
- A model can be fully executable and still not match geometric accuracy, so code validity alone is insufficient.
- The paper shows that model capacity and data scale trade off against each other.

## What Their Metrics Miss Relative to This New Benchmark
- Chamfer/IoU/invalidity still do not test parametric integrity under deliberate dimension perturbations.
- The paper does not evaluate prompt ambiguity as an independent variable.
- The evaluation does not split errors into the six-way failure taxonomy your benchmark proposes.

