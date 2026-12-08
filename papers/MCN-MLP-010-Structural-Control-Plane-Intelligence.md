# MCN-MLP-010 — Structural Control Plane Intelligence

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Specification-oriented research proposal; empirical validation pending.

![Hierarchical Control CCC Intelligence](../figures/Fig-010-Hierarchical-Control-CCC-Intelligence.png)

*Figure 010. Settings become scoped, evidence-bearing structural objects that can be retrieved, qualified, inherited, revised and branched. The architecture is proposed, not an experimentally established result.*

## Abstract

Market curve normalization requires more than a collection of transformation and alignment algorithms. Every computation depends on choices concerning framing, granularity, metrics, tolerances, candidate search, composition, evidence qualification and resource allocation. Conventional implementations frequently distribute these choices among configuration files, hyperparameters and procedural conditions. This paper proposes a Structural Control Plane in which such choices and their applicability conditions are organized as Control CCC objects. Control CCCs are associated with object structures, curve families, method families and diagnostic contexts through explicit, versioned relationships. Hierarchical inheritance enables reuse, while scoped overrides and cross-branch constraints accommodate local distinctions. Offline learning constructs initial control knowledge; online residuals motivate localized control revision or branching. Internal Residual and Directional Intelligence (RDI) and reversible CDE deltas support diagnosis and controlled evolution. The proposal treats control intelligence as a learnable structural capability rather than merely a parameter vector, while retaining a fixed external meta-control authority in the initial MVP. Its benefits over conventional configuration search and adaptive control remain testable hypotheses.

**Keywords:** Control CCC, settings intelligence, differential tree, method dispatch, structural control, RDI, CDE, method learning proliferation.

## 1. From computation settings to control intelligence

The preceding papers establish elementary CCCs, bottom-up composition, multi-granularity sequences, cross-curve learning and online growth. Each introduces decisions that are not determined by the input curve alone. For example, the same observed fluctuation may be merged under a coarse trend perspective but preserved under an event-sensitive perspective. A time-warping method may be acceptable for retrospective morphology comparison but inadmissible for a task requiring physical event timing.

The research question is whether these decisions can themselves become reusable knowledge. Instead of embedding a tolerance in an algorithm and repeatedly rediscovering its appropriate value, the system should represent the tolerance, its meaning, its scope, its supporting evidence and its known failure conditions together.

Three levels must be distinguished:

| Level | Learned or configured object | Example |
|---|---|---|
| Parameter setting | A value within a fixed method | Slope tolerance = 0.2 |
| Control policy | A context-dependent selection of settings | Use tighter tolerance around protected events |
| Structural control method | A procedure for discovering, qualifying and organizing policies | Localize failed merges and learn a new applicability branch |

The third level is particularly relevant to method learning. It does not imply that conventional hyperparameter optimization is inadequate; rather, it proposes a representation in which the products of optimization can be preserved, reused and subjected to further structural learning.

## 2. Five logical planes

The architecture separates responsibilities without requiring five independent services.

| Plane | Primary organization | Responsibility |
|---|---|---|
| Object | Intra-curve CCC Composition Tree | Observations, elementary CCCs, composite structures |
| Knowledge | CCC Curve Differential Tree | Cross-curve commonality and differentiation |
| Method | Normalization Method Dispatch Tree | Executable methods and applicability |
| Control | Control CCC hierarchy and constraint links | Settings, selection policies and qualification conditions |
| Diagnostic | Internal RDI records and diagnostic methods | Residual localization and proposed directions |

CDE supplies cross-plane reversible change management. A method call receives a resolved control context; it does not silently modify the authority under which it is qualified. A diagnostic result may propose a change to any plane, but proposal and acceptance are distinct operations.

The Control Plane is neither the sole source of intelligence nor a centralized controller that must execute every operation. A local CCC node may resolve a cached control context and execute locally, provided the relevant versions and constraints remain valid. Cross-plane dependencies determine when a local decision requires wider qualification.

