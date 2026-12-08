# SPEC-011 — Localized Method Evolution and Branching Protocol

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

![Localized evolution and preservation of acquired intelligence](../figures/Fig-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.png)

## 1. Purpose

This specification defines how a system converts a diagnostic residual into a bounded, evidence-qualified change to method intelligence. It connects Internal RDI, method dispatch, Control CCC, Two-Ways CCC and CDE transactions. The objective is not to maximize the number of revisions or branches, but to preserve valid acquired intelligence while enabling justified new capability.

The protocol applies to normalization, alignment, family construction, composition, retrieval, control resolution and diagnostic methods. It does not establish trading profitability or autonomous general intelligence.

The terms MUST, SHOULD and MAY express proposed normative requirements, recommendations and optional capabilities respectively.

## 2. Evolution objects and contracts

A method version has a contract K = (A, T, B, E, V), where A is its applicability predicate, T its transformation or computational behavior, B its behavioral and resource bounds, E its qualification evidence, and V its immutable version identity. A method definition, fitted state, invocation result and dispatch association MUST have distinct identities.

Acquired intelligence includes evidence, structural assertions, qualified method capabilities, control contracts and their dependency relationships. Preservation means maintaining justified behavior within a declared scope, not freezing all implementations. Invalidated assertions MUST remain historically traceable but MUST NOT be treated as currently qualified.

A branch is an independently versioned candidate capability with an explicit relationship to its source. A revision is a successor proposed for an existing scope. Neither operation grants qualification automatically.

## 3. Preconditions and diagnostic handoff

An evolution request MUST reference a SPEC-010 diagnostic record F = (O, M, C, R, L, Delta, E). It MUST identify the observed residual, expected contract, baseline generation, competing hypotheses, candidate localization, proposed intervention and remaining uncertainty.

Localization is not causal proof. If the evidence cannot distinguish plausible explanations, the request SHOULD propose a bounded diagnostic experiment or abstain rather than commit a speculative repair.

An observed difference may be a valid new pattern rather than a fault. The system MUST distinguish evidence correction, contract violation, insufficient representation, method inapplicability, control conflict and genuine structural novelty.

## 4. Evolution primitives

| Primitive | Intended effect | Qualification requirement |
|---|---|---|
| EXTEND | Expand support or applicability | New scope evidence and retained old-scope behavior |
| REVISE | Replace behavior within an existing scope | Improvement and regression qualification |
| COMPLETE | Add missing node, link or method capability | Evidence of missing capability and integration tests |
| SPECIALIZE | Narrow a method's applicability | Explicit excluded scope and dispatch consequences |
| BRANCH | Create a distinct candidate method | Discriminating evidence and explicit branch predicate |
| INVALIDATE | Withdraw an unsupported assertion | Evidence of invalidity and dependent-object handling |
| RECONSTRUCT | Rebuild a larger affected structure | Justification that bounded repair is insufficient |

A branch MUST NOT silently replace its parent. Specialization and branching MAY be committed together when the old scope requires clarification. Invalidation MUST NOT be postponed merely to preserve a favorable historical score.

## 5. Locality and dependency closure

Let W be the initial write set and G the versioned directed dependency graph, with edges from a prerequisite to a dependent. The conservative impact set is

`I(W) = W union Reachable_G(W)`.

Dependencies include fitted state, family representatives, memberships, dispatch predicates, Control CCC, diagnostic rules, indexes and cached results. The system MUST distinguish the read set, write set and validation set. A change to a global transformation parameter may affect an entire curve population even when the raw observation change is local.

The MVP uses explicit acyclic dependencies and conservative reachability. An unknown dependency MUST lead to broader validation, deferred commitment or reconstruction. Locality is an optimization subject to correctness. An implementation MAY prune propagation only when a declared dependency contract proves that the relevant downstream observable is unchanged.

## 6. Revision versus branching

Revision is appropriate when a candidate improves the existing contract without unacceptable regression in its qualified scope. Branching is appropriate when evidence indicates distinguishable applicability regimes, incompatible behavioral requirements or a new capability that should not replace the old one.

A failed invocation alone does not establish a new regime. A candidate branch MAY be retained in an unresolved registry, but operational dispatch MUST exclude it until independently qualified. A branch predicate MUST be computable from information available at dispatch time, or explicitly require bounded candidate execution as in SPEC-007.

