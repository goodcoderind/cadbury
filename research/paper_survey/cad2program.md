# Title
From 2D CAD Drawings to 3D Parametric Models: A Vision-Language Approach

## Venue / Year
CVPR 2025, arXiv preprint 2024

## Links
- [arXiv](https://arxiv.org/abs/2412.11892)

## One-line Summary
CAD2Program reconstructs 3D parametric models from 2D CAD drawings by treating the input as an image and predicting a general-purpose text program for reconstruction.

## Problem They Solve
The paper addresses reconstruction of parametric CAD from 2D engineering drawings without relying on brittle, task-specific vector-graphics pipelines.

## Approach
The method encodes the 2D drawing with a standard ViT and then autoregressively predicts a text description of the 3D parametric model. It uses a general-purpose language representation, with Python as the main proxy language and YAML as an ablation.

## Metrics Used
- Model retrieval accuracy for identifying the correct model ID.
- 3D reconstruction precision, recall, and F1.
- Parameter estimation accuracy for model-specific parameters.
- Ablations on annotation layers, output representation, proxy language, and VLM backbone.

## Dataset Used and Size
- A large-scale cabinet-model dataset.
- The accessible paper excerpt does not expose a single public count for the dataset size, so I am not inventing one here.

## Limitations Admitted by Authors
- The paper notes coordinate ambiguity and reconstruction pose errors as failure cases.
- It also notes that some predicted 3D positions are still inaccurate enough to create gaps between parts.
- The authors point out that domain-specific sequence templates cannot represent model-specific parameters as flexibly as their text-based output.

## What Their Metrics Miss Relative to This New Benchmark
- Retrieval accuracy and reconstruction F1 do not probe whether relations remain valid after a dimension change.
- Because the task is image-driven, it does not use prompt ambiguity as a controlled variable in the way a text benchmark would.
- The evaluation is still mostly end-state reconstruction based, so it does not classify failures into a detailed engineering taxonomy.

