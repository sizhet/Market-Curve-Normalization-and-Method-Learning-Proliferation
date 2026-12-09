# SPEC-008 — Control CCC and Hierarchical Settings Schema

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and validation pending

![Hierarchical Control CCC Intelligence](../figures/Fig-010-Hierarchical-Control-CCC-Intelligence.png)

## 1. Purpose and scope

This specification defines the logical objects and interfaces through which control intelligence is represented, organized, resolved, qualified, and evolved in MCN-MLP. It treats settings as potentially learnable structural objects rather than exclusively as constants embedded in executable methods.

The immediate application is market curve normalization: selecting framing policies, merge tolerances, alignment constraints, family membership criteria, dispatch policies, and online update limits. The broader research question is whether qualified control intelligence can be accumulated and reused to improve subsequent method learning.

The specification complements SPEC-001 through SPEC-007. It defines the representation and resolution of control objects; SPEC-009 will address closure computation and meta-control in greater depth. It does not establish that learned settings outperform conventional configuration or optimization approaches.

The terms MUST, SHOULD, and MAY designate proposed conformance requirements, recommendations, and optional extensions respectively.

## 2. Separation of method and control intelligence

A method specifies a computation. A control object specifies conditions under which that computation may be selected, executed, evaluated, or evolved. A fitted state contains data-dependent values produced by fitting a method. These objects MUST remain distinguishable even when stored together physically.

| Object | Responsibility | Example |
|---|---|---|
| Method definition | Executable transformation or algorithm | Endpoint chord construction |
| Fitted state | Values estimated from a particular training snapshot | Fitted mean and variance |
| Setting | Configurable execution or evaluation value | Maximum slope spread |
| Constraint | Predicate restricting permissible behavior | No future observations |
| Selection policy | Rule for ranking admissible candidates | Lowest qualified execution cost |
| Control CCC | Qualified grouping of control assertions under a declared scope | Online merge policy for a curve family |
| Meta-control | Authority and rules governing control evolution | Maximum trial budget and approval policy |

A numerical value is not necessarily a setting: the slope computed from a curve is an observation-derived attribute, whereas a permitted slope difference is a setting. A learned threshold is not necessarily a new executable method. Learning a procedure that selects thresholds across contexts may, however, produce a reusable control method.

## 3. Control CCC logical model

Define a Control CCC as

$$K=(S,C,A,E,R,V),$$

where $S$ is a typed setting collection, $C$ is a constraint collection, $A$ is an applicability predicate, $E$ is qualification evidence, $R$ is unresolved residual information, and $V$ is version and lineage information.

A Control CCC is a context-dependent commonality of control assertions. Its commonality MUST be justified by the intended perspective, scope, and evidence; grouping several settings does not automatically establish their validity.

Each object MUST declare its identifier, version, owner or authority, perspective, computational purpose, target method or capability, scope, qualification status, and evidence references. It MUST distinguish assertions directly declared at the node from effective assertions obtained through inheritance.

Qualification status SHOULD distinguish DRAFT, CANDIDATE, QUALIFIED, SUSPENDED, and RETIRED. A qualified object is qualified only within its declared applicability and evidence contract. Suspension prevents new dispatch without destroying historical reproducibility.

## 4. Typed setting and constraint schema

Each setting definition MUST declare a stable semantic identifier (UTN-compatible), value type, unit or dimension, permitted domain, merge semantics, and required qualification policy. Units and coordinate frames are part of semantic identity for comparison purposes.

```yaml
setting_definition:
  utn: mcn.merge.max_slope_spread
  version: 1
  value_type: decimal
  unit: normalized_y_per_normalized_x
  frame_contract: frame.fixed.v1
  domain: {min: 0, max: 1}
  resolution: 0.001
  inheritance: replace_with_authorization
  qualification_required: true
  missing_policy: abstain
```

A constraint MUST identify its evaluator, inputs, evaluation phase, hardness, and behavior on missing evidence. Hard constraints MUST NOT be silently converted into preferences. A soft objective can rank candidates only after mandatory constraints pass.