Overlapping applicability scopes MUST have a declared selection or abstention policy. Disjointness is not required. A branch that duplicates an existing capability SHOULD be linked to that capability instead of creating unnecessary proliferation.

## 7. CDE transaction contract

A proposed delta is represented as `delta = (v, W, P, Q, D, U)`: baseline generation v, write set W, preconditions P, postconditions Q, dependency changes D and undo information U.

```yaml
method_evolution_delta:
  delta_id: delta-011-001
  base_generation: gen-042
  diagnostic_ref: diag-017
  operation: BRANCH
  source_method_ref: norm-linear@1
  candidate_method_ref: norm-piecewise@1-candidate
  read_set: [norm-linear@1, control-family@3, family-ab@2]
  write_set: [norm-piecewise@1-candidate, association-candidate-c]
  validation_set: [family-ab@2, dispatch-root@4, control-family@3]
  preconditions:
    - baseline_generation_unchanged
    - experiment_authorized
  postconditions:
    - source_contract_preserved
    - candidate_not_operational_until_qualified
  dependency_delta_ref: dep-delta-001
  undo_ref: undo-001
  status: PROPOSED
```

The record is illustrative, not a machine-validated schema. A transaction MUST pin all referenced versions, validate preconditions before commitment and publish a consistent generation atomically. A concurrent conflicting change MUST trigger revalidation or abort. A logical rollback creates or selects a consistent generation; it cannot undo external actions or erase observations already acquired.

## 8. Method branch schema

```yaml
method_branch:
  branch_id: branch-candidate-c
  parent_method_ref: norm-linear@1
  candidate_method_ref: norm-piecewise@1-candidate
  relation: SPECIALIZED_ALTERNATIVE
  applicability:
    perspective: normalized-shape
    predicate_ref: predicate-transition-difference@1-candidate
    availability: pre_dispatch_or_bounded_trial
  preserved_contract_refs: [contract-linear@1]
  distinguishing_evidence_refs: [synthetic-curve-c]
  qualification_status: CANDIDATE
  dispatch_enabled: false
  control_ref: control-family@3
  unresolved_residual_refs: [res-independent-samples]
  lineage_ref: delta-011-001
```

A qualified branch MUST additionally record independent evaluation evidence, known limitations, authorization, applicable control version and dispatch association. Branch lineage MUST remain acyclic in the MVP. Method transfer across branches requires a new applicability assessment rather than automatic inheritance of qualification.

## 9. Two-Ways CCC qualification

Forward qualification asks whether the candidate fulfills the intended contract on relevant evidence. Reverse qualification seeks counterexamples, excluded cases, regression and competing explanations. These are operational interpretations of Two-Ways CCC, not a claim of formal logical equivalence.

The evaluation protocol MUST freeze the baseline, metrics, data partitions, protected constraints and acceptance rules before inspecting final holdout results. Candidate selection and final qualification SHOULD use distinct evidence. For market data, chronological splits and knowledge-time cutoffs MUST prevent future information leakage.

Changing a tolerance is a control intervention, not evidence that the underlying structural residual has decreased. A candidate MUST NOT qualify itself by relaxing its own acceptance criteria. Unresolved evidence MUST remain visible in the qualification record.

```yaml
qualification_record:
  qualification_id: qual-011-001
  delta_ref: delta-011-001
  baseline_generation: gen-042
  evaluation_policy_ref: eval-policy@1
  forward_evidence_refs: [synthetic-fit-c]
  reverse_evidence_refs: [regression-ab]
  independent_holdout_refs: []
  hard_constraints: PASS
  old_scope_regression: NOT_ESTABLISHED
  new_scope_generalization: NOT_ESTABLISHED
  decision: INSUFFICIENT_EVIDENCE
  operational_commit_allowed: false
```

## 10. Controlled delta experiments

Experiments MUST execute in isolation from operational dispatch. They SHOULD vary one identifiable factor at a time where feasible; interactions MAY require factorial or joint interventions. Every trial MUST retain its baseline, intervention, outcome, cost and evidence provenance. A failed experiment is evidence and SHOULD be retained.

