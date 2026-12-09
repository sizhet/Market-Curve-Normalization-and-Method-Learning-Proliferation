# MCN-MLP-009 — Differential Organization and Normalization Method Dispatch

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Specification-oriented research proposal; empirical validation pending.

![Differential organization of CCC curve families and normalization method dispatch](../figures/Fig-009-CCC-Curve-Families-and-Method-Dispatch-Trees.png)

## Abstract

Problem 1A of MCN-MLP concerns the joint learning of a CCC Curve and its generation method from a qualified seed population. Problem 1B concerns the organization of a much larger curve population into reusable structural knowledge and callable normalization methods. This paper proposes two coupled but non-identical organizational structures: a CCC Curve Differential Tree and a Normalization Method Dispatch Tree. The former organizes commonalities and residual distinctions among curves; the latter organizes the applicability, selection, execution, and evolution of normalization methods. Their association is a versioned, evidence-qualified many-to-many relation rather than an assumed correspondence between tree nodes. Multi-granularity CCC sequences, variable-size block retrieval, Two-Ways CCC qualification, hierarchical Control CCC, Internal RDI, and reversible CDE deltas provide the proposed computational foundations. The resulting architecture is intended to preserve acquired intelligence while localizing new computation and enabling qualified residuals to initiate further method learning. The architecture is a research hypothesis, not an established performance result or a claim of market predictability.

## 1. From seed learning to population intelligence

The preceding papers develop X-Y framing, elementary CCC construction, homogeneous merging, heterogeneous composition, multi-granularity alignment, and online in-situ growth. These capabilities establish the local computational vocabulary needed for population-scale learning.

Problem 1A produces a qualified learning record:

$$L=(C^*,M^*,Q^*,R^*)$$

where C* is a common structural curve representation, M* its candidate generation method, Q* the qualification evidence, and R* the unresolved residuals. A common curve may be a structural skeleton, a channel, or a family of admissible realizations rather than a pointwise mean.

Problem 1B asks how a population of such records can become an organized intelligence system. It must answer both: Which acquired curve knowledge is relevant to a new observation? Which acquired method should be called, under what settings, and with what evidence of applicability?

A flat collection of templates answers neither question adequately at scale. A flat collection of methods also fails to represent shared prerequisites, exceptions, or inherited control settings. Differential organization is proposed as a means of exposing these distinctions explicitly.

## 2. Three distinct organizational responsibilities

| Organization | Unit of organization | Principal responsibility |
|---|---|---|
| Intra-Curve Composition Tree | Elementary and composite CCC | Represent the structure of one observed curve |
| CCC Curve Differential Tree | Qualified curve families | Organize inter-curve commonality and residual differences |
| Normalization Method Dispatch Tree | Callable methods and applicability conditions | Retrieve, select, qualify, and evolve methods |

The first tree is an object-level composition structure. The second is a knowledge-level organization. The third is a method-level organization. Confusing them would make a change in an individual observation unnecessarily equivalent to a change in a family definition or executable method.

A family may admit several methods. A method may serve several families. A new observation may be represented in several perspectives, and an ambiguous observation may retain multiple candidate memberships until additional evidence arrives.

A tree is the primary MVP indexing structure, not a claim that all relations are inherently hierarchical. Cross-links, alternative perspectives, and shared method components may form a graph. Cycles in references must not become uncontrolled recursive execution.

## 3. CCC Curve Differential Tree

A curve family node represents qualified commonality at a declared perspective and granularity. Its children express additional distinctions that matter to that perspective. A candidate node contains:

- A stable identifier, version, parent reference, and perspective identifier.
- A common CCC skeleton or admissible structural channel.
- Supporting observations and their provenance.
- Membership conditions, boundary cases, and counterexamples.
- Child distinctions, unresolved residuals, and confidence evidence.
- References to compatible methods, not embedded assumptions about a unique method.

For a candidate family F and observation O, qualification is a contextual operation Q(O,F,P,G), where P denotes perspective and G granularity. Its result is accepted, rejected, or unresolved, accompanied by evidence. A numerical distance can prioritize retrieval but cannot alone establish structural equivalence.

