# Research Relay Workspace

## Market Curve Normalization and Method Learning Proliferation (MCN-MLP)

**Version:** v0.1.0 · **Status:** proposed relay workspace for the initial specification-first research release.

> Preserve acquired intelligence, localize new computation, and investigate how qualified intelligence can generate further intelligence.

This directory is the operational entry point for incremental research contributions. The [Relay Invitation](../RELAY-INVITATION.md) explains why and how to participate; this document explains how to organize, evaluate, preserve and integrate the resulting research assets. The canonical research obligations are maintained in [Open Residuals and Relay](../research/OPEN-RESIDUALS-AND-RELAY.md).

## 1. Relay as a growing research structure

A Relay Piece is a bounded research module that receives a declared state of knowledge, addresses an explicit residual, and returns a reproducible contribution together with its remaining uncertainties. It may introduce a method, refute a claim, repair a contract, improve a baseline, or identify a new actionable learning obligation. A negative result is a legitimate contribution.

A relay is not automatically a qualified method or an instance of learning capability reinforcement. Its research value depends on evidence, applicability, reproducibility and the obligations it actually satisfies. The workspace supports both human and AI-assisted contributions without treating generated explanations as experimental evidence.

## 2. Proposed module registry

The following identifiers are local to MCN-MLP. All eight modules are proposed; no module directory, assignment, completed experiment or external participation is asserted by this index.

| Relay ID | Proposed module suffix | Residuals | Principal deliverable |
|---|---|---|---|
| RP-MCN-001 | Causal-Framing-and-Representation | OR-01–03 | Timestamped fixtures, preservation contracts and alignment benchmark |
| RP-MCN-002 | Composition-and-Online-Growth | OR-04–07 | Composition comparators, interval index, full-replay and dispatch benchmark |
| RP-MCN-003 | Control-Diagnosis-and-CDE | OR-08–11 | Scoped control solver, diagnostic suite and versioned delta prototype |
| RP-MCN-004 | Learning-Capability-Reinforcement | OR-14–15 | Independent acquisition tasks, matched comparison and persistence-reset ablation |
| RP-MCN-005 | Endogenous-Trigger-Discovery | OR-12–13 | Persistent trigger records, identity review and closed-cohort report |
| RP-MCN-006 | LLM-SI-Factorial-Experiment | OR-16–17 | Live frozen-model and rule comparisons with a common evaluator |
| RP-MCN-007 | Proliferation-Governance | OR-18 | Authorization, budget, concurrency and termination test harness |
| RP-MCN-008 | Market-and-Cross-Domain-Relay | OR-19–20 | Chronological market benchmark and TCI/RDI transfer study |

### Qualification targets

- **001:** verify knowledge-time availability and declared reconstruction/preservation obligations; reject leakage even when alignment improves.
- **002:** compare greedy and dynamic-programming composition and incremental versus full replay under identical semantic obligations; measure cost rather than assume a speedup.
- **003:** preserve feasible configurations under sound closure; distinguish fault localization from causal attribution; protect prior qualified behavior during delta publication.
- **004:** measure acquisition of previously unavailable methods on independent tasks, not execution of known methods. Include acquisition and maintenance costs and report unresolved tasks.
- **005:** independently confirm novelty, actionability and endogenous origin of admitted problems. Link duplicates rather than inflate proliferation counts.
- **006:** separate proposal-source effects from receiver architecture effects. Record model version, prompts, tools, sampling and budgets; mock fixtures do not establish live model performance.
- **007:** demonstrate bounded execution, atomic budget reservation, idempotent replay and absence of unauthorized publication within the declared test scope.
- **008:** use chronological holdouts, explicit domain contracts and independent quality/cost measures. Normalization is not evidence of trading profitability.

## 3. Dependency-aware starting order

Start with RP-MCN-001 and RP-MCN-007 to establish evidence integrity and governance. RP-MCN-002 and RP-MCN-003 may proceed in parallel once their relevant contracts are pinned. RP-MCN-005 requires evidence and trigger interfaces, not completion of all market experiments. RP-MCN-004 requires qualified acquired methods, protected regression cases and independent subsequent acquisition tasks. RP-MCN-006 requires a common receiver contract and evaluator. RP-MCN-008 proceeds when domain-specific evidence and authorization are ready.

