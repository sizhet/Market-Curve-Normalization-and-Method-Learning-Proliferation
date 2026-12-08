# SPEC-010 — Internal RDI and Diagnostic Evidence Protocol

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and empirical validation pending.

![Internal RDI and cross-plane fault localization](../figures/Fig-012-Internal-RDI-and-Cross-Plane-Fault-Localization.png)

## 1. Purpose and normative language

Internal Residual and Directional Intelligence (Internal RDI) applies the RDI research framework to the intelligence system itself. Its purpose is to identify discrepancies between declared computational contracts and observed execution, localize potentially responsible structures, and propose evidence-grounded directions for controlled investigation and evolution.

The protocol connects the Object, Knowledge, Method, Control and Diagnostic planes. It does not assume that every residual is a fault, that localization establishes causality, or that a successful repair constitutes transferable method intelligence.

MUST denotes a proposed mandatory conformance requirement; SHOULD denotes a recommended default; MAY denotes an optional capability. These requirements define a prospective MVP, not a certified implementation.

## 2. Diagnostic problem and output contract

Given an execution observation O, invoked method M, effective control C, residual R, candidate localization L, proposed intervention Delta and evidence E, the diagnostic record is:

`F = (O, M, C, R, L, Delta, E)`.

A diagnostic invocation MUST return a versioned record even when no actionable cause is found. The record distinguishes observed discrepancy, candidate explanation, experiment outcome and qualified conclusion. It MUST support multiple competing explanations and an unresolved outcome.

The two central questions are:

- Residual: Which expected intelligence, evidence or contract is missing, violated or insufficiently expressed?
- Directional: Which next observation, controlled intervention or learning task is justified by the current evidence?

A direction is a proposal, not authorization to modify a production method or control setting.

## 3. Diagnostic observability across five planes

| Plane | Observable objects | Example diagnostic target |
|---|---|---|
| Object | Elementary CCC, composition tree, typed links, support | Incorrect segment boundary or lost transition |
| Knowledge | CCC Curve Family, representative, membership predicate | Inappropriate family assignment |
| Method | Transformation, generation method, dispatch path | Incorrect anchor or applicability rule |
| Control | Settings tree, effective control, closure trace | Incompatible threshold or inherited constraint |
| Diagnostic | Residual classifier, localization method, experiment history | Repeated false localization or missing diagnostic capability |

The diagnostic plane MAY itself be investigated. Its recursive invocation MUST be bounded by external meta-control. CDE is a cross-plane evolution mechanism, not an additional mandatory intelligence plane.

Execution traces SHOULD include input snapshot, knowledge-time cutoff, selected method and fitted state, effective control, intermediate outputs, branch decisions, evidence references and resource usage. Missing telemetry MUST be represented as missing evidence rather than silently imputed.

## 4. Residual taxonomy

A residual is a typed discrepancy relative to a declared expectation and metric. Its record MUST identify the contract, observed value, expected value or admissible domain, units, tolerance, evidence support and uncertainty. A residual may be numerical, structural, procedural or evidential.

| Code | Meaning |
|---|---|
| RDI_FRAME_MISMATCH | Incompatible X-Y framing or anchor |
| RDI_SUPPORT_GAP | Missing or inconsistent observation support |
| RDI_STRUCTURE_LOSS | Required node, link or transition not preserved |
| RDI_FAMILY_MISMATCH | Family membership contract not satisfied |
| RDI_METHOD_INAPPLICABLE | Invoked method outside its qualified scope |
| RDI_CONTROL_CONFLICT | Effective control is inconsistent or unauthorized |
| RDI_DEPENDENCY_STALE | Stale version or derived dependency |
| RDI_PATH_FAILURE | Calling path or dispatch decision violates contract |
| RDI_MISSING_CAPABILITY | No registered capability addresses a qualified need |
| RDI_EVIDENCE_INSUFFICIENT | Evidence cannot discriminate explanations |
| RDI_DIAGNOSTIC_FAILURE | Diagnostic method itself fails its contract |
| RDI_BUDGET_EXHAUSTED | Authorized investigation budget reached |

Codes are observations or classifications, not automatic causal conclusions. Multiple codes MAY coexist. An unusual market trajectory MUST NOT be classified as a software fault solely because it differs from historical patterns.

## 5. Two-phase localization

