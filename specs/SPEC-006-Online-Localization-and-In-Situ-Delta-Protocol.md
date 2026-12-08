# SPEC-006 — Online Localization and In-Situ Delta Protocol

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and conformance testing pending.

![Offline construction and online in-situ growth](../figures/Fig-008-Offline-Construction-and-Online-In-Situ-Growth.png)

## 1. Purpose and normative language

This specification defines the online transition from an existing qualified structural intelligence state to a new state in response to observation, method, or control changes. It combines offline bottom-up construction with online top-down localization, bounded in-situ evaluation, and bottom-up propagation of qualified deltas.

The objective is to preserve acquired intelligence while localizing new computation. Locality is an optimization subject to correctness, not permission to ignore dependencies. An update may require a wider reconstruction when its effects cannot be bounded.

MUST, SHOULD, and MAY denote mandatory, recommended, and optional requirements for the proposed MVP. These requirements are not claims of implemented functionality.

## 2. Scope and dependencies

The protocol consumes versioned observations from [SPEC-001](SPEC-001-Market-Curve-and-Observation-Data-Model.md), transformation contracts from [SPEC-002](SPEC-002-X-Y-Framing-and-Transformation-Contracts.md), elementary CCCs and structural sentences from [SPEC-003](SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md), composition primitives from [SPEC-004](SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md), and tree/index generations from [SPEC-005](SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md).

It specifies logical transactions, not a particular database, message broker, distributed consensus algorithm, or market execution system. In-situ means revision at the relevant logical structural location; it does not require mutation of a physical storage record in place.

## 3. State model and five-plane organization

Let a committed intelligence generation be

$$S_v=(O_v,K_v,M_v,C_v,D_v,I_v,G_v,E_v),$$

where O is the object composition plane, K the knowledge differential plane, M the method dispatch plane, C the control plane, D the diagnostic plane, I the variable-size block index (VSBI), G the dependency graph, and E the evidence references. Evidence storage has its own append-only revision lineage. A generation pins the evidence snapshot it interprets.

| Plane | Typical online change | Required protection |
|---|---|---|
| Object | New elementary CCC or revised segment | Support, order, link semantics |
| Knowledge | Family membership or common representation | Membership evidence and scope |
| Method | Dispatch revision or candidate branch | Qualified applicability and version |
| Control | Threshold or inherited setting change | Effective settings and authorization |
| Diagnostic | New residual or learning trigger | Evidence and diagnostic uncertainty |

CDE coordinates reversible logical changes across planes. The index is a derived access structure, not an independent source of truth. Readers MUST pin a consistent generation or explicitly request a historical one.

## 4. Observation admission versus intelligence qualification

An accepted observation MUST remain available even if the current intelligence cannot interpret it. Evidence admission checks source identity, schema, revision lineage, and availability policy. Intelligence qualification checks whether a proposed interpretation is justified.

The two commits are separate. A failed intelligence update MUST NOT roll back valid evidence. A published intelligence state MUST expose its evidence watermark and any pending or unresolved update status. Consumers requiring the newest evidence MUST NOT silently receive an older interpretation as if it were current.

The MVP supports APPEND, INSERT_LATE, REVISE, RETRACT, and POLICY_CHANGE. Method and control changes are separate intelligence triggers. Every trigger has an idempotency key, source version, and knowledge-time cutoff. Duplicate delivery MUST NOT produce duplicate committed effects. Conflicting payloads using the same key MUST be rejected or quarantined.

Event time determines structural placement; availability time and ingestion time determine what a historical computation could know under its declared policy. A late correction MUST NOT silently rewrite a prior as-of result.

## 5. Delta envelope

The following YAML is illustrative, not a machine-validated schema.

```yaml
protocol_version: '0.1.0'
delta_id: delta-006-001
idempotency_key: feed-A:revision-17
trigger_type: APPEND
base_generation: g12
evidence_snapshot: ev13
knowledge_cutoff: '2026-12-08T18:00:00Z'
curve_ref: curve-A
changed_observations: [obs-4-v1]
coordinate_space: raw-event-time
perspective_ref: slope-transition-v1
control_ref: control-A-v3
budget:
  max_nodes: 100
  max_trials: 8
  max_elapsed_ms: 5000
status: RECEIVED
```

The budget values are illustrative engineering defaults, not recommended market parameters. A coordinate-space identifier MUST accompany support intervals. A normalized interval MUST NOT be interpreted as a raw time interval without an explicit mapping. Stable observation identifiers and revision references SHOULD be used when insertion changes ordinal positions.

## 6. Phase I — top-down localization