## 3. Control CCC as a first-class object

Define a candidate Control CCC as

$$
K=(I,S,C,A,E,R,V).
$$

Here $I$ identifies the object and its semantic type; $S$ is the settings payload; $C$ is a set of constraints; $A$ specifies applicability; $E$ references qualification evidence; $R$ records residuals and known exclusions; and $V$ identifies the version and lineage. This tuple is a proposed representation, not a claim that all control knowledge is reducible to a fixed-length vector.

A setting must have a type, units where applicable, and an interpretation tied to a method contract. For instance, a slope tolerance measured in normalized amplitude per normalized time cannot be inherited unchanged into a method operating on dollars per second without a valid conversion. A missing value must not be confused with zero or an explicit prohibition.

Applicability may include task, perspective, observation availability, curve family, method version, market regime and granularity. Evidence should identify the evaluation dataset, split, metric, comparator and uncertainty. A policy that has only been tested on synthetic curves is not automatically qualified for live market use.

A Control CCC may contain other Control CCCs or reference shared control objects. Recursive representability permits organization at multiple granularities; it does not establish algebraic closure or guarantee that arbitrary settings combinations are feasible.

## 4. Settings families and semantic boundaries

| Family | Representative settings | Typical qualification concern |
|---|---|---|
| X framing | Clock, warp bound, anchor selection | Causality and event ordering |
| Y framing | Scale, reference, clipping policy | Amplitude information loss |
| Elementary CCC | Sampling, minimum interval, feature set | Noise and missing observations |
| Composition | Merge tolerance, grammar, protected boundaries | Chaining and structural loss |
| Alignment | Block size, gap cost, correspondence constraints | False matches and over-warping |
| Retrieval | Candidate budget, index granularity | Recall versus computational cost |
| Dispatch | Ranking, abstention, fallback | Applicability and uncertainty |
| Qualification | Residual bounds, evidence requirements | False acceptance and rejection |
| Evolution | Update budget, regression checks, rollback | Stability and preservation |

These families are illustrative rather than a mandatory taxonomy. UTN-compatible identifiers should distinguish a setting's semantic type from its local name. Settings with identical numerical values may have different meanings; conversely, settings with different values may implement the same policy under different units or perspectives.

Hard constraints, soft preferences and learned defaults must remain distinguishable. A resource preference may be traded against quality, whereas a causal data-access restriction cannot be relaxed merely because a candidate scores better.

## 5. Hierarchical organization and inheritance

A practical MVP can organize controls by a scoped hierarchy:

```text
Task: curve normalization
  Perspective: retrospective morphology
    Method family: piecewise structural alignment
      Curve family: rise-pause-rise
        Local context: protected event boundary
  Perspective: causal prefix recognition
    Method family: causal structural alignment
```

This is a control hierarchy, not a replacement for the curve differential tree or a universal SOS role taxonomy. Alternative organization perspectives may later coexist. Cross-links associate controls with methods and curve families without requiring their trees to share identical branching structures.

Let $K_0,\ldots,K_d$ be the applicable inheritance path for context $z$. The effective control is

$$
K_{eff}=\operatorname{Resolve}(K_0,\ldots,K_d,z).
$$

Resolution includes type checking, scope checking, permitted overrides and constraint evaluation. It is not a simple dictionary overwrite. A child may narrow an inherited applicability domain, add a constraint or override a designated default; it cannot weaken a non-overridable safety or evidence requirement. Conflicting constraints produce an explicit unresolved result, not an arbitrary winner.

A deterministic MVP should record the origin of every effective setting. If multiple equally applicable policies conflict and no qualified precedence exists, the system should abstain or invoke an authorized fallback. More sophisticated graph-based resolution is a future extension.

## 6. Control retrieval and dispatch

Control selection is itself a localization problem. Given an observation, task and candidate method, a coarse retrieval stage identifies relevant control families. A fine stage resolves their scope and evaluates constraints against the current evidence. This parallels the two-phase localization used for curve and method retrieval.

