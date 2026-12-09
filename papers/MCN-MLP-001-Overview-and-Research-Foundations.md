# MCN-MLP-001 — Overview and Research Foundations

## Market Curve Normalization and Method Learning Proliferation

*From Bottom-Up Structural Composition and Growing Control Intelligence to Endogenous Method Learning Proliferation*

| Document metadata | Value |
|---|---|
| Research program | MCN-MLP |
| Document | MCN-MLP-001 |
| Version | v0.1.0 |
| Date | 2026-12-08 |
| Status | Research proposal and architectural foundations |
| Approach | Specification-first, MVP-oriented, evidence-driven |

![MCN-MLP research overview](../figures/Fig-001-MCN-MLP-Research-Overview.png)

## Abstract

Market curve normalization is commonly treated as a numerical transformation or alignment problem. This research program instead investigates normalization as a growing method learning problem: how to discover reusable structural commonalities among curves, learn the methods that generate their common representations, organize those methods differentially, and improve them through new observations and counterexamples.

The proposed computational foundation combines independent but coupled X-Y framing, CCC-encoded elementary curve segments, bottom-up multi-granularity composition, inter-curve alignment, and online top-down localization with in-situ learning and bottom-up delta propagation. The complexity of this architecture motivates two further research directions: structural organization and learning of control settings, and internal Residual and Directional Intelligence (RDI) for localized diagnosis and evolution.

These directions lead to a broader hypothesis: a method learning process may endogenously discover and trigger additional method learning problems. Qualified methods produced by these processes may, in turn, improve the system's capacity to learn subsequent methods. We call this candidate mechanism **Method Learning Proliferation and Reinforcement**. Large Language Models (LLMs) are investigated as potential early examples of implicit method learning proliferation, while Structural Intelligence (SI) provides a proposed complementary pathway toward explicit, qualified, persistent and controllable method growth.

Market curve normalization serves as an integrated engineering laboratory for these hypotheses, not as evidence that they have already been established. The program separates architectural proposals, qualitative observations, mathematical abstractions and empirical validation requirements.

**Keywords:** Structural Intelligence, market curve normalization, CCC encoding, bottom-up composition, method learning, control intelligence, RDI, localized evolution, method learning proliferation, LLM, growing intelligence.

## 1. Motivation: From Numerical Normalization to Method Intelligence

A market curve is not merely a vector of prices. It is a temporally ordered observation of a process, potentially containing changes of direction, acceleration, pauses, transitions, interventions and context-dependent events. Two curves may exhibit related structures despite differences in duration, amplitude, sampling density or local deformation. Conversely, visually similar curves may arise from different mechanisms and have different downstream implications.

Conventional normalization, resampling, alignment and distance computation provide indispensable numerical tools. The research question is not whether these tools should be replaced, but how their selection, composition, applicability and evolution can themselves become learnable.

MCN-MLP asks four progressively broader questions:

1. How can a family of curves be represented by a qualified common structural curve or curve family?
2. How can the generation and normalization methods be learned, retained, selected and revised?
3. How can the system learn to control and diagnose its own method learning processes?
4. Can method learning itself generate additional method learning opportunities and reinforce subsequent learning capability?

The fourth question emerged from the difficulties encountered while considering the first three. This engineering origin is central to the research program.

## 2. Research Objects and Problem Formulation

### 2.1 Curve observations and perspectives

Let an observed curve be represented by an ordered sequence

$$
C_i=(p_{i,1},\ldots,p_{i,n_i}),\qquad p_{i,j}=(x_{i,j},y_{i,j},z_{i,j}),
$$

where $x$ is the observation coordinate, $y$ is the measured value, and $z$ contains optional context, event attributes and provenance. In market applications, observation coordinates may include physical time, event time or volume-based time.

A perspective $P$ specifies the intended comparison, relevant attributes, admissible transformations and information that must be preserved. Structural equivalence is therefore perspective-dependent, rather than an unconditional property of two curves.

CCC is used in the SI sense of a structured representation of commonality under a comparison perspective. A CCC may contain numerical summaries, relations, constraints, evidence references and residual distinctions. It is not restricted to a centroid or a single embedding.

### 2.2 Problem 1A: Seed-group normalization method learning

Given a seed group $G=\{C_1,\ldots,C_m\}$ provisionally believed to share a pattern, learn a candidate result

$$
\mathcal{L}(G,P)=(C^{\ast},M^{\ast},Q^{\ast},R^{\ast}).
$$