A parent family may express Rise–Fall, while children distinguish a sharp reversal, a plateau-mediated reversal, and a reversal interrupted by an event. These distinctions need not be equally important for every task. A duration-sensitive perspective may branch differently from an event-order perspective.

Parent membership is not automatically inherited from a child unless the child contract entails the parent contract. Conversely, membership in a parent does not imply membership in any particular child.

## 4. Differential organization of a large population

Offline construction begins with qualified seed groups, not with a requirement to partition all observations into mutually exclusive clusters. Each seed is processed using the same evidence and framing contracts used in Problem 1A.

A candidate group is formed through coarse retrieval and finer structural alignment. The group commonality is then qualified against all members or a declared evidence policy. Pairwise proximity is insufficient: chains of locally similar curves can violate a global family constraint.

The organization process can proceed as follows:

1. Construct elementary and composite CCC sequences for each observation.
2. Retrieve candidate groups using coarse structural descriptors and variable-size block indexes.
3. Align candidate sequences at compatible granularities.
4. Jointly propose a common representation and generation method.
5. Qualify the commonality, transformation, and preserved distinctions.
6. Insert a qualified family or update an existing family through a reversible delta.
7. Retain rejected and unresolved cases as evidence for later branching or method learning.

An unassigned observation is not necessarily noise. It may indicate an inadequate perspective, missing representation, insufficient evidence, or a genuinely different family. Internal RDI is used to distinguish these possibilities before proposing a structural change.

For large populations, approximate retrieval may reduce candidate comparisons. Its recall must be measured against exhaustive or high-recall reference retrieval on tractable subsets. No sublinear end-to-end complexity is assumed.

## 5. Normalization Method Dispatch Tree

A dispatch node represents a callable capability or a shared applicability condition. A method record includes its input contract, transformation operations, settings, output contract, qualification procedure, resource cost, evidence, and known failure conditions.

Separate individual normalization from group construction:

$$N_\theta(O) \rightarrow (Z,E_N,R_N)$$

$$A_\phi(\{Z_i\}) \rightarrow (C^*,E_A,R_A)$$

N transforms an individual observation into a framed structural representation Z. A constructs a common representation from a group of such observations. E and R denote evidence and residuals. The composite generation method M includes both operations where required, together with alignment and qualification.

The dispatch hierarchy may organize methods by input availability, structural prerequisites, framing operations, alignment capabilities, and resource requirements. A shared parent can represent a method family, while children represent specialized callable variants. A parent method need not itself be executable.

An illustrative organization is:

```text
Normalization Dispatch
  Relative-amplitude framing
    Affine time alignment
    Event-anchored time alignment
  Volatility-aware framing
    Causal rolling-scale alignment
  Multi-granularity structural alignment
    Ordered block alignment
    Event-preserving block alignment
```

This is a candidate indexing perspective, not a mandatory taxonomy. Some methods combine capabilities across branches. A method composition graph may therefore supplement the dispatch tree.

## 6. Coupling curve families and methods

Let F be the set of versioned curve families and M the set of versioned methods. Define a relation B contained in F × M × K, where K denotes an applicability context, including perspective, granularity, observation availability, settings, and task requirements.

Each edge records qualification status, evidence, limitations, cost, and validity interval. It is not a permanent assertion that a method works for every member of a family.

| Curve family | Method | Context and status |
|---|---|---|
| Rise–Fall | Affine alignment | Candidate for complete observations with stable landmarks |
| Rise–Fall | Event-anchored alignment | Candidate when reversal timing differs |
| Rise–Plateau–Fall | Event-anchored alignment | Candidate when plateau boundaries are observable |
| Rise–Plateau–Fall | Event-preserving block alignment | Candidate when duration or event distinctions must remain explicit |

The table illustrates many-to-many associations; it is not experimental evidence. A method may fail for a family under a new setting or observation regime. A family may remain stable while its preferred method changes.

Reverse lookup is equally important. Given a method failure, the system should identify affected family associations and qualification records rather than invalidate every family or every use of the method.

## 7. Two-phase localization and dispatch

