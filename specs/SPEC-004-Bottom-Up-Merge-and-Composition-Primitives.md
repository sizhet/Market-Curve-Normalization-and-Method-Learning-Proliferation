# SPEC-004 — Bottom-Up Merge and Composition Primitives

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and conformance validation pending.

![Elementary CCC and bottom-up composition](../figures/Fig-005-Elementary-CCC-and-Bottom-Up-Composition.png)

## 1. Purpose and scope

This specification defines the computational primitives by which elementary CCC objects become larger structural objects. It connects the observation model of SPEC-001, transformation contracts of SPEC-002, and elementary objects and structural sentences of SPEC-003 to the multi-granularity organization of SPEC-005.

The central distinction is between **homogeneous merge**, which establishes a qualified common representation, and **heterogeneous composition**, which establishes a qualified organization of distinguishable components. Both operations may increase granularity, but they make different structural assertions. Neither operation authorizes deletion of source evidence.

The initial implementation targets ordered, piecewise-linear market curves. General trajectory graphs, learned composition grammars and distributed execution are extension targets. The specification does not establish trading predictability or the superiority of bottom-up computation over established segmentation methods.

## 2. Normative terminology

MUST denotes a mandatory conformance requirement; SHOULD denotes a recommended default with documented exceptions; MAY denotes an optional capability. Qualification is always relative to a declared purpose, perspective, evidence snapshot and control version. A qualified object is not universally valid.

| Primitive | Structural assertion |
|---|---|
| MERGE | Children admit a common representation under a declared contract |
| COMPOSE | Children form a meaningful larger structure under a declared relation contract |
| REFINE | A parent is inspected or represented at a finer granularity |
| REJECT | A proposed operation fails a mandatory condition |
| DEFER | Available evidence or resources do not permit a decision |

A failed merge MUST NOT automatically imply successful composition. Composition requires its own evidence and relation checks.

## 3. Input object and support contracts

Let an elementary or composite object be represented abstractly as

$$C_i=(I_i,F_i,L_i,E_i,P_i,V_i,Q_i),$$

where $I_i$ is ordered observation support, $F_i$ structural attributes, $L_i$ internal relations, $E_i$ evidence references, $P_i$ perspective, $V_i$ version lineage, and $Q_i$ qualification state.

For the ordered curve MVP, support is expressed by a snapshot identifier and an inclusive pair of sample indices. Adjacent segments may share one boundary sample; they MUST NOT double-count the interval or its duration. A support union must distinguish sample membership from interval membership. Missing intervals are explicit gaps rather than invented observations.

Inputs MUST reference compatible coordinate frames, units, snapshot versions and feature definitions. A conversion or alignment is permitted only through a separately identified transformation contract. Cross-curve common-representation learning is not the same operation as merging adjacent segments of one curve.

Every candidate operation MUST declare its purpose, perspective, applicable method version, control version, evidence cutoff and expected output type.

## 4. Homogeneous merge primitive

For an ordered collection $G=(C_1,\ldots,C_k)$, define

$$\operatorname{Merge}(G;M,K)\rightarrow(C^*,Q,R),$$

where $M$ is a representation construction method, $K$ a control contract, $Q$ a qualification record and $R$ residual evidence. The result is a candidate until qualification and commit succeed.

The common representation $C^*$ may be a chord, fitted line, constant regime or other declared model. The MVP uses a chord between the first and last observed points. A merge MUST check the complete support of the proposed parent, not merely the latest pair of children.

For normalized points $(x_j,y_j)$ with strictly increasing $x_j$, the chord is

$$\hat y(x)=y_a+\frac{y_b-y_a}{x_b-x_a}(x-x_a).$$

The maximum observed chord residual is

$$r_\infty(G)=\max_{j\in I(G)}|y_j-\hat y(x_j)|.$$

For elementary slopes $s_i$, define $d_s(G)=\max_i s_i-\min_i s_i$. A simple control contract requires $r_\infty\le\epsilon_y$ and $d_s\le\epsilon_s$, along with support and evidence checks. These thresholds are illustrative engineering choices, not universal market constants.

The chord error is evaluated at observed samples only. It does not establish fidelity between observations without additional assumptions. A zero-duration segment MUST be rejected or handled by a separately qualified event primitive.

## 5. Local compatibility versus global qualification

Consider consecutive slopes 1.0, 1.2 and 1.4, each with unit duration. With a slope-spread tolerance of 0.25, both adjacent pairs pass the slope criterion. The complete group has spread 0.4 and fails. Pairwise compatibility is not transitive.

For points $(0,0),(1,1),(2,2.2),(3,3.6)$, the complete chord has slope 1.2 and maximum observed residual 0.2. The two adjacent pair chords each have maximum residual 0.1. With $\epsilon_y=0.15$ and $\epsilon_s=0.25$, either pair is admissible but the full group is not.