$$
\mathcal{L}(G,P)=(C^*,M^*,Q^*,R^*).
$$

- $C^*$: candidate CCC Curve, structural skeleton, channel or generative family.
- $M^*$: reusable generation and normalization method, including its calling structure and applicability conditions.
- $Q^*$: qualification record, including positive evidence, counterexamples and evaluation conditions.
- $R^*$: unresolved structural residuals and retained distinctions.

Seed groups may originate from practitioners, synthetic experiments, existing pattern libraries, numerical grouping or iterative LLM-SI proposals. Their membership is a hypothesis, not ground truth by default.

Distinguish individual transformation $N_\theta$ from group-level construction $A_\phi$:

$$
C^*=A_\phi(N_{\theta_1}(C_1),\ldots,N_{\theta_m}(C_m)).
$$

The learned method must describe both stages and their admissible conditions. A common curve need not be a pointwise average; it may instead be a constrained structural sequence or a family of admissible trajectories.

### 2.3 Problem 1B: Population-level differential organization

Given a large population of curves, discover provisional groups, apply Problem 1A, and differentially organize the resulting CCC Curves and Methods.

Grouping and method learning are coupled: a new method may reveal that a group should split, while a revised group may support a better method. The proposed process is iterative:

```text
Provisional grouping
    -> CCC and method learning
    -> qualification and residual discovery
    -> merge / split / revise / retain
    -> updated grouping and method dispatch
```

The intended output is a growing normalization method dispatch structure, not a fixed taxonomy of market patterns.

## 3. Structural Computing Foundations

### 3.1 X-Y framing and information preservation

X and Y framing should be independently expressible and jointly qualified. X transformations may include relative duration, event anchors and constrained time warping. Y transformations may include relative amplitude, log returns or volatility-aware scaling.

A shared frame is a prerequisite for some comparisons, not proof of shared structure. Duration, amplitude and volatility may themselves be informative. Raw observations, transformation provenance and relevant discarded distinctions must remain accessible. Online transformations must use only information available at the decision time.

A candidate optimization formulation is

$$
J=D_P+\lambda_1 L_{info}+\lambda_2 K_M+\lambda_3 S_M,
$$

where $D_P$ is structural discrepancy, $L_{info}$ is information loss, $K_M$ is method complexity and $S_M$ is instability under perturbation or held-out observations. These terms and weights are proposed design choices, not a validated universal objective. Hard constraints, such as event ordering and causal availability, cannot be traded away merely by improving the score.

### 3.2 CCC-encoded structural sentences

Curve segments may be represented as typed structural units with numerical attributes, event relations, confidence and raw evidence references. A structural sentence might contain

```text
RISE -> PULLBACK -> RANGE -> BREAKOUT
```

Each token represents a structured CCC object rather than a bare natural-language label. Such representations enable numerical comparison, structural grammar, differential organization and LLM-assisted interpretation to operate on related evidence.

Discrete Fourier transforms (DFT), local spectral analysis and other signal-processing methods may provide additional perspectives. Frequency similarity alone does not preserve temporal ordering, phase or event semantics. These methods are complementary evidence providers, not mandatory stages of every normalization method.

### 3.3 Elementary CCC and bottom-up composition

For adjacent observations, an elementary CCC may contain $\Delta x$, $\Delta y$, slope, local slope change, direction, uncertainty and provenance. Derivative estimates require appropriate sampling and noise treatment; the minimum useful granularity may be a small window rather than a single interval.

The initial computational strategy is bottom-up. Drawing inspiration from finite-element assembly and bottom-up differential tree construction, simple local units are qualified and composed into progressively larger structural units. The analogy concerns computational organization, not mathematical equivalence to finite-element equilibrium equations.

Two composition classes must be distinguished:

- **Homogeneous merge:** adjacent compatible units form a larger unit of similar type.
- **Heterogeneous composition:** different units form a higher-level relational pattern, such as an advance-correction-recovery sequence.

A candidate primitive is

$$
\mathrm{Compose}(A,B;M,P)=(C,R,E),
$$

where $C$ is a candidate composite CCC, $R$ is its residual and $E$ is qualification evidence. A qualified composite can participate in further composition. This is representational closure, not a guarantee that every pair is composable.

Local compatibility is insufficient to establish global compatibility. For example, successive slopes of 1.0, 1.2 and 1.4 may pass an adjacent tolerance of 0.25 while violating a group-wide range constraint. Composable statistics, global invariants, event preservation and negative evidence must therefore accompany local merging.