Phase 1 retrieves plausible curve families and methods using inexpensive descriptors, existing memberships, and control constraints. Phase 2 drills into the relevant CCC blocks, evidence, and applicability conditions.

The system must distinguish retrieval confidence, family membership confidence, and method qualification. A high retrieval score is not evidence that a transformation preserves task-relevant structure.

A proposed selection objective for feasible candidates is:

$$J(m)=w_d D_m+w_l L_m+w_c C_m+w_s S_m$$

D denotes structural discrepancy, L information loss, C computational cost, and S instability across qualified perturbations. The terms must be defined and scaled under the declared perspective. Weights are control settings, not universal constants. Hard constraints are applied before ranking; an inexpensive method cannot compensate for a forbidden information loss.

The method may be executed on a bounded trial region. If qualification fails, the dispatcher can test another candidate, request evidence, or return unresolved. The best available score does not imply an acceptable result.

### 7.1 Compressed structural sentences as Head Search Expressions

Preserve anchor-centered P, V and C words and compress intervening filler words to construct a coarse-grained Head Search Expression. For example, `P – F – V – F – C` may retrieve a broad structural family, while `P2 – F – V7 – F – C3` refines the search through qualified subtype organization. Each word family can itself be differentially organized, enabling localization both across sentences and within words.

Phase I uses compact heads, typed sequence matching and differential-tree organization to retrieve plausible curve families and associated normalization methods. Approximate matching and alternative branches may be required for uncertain, missing or additional anchors. Phase II invokes specialized Similarity, Distance, Scoring and Decision Plugins to compare anchor correspondence, numerical attributes, internal structure, filler details and retained evidence. Family membership, method applicability and result qualification remain separate predicates.

Head equality is not curve equivalence. Compression may conceal relevant differences; filler drill-down and residual-driven refinement must remain available. Retrieval recall, cost, granularity selection and plugin dispatch are research and method learning targets, not established performance improvements.

## 8. Two-Ways CCC qualification

Forward qualification asks whether the method maps the observation to the claimed common representation within declared tolerances. Reverse qualification asks whether the representation, transformation record, and retained evidence support the claimed correspondence to the observation, including distinctions that must not disappear.

Reverse qualification does not require every normalization to be mathematically invertible. A lossy representation may be acceptable for a declared task if the loss is explicit and original evidence remains accessible. It is unacceptable to claim reconstruction from a representation that lacks the necessary information.

Negative cases include missing events, reordered landmarks, forbidden temporal distortion, unsupported extrapolation, and violations of online information availability. Qualification must record both passed and failed tests, not merely a scalar confidence score.

## 9. Worked synthetic example

Consider four complete curves sampled at equally spaced integer times:

| Curve | Values | Structural description |
|---|---|---|
| A | 100, 102, 104, 102, 100 | Rise–Fall |
| B | 50, 51, 52, 51, 50 | Rise–Fall |
| C | 100, 102, 104, 104, 102, 100 | Rise–Plateau–Fall |
| D | 100, 102, 104, 102, 100 | Rise–Fall with an independently recorded event at the peak |

For complete observations, use the illustrative amplitude transform z=(y−y0)/(ymax−y0). A and B both become [0, 0.5, 1, 0.5, 0]. C becomes [0, 0.5, 1, 1, 0.5, 0]. D has the same numerical representation as A but retains its event annotation. The transform is undefined for zero range and must have an explicit rejection or alternative policy.

A and B can share a numerical skeleton under relative-amplitude framing. C can share a broader rise/reversal/fall family if plateau distinctions are retained as a child feature. D may share the numerical family but must remain distinct in an event-sensitive perspective. Numerical equality is not sufficient to merge the event-bearing and event-free structural sentences.

A fixed resampling method may blur C's plateau. An event-anchored block method can instead preserve its two plateau boundaries. Both are candidates requiring qualification. D requires an event-preserving representation even if its numerical transformation is identical to A's.

This example demonstrates why method families and curve families cannot be identified with one another. It also illustrates a causal limitation: the complete-curve maximum is not available at the start of an online curve. A prefix-based scale or an externally fixed scale would be a different method, with separate qualification and versioning.

