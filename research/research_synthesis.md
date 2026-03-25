# Research Synthesis

## Central Claim

Across direct text-to-CAD papers, public benchmark platforms, and industry systems, evaluation is still dominated by three families of signals: executability (`valid` / `invalid`), end-state geometric similarity (Chamfer, IoU, F1, retrieval/reconstruction scores), and coarse semantic judgment (human preference, GPT-4/VLM scores, Elo voting). Those signals are useful, but they do not evaluate engineering intent. In particular, they do not answer whether a CAD program survives edits, whether prompt underspecification destabilizes outputs, or what kind of failure actually occurred.

That leaves a clear benchmark gap for three contributions:

1. **Parametric Integrity Testing**: does a generated CAD model remain correct when an input dimension is changed?
2. **Prompt Ambiguity as a Variable**: how sensitive is output quality and structure to underspecified versus precise language?
3. **Failure Mode Taxonomy**: when a model fails, was the failure syntactic, geometric, dimensional, relational, semantic, or parametric?

## Contribution 1: Parametric Integrity Testing

### What gap it fills

No surveyed text-to-CAD paper or public benchmark performs a controlled post-generation edit test in which one dimension is changed and the evaluator checks whether downstream geometric relations still hold. Existing work evaluates the generated artifact as a final object, not as an editable parametric model with preserved design intent.

### Evidence from current literature and tools

- **Direct text-to-CAD papers** mostly stop at end-state metrics:
  - `Query2CAD` reports task completion on 57 prompts.
  - `Text2CAD` reports primitive F1, Chamfer Distance, Invalidity Ratio, GPT-4, and human preference.
  - `CADFusion` adds visual-feedback scoring and human rank.
  - `Text-to-CadQuery` and `CAD-Coder` use executability, Chamfer, F1, and IoU.
  - `CAD2Program` uses retrieval accuracy, reconstruction precision/recall/F1, and parameter accuracy.
- **Closest partial precedents** exist, but they are still static:
  - `CadVLM`, `SketchGraphs`, and `Vitruvion` care about sketch constraints and solver success, but they do not test whether those constraints still behave correctly after a dimension edit.
  - `CadEval` includes volume and consistency checks, but not edit propagation.
  - `Zoo`, `Whisker`, and Autodesk tools talk about editable geometry, constraints, or verification, but none publishes a reproducible edit-consistency benchmark.
- **Adjacent fields already do something structurally similar**:
  - `PDEBench` and PINN certification work test whether governing constraints remain satisfied under broad conditions, not just at one sampled output.
  - Mechanical-design and topology-optimization evaluation use downstream feasibility metrics such as compliance, stress violation, and manufacturability.

### What this contribution adds that nothing currently covers

Parametric integrity testing turns CAD evaluation from “does the output look right once?” into “does the model preserve design intent under change?” That is different from syntax validity, geometric similarity, or even static constraint satisfaction. It directly measures the one property that makes CAD different from ordinary 3D generation: editability with meaningful parameter dependence.

## Contribution 2: Prompt Ambiguity as a Variable

### What gap it fills

Current work rarely treats prompt specificity as a controlled experimental variable. Benchmarks usually average over prompts, stratify loosely by difficulty, or use pairwise preference, but they do not hold the underlying object fixed while rewriting the prompt at multiple specificity levels and measuring output drift.

### Evidence from current literature and tools

- **Direct papers almost never isolate ambiguity**:
  - `Text2CAD` is the strongest precedent because it includes abstract, beginner, intermediate, and expert prompts. But it uses those levels mainly as dataset diversity and evaluation slices, not as a controlled ambiguity study on the same object.
  - `Query2CAD` has easy/medium/hard prompts, but those are difficulty buckets, not systematic specificity ladders.
  - `Text-to-CadQuery`, `CAD-Coder`, `CADFusion`, `CadVLM`, and `CAD2Program` do not expose prompt ambiguity as an explicit benchmark axis.
- **Public benchmark platforms do not control for it either**:
  - `CAD Arena` uses hand-curated prompts across tiers, but not matched prompt variants for the same target object.
  - `T3Bench`, `3DGen-Bench`, and `Hi3DEval` use prompt sets and difficulty variation, but not a fixed-object ambiguity sweep.
- **Industry signals that this matters, but does not measure it**:
  - `Zoo` and `Whisker` implicitly acknowledge ambiguity by supporting conversational clarification or multi-step verification.
  - `Adam` reportedly learned that text alone is often insufficient.
  - None of them publishes a benchmark that measures performance degradation as prompt ambiguity increases.
- **Adjacent fields show the right evaluation instinct**:
  - `ATUE` and similar biology benchmarks explicitly stratify task specificity.
  - Challenge-style engineering benchmarks separate instance families and difficulty regimes instead of hiding them inside one aggregate score.

### What this contribution adds that nothing currently covers

Prompt ambiguity as a variable lets the benchmark answer a question the field currently cannot answer: is a model robust to underspecification, or is it merely good at highly explicit prompts? This matters for real use because CAD users do not always describe parts with expert-level detail on the first try. A matched three-level prompt design turns ambiguity from nuisance noise into a measurable robustness dimension.

