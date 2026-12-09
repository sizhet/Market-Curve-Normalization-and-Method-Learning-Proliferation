# Baselines and Related Work

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | Date: 2026-12-08  
Status: Research positioning and prospective benchmark design

![Integrated research architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

## 1. Purpose and evidence boundary

MCN-MLP investigates joint learning of common curve structures and their generation methods, bottom-up composition, online in-situ growth, structural control, internal diagnosis, localized evolution, and endogenous method learning proliferation. Its central question is whether qualified acquired methods can improve the acquisition of further methods.

This document identifies established computational alternatives and related research traditions. It is not a systematic literature review, a priority claim, or a report of completed comparative experiments. Bibliographic pointers are selected background references, not an exhaustive or online-verified survey. The proposed baselines must be implemented and evaluated before comparative superiority can be asserted.

Read alongside [Claims and Evidence](CLAIMS-AND-EVIDENCE.md), [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md), and [Testable Hypotheses](TESTABLE-HYPOTHESES.md). C1–C8 and H01–H12 retain their existing meanings.

## 2. Baseline philosophy

Use three levels of comparison: a transparent minimal reference, a competitive established method, and an architecture-matched ablation. A weak baseline is useful for debugging but insufficient for a superiority claim. Match the information available at decision time, the objective, the permitted actions, and the evaluation budget. Report tuning and acquisition costs separately from invocation costs. A baseline may outperform MCN-MLP; that outcome is useful evidence and a source of further learning obligations.

Do not require an established algorithm to reproduce SI-specific internal representations. Compare observable contracts: correspondence accuracy, reconstruction error, update consistency, applicability, diagnostic accuracy, qualified acquisition, or downstream learning performance. When the representation itself is the research object, report its semantic and computational properties separately.

## 3. Curve framing, alignment and representation (C1; H01–H02, H05)

| ID | Baseline | Role |
|---|---|---|
| B01 | Identity, origin shift, min-max, z-score, relative displacement | Transparent framing references |
| B02 | Fixed-grid interpolation and Euclidean distance | Common-support shape comparison |
| B03 | Dynamic time warping (DTW), constrained DTW | Nonlinear temporal alignment |
| B04 | Soft-DTW or elastic shape analysis | Differentiable or geometry-aware alignment |
| B05 | Fourier/wavelet descriptors and piecewise aggregate approximation | Compact numerical representations |
| B06 | Hierarchical clustering and medoid/prototype learning | Curve family construction |
| B07 | DTW barycenter averaging or a learned metric | Joint representation/prototype alternatives |

Separate X transformations, Y transformations and correspondence. DTW is not automatically an information-preserving normalization: retain the warping path and original samples when reconstruction is required. Compare only compatible units and supports. A signed endpoint normalization can erase amplitude or direction information; explicitly record these losses. Fit transformations on permitted data only. For online use, a future endpoint is unavailable unless the horizon is fixed in advance.

Competitive comparison: tune DTW windows, prototype count and descriptor resolution on development data, then freeze them. Measure correspondence against known synthetic alignments, reconstruction on original support, family retrieval, abstention, and protected distinctions. For H05, compare a joint family-method registry with independently trained prototypes plus a conventional applicability router. The proposed SI distinction is explicit method identity, applicability, evidence, and residual-driven branching, not the invention of alignment or clustering.

## 4. Segmentation and multi-granularity composition (C2; H03)

| ID | Baseline | Role |
|---|---|---|
| B08 | Fixed windows and elementary-only representation | Cost and fidelity anchors |
| B09 | Top-down piecewise linear segmentation | Recursive refinement |
| B10 | Bottom-up agglomerative segmentation | Direct composition comparator |
| B11 | Optimal dynamic programming segmentation | Exact small-instance objective oracle |
| B12 | PELT or other change-point methods | Competitive penalized segmentation |
| B13 | Adaptive mesh refinement and multiresolution representations | Related design principles |

Compare under the same whole-support error and compatibility constraints, not merely equal segment counts. The EX-004 counterexample shows why minimum local spread is not necessarily minimum global block count. An exact dynamic program is an oracle for the declared additive objective, not for every structural composition objective. PELT pruning and complexity properties depend on its cost and assumptions; do not claim equivalence to arbitrary CCC constraints.

Finite element methods motivate local elements, assembly, error estimation and adaptive refinement. CCC composition does not thereby become a finite element discretization of a differential equation. The analogy is architectural unless a specific variational problem and convergence analysis are supplied.

Measure number of blocks, maximum reconstruction error, transition preservation, memory, build cost and query cost. Include adversarial non-transitive similarity and merge-order fixtures. Preserve the distinction between intra-curve part-whole composition and inter-curve differential organization.

## 5. Online computation and indexing (C3; H04)

| ID | Baseline | Role |
|---|---|---|
| B14 | Full deterministic replay | Semantic reference |
| B15 | Incremental tail segmentation and streaming change detection | Competitive online update |
| B16 | Interval tree or database range index | Support localization |
| B17 | Incremental view maintenance / dependency-driven recomputation | Derived-state maintenance |

Compare append, late insertion, revision, retraction and policy changes separately. Pin evidence snapshot, event time, knowledge time, frame and policy. A raw local change may alter a global fitted normalization; the baseline and SI implementation must both account for this. Compare semantic invariants rather than arbitrary tree shape when multiple representations are valid. Report touched nodes, index maintenance, bytes written, wall time, peak memory and equivalence to replay. Include the cost of dependency discovery. No sublinear update guarantee is assumed.

Variable-size block indexing is a proposed integration of support, granularity, identity and structural lookup. It should be compared with mature interval and relational indexes rather than treated as a replacement by definition.

## 6. Control intelligence and constraint closure (C4; H06–H07)

| ID | Baseline | Role |
|---|---|---|
| B18 | Global fixed settings and exhaustive grid search | Minimal control reference |
| B19 | Random search and Bayesian optimization | Competitive settings selection |
| B20 | Constraint propagation, CSP/SMT or constraint programming | Feasibility and pruning |
| B21 | Hierarchical configuration and conditional search spaces | Scoped settings comparator |

Use identical feasible domains, hard constraints and independent evaluation. Separate feasibility, objective optimization and method qualification. Compare closure against a constraint-first baseline, not only against an intentionally wasteful objective-first enumeration. The finite 15-to-7 configuration example demonstrates pruning, not a general advantage over established solvers. Report constraint evaluation overhead and objective evaluations separately. Include infeasible, unknown and conflicting inherited settings. External meta-control remains fixed in the MVP.

The research question is whether explicit Control CCC organization, reusable settings-selection methods and residual-driven scope evolution improve later tasks beyond ordinary configuration management and optimization.

## 7. Diagnosis and localized evolution (C5–C6; H08–H09)

| ID | Baseline | Role |
|---|---|---|
| B22 | Fixed fault rules and exhaustive diagnostic replay | Transparent diagnosis |
| B23 | Model-based diagnosis and dependency graph slicing | Competitive localization |
| B24 | Delta debugging and controlled intervention | Failure-inducing change isolation |
| B25 | Full rebuild, versioned replacement and scoped patching | Evolution alternatives |
| B26 | Continual learning with replay or regularization | Preservation comparator where parameter learning is relevant |

Use injected faults with known ground truth and independent natural failure cases. Distinguish suspected upstream causes from downstream impact sets. A localized residual is not proof of causation. Compare correct diagnosis, abstention, number of probes, cost, protected regressions and unresolved cases. Include false acceptance caused by stale evidence, threshold-only acceptance changes, invalid domains and missing traces.

CDE is proposed as a reversible, versioned structural evolution protocol. Compare against established transactional updates, dependency tracking and rollback. Logical rollback does not undo external actions or erase evidence. A local repair is not always preferable: widespread dependencies may justify reconstruction. Continual-learning baselines are appropriate for learned parameter components, not automatically for immutable symbolic registries.

## 8. Method learning and proliferation (C7; H10–H11)

![Controlled proliferation](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

| ID | Baseline | Role |
|---|---|---|
| B27 | Fixed task decomposition | Predeclared problem generation |
| B28 | Hand-authored residual-trigger rules | Evidence-dependent discovery without learned triggers |
| B29 | AutoML / algorithm selection / hyper-heuristics | Method search and selection |
| B30 | Program synthesis and counterexample-guided refinement | Candidate construction and qualification |
| B31 | Meta-learning and learning-to-optimize | Learning reusable learning procedures |
| B32 | Curriculum learning and automatic task generation | Generation of further learning tasks |
| B33 | Persistent skill library with retrieval | Reuse and acquisition comparator |

Meta-learning already studies improvement of learning across tasks; AutoML already automates parts of method selection and configuration; synthesis already uses counterexamples to refine candidates. MCN-MLP does not claim to originate these mechanisms. Its proposed research contribution is their explicit integration with CCC organization, Internal RDI, Control CCC, qualified trigger admission and localized CDE, with separate evidence levels for problem discovery, acquisition, reuse and reinforcement.

For H10, compare fixed decomposition and residual rules with the same evidence and budget. A predeclared rule may discover an endogenous problem if the actual execution evidence determines its occurrence. Count distinct actionable admitted obligations, not paraphrases or arbitrary subtasks. For H11, compare later independent learning tasks with and without acquired methods; include a direct hand-authored rule baseline, retrieval-only baseline and persistence reset. Evaluate qualified new acquisitions per budget, quality, protected regression and lifecycle cost. Faster execution of a known method alone is not evidence of improved learning ability.

### Branching-process reference

The classical Galton–Watson model assumes independent identically distributed offspring counts under its standard single-type formulation. Its mean reproduction parameter and extinction results are mathematical references, not established MCN-MLP dynamics. Shared descendants, changing policies, finite budgets, duplicate linking and registry reuse violate simple independence assumptions. Multi-type branching is another reference only when its assumptions are justified. Use the empirical cohort ratio k_ML, with explicit attribution and censoring; a value above one does not establish exponential intelligence growth.

## 9. LLM, language scaling and bidirectional transfer (C8; H12)

| ID | Baseline | Role |
|---|---|---|
| B34 | Frozen LLM, direct prompting | Basic candidate generation |
| B35 | Frozen LLM with matched iterative prompting / tool use | Inference-compute comparator |
| B36 | Retrieval-augmented generation and persistent skill retrieval | External knowledge reuse |
| B37 | Self-refinement, reflection and verifier-guided search | Feedback-based improvement |
| B38 | Frozen LLM + SI receiver versus rules + same receiver | Isolate proposer contribution |
| B39 | Supervised distillation or adapter training, where authorized | Parameter-transfer comparator |

Use the factorial proposer-by-receiver design in [Testable Hypotheses](TESTABLE-HYPOTHESES.md). Include matched persistence reset and fixed decomposition arms. Pin model identifier, prompt, tool access, sampling policy, token budget and evaluation time. Record failed and rejected proposals. Use independent scoring, not the proposing model's self-assessment alone. Distinguish inference-time adaptation, external structural learning and parameter learning. A frozen model may participate in a growing system without changing its weights.

Language Scaling is a proposed broader research direction concerning expressive, compositional, interaction, transfer and persistence capabilities. It is not an established numerical scaling law. Behavioral evidence of transferable meta-methods does not identify a specific internal neural mechanism. Compare feedback with equal-context controls, irrelevant feedback, and retrieval-only alternatives; account for additional inference cost.

## 10. Hypothesis-to-baseline crosswalk

| Hypothesis | Primary baselines | Required control |
|---|---|---|
| H01 | B01–B04 | Known transformations, causal framing |
| H02 | B02–B05 | Known correspondences, sampling variation |
| H03 | B08–B13 | Equal fidelity, exact small-instance oracle |
| H04 | B14–B17 | Same snapshot and update semantics |
| H05 | B06–B07, B29 | Independent prototype and router |
| H06 | B18–B21 | Same settings domain and authority |
| H07 | B18, B20–B21 | Constraint-first comparison |
| H08 | B22–B24 | Known faults and independent scoring |
| H09 | B14, B25–B26 | Same protected contracts and dependencies |
| H10 | B27–B30, B32 | Deduplication and equal admission budget |
| H11 | B28–B33 | Independent later tasks and reset |
| H12 | B34–B39 | Factorial comparison and matched compute |

These B01–B39 identifiers are proposed benchmark registry identifiers, not existing implemented modules. Select applicable competitors per task rather than requiring every baseline in every experiment.

## 11. Common benchmark contract

```yaml
benchmark_id: H11-B31-B33-v0
status: PROPOSED
claim: C7
hypothesis: H11
unit_of_analysis: independent_learning_task_family
split: {development: disjoint, qualification: disjoint, heldout: disjoint}
controls:
  evidence_snapshot: pinned
  permitted_tools: matched
  resource_budget: matched
  protected_contracts: mandatory
  evaluation: independent
metrics:
  primary: qualified_new_acquisitions_per_budget
  secondary: [success_rate, lifecycle_cost, abstention, protected_regression]
report: [all_attempts, uncertainty, acquisition_cost, maintenance_cost, failures]
```

For market data use chronological splits and availability-time constraints, with purging or embargo where overlapping labels create leakage. Include synthetic fixtures with known truth, shifted regimes and real data only after provenance and permissions are established. Do not infer trading profitability from normalization accuracy. Trading evaluation, if undertaken, requires a separate protocol including transaction costs and out-of-sample testing.

For stochastic experiments use repeated runs, paired task families where appropriate, uncertainty intervals and preregistered decision criteria. Do not treat multiple proposals from one parent as independent experimental units. Report tuning budgets, hardware, software versions and failure handling. Missing evidence is UNKNOWN, not PASS. The thresholds in TESTABLE-HYPOTHESES are provisional design choices, not universal constants.

## 12. Selected related-work reading map

The following established references are starting points. Titles and bibliographic details should be checked against publisher or author records before a formal literature review or citation export. No claim of exhaustive coverage or verified priority is made.

| Topic | Selected reference | Relevance |
|---|---|---|
| DTW | Sakoe & Chiba (1978), Dynamic programming algorithm optimization for spoken word recognition | Temporal alignment |
| Soft-DTW | Cuturi & Blondel (2017), Soft-DTW: a Differentiable Loss Function for Time-Series | Differentiable alignment |
| Barycenters | Petitjean, Ketterlin & Gançarski (2011), A global averaging method for dynamic time warping, with applications to clustering | Common curve prototypes |
| Segmentation | Keogh et al. (2001), An online algorithm for segmenting time series | Online segmentation |
| Change points | Killick, Fearnhead & Eckley (2012), Optimal Detection of Changepoints With a Linear Computational Cost | Penalized segmentation |
| FEM | Ciarlet (1978), The Finite Element Method for Elliptic Problems | Local elements and assembly |
| Adaptive error | Ainsworth & Oden (2000), A Posteriori Error Estimation in Finite Element Analysis | Refinement principles |
| Incremental computation | Acar (2009), Self-Adjusting Computation | Dependency-driven updates |
| Constraints | Dechter (2003), Constraint Processing | Feasibility and propagation |
| Configuration | Bergstra & Bengio (2012), Random Search for Hyper-Parameter Optimization | Search baseline |
| Bayesian optimization | Snoek, Larochelle & Adams (2012), Practical Bayesian Optimization of Machine Learning Algorithms | Settings selection |
| Diagnosis | Reiter (1987), A Theory of Diagnosis from First Principles | Model-based diagnosis |
| Debugging | Zeller & Hildebrandt (2002), Simplifying and Isolating Failure-Inducing Input | Delta debugging |
| Algorithm selection | Rice (1976), The Algorithm Selection Problem | Method dispatch |
| Meta-learning | Finn, Abbeel & Levine (2017), Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks | Learning across tasks |
| Learning to optimize | Andrychowicz et al. (2016), Learning to learn by gradient descent by gradient descent | Learned optimization |
| AutoML | Hutter, Kotthoff & Vanschoren, eds. (2019), Automated Machine Learning | Automated method configuration |
| Synthesis | Solar-Lezama (2008), Program Synthesis by Sketching | Candidate synthesis |
| Continual learning | Kirkpatrick et al. (2017), Overcoming catastrophic forgetting in neural networks | Preservation of learned capability |
| Branching | Athreya & Ney (1972), Branching Processes | Mathematical reference model |
| Distillation | Hinton, Vinyals & Dean (2015), Distilling the Knowledge in a Neural Network | Parameter distillation |
| Retrieval | Lewis et al. (2020), Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | External retrieval |
| Tool use | Yao et al. (2023), ReAct: Synergizing Reasoning and Acting in Language Models | Reasoning/action interface |
| Feedback | Madaan et al. (2023), Self-Refine: Iterative Refinement with Self-Feedback | Inference-time refinement |
| Reflection | Shinn et al. (2023), Reflexion: Language Agents with Verbal Reinforcement Learning | Feedback and external memory |
| Skill reuse | Wang et al. (2023), Voyager: An Open-Ended Embodied Agent with Large Language Models | Persistent skill library |
| Scaling | Kaplan et al. (2020), Scaling Laws for Neural Language Models | Empirical model scaling, distinct from proposed Language Scaling |

## 13. SI research relay and positioning

Related SI research repositories provide internal design lineage, not independent corroboration: [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [MET](https://github.com/sizhet/Method-Evolution-and-Transfer), [IBMT](https://github.com/sizhet/Imitation-Based-Method-Transfer), [GRMI](https://github.com/sizhet/Growing-Rule-and-Method-Intelligence), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence), [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence), [MSCWEA](https://github.com/sizhet/Metric-Space-CCC-Words-Encoding-and-Applications), and [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding). TCI supplies a related trajectory-channel research direction. These links are lineage pointers, not independently verified release or DOI metadata.

The intended research distinction is a testable architectural integration, not a claim that its individual primitives are unprecedented. If an established method satisfies a structural contract more effectively, incorporate it as qualified intelligence rather than replacing it merely for terminological consistency.

## 14. Implementation priorities and open residuals

1. Implement B01–B03 and the exact segmentation oracle; reproduce the existing synthetic examples.
2. Add competitive segmentation, prototype and online-update baselines.
3. Implement constraint-first search, diagnostic replay and dependency-aware patching.
4. Establish common immutable evaluation records and protected regression fixtures.
5. Compare fixed decomposition, residual rules and persistent method reuse on independent learning tasks.
6. Run the frozen-LLM factorial experiment only after independent receiver and evaluation contracts are ready.
7. Extend to restricted cross-domain transfer, accounting for lifecycle cost and negative results.

Open residuals include benchmark dataset selection, licensing, baseline tuning, statistical power, model access, persistent transactions, and independent reproduction. The ASI research horizon remains speculative; none of these comparisons alone establishes general intelligence advancement.

## 15. Closing principle

> Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence. Treat established methods as reusable intelligence and independent comparative evidence as the authority on improvement.

The goal is not to defeat every established method. It is to discover which combinations of methods, structural organization and learning mechanisms produce reliable, transferable and economically sustainable improvements in the ability to learn.