The system first determines the changed raw support and affected transformation state. APPEND includes the new edge connecting the old tail to the new observation. INSERT_LATE may replace an existing adjacency with two new edges. REVISE and RETRACT may affect adjacent edges, links, and aggregates. POLICY_CHANGE may invalidate the entire selected snapshot.

Localization begins at relevant roots and descends through support intersections and dependency references. VSBI can accelerate overlap, containment, identity, and structural candidate queries. A candidate hit is not a qualification result.

The system MUST account for transformation dependencies before restricting the search. A duration-normalized X coordinate may change every previous coordinate when the tail extends. A global Y standardization may change all earlier normalized values. In such cases the raw delta is local but the derived delta is global. A frozen fitted state or explicitly causal fixed frame can permit narrower updates.

The initial affected set W includes changed evidence, invalidated derived values, adjacent links, and applicable method/control dependencies. With dependency edges directed from prerequisite to dependent, a conservative impact set is

$$A(W)=W\cup\operatorname{Reachable}_G(W).$$

The graph MUST include cross-plane dependencies, not just tree ancestry. Unknown dependencies require conservative expansion or a blocked update. Candidate retrieval may use approximate encodings, but mandatory impact discovery MUST use complete dependency information or a conservative fallback.

## 7. Phase II — evidence qualification and localization refinement

For each affected candidate, resolve its exact version, effective Control CCC, transformation contract, support, and evidence. Inspect children and links where coarse summaries are insufficient. Distinguish a changed observation from a failed method, an invalid control assumption, an index inconsistency, and missing intelligence.

The forward qualification checks whether the proposed structure satisfies its declared purpose and numerical constraints. Reverse qualification checks whether the abstraction is supported by the underlying observations and whether material counterexamples or lost distinctions violate the contract. This is the proposed Two-Ways CCC interface; neither direction alone establishes universal correctness.

A localization report records confirmed impact, excluded candidates with justification, unresolved dependencies, and the reason for any scope expansion. A negative result is useful evidence and SHOULD be retained.

## 8. In-situ operation primitives

| Operation | Meaning | Qualification requirement |
|---|---|---|
| EXTEND | Add support to an existing structure | Recheck full affected support |
| REVISE | Replace a scoped interpretation | Preserve lineage and regressions |
| COMPLETE | Add missing node or link intelligence | Establish evidence and role |
| SPECIALIZE | Narrow an applicability contract | Verify remaining and excluded scope |
| BRANCH | Create a distinct candidate method or structure | Independent qualification before dispatch |
| INVALIDATE | Withdraw an unsupported assertion | Record reason and dependent impact |
| RECONSTRUCT | Rebuild a wider affected region | Compare against retained evidence |

A branch is not automatically a qualified method. Failure to extend a homogeneous CCC MAY lead to heterogeneous composition instead of changing a threshold. A valid existing method SHOULD remain available for its previously qualified scope unless new evidence invalidates that scope.

## 9. CDE transaction and propagation

A proposed transaction contains a base generation, read set, write set, preconditions, proposed versions, qualification evidence, dependency changes, and inverse or compensating logical operations.

```yaml
transaction_id: tx-006-001
base_generation: g12
read_set: [root-A-v12, tail-B-v4, control-A-v3]
write_set: [root-A-v13, tail-C-v1, link-BC-v1]
operation: EXTEND
preconditions:
  - base_generation_matches
  - evidence_snapshot_pinned
  - effective_control_unchanged
qualification:
  status: CANDIDATE
  evidence_refs: [ev13]
  required_checks: [support, global_merge, regression, index_consistency]
rollback:
  restore_generation: g12
  preserve_evidence: true
```

The transaction MUST stage all dependent updates before publication. Bottom-up propagation recomputes affected summaries, parent contracts, structural sentences, and index entries. Cross-plane propagation follows the dependency graph. Cyclic dependencies MUST be handled by a declared bounded fixed-point procedure or blocked in the MVP; arbitrary recursion is not allowed.

Propagation MAY stop at an unchanged boundary only if the complete exported contract relevant to downstream consumers is unchanged. Numerical equality alone is insufficient when provenance, applicability, uncertainty, or version-sensitive dependencies change.

Commit MUST atomically publish a consistent generation, including index and dependency references. A stale base generation or changed read-set version MUST cause re-localization or conflict rejection. Rollback restores an authorized logical interpretation, not external market actions or deleted history.

## 10. Protocol state machine