```yaml
constraint:
  id: causal-observation-cutoff
  evaluator: causal_cutoff.v1
  hardness: hard
  phase: pre_execution
  required_inputs: [availability_time, decision_time]
  unknown_policy: block
  authority: root-meta-policy.v1
  inheritable: true
  override_policy: forbidden
```

The MVP SHOULD support deterministic typed predicates and declarative conjunctions. Arbitrary generated executable code MUST NOT be evaluated merely because it appears in a control record. An approved evaluator registry provides the execution boundary.

### Anchor, compression and search settings

Candidate setting families include derivative estimation and smoothing scale, peak/valley prominence and plateau policy, cliff magnitude/rate/duration criteria, inflection sensitivity, left/right support selection, overlap resolution, minimum anchor separation, confirmation delay, filler compression bounds, head granularity, approximate matching limits and plugin selection. Each setting MUST declare its units, scope, applicability, inheritance and qualification requirements under the existing schema. First-tier anchor preservation and causal evidence requirements are explicit constraints; a favorable search score MUST NOT override them. Settings and reusable setting-selection methods remain distinct learning objects.

## 5. Hierarchical Settings Tree

The Settings Tree organizes control assertions by scope specialization. A parent provides reusable defaults and inherited constraints; a child introduces context-specific assertions or additional restrictions. The tree is a logical control structure, not the object composition tree or the knowledge differential tree.

A possible hierarchy is:

```text
Global control root
  Market-curve normalization
    Fixed causal framing
      Homogeneous composition
        Family A / slope perspective
        Family B / slope perspective
      Family membership evaluation
    Retrospective framing
      Offline research evaluation
```

This is an illustrative hierarchy, not a mandatory ontology. The MVP uses a single parent per node, a versioned root, and explicit cross-tree associations. Scope specialization MUST be verified rather than inferred from node depth or naming. A child cannot widen its parent's authorized scope through an ordinary local override.

A Settings Tree MAY contain nodes that are not yet qualified. Candidate nodes MUST be isolated from production resolution. Sibling nodes MAY have overlapping scopes; overlap requires explicit deterministic precedence or an ambiguity result, not arbitrary traversal order.

## 6. Control object schema

```yaml
control_ccc:
  id: control.merge.family-a
  version: 2
  parent_ref: control.merge.default@1
  perspective_ref: perspective.slope-transition@1
  purpose: homogeneous_merge
  scope:
    family_refs: [family.a@1]
    method_refs: [method.endpoint-chord@1]
    frame_ref: frame.fixed@1
    mode: causal_online
  declared_settings:
    mcn.merge.max_slope_spread: 0.20
    mcn.merge.max_chord_residual: 0.10
  declared_constraints: []
  qualification:
    status: CANDIDATE
    evidence_refs: []
    contract_ref: qualification.merge-control@1
  residual_refs: []
  lineage:
    previous_ref: control.merge.family-a@1
    delta_ref: delta.control.002
  authority_ref: authority.research-mvp@1
```

The example is intentionally a candidate, not a validated configuration. References are illustrative identifiers. A persisted qualified record MUST reference actual evidence and a qualification result.

The scope MUST include temporal validity and data availability restrictions where applicable. Unknown scope attributes MUST NOT be treated as positive matches for required predicates. Family membership used in control resolution must be available before invocation or handled through the bounded candidate evaluation protocol of SPEC-007.

## 7. Inheritance, override, and conflict semantics

Settings are resolved according to their declared semantics, not a universal last-write-wins rule.

| Policy | Resolution rule |
|---|---|
| INHERIT | Use the nearest authorized declaration |
| REPLACE | Replace a default only with explicit authority and valid scope |
| TIGHTEN | Intersect permissible domains or impose a stronger bound |
| CONJOIN | Require all inherited hard predicates |
| FORBID_OVERRIDE | Preserve the protected assertion |
| EXPLICIT_COMBINE | Invoke a registered typed combination evaluator |

For an upper bound, tightening means taking the minimum; for a lower bound, it means taking the maximum. For general predicates, implication may be difficult to establish. The MVP SHOULD require explicit supported rules or reject unverified tightening claims.

