# MCN-MLP — Implementation Entry Point

**Market Curve Normalization and Method Learning Proliferation**  
Version: v0.1.0 | Design baseline: 2026-12-08  
Status: Proposed engineering plan; not an installed or validated software package.

## 1. Engineering objective

Build a reproducible structural normalization engine, then use its observed failures and unmet obligations to drive bounded method acquisition. The initial objective is not market prediction or trading execution. The longer-term question is whether acquired methods can improve subsequent method learning, rather than merely solve additional tasks.

Start with [START-HERE](../START-HERE.md), the [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md), and [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md). The specifications govern implementation; examples provide finite reference fixtures, not production benchmarks.

## 2. Two implementation tracks

| Track | Initial capability | Exit condition |
|---|---|---|
| A — Structural computation | Causal X–Y framing, elementary CCC, composition, indexing, family–method dispatch and online updates | Reproducible normalization and incremental/full-rebuild equivalence under declared contracts |
| B — Growing method intelligence | Scoped control, Internal RDI, CDE, trigger admission, qualification and reuse | Bounded, auditable acquisition and reuse without protected regression |

Track B consumes real residuals from Track A. Independent reinforcement experiments follow acquisition and reuse; they are not required to demonstrate a useful normalization engine.

## 3. Proposed implementation architecture

| Logical plane | Responsibility | Proposed module |
|---|---|---|
| Object | Elementary CCC, structural sentences, composition trees | `representation`, `composition` |
| Knowledge | Differential organization, curve families, correspondence | `knowledge`, `index` |
| Method | Method versions, fitted states, applicability, dispatch | `methods`, `dispatch` |
| Control | Settings, scope inheritance, constraints, closure | `control` |
| Diagnostic | Internal RDI, competing explanations, experiments | `diagnostics` |

Shared services: immutable evidence, dependency graph, qualification, CDE transactions, learning trigger graph and external meta-control. These are logical responsibilities, not a requirement for separate processes. CDE coordinates versioned cross-plane evolution; it does not replace the evidence store.

## 4. Recommended stack and proposed layout

Use Python 3.11+, NumPy, SQLite and pytest initially. Pin dependencies and interpreter versions when implementation begins. Use deterministic single-process execution before introducing concurrency, remote services or live LLM calls. These technology choices are recommendations, not SI requirements.

```text
implementation/
  README.md                    # this document
  pyproject.toml               # planned
  src/mcn_mlp/                 # planned
    evidence.py
    framing.py
    representation.py
    composition.py
    index.py
    knowledge.py
    methods.py
    dispatch.py
    control.py
    diagnostics.py
    evolution.py
    qualification.py
    proliferation.py
    meta_control.py
    storage.py
  tests/                       # planned
    unit/
    contracts/
    replay/
    integration/
    regression/
  fixtures/                    # planned
  experiments/                 # planned
  migrations/                  # planned
```

Only this README is promised by the current implementation directory. The layout is a proposal, not an inventory of existing executable modules. Do not run installation commands until a package and dependency manifest exist.

## 5. Stage-gated work packages

| Stage | Build | Acceptance gate |
|---|---|---|
| S0 | Evidence substrate and replay | Idempotent ingestion; causal snapshots; immutable history |
| S1 | X–Y framing and elementary CCC | Domain checks, reconstruction contract, provenance |
| S2 | Composition, VSBI and alignment | Whole-support qualification; exact support coverage |
| S3 | Online growth and dispatch | Dependency-aware replay; no stale or unqualified dispatch |
| S4 | Control closure and Internal RDI | Sound pruning; explicit uncertainty; diagnostic trace |
| S5 | CDE and trigger admission | Atomic publication; protected regression; bounded admission |
| S6 | Persistent acquisition and reuse | Independent qualification; eligible invocation evidence |
| S7 | Reinforcement and live LLM comparison | Matched independent learning tasks; resource accounting |
| S8 | Market robustness and cross-domain relay | Chronological holdout and domain-specific qualification |

All gates begin NOT_EVALUATED for the proposed integrated implementation. Reference fixture results are recorded separately. See the roadmap for detailed dependencies and hypothesis mappings.

## 6. Specification-to-module contracts

| Specification | Proposed owner |
|---|---|
| [SPEC-001-Market-Curve-and-Observation-Data-Model](../specs/SPEC-001-Market-Curve-and-Observation-Data-Model.md) | `evidence, storage` |
| [SPEC-002-X-Y-Framing-and-Transformation-Contracts](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md) | `framing` |
| [SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md) | `representation` |
| [SPEC-004-Bottom-Up-Merge-and-Composition-Primitives](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md) | `composition` |
| [SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md) | `index, knowledge` |
| [SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md) | `evolution, index` |
| [SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md) | `methods, dispatch` |
| [SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md) | `control` |
| [SPEC-009-Control-Closure-and-Meta-Control-Protocol](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md) | `control, meta_control` |
| [SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md) | `diagnostics` |
| [SPEC-011-Localized-Method-Evolution-and-Branching-Protocol](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md) | `evolution, qualification` |
| [SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md) | `proliferation, meta_control` |