An implementation MUST preserve sufficient child information to recompute the full-group tests. Testing only the slopes of previously merged parents may hide elementary differences. For this reason, the slope extrema in the MVP refer to the declared elementary descendants, not merely immediate children.

This example also exposes order dependence: merging the left pair first and merging the right pair first can produce different valid partitions. The MVP uses deterministic tie-breaking; it does not claim a globally optimal segmentation.

![Homogeneous merge and heterogeneous composition](../figures/Fig-006-Homogeneous-Merge-and-Heterogeneous-Composition.png)

## 6. Heterogeneous composition primitive

Define

$$\operatorname{Compose}(G,L;M_c,K_c)\rightarrow(C^{\mathrm{comp}},Q_c,R_c).$$

Here $L$ contains typed relations among children, $M_c$ constructs the composite representation, and $K_c$ qualifies the relations and aggregate support. The output retains an ordered structural sentence and MAY expose aggregate features such as total duration, net displacement and transition counts.

Examples include UP–DOWN, acceleration–deceleration, event–response, and a sequence of distinct upward regimes. A composite object MUST NOT claim a homogeneous common model unless that model passes a separate merge contract.

The MVP composition contract requires compatible frames, ordered coverage, explicit boundary links, valid child references and a declared relation grammar. Gaps MAY be supported by an explicit GAP link if the control contract permits it. An UNKNOWN transition MUST remain unknown rather than be inferred as a valid semantic relation from adjacency alone.

Composition may represent a structural sequence without claiming that its market interpretation is causal. A semantic label such as REVERSAL is a qualified description under a perspective, not a prediction.

## 7. Node and link intelligence

A node stores attributes of a component. A link stores attributes of its relation to another component. In the ordered MVP, a boundary link can contain continuity residual, slope change, elapsed gap, relation type, evidence and qualification status.

For adjacent segments with slopes $s_i$ and $s_{i+1}$, the slope-change attribute is $\Delta s=s_{i+1}-s_i$. A negative value is not by itself a reversal: both segments may still be upward. The relation classifier MUST use its declared rule and thresholds.

When merging, internal links remain reachable through child references. When composing, the links are first-class elements of the parent structural sentence. Link features MAY be used in candidate retrieval but MUST NOT replace their underlying relation records.

## 8. Candidate record schema

The following YAML is a proposed logical record, not a machine-validated schema. IDs are illustrative.

```yaml
operation_id: op-004-001
operation_type: MERGE
status: CANDIDATE
input_refs:
  - {id: c-a-01, version: 1}
  - {id: c-a-02, version: 1}
snapshot_ref: {id: curve-a, version: 1}
frame_ref: {id: relative-progress-return, version: 1}
perspective_ref: slope-and-chord-v1
purpose: shape-comparison
method_ref: {id: endpoint-chord, version: 1}
control_ref: {id: merge-policy, version: 1}
evidence_cutoff: '2026-12-08T12:00:00Z'
support:
  first_sample: 0
  last_sample: 2
  interval_count: 2
candidate_output_ref: null
qualification_ref: null
residual_refs: []
```

The operation identity MUST be stable under retry. A content hash MAY support deduplication, but equivalent hash values do not substitute for semantic qualification. A committed operation references immutable input versions and its exact control and method versions.

## 9. Control CCC and qualification record

```yaml
control_id: merge-policy
version: 1
perspective: slope-and-chord-v1
hard_constraints:
  compatible_frame: true
  contiguous_support: true
  strictly_increasing_x: true
  max_chord_residual: 0.005
  max_elementary_slope_spread: 0.01
  preserve_child_refs: true
  require_causal_evidence: true
soft_preferences:
  prefer_fewer_nodes: true
  tie_break: leftmost
resource_limits:
  max_candidate_evaluations: 1000
  max_depth: 16
```

```yaml
qualification_id: q-004-001
operation_ref: op-004-001
status: PASS
checks:
  - {name: support, result: PASS}
  - {name: chord_residual, value: 0.0, limit: 0.005, result: PASS}
  - {name: slope_spread, value: 0.0, limit: 0.01, result: PASS}
  - {name: evidence_traceability, result: PASS}
reverse_check:
  child_refs_resolvable: true
  original_support_recoverable: true
  lost_distinctions_declared: true
residual_refs: []
```

A production record MUST include all mandatory checks, their method versions, and evidence references; the example abbreviates these fields. Hard constraints cannot be overridden by a favorable soft score. Missing mandatory evidence produces DEFER, not PASS. Control inheritance and closure are specified in SPEC-008 and SPEC-009.

## 10. Two-Ways CCC qualification