Conflicting bounds, incompatible units, missing required settings, and incomparable scope priorities MUST produce explicit residuals. A more specific node does not automatically outrank a protected parent constraint. An override MUST retain the source assertion, replacement assertion, authority, and reason in the resolution trace.

## 8. Cross-branch constraints and effective control

A single inheritance path is insufficient for all control relationships. For example, a framing constraint may govern several composition methods, and a resource policy may govern both diagnostic and dispatch operations.

Cross-branch constraints MUST be represented as explicit versioned associations with applicability predicates. They MUST be included in effective control resolution. The MVP permits only deterministic acyclic dependency evaluation; unsupported cycles MUST block resolution and generate a residual.

Define effective control for context $q$ and generation $g$ as

$$K_{eff}=Resolve(q,g,K_{path},K_{cross},K_{meta}).$$

The result MUST be immutable for the duration of an invocation. It MUST identify every contributing control version, the resolved setting values, the evaluated constraints, unresolved conditions, and the authority under which it was produced.

```yaml
effective_control:
  id: effective.example.001
  generation: 17
  context_ref: invocation-context.001
  source_refs: [control.root@1, control.merge.default@1]
  settings:
    mcn.merge.max_slope_spread: 0.25
    mcn.merge.max_chord_residual: 0.10
  constraint_refs: [causal-observation-cutoff@1]
  resolution_status: RESOLVED
  trace_ref: resolution-trace.001
  qualification_status: PENDING_INVOCATION_CHECKS
```

RESOLVED does not mean that the proposed computation has passed its numerical or structural qualification. Resolution and execution qualification are distinct stages.

## 9. Control resolution algorithm

```text
resolve_control(context, generation):
    pin generation and meta-policy
    locate applicable qualified control paths
    if required scope is unknown: return ABSTAIN with residual
    resolve overlapping paths by authorized precedence
    if ambiguity remains: return CONFLICT
    collect inherited declarations and cross-branch constraints
    validate types, units, frames, and authority
    combine settings according to registered semantics
    reject forbidden overrides and infeasible domains
    evaluate available pre-execution hard predicates
    if any required predicate fails or is unknown: return BLOCKED
    retain deferred execution/post-execution predicates
    return immutable effective control and resolution trace
```

Candidate retrieval MAY use the VSBI or other indexes, but index membership alone MUST NOT establish applicability. Resolution MUST be reproducible from pinned inputs and versions. Deferred predicates MUST be evaluated before the corresponding operation is committed.

## 10. Worked example: hierarchical merge control

Consider three adjacent elementary segments of unit X duration with slopes 1.0, 1.2, and 1.4. Their cumulative Y coordinates are 0, 1.0, 2.2, and 3.6. The endpoint chord has slope 1.2 and maximum observed chord residual 0.2.

The root meta-policy imposes an absolute maximum permitted slope spread of 0.30 and prohibits future observations. A default merge node sets the slope spread tolerance to 0.25 and chord residual tolerance to 0.10. A qualified family-specific child may tighten the slope tolerance to 0.15. These values are synthetic, not recommended market settings.

| Candidate | Slope spread | Max chord residual | Default decision | Tightened child decision |
|---|---:|---:|---|---|
| First two segments | 0.20 | 0.10 | PASS | FAIL |
| Last two segments | 0.20 | 0.10 | PASS | FAIL |
| All three segments | 0.40 | 0.20 | FAIL | FAIL |

Use declared decimal precision or an explicit numerical tolerance at equality boundaries. These decisions concern only the two displayed numerical predicates; other qualification requirements remain applicable.

A proposed child setting of 0.35 is forbidden by the root bound even if it would reduce the number of blocks. A candidate setting of 0.20 may be tested if authorized, but MUST NOT be committed solely because it makes a previously failed merge pass. Its effect on fidelity, generalization, and downstream performance must be assessed independently.

## 11. Control learning and qualification

Control learning searches for qualified improvements to settings, applicability predicates, inheritance rules, or control-selection methods. It MUST distinguish learning a value from learning a reusable value-selection procedure.

A candidate objective may combine structural discrepancy, information loss, execution cost, and instability:

$$J(K)=w_dD(K)+w_lL(K)+w_cCost(K)+w_sInstability(K).$$

