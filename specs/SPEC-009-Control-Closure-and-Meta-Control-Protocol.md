# SPEC-009 — Control Closure and Meta-Control Protocol

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed specification; implementation and validation pending.

![Control Closure and Meta-Control Architecture](../figures/Fig-011-Control-Closure-and-Meta-Control-Architecture.png)

## 1. Purpose and scope

This specification defines the computation that converts applicable hierarchical Control CCCs into an effective, feasible, evidence-qualified control contract. It extends SPEC-008 from the representation and organization of settings to their joint computation, constraint propagation, qualification, and controlled evolution.

The central engineering hypothesis is that explicit control organization can reduce unnecessary method trials and enable reusable control-method learning. Neither a reduction in computational cost nor an improvement in learning capability is assumed without comparative evidence.

The keywords MUST, SHOULD, and MAY describe proposed conformance requirements. They do not imply an implemented standard.

## 2. Architectural position

The Control Plane receives requests from the Object Composition, Knowledge, Method, and Diagnostic planes. It resolves applicable settings, derives constraints, and returns a versioned effective control contract or a structured residual. CDE provides reversible logical evolution across these planes.

The protocol distinguishes four operations:

1. Inheritance closure: resolve all applicable ancestors and explicitly referenced constraints.
2. Constraint closure: propagate sound implications over candidate setting domains.
3. Composition closure: establish whether the resulting controls jointly support the requested method composition.
4. Learning feedback: diagnose residuals and propose new settings or control methods.

The fourth operation is a feedback process, not a mathematical closure operator. The first three need not share one implementation or algebra.

## 3. Formal control problem

Let a request be `q = (task, scope, perspective, mode, cutoff, generation, budget)`. Let `K(q)` be the applicable Control CCC collection resolved under SPEC-008. Each control has settings, constraints, applicability, evidence, residuals and version information.

Let `D0` denote the initial typed setting domains and `H` the conjunction of applicable hard constraints, including protected external policy. Define the feasible set:

`F(q) = { s in D0 : H(s, q) = true }`.

Soft preferences define an objective over feasible settings; they MUST NOT override hard constraints. An example objective is a weighted combination of representation error, information loss, execution cost and instability. Weights, units, and evaluation data MUST be declared. A feasible setting is not necessarily an empirically qualified setting.

For MVP finite domains, exact enumeration provides a reference semantics. Constraint propagation may produce a conservative domain approximation rather than the exact feasible set. In particular, nonempty propagated domains do not prove joint feasibility.

## 4. Inheritance closure

Resolve the ancestor chain of every applicable control and all explicit cross-branch references at a pinned logical generation. Check scope, effective time, perspective, authorization, and evidence availability before accepting a control.

The resolver MUST detect cycles, missing references, incompatible units and ambiguous precedence. A protected bound MUST survive every descendant specialization. A default setting MAY be replaced only under its declared override policy. Conflicting hard constraints MUST NOT be resolved by silently selecting the most recent value.

A resolution trace records every source control, inherited assertion, rejected override and resulting effective assertion. Cross-branch references do not imply that unrelated settings become applicable.

## 5. Constraint closure

For finite setting domains, each registered propagator `P_i` maps a domain state to a narrowed state. A sound propagator MUST preserve every feasible assignment consistent with the current hard constraints. A propagator MUST NOT introduce values outside the initial domain.

Under deterministic, monotone, contracting propagators on finite domains, a fair worklist reaches a fixed point in finitely many strict domain reductions. This is a fixed point of the selected propagators, not necessarily complete logical entailment. For continuous or nonmonotone methods, termination and approximation contracts MUST be declared separately.

A domain becoming empty establishes infeasibility only when the narrowing steps are sound. Otherwise it is a diagnostic failure, not a proof. A timeout returns UNKNOWN, never UNSAT.

The implementation SHOULD retain provenance for each narrowing step and support explanation of excluded values. For small MVP domains, compare retained feasible assignments with exhaustive enumeration.

## 6. Composition closure

Individual method applicability is insufficient to establish applicability of a pipeline. The composition evaluator checks output/input types, units, coordinate frames, temporal availability, preservation classes, evidence lineage, resource bounds and shared control constraints.

For example, a retrospective duration-normalization method cannot be composed into a causal online pipeline if its duration depends on future observations. A downstream method expecting physical time cannot consume normalized progress without an explicitly qualified conversion.

