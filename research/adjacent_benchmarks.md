# Adjacent Benchmarks

Evaluation in mature neighboring fields is much stricter than a simple `valid / invalid` check. The common pattern is layered scoring: reference or simulator-based error, constraint satisfaction, robustness under perturbation, and task-specific quality metrics. That combination is exactly what text-to-CAD is missing today.

## Structural And Mechanical Engineering

- [The Cost-Accuracy Trade-Off In Operator Learning With Neural Networks](https://arxiv.org/abs/2203.13181) compares surrogate models for continuum-mechanics PDEs by asking how much error reduction costs in compute and data. The paper emphasizes training vs. test error, median vs. worst-case test error, and overfitting behavior, and it notes that discontinuous problems such as structural mechanics are harder than smooth PDEs.
- [Multi-fidelity surrogate modeling for temperature field prediction using deep convolution neural network](https://www.sciencedirect.com/science/article/pii/S0952197623005389) evaluates temperature-field surrogates on two layout settings, one easier and one harder, and focuses on prediction accuracy plus how much high-fidelity data can be removed without losing performance. The key benchmark idea is that fidelity and data cost are part of the evaluation, not an afterthought.

Transferable lesson: engineering models are judged by whether they remain accurate when the underlying physical configuration becomes harder or less smooth, not just by whether one output looks plausible.

## Physics-Informed Neural Networks

- [PDEBench](https://github.com/pdebench/PDEBench) and its paper, [PDEBench: An Extensive Benchmark for Scientific Machine Learning](https://arxiv.org/abs/2210.07182), standardize a wide suite of forward and inverse PDE tasks with larger datasets, more PDE families, and a benchmark codebase for repeated evaluation. The benchmark is explicitly meant to compare models against numerical solvers and uses a metrics script for field-level evaluation.
- [Efficient Error Certification for Physics-Informed Neural Networks](https://proceedings.mlr.press/v235/eiras24a.html) makes the strongest evaluation point in this area: pointwise tests are not enough, because a PINN can fail badly elsewhere in the domain. The paper certifies worst-case residual error over the continuous domain with `∂-CROWN`, and evaluates on Burgers, Schrödinger, Allen-Cahn, and Diffusion-Sorption equations.

Transferable lesson: if a method is supposed to respect a constraint everywhere, evaluation should check the whole domain or a certified bound, not a small sampled subset.

## Generative Engineering Design

- [VLSI Mask Optimization: From Shallow To Deep Learning](https://arxiv.org/abs/1912.07254) is a useful example of manufacturability-aware evaluation. The core question is not only whether a model predicts something, but whether it helps choose or synthesize a mask that survives lithography and printability constraints while reducing expensive simulation.
- [Hosting of the CG:SHOP Challenges](https://www.cgt-journal.org/index.php/cgt/article/download/82/64) describes a mature geometric-optimization benchmark culture: scoring is relative to the best solution, feasibility is explicit, and solutions are judged on objective quality rather than subjective appearance. The challenge format also separates instance difficulty from solver quality.

Transferable lesson: design benchmarks should score both feasibility and optimality, and they should expose hard instance families rather than collapsing everything into a single average score.

## Molecule And Protein Generation

- [Molecular Sets (MOSES): A Benchmarking Platform for Molecular Generation Models](https://pmc.ncbi.nlm.nih.gov/articles/PMC7775580/) is one of the clearest examples of multi-metric generative evaluation. It uses validity, uniqueness@K, novelty, filters, internal diversity, fragment similarity, scaffold similarity, nearest-neighbor similarity, and Fréchet ChemNet Distance. It also introduces a scaffold split and recommends generating 30,000 samples, then averaging over multiple random seeds.
- [GuacaMol: Benchmarking Models for de Novo Molecular Design](https://pubs.acs.org/doi/10.1021/acs.jcim.8b00839) separates distribution-learning from goal-directed design and evaluates with validity, uniqueness, novelty, KL divergence, and FCD on a standardized ChEMBL subset. This is a good model for splitting “match the data manifold” from “optimize a property.”
- [AnTibody Understanding Evaluation (ATUE)](https://arxiv.org/abs/2301.12112) is not a generation benchmark, but it is very good benchmark design. It defines four real-world tasks across different specificity levels and uses a biologically grounded dataset of 88,094 B-cell sequences for one of them. The important lesson is that task specificity can and should be stratified instead of hidden inside a single aggregate score.

Transferable lesson: mature biology benchmarks separate validity, diversity, novelty, distribution match, and task specificity, instead of asking one number to cover everything.

## What Text-To-CAD Can Steal From Adjacent Fields

- Parametric integrity testing should look more like PINN certification and engineering surrogate validation: change one input dimension, then check whether constraints still hold everywhere they should, not just whether the output is syntactically valid.
- Prompt ambiguity should be treated like a benchmark variable, as in ATUE’s specificity tiers and challenge-style instance families. The same CAD object should be evaluated under coarse, medium, and precise descriptions so we can measure sensitivity to underspecification.
- Failure reporting should follow MOSES, GuacaMol, and PDEBench: separate failure modes into interpretable buckets instead of a single pass/fail label. For text-to-CAD, that means syntax, geometric, dimensional, relational, semantic, and parametric failures should all be tracked independently.
- Engineering-style benchmarks should score feasibility and quality separately. For text-to-CAD, that means a design can be geometrically plausible but still fail manufacturability, constraint propagation, or edit consistency.
- Hidden test sets, scaffold-like splits, and multiple random seeds matter. They reduce the chance that a model is just gaming one prompt family or one geometry family.

The main takeaway is simple: adjacent fields already treat evaluation as a structured diagnostic. Text-to-CAD needs the same diagnostic stack, not just a validity checker.