## 10. Candidate dispatch record

```yaml
association_id: assoc-demo-001
version: 1
curve_family_ref: rise-fall@1
method_ref: relative-amplitude-affine@1
perspective_ref: numerical-shape@1
context:
  observation_mode: complete_offline
  granularity: structural_block
  required_channels: [value, time]
  event_preservation: required_if_present
control_ref: normalization-control@1
qualification:
  status: candidate
  forward_test: normalized_shape_agreement
  reverse_test: retained_scale_and_event_evidence
  evidence_refs: [synthetic-A, synthetic-B]
  counterexample_refs: []
limitations:
  - nonzero_amplitude_required
  - complete_curve_maximum_not_online_available
fallback_refs: [event-preserving-block@1]
```

This is an illustrative schema, not a normative serialization. SPEC-007 defines the intended contract. Identifiers and versions must resolve to actual records in an implementation. Evidence references must be immutable or content-addressed where practical.

## 11. Dispatch and growth algorithm

```text
DISPATCH(observation, perspective, budget):
    candidates = coarse_retrieve(observation, perspective)
    candidates = filter_by_control_and_availability(candidates)
    for candidate in rank(candidates):
        if budget.exhausted(): break
        trial = execute_bounded(candidate.method, observation)
        q = two_ways_qualify(trial, candidate.family, perspective)
        record_trial(candidate, q)
        if q.accepted and control_allows_commit(q):
            return qualified_result(trial, q)
        collect_residual(q)
    return unresolved_result_with_diagnostic_request()

GROW(residual, snapshot):
    diagnosis = internal_RDI(residual, snapshot)
    proposals = propose_local_deltas(diagnosis)
    for delta in bounded(proposals):
        result = controlled_experiment(delta, snapshot)
        if qualifies(result) and regression_passes(result):
            commit_versioned_delta(delta)
            propagate_affected_dependencies(delta)
            return updated_snapshot()
    return retain_residual_without_commit()
```

Dispatch and growth are separated so that normal execution does not silently mutate acquired methods. The MVP uses explicit approval policies for promotion and fixed external meta-control. Failed trials are retained subject to storage and privacy policies.

## 12. Online in-situ organization

Offline construction builds initial indexes and qualified method associations. Online processing localizes new observations against the current snapshot. Routine append operations may change an object composition tree without changing a family or method definition.

A new family membership may update support evidence. A persistent mismatch may justify a new family branch. A method-specific failure may justify revising an applicability edge or branching a method while preserving the family definition. These are distinct delta types.

Bottom-up propagation updates affected ancestors and cross-links using dependency records. Global constraints or broad regime changes may require wider requalification or rebuilding. Locality is an optimization subject to correctness, not an invariant of all updates.

Chronological snapshots must retain the method and control versions available at each decision time. Future observations cannot be used to retrospectively improve an online evaluation without labeling the result as retrospective.

## 13. Control CCC and Internal RDI

The Control Plane supplies scoped settings, applicability constraints, evidence requirements, budgets, and promotion policies. A family-level setting may constrain a method call, but conflicting inherited settings require explicit resolution rather than silent override.

Internal RDI diagnoses failures across the object, knowledge, method, control, and diagnostic planes. Typical questions are:

| Residual | Candidate localization | Candidate response |
|---|---|---|
| Relevant family not retrieved | Index or perspective | Improve retrieval or add perspective |
| Family found but alignment fails | Method or representation | Test a specialized alignment |
| Important event disappears | Framing or qualification | Preserve event channel and revise tests |
| Valid candidate rejected | Control settings | Test scoped control revision |
| Repeated ambiguous diagnosis | Diagnostic capability | Learn a more discriminating diagnostic method |

These are hypotheses for localization, not established causal explanations. Controlled delta experiments must distinguish competing causes. CDE supports reversible changes, dependency-aware regression checks, and branch preservation.

## 14. Dispatch-induced method learning proliferation

A dispatch residual can generate a new learning problem: a missing retrieval method, a more discriminating family definition, a specialized normalization method, a better control setting, or a diagnostic procedure. The newly qualified method can then improve subsequent learning and dispatch.