| State | Meaning | Next states |
|---|---|---|
| RECEIVED | Trigger registered | EVIDENCE_ADMITTED, REJECTED |
| EVIDENCE_ADMITTED | Valid evidence retained | LOCALIZING |
| LOCALIZING | Impact and scope determined | STAGED, DEFERRED, REJECTED |
| STAGED | Candidate delta assembled | QUALIFYING |
| QUALIFYING | Evidence and regression checks | READY, DEFERRED, REJECTED |
| READY | All mandatory checks pass | COMMITTED, CONFLICT |
| CONFLICT | Base or read set changed | LOCALIZING, DEFERRED |
| COMMITTED | New generation published | terminal for this transaction |
| DEFERRED | Budget or evidence insufficient | new authorized attempt |
| REJECTED | Invalid trigger or candidate | terminal; retain reasons |

A rejected candidate is not equivalent to rejected evidence. State transitions MUST be auditable. Recovery after interruption MUST resume idempotently or discard unpublished staged changes.

## 11. Reference algorithm

```text
process(trigger):
    evidence = admit_or_reference_evidence(trigger)
    if evidence.invalid: return reject_trigger(evidence.reason)
    base = pin_committed_generation()
    scope = locate_raw_and_transformation_impact(trigger, base, evidence)
    scope = conservative_dependency_closure(scope, base.graph)
    while budget_remaining():
        report = qualify_localization(scope, base, evidence)
        if report.unresolved_dependencies:
            scope = expand_or_defer(scope, report)
            if scope.deferred: return record_pending(report)
            continue
        candidate = propose_bounded_delta(report, base)
        staged = propagate_bottom_up_and_cross_plane(candidate)
        result = qualify(staged, evidence, effective_controls(base))
        if result.pass:
            if atomic_compare_and_publish(base, staged): return committed
            return conflict_and_relocalize()
        record_residual(result)
        if not authorized_alternative_exists(result): break
        scope = revise_or_expand_scope(scope, result)
    return defer_or_reject_candidate_preserving_evidence()
```

The reference algorithm does not guarantee optimal localization or minimal recomputation. It MUST terminate under its budget, including retries. A full rebuild is an authorized fallback, not an unbounded hidden operation.

## 12. Worked example: local extension and structural branching

Use a fixed causal X frame and fixed Y baseline. Consider normalized points (0,0), (1,1), (2,2). Elementary edges E0 and E1 have slope 1. Their homogeneous parent B covers edge support [0,2). The slope spread limit is 0.25 and maximum endpoint-chord residual is 0.10.

Append (3,3). The new E2 has slope 1. The candidate parent B' covers [0,3), slope spread 0, chord residual 0. Qualification succeeds. Existing E0 and E1 remain referenced without recomputation if their contracts and evidence are unchanged. New root and index versions are published together.

In an independent alternative, append (3,3.6). E2 has slope 1.6; the whole-group slope spread is 0.6. The chord slope is 1.2, giving absolute residuals 0.2 and 0.4 at x=1 and x=2. Both homogeneous constraints fail. The existing B remains valid on [0,2). A heterogeneous parent containing B and E2, with an explicit slope-transition link of +0.6, can be proposed and separately qualified. This does not establish a new market pattern or predictive signal.

If X instead uses total observed duration, the old normalized X values change from [0,0.5,1] to [0,1/3,2/3,1]. Previously computed normalized slopes and affected contracts require re-evaluation. The protocol MUST expand the derived impact scope despite the identical raw append location.

## 13. Internal RDI and learning triggers

![Internal RDI and cross-plane fault localization](../figures/Fig-012-Internal-RDI-and-Cross-Plane-Fault-Localization.png)

Residual records SHOULD distinguish observation inconsistency, transformation invalidation, structural mismatch, control conflict, missing dependency, stale index, regression, and resource exhaustion. Internal RDI localizes the relevant node, link, path, or missing capability and proposes a direction; it does not establish causal attribution merely by finding a mismatch.

```yaml
residual_id: res-006-002
source_delta: delta-006-001
plane: object
code: GLOBAL_MERGE_REJECTED
observed: {slope_spread: 0.6, chord_residual: 0.4}
allowed: {slope_spread: 0.25, chord_residual: 0.10}
localized_support: {edge_start: 0, edge_end_exclusive: 3}
proposed_direction: heterogeneous_composition
learning_trigger_status: CANDIDATE
```

Repeated localization failures may justify learning a better dependency locator; repeated merge failures may justify a new composition method; excessive propagation may justify an improved summary or index method. Such triggers require novelty, actionability, evidence, and resource admission under SPEC-012. Routine updates are not automatically new learning problems.

## 14. Logical API contracts