## Contribution 3: Failure Mode Taxonomy

### What gap it fills

Most current evaluations compress many qualitatively different errors into a single number such as invalidity rate, task accuracy, Chamfer Distance, or human preference. That makes models hard to diagnose and makes benchmark progress hard to interpret.

### Evidence from current literature and tools

- **Direct papers use coarse aggregate metrics**:
  - `Query2CAD`: accuracy.
  - `Text2CAD`: F1, Chamfer, invalidity, preference.
  - `CADFusion`: LVM score, invalidity, ranking.
  - `Text-to-CadQuery` and `CAD-Coder`: invalid rate, F1, IoU, Chamfer.
  - `CAD2Program`: retrieval and reconstruction metrics.
  - `Text2CAD` via technical drawings: qualitative examples and feature-recognition scores.
- **Platforms are only slightly better**:
  - `CAD Arena` has a useful failure-analysis view, but the public benchmark is still fundamentally organized around validity, pass rate, Chamfer, VLM score, latency, and Elo.
  - `CadEval` exposes success and geometry checks, not a CAD-native error taxonomy.
  - `3DGen-Bench` and `T3Bench` offer richer preference/alignment machinery, but not engineering error classes.
- **Industry reporting is even coarser**:
  - Public claims center on speed, productivity, completeness, or general accuracy.
  - No surveyed company exposes a public breakdown into syntax, geometric, dimensional, relational, semantic, and parametric failures.
- **Adjacent mature benchmarks suggest the opposite design pattern**:
  - `MOSES` and `GuacaMol` split validity, novelty, uniqueness, diversity, and property-based goals.
  - Scientific-ML benchmarks separate pointwise error, residual error, boundary-condition error, rollout error, and feasibility.

### What this contribution adds that nothing currently covers

A failure taxonomy makes the benchmark diagnostic rather than merely comparative. It tells us whether a model failed to parse the request, failed to produce valid code, failed to match the intended geometry, failed to preserve dimensions, failed to satisfy relations, or failed to preserve edit behavior. That is the missing bridge from leaderboard evaluation to engineering analysis.

## Crosswalk: Direct Text-to-CAD Papers

| Item | Main metrics used | Parametric integrity tested? | Prompt ambiguity controlled? | Failure taxonomy? | Most relevant gap for this paper |
|---|---|---|---|---|---|
| `Query2CAD` | Task completion / accuracy by difficulty | No | No | No | Shows how early the field still is: even direct text-to-CAD can still be evaluated as coarse task success only. |
| `Text2VP` | No clear standardized public benchmark | No | No | No | Demonstrates that systems work is arriving before shared evaluation practice. |
| `CadVLM` | Autocompletion and autoconstraint task scores on sketch data | No | No | No | Constraint-aware generation exists, but only as a static sketch task, not post-edit integrity testing. |
| `Text2CAD` | Primitive F1, Chamfer, Invalidity Ratio, GPT-4, human preference | No | Partial | No | Closest precedent for contribution 2, but still not a controlled ambiguity benchmark and not an edit-stability benchmark. |
| `CADFusion` | LVM score, Invalidity Ratio, human rank | No | No | No | Improves semantic and visual evaluation, but still treats CAD as an end-state output. |
| `CAD2Program` | Retrieval accuracy, reconstruction precision/recall/F1, parameter accuracy | No | No | No | Captures reconstruction quality, not relational behavior under change. |
| `Text2CAD` via technical drawings | Feature-recognition rates, qualitative reconstruction examples | No | No | No | Shows manufacturing-flavored motivation, but not parametric evaluation. |
| `Text-to-CadQuery` | Invalid Rate, Chamfer, Gemini/VLM judgment, F1, IoU | No | No | No | Strong code-centric baseline, but still no test of design intent after edits. |
| `CAD-Coder` | Chamfer, Invalid Rate, geometric reward, F1, IoU | No | No | No | Even reinforcement-learning-based improvements optimize end-state geometry and executability, not edit integrity. |

## Crosswalk: Benchmark Platforms and Evaluators

| Item | Main metrics used | Parametric integrity tested? | Prompt ambiguity controlled? | Failure taxonomy? | Most relevant takeaway |
|---|---|---|---|---|---|
| `CAD Arena` | Elo, human votes, valid STL, syntax OK, latency, pass rate, Chamfer, VLM score | No | No | Partial, but informal | Closest public comparator, but still mainly a validity-plus-preference leaderboard. |
| `CadEval` | Rendering success, Chamfer, Hausdorff, volume, consistency checks | Partial only in coarse consistency sense | No public evidence | No | Demonstrates that geometry and execution can be combined, but not true edit-consistency. |
| `T3Bench` | Multi-view quality and alignment metrics | No | No | No | Good perceptual evaluation template, wrong target object for CAD. |
| `3DGen-Bench / 3DGen-Arena` | Human preference, 3DGen-Score, 3DGen-Eval | No | No | No | Useful arena machinery, but oriented to 3D assets rather than editable CAD. |
| `Hi3DEval / Hi3DBench` | Object-level, part-level, material realism evaluation | No | No | Partial, but not CAD-native | Shows hierarchical evaluation is possible, which strengthens the case for a CAD-specific failure hierarchy. |
| `DeepCAD` | Validity, command/sequence accuracy, reconstruction-style metrics | No | No | No | Foundational CAD-generation benchmark, but built before text-to-CAD-specific robustness questions were asked. |
| `SketchGraphs / Vitruvion` | Constraint/solver success and sketch-structure modeling | No | No | No | Important precursor for relational reasoning, but not a benchmark of text-conditioned edit stability. |
| `HumanEval / APPS / CodeXGLUE` | pass@k, unit tests, exact match, CodeBLEU-style code metrics | Adaptable, but not used for CAD integrity today | No | No | Strong template for executable CAD-as-code testing if unit tests become parameter-edit aware. |