Weights, units, normalization, and evaluation population MUST be declared. Hard constraints are feasibility conditions, not terms that can be traded away through this objective. The MVP uses fixed externally authorized weights and finite candidate sets.

Qualification SHOULD use forward evaluation of candidate controls on representative observations and reverse/counterexample evaluation against cases that should be rejected (a proposed operational use of Two-Ways CCC). Passing both tests is evidence for a bounded claim, not proof of universal correctness.

Chronological training, validation, and held-out test partitions MUST respect availability time. Candidate selection MUST NOT use the held-out test set. Repeated experimentation on the same validation population SHOULD be tracked to mitigate overfitting.

## 12. Control closure interface

Control closure concerns the consequences of jointly applying settings, constraints, scope inheritance, and operation contracts. It is not assumed to be mathematical closure under every possible operation.

The resolver SHOULD expose feasible domains, inherited obligations, deferred predicates, and unresolved interactions to SPEC-009. A configuration can be individually valid yet jointly infeasible; for example, a required minimum block size can exceed an authorized maximum size.

A closure evaluator MUST NOT silently repair contradictory hard constraints by relaxing them. It MAY return a justified feasible subset, an infeasibility witness, or UNKNOWN when the supported evaluator cannot decide. Meta-control determines whether a repair proposal may be explored.

## 13. Internal RDI and residual-driven control evolution

When normalization or composition fails, Internal RDI SHOULD distinguish control inadequacy from incorrect data, representation, method, dependency, or evaluation. A failed computation alone is not evidence that its threshold should be relaxed.

| Residual code | Meaning |
|---|---|
| CTRL_SCOPE_UNKNOWN | Required applicability evidence unavailable |
| CTRL_SCOPE_AMBIGUOUS | Multiple applicable policies without precedence |
| CTRL_TYPE_MISMATCH | Setting value has incompatible type |
| CTRL_FRAME_MISMATCH | Unit or coordinate frame incompatible |
| CTRL_REQUIRED_MISSING | Required setting absent |
| CTRL_OVERRIDE_FORBIDDEN | Protected assertion overridden |
| CTRL_DOMAIN_EMPTY | Joint permissible domain empty |
| CTRL_DEPENDENCY_CYCLE | Unsupported control dependency cycle |
| CTRL_EVIDENCE_INSUFFICIENT | Qualification evidence inadequate |
| CTRL_REGRESSION | Candidate violates existing qualification contract |
| CTRL_STALE_VERSION | Pinned control generation no longer valid for commit |
| CTRL_BUDGET_EXHAUSTED | Authorized learning resources exhausted |

Residuals MUST identify the failing contract, context, relevant control references, evidence, and uncertainty. Internal RDI MAY propose controlled experiments that isolate one setting or interaction. Localization is not causal attribution; competing explanations SHOULD remain visible until tested.

## 14. CDE evolution and preservation

Control changes MUST be expressed as versioned deltas with preconditions, affected scope, dependency closure, candidate writes, qualification records, and rollback references. A qualified control version MUST NOT be silently overwritten.

A child-specific revision SHOULD preserve unaffected sibling policies. A parent revision may affect all inheriting descendants and their dependent method or object records. Impact analysis MUST include effective controls, cached dispatch decisions, indexes, and dependent qualifications.

A failed candidate MUST leave the prior qualified generation available. Negative evidence SHOULD be retained. Rollback restores logical references and does not imply reversal of external market actions. Observation evidence remains independent of control evolution.

## 15. API contracts

| Operation | Inputs | Output / obligation |
|---|---|---|
| register_setting | Typed definition, authority | Versioned definition or rejection |
| register_control | Candidate record, parent reference | Candidate identifier |
| locate_control | Context, generation | Applicable candidate paths and trace |
| resolve_control | Context, pinned generation | Effective control or explicit failure |
| evaluate_constraints | Effective control, phase, evidence | PASS, FAIL, or UNKNOWN per predicate |
| propose_control_delta | Residual, scope, budget | Candidate CDE delta |
| qualify_control | Candidate, evaluation contract | Evidence-qualified decision |
| commit_control_delta | Qualified delta, expected generation | Atomic new generation or conflict |
| explain_control | Effective control identifier | Source, inheritance, override and evidence trace |

