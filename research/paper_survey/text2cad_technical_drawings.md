# Title
Text2CAD: Text to 3D CAD Generation via Technical Drawings

## Venue / Year
arXiv preprint, 2024

## Links
- [arXiv](https://arxiv.org/abs/2411.06206)

## One-line Summary
A diffusion-based pipeline that converts text into technical drawings and then reconstructs 3D CAD models from those drawings.

## Problem They Solve
The paper tries to bridge user text requests and manufacturable CAD by generating engineering-style drawings that preserve orthographic consistency better than a single rendered image.

## Approach
The system first fine-tunes Stable Diffusion to generate an isometric view from text. It then uses a second diffusion stage, inspired by Zero-1-to-3, to produce orthographic views from the isometric image. Finally, it uses Photo2CAD to recover a 3D model from the technical drawings.

## Metrics Used
- The visible paper text emphasizes qualitative visual comparisons and downstream reconstruction examples.
- It also reports feature-presence / feature-recognition rates for generated technical drawings in a small table, showing that the proposed model outperforms the baseline on several part features.
- No standardized CAD benchmark metric such as CAD-sequence F1, constraint satisfaction, or parametric integrity is exposed in the accessible excerpt.

## Dataset Used and Size
- The paper says it creates a dataset of technical drawings, orthographic views, and text descriptions from STEP files and FreeCAD rendering.
- The accessible excerpt does not state a single total dataset count.

## Limitations Admitted by Authors
- Off-the-shelf diffusion models struggle with physical consistency across multiple views.
- Stable Diffusion does not preserve the precise edges and surfaces needed for orthographic technical drawings without fine-tuning.
- The final reconstruction stage depends on Photo2CAD, which is a non-learnable tool and can therefore bottleneck end-to-end performance.

## What Their Metrics Miss Relative to This New Benchmark
- Feature-recognition rates and visual examples do not measure whether parametric relations survive dimensional edits.
- The paper does not vary prompt ambiguity as a controlled benchmark axis.
- The evaluation does not break errors into syntax, geometric, dimensional, relational, semantic, and parametric categories.