## Crosswalk: Adjacent Benchmark Exemplars

| Item | Evaluation style | Why it matters here | What text-to-CAD can borrow |
|---|---|---|---|
| `PDEBench` | Standardized multi-task benchmark with field-level error and solver-style evaluation | Mature scientific ML does not rely on one metric | Build a reusable benchmark harness and report multiple axes, not one score. |
| `PINN error certification` | Worst-case residual / certified constraint satisfaction | Shows how to evaluate whether governing rules hold beyond sampled outputs | Treat CAD relations like rules that should remain satisfied after perturbation. |
| `MOSES` | Validity, novelty, uniqueness, diversity, filters, distance metrics | Strong example of diagnostic multi-metric reporting | Split CAD failures and quality measures rather than collapsing them. |
| `GuacaMol` | Distribution-learning and goal-directed tracks | Separates manifold matching from task-specific success | Separate “did it look like the reference?” from “did it preserve engineering intent?” |
| `CG:SHOP / engineering-design challenge culture` | Feasibility plus objective quality on hard instance families | Mature evaluation distinguishes solvability from solution quality | Use matched prompt families and difficulty-controlled instances. |

## Crosswalk: Industry Tools and Companies

| Item | Publicly disclosed evaluation style | Parametric integrity tested publicly? | Prompt ambiguity studied publicly? | Failure taxonomy published? | What gap remains |
|---|---|---|---|---|---|
| `Onshape AI Advisor` | Grounded-answer quality, documentation coverage, feedback loops | No | No | No | Not a design-generation benchmark. |
| `Autodesk / Fusion` | Case-study outcomes, manufacturability language, constraint tooling | No | No | No | Strong product claims, weak public evaluation protocol. |
| `Shapr3D` | Internal quality/security/reliability language, no public CAD metrics | No | No | No | Safety/privacy reporting is not benchmark reporting. |
| `Zoo` | Engineering-aware validation, geometry tools, user feedback states | No public benchmark | No | No | Closest industry acknowledgment of the exact benchmark gap. |
| `DraftAid` | Aggregate drawing completeness / accuracy / speed claims | No | No | No | Workflow KPIs, not design-intent evaluation. |
| `Whisker` | Verification-loop claims, generation time, editable B-rep marketing | No public benchmark | No | No | Suggests internal checking but not benchmark transparency. |
| `MecAgent` | Productivity and automation claims | No | No | No | Public value proposition is speed, not rigorously measured correctness. |
| `Adam` | Adoption and user-growth metrics, qualitative product insight | No | No | No | Confirms ambiguity matters, but does not measure it. |

## What Gap Does Each Contribution Fill That Nothing Currently Covers?

### 1. Parametric Integrity Testing

This fills the gap between **static correctness** and **editable correctness**. Nothing surveyed asks whether the model preserved design intent after a controlled edit. Existing metrics tell us whether the first answer is executable or geometrically similar; they do not tell us whether the answer behaves like CAD.

### 2. Prompt Ambiguity as a Variable

This fills the gap between **prompt-set evaluation** and **robustness-to-underspecification evaluation**. Text2CAD comes closest, but the field still lacks a matched-object protocol that measures how outputs change when only prompt specificity changes.

### 3. Failure Mode Taxonomy

This fills the gap between **leaderboard scoring** and **engineering diagnosis**. Current evaluations can say a model scored worse; they usually cannot say whether it failed syntactically, geometrically, dimensionally, relationally, semantically, or parametrically. Without that diagnostic layer, the field cannot tell what progress actually means.

## Motivation-Section Takeaway

The literature does not suffer from a total absence of metrics. It suffers from a lack of **CAD-native evaluation structure**. The field already has executability metrics from code generation, geometry metrics from 3D reconstruction, preference metrics from arenas, and feasibility ideas from engineering and scientific ML. What it does not have is a benchmark that combines them around the distinctive property of parametric CAD: editable, relational, engineering-meaningful models.

That is why these three contributions fit together:

- **Parametric Integrity Testing** checks whether the generated artifact behaves like CAD after change.
- **Prompt Ambiguity as a Variable** checks whether the model is robust to realistic levels of underspecification.
- **Failure Mode Taxonomy** makes the results interpretable enough to guide research progress.

Taken together, they do not just add more metrics. They define the missing evaluation framework.