### 3.4 Intra-curve and inter-curve learning

Intra-curve composition builds multi-granularity structural sequences within one curve. Inter-curve learning aligns corresponding structures across multiple curves, potentially using variable-size blocks, and learns their common representation and generation method.

These are distinct tasks. Successful bottom-up segmentation does not by itself solve Problem 1A. The research program must test whether multi-granularity representations improve cross-curve alignment and method reuse relative to numerical baselines.

## 4. Offline Construction and Online In-Situ Growth

Offline construction can exploit complete observation sets and bottom-up assembly. Online learning receives new observations without access to the complete future structure. Rebuilding the entire hierarchy after each observation would discard much of the value of previously acquired intelligence.

The proposed hybrid organization is:

```text
Offline bottom-up construction
    -> qualified structural and method trees
Online observation
    -> top-down localization
    -> in-situ qualification and learning
    -> bottom-up delta propagation
    -> selective reorganization when justified
```

Temporal growth of an individual curve may also permit local bottom-up composition at its active tail. Knowledge growth across curve families and method families typically requires localization within existing structures.

Online updates may accept, reject, revise or branch a candidate. A reversible delta records affected nodes, links, evidence and versions. Local propagation is preferred where sufficient; global reorganization remains necessary when invariants or accumulated evidence require it.

Top-down recursive zoom-in is retained as a residual-triggered correction mechanism, rather than the default offline construction strategy.

## 5. Growing Method and Control Intelligence

### 5.1 Differential organization of methods

A CCC Curve Differential Tree organizes commonalities and distinctions among curve families. A Normalization Method Dispatch Tree organizes reusable methods, applicability boundaries and method variants. Their relationship is many-to-many: one method may serve several curve families, and one family may admit several methods.

A method record should retain its identity (including UTN where applicable), input constraints, framing and composition procedures, calling dependencies, evidence, counterexamples, residuals, cost, version and candidate branches. Trees provide localization views; cross-links may require an underlying graph.

### 5.2 Control Plane as a learning object

The architecture contains settings for framing, granularity, merging, composition, encoding, alignment, qualification, online growth and LLM invocation. Independent search across these settings can create substantial combinatorial cost.

A Control CCC is proposed as a reusable, qualified bundle:

$$
C_{ctrl}=\langle S,C,A,E,R,V\rangle,
$$

where $S$ denotes settings, $C$ constraints, $A$ applicability, $E$ evidence, $R$ residuals and $V$ version information.

Hierarchical control organization supports scoped defaults, inheritance, child deltas and reuse. Cross-branch dependencies require explicit constraints; a tree alone cannot represent every interaction.

Four distinct control mechanisms are proposed:

| Mechanism | Meaning |
|---|---|
| Constraint closure | Propagate applicable constraints until the selected configuration is consistent or rejected. |
| Composition closure | Compose compatible control objects into a candidate object of the same representational type. |
| Inheritance closure | Apply scoped deltas while preserving required parent constraints. |
| Learning feedback loop | Select, execute, observe residuals, qualify changes and retain or branch. |

The fourth mechanism is a feedback loop rather than mathematical closure. None of these mechanisms guarantees global optimality.

For the initial MVP, meta-control remains externally governed: modification scope, budgets, evaluation standards and rollback rules are fixed independently of the candidate method being evaluated. This prevents uncontrolled recursion and self-serving changes to qualification criteria.

## 6. Internal RDI and Localized Evolution

Residual and Directional Intelligence (RDI) can be applied not only to external observation spaces, but also to the intelligence system itself. When a new curve group is normalized poorly, the system should ask: What did the computation miss? Where should the next diagnostic experiment be directed?

A lost turning event, for example, may arise from framing, elementary granularity, encoding, merge tolerance, composition, dispatch or group membership. The apparent residual does not uniquely identify its cause.

Two-phase localization first identifies plausible planes, subsystems and granularities, then investigates specific nodes, links, settings, calling paths and missing capabilities. Historical successful and unsuccessful executions provide comparison evidence.

A diagnostic experience record may be represented as

$$
F=\langle O,M,C,R,L,\Delta,E\rangle,
$$

where $O$ is the object, $M$ the method, $C$ the control configuration, $R$ the residual, $L$ the localization candidates, $\Delta$ the intervention and $E$ the resulting evidence.