This is a dependency plan, not a fixed calendar. A small reproducible counterexample may be submitted independently. See the [MVP roadmap](../research/MVP-VALIDATION-ROADMAP.md) and [implementation entry](../implementation/README.md) for engineering stages S0–S8.

## 4. Modular directory convention

Only this README is required in v0.1.0. Create a module when there is an admitted contribution or a clearly labeled proposal. The following is an illustrative future structure, not an inventory of existing files.

```text
relay/
├── README.md
└── RP-MCN-004-Learning-Capability-Reinforcement/
    ├── README.md
    ├── RP-MCN-004.md
    ├── specs/
    ├── examples/
    ├── extensions/
    ├── research/
    │   ├── CLAIMS-AND-EVIDENCE.md
    │   ├── TESTABLE-HYPOTHESES.md
    │   ├── OPEN-RESIDUALS-AND-RELAY.md
    │   └── MVP-VALIDATION-ROADMAP.md
    ├── figures/
    └── implementation/
```

A module README states scope, status, pinned parent version, dependencies, reading order and reproduction instructions. The primary RP document explains the research question and contribution. Specifications define contracts; examples provide reproducible fixtures; extensions distinguish hypotheses from results. Research records retain positive and negative evidence. Figures communicate architecture, not qualification. Implementation contains executable assets only when supplied. Omit unused directories rather than create empty placeholders.

Use module-local identifiers for new specifications and experiments, qualified by the RP identifier when referenced outside the module. Do not silently redefine canonical C, H, OR, PM or SPEC identifiers. Keep paths relative and pin external dependencies to immutable versions where possible.

## 5. Relay packet contract

A proposed relay should supply the following minimum record. This YAML is illustrative; it is not an executable schema or an admitted submission.

```yaml
relay_id: RP-MCN-004
packet_id: RP-MCN-004-P001
packet_version: 0.1.0
status: PROPOSED
parent_release: v0.1.0
parent_commit: null
residual_ids: [OR-14, OR-15]
hypothesis_ids: [H11]
objective: Evaluate reinforcement of subsequent method acquisition
scope: Independent synthetic acquisition tasks
inputs: []
qualified_dependencies: []
positive_evidence: []
negative_evidence: []
baseline: Matched acquisition system without the acquired meta-method
intervention: Enable the qualified acquired meta-method
ablation: Reset persistent acquired intelligence
metrics: [PM17, PM18, PM19, PM27]
acceptance: Prespecify against H11 before evaluation
falsification: Prespecify before evaluation
budget: null
authority: null
artifacts: []
remaining_residuals: []
```

Null or empty required fields must be resolved before execution admission. Pin data snapshots, knowledge-time cutoffs, evaluator versions, random seeds where applicable, method versions, control settings and resource limits. Keep contributor provenance separate from authorship and publication authorization. Record failed attempts as well as successful ones.

## 6. Relay lifecycle and integration

```text
Residual localization → bounded proposal → identity and dependency review
  → authorized admission → controlled experiment → independent qualification
  → versioned integration or rejection/deferment → further residual review
```

Suggested workspace statuses are PROPOSED, ADMITTED, IN_PROGRESS, UNDER_REVIEW, ACCEPTED, REJECTED, DEFERRED and SUPERSEDED. These are contribution-management labels, not substitutes for the method lifecycle or trigger-admission states in the specifications.

Before integration, identify affected claims and contracts, declare the read/write set, compute downstream dependency impact, preserve protected evidence and evaluate competing alternatives. Use CDE-style reversible logical changes where supported. A rollback cannot undo external effects or erase historical evidence. Unknown dependencies require expanded review or deferment, not a claim of locality.

A contribution may be accepted as documentation or negative evidence without promoting a candidate method. Method publication requires its own qualification. Record the decision, evaluator, evidence, scope, limitations and superseding links. Update the root index and changelog when integration changes the released research baseline.

## 7. Evidence and proliferation boundaries