A useful call contract is

$$
(o,m,z,K_{eff})\rightarrow (y,q,r,e),
$$

where $o$ is the observation, $m$ the method, $z$ the context, $y$ the output, $q$ the qualification result, $r$ the residual and $e$ the execution evidence. The execution record references immutable method and control versions.

Method and control selection are coupled: a method may require a particular metric or framing, while a control policy may only be valid for certain method versions. Candidate pairs should therefore be qualified jointly rather than selecting each independently and assuming compatibility.

For feasible pairs, a proposed ranking criterion is

$$
J(m,K;z)=L_{struct}+\lambda_I L_{info}+\lambda_C C_{compute}+\lambda_S L_{instability}.
$$

Terms must be defined for the task and scaled appropriately. Hard constraints are checked before ranking. The weights are externally fixed in the MVP; learning them would introduce a further control-learning problem and require independent qualification.

## 7. Worked synthetic example: context-dependent merge settings

Consider four adjacent elementary intervals of unit duration with slopes 1.00, 1.18, 1.36 and 1.39. Their observed points can be constructed as $(0,0),(1,1),(2,2.18),(3,3.54),(4,4.93)$. Suppose a coarse trend policy permits merging a contiguous block only when the range of constituent slopes is at most 0.25.

The first two slopes have range 0.18 and qualify. Adding the third produces range 0.36 and fails. The last two slopes have range 0.03 and qualify. A greedy left-to-right policy thus yields two blocks, with average slopes 1.09 and 1.375. This is one feasible partition, not a proof of a globally optimal segmentation.

Now suppose a protected event occurs at time 1. Under an event-sensitive policy, a merge may not cross that boundary. The first interval must remain separate. The remaining three slopes have range 0.21 and can form one block, subject to other constraints. The two valid partitions express different task requirements, even though the observations are identical.

| Context | Effective constraints | Example partition |
|---|---|---|
| Coarse trend | Slope range <= 0.25 | [1,2], [3,4] |
| Event-sensitive | Same range; preserve boundary at t=1 | [1], [2,3,4] |
| Causal prefix | Same range; no future evidence | Provisional blocks updated as data arrive |

The event-sensitive branch inherits the common slope rule and adds a protected-boundary constraint. No global change to the default tolerance is required. If a future event-sensitive curve fails despite correct boundary preservation, the system should diagnose the failure before introducing another branch.

## 8. Candidate Control CCC record

```yaml
control_id: CTRL-COMPOSE-EVENT-001
version: 0.1.0
status: candidate
parent: CTRL-COMPOSE-TREND-001@0.1.0
scope:
  task: curve_normalization
  perspective: event_sensitive
  method: adjacent_slope_merge@0.1.0
settings:
  slope_range_max:
    value: 0.25
    unit: normalized_y_per_normalized_x
    origin: inherited
constraints:
  - id: preserve_protected_event_boundary
    severity: hard
    overridable: false
  - id: preserve_constituent_evidence
    severity: hard
    overridable: false
qualification:
  status: unvalidated
  evidence_refs: []
  required_tests:
    - synthetic_boundary_preservation
    - chronological_holdout
residuals: []
lineage:
  change_type: scoped_branch
  rollback_ref: CTRL-COMPOSE-TREND-001@0.1.0
```

The record is illustrative and should be refined in SPEC-008. The rollback reference identifies the previous control state; it does not authorize using the parent policy when doing so would violate a protected event constraint. In that case, rollback must restore a feasible prior state or abstain.

## 9. Offline construction and online in-situ growth

Offline control construction begins with explicit expert defaults, baseline configurations and synthetic test cases. Candidate settings are evaluated on training and validation partitions. Their scope and failure evidence are stored with the resulting control records. Related policies may be grouped by shared constraints and differentiated by residuals.