Forward qualification asks whether the children justify the proposed common or composite representation. Reverse qualification asks whether the representation's claims remain supported when traced back to its children and whether disqualifying distinctions have been suppressed.

For a merge, reverse checking includes reconstruction error and recoverability of child evidence. For a composition, it includes relation support, order and coverage. Counterexamples MUST be retained even when an alternative representation succeeds.

These are operational interpretations of Two-Ways CCC for this specification; they are not a claim that every reverse check is an exact inverse transformation. Raw evidence recoverability and numerical reconstruction fidelity are distinct properties.

## 11. Bottom-up construction algorithm

```text
BUILD(snapshot, elementary_objects, controls, budget):
    validate_snapshot_and_order()
    active = ordered elementary_objects
    candidates = adjacent_merge_candidates(active)
    while candidates not empty and budget remains:
        proposal = select_deterministically(candidates)
        if proposal references stale active versions:
            discard proposal; continue
        consume evaluation budget
        result = qualify_merge(proposal, complete_support, controls)
        record result and residuals
        if result is PASS:
            parent = commit_versioned_merge(result)
            replace its children in active frontier with parent
            refresh affected adjacent candidates
        else:
            mark this input-version/control-version proposal evaluated
    if budget exhausted:
        return frontier with INCOMPLETE_SEARCH status
    for each proposed composite of the remaining frontier:
        qualify relation grammar, support and evidence
        commit only qualified composites within remaining budget
    return roots, retained descendants, links, residuals, search status
```

Candidate selection MAY use a priority queue. The MVP may use a deterministic left-to-right scan. A rejected proposal is reconsidered only if its inputs, method, control or relevant evidence change. Each successful merge reduces the active frontier size; composition is bounded by depth and resource limits. These conditions prevent an unbounded loop within a fixed construction invocation.

With $n$ elementary segments there are at most $n-1$ successful binary merges. Full-support rescanning can nevertheless require quadratic work in an unfavorable merge order. A priority queue does not remove that cost. Cached extrema and sufficient statistics MAY accelerate compatible checks; exact maximum chord residual requires a valid bound or an exact support evaluation. Performance claims require measurement.

## 12. Worked example: three normalized curves

Use the synthetic curves from SPEC-002 and SPEC-003, with common normalized X coordinates $[0,0.5,1]$.

| Curve | Y values | Elementary slopes | Slope spread | Max chord residual |
|---|---|---|---:|---:|
| A | 0, 0.02, 0.04 | 0.04, 0.04 | 0 | 0 |
| B | 0, 0.02, 0.04 | 0.04, 0.04 | 0 | 0 |
| C | 0, 0.03, 0.04 | 0.06, 0.02 | 0.04 | 0.01 |

Under the example control limits of 0.005 for chord residual and 0.01 for slope spread, A and B each qualify for an intra-curve merge. C fails both checks. If its boundary link and support satisfy the composition grammar, C may instead become an ordered UP–UP composite with slope change -0.04.

All three curves have net normalized displacement 0.04. A coarse direction-only perspective can group them, while the finer slope-and-transition perspective distinguishes C. The original duration and price scales of A and B remain accessible through transformation provenance. The fact that A and B have identical normalized representations does not itself qualify a cross-curve family or a trading rule.

## 13. API contracts

| Logical API | Required behavior |
|---|---|
| propose_merge(inputs, method, control) | Construct candidate without modifying active state |
| qualify_merge(candidate, snapshot) | Evaluate full-support constraints and reverse checks |
| propose_composition(inputs, links, grammar) | Construct typed composite candidate |
| qualify_composition(candidate, snapshot) | Validate relations, coverage and evidence |
| commit_operation(candidate, qualification, expected_version) | Atomically publish qualified structural delta |
| refine(parent_ref, perspective) | Resolve retained descendants or propose finer extraction |
| explain_residual(operation_ref) | Return failed checks, evidence and affected support |
| invalidate_dependencies(delta) | Mark affected derived objects for requalification |

Calls MUST return explicit status, versioned references and diagnostic information. Stale expected versions MUST fail rather than silently overwrite concurrent changes. A commit is idempotent for the same operation identity and payload. The logical API is database-neutral; SQL tables and transactions are one possible implementation.

## 14. Residual codes and Internal RDI