| Level | Required evidence |
|---|---|
| L1 — Problem proliferation | A distinct actionable endogenous learning problem is admitted with traceable evidence |
| L2 — Qualified method acquisition | A candidate method passes independent qualification in its declared scope |
| L3 — Operational reuse | The qualified method is actually invoked on a subsequent applicable task |
| L4 — Learning capability reinforcement | Matched independent subsequent acquisition tasks demonstrate improved learning capability |

These levels are distinct obligations, not an automatic progression. L4 remains open. The cohort proliferation ratio counts distinct admitted endogenous child problems per distinct processed parent, with declared attribution and observation horizon. It is not a measure of intelligence or proof of exponential growth. Shared children are counted once under the declared attribution policy; a zero denominator is undefined.

External meta-control must bound attempts, depth, time, compute and authority. Consolidation, reuse, retirement and stopping are legitimate outcomes. Do not reward duplicate problems or complexity growth. See [Proliferation Metrics](../research/PROLIFERATION-METRICS.md), [Claims and Evidence](../research/CLAIMS-AND-EVIDENCE.md), [Testable Hypotheses](../research/TESTABLE-HYPOTHESES.md) and [Baselines](../research/BASELINES-AND-RELATED-WORK.md).

## 8. Canonical interfaces

Relay modules should reuse rather than fork the following contracts without justification:

- [SPEC-001-Market-Curve-and-Observation-Data-Model](../specs/SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [SPEC-002-X-Y-Framing-and-Transformation-Contracts](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-004-Bottom-Up-Merge-and-Composition-Primitives](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-009-Control-Closure-and-Meta-Control-Protocol](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-011-Localized-Method-Evolution-and-Branching-Protocol](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)

## 9. Cross-DOI and human–AI relay

MI-SESI and TCI provide candidate market and trajectory application contexts; RDI and CDE provide residual localization and evolution concepts; DGML-IFL, MET, GRMI and IBMT provide method-learning and transfer research directions; LMSI, CICWE and MSCWEA provide language and encoding perspectives. These are proposed interfaces, not demonstrated integrations. Each transfer must declare source and receiver contracts, domain differences, evidence provenance and independent receiver-side qualification.

For human–AI research, preserve observable contributions, prompts or permitted summaries, tool versions, experiment artifacts and unresolved disagreements. Do not infer hidden neural mechanisms from fluent outputs. A frozen LLM may propose methods at inference time; external persistent learning and parameter learning are separate mechanisms. See the [Human–AI Research Case Record](../research/HUMAN-AI-RESEARCH-CASE-RECORD.md) for the retrospective case and prospective comparison design.

## 10. Submission and release checklist

- Identify a canonical residual or explain why a new residual is needed.
- Search existing relay records for duplicate or overlapping obligations.
- Declare dependencies, evidence provenance, authority and budget.
- Prespecify baseline, metrics, acceptance and falsification conditions.
- Supply reproduction instructions and retain negative evidence.
- Distinguish proposal, experimental result, qualified method and published claim.
- Check relative links, figure semantics, artifact licenses and sensitive-data handling.
- Record protected regression results, unresolved obligations and version impact.
- Request review through the repository contribution process described in the Relay Invitation; do not assume submission implies acceptance.

## 11. Navigation and current status

- [Repository overview](../README.md) · [Start here](../START-HERE.md) · [Contents](../CONTENTS.md)
- [Glossary](../GLOSSARY.md) · [Future directions](../FUTURE-DIRECTIONS.md)
- [Structural claims registry](../research/STRUCTURAL-CLAIMS-REGISTRY.md) · [Figure index](../FIGURE-INDEX.md)
- [Changelog](../CHANGELOG.md) · [Citation](../CITATION.cff)

The initial release is prepared for publication; formal release date and DOI remain pending. This workspace defines proposed organizational and qualification procedures, not an implemented relay admission service. No new experiment, external contribution or L4 validation is claimed by this README.

**Collective learning principle:** A relay should leave its receiver with more than a conclusion: it should transfer the evidence, method, applicability boundaries, counterexamples and remaining questions needed to continue learning responsibly.
