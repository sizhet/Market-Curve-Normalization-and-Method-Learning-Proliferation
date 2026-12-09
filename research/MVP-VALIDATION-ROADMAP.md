# MVP Validation Roadmap

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | 2026-12-08  
Status: Proposed implementation and validation plan; not a completed system benchmark.

![Integrated growing intelligence architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

## 1. Purpose and scope

The MVP connects a bounded market-curve normalization problem to an explicit, growing method-learning system. Its purpose is to establish reproducible computational contracts before attempting generalized intelligence claims. The first application is structural normalization, not price prediction, trading execution, or profitability estimation.

Track A constructs usable curve representations and normalization methods. Track B uses actual failures, missing capabilities and control conflicts from Track A to discover and qualify further methods. Neither track requires autonomous code deployment, unrestricted recursive learning or parameter updates to an LLM.

The governing principle is to preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence within independently governed boundaries.

## 2. Evidence and release boundaries

The existing papers, specifications and reference examples constitute the design and finite-fixture starting point. See [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) for the recorded evidence inventory. Passing a reference fixture is not equivalent to passing an independent comparative experiment. The roadmap distinguishes:

| Level | Deliverable | Evidence required |
|---|---|---|
| E0 | Specification | Explicit contracts, assumptions and failure states |
| E1 | Reference computation | Reproducible finite fixtures and counterexamples |
| E2 | Integrated MVP | End-to-end replay, persistence and regression tests |
| E3 | Comparative validation | Held-out cases, competitive baselines, matched resources |
| E4 | Transfer and reinforcement | Independent subsequent learning tasks and domain transfer |

These roadmap evidence levels are distinct from proliferation levels L1–L4. No stage completion is inferred merely from a published document. All implementation gates below start as NOT_EVALUATED until evidence is attached.

## 3. Two-track architecture

Track A implements the Object and Knowledge planes, with Method Dispatch and explicit normalization contracts. Track B progressively implements the Control and Diagnostic planes and a bounded learning trigger graph. CDE is a cross-plane versioned evolution mechanism, not a sixth independent source of truth.

The shared substrate comprises immutable evidence snapshots, knowledge-time cutoffs, typed identities, dependency edges, qualification records and a versioned registry. The external meta-controller owns resource limits, authorization and publication decisions. A candidate method or control policy cannot change these limits.

A practical first implementation may use Python, NumPy, SQLite and pytest, with a deterministic single-process worker. These are proposed choices rather than required SI technologies. A later SI-SQL service may expose the same contracts over a relational database. No distributed infrastructure is necessary for the first milestone.

## 4. Stage-gated implementation sequence

| Stage | Track | Deliverable | Required predecessor | Hypotheses | Relay |
|---|---|---|---|---|---|
| S0 | Shared | Evidence substrate and replay harness | None | All | RP-MCN-001, 007 |
| S1 | A | Causal framing and elementary CCC | S0 | H01–H02 | RP-MCN-001 |
| S2 | A | Composition, indexing and alignment | S1 | H02–H03 | RP-MCN-002 |
| S3 | A | Online growth and family–method dispatch | S2 | H04–H05 | RP-MCN-002 |
| S4 | B | Scoped controls, closure and internal RDI | S3 | H06–H08 | RP-MCN-003 |
| S5 | B | Localized CDE and controlled trigger admission | S4 | H09–H10 | RP-MCN-003, 005, 007 |
| S6 | B | Persistent acquisition and operational reuse | S5 | H10–H11 | RP-MCN-004, 005 |
| S7 | B | Independent reinforcement and live LLM comparison | S6 | H11–H12 | RP-MCN-004, 006 |
| S8 | A+B | Market robustness and restricted cross-domain relay | S7 | H01–H12, scoped transfer | RP-MCN-008 |

S8 is a proposed full-program milestone, not a prerequisite for useful Track A software. Market-data pilot preparation can proceed earlier under S0–S3 gates; claims of integrated reinforcement require S7 evidence. Work may proceed in parallel, but publication gates retain their declared dependencies.

## 5. S0 — Evidence substrate and reproducibility

Implement immutable raw observations, event time, availability time, ingestion time, source revisions and snapshot identifiers. Separate evidence admission from intelligence publication. Record configuration, code version, random seeds, dataset hash, environment and evaluation contract for every run.

Minimum tables: observation, snapshot, snapshot_member, method_version, fitted_state, control_version, qualification, dependency_edge, experiment_run and artifact_hash. Use explicit foreign keys and unique event identifiers. An append-only audit log records rejected and deferred actions as well as successful ones.

Acceptance: replay identical input and configuration deterministically within declared numerical tolerance; reject future-available observations from causal snapshots; preserve old generations after revision; detect duplicate events and missing provenance. Test late insertion, retraction and conflicting revision. Any leakage or missing mandatory provenance blocks dependent stages.

## 6. S1 — Framing and elementary representation

Implement SPEC-001–003 and EX-001–002. Separate X framing, Y framing, alignment, fitted state and reconstruction contract. Begin with identity, origin shift, duration scaling, absolute displacement and relative displacement. Explicitly reject invalid domains; never silently substitute a denominator or perspective.

Represent each elementary interval with support, endpoints, slope, frame identity, evidence references and transition links. A structural sentence preserves ordering and heterogeneous transitions. CCC Encoding may support retrieval but cannot replace source evidence.

Test A/B/D equivalent normalized shapes, C internal shape difference, E zero anchor, F timing difference and G amplitude difference using the respective lab-local fixtures. Do not assume identifiers across examples refer to identical curves.

Compare raw/resampled, min-max, z-score and DTW-family baselines where appropriate. Evaluate reconstruction, correspondence, invariance and information loss independently. A retrospective endpoint frame must not be reported as causal online normalization.

Gate: all mandatory domain and provenance tests pass; no leakage; reconstruction within the declared preservation class. Comparative H01–H02 results remain separate from functional acceptance.

## 7. S2 — Composition and multi-granularity organization

Implement SPEC-004–005 and EX-003–005. Start with ordered, gap-free elementary supports. Homogeneous merge requires whole-support qualification; heterogeneous composition retains child identities and boundary transitions. Distinguish object composition, knowledge differential organization and method dispatch trees.

Implement a simple interval index before optimizing a Variable-size Block Index. Compare exact overlap/containment results against exhaustive scanning. Frontiers must cover each elementary edge exactly once. Use certified approximation bounds only under a common metric and support.

Required counterexamples: slopes 1, 1.2, 1.4 under spread tolerance 0.25; local pair acceptance does not imply global acceptance. Slopes 1, 1.2, 1.3, 1.5 demonstrate that greedy scheduling may use three blocks where a minimum-block dynamic program uses two. Compare left/right greedy, minimum-spread greedy, exact DP and appropriate change-point methods.

Gate: support coverage, reconstruction and whole-support qualification pass; approximate screens never silently promote uncertain matches. Report fidelity, block count, build cost and index cost; do not claim greedy optimality or speedup without measurement.

## 8. S3 — Online growth and normalization dispatch

Implement SPEC-006–007 and EX-006–007. Offline bottom-up construction establishes initial structures; online top-down localization identifies affected support and dependency closure; bottom-up propagation updates exported contracts. Use a frozen causal frame for the first incremental append experiment.

Replay append, late insertion, revision, retraction and policy change. A local raw change may invalidate a global duration frame or fitted statistic. Fall back to full replay when dependency completeness cannot be established. Compare incremental output with a full rebuild under identical policy; if tree shapes differ legitimately, compare semantic invariants.

Store curve families separately from normalization methods. Applicability edges are many-to-many and versioned. Candidate retrieval is followed by qualification, with explicit ambiguity and abstention. Family membership failure does not automatically invalidate a transformation or establish a new family.

Gate: no stale derived results, no silent perspective switch, no unauthorized candidate dispatch; protected historical snapshots remain reproducible. Measure total update cost including index maintenance and copying, not just touched nodes.

## 9. S4 — Structural control and internal RDI

Implement SPEC-008–010 and EX-008–010. Begin with typed settings, scoped inheritance, explicit precedence, hard constraints and fixed external meta-control. Distinguish setting values from reusable selection methods. Resolve effective controls with versioned provenance before executing a method.

For a finite settings grid, compare closure against exhaustive feasible-set enumeration. Unknown predicates must remain deferred or blocked, not treated as satisfied. Include a strong constraint-first baseline rather than only an inefficient exhaustive scorer.

Internal RDI first localizes candidate planes and dependencies, then tests competing explanations. Use paired replay and controlled interventions. Include wrong anchor, incorrect tolerance, stale source, genuine shape difference, invalid domain and missing trace. A lower residual is not necessarily a better result; correcting stale evidence can increase it.

Gate: all hard constraints preserved, exact finite closure agreement, traceable control resolution, and explicit uncertainty. Report localization accuracy against known injected faults, diagnostic work and unresolved rate. Simultaneous faults and causal attribution remain separate research tasks.

## 10. S5 — Localized evolution and controlled trigger admission

Implement SPEC-011–012 and EX-011–012. Use versioned CDE proposals with read/write sets, preconditions, dependency impact, independent qualification and atomic publication. Preserve unaffected objects and prior evidence. Rollback restores a logical registry generation; it cannot undo external effects.

A learning trigger must identify a distinct actionable unmet obligation, motivating evidence, proposed test, acceptance criteria and resource budget. Deduplicate by canonical identity while retaining all provenance edges. Predeclared rules may discover endogenous problems, but a fixed decomposition alone is not evidence of endogenous discovery.

Required tests: global representative replacement causes protected regression; threshold relaxation changes acceptance without reducing residual; a scoped branch preserves existing qualified behavior; overlapping families produce explicit ambiguity. Admission tests cover duplicates, missing evidence, authorization, depth, resource exhaustion and idempotent replay.

Gate: no unauthorized publication, no protected contract violation, no budget overrun, no candidate production use. The independent gate is mandatory even if a proposed change improves an objective. Measure L1 only for a defined processed-parent cohort and observation horizon.

## 11. S6 — Persistent acquisition and operational reuse

Use a bounded method catalog and controlled proposal language. Begin with authored candidate methods, then permit bounded search over approved primitives. Separate discovery, qualification and later invocation datasets. Record candidate rejection and unresolved obligations, not only successes.

A useful first candidate is a diagnostic classifier distinguishing numerical residual change from acceptance-only change. Qualification requires independent fixtures and protected regression checks. Subsequent invocations must record the exact method version, applicability and outcome.

Implement persistent trigger graph records and atomic budget reservation. Compare fresh computation against registry reuse and a strong direct-rule baseline. Measure qualification yield and coverage, reuse coverage, acquisition cost and maintenance cost using PM-07–16 and PM-22–28. L2 and L3 evidence must be reported separately. A faster call to an already acquired method is not L4.

Gate: qualified methods survive restart and replay, later invocations are traceable, invalidated versions cannot be newly dispatched, and lifecycle costs are recorded. If a simple rule matches the proposed architecture, retain that result and investigate whether additional complexity is justified.

## 12. S7 — Learning reinforcement and LLM–SI comparison

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

Test H10–H12 using independent task families and a preregistered evaluation. For H11, compare a system with previously acquired meta-methods against an otherwise matched system without them. The subsequent tasks must require acquisition of genuinely new methods, not invocation of known solutions. Match access to tools, compute, task information and stopping rules. Report acquisition and maintenance costs as well as evaluation-time cost.

For H12 use the factorial design in TESTABLE-HYPOTHESES: fixed residual rules versus frozen LLM, crossed with basic evidence receiver versus SI structural receiver. Add fixed decomposition and persistence-reset controls. Use the same independent evaluator and safety constraints for all arms. Pin model version and prompts where possible; record variability across repeated runs. LLM proposals are hypotheses, not qualification evidence. Do not request or rely on private reasoning traces.

Primary outcomes: valid distinct endogenous obligations per parent, independent qualified acquisition success, cost per successful acquisition, protected regression and lifecycle value. Report confidence intervals over independent task families, not correlated proposal counts. Use blinded evaluation where feasible and disclose missing or censored runs.

Gate: complete the planned comparison with valid evidence. A negative or inconclusive result completes an experiment but does not support the hypothesis. Advancement to a claim of L4 requires independently supported improvement in subsequent learning, not mock outputs, context reuse or inference-time candidate generation. No ASI conclusion follows from this stage.

## 13. S8 — Market robustness and cross-domain relay

Use licensed historical market observations with documented corporate actions, missing data, trading calendars and availability times. Chronological train/development/qualification/test splits must account for overlapping windows and embargo where needed. Evaluate across instruments and regimes; report survivorship and selection limitations. Keep trading performance outside the normalization MVP.

Transfer one bounded method contract to a non-market trajectory domain, for example a simulated robot path or engineering process. TCI supplies channel and cross-section perspectives; RDI supplies residual localization; MI-SESI supplies market-event integration. MSCWEA/CICWE may supply encoding-assisted retrieval. Each transfer requires a new applicability and qualification contract; a shared vocabulary is not transfer evidence.

Gate: domain-specific evidence integrity, independent target-domain qualification and documented failures. Cross-domain generalization is a scoped result, not a claim of universal intelligence.

## 14. Validation matrix and experimental policy

| Hypotheses | Minimum comparative evidence | Main residuals |
|---|---|---|
| H01–H02 | Held-out framing and correspondence, reconstruction and leakage controls | OR-01–03 |
| H03–H05 | Composition fidelity/cost, incremental replay, family–method reuse | OR-04–07 |
| H06–H08 | Scoped controls, exact closure, fault injection and competing explanations | OR-08–10 |
| H09 | Dependency-aware change versus full reconstruction, protected regression | OR-11 |
| H10 | Evidence-dependent distinct obligations versus fixed decomposition | OR-12–13 |
| H11 | Matched independent subsequent method-learning tasks | OR-14–15 |
| H12 | Factorial LLM–SI comparison, persistence and transfer ablations | OR-16–17 |
| Cross-cutting | Authorization, resource accounting, market robustness and transfer | OR-18–20 |

Use B01–B39 from [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md), PM-01–28 from [Proliferation Metrics](PROLIFERATION-METRICS.md), and the acceptance rules in [Testable Hypotheses](TESTABLE-HYPOTHESES.md). Proposed initial targets include 10% relative cost/error reduction, five percentage points of success improvement, at most two percentage points of quality degradation, and 0.2 additional valid endogenous triggers per parent where applicable. These are planning values, not established thresholds. Freeze hypothesis-specific margins, sample size and analysis before independent evaluation. Hard protected contracts require zero violations; statistical margins do not override them.

## 15. Implementation interfaces and artifacts

Suggested modules: evidence, framing, elementary_ccc, composition, interval_index, family_registry, dispatch, control, closure, diagnostic, cde, trigger_graph, qualification, metrics and experiment_runner. Keep numerical kernels independent of LLM adapters. A minimal interface is:

```text
admit_observation(event, authority) -> evidence_receipt
build(snapshot, frame, control) -> candidate_structure
localize(delta, generation) -> affected_contracts
propose_method(residual, budget) -> candidate_method
qualify(candidate, independent_suite) -> qualification_record
publish(candidate, qualification, expected_generation) -> generation_or_rejection
measure(cohort, horizon, metric_contract) -> measurement_report
```

All interfaces return typed failure/unknown states. The implementation directory should contain source, tests, synthetic fixtures, environment lockfile, replay instructions and generated reports. Do not place secrets or restricted market datasets in the public repository. A proposed experiment manifest follows:

```yaml
experiment_id: S3-APPEND-001
status: planned
hypothesis_ids: [H04]
residual_ids: [OR-06]
input_snapshot_hash: null
knowledge_time_cutoff: null
baseline: full_replay
candidate: localized_append
frame: frozen_causal
protected_contracts: [semantic_equivalence, evidence_integrity]
resource_budget: {max_attempts: 20, wall_seconds: 600}
qualification_suite_hash: null
result: null
```

Null fields are deliberately unfilled planning fields, not evidence. Budgets are illustrative and require explicit approval for actual runs.

## 16. Reference stage-gate fixture

The following standalone Python fixture tests only a finite roadmap gate policy. It does not execute the numerical algorithms or validate the research hypotheses. Functional completion and hypothesis support are deliberately separate.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Evidence:
    functional_pass: bool
    protected_violations: int
    provenance_complete: bool
    comparative_result: str = 'NOT_EVALUATED'

DEPS = {'S0': (), 'S1': ('S0',), 'S2': ('S1',),
        'S3': ('S2',), 'S4': ('S3',), 'S5': ('S4',),
        'S6': ('S5',), 'S7': ('S6',), 'S8': ('S7',)}

def gate(stage, evidence, completed, authorized=True):
    if not authorized:
        return 'BLOCKED_AUTHORITY'
    if evidence.protected_violations:
        return 'BLOCKED_REGRESSION'
    if not all(p in completed for p in DEPS[stage]):
        return 'DEFERRED_DEPENDENCY'
    if not evidence.provenance_complete:
        return 'DEFERRED_EVIDENCE'
    if not evidence.functional_pass:
        return 'FAILED_FUNCTIONAL'
    if stage in ('S7', 'S8') and evidence.comparative_result == 'NOT_EVALUATED':
        return 'DEFERRED_COMPARISON'
    return 'COMPLETE'

ok = Evidence(True, 0, True)
assert gate('S0', ok, set()) == 'COMPLETE'
assert gate('S2', ok, {'S0'}) == 'DEFERRED_DEPENDENCY'
assert gate('S1', ok, {'S0'}, False) == 'BLOCKED_AUTHORITY'
assert gate('S1', Evidence(True, 1, True), {'S0'}) == 'BLOCKED_REGRESSION'
assert gate('S1', Evidence(True, 0, False), {'S0'}) == 'DEFERRED_EVIDENCE'
assert gate('S1', Evidence(False, 0, True), {'S0'}) == 'FAILED_FUNCTIONAL'
prior = {f'S{i}' for i in range(7)}
assert gate('S7', ok, prior) == 'DEFERRED_COMPARISON'
negative = Evidence(True, 0, True, 'DEFEATED')
assert gate('S7', negative, prior) == 'COMPLETE'
assert negative.comparative_result != 'SUPPORTED'
print('9 stage-gate assertions passed; negative evidence retained.')
```

The fixture assumes trusted evidence records and a correct completed-stage set. Production must validate evidence authenticity, transitive dependency status, authorization and atomic state transitions. A completed negative experiment is not a supported claim.

## 17. Execution priorities, stopping and relay

For a small human–AI research team, prioritize S0–S3 as the first usable engineering milestone, S4–S6 as the first growing-intelligence milestone, and S7 as the central scientific milestone. S8 is a transfer milestone. No calendar or staffing commitment is implied. Reuse mature numerical libraries and existing SI contracts before constructing new infrastructure.

Stop or defer on missing evidence, exhausted budget, unresolved authority, unsafe execution, failed protected regression, or inability to establish dependency completeness. Do not restart the entire research program merely because a local hypothesis fails. Record the negative result, localize affected claims, preserve unaffected evidence, and create a bounded relay packet if a new testable obligation exists.

Each relay packet includes source versions, reproduction instructions, failed approaches, open residual IDs, dependencies, budget, acceptance and falsification conditions. Follow [Open Residuals and Relay](OPEN-RESIDUALS-AND-RELAY.md). Update the [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md) only through evidence-backed review. The proposed stage numbering and technology choices may evolve through versioned decisions.

## 18. Completion criteria and research horizon

A usable Track A MVP requires S0–S3 functional gates. An integrated bounded growing-method MVP requires S0–S6 functional gates, including persistent qualified reuse. A validated learning-reinforcement claim requires separate positive S7 comparative evidence. A transfer claim requires scoped target-domain evidence at S8. These distinctions prevent a successful normalization demo from being misrepresented as autonomous intelligence growth.

The roadmap is intentionally open to negative results and simpler competing solutions. The goal is not to maximize the number of methods or learning problems, but to discover whether independently qualified intelligence can make further learning more effective, economical and reliable.

**From learning methods to learning how methods generate and reinforce further method learning.**