Composition closure returns a contract over the pipeline, including unresolved obligations. A failed composition MAY trigger a bridge-method proposal, but the proposal MUST be qualified before normal invocation.

## 7. Meta-control authority

Meta-control governs what control learning is permitted to change. The MVP uses a fixed, externally authorized policy with versioned protected constraints, allowed operations, evaluation budgets, evidence requirements, recursion limits and commit permissions.

A learning agent MAY propose a new threshold, applicability predicate, resolution method, propagator or control organization. It MUST NOT grant itself authority, modify its own protected limits, or promote its proposal by changing the evaluation contract used to judge that proposal.

A meta-policy change requires a separate authorized transaction. Experimental policy variants MUST remain isolated from production dispatch. The policy version used in an experiment MUST remain reproducible.

This is an engineering boundary, not a claim that autonomous meta-control learning is impossible. Higher-order control learning is an open research direction requiring a separately specified trust boundary.

## 8. Proposed schemas

### 8.1 Closure request

```yaml
closure_request:
  id: CR-001
  task: homogeneous_merge
  scope: family-A
  perspective: slope_and_chord
  mode: causal_online
  knowledge_cutoff: '2026-12-08T12:00:00Z'
  generation: G-17
  control_refs: [K-root@1, K-merge@3, K-family-A@2]
  meta_policy_ref: MP-001@1
  domains:
    slope_tolerance: [0.15, 0.20, 0.25, 0.30, 0.35]
    chord_tolerance: [0.05, 0.10, 0.15]
  budget:
    max_propagator_calls: 100
    max_candidate_trials: 12
    max_learning_depth: 2
```

### 8.2 Closure result

```yaml
closure_result:
  request_ref: CR-001
  generation: G-17
  status: SAT
  propagation_status: FIXED_POINT
  domains:
    slope_tolerance: [0.15, 0.20, 0.25, 0.30]
    chord_tolerance: [0.05, 0.10]
  feasible_assignment_witness:
    slope_tolerance: 0.20
    chord_tolerance: 0.10
  evidence_refs: [TRACE-001]
  empirical_qualification: PENDING
  residual_refs: []
```

SAT refers to the declared constraint model, not to empirical performance. Domain lists are projections and MUST NOT be interpreted as a Cartesian product of feasible assignments when coupling constraints exist.

### 8.3 Meta-control policy

```yaml
meta_policy:
  id: MP-001
  version: 1
  authority_ref: external-policy-owner
  protected_constraints:
    - id: H1
      expression: slope_tolerance <= 0.30
    - id: H2
      expression: chord_tolerance <= 0.10
    - id: H3
      expression: slope_tolerance + 2 * chord_tolerance <= 0.45
  allowed_learning_operations:
    - propose_setting
    - propose_scope_specialization
    - propose_resolution_method
    - propose_propagator
  forbidden_operations:
    - self_authorize
    - silently_relax_hard_constraint
    - modify_own_evaluation_contract
  qualification:
    independent_evaluation_required: true
    regression_required: true
    atomic_commit_required: true
  limits:
    max_learning_depth: 2
    max_children_per_trigger: 3
    max_candidate_trials: 12
```

Expressions are illustrative typed predicates, not executable arbitrary strings. The implementation MUST use registered, validated evaluators. These YAML examples are logical records, not a formal machine-validated schema.

## 9. Protocol and state transitions

A request progresses through RECEIVED, RESOLVED, PROPAGATED, FEASIBILITY_CHECKED, EVALUATED, and QUALIFIED. It may instead reach BLOCKED, UNSAT, UNKNOWN, or REJECTED. Only QUALIFIED permits a normal invocation under the pinned generation. SAT alone does not permit invocation.

```text
resolve_and_qualify(q):
    pin generation and meta-policy
    K, trace = resolve_applicable_controls(q)
    if invalid(K): return BLOCKED with residual
    D = initialize_typed_domains(K, q)
    H = collect_hard_constraints(K, meta_policy)
    while worklist not empty:
        if budget_exhausted(): return UNKNOWN with trace
        p = pop_worklist()
        D_new = p(D, H)
        verify registered propagator contract
        record narrowing provenance
        if any domain empty: return UNSAT if sound else UNKNOWN
        enqueue affected propagators on strict change
        D = D_new
    result = bounded_feasibility_check(D, H)
    if result.status != SAT: return result with trace
    for candidate in bounded_feasible_candidates(result):
        check composition and applicability
        evaluate independent evidence and regression
        if qualified: retain candidate and qualification record
    if no qualified candidate: return REJECTED or UNKNOWN
    return selected qualified contract with pinned versions
```