Candidate changes to X framing, Y framing, family representation, dispatch and control MUST be distinguished. If a change affects multiple planes, its impact set MUST include those planes. A diagnostic intervention that improves one metric but violates another is not automatically an improvement.

## 11. Selection objective and preservation constraints

Among authorized candidates, an implementation MAY minimize

`J(delta) = L_new + lambda_r L_regression + lambda_c Cost + lambda_b Complexity`,

where losses and costs are defined by the evaluation policy and weights are fixed before final qualification. Hard constraints, evidence sufficiency and protected old-scope behavior MUST be checked separately; a favorable weighted score cannot compensate for a hard violation.

The no-change baseline and reconstruction baseline SHOULD be included. Branch maintenance, dispatch overhead and later requalification costs belong in lifecycle cost. No claim is made that localized evolution is always cheaper or more accurate.

## 12. Protocol state machine

`PROPOSED -> LOCALIZED -> AUTHORIZED -> EXPERIMENTED -> EVALUATED -> QUALIFIED -> COMMITTED`

Alternative outcomes are `REJECTED`, `DEFERRED`, `ABORTED` and `RECONSTRUCTION_REQUIRED`. A committed version MAY later become `SUPERSEDED` or `INVALIDATED`. Candidate registration is not operational commitment. All transitions MUST record actor, policy version, timestamp, evidence and reason. Budget exhaustion MUST result in an explicit unresolved outcome rather than a fabricated qualification.

## 13. Reference algorithm

```text
function evolve(diagnostic, generation, policy):
    verify_diagnostic_and_versions(diagnostic, generation)
    candidates = propose_bounded_deltas(diagnostic, policy)
    results = []
    for delta in candidates within policy.budget:
        if not authorized(delta, policy): continue
        impact = conservative_dependency_closure(delta.write_set)
        if impact.unknown: defer_or_expand(delta); continue
        trial = isolated_replay(delta, generation, impact)
        q = qualify_two_ways(trial, policy, impact)
        record(delta, trial, q)
        if q.passed: results.append((delta, q))
    if results.empty:
        register_unresolved_residuals()
        emit_bounded_learning_requests_if_justified()
        return DEFERRED
    chosen = select_with_no_change_baseline(results, policy)
    if chosen is NO_CHANGE: return NO_CHANGE
    revalidate_versions_and_dependencies(chosen)
    return atomic_publish(chosen)
```

This algorithm is conceptual pseudocode. Production implementations require concurrency handling, failure recovery, durable audit storage and explicit resource accounting.

## 14. Synthetic curve example

Use the fixed normalized progress grid [0, 0.5, 1]. Curves A and B have values [0, 0.02, 0.04]; C has values [0, 0.03, 0.04]. The qualified A/B representative is [0, 0.02, 0.04], with maximum residual tolerance 0.005. C has residual 0.01 and fails membership. A and B have slopes 0.04 and 0.04; C has slopes 0.06 and 0.02, with transition delta -0.04.

| Candidate | C residual | A/B residual | Interpretation |
|---|---:|---:|---|
| No change | 0.010 | 0 | Preserve old contract; C unresolved |
| Replace representative by C | 0 | 0.010 | Violates existing A/B tolerance |
| Relax tolerance to 0.012 | 0.010 | 0 | Acceptance changes; structural discrepancy remains |
| Candidate C-specific representative | 0 on seed | 0 under old branch | Preserves distinction; independent qualification missing |

The last candidate demonstrates the architectural possibility of branching, not a validated new family or method. A piecewise representative fitted to a single sample trivially reproduces that sample. More observations, independent evaluation and a usable dispatch predicate are required. The original A/B method remains qualified only under its original evidence and scope. All values are synthetic and no market inference is implied.

## 15. API contracts

| API | Required behavior |
|---|---|
| propose_delta | Create bounded candidate from diagnostic evidence |
| localize_impact | Return conservative dependency closure and uncertainty |
| authorize_delta | Check fixed external meta-control and budgets |
| create_branch | Register non-operational candidate with lineage |
| run_isolated_trial | Replay baseline and intervention without production mutation |
| qualify_delta | Evaluate forward, reverse and regression evidence |
| commit_delta | Atomically publish authorized qualified generation |
| rollback_generation | Restore logical consistency without deleting evidence |
| emit_learning_request | Produce deduplicated residual-driven learning request |