## 7. Evidence and persistence substrate

Use explicit identifiers for observations, snapshots, structural objects, method definitions, fitted states, control versions, qualification records and experiment runs. Preserve event time, availability time and ingestion time. A causal query must pin a knowledge-time cutoff and exclude evidence unavailable at that cutoff.

Suggested relational tables include `observation`, `snapshot`, `snapshot_member`, `object_version`, `structural_link`, `family_version`, `method_version`, `fitted_state`, `control_version`, `qualification`, `dependency_edge`, `experiment_run`, `learning_problem`, `trigger_event`, `invocation`, `budget_reservation` and `publication_generation`. Use foreign keys, uniqueness constraints, explicit migrations and immutable version references. Keep raw evidence separate from derived representations and candidate intelligence.

Evidence admission and intelligence publication are separate transactions. A valid observation may be admitted while its interpretation remains unresolved. Retractions and revisions preserve history. Publish a candidate generation only after mandatory checks pass and its pinned read versions still match. SQLite transactions provide local atomicity; external side effects are outside the rollback guarantee.

## 8. Proposed service boundaries

The following signatures are illustrative interface sketches, not executable APIs. The corresponding SPEC documents define authoritative semantics.

```python
snapshot = evidence.snapshot(curve_id, knowledge_cutoff)
frame = framing.fit(snapshot, method_version, effective_control)
representation = framing.transform(snapshot, frame)
leaves = representation_service.elementary(representation)
root = composition.build(leaves, effective_control)
frontier = index.query(root, support, granularity)
candidates = dispatch.retrieve(frontier, registry_generation)
selection = dispatch.qualify_and_select(candidates, snapshot, effective_control)
```

Return typed outcomes such as PASS, FAIL, UNKNOWN, ABSTAIN and DEFERRED where applicable. A similarity match is not a method qualification. Keep method definitions, fitted states and results distinct. Never silently repair invalid denominators, missing anchors or incompatible units.

## 9. Offline construction and online evolution

Offline construction begins at the declared elementary granularity. Homogeneous merging must satisfy whole-support bounds; heterogeneous composition preserves transitions and child evidence. A selected frontier must cover its support without double counting. Preserve the distinction between part–whole composition, similarity–difference organization and applicability-based dispatch.

Online updates first localize affected support and then expand through mandatory dependency edges. Raw locality does not guarantee derived locality: duration normalization or global statistics may invalidate earlier transformed points. Approximate retrieval cannot substitute for mandatory impact discovery.

```text
admit evidence -> pin generation -> localize support and dependencies
  -> resolve effective control -> propose local delta
  -> qualify new and protected behavior -> compare-and-publish
  -> propagate changed exported contracts -> record remaining residuals
```

Unknown dependencies require expansion or deferral. Stop propagation only when the complete exported contract is unchanged. Compare incremental results against a full rebuild under equivalent input, controls and semantic invariants; do not assume identical tree shapes or sublinear cost.

## 10. Control, Internal RDI and CDE

Implement fixed external meta-control first. Scope resolution must be deterministic or explicitly ambiguous; candidate settings cannot become active merely because they reduce residuals. Closure removes infeasible configurations only under sound supported rules, retaining deferred obligations and unknowns.

Internal RDI first localizes suspect structures, then evaluates competing explanations through bounded experiments. A localized suspect is not a proven cause. Relaxing a threshold may change acceptance without improving the representation. Record both positive and negative evidence.

CDE supports extension, revision, completion, specialization, branching, invalidation and reconstruction. Every proposed delta carries pinned versions, read/write sets, affected dependencies, preconditions, evidence and regression obligations. Preserve acquired capabilities where supported; invalidate disproven capabilities explicitly. Logical rollback does not undo admitted raw evidence or external effects.

## 11. Bounded method learning loop

```text
execute or evaluate a learning problem
  -> record residuals and unmet obligations
  -> propose evidence-grounded child problems
  -> deduplicate and check novelty, scope, authority and budget
  -> admit, link, defer, reject or block
  -> run bounded experiments on admitted problems
  -> independently qualify candidate methods
  -> publish qualified versions and record eligible reuse
```

The external meta-controller reserves resources atomically and enforces depth, attempts, compute, time and authorization limits. Generated code must not execute automatically. A frozen LLM may propose hypotheses through a structured adapter; proposals are not evidence and inference does not update model parameters. Begin with deterministic rules and mock proposals, then compare live LLM and rule-based arms under matched budgets.