Online execution retrieves an existing qualified policy when possible. A new observation does not automatically justify a new policy. The system first distinguishes ordinary data growth from a persistent or consequential control residual. Provisional candidates may be evaluated in shadow mode, without altering the production policy.

When a control revision is justified, the affected scope is localized, a candidate delta is proposed, and regression tests cover both the changed branch and dependent consumers. Accepted deltas propagate through explicit dependency links. Unaffected branches retain their versions. A global rebuild remains available when dependency reach is extensive or localization is unreliable.

## 10. Internal RDI and diagnostic control learning

A normalization failure may arise from framing, missing observations, composition, alignment, method selection or control settings. Increasing a tolerance indiscriminately can conceal rather than solve the failure. Internal RDI asks what is missing and which next experiment can distinguish plausible explanations.

A diagnostic record can reference the observed failure, executed method, effective control, residual, localized candidate causes, proposed delta and evidence. For example, an unexpected merge may result from an incorrect event detector rather than an excessive slope tolerance. A controlled experiment should vary the relevant factor while preserving other conditions, then compare residuals and regressions.

Localization is not causal proof. Multiple settings may interact, and a local intervention may improve an outcome for reasons unrelated to the hypothesized cause. Factorial or other controlled comparisons may be required. Unresolved explanations remain explicit residuals rather than being converted into validated rules.

## 11. Control closure and cross-branch constraints

Control decisions interact. A minimum block duration may conflict with protected boundaries; a causal prefix policy may prohibit a retrospective scale estimate; a retrieval budget may prevent the required qualification coverage. The effective control must be checked as a whole.

The next paper distinguishes constraint closure, composition closure, inheritance closure and learning feedback. Here the immediate requirement is that resolving a policy yields either a feasible effective control or an explicit conflict record. Cross-branch constraints may require a dependency graph in addition to the hierarchy.

Closure is not assumed to guarantee existence, uniqueness, termination or optimality. The MVP should bound resolution and return a diagnostic residual when no feasible policy is found. Search-space reduction is beneficial only if it does not remove valid alternatives beyond an explicitly accepted approximation policy.

## 12. Reversible evolution and preservation

A CDE control delta should identify its base version, affected scope, changed settings or constraints, evidence, dependency impact and rollback procedure. A local branch is preferable to global replacement when evidence supports only a narrow applicability distinction. Conversely, repeatedly creating nearly identical branches can produce fragmentation; consolidation requires its own qualification.

An immutable execution history preserves the control context under which earlier results were generated. Re-evaluation under a newer policy produces a new result rather than rewriting historical evidence. This is essential for reproducibility and for detecting regressions.

## 13. Control-induced method learning proliferation

A control residual can generate a new learning problem: discover a metric, learn a tolerance policy, infer a protected boundary, improve candidate selection or learn a diagnostic procedure. A successfully qualified solution may improve subsequent learning, for example by reducing the number of irrelevant configurations evaluated.

The proposed proliferation mechanism is therefore not simply the multiplication of settings. It is the generation of distinct, actionable learning problems and the accumulation of qualified reusable methods. Each trigger should record its parent problem, residual evidence, proposed objective, novelty check and resource budget. Duplicate or circular triggers should be suppressed. An unresolved trigger may be deferred rather than expanded indefinitely.

The hypothesis is that structural control knowledge can reinforce later method learning. Neither exponential capability growth nor autonomous self-improvement is established by this architecture.

## 14. Candidate MVP algorithm

```text
resolve_and_execute(observation, task, method_candidates):
    snapshot = read_versioned_state()
    pairs = retrieve_method_control_pairs(observation, task, snapshot)
    feasible = []
    for method, control in bounded(pairs):
        effective = resolve_inheritance(control, task, observation)
        if effective.conflict or not compatible(method, effective):
            record_conflict(method, control, effective)
            continue
        if not check_hard_constraints(effective, observation):
            continue
        feasible.append((method, effective))
    if not feasible:
        return authorized_fallback_or_abstention()
    result = evaluate_and_qualify(feasible, observation, task)
    persist_execution_evidence(result, snapshot)
    if actionable_residual(result):
        enqueue_bounded_RDI_problem(result)
    return result
```