All mutating operations MUST be authorized. Commit MUST verify expected generation and re-evaluate affected contracts when dependencies have changed. Implementations SHOULD provide idempotency keys for retried mutations. API names are logical contracts, not a prescribed transport protocol.

## 16. Control intelligence as a proliferation source

Control residuals can reveal new learning problems: threshold selection, scope discovery, conflict resolution, constraint evaluation, or search-space reduction. Such problems MAY be submitted to the Method Learning Trigger Graph of SPEC-012.

Admission requires novelty, actionability, evidence, authorization, and a bounded budget. Duplicate threshold trials are not distinct learning problems merely because their numerical values differ. A reusable threshold-selection method is a stronger acquisition than an isolated tuned value only if its transfer and cost are qualified.

A learned control method may reinforce subsequent learning by reducing infeasible trials or improving candidate selection. This reinforcement MUST be measured on independent learning tasks against a frozen baseline, including acquisition and maintenance costs. Neither the number of settings nor the number of control nodes is a sufficient measure of intelligence growth.

## 17. MVP conformance tests and implementation choices

The following are proposed tests, not executed results.

| ID | Test | Expected outcome |
|---|---|---|
| CT-01 | Valid typed setting | Accepted |
| CT-02 | Incompatible unit or frame | Rejected |
| CT-03 | Inherited default | Resolved with provenance |
| CT-04 | Authorized local replacement | Resolved within scope |
| CT-05 | Protected override | Blocked |
| CT-06 | Tightening upper bound | Minimum bound retained |
| CT-07 | Contradictory bounds | Infeasibility residual |
| CT-08 | Unknown required scope | Abstention |
| CT-09 | Overlapping sibling scope | Explicit precedence or conflict |
| CT-10 | Candidate control in production | Excluded |
| CT-11 | Cross-branch hard constraint | Included in resolution |
| CT-12 | Dependency cycle | Blocked |
| CT-13 | Future information in causal mode | Rejected |
| CT-14 | Synthetic merge example | Decisions match Section 10 |
| CT-15 | Failed candidate qualification | Prior generation preserved |
| CT-16 | Parent setting revision | Descendant impact identified |
| CT-17 | Concurrent stale commit | Conflict, no partial mutation |
| CT-18 | Historical replay | Same effective control and trace |

The MVP uses a single-parent tree, explicit cross-branch constraint references, typed deterministic evaluators, fixed external meta-control, finite search budgets, and immutable logical generations. SQL-friendly tables can represent setting definitions, control nodes, declarations, constraints, associations, evidence, and resolution traces. No specific database engine is mandated.

The YAML fragments are illustrative logical schemas, not a complete machine-validated schema. Adaptive control hierarchy learning, general constraint solving, multi-authority negotiation, and dynamic meta-control remain research extensions. Benchmark comparisons SHOULD include flat configuration, hierarchical configuration without learning, grid/random search, and appropriate constrained optimization baselines.

## 18. Related specifications and relay

- [MCN-MLP-010 — Structural Control Plane Intelligence](../papers/MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [MCN-MLP-011 — Control Closure and Residual-Driven Settings Learning](../papers/MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [SPEC-004 — Bottom-Up Merge and Composition Primitives](SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [SPEC-007 — CCC Curve Family and Method Dispatch Schema](SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-009 — Control Closure and Meta-Control Protocol](SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC-010 — Internal RDI and Diagnostic Evidence Protocol](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-011 — Localized Method Evolution and Branching Protocol](SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [EX-008 — Hierarchical Control CCC Learning Lab](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md)
- [EX-009 — Control Closure and Search Space Reduction Lab](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md)
- [EXT-003 — Multi-Plane Control Intelligence and Settings Ecology](../extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md)

Repository-relative references include planned assets. This specification establishes a proposed contract, not evidence of autonomous control learning or intelligence reinforcement.

> Organize settings as qualified control intelligence, inherit what remains applicable, specialize what evidence distinguishes, and evolve control without surrendering the constraints that justify its use.
