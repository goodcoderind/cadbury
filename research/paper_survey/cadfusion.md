# Title
Text-to-CAD Generation Through Infusing Visual Feedback in Large Language Models

## Venue / Year
ICML 2025

## Links
- [PMLR paper page](https://proceedings.mlr.press/v267/wang25eg.html)
- [arXiv](https://arxiv.org/abs/2501.19054)

## One-line Summary
CADFusion alternates sequential learning and visual feedback to improve text-to-CAD generation, arguing that parametric sequences alone are insufficient supervision.

## Problem They Solve
The paper argues that CAD models are multimodal objects, so training only on sequence supervision misses visual fidelity. It aims to close the gap between parametric code and rendered appearance.

## Approach
CADFusion uses an LLM backbone with two alternating stages: sequential learning from CAD text/sequence pairs and visual feedback from rendered CAD outputs. The visual feedback stage uses a vision-language model to score or rank generated CAD instances, and the paper also studies variants with and without human annotation.

## Metrics Used
- LVM score, used as a correspondence score between text instructions and rendered CAD output.
- Invalidity Ratio (IR).
- Human evaluation average rank.
- Ablations comparing human-annotated data versus automatically generated annotations.
- The paper also reports GPT-4o-style evaluation prompts for visual correspondence scoring in its appendix material.

## Dataset Used and Size
- The accessible paper text describes CAD sequence data with human refinement and visual preference pairs, but it does not expose a single canonical dataset size in the excerpt available here.
- The ablation tables indicate that the authors train on progressively larger subsets, but the exact total corpus size is not stated in the visible snippet I pulled.

## Limitations Admitted by Authors
- Pure sequential supervision is not enough for CAD fidelity.
- Human annotation is expensive and hard to keep consistent for visual preference scoring.
- Automatically scored preference data scales better, but the paper acknowledges a tradeoff between annotation quality and cost.

## What Their Metrics Miss Relative to This New Benchmark
- LVM score and IR do not test whether constraints survive a post-generation dimensional perturbation.
- The evaluation does not systematically vary prompt ambiguity as an experimental factor.
- The paper still collapses many engineering failures into coarse validity and preference scores rather than a structured failure taxonomy.