This is the proposed endogenous Method Learning Proliferation mechanism. A trigger record should link the original task, observed residual, proposed learning problem, evidence, budget, and eventual outcome. Repeated rediscovery of an equivalent problem should be deduplicated. Unqualified suggestions must not be counted as acquired intelligence.

LLMs may propose structural descriptions, alternative methods, or diagnostic hypotheses. Numerical and SI qualification remain necessary. Persistent acquisition requires explicit storage and validation; inference-time proposals alone do not establish parameter learning or durable capability growth.

## 15. MVP validation design

Use synthetic families with known transformations, then chronologically partitioned historical observations. Fit framing settings, family definitions, and dispatch rules on training data only. Use validation for selection and a held-out test for final comparison. Overlapping market windows should be separated or purged where necessary to prevent leakage.

| Experiment | Baseline | Primary measures |
|---|---|---|
| Family retrieval | Flat descriptor search | Recall@k, candidate count, latency |
| Structural organization | Hierarchical clustering with fixed distance | Membership precision/recall on synthetic labels, residual retention |
| Method dispatch | Single fixed normalization | Qualification rate, information loss, cost |
| Coupled organization | Independent family and method indexes without qualified links | Correct dispatch, failed trials, reuse |
| Online growth | Periodic full rebuild | Update cost, regression rate, agreement with reference rebuild |
| Diagnostic evolution | Global retuning or fixed failure rules | Localization accuracy on injected faults, recovery cost |
| Proliferation | Fixed decomposition with matched budget | Distinct qualified new problems, reusable methods, later-task improvement |

Report uncertainty across seeds and regimes, including failures and unresolved cases. Count the cost of index construction, evidence storage, qualification, and maintenance. Compare matched resource budgets. Real market data may lack ground-truth structural families; use declared expert labels or task-specific tests with their limitations disclosed. No trading profitability claim follows from normalization quality.

## 16. Testable hypotheses and open residuals

The following are proposed refinements of the program-level hypotheses, not validated results:

- **H05c:** Qualified many-to-many family–method associations improve method reuse or reduce failed dispatch trials relative to independent indexes under matched evidence and compute budgets.
- **H05d:** Differential organization with retained residuals improves recognition of structurally meaningful exceptions relative to fixed exclusive clustering, without unacceptable loss of retrieval efficiency.
- **H04d:** Dependency-aware online updates reduce median update cost relative to full rebuilding while satisfying declared consistency and regression criteria.
- **H11c:** Dispatch residuals yield distinct, actionable learning problems beyond a fixed task decomposition, and some resulting qualified methods improve subsequent dispatch on held-out tasks.

Open residuals include perspective selection, family overlap, branch proliferation, calibration of qualification evidence, method composition, cross-link maintenance, and the treatment of nonstationary populations. A negative result may indicate that a simpler flat index or fixed method is preferable for a particular task. The architecture should permit that outcome.

## 17. Repository interfaces and relay

This paper builds on [MCN-MLP-002](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md), [MCN-MLP-007](MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md), and [MCN-MLP-008](MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md).

Implementation contracts are in [SPEC-005](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md), [SPEC-007](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md), [SPEC-008](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md), and [SPEC-011](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md). The principal laboratory is [EX-007](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md).

The next paper, [MCN-MLP-010](MCN-MLP-010-Structural-Control-Plane-Intelligence.md), develops the Control Plane required to govern this architecture. [MCN-MLP-012](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md) and [MCN-MLP-015](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md) develop diagnostic localization and endogenous proliferation respectively. Cross-domain relay to trajectory channel intelligence and residual-directional intelligence is proposed, subject to domain-specific qualification.

## 18. Conclusion

Population-scale normalization is not simply the repeated application of one transformation. It is a joint organizational problem involving observations, common structural representations, callable methods, control settings, and evidence. The proposed dual-tree architecture separates what is structurally common from how that commonality is generated, while preserving qualified associations between the two. This separation allows each form of intelligence to evolve at its appropriate location and granularity.

**Organize curve commonality, organize method applicability, qualify their associations, and let residuals guide the growth of reusable intelligence.**
