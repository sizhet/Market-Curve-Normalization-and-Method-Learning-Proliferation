# SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed specification; implementation and empirical validation pending.

![Endogenous method learning proliferation](../figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

## 1. Purpose and normative language

This specification defines how a method-learning process may discover further learning problems, organize their dependencies, acquire qualified methods, and test whether those methods reinforce subsequent learning. It completes the engineering interface between structural composition, method dispatch, control intelligence, Internal RDI, and localized CDE evolution.

MUST denotes a proposed mandatory conformance requirement; SHOULD denotes a recommended design; MAY denotes an optional capability. These requirements are not claims of an existing implementation.

The central research question is not whether a system can generate more tasks, but whether qualified intelligence can generate further useful intelligence under bounded resources while preserving acquired capabilities.

## 2. Scope and distinctions

The protocol MUST distinguish four levels of evidence:

| Level | Observable event | Required evidence |
|---|---|---|
| L1 — Problem proliferation | A distinct actionable learning problem is admitted | Trigger provenance, novelty and admission record |
| L2 — Method acquisition | A candidate method becomes qualified | Independent evaluation and applicability contract |
| L3 — Operational reuse | A qualified method is invoked in another eligible task | Invocation and outcome records |
| L4 — Learning reinforcement | Reuse improves subsequent learning | Controlled comparison against a matched baseline |

Neither L1 nor L2 implies L4. More tasks, longer calling paths, more tokens, more branches, and higher model confidence are not sufficient evidence of improved intelligence.

A fixed task decomposition is a valid baseline. A child problem counts as endogenous only if its admission depends on evidence obtained during execution or evaluation, rather than merely executing a predeclared decomposition. A predeclared trigger rule can discover an endogenous problem; the rule's existence does not make the particular problem predetermined.

## 3. Learning problem and trigger semantics

Represent a learning operation as

$$ML(P;K,C,B) \rightarrow (M,E,\mathcal R),$$

where $P$ is a problem contract, $K$ is the pinned knowledge generation, $C$ is effective control, $B$ is a resource budget, $M$ is a set of candidate methods, $E$ is evidence, and $\mathcal R$ is a set of residuals. The method set may be empty.

A trigger proposal is a typed transformation from execution evidence into a candidate problem. Admission is a separate operation. A residual MUST NOT automatically become an admitted task.

| Trigger type | Example | Admission question |
|---|---|---|
| DECOMPOSITION | Alignment reveals an unresolved anchor-selection subproblem | Was the subproblem discovered during execution? |
| RESIDUAL | Normalized curves retain systematic structural differences | Is there a testable learning target? |
| CONTROL | A fixed threshold fails across qualified families | Can a bounded settings-selection method be evaluated? |
| QUALIFICATION | Existing evaluators cannot distinguish competing hypotheses | Can an improved evaluator be tested independently? |
| TRANSFER | A qualified method fails in a new perspective | Is there a distinct transfer contract and evidence set? |

Internal RDI may produce any of these triggers. Trigger type is not a causal diagnosis.

## 4. Method Learning Trigger Graph

Define a typed graph $G=(V,E)$ with immutable versioned nodes and directed edges. The graph is an evidence-bearing organization, not merely a task queue.

Node types: PROBLEM, ATTEMPT, RESIDUAL, TRIGGER, METHOD_VERSION, QUALIFICATION, INVOCATION, REINFORCEMENT_EVALUATION.

Edge types: ATTEMPTS, PRODUCES, MOTIVATES, PROPOSES, ADMITS, QUALIFIES, USES, SUPERSEDES, EVALUATES, REINFORCES.

The admission lineage MUST be acyclic: a newly admitted problem can reference only already existing source events. Multiple parents may motivate one canonical problem. Reuse and feedback may create cycles in a projected capability graph, but the time-ordered event graph MUST remain acyclic. A repeated attempt is a new event, not a mutation of its predecessor.

A REINFORCES edge MUST reference a completed comparative evaluation; an intended benefit is represented as a hypothesis instead.

## 5. Problem and trigger schema

The following YAML is illustrative, not a machine-validated schema.

```yaml
problem:
  id: P-merge-control-01
  version: 1
  objective: learn a scoped merge threshold selection method
  perspective: normalized-slope-transition
  input_contract: qualified-curve-segments-v1
  output_contract: threshold-policy-v1
  acceptance_contract: held-out-fidelity-and-cost-v1
  knowledge_generation: G17
  control_ref: CTRL-merge-v3
  canonical_key: merge-threshold-selection-slope-v1
  status: ADMITTED
  budget_ref: B-child-01
trigger:
  id: T-01
  type: CONTROL
  source_attempt: A-root-01
  residual_refs: [R-merge-01]
  proposed_problem: P-merge-control-01
  discovery_mode: ENDOGENOUS
  evidence_refs: [EV-merge-01]
  admission_decision: ADMITTED
  admission_policy_version: AP-1
```

IDs MUST be unique within the namespace. References MUST resolve to pinned versions. Canonical keys are deduplication hints, not proof of semantic equivalence. The admission decision MUST retain the rationale and the evidence available at decision time.

## 6. Admission and duplicate control

Admission MUST check authorization, evidence provenance, a testable objective, a bounded scope, a distinct acceptance contract, novelty relative to existing problems, and an available budget. Unknown evidence MUST remain unknown rather than be converted into a negative result.

A proposal may be ADMITTED, LINKED_EXISTING, DEFERRED, REJECTED, or BLOCKED. Linking an existing problem preserves provenance without incrementing the distinct-problem count. A deferred proposal may later be reconsidered with new evidence or resources. Repeated proposals without materially new evidence SHOULD be suppressed.

Novelty is relative to the registry snapshot and declared perspective. A materially different applicability or evaluation contract may justify a new problem even if its textual description resembles an existing problem. Conversely, paraphrases generated by an LLM MUST NOT be counted as distinct problems merely because their wording differs.

## 7. Meta-control and bounded scheduling

External Meta-Control (SPEC-009) MUST authorize all learning operations. Child allocations MUST be reserved atomically from the remaining root budget, including compute, wall time, attempts, and permitted depth. Concurrent children MUST NOT independently spend the same remaining budget.

```yaml
budget:
  id: B-root-01
  max_attempts: 20
  max_depth: 3
  max_admitted_children: 8
  max_compute_units: 100
  max_wall_seconds: 600
  reserved_compute_units: 20
  policy_version: META-1
  on_exhaustion: DEFER_AND_REPORT
```

These numbers are illustrative engineering settings, not recommended universal defaults. Actual consumption and reservations MUST be recorded separately. Unused reservations MAY be returned. A scheduler SHOULD prioritize expected evidence value, potential reuse, cost, and urgency, subject to hard constraints. It MUST NOT use an unqualified predicted benefit to override a protected constraint.

Termination conditions include budget exhaustion, no admissible proposals, cancellation, repeated non-progress, and a satisfied objective. Termination does not imply that all residuals have been resolved.

## 8. Protocol state machine

Problem lifecycle: PROPOSED → ADMITTED → QUEUED → RUNNING → EVALUATING → RESOLVED or UNRESOLVED. DEFERRED, REJECTED, BLOCKED, and CANCELLED are separately recorded outcomes. A resolved problem can generate new proposals without being reopened.

Method lifecycle: CANDIDATE → EVALUATING → QUALIFIED or REJECTED; a qualified version may later become SUPERSEDED or INVALIDATED through SPEC-011. A candidate MUST NOT be dispatched as a qualified method. Experimental invocation is allowed only in an isolated, authorized context.

All transitions MUST be idempotent under replay. A transition event MUST include its previous state, new state, reason, actor, and evidence references.

## 9. Execution and qualification

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

Each attempt MUST pin the input evidence, method versions, control generation, and evaluation contract. Chronological market-data splits MUST respect knowledge-time availability. Training, selection, and final evaluation evidence MUST be separated; repeated tuning on the final holdout invalidates its independence.

Two-Ways CCC qualification MUST consider both supporting evidence and contrary evidence, including regression on protected prior capabilities. Qualification is scoped, not universal. A candidate that improves one family but damages another may require specialization or branching under SPEC-011.

A qualified method and its dispatch association MUST be committed atomically or exposed through a consistent generation pointer. Failed transactions MUST NOT expose partially qualified intelligence. Raw evidence and failed attempts remain auditable independently of the intelligence commit.

## 10. Reinforcement evaluation schema

```yaml
reinforcement_evaluation:
  id: RE-01
  method_version: M-diagnostic-v2
  target_problem_family: merge-diagnosis
  baseline: fixed-diagnostic-dispatch-v1
  treatment: qualified-diagnostic-dispatch-v2
  evaluation_split: chronological-held-out-v1
  matched_budget: true
  metrics:
    - qualified_resolution_rate
    - compute_per_qualified_resolution
    - protected_regression_rate
  evidence_refs: []
  status: PLANNED
  conclusion: NOT_EVALUATED
```

A reinforcement evaluation MUST specify a baseline, target population, evaluation horizon, resource accounting, protected contracts, and uncertainty reporting. It SHOULD use paired or randomized comparisons where appropriate. Learning and maintenance costs MUST be reported separately from marginal invocation costs and included in lifecycle comparisons. An improvement in cost alone does not establish reinforcement if resolution quality or protected capabilities degrade beyond declared bounds.

## 11. Proliferation metrics

For a closed cohort of distinct processed problems $P_g$ at lineage depth $g$, let $A_{g+1}$ be the distinct newly admitted endogenous child problems attributed to that cohort under a declared attribution policy.

$$k_{ML,g}=\frac{|A_{g+1}|}{|P_g|}.$$

If the denominator is zero, the metric is undefined. Shared children MUST be counted once globally; cohort attribution MUST be declared, for example by first admission or fractional attribution. Report cohort size, observation horizon, unresolved tasks, and deferred proposals. Open cohorts MUST be labeled censored or provisional.

Additional metrics SHOULD include admission yield (distinct admissions / proposals), qualification yield (qualified candidate versions / evaluated candidates), reuse coverage, protected regression rate, and lifecycle cost per qualified resolution. Zero denominators MUST be reported as undefined.

A value of $k_{ML}>1$ indicates more admitted child problems than processed parents under the stated counting policy. It does not imply exponential intelligence growth, autonomous self-improvement, or even useful method acquisition. The neutron multiplication analogy motivates measurement but does not establish independent offspring, stationarity, or a branching-process law.

## 12. Illustrative market-curve experiment

Use normalized seed curves A and B = [0, 0.02, 0.04], and C = [0, 0.03, 0.04] on progress coordinates [0, 0.5, 1]. A/B form an illustrative reference; C has maximum residual 0.01 against a tolerance of 0.005.

The root learning attempt discovers three candidate problems: P1, whether alignment preserves the relevant anchor; P2, whether the family-specific control policy is appropriate; P3, whether a transition-aware representative is needed. A fourth proposal paraphrases P2 and is linked rather than admitted. Assume all three distinct problems pass the admission gate for this synthetic example.

| Cohort | Processed | Proposals | Distinct admitted children | k_ML |
|---|---:|---:|---:|---:|
| Root | 1 | 4 | 3 | 3.0 |
| Children | 3 | 3 | 2 | 0.667 |

The second cohort is hypothetical and illustrates that proliferation need not increase monotonically. Suppose P1 confirms the anchor and produces no new method; P2 produces a candidate control policy; P3 produces a candidate transition representation. Neither candidate is qualified by this example. C fitting its own representative exactly is not independent evidence of generalization.

A later held-out experiment could compare fixed diagnostic dispatch with a qualified learned diagnostic method. For illustration only, if both resolve 8 of 10 tasks under the same quality constraints, with total evaluation compute of 100 versus 70 units, the observed evaluation cost per resolution is 12.5 versus 8.75. This is a 30% reduction in evaluation cost per resolution, not a measured lifecycle saving. If acquisition cost is 60 units and each comparable future batch saves 30 units, two batches break even before maintenance costs; more than two are needed for positive net savings under those assumptions.

## 13. API contracts

| API | Required result |
|---|---|
| propose_trigger(attempt, residual, evidence) | Versioned trigger proposal |
| resolve_problem_identity(proposal, registry) | Novel, equivalent, or uncertain decision |
| admit_problem(proposal, control, budget) | Admission record and reservation |
| schedule_problem(problem, generation) | Authorized execution lease |
| record_attempt(lease, result) | Immutable attempt and residual records |
| qualify_method(candidate, evaluation) | Scoped qualification decision |
| commit_method_delta(candidate, qualification) | Consistent generation or conflict |
| record_reuse(method, invocation) | Versioned operational evidence |
| evaluate_reinforcement(cohort, baseline) | Comparative evaluation record |
| summarize_proliferation(cohort, policy) | Counts, metrics, censoring and attribution |

All APIs MUST support explicit failure outcomes and traceable version references. Retrying a request MUST NOT duplicate admission, reservation, or commit.

## 14. Reference algorithm

```text
initialize root problem and authorized budget
while scheduler has eligible work and budget remains:
    lease = reserve_and_schedule(next_problem)
    attempt = execute_with_pinned_context(lease)
    record_attempt(attempt)
    for candidate in attempt.methods:
        q = independent_qualification(candidate)
        if q.passed:
            commit_consistent_delta(candidate, q)
    for residual in attempt.residuals:
        for proposal in bounded_trigger_generation(residual):
            identity = resolve_problem_identity(proposal)
            if identity.equivalent:
                link_existing(proposal, identity)
            else:
                admit_or_defer_under_meta_control(proposal)
    reconcile_reservations_and_consumption(lease)
    record_terminal_or_unresolved_outcome(attempt)
report_cohort_metrics_and_unresolved_residuals()
```

Qualification, trigger generation, and diagnostic recursion consume the same authorized resource envelope. Errors MUST release or reconcile reservations. Reinforcement evaluation is a separately authorized operation, not an automatic conclusion of the loop.

## 15. Residual codes

| Code | Meaning |
|---|---|
| MLP_EVIDENCE_MISSING | Trigger lacks adequate provenance |
| MLP_OBJECTIVE_UNTESTABLE | No operational acceptance contract |
| MLP_DUPLICATE | Existing canonical problem linked |
| MLP_IDENTITY_UNCERTAIN | Novelty cannot yet be resolved |
| MLP_BUDGET_EXHAUSTED | No authorized resource allocation |
| MLP_DEPTH_LIMIT | Recursive depth boundary reached |
| MLP_LINEAGE_CYCLE | Invalid admission lineage |
| MLP_QUALIFICATION_FAILED | Candidate failed scoped evaluation |
| MLP_REGRESSION | Protected capability degraded |
| MLP_COMMIT_CONFLICT | Pinned generation changed |
| MLP_REUSE_UNQUALIFIED | Invocation outside qualified scope |
| MLP_REINFORCEMENT_UNPROVEN | Comparative evidence insufficient |
| MLP_NO_PROGRESS | Repeated attempts without material evidence gain |

## 16. LLM-SI hybrid interface

An LLM MAY propose problems, competing hypotheses, method candidates, and semantic duplicate candidates. SI structures retain provenance, enforce scope and budget, execute numerical checks, and maintain qualified method versions. Neither an LLM explanation nor embedding similarity is sufficient for qualification.

A frozen LLM may exhibit inference-time candidate proliferation without parameter updates. External persistence and qualified reuse are distinct from learning within model weights. Evidence of this protocol operating around an LLM does not establish the internal neural mechanism of method-learning proliferation. Bidirectional distillation remains a research direction requiring separate evaluation.

## 17. Proposed MVP conformance tests

| ID | Test | Expected behavior |
|---|---|---|
| T01 | Valid residual trigger | Provenance retained |
| T02 | Missing evidence | Admission blocked or deferred |
| T03 | Paraphrased problem | Linked, not double counted |
| T04 | Shared child | One canonical admission |
| T05 | Fixed decomposition | Not counted as endogenous |
| T06 | New execution-dependent subproblem | Eligible for endogenous admission |
| T07 | Admission lineage cycle | Rejected |
| T08 | Concurrent reservations | No overspending |
| T09 | Depth exhaustion | Deferred with reason |
| T10 | Replayed admission | No duplicate reservation |
| T11 | Failed method qualification | No qualified dispatch |
| T12 | Holdout leakage | Evaluation invalidated |
| T13 | Protected regression | Commit blocked or scoped branch proposed |
| T14 | Generation conflict | No partial commit |
| T15 | Reuse outside scope | Rejected or experimental only |
| T16 | Zero metric denominator | Undefined reported |
| T17 | Open cohort | Censoring reported |
| T18 | No comparative evidence | No REINFORCES edge |
| T19 | Repeated non-progress | Bounded termination |
| T20 | Matched reinforcement comparison | Cost, quality and uncertainty recorded |

These tests are proposed and have not been executed. Baselines SHOULD include fixed decomposition, conventional workflow scheduling, residual-driven search without persistent method reuse, and LLM-only proposal generation under matched budgets. Ablations SHOULD isolate trigger discovery, deduplication, control, qualification, and reuse. No trading profitability claim follows from protocol conformance.

## 18. Integration and research relay

This specification depends on [SPEC-007](SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md), [SPEC-008](SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md), [SPEC-009](SPEC-009-Control-Closure-and-Meta-Control-Protocol.md), [SPEC-010](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md), and [SPEC-011](SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md).

Research foundations: [MCN-MLP-015](../papers/MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md), [MCN-MLP-016](../papers/MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md), [MCN-MLP-017](../papers/MCN-MLP-017-LLM-as-a-Potential-Pioneer-of-Implicit-Method-Learning-Proliferation.md), and [MCN-MLP-018](../papers/MCN-MLP-018-LLM-SI-Integrated-Growing-Intelligence-and-Cross-Domain-Relay.md).

Validation relay: [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md), [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md), and [Proliferation Metrics](../research/PROLIFERATION-METRICS.md).

Open research includes learned trigger selection, semantic problem identity, cross-domain transfer, lifecycle economics, and controlled reinforcement of diagnostic and control meta-methods. The MVP uses explicit typed records, finite budgets, deterministic admission policies, and external authorization. These are provisional design choices, not assertions of optimality. Repository links and figures are planned references to be checked before release.

**Engineering principle:** Let qualified intelligence discover further learning problems, let evidence determine which methods deserve preservation, and let controlled comparative evaluation determine whether the ability to learn has actually grown.