Selection among qualified candidates uses a declared objective and deterministic tie-break for the MVP. A feasible witness may fail empirical qualification. Budget exhaustion before sufficient evaluation MUST be distinguished from rejection by evidence.

## 10. Numerical example: closure before method trials

Consider the 15 combinations of five slope tolerances and three chord tolerances in the request above. H1 removes slope tolerance 0.35; H2 removes chord tolerance 0.15. Eight combinations remain. H3 removes (0.30, 0.10), leaving seven feasible combinations:

| Slope tolerance | Chord tolerance | Feasible |
|---:|---:|:---|
| 0.15 | 0.05 | Yes |
| 0.15 | 0.10 | Yes |
| 0.20 | 0.05 | Yes |
| 0.20 | 0.10 | Yes |
| 0.25 | 0.05 | Yes |
| 0.25 | 0.10 | Yes |
| 0.30 | 0.05 | Yes |
| 0.30 | 0.10 | No |

The final pair is excluded because `0.30 + 2 * 0.10 = 0.50 > 0.45`. All values are dimensionless for this synthetic example; real coupled constraints require compatible units or explicit scaling.

The candidate count decreases from 15 to 7, a reduction of 53.33%. This is an arithmetic illustration, not a measured runtime improvement. A baseline that checks constraints before expensive execution may achieve the same reduction.

For slopes 1.0, 1.2, 1.4 over unit intervals, the first two segments have slope spread 0.20 and endpoint-chord residual 0.10. The full group has spread 0.40 and maximum chord residual 0.20. A feasible control (0.20, 0.10) permits the first pair under these two numerical checks but not the full group. The system MUST NOT relax the protected bounds to force a full merge. It may instead propose heterogeneous composition under SPEC-004.

## 11. Two-Ways CCC qualification

The forward direction tests whether the proposed effective control supports the intended computation on applicable evidence. The reverse direction examines counterexamples, excluded cases, information loss, regressions and competing explanations. The reverse direction is not necessarily an inverse numerical function.

A control that passes only its own training examples MUST remain a candidate unless the declared independent evaluation requirements are satisfied. Market experiments MUST use knowledge-time cutoffs and chronological evaluation; no future data may enter causal online control selection.

## 12. Internal RDI and diagnostic residuals

When closure or qualification fails, Internal RDI localizes the relevant control assertions, dependency paths, evaluator versions and affected method contracts. A residual SHOULD distinguish missing control knowledge from contradictory constraints, unsupported settings, insufficient evidence and resource exhaustion.

| Code | Meaning |
|---|---|
| CTRL_SCOPE_MISMATCH | Control not applicable to request |
| CTRL_INHERITANCE_CYCLE | Invalid inheritance dependency |
| CTRL_REFERENCE_MISSING | Required control unavailable |
| CTRL_OVERRIDE_FORBIDDEN | Protected assertion would be overridden |
| CTRL_UNIT_MISMATCH | Incompatible units or types |
| CTRL_UNSAT | Soundly established infeasibility |
| CTRL_FEASIBILITY_UNKNOWN | Feasibility not established |
| CTRL_PROPAGATOR_UNSOUND | Valid assignment incorrectly excluded |
| CTRL_COMPOSITION_CONFLICT | Pipeline contracts incompatible |
| CTRL_EVIDENCE_INSUFFICIENT | Qualification evidence missing |
| CTRL_REGRESSION | Existing qualified capability degraded |
| CTRL_BUDGET_EXHAUSTED | Declared computation limit reached |
| CTRL_AUTHORITY_VIOLATION | Unauthorized policy or commit attempt |

Localization is not proof of causality. Diagnostic experiments SHOULD vary isolated control assertions or methods and retain comparison evidence. An unsatisfiable core may explain a contradiction without identifying which assertion ought to change.

## 13. CDE evolution and preservation

A control Delta records the base generation, write set, dependency closure, preconditions, candidate assertions, evaluation evidence and rollback reference. Changes are staged and evaluated before atomic logical publication. Concurrent changes to affected dependencies require revalidation or rejection.

Unchanged controls retain their qualified scope. Changed controls MUST requalify affected associations and methods. Rollback restores a prior logical configuration but cannot erase already observed events or external effects. Raw evidence remains independent of control interpretation.

## 14. Controlled method learning proliferation