The evaluation stage must respect causal availability and resource limits. Candidate experiments must not be confused with production execution. Acceptance of a control delta is a separate, externally authorized transaction in the initial MVP.

## 15. Validation design and research hypotheses

| Experiment | Comparator | Primary measurements |
|---|---|---|
| Scoped inheritance | Flat configuration | Reuse, conflict rate, resolution overhead |
| Context-dependent control | Single global settings vector | Structural loss, protected-event retention |
| Joint dispatch | Independent method and settings selection | Infeasible calls, qualified output rate |
| Local revision | Full configuration re-optimization | Trials, wall time, regression rate |
| Constraint resolution | Unconstrained candidate search | Feasible coverage, rejected candidates |
| Diagnostic learning | Undirected parameter tuning | Localization accuracy, intervention cost |
| Proliferation | Fixed learning task decomposition | Distinct qualified triggers, later learning cost |

Use matched compute budgets, identical data availability and chronological holdouts. Synthetic cases provide known injected faults; real historical market data tests robustness but does not automatically supply causal ground truth. Report uncertainty, negative results and the cost of maintaining control structures. Compare against conventional configuration management, adaptive policies and hyperparameter optimization, not merely a weak static baseline.

- **H06a:** Scoped Control CCC reuse reduces configuration trials at matched qualification quality relative to independent per-task search.
- **H06b:** Context-sensitive control branches improve protected-structure retention relative to a single global policy under comparable information-loss budgets.
- **H07a:** Explicit constraint resolution reduces infeasible calls without reducing feasible candidate coverage on enumerable test cases.
- **H11d:** Control residuals generate distinct qualified learning problems beyond a fixed decomposition, with measurable reuse or learning-cost benefits.

These refine the overview hypotheses and remain unvalidated. Failure to outperform baselines is informative and may justify a simpler control architecture.

## 16. Engineering boundaries and open questions

The MVP assumes a fixed external meta-control authority governing hard constraints, resource budgets, acceptance criteria and rollback. It does not recursively learn its own ultimate authorization rules. Control settings are versioned, evidence is retained, and online access to future observations is prohibited. No trading profitability claim follows from normalization quality.

Open questions include how to choose the organization perspective, when to split or consolidate control branches, how to represent interacting constraints efficiently, and whether the overhead of maintaining structural control knowledge is justified by reuse. The distinction between a useful new control method and a merely renamed configuration must be operationalized in the proliferation metrics.

## 17. Repository connections and relay

- [MCN-MLP-009 — Differential Organization and Normalization Method Dispatch](MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md)
- [MCN-MLP-011 — Control Closure and Residual-Driven Settings Learning](MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [MCN-MLP-012 — Internal RDI and Cross-Plane Fault Localization](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [SPEC-008 — Control CCC and Hierarchical Settings Schema](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-009 — Control Closure and Meta-Control Protocol](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [EX-008 — Hierarchical Control CCC Learning Lab](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md)
- [EXT-003 — Multi-Plane Control Intelligence and Settings Ecology](../extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

These are planned repository-relative references. Related research directions include RDI for diagnosis, DGML-IFL for growing method learning, and CDE for reversible structural evolution. Their integration is a research proposal rather than an established interoperability result.

## 18. Conclusion

Structural Control Plane Intelligence makes the conditions of computation explicit objects of structural organization and method learning. Its central contribution is not another configuration hierarchy in isolation, but the proposed integration of scoped control knowledge, method dispatch, evidence qualification, internal diagnosis and reversible evolution. The architecture should earn its complexity through controlled experiments demonstrating reuse, reliability and improved learning efficiency.

> **Learn not only how to compute, but when, where, under which conditions, and with which qualified settings to compute — and preserve the evidence that makes those decisions reusable.**