Phase I retrieves candidates using the failed contract, support intersection, VSBI, versioned dependency graph, execution trace and registered diagnostic methods. Candidate localization SHOULD begin at the coarsest useful scope and drill down only where evidence justifies it.

Phase II evaluates each candidate against direct evidence, alternative explanations, counterexamples and controlled experiments. A candidate may be a node, link, path, missing capability or cross-plane interaction. The system MUST retain the localization scope and the reasons for ranking candidates.

For an initial affected set W and a dependency graph G directed from prerequisites to dependents, the forward impact set is `W union Reachable_G(W)`. Diagnostic search also traverses upstream prerequisites of failed outputs. Upstream suspicion and downstream impact MUST remain distinct. Missing dependency information requires conservative scope expansion or abstention.

## 6. Diagnostic method dispatch

A diagnostic method is a registered computational capability with its own applicability predicate, input/output contract, control requirements, evidence requirements, cost model and qualification history. Examples include replay comparison, boundary inspection, constraint conflict extraction, transformation reconstruction and dispatch trace analysis.

The MVP SHOULD use deterministic diagnostic dispatch keyed by residual type, plane, available evidence and execution mode. An LLM MAY propose additional hypotheses or tests, but its generated explanation is not execution evidence. Candidate ranking MUST NOT be presented as calibrated causal probability unless calibration has been established.

Diagnostic method selection can itself produce a residual. A missing diagnostic method may generate a learning proposal under SPEC-012, subject to deduplication, novelty checks and resource limits.

## 7. Diagnostic case schema

The following YAML is illustrative logical schema, not a machine-validated serialization standard.

```yaml
case_id: diag-001
schema_version: '0.1.0'
base_generation: gen-017
execution_ref: run-042
observation_snapshot_ref: obs-008
knowledge_time_cutoff: '2026-12-08T12:00:00Z'
method_ref: normalize-relative@1
control_ref: merge-control@3
perspective_ref: shape-comparison@1
residuals:
  - code: RDI_FAMILY_MISMATCH
    contract_ref: family-A-membership@2
    metric: max_absolute_deviation
    observed: 0.01
    tolerance: 0.005
    unit: relative_return
    evidence_refs: [trace-042, obs-008]
candidate_refs: [hyp-001, hyp-002, hyp-003]
experiment_refs: []
status: LOCALIZED
remaining_budget:
  trials: 4
  recursion_depth: 1
```

All references MUST resolve to immutable versions or explicitly identify unavailable evidence. Diagnostic status MUST NOT overwrite the original execution result.

## 8. Candidate explanation schema

```yaml
hypothesis_id: hyp-001
case_ref: diag-001
target:
  plane: Method
  kind: NODE
  object_ref: normalize-relative@1
claim: incorrect normalization anchor
supporting_evidence_refs: [trace-042]
contrary_evidence_refs: []
missing_evidence: [anchor-replay]
competing_hypothesis_refs: [hyp-002, hyp-003]
proposed_test: replay_with_verified_anchor
rank: 1
status: CANDIDATE
```

A rank expresses investigation priority only. The target kind MAY be NODE, LINK, PATH, MISSING_CAPABILITY or INTERACTION. A hypothesis MUST be falsifiable within its declared scope or be marked exploratory. Missing capability claims require a documented search of the registered capability space; they do not establish universal absence.

## 9. Controlled Delta experiment schema

![Diagnostic method learning and controlled Delta experiments](../figures/Fig-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.png)

```yaml
experiment_id: exp-001
case_ref: diag-001
hypothesis_ref: hyp-001
base_generation: gen-017
baseline_execution_ref: run-042
intervention:
  operation: REVISE
  target_ref: normalize-relative@1
  field: anchor
  candidate_value_ref: verified-anchor-008
fixed_context:
  observation_snapshot_ref: obs-008
  control_ref: merge-control@3
  perspective_ref: shape-comparison@1
  random_seed: 42
acceptance:
  primary_metric: max_absolute_deviation
  maximum: 0.005
  regression_suite_ref: normalization-regression@1
  preserve_information_contract: true
status: PROPOSED
result_ref: null
```

The experiment MUST declare what changes and what remains fixed. It MUST execute in isolation from qualified production state. When interactions are suspected, a bounded factorial or multi-factor design MAY be used; single-factor tests are not sufficient to rule out interactions. Failed and inconclusive experiments MUST be retained.