| Code | Meaning | Suggested diagnostic direction |
|---|---|---|
| SUPPORT_GAP | Missing interval | Inspect observation coverage or gap policy |
| SUPPORT_OVERLAP | Invalid interval overlap | Inspect segmentation and support ownership |
| FRAME_MISMATCH | Incompatible coordinates | Inspect transformation contracts |
| ZERO_DURATION | Undefined slope | Inspect event representation |
| CHORD_RESIDUAL_EXCEEDED | Common model fails fidelity | Inspect local shape or alternative model |
| SLOPE_SPREAD_EXCEEDED | Elementary differences exceed limit | Inspect grouping or perspective |
| LINK_UNQUALIFIED | Relation lacks support | Inspect relation classifier or evidence |
| EVIDENCE_UNAVAILABLE | Mandatory evidence missing | Acquire evidence or defer |
| CONTROL_CONFLICT | Inconsistent settings | Invoke control closure diagnostics |
| STALE_VERSION | Dependency changed | Rebuild affected candidate |
| BUDGET_EXHAUSTED | Search incomplete | Preserve frontier and resume if authorized |

A residual is evidence of a failed or incomplete contract, not proof of a causal explanation. Internal RDI SHOULD localize the affected object, link, method or control before proposing a change. A threshold must not be relaxed merely to make a failed candidate pass.

## 15. Online growth and CDE

Offline construction begins from elementary objects. Online updates begin by locating affected support and dependencies in the existing hierarchy. An appended sample can change a terminal segment, its boundary link and ancestors; a late correction may affect a nonterminal subtree. A transformation refit may affect the entire curve.

A CDE delta MUST record the base version, changed objects, dependency impact, qualification evidence and rollback information. New valid observations remain committed even if the proposed structural delta fails. Rollback restores an authorized logical structural version, not the historical absence of newly received evidence.

Unaffected objects SHOULD be reused only when their dependency contracts remain valid. Locality is an optimization hypothesis, not a guarantee. SPEC-005 and SPEC-006 define indexing and online localization in more detail.

## 16. From fixed primitives to growing method intelligence

The MVP uses fixed construction and qualification methods. Later systems may learn alternative common models, merge ordering policies, relation grammars, feature perspectives and scoped control settings. Each learned candidate requires its own method identity, applicability contract and independent qualification.

A repeated merge failure can trigger a model-learning problem; a relation failure can trigger link-classifier learning; excessive evaluation cost can trigger search-policy learning. These are potential endogenous method-learning problems, subject to admission, deduplication and resource governance under SPEC-012. They are not automatically acquired intelligence.

## 17. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| CT-01 | A and B synthetic curves | Separate intra-curve merges pass |
| CT-02 | C synthetic curve | Merge fails both numerical checks |
| CT-03 | C with valid UP–UP grammar | Composition passes, differences retained |
| CT-04 | Slopes 1, 1.2, 1.4 | Pairwise pass does not authorize full merge |
| CT-05 | Shared endpoint | Duration and intervals not double-counted |
| CT-06 | Missing interval | Merge fails; composition requires explicit gap policy |
| CT-07 | Frame mismatch | No implicit conversion |
| CT-08 | Zero duration | Reject slope primitive |
| CT-09 | Missing evidence | DEFER, no qualified commit |
| CT-10 | Stale version | Commit rejected |
| CT-11 | Reverse evidence lookup | Original children and links resolvable |
| CT-12 | Repeated identical operation | Idempotent result |
| CT-13 | Budget exhaustion | Incomplete frontier preserved |
| CT-14 | Late observation revision | Affected dependencies marked for requalification |
| CT-15 | Equal-priority candidates | Deterministic partition under fixed policy |
| CT-16 | Failed composition grammar | No automatic fallback commit |

These are proposed tests, not executed results. Numerical comparisons require declared floating-point tolerances and units. Evaluation SHOULD compare reconstruction fidelity, compression, runtime, memory, update cost and order sensitivity against standard piecewise segmentation and hierarchical agglomeration baselines under matched budgets.

## 18. Related specifications and relay

- [SPEC-001 — Observation data model](SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [SPEC-002 — Transformation contracts](SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-003 — Elementary CCC and structural sentences](SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-005 — Multi-granularity tree and index](SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [SPEC-006 — Online delta protocol](SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-008 — Control CCC](SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-009 — Control closure](SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC-010 — Internal RDI](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-012 — Method learning trigger graph](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Paper 005 — Bottom-up curve composition](../papers/MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [Paper 006 — Homogeneous and heterogeneous composition](../papers/MCN-MLP-006-Homogeneous-Merge-and-Heterogeneous-Structural-Composition.md)
- [EX-003 — Bottom-up composition lab](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md)
- [EX-004 — Homogeneous and heterogeneous composition lab](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)
- [EXT-002 — Finite-element inspiration](../extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md)

The finite-element analogy motivates local computational objects and their assembly; it does not imply that this curve algorithm is a finite-element solver. All relative links are planned repository paths and require release-time verification. The schema, thresholds and deterministic search policy are proposed MVP decisions subject to revision after testing.

> **Merge what can be qualified as common, compose what must remain distinct, and preserve the evidence that permits intelligence to grow again.**