Closure residuals may generate learning problems concerning threshold selection, applicability, constraint discovery, propagator construction, conflict resolution, composition compatibility or diagnostic methods. A learning trigger MUST identify its parent problem, residual, proposed objective, evidence, novelty check and resource allocation.

Duplicate triggers are consolidated. A fixed external policy limits depth, fan-out, trials and total resources across the entire trigger lineage. Reaching a limit creates a deferred residual rather than an implicit authorization to continue. New methods are evaluated independently before reuse.

A qualified propagator may reduce subsequent search cost; a qualified diagnostic method may improve subsequent localization. These are candidate mechanisms of learning-capability reinforcement. Count distinct qualified problems separately from acquired methods, operational reuse and demonstrated improvement in subsequent learning. Proliferation alone is not intelligence growth.

## 15. API contracts

| API | Required behavior |
|---|---|
| resolve_controls(q) | Return applicable versioned controls and trace |
| build_constraint_model(K,q) | Return typed domains, constraints and provenance |
| propagate(model,budget) | Return sound narrowed domains and status |
| check_feasibility(model,budget) | Return SAT witness, UNSAT evidence or UNKNOWN |
| check_composition(pipeline,control) | Return compatibility and obligations |
| qualify_control(candidate,evidence) | Return independent qualification record |
| diagnose_control(residual) | Return localized hypotheses and directions |
| propose_control_delta(problem) | Return isolated candidate Delta |
| commit_control_delta(delta,authority) | Verify authorization and atomically publish |

All APIs MUST carry version and scope context. Errors MUST be explicit. Repeated identical requests at the same generation SHOULD be reproducible under the MVP deterministic policy.

## 16. MVP conformance tests

| ID | Proposed test | Expected result |
|---|---|---|
| T01 | Resolve applicable ancestor chain | Complete trace |
| T02 | Introduce inheritance cycle | BLOCKED |
| T03 | Omit referenced control | BLOCKED |
| T04 | Override protected bound | BLOCKED |
| T05 | Authorized default replacement | Effective value updated |
| T06 | Incompatible units | Explicit residual |
| T07 | Enumerate synthetic 15 combinations | Seven feasible assignments |
| T08 | Compare propagation with exhaustive oracle | No feasible assignment lost |
| T09 | Repeat fixed-point propagation | No further narrowing |
| T10 | Contradictory hard constraints | UNSAT with evidence |
| T11 | Nonempty domains but coupled contradiction | No false SAT |
| T12 | Exhaust feasibility budget | UNKNOWN |
| T13 | Compose incompatible frames | Composition rejected |
| T14 | Use future evidence in causal mode | Rejected |
| T15 | Feasible setting fails holdout | Not qualified |
| T16 | Agent attempts self-authorization | BLOCKED |
| T17 | Commit against stale generation | Revalidate or reject |
| T18 | Roll back control Delta | Prior logical contract restored |
| T19 | Duplicate learning trigger | Consolidated |
| T20 | Exceed lineage resource budget | Deferred residual |

These tests are proposed, not executed.

## 17. Evaluation and research boundaries

Compare exhaustive search, constraint-first enumeration, conventional constraint programming, hierarchical configuration resolution and the proposed growing control organization under identical evidence and budgets. Measure feasible-set recall, false exclusion, number of expensive trials, total lifecycle cost, qualification accuracy, regression rate, diagnostic localization and subsequent learning efficiency. Include propagation overhead and control-maintenance cost. Use ablations to separate benefits of ordinary constraint solving from benefits of learned control organization.

The MVP assumes finite domains, deterministic registered predicates, explicit cross-branch constraints and fixed external meta-control. Continuous optimization, learned propagators, dynamic control graphs and higher-order meta-control remain extensions. No claim of market profitability, autonomous intelligence proliferation or superiority over established solvers is established by this specification.

## 18. Related documents and engineering principle

- [SPEC-008 — Control CCC and Hierarchical Settings Schema](SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-010 — Internal RDI and Diagnostic Evidence Protocol](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-011 — Localized Method Evolution and Branching Protocol](SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [MCN-MLP-011 — Control Closure and Residual-Driven Settings Learning](../papers/MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [EX-009 — Control Closure and Search Space Reduction Lab](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md)

Repository-relative references are planned and require release-time verification.

> **Close the control constraints before spending computation, preserve feasible intelligence while excluding infeasible choices, and let qualified control learning reinforce method learning without allowing it to authorize itself.**