## 10. Two-Ways CCC diagnostic qualification

Forward qualification tests whether the proposed explanation and intervention predict the observed discrepancy and its expected change. Reverse qualification searches for counterexamples, alternative explanations, regression failures and scope violations.

For a lower-is-better residual metric, define `gain = baseline_residual - intervention_residual`. Positive gain alone is insufficient. Qualification also requires applicable control, evidence integrity, information preservation, acceptable regression outcomes and an authorized scope.

The MVP uses explicit PASS, FAIL and UNKNOWN per criterion. UNKNOWN on a mandatory criterion prevents qualification. A controlled intervention supports a scoped causal explanation only to the extent that confounding factors and competing explanations have been addressed. Observational association alone does not establish causation.

## 11. Synthetic worked example

Use the normalized seed curves from SPEC-002 and SPEC-007:

| Progress | A | B | C |
|---:|---:|---:|---:|
| 0.0 | 0 | 0 | 0 |
| 0.5 | 0.02 | 0.02 | 0.03 |
| 1.0 | 0.04 | 0.04 | 0.04 |

Family A uses representative A and maximum absolute deviation tolerance 0.005. Curve C has residual 0.01, so its membership fails. Its two slopes are 0.06 and 0.02; A has slopes 0.04 and 0.04. The slope-transition residual is therefore structurally informative.

Three competing explanations are proposed: incorrect framing anchor, overly restrictive control, and a genuine shape difference not represented by the current family.

| Controlled trial | Expected illustrative result | Interpretation |
|---|---|---|
| Replay with independently verified identical anchor | Residual remains 0.01 | Does not support anchor error in this case |
| Increase tolerance to 0.012 in sandbox | Numerical membership passes | Changes acceptance, not the residual or underlying shape |
| Preserve C as a candidate heterogeneous structural branch | C represented with its original transition | Preserves difference; branch qualification remains pending |

The tolerance intervention MUST NOT be interpreted as proof that the old control was wrong. The new setting requires independent evidence and authorization. The branch MUST NOT be promoted to a qualified family from this single example. The preferred investigative direction is to retain the original qualified family, preserve C and its transition, and seek additional observations to distinguish legitimate variation from a reusable new family.

These are calculated synthetic outcomes, not executed experiments or market findings.

## 12. Diagnostic state machine

`OBSERVED -> CLASSIFIED -> LOCALIZED -> EXPERIMENT_PROPOSED -> EXPERIMENTED -> EVALUATED`

From EVALUATED, the case may transition to `SUPPORTED`, `REFUTED`, `UNRESOLVED` or `ESCALATED`. A supported explanation may produce a `DELTA_PROPOSED` or `LEARNING_PROPOSED` record. Neither transition commits an intelligence change. SPEC-011 governs evolution qualification and commit.

A case MAY return to localization when new evidence arrives. Each iteration MUST consume an explicit budget and retain prior history. Exhaustion MUST produce an unresolved or escalated outcome rather than a fabricated diagnosis.

## 13. API contracts

| Operation | Required output |
|---|---|
| observe_failure(run_ref) | Immutable observation and residual candidates |
| classify_residual(observation, contract) | Typed residual records |
| localize(case, scope, budget) | Ranked candidates and localization trace |
| dispatch_diagnostic(case, candidates) | Applicable diagnostic method or abstention |
| propose_experiment(hypothesis, control) | Authorized candidate experiment or rejection |
| execute_isolated(experiment) | Versioned trial evidence |
| qualify_diagnosis(case, evidence) | Scoped verdict and remaining uncertainty |
| propose_delta(case, verdict) | Candidate CDE Delta and impact scope |
| propose_learning(case, residual) | Deduplicated learning trigger or rejection |

All operations MUST record version dependencies. Mutation-capable operations MUST enforce external authorization; diagnostic operations SHOULD be read-only by default.

## 14. Reference algorithm

```text
investigate(run, budget):
    case = observe_and_classify(run)
    while budget.allows_iteration():
        candidates = localize(case, budget)
        if candidates.empty(): return unresolved(case)
        method = dispatch_diagnostic(case, candidates)
        if method.unavailable():
            propose_learning_if_eligible(case)
            return unresolved(case)
        trial = propose_experiment(method, case)
        if not authorized(trial): return escalated(case)
        evidence = execute_isolated(trial)
        budget.charge(evidence.actual_cost)
        verdict = qualify_diagnosis(case, evidence)
        append_history(case, verdict)
        if verdict.supported():
            return propose_delta_or_learning(case, verdict)
        if no_new_discriminating_test(case): break
    return unresolved(case)
```

