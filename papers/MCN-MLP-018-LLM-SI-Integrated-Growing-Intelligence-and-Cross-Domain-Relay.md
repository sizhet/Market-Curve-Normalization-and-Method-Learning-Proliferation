# MCN-MLP-018 — LLM–SI Integrated Growing Intelligence and Cross-Domain Relay

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research architecture and specification-first proposal; empirical validation pending.

![LLM–SI integrated growing intelligence architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

## Abstract

Market curve normalization provides a concrete starting point for investigating how computational intelligence can be acquired, organized, preserved, and extended. The preceding papers develop elementary CCC representations, bottom-up composition, inter-curve alignment, differential organization, method dispatch, structural control, internal residual diagnosis, reversible evolution, and endogenous method learning proliferation. This paper integrates these mechanisms into an LLM–Structural Intelligence (SI) architecture and proposes a disciplined cross-domain Relay strategy. LLMs contribute candidate generation, language-mediated abstraction, decomposition, and transfer; explicit SI structures contribute persistent organization, executable contracts, evidence qualification, and controlled evolution. Neither component is presumed sufficient by itself. The proposed system distinguishes operational reuse from the stronger claim that acquired methods improve the acquisition of subsequent methods. Cross-domain transfer is treated as a new qualification problem rather than an automatic consequence of abstraction. Two complementary MVP tracks connect market curve engineering to controlled experiments on learning capability reinforcement. The resulting research program aims to preserve qualified intelligence, localize new computation, and enable qualified intelligence to support further intelligence acquisition.

**Keywords:** CCC, structural intelligence, LLM, method learning, proliferation, internal RDI, CDE, cross-domain Relay, language scaling, growing intelligence.

## 1. From a domain problem to a research architecture

The original problem has two levels. Problem 1A asks how a seed group of curves can yield both a common CCC curve representation and a qualified method for generating it. Problem 1B asks how a population of curves and its normalization methods can be differentially organized and dispatched at scale.

These problems reveal additional learning requirements. A failed alignment can expose a missing framing method; a failed composition can expose an inadequate control policy; a failed repair can expose a missing diagnostic method. These requirements are not necessarily known before computation begins. Their discovery motivates endogenous method learning proliferation.

The research progression is therefore:

| Layer | Principal learning object | Papers |
|---|---|---|
| Domain foundation | Seed groups, X–Y framing, structural sentences | 001–004 |
| Structural computation | Elementary CCC, composition, inter-curve alignment | 005–007 |
| Growing organization | Online updates and method dispatch | 008–009 |
| Control intelligence | Settings, constraints and control closure | 010–011 |
| Diagnostic evolution | Internal RDI, controlled deltas, preservation | 012–014 |
| Learning of learning | Proliferation, reinforcement, implicit methods | 015–017 |
| Integration | LLM–SI architecture and qualified Relay | 018 |

The final layer does not supersede the preceding layers. It supplies interfaces and a research strategy through which their capabilities may be combined and tested.

## 2. Architectural commitments

The architecture adopts six commitments:

1. Evidence is retained independently of compressed representations.
2. Structural commonality and method applicability are separately organized.
3. Method and control candidates are qualified under explicit contracts.
4. Residuals initiate localized investigation rather than unconditional reconstruction.
5. Evolution is versioned and reversible where the affected state permits reversal.
6. Learning capability reinforcement is evaluated independently of the number of acquired methods.

These commitments are engineering requirements for the proposed MVP, not claims about all intelligent systems or biological cognition.

## 3. Complementary LLM and SI responsibilities

| Function | LLM contribution | Explicit SI contribution |
|---|---|---|
| Representation | Propose typed descriptions and abstractions | Bind CCC objects to observations and schemas |
| Decomposition | Suggest subproblems and alternative paths | Record dependencies and qualify problem admission |
| Method generation | Propose algorithms and compositions | Execute approved implementations and test contracts |
| Control | Suggest settings and applicability conditions | Resolve inheritance, constraints and authority |
| Diagnosis | Propose explanations and discriminating probes | Localize residuals and compare controlled evidence |
| Transfer | Suggest analogies and adaptation | Map contracts, preserve invariants and test target evidence |
| Accumulation | Retrieve and synthesize supplied knowledge | Maintain versioned registries and qualified associations |

A fluent explanation is not an executable method. An executable method is not necessarily qualified. A qualified method in one context is not automatically qualified in another. The architecture preserves these distinctions at every interface.

An LLM may be frozen throughout the MVP. Contextual access to newly acquired SI records can improve system behavior without changing model weights. Such improvement must be attributed to the integrated system unless a separate experiment establishes model-level learning.

## 4. Five logical intelligence planes

| Plane | Persistent organization | Primary responsibility |
|---|---|---|
| Object | Intra-curve CCC composition trees | Evidence-linked multi-granularity representation |
| Knowledge | CCC curve differential trees | Commonality, distinctions and family membership |
| Method | Normalization method dispatch trees | Applicability, execution and reusable methods |
| Control | Hierarchical Control CCC | Settings, constraints, inheritance and budgets |
| Diagnostic | Internal RDI records and diagnostic methods | Residual localization and directional guidance |

The planes are logical responsibilities, not necessarily separate services. A single relational database can implement the initial MVP. Typed links connect records across planes; many-to-many associations are allowed where supported by evidence. A dependency graph supports invalidation and recomputation.

CDE provides cross-plane state evolution through versioned deltas. The external meta-control authority defines hard constraints, experiment permissions, budgets and commit criteria. It is not an additional autonomous learning plane in the initial implementation.

## 5. CCC as a language-mediated computational interface

A CCC representation may connect a numerical trajectory, a structural sentence and a natural-language rendering. The interface must retain typed attributes, granularity, perspective, observation references and transformation provenance. UTN-compatible identifiers can help align vocabulary across components without implying that names alone establish equivalence.

A candidate method record may be represented as:

```yaml
method_id: mcn.method.align.event.v1
status: candidate
input_contract: typed_curve_segments
output_contract: aligned_structural_sequence
perspective: event_order
preconditions:
  - event_boundaries_observable
  - timestamps_available_as_of_decision
preserve:
  - event_order
  - raw_observation_references
  - unmatched_events
implementation_ref: pending
qualification_ref: pending
control_scope: market_curve_alignment
lineage: []
```

The LLM may propose this record. A validator must check the schema and references, and an authorized numerical executor must test an implementation. Missing fields are unresolved requirements, not permission to invent evidence.

## 6. Integrated operational and learning loops

The operational loop begins with a new observation, localizes candidate structural and method regions, resolves control settings, executes a method, and qualifies the output. A successful result may extend existing knowledge without creating a new learning problem.

The learning loop begins when a material residual remains. Internal RDI localizes candidate causes across planes, proposes controlled experiments, and distinguishes an ordinary execution failure from a potentially reusable capability gap. The latter may be admitted into the learning trigger graph.

```mermaid
flowchart TD
    A[Observation or learning task] --> B[Localize and dispatch]
    B --> C[Resolve Control CCC]
    C --> D[Execute and qualify]
    D --> E{Contract satisfied?}
    E -->|Yes| F[Preserve or extend qualified intelligence]
    E -->|No| G[Internal RDI]
    G --> H[LLM and SI candidate proposals]
    H --> I[Controlled delta experiments]
    I --> J{Qualified change?}
    J -->|Yes| K[CDE commit and dependency propagation]
    J -->|No| L[Reject, defer or retain residual]
    G --> M[Admit distinct learning problems]
    M --> B
    K --> F
    F --> N[Independent reinforcement evaluation]
```

All loops are subject to explicit termination conditions. Admission of a learning problem does not authorize execution of arbitrary generated code or modification of the governing contracts.

## 7. Bidirectional distillation and its boundaries

Implicit-to-explicit distillation converts proposed methods, distinctions and learning paths into typed, testable artifacts. Observable outputs and reproducible experiments are the evidence; a model's private internal reasoning is not required or presumed accessible.

Explicit-to-implicit assistance supplies qualified records, counterexamples, control contracts and diagnostic patterns to an LLM through retrieval or structured context. This can support better proposals without model training. A separate, optional training-based distillation experiment may update model parameters using authorized data and an independent evaluation protocol.

The two directions are asymmetric. A textual explanation may lose numerical details, and a structured record may omit useful contextual knowledge. Residuals from either translation can motivate improved interface methods. The original evidence must remain accessible.

## 8. Qualification and preservation

Two-Ways CCC is used here as a proposed bidirectional qualification discipline: verify that the common representation is supported by its constituent evidence, and test whether the proposed representation or method respects distinctions and counterexamples within its declared scope. It is not a guarantee of logical equivalence or lossless reconstruction.

For a candidate delta d applied to state S, define S' = apply(S,d). A commit requires:

- target acceptance tests pass;
- protected capability contracts remain satisfied;
- dependency and version checks pass;
- evidence and resource requirements are satisfied;
- rollback or an explicitly authorized recovery procedure exists.

The affected region is derived from dependency information, not merely physical proximity in a tree. If dependencies are uncertain, expand the test boundary or defer the change. Global reconstruction remains a legitimate fallback and comparison baseline.

## 9. Controlled endogenous proliferation

A learning process can generate candidate learning problems through decomposition, residual recognition, control, qualification and transfer. The trigger graph records parent problems, child problems, evidence, admission decisions and shared dependencies. A child with multiple parents is counted once in aggregate metrics.

The cohort-level proliferation coefficient is

$$k_{ML}=N_{new}/N_{processed}.$$

Here the numerator counts distinct admitted endogenous problems attributed to a defined parent cohort within a declared observation horizon; the denominator counts processed parents in that cohort. Report unresolved and deferred cases separately. The ratio is undefined for an empty cohort. It measures problem generation, not intelligence growth or a physical branching constant.

Control policies impose maximum depth, total experiment budget, duplicate detection, priority and stopping conditions. A learning problem may be deferred even if scientifically valuable. Negative results remain useful evidence but are not counted as qualified methods.

## 10. Learning capability reinforcement

The strongest hypothesis is that newly qualified intelligence can improve subsequent method acquisition. This must be distinguished from simply retrieving a previously solved task.

Let A0 be a frozen learning system and A1 its evolved counterpart. On matched held-out learning tasks T, measure qualified success Q, resource cost C, regression R and acquisition/maintenance cost H. Compare Q(A1,T) − Q(A0,T) and C(A1,T) − C(A0,T), while reporting H separately and in total lifecycle cost. Both systems receive equivalent task evidence and comparable budgets. Held-out tasks should require a new method or adaptation, not just direct replay.

A useful diagnostic method may reduce failed experiments, while a better control policy may reduce infeasible settings. Either may reinforce learning, but only independent evaluation can establish the effect. The term reinforcement here denotes capability improvement, not necessarily reinforcement learning in the conventional algorithmic sense.

## 11. Worked synthetic integration case

Consider three curves with four observed points each:

| Curve | X | Y |
|---|---|---|
| A | 0,1,2,3 | 100,102,101,104 |
| B | 0,2,4,6 | 200,204,202,208 |
| C | 0,1,2,3 | 100,102,99,104 |

For completed curves, the transformation x'=x/x_end and y'=100(y/y_start−1) yields identical normalized sequences for A and B: [0,2,1,4], with x'=[0,1/3,2/3,1]. C yields [0,2,−1,4]. Its maximum pointwise residual against A is 2 percentage points.

Suppose a declared contract requires maximum residual at most 1 percentage point and preservation of the intermediate decline. A and B qualify under this illustrative contract. C does not. A common direction sequence (rise, fall, rise) is insufficient to establish the same amplitude family.

Internal RDI proposes two hypotheses: the Y framing is inappropriate, or C belongs to a distinct amplitude subfamily. A candidate that suppresses the decline could reduce a numerical residual while violating event preservation. The alternative is to preserve the common direction skeleton and branch the amplitude family. Controlled experiments compare both proposals, with A and B as protected regression cases.

A new learning problem may then arise: how to select between skeleton-level and amplitude-level matching when the downstream task changes. This is a control-method learning problem, not merely another normalization parameter. A further problem may concern which residual probe best distinguishes framing failure from genuine family variation.

This example is hand-constructed. It demonstrates interfaces and arithmetic, not measured market performance. Completed-curve endpoint normalization is retrospective; online processing must use a causal anchor or a separately qualified prefix contract. No trading signal follows from the example.

## 12. Cross-domain Relay as qualified adaptation

A Relay transfers a candidate capability, its evidence, assumptions and unresolved residuals to a receiving domain. The receiving domain owns the qualification contract. Shared terminology is insufficient to establish shared semantics.

| Receiving research program | Candidate Relay | Required adaptation |
|---|---|---|
| MI-SESI | Curve families, event alignment, method dispatch | Chronological testing, intervention and market-specific constraints |
| TCI | Multi-granularity alignment and residual-driven branching | Spatial metrics, trajectory cross-sections and passage constraints |
| RDI | Internal localization and directional probes | Domain observation availability and diagnostic identifiability |
| DGML-IFL / MET | Trigger graphs and learning path reuse | Method novelty, qualification and transfer benchmarks |
| LMSI | Structural sentences and language-mediated proposals | Vocabulary grounding and semantic preservation |
| MSCWEA / CICWE | Candidate retrieval using encoded CCC objects | Metric distortion, evidence drill-down and perspective contracts |
| IBMT / GRMI | Imitation and rule growth | Rule applicability, counterexamples and controlled transfer |

The proposed Relays are research opportunities, not claims that these repositories already implement compatible APIs.

## 13. A Relay contract and example

```yaml
relay_id: mcn-to-tci-001
source_capability: multi_granularity_alignment
source_status: proposed
receiver: TCI
transferable:
  - variable_size_block_retrieval
  - residual_driven_drilldown
  - evidence_linked_alignment
nontransferable_without_review:
  - market_return_metric
  - completed_curve_time_normalization
receiver_requirements:
  - spatial_metric_contract
  - trajectory_order_preservation
  - cross_section_geometry_tests
qualification_status: pending
open_residuals:
  - topology_preservation_under_alignment
  - cost_of_cross_section_recomputation
```

For example, an alignment method that tolerates temporal stretching in market curves might be useful for trajectories traversed at different speeds. It must not erase geometric obstacles or violate spatial passage constraints. A TCI experiment should compare aligned cross-sections against observed trajectories and explicitly test counterexamples involving different routes with similar speed profiles. Failure may generate a new transfer-induced learning problem, whose resulting method may later Relay back to MCN-MLP if its applicability is independently established.

## 14. Integrated MVP implementation

Track A establishes operational feasibility: synthetic seed groups, elementary CCC extraction, composition, inter-curve alignment, family organization, dispatch and causal online updates. Track B establishes the learning research apparatus: residual records, diagnostic proposals, controlled experiments, trigger admission, reversible commits and independent reinforcement evaluation.

A minimal implementation can use a relational store for observations, CCC nodes, typed links, method versions, controls, diagnostics, experiment results and trigger edges. Numerical algorithms execute in a restricted runner; LLM proposals enter through schema validation. Each run records input snapshot, method and control versions, random seed where relevant, output, costs and qualification results. No live trading integration is required.

```text
process(task, snapshot, budget):
    candidates = localize_and_dispatch(task, snapshot)
    controls = resolve_controls(candidates, snapshot)
    result = execute_authorized(candidates, controls, budget)
    if qualify(result, task.contract):
        return preserve_or_extend(result)
    residual = record_residual(result)
    hypotheses = internal_rdi(residual, snapshot)
    proposals = validate_schema(propose(hypotheses))
    for proposal in bounded_schedule(proposals, budget):
        trial = sandbox_delta_experiment(snapshot, proposal)
        if qualify_delta(trial, protected_contracts):
            commit_versioned_delta(trial)
        else:
            retain_negative_evidence(trial)
    admit_distinct_learning_problems(residual, budget)
    return current_qualified_state_and_open_residuals
```

This is architectural pseudocode, not a complete implementation. Atomic commit, dependency invalidation, concurrency and external side effects require explicit engineering contracts.

## 15. Validation and ablation plan

| Experiment | Comparison | Primary outcome |
|---|---|---|
| A1 | Fixed normalization vs joint curve/method learning | Held-out fidelity and information preservation |
| A2 | Full rebuild vs localized update | Cost, correctness and regression |
| A3 | Flat registry vs differential dispatch | Retrieval recall and qualified selection cost |
| B1 | Fixed decomposition vs residual-triggered admission | Distinct actionable learning problems |
| B2 | SI-only vs LLM proposal plus SI qualification | Qualified acquisition per resource budget |
| B3 | LLM-only vs LLM–SI persistent registry | Reuse, evidence integrity and held-out learning |
| B4 | Frozen vs evolved diagnostic/control methods | Independent learning success and lifecycle cost |
| B5 | Direct transfer vs qualified Relay | Target-domain acceptance and negative transfer |

Use chronological splits for market data, frozen evaluation contracts, matched budgets, multiple seeds where stochasticity matters, and explicit failure accounting. Keep test labels and future observations unavailable to online decisions. For cross-domain tasks, hold out target cases during source method development. Report uncertainty and selection effects rather than only favorable examples.

## 16. Testable hypotheses and falsification

The following refinements connect to the program-level hypotheses; final identifiers should be reconciled in the research registry.

- **H12-integration:** LLM proposals combined with explicit qualification improve qualified method acquisition relative to matched single-component baselines. Failure to improve under comparable budgets weakens the claim.
- **H11-reinforcement:** Acquired diagnostic or control methods improve success or cost on independent new learning tasks without unacceptable regression. Direct replay alone does not support the hypothesis.
- **H09-preservation:** Dependency-aware reversible deltas preserve protected capabilities while reducing recomputation on suitable workloads. Frequent missed dependencies or higher lifecycle costs weaken the claim.
- **H12-relay:** Explicit transfer contracts reduce negative transfer relative to direct method reuse on target-domain tasks. A lack of improvement or excessive qualification overhead weakens the claim.

No hypothesis requires an assumption of inevitable recursive self-improvement. A null or negative result can identify the boundary of a proposed mechanism and guide subsequent research.

## 17. Open residuals and research governance

Important unresolved questions include the granularity of method identity, reliable discovery of missing intelligence, incomplete dependency graphs, nonstationary applicability, the cost of maintaining multiple branches, and the calibration of LLM proposals. Further work should compare the architecture with established hierarchical clustering, dynamic programming, configuration search, fault diagnosis, meta-learning, retrieval-augmented systems and continual learning. This paper does not establish research priority or a comprehensive related-work comparison.

The human–AI research process that produced the paper sequence may be recorded as a qualitative example of problem generation and collaborative abstraction. It is not evidence of autonomous method learning or model parameter evolution. Future experiments should record human interventions separately from automated triggers.

ASI-related implications remain speculative. The near-term objective is a bounded, auditable engineering system whose claimed capabilities can be independently tested.

## 18. Research navigation and collective learning Relay

- [Research foundations](MCN-MLP-001-Overview-and-Research-Foundations.md)
- [Joint curve and method learning](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md)
- [Structural control](MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [Internal RDI](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [Localized evolution](MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [Endogenous proliferation](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [Controlled reinforcement](MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md)
- [Implicit proliferation hypothesis](MCN-MLP-017-LLM-as-a-Potential-Pioneer-of-Implicit-Method-Learning-Proliferation.md)
- [Trigger graph protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Integrated lab](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md)
- [Bidirectional distillation](../extensions/EXT-008-Bidirectional-Distillation-of-Proliferation-Intelligence.md)
- [Proliferation metrics](../research/PROLIFERATION-METRICS.md)
- [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Relay invitation](../RELAY-INVITATION.md)

Related research entry points: [MI-SESI](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence), [RDI](https://github.com/sizhet/Residual-and-Directional-Intelligence), [DGML-IFL](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization), [LMSI](https://github.com/sizhet/Language-Mediated-Structural-Intelligence), and [CICWE](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding). Repository links are research navigation, not independent empirical evidence. Planned local links require release-time verification.

## 19. Conclusion

MCN-MLP begins with the concrete challenge of learning a common market curve and its generation method. It arrives at a broader research question: can a system organize the methods through which it acquires intelligence, discover further learning problems from its own residuals, and preserve qualified improvements so that future learning becomes more effective?

The proposed LLM–SI architecture provides a testable route rather than a proof. Language-mediated proposal intelligence, explicit structural organization, evidence qualification, control, diagnosis and reversible evolution have complementary responsibilities. Cross-domain Relay extends the research only when the receiving domain independently qualifies the transferred capability.

The next step is implementation and controlled validation, not unrestricted expansion of theoretical claims. A small successful closed loop with reproducible evidence is more valuable than a large unqualified inventory of methods.

> **Preserve acquired intelligence, localize new computation, qualify cross-domain transfer, and enable qualified intelligence to reinforce the acquisition of further intelligence.**