| Operation | Required result |
|---|---|
| admit_observation(delta) | Evidence revision or rejection reason |
| pin_generation(as_of) | Consistent generation and watermark |
| localize(delta, generation) | Versioned impact report |
| propose_delta(report, controls) | Candidate transaction |
| propagate(candidate) | Staged dependency-consistent generation |
| qualify(candidate, evidence) | Pass/fail, residuals, checks |
| commit(candidate, expected_generation) | New generation or conflict |
| rollback(generation, authority) | Authorized logical restoration |
| query_pending(curve_ref) | Unresolved evidence and update status |

All calls MUST identify their relevant version context. Mutation calls MUST be authorized and idempotent at the transaction boundary. Read operations MUST NOT silently mix generations.

## 15. Error and residual vocabulary

| Code | Required handling |
|---|---|
| INVALID_EVIDENCE | Quarantine or reject evidence |
| DUPLICATE_CONFLICT | Reject conflicting idempotency key |
| STALE_BASE | Re-localize against current generation |
| TRANSFORM_SCOPE_EXPANDED | Expand affected derived support |
| DEPENDENCY_UNKNOWN | Conservative expansion or defer |
| SUPPORT_INCONSISTENT | Recheck adjacency and coverage |
| GLOBAL_MERGE_REJECTED | Preserve valid children; consider composition |
| CONTROL_CONFLICT | Resolve effective settings before commit |
| REGRESSION_FAILED | Reject candidate; retain counterexample |
| INDEX_INCONSISTENT | Block publication until repaired |
| BUDGET_EXHAUSTED | Defer with pending status |
| CYCLE_UNRESOLVED | Block or use authorized bounded solver |

## 16. MVP conformance tests

These are proposed tests, not executed results.

| ID | Fixture | Expected outcome |
|---|---|---|
| T01 | Valid append under frozen frame | New tail and affected ancestors only |
| T02 | Append under duration scaling | Earlier derived coordinates invalidated |
| T03 | Late insertion between points | Old adjacency superseded; new edges created |
| T04 | Historical correction | Prior as-of generation remains reproducible |
| T05 | Retraction | Dependent assertions requalified or invalidated |
| T06 | Duplicate identical event | No duplicate committed effect |
| T07 | Same key, different payload | Conflict quarantined |
| T08 | Homogeneous extension example | Spread and chord residual pass |
| T09 | Alternative 3.6 endpoint | Homogeneous merge fails; candidate composition |
| T10 | Cross-plane family dependency | Affected membership requalified |
| T11 | Control revision | Effective inherited scope re-evaluated |
| T12 | Stale transaction base | No stale publication |
| T13 | Crash before publication | No partial generation visible |
| T14 | Invalid staged index | Commit blocked |
| T15 | Exhausted budget | Evidence retained; pending status visible |
| T16 | Unknown dependency | Conservative expansion or defer |
| T17 | Unchanged numerical summary, changed provenance | Relevant dependency propagation retained |
| T18 | Authorized rollback | Historical interpretation restored; evidence retained |

Compare incremental results against a deterministic full rebuild using identical evidence, controls, and method versions. Where merge ordering admits multiple valid structures, compare declared semantic invariants and qualification results rather than assuming identical tree shape. Measure visited nodes, recomputed nodes, wall time, memory, qualification cost, and missed impacts. Report worst-case as well as typical cost. No sublinear update guarantee is asserted.

## 17. Implementation roadmap and open residuals

Start with one curve, fixed causal framing, immutable logical generations, an exact interval index, and an explicit acyclic dependency graph. Add late observations and revisions before introducing cross-plane family and method changes. Then compare local and full reconstruction under controlled fixtures and chronological replay. Introduce learned localization only after the deterministic reference is reliable.

Open questions include dynamic dependency discovery, efficient generation storage, bounded cyclic propagation, concurrent multi-curve updates, learned granularity selection, and qualification under distribution shift. SQL-friendly tables and transactional publication are plausible implementation choices, not mandated physical designs. External meta-control remains fixed in the initial MVP.

## 18. Related work within the repository and closing principle

- [MCN-MLP-008 — Offline construction and online in-situ growth](../papers/MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md)
- [MCN-MLP-012 — Internal RDI](../papers/MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [MCN-MLP-014 — Localized evolution](../papers/MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [SPEC-010 — Diagnostic evidence](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-011 — Localized evolution and branching](SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [SPEC-012 — Learning trigger graph](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [EX-006 — Offline-to-online growth lab](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md)

The linked assets are planned repository-relative references and require release-time verification. The YAML records require formal schema implementation; the algorithm and conformance suite require execution before empirical claims can be made.

> Preserve evidence independently of interpretation, localize change before computing, qualify every affected contract, and propagate only justified intelligence deltas without sacrificing correctness.