The scheduler MUST reserve budget before execution and account for actual cost. Duplicate hypotheses and experiments SHOULD be suppressed by canonical signatures. Termination does not imply diagnostic completeness.

## 15. Local evolution and preservation

Internal RDI proposes a localized write set, required dependency closure, preconditions, expected postconditions and regression tests. CDE MUST preserve original observations, prior qualified generations and the diagnostic lineage. A stale base generation requires revalidation before commit.

A successful local repair MAY justify REVISE, COMPLETE, SPECIALIZE, BRANCH, EXTEND or INVALIDATE. RECONSTRUCT remains necessary when dependency scope cannot be bounded or global transformation changes invalidate local assumptions. Logical rollback does not undo external effects; the MVP therefore restricts trials to isolated computational state.

## 16. Diagnostic learning and proliferation

Repeated residuals may expose a reusable diagnostic method rather than a one-off repair. Candidate learning tasks include residual classification, dependency localization, experiment selection, conflict resolution, missing-intelligence discovery and regression evaluation.

A trigger MUST identify its parent learning task, residual evidence, proposed capability, novelty, acceptance criteria and budget. SPEC-012 governs admission and proliferation accounting. A newly qualified diagnostic method may reinforce later method learning if controlled evaluation demonstrates reduced investigation cost, improved localization accuracy or better qualification outcomes on independent tasks. More diagnostic tasks alone do not establish capability growth.

## 17. MVP conformance and evaluation

The following tests are proposed and have not been executed.

| ID | Test and required behavior |
|---|---|
| T01 | Reproduce residual from pinned observation and method versions |
| T02 | Distinguish raw observation from derived interpretation |
| T03 | Missing telemetry yields UNKNOWN rather than invented evidence |
| T04 | Localize injected node fault within declared scope |
| T05 | Localize injected link fault without conflating adjacent nodes |
| T06 | Preserve competing explanations for ambiguous residual |
| T07 | Separate upstream suspicion from downstream impact |
| T08 | Expand scope when dependency information is incomplete |
| T09 | Reject unauthorized control relaxation |
| T10 | Preserve original state after isolated experiment |
| T11 | Record failed experiment and contrary evidence |
| T12 | Detect interaction in a synthetic two-factor fault case |
| T13 | Reject positive gain with failed mandatory regression |
| T14 | Prevent stale-generation Delta commit |
| T15 | Stop at trial, cost or recursion limit |
| T16 | Deduplicate repeated learning triggers |
| T17 | Abstain when causal alternatives remain unresolved |
| T18 | Preserve qualified unaffected intelligence after accepted repair |

Compare against full recomputation, trace-only diagnosis, fixed rule-based fault localization and conventional dependency-aware debugging. Measure localization precision and recall on injected faults, abstention quality, time and cost to qualified diagnosis, regression rate, and retained qualified capability. Use chronological holdout for market data and separate synthetic ground truth from observational cases. Report diagnostic overhead and negative results. No trading performance claim follows from diagnostic conformance.

## 18. Boundaries and related documents

The MVP assumes versioned deterministic traces, explicit dependencies, finite diagnostic budgets and fixed external meta-control. Learned diagnostic dispatch, dynamic dependency discovery and higher-order diagnostic learning remain research directions. YAML examples require formal schema implementation; the conformance suite requires execution. Figure and document links are planned repository-relative references.

- [MCN-MLP-012 — Internal RDI and Cross-Plane Fault Localization](../papers/MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [MCN-MLP-013 — Diagnostic Method Learning and Controlled Delta Experiments](../papers/MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [SPEC-006 — Online Localization and In-Situ Delta Protocol](SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-009 — Control Closure and Meta-Control Protocol](SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC-011 — Localized Method Evolution and Branching Protocol](SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [EX-010 — Internal RDI Fault Localization Lab](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [Residual and Directional Intelligence (RDI)](https://github.com/sizhet/Residual-and-Directional-Intelligence)

> Diagnose before evolving, distinguish evidence from explanation, preserve qualified intelligence, and let unresolved residuals guide the next justified learning operation.