Every API MUST return a typed status, version references and evidence or error references. Repeated requests SHOULD be idempotent by request identity. Failed commitment MUST NOT leave partially published indexes or dispatch associations.

## 16. Residual codes and learning interfaces

| Code | Meaning |
|---|---|
| EVO_SCOPE_UNKNOWN | Applicability or impact scope uncertain |
| EVO_DEPENDENCY_MISSING | Dependency evidence incomplete |
| EVO_BASE_STALE | Baseline generation changed |
| EVO_AUTH_DENIED | Intervention not authorized |
| EVO_REGRESSION | Protected behavior degraded |
| EVO_HARD_CONSTRAINT | Mandatory constraint violated |
| EVO_BRANCH_AMBIGUOUS | Branch selection unresolved |
| EVO_DUPLICATE_BRANCH | Existing capability may cover candidate |
| EVO_EVIDENCE_INSUFFICIENT | Independent qualification incomplete |
| EVO_BUDGET_EXHAUSTED | Authorized resource limit reached |
| EVO_COMMIT_CONFLICT | Atomic publication conflict |
| EVO_RECONSTRUCT_REQUIRED | Local repair insufficient |

Residuals MAY generate learning problems for dependency localization, branch predicate discovery, diagnostic experiment selection, regression evaluation, method transfer or branch consolidation. SPEC-012 governs deduplication, prioritization and proliferation budgets. A new problem is not itself a new capability. Reinforcement requires evidence that a qualified acquired method improves subsequent learning performance under comparable budgets.

## 17. MVP conformance tests

The following are proposed tests, not executed results.

| ID | Test and expected outcome |
|---|---|
| T01 | Reject delta with missing diagnostic reference |
| T02 | Reject stale baseline at commit |
| T03 | Include transitive dependents in impact set |
| T04 | Expand or defer when dependency is unknown |
| T05 | Keep candidate branch out of operational dispatch |
| T06 | Preserve source method and version lineage |
| T07 | Reject replacement that violates A/B regression bound |
| T08 | Do not equate tolerance relaxation with residual reduction |
| T09 | Reject unauthorized control override |
| T10 | Defer branch with only seed-fit evidence |
| T11 | Resolve overlapping scopes or abstain |
| T12 | Detect duplicate candidate capability |
| T13 | Prevent partial publication on injected commit failure |
| T14 | Preserve observations and audit records after rollback |
| T15 | Stop trials at authorized budget limit |
| T16 | Reject future-data leakage in chronological replay |
| T17 | Compare incremental output with full reconstruction under identical contracts |
| T18 | Emit deduplicated learning request for unresolved residual |
| T19 | Invalidate unsupported assertion and handle dependent dispatch |
| T20 | Measure later learning improvement separately from branch count |

Evaluation SHOULD report retained old-scope coverage, regression rate, new-scope qualification, affected-object count, compute and storage costs, dispatch overhead, rollback consistency and unresolved residuals. Comparisons SHOULD include full reconstruction, global refitting, fixed dispatch and conventional incremental updates. H09–H11 are research hypotheses, not established results.

## 18. Integration, limitations and relay

Related specifications:

- [SPEC-006 — Online Localization and In-Situ Delta Protocol](SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-007 — CCC Curve Family and Method Dispatch Schema](SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-009 — Control Closure and Meta-Control Protocol](SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC-010 — Internal RDI and Diagnostic Evidence Protocol](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [MCN-MLP-014 — Localized Evolution and Preservation of Acquired Intelligence](../papers/MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [EX-011 — Localized Revision and Method Branching Lab](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md)

The MVP assumes immutable logical generations, explicit acyclic dependencies, isolated replay, deterministic qualification and fixed external meta-control. Dynamic dependency discovery, learned branch predicates, distributed transactions, branch consolidation and LLM-assisted intervention proposals remain research directions. The YAML records require formal schema implementation; repository links and figures are planned references pending release integration.

The central research question is whether qualified local evolution can preserve acquired capability while reducing lifecycle learning cost and enabling subsequent method learning. This requires controlled experiments, not merely a growing registry of branches.

> Preserve what remains qualified, revise what evidence disproves, branch where applicability diverges, and let every justified evolution contribute to the next learning capability.
