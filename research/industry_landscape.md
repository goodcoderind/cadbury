# Industry Landscape for AI-Assisted CAD and Computational Design

Method note: I relied on official product pages, docs, blogs, and a small number of clearly labeled interviews/news posts when no official page existed. I separate what is publicly disclosed from what is inference. "Benchmark" here means a reproducible evaluation framework, not just a marketing claim.

## Seso Disambiguation

I could not find a credible CAD or computational-design company named Seso. The search results pointed to Seso, the agriculture HR platform, and to unrelated SESO optics/manufacturing firms, so I exclude Seso from the CAD landscape below rather than guess.

## Onshape

**What they build.** Onshape is cloud-native CAD and PDM with parts, assemblies, drawings, sheet metal, frames, configurations, and surfacing. Its AI product is [Onshape AI Advisor](https://www.onshape.com/en/features/ai-advisor), which answers questions inside the CAD workflow. Onshape also emphasizes that its platform is browser-based and built around centralized design data rather than files ([Why Onshape](https://www.onshape.com/en/why-onshape)).

**Target users / workflows.** The product is aimed at professional CAD users and teams that need design, collaboration, and release management in one system. AI Advisor is positioned as in-workspace help for design questions, troubleshooting, and best practices.

**Publicly disclosed evaluation / metrics.** Onshape does not publish a benchmark for AI Advisor. The closest public "evaluation" language is that answers are grounded in Onshape documentation and training materials, that users should cross-check critical decisions, and that answer quality should improve with user feedback and newly ingested documentation ([help page](https://cad.onshape.com/help/Content/Home/ai_advisor.htm); [feature page](https://www.onshape.com/en/features/ai-advisor)). In other words, they disclose source grounding and feedback loops, not measured CAD-task performance.

**What they disclose about failure / reliability.** AI Advisor is explicitly not a design generator. Onshape says it does not generate designs, predict errors in real time, or make complex engineering decisions. That is useful honesty, but it also means the product is not trying to solve the hardest CAD-evaluation problem.

**What this misses relative to your benchmark.** Onshape’s public framing cannot detect whether a generated model preserves parametric relations after edits, whether the prompt was ambiguous, or which failure mode occurred. It also gives no engineering-relevant decomposition beyond "helpful" versus "not helpful."

## Autodesk and Fusion

**What they build.** Autodesk positions [Autodesk AI](https://www.autodesk.com/solutions/autodesk-ai) as an umbrella for AI across Design and Make, and [Fusion AI Automation](https://www.autodesk.com/products/fusion-360/ai-automation) as the product surface for CAD/CAM/CAE workflows. Public Fusion AI features include Autodesk Assistant, automated drawings, [AutoConstrain](https://www.autodesk.com/products/fusion-360/blog/autoconstrain-for-fusion-is-here/), generative design, and CAM automation.

**Target users / workflows.** Autodesk targets architects, engineers, designers, and manufacturing teams. Fusion is the strongest of the incumbents for design-to-manufacture continuity: sketching, drawing generation, design exploration, simulation, and CAM live in one platform.

**Publicly disclosed evaluation / metrics.** Autodesk does not publish a formal public benchmark for its CAD AI. What it does disclose is task-level outcome language and case-study metrics. The public pages say generative design creates multiple editable solutions that meet geometric, performance, and manufacturing requirements ([Fusion generative design overview](https://help.autodesk.com/view/fusion360/ENU/?contextId=GD-F360-GENERATIVE-DESIGN)); AutoConstrain helps get sketches "fully constrained" ([blog](https://www.autodesk.com/products/fusion-360/blog/autoconstrain-for-fusion-is-here/)); and Drawing Automation automatically creates views, dimensions, annotations, and sheet layouts ([blog](https://www.autodesk.com/products/fusion-360/blog/drawing-automation-autodesk-fusion/)). On the marketing side, Autodesk cites customer outcomes such as 30% weight reduction, 10x stress reduction, 20% weight reduction, 2x strength increase, and 50% durability increase in case studies on the Fusion AI page.

**What they disclose about reliability / governance.** Autodesk says it has ISO 42001 certification for its AI platform and that it uses trusted AI practices and continuous monitoring ([Autodesk AI](https://www.autodesk.com/solutions/autodesk-ai)). That is governance, not task evaluation.

**What this misses relative to your benchmark.** Autodesk’s public metrics are outcome snapshots, not standardized evaluations. They do not test parametric integrity under edits, control prompt ambiguity, or classify CAD failures beyond whether a workflow produced a manufacturable/editable result.

## Shapr3D

**What they build.** Shapr3D is a professional CAD platform with a history-based modeler and cross-device workflow. Its current AI surface is mostly [Generative Render](https://support.shapr3d.com/hc/en-us/articles/22702015069468-Generate-AI-renders-in-Visualization) and a website [AI Chatbot](https://support.shapr3d.com/hc/en-us/articles/20520096011164-Shapr3D-AI-User-Guide-and-Data-Use-Overview), not text-to-CAD geometry generation.

**Target users / workflows.** The company targets mobile and desktop CAD users who want fast modeling, visualization, collaboration, and review. The AI features are mainly for rendering and help/documentation, not for generating editable geometry.

**Publicly disclosed evaluation / metrics.** Shapr3D says each AI integration is evaluated for quality, security, and reliability before release, and that it may use internal de-identified or aggregated data to improve accuracy and performance ([Our AI Approach](https://www.shapr3d.com/ai-approach)). For Generative Render, the docs say outputs are returned within seconds, that data is deleted after processing, and that anonymized prompts/outputs may be logged for system monitoring and improvement ([Help Center](https://support.shapr3d.com/hc/en-us/articles/23361220232092-Generative-Render-In-App-User-Guide-and-Data-Use-Overview)). No public benchmark is disclosed.

**What this misses relative to your benchmark.** Shapr3D’s public evaluation language is safety/privacy heavy. It does not expose CAD-task metrics, parametric robustness tests, or failure taxonomies. Because its AI is mostly render/help oriented, it also sidesteps the harder geometry-validity problem.

## Zoo

**What they build.** Zoo is the most openly CAD-native of the group. Zoo Design Studio is a unified CAD suite with point-and-click, code, and text interactions; Zookeeper is the conversational CAD agent ([docs](https://docs.zoo.dev/docs/zoo-design-studio), [Zookeeper](https://zoo.dev/research/zookeeper)). Zoo’s own framing stresses B-Rep, editable CAD, and manufacturing-aware geometry rather than mesh generation.

**Target users / workflows.** Zoo targets mechanical designers and engineers who want a hybrid workflow: prompt, code, and direct CAD editing in one environment. Zookeeper can create new models, inspect existing projects, answer questions, and perform design reviews.

**Publicly disclosed evaluation / metrics.** Zoo does not publish a formal benchmark or leaderboard. What it does disclose is unusually engineering-specific tooling: Zookeeper uses visual snapshots plus computational measures such as center of mass, mass, surface area, and volume; it can write, execute, and debug KCL; and it can validate geometry during generation ([research page](https://zoo.dev/research/zookeeper)). Zoo’s API also exposes feedback states such as `thumbs_up`, `thumbs_down`, `accepted`, and `rejected`, which hints at internal success tracking, but not a published evaluation protocol ([API docs](https://zoo.dev/docs/developer-tools/api/ml/get-a-text-to-cad-response)). Zoo launched Text-to-CAD as an alpha specifically "to get feedback" and explicitly notes that multiple valid feature trees make training and validation hard ([launch post](https://zoo.dev/blog/introducing-text-to-cad)).

**What they disclose about failure / limitations.** Zoo is unusually candid that CAD is hard because there are many valid feature trees for one model and that text-to-CAD must generate B-Rep, not just a visually plausible mesh. That is a strong acknowledgment of the domain gap, but it still is not a benchmark.

**What this misses relative to your benchmark.** Zoo comes closest to your thesis, but it still does not publicly test parametric integrity under dimension perturbation, does not control prompt ambiguity as an experimental variable, and does not publish a structured failure taxonomy. Its public feedback is still basically success/failure plus generic agent tooling.

## DraftAid

**What they build.** DraftAid automates 2D fabrication drawings from 3D CAD models. It is not text-to-CAD, but it is relevant because it sits in the manufacturing documentation layer directly downstream of CAD ([homepage](https://draftaid.io/), [FAQ](https://draftaid.io/faq/)).

**Target users / workflows.** The product is aimed at engineers and manufacturers who need part drawings, key-feature drawings, flat patterns, and template-based documentation.

**Publicly disclosed evaluation / metrics.** DraftAid is one of the few vendors that gives concrete numbers. It claims up to 80-90% accuracy after training on company drawing data, says it generates 80-90% complete drawings, and says most drawings take 20-30 seconds, with complex parts taking up to a minute ([FAQ](https://draftaid.io/faq/)). Its about page also claims over 90,000 drawings created and separately quotes "over 130,000 manufacturing drawings and counting" ([about page](https://draftaid.io/about)). No public benchmark or error taxonomy is disclosed.

**What this misses relative to your benchmark.** DraftAid is about production drawings, not geometric generation. Its metrics are useful as workflow KPIs, but they still do not capture parametric consistency, prompt ambiguity, or CAD failure modes beyond aggregate accuracy.

## Whisker

**What they build.** Whisker is a newer AI-native parametric CAD startup that turns text prompts into editable B-Rep models and exports to STEP, STL, and Fusion 360 with a feature tree. The public site describes a multi-agent pipeline with a generator, sandboxed executor, vision verifier, and fixer ([site](https://whisker.spatialkittens.com/)).

**Target users / workflows.** Whisker targets mechanical, AEC, robotics, and hobbyist users who want parametric models from text, photos, or STL meshes. The company explicitly markets "production-grade parametric models" and Fusion 360 interoperability.

**Publicly disclosed evaluation / metrics.** Whisker does not publish a benchmark. It does disclose a few operational metrics: average generation time is about 30 seconds, it claims 10x faster prototyping, it advertises "AI-verified geometry," and it says every edit triggers re-execution and verification. It also emphasizes full parametric control over every dimension and a multi-agent verification loop.

**What this misses relative to your benchmark.** Whisker is closer to your target than most, but its verification is still internal and output-facing. It does not publicly measure whether parameter edits preserve relational constraints, how sensitive performance is to prompt specificity, or what classes of failures occur.

## MecAgent

**What they build.** MecAgent is an AI CAD copilot for mechanical engineers. It supports task automation, AI drawings, mechanical-engineering Q&A with citations, STEP/STL generation, and online part finding ([site](https://mecagent.com/)).

**Target users / workflows.** The target is CAD power users who want automation inside SolidWorks, Inventor, and eventually other major CAD systems. The public site emphasizes repetitive task automation, drawing generation, constraints, bulk exports, and compliance-related decisions.

**Publicly disclosed evaluation / metrics.** MecAgent does not publish a benchmark. It does publicize productivity claims such as "x10 faster," 30 minutes saved per day in a testimonial, and automation of 20-click sequences into one button. It also says it completed SOC 2 examination. Those are operational claims, not standardized evaluations.

**What this misses relative to your benchmark.** MecAgent is strong evidence that the market wants CAD copilots, but its public metrics are still task-completion and productivity claims. There is no exposed test for parametric integrity, prompt ambiguity, or engineering failure type.

## Adam

**What they build.** Adam is a YC alum that started as a text-to-3D consumer app and is now moving toward a CAD copilot for professional workflows ([TechCrunch interview](https://techcrunch.com/2025/10/31/yc-alum-adam-raises-4-1m-to-turn-viral-text-to-3d-tool-into-ai-copilot/)).

**Target users / workflows.** The company began with makers and consumers, then pivoted toward engineers. The interview says the team learned that text alone was not always the best interaction mode, so the roadmap blends selection-based interaction with conversation.

**Publicly disclosed evaluation / metrics.** Adam has publicity metrics, not benchmark metrics: 10+ million social impressions, tens of thousands of users, and a growing base of paying customers. The interview also says enterprise testers are validating features. No formal evaluation framework is disclosed.

**What this misses relative to your benchmark.** Adam is a useful signal that prompt-only text-to-CAD is not enough, but it still lacks public measurement of constraint preservation, ambiguity sensitivity, or failure taxonomy. Its hybrid interaction insight actually strengthens your motivation for a prompt-ambiguity axis.

## Cross-Cutting Readout

Industry is ahead in productizing AI inside real CAD and manufacturing workflows, but it is mostly opaque on evaluation. The public metrics I found are dominated by productivity claims, response time, output editability, and occasional aggregate accuracy or customer case studies. The closest engineering-aware disclosures are Zoo's validation and engineering tools, Autodesk's manufacturability and constraint language, and DraftAid's template-adaptation claims. None of them publish a standardized, reproducible benchmark for parametric CAD.

## What Your Three Contributions Fill

**1. Parametric Integrity Testing.** No surveyed company publicly tests whether changing an input dimension preserves intended relational constraints across the feature tree. Zoo and Whisker verify geometry, Autodesk AutoConstrain completes sketches, and DraftAid measures drawing accuracy, but none of these ask the edit-consistency question you care about.

**2. Prompt Ambiguity as a Variable.** The market already admits that text is an imperfect interface for design. Adam explicitly says text was not always the best interaction mode, and Zoo wants clarifying questions, but nobody is systematically varying prompt specificity and measuring output stability. That is a genuine benchmark gap.

**3. Failure Mode Taxonomy.** Public evaluation collapses into success/failure, accuracy, speed, or "manufacturing-ready." No vendor I found breaks failures into syntax, geometric, dimensional, relational, semantic, and parametric categories. That missing granularity is exactly what a serious benchmark should provide.