Record L1 problem admission, L2 qualified acquisition, L3 operational reuse and L4 independent learning reinforcement separately. Count canonical admitted child problems once; report cohort boundaries and censoring. Never optimize the reproduction ratio alone. L4 requires new learning tasks, not repeated execution of known solutions.

## 12. First reference implementation sprint

Implement a minimal vertical slice using the synthetic A/B/C curves in SPEC-002. A has X=[0,10,20], Y=[100,102,104]; B has X=[0,20,40], Y=[200,204,208]; C has X=[0,10,20], Y=[100,103,104]. Duration scaling and relative displacement produce A=B=[0,.02,.04] and C=[0,.03,.04] on the same normalized X grid. The maximum C discrepancy is .01, above the illustrative .005 tolerance.

Expected checks: preserve original anchors and durations; recover declared representations; distinguish A/B alignment from C residual; keep C unresolved or candidate rather than automatically promoting a new family. Add the whole-support slope counterexample [1,1.2,1.4] at tolerance .25, then an append/revision replay. These are authored finite fixtures, not empirical market results.

The initial structural-word sprint should include first-tier P/V/C candidate extraction, qualified support selection, optional inflection refinement, filler compression, versioned word references and coarse-head retrieval. A simple deterministic plugin registry should support evidence-backed similarity and decision calls with recorded dependencies. Keep the original elementary evidence and compare against fixed-window and extrema-boundary baselines before claiming any advantage.

The initial sprint should also retain multiple anchor-assisted Y-framing candidates over the shared observation substrate. Begin with a bounded set of affine framing methods, support lazy plugin-driven transformation, and record comparative qualification evidence before introducing learned framing-method dispatch. All online reference values must respect the declared knowledge-time cutoff.

## 13. Reference labs and test strategy

- [EX-001-Synthetic-Seed-Pattern-Normalization-Lab](../examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md)
- [EX-002-Independent-X-Y-Framing-Lab](../examples/EX-002-Independent-X-Y-Framing-Lab.md)
- [EX-003-Elementary-CCC-Bottom-Up-Composition-Lab](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md)
- [EX-004-Homogeneous-and-Heterogeneous-Composition-Lab](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)
- [EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md)
- [EX-006-Offline-to-Online-Differential-Tree-Growth-Lab](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md)
- [EX-007-Growing-Normalization-Method-Dispatch-Lab](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md)
- [EX-008-Hierarchical-Control-CCC-Learning-Lab](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md)
- [EX-009-Control-Closure-and-Search-Space-Reduction-Lab](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md)
- [EX-010-Internal-RDI-Fault-Localization-Lab](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [EX-011-Localized-Revision-and-Method-Branching-Lab](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md)
- [EX-012-Method-Learning-Proliferation-Lab](../examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [EX-013-LLM-Implicit-Proliferation-Lab](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md)
- [EX-014-Integrated-Market-Curve-Intelligence-Lab](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md)

Convert fixtures into unit and contract tests, then add independently authored cases. Test invalid domains, missing provenance, late events, retractions, overlapping support, chained local compatibility, stale versions, conflicting controls, duplicate triggers, exhausted budgets and protected regressions. Use chronological holdouts and knowledge-time snapshots for market data. Freeze evaluation contracts before comparative runs.

Compare against [competitive baselines](../research/BASELINES-AND-RELATED-WORK.md), including resampling, DTW, segmentation, full rebuild, configuration search, fixed decomposition and rule-based diagnosis. Report quality, cost, failures and uncertainty, not only successful examples. Use [testable hypotheses](../research/TESTABLE-HYPOTHESES.md) and [proliferation metrics](../research/PROLIFERATION-METRICS.md) for preregistration.

## 14. Definition of done and research relay

A work package is complete only when its contract, executable tests, reproducible environment, pinned fixtures, results, negative evidence, dependency impact and known limitations are recorded. A passing test is not automatically a qualified scientific claim. Track E0–E4 roadmap evidence separately from L1–L4 proliferation evidence.

Submit bounded contributions through [RELAY-INVITATION](../RELAY-INVITATION.md), with the relevant [open residual](../research/OPEN-RESIDUALS-AND-RELAY.md), hypothesis, baseline and acceptance criteria. Preserve prior evidence and document substantive changes in [CHANGELOG](../CHANGELOG.md). The first useful milestone is a reliable Track A engine; the deeper research milestone is independently demonstrated improvement in subsequent method acquisition.

**Preserve acquired intelligence, localize new computation, and investigate how qualified intelligence can generate further intelligence.**