These records can support a growing Residual-to-Direction Method Dispatch structure. Diagnostic methods themselves become learnable.

Controlled delta experiments should preserve the qualified base configuration, modify a bounded candidate component, compare results under independent criteria and test regression effects. Localization is not causal attribution; interactions and confounding factors may require multiple experiments.

CDE provides the proposed reversible evolution mechanism: settings delta, method revision, contextual branching, link or calling-path revision, or introduction of a missing intelligence unit. Two-Ways CCC supplies positive commonality evidence and negative difference or counterexample evidence for qualification.

The governing principle is **Preservation of Acquired Intelligence and Localization of New Computation**. It is a design preference subject to evidence, not a prohibition on global change.

## 7. Five-Plane Integrated Intelligence Architecture

![Integrated growing intelligence architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

| Plane | Primary responsibility | Candidate organization |
|---|---|---|
| Object | Represent observed curves and composites | Multi-granularity CCC Composition Tree |
| Knowledge | Organize common curve families | CCC Differential Tree |
| Method | Select and evolve generation methods | Method Dispatch Tree / graph |
| Control | Organize settings and constraints | Control CCC Tree / constraint graph |
| Diagnostic | Locate residuals and propose experiments | RDI Diagnostic Knowledge and Dispatch |

Evidence, provenance, applicability and calling links connect the planes. CDE and method learning proliferation are cross-plane processes rather than additional mandatory deployment layers. LLMs and numerical computing units may serve multiple planes.

The planes describe logical responsibilities. A small MVP may implement them as data structures and functions within one program, with a shared diagnostic service. Independent specialized Brain Units can emerge when scale and evidence justify separation.

## 8. Endogenous Method Learning Proliferation

### 8.1 Origin of the hypothesis

During the design of market curve normalization, computational complexity motivated bottom-up composition; online limitations motivated hybrid growth; settings complexity motivated control learning; unsuccessful normalization motivated internal diagnosis. These new problems were not all specified in the original task.

This qualitative human-AI research experience motivates the hypothesis that method learning may produce both methods and new method learning opportunities.

$$
ML(P)\longrightarrow (M,E,\{R_i\}),\qquad R_i\longrightarrow P_i^{ML}
$$

The second transition requires qualification: a residual must be sufficiently distinct, meaningful and actionable to justify a new learning problem. Not every residual should trigger a new task.

### 8.2 Candidate proliferation mechanisms

| Mechanism | Trigger |
|---|---|
| Decomposition-induced | A complex learning problem exposes independently learnable subproblems. |
| Residual-induced | An unresolved discrepancy exposes missing method intelligence. |
| Control-induced | Effective execution requires learning a control method. |
| Qualification-induced | Evaluating a candidate requires improved evaluation methods. |
| Transfer-induced | Cross-domain reuse exposes new applicability boundaries. |

These mechanisms may overlap. A Method Learning Trigger Graph should preserve provenance, multiple parents, dependencies, duplicate resolution, qualification and feedback links. It need not be a tree.

### 8.3 Proliferation and reinforcement are different

A simplified problem proliferation factor for a defined observation cohort is

$$
k_{ML}=\frac{N_{new\ qualified\ problems}}{N_{processed\ problems}}.
$$

The denominator must be nonzero; the cohort, observation window, deduplication and attribution rules must be explicit. This measure counts qualified learning opportunities, not acquired intelligence. A branching-process analogy motivates the metric, but no physical law of neutron multiplication is asserted to govern intelligence.

Distinguish problem proliferation, qualified method proliferation and capability proliferation. The last requires measured improvement on a defined task distribution, not simply a count of methods. A constant-factor branching model is only a conceptual illustration; resource constraints, dependence, saturation and unsuccessful learning invalidate naive exponential extrapolation.

Learning capability reinforcement occurs when a newly qualified method improves subsequent learning itself: for example, a reusable diagnostic method reduces the cost of locating faults in previously unseen tasks while maintaining accuracy.

### 8.4 Controlled proliferation

The objective is not to maximize new problem counts. It is to improve qualified, reusable capability per unit of resource while preserving existing capability. Candidate triggers require novelty checks, computability, priority, budgets and termination criteria. Failed or duplicate triggers remain useful evidence but do not count as successful proliferation.

A system that produces many new tasks without solving them exhibits complexity proliferation rather than demonstrated intelligence proliferation.

## 9. LLMs as Potential Pioneers of Implicit Proliferation

LLMs trained on language, code and problem-solving material may acquire implicit associations among methods and meta-methods. During inference, these associations may support decomposition, analogy, transfer, critique and generation of new method candidates or learning problems.

This motivates a research hypothesis, not a confirmed mechanistic explanation of model internals or scaling laws.

Four levels should be distinguished:

1. Implicit method associations encoded in learned model behavior.
2. Inference-time generation of new method candidates and learning opportunities.
3. Persistent, qualified method accumulation in a model or external system.
4. Demonstrable reinforcement of subsequent learning capability.

A successful conversation may illustrate the second level without establishing the third or fourth. Inference does not ordinarily imply a persistent parameter update. Novel-looking outputs may also reflect retrieval, recombination or familiar patterns rather than genuinely new methods.

The proposed LLM-SI relationship is bidirectional. LLMs can supply candidate methods, cross-domain associations and structural interpretations. SI can supply explicit representations, residual localization, numerical execution, qualification, provenance and persistent method organization. Qualified SI artifacts may subsequently support LLM context, tool use or training, subject to separate evaluation.

LLMs are therefore both engineering partners and research objects. The possibility that implicit method proliferation contributes to Language Scaling or other scaling benefits remains open. No claim of autonomous recursive self-improvement or inevitable ASI follows from this proposal.

## 10. Research Claims and Evidence Boundaries

| ID | Core research claim | Current status |
|---|---|---|
| C1 | Joint learning of CCC Curves and generation methods | Proposed formulation |
| C2 | Elementary CCC and bottom-up multi-granularity composition | Proposed algorithmic organization |
| C3 | Offline bottom-up and online top-down growth with delta propagation | Proposed hybrid architecture |
| C4 | Control CCC, hierarchical settings and control closure | Proposed control representation |
| C5 | Internal RDI and diagnostic method learning | Proposed diagnostic architecture |
| C6 | RDI-guided localized CDE evolution | Proposed integration |
| C7 | Endogenous method learning proliferation and reinforcement | Exploratory hypothesis; qualitative motivation |
| C8 | LLMs as potential pioneers of implicit proliferation | Exploratory hypothesis |

The research program does not report completed experiments in this overview. The human-AI discussion is a retrospective qualitative observation, not evidence of autonomous system-level proliferation. Related-work positioning and novelty assessment require systematic literature review.

## 11. Testable Hypotheses

| ID | Hypothesis and evaluation direction |
|---|---|
| H01 | Learnable X-Y framing improves structural recovery under admissible transformations; measure recovery and information loss. |
| H02 | CCC-encoded structural sentences improve cross-curve alignment; compare with numerical representations under matched budgets. |
| H03 | Bottom-up composition reduces construction cost at comparable structural fidelity; compare with recursive top-down methods. |
| H04 | Hybrid offline-online growth reduces update cost at comparable quality; compare with full reconstruction. |
| H05 | Joint CCC-method learning improves reuse on held-out curve groups; compare with fixed normalization pipelines. |
| H06 | Hierarchical Control CCC reduces unsuccessful settings trials; compare with independent and established configuration search. |
| H07 | Control closure reduces infeasible configurations without eliminating required valid configurations. |
| H08 | Internal RDI improves diagnostic localization under known injected faults and ambiguous residuals. |
| H09 | Localized evolution reduces modification cost and regression loss relative to broader revision where locality is appropriate. |
| H10 | Method learning generates distinct, actionable new learning problems beyond fixed task decomposition. |
| H11 | Newly qualified methods improve later learning performance on independent tasks under matched resources. |
| H12 | LLM-assisted inference produces useful learning triggers, and explicit SI organization improves their qualification and reuse. |

H12 tests observable behavior and system-level effects; it cannot alone establish the internal neural mechanism proposed in C8. Negative results, failed transfers and counterexamples should be retained.

## 12. MVP and Validation Strategy

Two tracks can proceed independently and converge when their components are qualified.

**Track A — Market Curve Engineering:** synthetic seed groups; framing and elementary CCC; homogeneous and heterogeneous composition; inter-curve learning; method dispatch; causal online growth.

**Track B — Method Learning Proliferation:** trigger records; control CCC; injected-fault diagnosis; controlled delta experiments; qualification and deduplication; measurement of downstream learning reinforcement.

Initial implementations should use deterministic numerical primitives and simple explicit rules wherever sufficient. LLM invocation should be evaluated as an additional capability, particularly for unresolved semantic composition, transfer and method proposal.

Candidate baselines include min-max scaling and resampling, z-score normalization with dynamic time warping, piecewise approximation, spectral representations, hierarchical clustering, established hyperparameter optimization, conventional fault diagnosis and fixed task-decomposition pipelines. Baseline selection must match the experiment and receive a comparable resource budget.

Evaluation should include structural recovery, event preservation, information loss, method reuse, computational cost, online update latency, diagnostic accuracy, regression loss, trigger qualification rate and downstream learning improvement. Synthetic data with known transformations and injected faults should precede claims based on uncontrolled market observations.

Market experiments must use chronological splits, causal feature availability and leakage checks. Structural similarity or normalization quality does not establish forecasting or trading profitability. Any downstream trading claim requires separate out-of-sample evaluation, transaction costs and consideration of changing market regimes and participant interference.

## 13. Relationship to the SI Research Program

MCN-MLP is intended as an integrated laboratory rather than a replacement for earlier SI research assets.

| Research direction | Intended role |
|---|---|
| MI-SESI | Market informetrics application and observation environment |
| TCI | Trajectory channels and multi-granularity alignment |
| MSCWEA / CICWE | CCC encoding and metric representation |
| LMSI | Structural language and Language Scaling |
| DGML-IFL / MET | Growing method learning, evolution and transfer |
| IBMT / GRMI | Imitation, transfer and growing composition rules |
| RDI | Residual localization and directional guidance |
| CDE | Reversible delta computation and branching evolution |
| MES-SI | Multi-plane organizational intelligence |

The intended relay is bidirectional: existing research provides candidate computing primitives; the integrated laboratory exposes new residuals that may motivate revisions or independent research. These relationships describe the program's conceptual dependencies, not verified interoperability of implemented systems.

## 14. Repository Research Map

| Papers | Research responsibility |
|---|---|
| 001–004 | Foundations, seed groups, framing and structural sentences |
| 005–008 | Elementary CCC, composition, inter-curve learning and online growth |
| 009–011 | Differential method dispatch and control intelligence |
| 012–014 | Internal RDI, diagnostic learning and localized evolution |
| 015–017 | Proliferation, reinforcement and the LLM hypothesis |
| 018 | Integrated growing intelligence and cross-domain relay |

The planned repository includes 12 specifications, 14 example laboratories, 10 extensions, eight research-governance documents and 18 figures. Specifications define candidate interfaces and lifecycle contracts; examples define reproducible experiments rather than fabricated results. The research directory records claims, hypotheses, baselines, metrics, open residuals and the qualitative human-AI case.

Key planned companion documents:

- [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md)
- [Proliferation Metrics](../research/PROLIFERATION-METRICS.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Human-AI Research Case Record](../research/HUMAN-AI-RESEARCH-CASE-RECORD.md)
- [Method Learning Trigger Graph and Proliferation Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)

These links identify planned repository assets and may remain unresolved during initial assembly.

## 15. Open Residuals and Collective Learning Relay

The most important unresolved questions include the identifiability of common curve structures, appropriate granularity, composition invariants, coupled grouping and method learning, control interactions, causal diagnosis, qualification transfer, trigger attribution and the measurement of learning capability reinforcement.

A particularly important question is whether a method learned to improve one learning process can reliably improve other learning processes without excessive adaptation or governance cost. This is a stronger test than generating additional methods or research questions.

The program invites independent implementations, competing representations, counterexamples, baseline comparisons and cross-domain experiments. General trajectory normalization, industrial process intelligence, robotics, SI-SQL and software diagnosis are candidate relay domains, not established application results.

## 16. Conclusion

MCN-MLP begins with a difficult engineering problem and follows the intelligence residuals exposed by its attempted solution. Bottom-up structural composition, online in-situ growth, control learning, internal diagnosis and localized evolution form the proposed computational foundation. Method learning proliferation and reinforcement extend this foundation into a broader investigation of how intelligence may generate further learning opportunities and improve its own learning capability.

The program's central research direction is:

> **From learning methods to learning how methods generate and reinforce further method learning.**

Its engineering principle is:

> **Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence.**

These statements express a research agenda. Their value will depend on reproducible implementations, independent qualification, explicit resource accounting and the willingness to revise the architecture in response to counterexamples.

---

*MCN-MLP Research Program · v0.1.0 · Specification-first research foundations*
