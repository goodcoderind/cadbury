# Existing Benchmarks Critique

This note compares the most relevant public benchmarks, arenas, and evaluator suites around text-to-CAD and adjacent 3D generation tasks. The goal is not just to list them, but to answer one question: what do they actually measure, and what do they still miss for engineering-grade parametric CAD?

## Comparison At A Glance

| Platform | Tasks / paradigm | Dataset construction | Metrics | Leaderboard / results | Parametric integrity? | Failure modes beyond valid/invalid? | Prompt ambiguity controlled? | Main gap |
|---|---|---|---|---|---|---|---|---|
| [CAD Arena](https://cadarena.dev/) | Text-to-parametric CAD, side-by-side arena voting | 20 hand-curated prompts across 4 tiers, drawn from a larger survey of 173 papers | Pairwise human votes, Elo, valid STL, syntax OK, latency, Chamfer, VLM score | Yes, beta leaderboard / public results | No | Only informal failure notes | No | Mostly a validity leaderboard, not a parametric-design benchmark |
| [CadEval](https://epoch.ai/benchmarks/cad-eval) | Text-to-CAD synthesis into CAD programs | Public benchmark entry on Epoch AI; construction details are limited on the page | Rendering success, Chamfer / Hausdorff, volume / consistency checks, success rate | Yes, leaderboard-style benchmark page | Partial, but only coarse consistency checks | No | No public evidence | Still judged mainly by render success and geometry similarity |
| [Text2CAD](https://sadilkhan.github.io/text2cad-project/) | Text-to-parametric CAD from beginner-to-expert prompts | DeepCAD annotated with Mistral + LLaVA-NeXT; about 170K models and 660K text annotations | F1 over primitives, Chamfer Distance, Invalidity Ratio, GPT-4 / human visual eval | Paper results, no public live leaderboard | No | No formal taxonomy | Partially, because it varies prompt detail levels | Stronger than most on parametric sequence fidelity, but still not edit-consistency or constraint-testing |
| [T3Bench](https://t3bench.com/) | Text-to-3D generation | Fixed prompt set with three complexity levels | Quality score from multi-view text-image scoring + regional convolution; alignment from multi-view captioning + LLM eval | Yes, leaderboard | No | No | No | Human-aligned 3D perception, but not editable CAD or engineering constraints |
| [3DGen-Bench / 3DGen-Arena](https://zyh482.github.io/3DGen-Bench/) | Text-to-3D and image-to-3D preference benchmark | 1,020 prompts, 19 models, 11,220 assets, human + expert pairwise battles | Human preference, 3DGen-Score, 3DGen-Eval | Yes, arena + leaderboard | No | No formal taxonomy | No explicit control | Mature arena machinery, but for aesthetic 3D assets rather than parametric CAD |
| [Hi3DEval / Hi3DBench](https://zyh482.github.io/Hi3DEval/) | Hierarchical 3D generation evaluation | Large-scale 3D asset dataset with multi-agent annotations | Object-level + part-level evaluation, material realism, hybrid 3D scoring | Linked leaderboard / shared evaluation ecosystem | No | Yes, but in 3D hierarchy terms, not CAD terms | No | Better hierarchy than most 3D benchmarks, but still not CAD editing or constraint reasoning |

## CAD Arena

- Tasks / paradigm: CAD Arena is the closest direct comparator to the proposed benchmark. It is an arena-style benchmark for text-to-parametric CAD, where models generate executable CAD outputs from natural-language prompts and are compared side by side in 3D. The public beta currently shows 20 prompts across 4 tiers and 5 evaluated models, with a larger rollout planned later ([CAD Arena](https://cadarena.dev/)).
- Dataset construction: the site says the prompt set is hand-curated, spans 4 difficulty tiers, and was informed by a survey of 173 papers. The current public benchmark is only 20 prompts, with 5 prompts per tier. The page does not disclose a formal prompt-generation protocol, annotation process, or adversarial disambiguation strategy.
- Metrics used: the platform blends human pairwise votes and Elo-style ranking with automated metrics. The public site names valid STL count, syntax OK, average latency, prompt pass rate, Chamfer distance, and a VLM score; it also exposes the generated code and a failure analysis view.
- Leaderboard / results: yes. The site shows a live beta leaderboard and preliminary results, but the full public benchmark is still small and hand-selected.
- Parametric integrity: no. The benchmark checks whether a prompt yields a valid, executable 3D part, but it does not perturb input dimensions and verify whether constraints, dependencies, or derived measurements remain correct after edits.
- Failure modes beyond valid/invalid: only informally. The site mentions failure analysis, but it does not publish a formal taxonomy that distinguishes syntax, geometric, dimensional, relational, semantic, and parametric failures.
- Prompt ambiguity control: no explicit control. The prompt tiers vary difficulty, but the benchmark does not systematically ask for the same object at multiple specificity levels or hold ambiguity constant while varying prompt detail.
- Remaining gaps: CAD Arena is strong as a community-facing comparison hub, but it is still mostly a validity-and-preference leaderboard. It does not measure edit stability, downstream manufacturability, constraint propagation, or how sensitive models are to prompt underspecification.

## CadEval

- Tasks / paradigm: CadEval is a text-to-CAD benchmark hosted by Epoch AI. It evaluates whether a model can produce a CAD program, described on the page as OpenSCAD-style, that renders to an object matching the prompt ([CadEval](https://epoch.ai/benchmarks/cad-eval)).
- Dataset construction: the public page is thin on construction details. It describes the task and lists the benchmark, but does not explain how prompts were selected, whether they were paraphrased, or how difficulty was stratified.
- Metrics used: the page emphasizes rendering success plus geometric fidelity via Chamfer and Hausdorff distances, along with volume and consistency checks. It also frames the benchmark in terms of success rates on executable CAD synthesis.
- Leaderboard / results: yes, in benchmark-listing form. Epoch AI exposes a model comparison interface, but the public description is not as transparent as a full benchmark paper.
- Parametric integrity: only partially. Volume and consistency checks are useful sanity checks, but they are still coarse and do not test whether a user edit preserves relational constraints or dimensional dependencies.
- Failure modes beyond valid/invalid: no formal taxonomy is described.
- Prompt ambiguity control: not disclosed.
- Remaining gaps: CadEval moves beyond binary validity, but it is still fundamentally a render-and-compare benchmark. It rewards shape similarity and execution, not engineering behavior under change.

## Text2CAD

- Tasks / paradigm: Text2CAD is a direct text-to-parametric-CAD framework that generates CAD design histories from beginner-to-expert textual instructions. The benchmarked task is closer to CAD sequence reconstruction than to free-form mesh generation ([Text2CAD project](https://sadilkhan.github.io/text2cad-project/), [NeurIPS paper page](https://proceedings.neurips.cc/paper_files/paper/2024/hash/0e5b96f97c1813bb75f6c28532c2ecc7-Abstract-Conference.html)).
- Dataset construction: the paper augments DeepCAD with a two-stage annotation pipeline using VLM and LLM prompts. The project page says the dataset has about 170K models and 660K text annotations, ranging from abstract descriptions to detailed parametric instructions. This is one of the few efforts that explicitly varies instruction granularity.
- Metrics used: the project page reports CAD-sequence evaluation with F1 scores for line, arc, circle, and extrusion, Chamfer Distance, and Invalidity Ratio. It also reports visual inspection with GPT-4 and human evaluation, plus the paper’s broader framing of visual quality, parametric precision, and geometric accuracy.
- Leaderboard / results: paper results only, not a living public leaderboard.
- Parametric integrity: not in the sense you want. Text2CAD evaluates whether the generated CAD sequence matches the target sequence and geometry, but it does not programmatically perturb a dimension and test whether relational constraints still hold after the edit.
- Failure modes beyond valid/invalid: no formal taxonomy. Invalidity Ratio is the closest failure signal, but it collapses many distinct errors together.
- Prompt ambiguity control: partially. The benchmark is unusual in that it explicitly includes beginner-to-expert prompt levels, so it does vary specificity. But it does not isolate ambiguity as a controlled experimental variable by holding the object fixed and systematically rewriting only the prompt detail.
- Remaining gaps: Text2CAD is much richer than a simple validity benchmark, but it still does not tell us whether a model understands design intent well enough to survive edits, preserve constraints, or maintain manufacturability.

## T3Bench

- Tasks / paradigm: T3Bench is the standard kind of adjacent benchmark you cite to show what mature 3D evaluation looks like outside CAD. It targets text-to-3D generation and explicitly focuses on the gap between subjective case studies and quantitative evaluation ([T3Bench](https://t3bench.com/)).
- Dataset construction: the benchmark uses diverse text prompts at three increasing complexity levels. The public page frames these as a fixed benchmark set for 3D generation.
- Metrics used: T3Bench proposes two automatic metrics on multi-view renderings. The quality metric combines multi-view text-image scores with regional convolution to detect quality and view inconsistency. The alignment metric uses multi-view captioning and LLM evaluation to measure text-3D consistency. The leaderboard averages the two.
- Leaderboard / results: yes.
- Parametric integrity: no. It is a 3D generation benchmark, not a parametric CAD benchmark, so it cannot test edit stability or constraint preservation.
- Failure modes beyond valid/invalid: no formal CAD-style taxonomy.
- Prompt ambiguity control: not really. The three complexity levels help with difficulty variation, but they are not a controlled ambiguity ladder over the same object.
- Remaining gaps: T3Bench is useful for human-aligned perceptual scoring, but it is still about rendered 3D quality and alignment, not editable engineering objects.

## 3DGen-Bench / 3DGen-Arena

- Tasks / paradigm: 3DGen-Bench is an arena-style benchmark for 3D generative models, covering text-to-3D and image-to-3D. It is especially relevant because it is the closest mature analog to a CAD arena in another geometry domain ([project page](https://zyh482.github.io/3DGen-Bench/), [repo](https://github.com/3DTopia/3DGen-Bench)).
- Dataset construction: the project page says the authors designed 1,020 prompts, split across text and image conditions, then collected 11,220 3D assets from 19 models and human preference annotations through the 3DGen-Arena voting platform. The prompt set spans 6 basic domains and 270+ categories.
- Metrics used: the benchmark uses human preference as the core signal, then trains two automatic evaluators: a CLIP-based scorer called 3DGen-Score and an MLLM-based evaluator called 3DGen-Eval.
- Leaderboard / results: yes. The project page and repo expose both the arena and the leaderboard.
- Parametric integrity: no. The benchmark is about final 3D assets and human preference, not editable CAD programs or constraint-sensitive geometry.
- Failure modes beyond valid/invalid: not in a formal engineering sense. Preference data gives more nuance than binary validity, but it still does not distinguish syntax, dimensional, relational, or semantic CAD errors.
- Prompt ambiguity control: no explicit control. The benchmark diversifies prompts, but does not appear to isolate prompt specificity as a variable.
- Remaining gaps: this is a strong example of how to build a community benchmark with a preference dataset and learned evaluator, but it is still optimized for perceptual 3D quality rather than engineering-grade parametric behavior.

## Hi3DEval / Hi3DBench

- Tasks / paradigm: Hi3DEval is an adjacent evaluation framework for 3D generation, not CAD. It matters because it moves beyond object-level scoring to hierarchical evaluation across object, part, and material dimensions ([project page](https://zyh482.github.io/Hi3DEval/), [paper summary](https://huggingface.co/papers/2508.05609)).
- Dataset construction: the paper introduces Hi3DBench, a large-scale dataset of diverse 3D assets with high-quality annotations and a multi-agent annotation pipeline.
- Metrics used: Hi3DEval uses hybrid 3D representations, video-based object and material evaluation, and pretrained 3D features for part-level perception. It explicitly expands evaluation to material realism, including albedo, saturation, and metallicness.
- Leaderboard / results: the project page links to the 3DGen-Leaderboard ecosystem, but it is not a CAD-style public benchmark for parametric editing.
- Parametric integrity: no.
- Failure modes beyond valid/invalid: yes, but only in the 3D hierarchy sense. It gives a more nuanced decomposition of quality, but not a CAD-specific syntax / dimension / relation / semantic split.
- Prompt ambiguity control: not a stated focus.
- Remaining gaps: Hi3DEval is a useful template for hierarchical evaluation, but it still treats outputs as 3D assets rather than editable parametric designs.

## What These Benchmarks Still Miss

The shared pattern is clear: most public systems measure one of three things, and usually only one at a time:

- whether the output renders or executes,
- whether the rendered shape looks close to the target,
- or whether humans prefer one output over another.

That is not enough for engineering CAD.

What is still missing is exactly what your benchmark targets:

- Parametric integrity testing: no current benchmark here programmatically edits a parameter and checks whether downstream constraints, dependent dimensions, or relational geometry remain coherent.
- Prompt ambiguity as a variable: some datasets vary prompt detail, but none of these platforms explicitly control ambiguity by holding the underlying object fixed while sweeping specificity levels.
- Failure-mode taxonomy: the field still mostly collapses many distinct errors into valid/invalid, syntax/invalidity, or preference. That hides whether the model failed in parsing, geometry construction, dimensional consistency, relational reasoning, semantic interpretation, or parameter propagation.

## Bottom Line

CAD Arena is the closest thing to what you want, but it is still closer to a validity leaderboard than an engineering benchmark. Text2CAD is the strongest text-to-parametric-CAD suite for prompt granularity and sequence-level evaluation, but it still does not test edit robustness. CadEval improves on pure validity with geometry checks, while T3Bench and 3DGen-Bench show how mature arena-style evaluation can be built for 3D perception. None of them close the loop on parametric change, ambiguity sensitivity, and fine-grained failure diagnosis together.

That is the gap your benchmark can fill.
