# SPEC-005 — Multi-Granularity Tree and Variable-Size Block Index

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and conformance testing pending.

![Multi-granularity intra-curve and inter-curve learning](../figures/Fig-007-Multi-Granularity-Intra-Curve-and-Inter-Curve-Learning.png)

## 1. Purpose and scope

This specification defines the persistent organization and computational access contracts for variable-size CCC blocks. It connects elementary structural extraction (SPEC-003) and bottom-up composition (SPEC-004) to online localization (SPEC-006) and population-level method dispatch (SPEC-007).

A market curve is not necessarily best represented by equal-length windows or a fixed-depth hierarchy. Different regions may support different structural resolutions. A long homogeneous passage may be represented by one qualified block, while a short transition may require several elementary CCCs. The system must preserve both representations and their evidence without forcing uniform segmentation.

The Multi-Granularity Tree (MGT) expresses structural containment and composition. The Variable-Size Block Index (VSBI) provides access to blocks by support, scale, structural attributes, and optional encoding. Neither structure substitutes for the other. The index is a derived access structure, not an independent source of structural truth.

The MVP covers ordered one-dimensional support with multiple numerical channels, versioned snapshots, deterministic composition, and exact range retrieval. Approximate encoding search and adaptive index selection are optional extensions.

## 2. Normative conventions

MUST denotes a required conformance condition; SHOULD denotes a recommended default; MAY denotes an optional capability. The YAML examples are illustrative logical records, not executable validation schemas. Identifiers are opaque, versioned references. All thresholds are illustrative unless supplied by an authorized Control CCC.

The specification distinguishes three organizations:

| Organization | Primary relationship | Purpose |
|---|---|---|
| Object composition tree | Part–whole | Represent one curve under one perspective |
| Knowledge differential tree | Similarity and distinction | Organize CCC families across curves |
| Method dispatch tree | Applicability and selection | Locate qualified computational methods |

VSBI MAY index objects from multiple organizations, but MUST retain their organization type. An overlap in support does not establish similarity, and similarity does not establish method applicability.

## 3. Support and granularity contracts

Let a curve snapshot contain ordered observations `o[0] ... o[n]`. Elementary edges are indexed `0 ... n-1`. A block with edge support `[a,b)` covers edges a through b-1 and observations a through b inclusive. Thus adjacent blocks share a boundary observation without double-counting edges. A zero-edge point event is a separate typed object, not an ordinary interval block.

Each block MUST identify its curve snapshot, perspective, coordinate frame, support kind, and evidence references. Original event-time coordinates and normalized coordinates MUST NOT be silently mixed. If a transformation changes correspondence, the mapping defined in SPEC-002 MUST be retained.

Granularity is a vector rather than simply tree depth:

- elementary edge count and original duration;
- normalized support width, when defined;
- structural resolution and feature schema;
- composition depth and child count;
- declared approximation or reconstruction error.

Tree depth is an organizational attribute, not a universal measure of physical scale. Blocks of equal duration may have different structural complexity. Blocks with different durations may express the same normalized structural pattern.

Missing intervals MUST remain explicit. A block spanning a gap MUST declare the gap and the policy authorizing its representation; it MUST NOT imply observations exist inside the gap.

## 4. Multi-Granularity Tree model

For a fixed snapshot and perspective, define `T=(V,E,r)`, where V contains versioned CCC nodes, E contains directed composition links, and r is a root. The MVP permits a forest when no qualified root exists. A synthetic collection root MAY organize a forest but MUST NOT assert homogeneous structural qualification.

A non-leaf node contains an ordered list of children. Children MUST have disjoint edge interiors, and their union MUST equal the parent's declared support, except for explicitly represented gaps. Parent and child versions MUST belong to a consistent snapshot or an explicitly authorized reuse mapping.

Each composition node MUST declare its operation: `HOMOGENEOUS_MERGE`, `HETEROGENEOUS_COMPOSITION`, or `COLLECTION_ONLY`. A homogeneous parent requires global qualification over its complete support; a heterogeneous parent retains typed transition links. A collection root is navigational only.

Within one active tree, each non-root node has exactly one parent. Alternative decompositions MAY exist as separate perspective or candidate tree versions. Immutable records MAY be shared physically across versions; this storage sharing does not turn the logical tree into an unrestricted graph.

Cycles, orphaned active references, and ambiguous child ordering MUST be rejected. An ancestor MUST NOT be treated as an independent additional observation when aggregating evidence from its descendants.

## 5. Block record schema

```yaml
block_id: ccc:A:0-2:v1
schema_version: '0.1.0'
organization: OBJECT_COMPOSITION
curve_snapshot_ref: curve:A:v1
perspective_ref: slope-transition:v1
coordinate_frame_ref: normalized-progress:v1
support:
  kind: EDGE_INTERVAL
  start: 0
  end_exclusive: 2
  observation_refs: [A0, A1, A2]
  gaps: []
granularity:
  edge_count: 2
  normalized_width: 1.0
  composition_depth: 1
composition:
  operation: HOMOGENEOUS_MERGE
  children: [ccc:A:0-1:v1, ccc:A:1-2:v1]
  internal_link_refs: [link:A:1:v1]
features:
  schema_ref: slope-features:v1
  slope_min: 0.04
  slope_max: 0.04
  chord_max_residual: 0.0
qualification:
  status: QUALIFIED
  control_ref: control:slope:v1
  method_ref: merge:chord:v1
  evidence_refs: [evaluation:A:0-2:v1]
encoding_refs: []
lineage:
  predecessor_ref: null
  dependency_refs: [transform:A:v1]
```

A block record MUST resolve its children, methods, controls and evidence. Feature values MUST declare their units through the feature schema. Qualification is scoped to the stated purpose and control version, not a universal assertion of equality.

## 6. Variable-Size Block Index

The VSBI maps queryable keys to immutable block references. It MUST support variable support widths and MUST NOT require all blocks to occupy a uniform grid. A practical implementation MAY combine several physical indexes:

| Access path | Example key | Intended use |
|---|---|---|
| Identity | block ID and version | Direct retrieval |
| Support | snapshot, perspective, interval | Overlap and containment |
| Granularity | width, duration, edge count | Scale-restricted search |
| Structure | feature schema, type, ranges | Structural candidate filtering |
| Hierarchy | tree version, parent, child | Navigation and drill-down |
| Encoding (optional) | encoder version, vector | Approximate candidate retrieval |

An interval tree, augmented ordered tree, or database range index is a reasonable MVP implementation. A multiscale bucket index MAY accelerate scale queries but MUST check adjacent buckets or otherwise preserve the declared recall contract. The term VSBI specifies a logical capability, not a claim that a novel physical indexing algorithm has already been validated.

An index entry MUST identify the exact block version, tree version, visibility status and index generation. Candidate entries MUST be distinguishable from qualified entries. The default operational query MUST exclude unqualified or invalidated objects.

```yaml
index_entry_id: idx:A:0-2:v1
index_generation: generation:12
block_ref: ccc:A:0-2:v1
tree_ref: tree:A:slope:v1
snapshot_ref: curve:A:v1
perspective_ref: slope-transition:v1
frame_ref: normalized-progress:v1
support: {start: 0, end_exclusive: 2}
scale: {edge_count: 2, normalized_width: 1.0}
structural_keys: {direction: UP, slope_min: 0.04, slope_max: 0.04}
visibility: QUALIFIED
encoding_ref: null
```

## 7. Query semantics and result contracts

For query interval `[l,r)` and block `[a,b)`:

- OVERLAP: `a < r AND l < b`.
- CONTAINS_QUERY: `a <= l AND r <= b`.
- WITHIN_QUERY: `l <= a AND b <= r`.
- EXACT_SUPPORT: `a = l AND b = r`.

Adjacent intervals do not overlap in edge support. Point-event queries require their own predicate. Empty ordinary intervals MUST be rejected. Query frames MUST match or use an explicitly authorized coordinate mapping.

A query MAY request all levels, leaves only, or a non-overlapping frontier. A frontier is an antichain of nodes selected to cover the requested support, with no ancestor–descendant pair. If exact coverage requires splitting a boundary block, the system MUST descend or report partial coverage; it MUST NOT invent a qualified sub-block.

```yaml
query_id: q:001
snapshot_ref: curve:A:v1
tree_ref: tree:A:slope:v1
perspective_ref: slope-transition:v1
frame_ref: normalized-progress:v1
support: {start: 0, end_exclusive: 2}
relation: OVERLAP
resolution: ALL_LEVELS
qualification_filter: QUALIFIED
max_results: 100
```

The result MUST include the pinned generation, block references, coverage information, completeness status, and truncation or approximation indicators. Pagination MUST retain the same generation and stable ordering. A result cap MUST NOT silently turn an incomplete result into an exhaustive result.

## 8. Bottom-up construction and publication

The tree is constructed from elementary CCCs using the primitives in SPEC-004. Every accepted composition produces a new parent record, while preserving children and links. Candidate parents MUST remain isolated until qualified.

```text
BUILD(snapshot, perspective, control):
    leaves = extract_elementary_CCC(snapshot, perspective)
    frontier = ordered(leaves)
    while budget_available():
        candidates = propose_adjacent_compositions(frontier)
        candidate = select_deterministically(candidates)
        if candidate is absent: break
        result = qualify_complete_support(candidate, control)
        if result.passed:
            parent = materialize(candidate, result.evidence)
            frontier = replace_children(frontier, parent)
        else:
            record_residual(candidate, result)
            mark_attempted(candidate, control.version)
    tree = validate_forest(frontier)
    index = build_derived_index(tree)
    publish_consistent_generation(tree, index)
    return tree
```

Candidate selection MUST avoid repeating an unchanged rejected candidate indefinitely. A successful merge of at least two frontier nodes reduces frontier size. Heterogeneous composition follows the same progress rule. The procedure terminates when no eligible candidate remains or the budget is exhausted; the resulting forest remains valid.

Publication MUST make tree and index mutually consistent. A transactional database MAY publish both atomically. Alternatively, immutable generations MAY be prepared and a single manifest pointer switched after validation. Readers MUST pin a generation before traversal.

## 9. Top-down localization and evidence drill-down

The VSBI supports a two-phase localization process:

1. Candidate localization by support, granularity, structural keys or optional encoding.
2. Structural qualification by reading actual CCC records, links, controls and underlying evidence.

A coarse parent MAY be sufficient for a query whose purpose tolerates its approximation. Otherwise the system descends to children. A failed parent comparison MUST NOT automatically eliminate all descendants unless a valid pruning bound is established. For example, a parent average slope outside a query range does not prove that every child slope lies outside that range.

Approximate vector search MAY omit relevant candidates; its recall must be measured against exact search. A distance in an encoding space is not a qualification certificate. Two-Ways CCC evaluation MUST use the relevant explicit contracts and evidence.

### 9.1 Head search and expandable filler words

A Head Search Expression MAY project a structural sentence onto anchor family or subtype labels and compressed filler labels. It MUST declare its perspective, granularity, vocabulary version, compression policy and references to the underlying word occurrences. Head matching MUST NOT be treated as a qualification of underlying curve equivalence.

A filler word MAY serve as an expandable structural space holder. Its observation support and drill-down references MUST be retained. Expansion MAY reveal additional qualified structural words and require localized reorganization. Within a declared non-overlapping frontier, anchor and filler supports MUST respect the existing coverage and shared-endpoint contracts; alternative or nested interpretations MUST NOT be counted as additional independent coverage.

Approximate head retrieval MAY prioritize candidates but MUST NOT substitute for mandatory dependency discovery or evidence-based qualification. Detailed comparisons MAY invoke versioned scoring and decision plugins on selected blocks. Revisions to a head or word MUST propagate through recorded dependent indexes and results under the existing update protocol.

## 10. Online in-situ growth

![Offline construction and online in-situ growth](../figures/Fig-008-Offline-Construction-and-Online-In-Situ-Growth.png)

An observation delta first commits to the evidence layer under SPEC-001. The system then determines affected structural supports and dependencies. A new tail observation may extend a block, create a sibling, or require a new parent. A late correction may affect interior blocks and their ancestors.

```text
UPDATE(delta, active_generation):
    evidence_snapshot = commit_observation_delta(delta)
    seeds = locate_affected_blocks(delta, active_generation.index)
    impacted = dependency_closure(seeds, delta)
    candidate = reconstruct_or_extend(impacted, evidence_snapshot)
    if qualification_and_regression_pass(candidate):
        stage_tree_and_index_delta(candidate)
        publish_consistent_generation(candidate)
    else:
        preserve_evidence_and_residual(delta, candidate)
        mark_affected_intelligence_stale_or_unavailable()
        route_to_internal_RDI(candidate)
```

The affected set MUST include nonlocal dependencies, such as a duration normalization parameter that changes the entire coordinate frame. Range overlap alone is insufficient. A prior generation remains available for historical replay but MUST NOT be presented as qualified for the new snapshot without an explicit compatibility check.

CDE rollback restores a consistent intelligence generation, not the deletion of valid new observations. Reused blocks MUST carry explicit evidence and frame compatibility. Full reconstruction is permitted when local repair cannot meet the contract.

## 11. Worked example: variable block sizes

Consider synthetic normalized observations at x = [0, 0.25, 0.5, 0.75, 1] and y = [0, 0.01, 0.02, 0.015, 0.025]. Elementary slopes are [0.04, 0.04, -0.02, 0.04]. Under an illustrative slope-spread tolerance of 0.005, the first two edges may merge with zero chord residual. The remaining transitions must retain their distinctions.

```text
R [0,4) HETEROGENEOUS_COMPOSITION
├── B [0,2) HOMOGENEOUS_MERGE
│   ├── E0 [0,1)
│   └── E1 [1,2)
├── E2 [2,3)
└── E3 [3,4)
```

The root preserves UP–DOWN–UP structure. Its chord residual is not used as a homogeneous qualification certificate. The index contains six blocks, with edge widths 1, 2 and 4.

| Query | Expected exact result |
|---|---|
| OVERLAP [1,3), all levels | R, B, E1, E2 |
| WITHIN_QUERY [0,2), all levels | B, E0, E1 |
| CONTAINS_QUERY [1,2), all levels | R, B, E1 |
| Frontier covering [0,4), prefer qualified largest blocks excluding R | B, E2, E3 |

The frontier has four elementary edges in total, not six or eight. Counting ancestors and descendants together would duplicate evidence. If a new edge is appended, the system can preserve B when its evidence and coordinate frame remain compatible. If x was defined by total final duration, however, appending changes normalized x for earlier observations; the system must evaluate those dependencies before reuse.

## 12. Inter-curve retrieval and method dispatch

Population-level search MAY retrieve blocks from multiple curve snapshots using comparable feature schemas and normalization contracts. Candidate matches MUST identify their respective frames and transformation versions. A normalized support interval is not an original-time interval shared across instruments.

Inter-curve learning can use VSBI to retrieve candidate structural sentences, compare their nodes and links, and propose CCC families. Qualified family membership is maintained by the knowledge differential organization; method applicability is maintained by the dispatch organization. Neither is inferred merely from an index hit.

## 13. Control and diagnostic interfaces

Control CCC SHOULD define allowable granularities, approximation budgets, merge policies, query completeness requirements, and computational budgets. A learned setting remains a candidate until qualified. The system MUST NOT loosen structural thresholds merely to make an index query succeed.

| Residual code | Meaning / diagnostic direction |
|---|---|
| SUPPORT_INVALID | Invalid or inconsistent interval |
| FRAME_MISMATCH | Incompatible coordinate frames |
| COVERAGE_GAP | Missing support or unauthorized gap |
| CHILD_OVERLAP | Duplicate edge coverage |
| TREE_CYCLE | Invalid composition dependency |
| QUALIFICATION_STALE | Control or evidence changed |
| INDEX_STALE | Index generation inconsistent |
| INDEX_MISSING_ENTRY | Qualified block not retrievable |
| QUERY_TRUNCATED | Incomplete result due to limits |
| PRUNING_UNSOUND | Relevant candidate incorrectly excluded |
| DEPENDENCY_UNRESOLVED | Impact closure cannot be established |
| BUDGET_EXHAUSTED | Search or construction stopped by budget |

Internal RDI SHOULD distinguish index defects, structural defects, transformation defects and control defects. Rebuilding an index cannot repair an invalid CCC; changing a CCC cannot repair an unrelated query implementation defect.

## 14. Logical API contracts

| Operation | Required input | Output |
|---|---|---|
| build_tree | snapshot, perspective, control | candidate forest and evidence |
| validate_tree | forest, contracts | qualification report |
| build_index | qualified tree generation | staged index generation |
| publish_generation | tree, index, expected active version | committed manifest or conflict |
| query_blocks | pinned generation, query | references and completeness |
| drill_down | block, target resolution | children or explicit limit |
| select_frontier | support, resolution, policy | non-overlapping coverage |
| apply_delta | observation delta, generation | affected set and candidate generation |
| verify_index | generation | missing, extra and stale entry report |

All mutating operations MUST be version-aware and idempotent where retried with the same operation identifier. Concurrent publication MUST detect conflicts. Failed staging MUST NOT expose partially updated structures to operational readers.

## 15. Complexity and engineering trade-offs

For n elementary leaves, a tree with at least two children per internal node contains at most 2n-1 nodes, excluding auxiliary collection objects and alternative versions. Multiple perspectives and retained generations increase storage. Full-support qualification can be quadratic in a highly unbalanced construction if every ancestor rescans all observations. Cached sufficient statistics MAY reduce cost where they are mathematically valid; they MUST NOT replace evidence checks for unsupported metrics.

A suitable balanced interval index can support overlap reporting in O(log N + k) time under its implementation assumptions, where N is indexed blocks and k is returned matches. This is not a guarantee for every database, combined predicate, or approximate search. Index maintenance, dependency propagation and qualification costs must be measured separately. An update can require O(N) work in the worst case.

Baselines SHOULD include fixed-size windows, flat interval scans, fixed dyadic hierarchies, and conventional interval indexes over the same qualified blocks. This separates the value of adaptive structural organization from the value of indexing itself.

## 16. MVP conformance tests

| ID | Test | Required outcome |
|---|---|---|
| T01 | Adjacent intervals | No edge overlap |
| T02 | Parent coverage | Exact union or declared gaps |
| T03 | Cyclic child references | Reject |
| T04 | Unqualified homogeneous parent | Exclude operationally |
| T05 | Worked example overlap | R, B, E1, E2 |
| T06 | Worked example containment | R, B, E1 |
| T07 | Frontier aggregation | Four edges, no double count |
| T08 | Frame mismatch | Reject or authorized mapping |
| T09 | Result limit | Explicit incomplete status |
| T10 | Stale index entry | Detect and exclude |
| T11 | Concurrent publication | One consistent generation per reader |
| T12 | Tail append, stable frame | Reuse compatible unaffected blocks |
| T13 | Duration-dependent append | Re-evaluate nonlocal dependencies |
| T14 | Late correction | Requalify affected closure |
| T15 | Failed candidate update | Preserve evidence and old replay generation |
| T16 | Approximate candidate retrieval | Measure recall against exact baseline |
| T17 | Unsound parent pruning | Retrieve qualifying descendants |
| T18 | Budget exhaustion | Return valid partial forest and status |

These are proposed tests, not reported execution results. Numeric comparisons MUST use declared tolerances.

## 17. Method learning and proliferation

Indexing itself can expose method learning problems: poor candidate recall may trigger retrieval-method learning; excessive traversal may trigger granularity selection learning; expensive qualification may trigger sufficient-statistic learning; unstable updates may trigger dependency-localization learning. Each trigger requires a recorded residual, novelty and actionability checks, a bounded experiment, and independent qualification under SPEC-012.

A new index policy may improve retrieval without improving method learning capability. Reinforcement requires held-out learning tasks, matched budgets, and lifecycle cost evaluation. A faster index alone is not evidence of endogenous intelligence proliferation.

## 18. Related documents and implementation boundaries

- [SPEC-001 — Observation data model](SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [SPEC-002 — X-Y framing](SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-003 — Elementary CCC](SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-004 — Composition primitives](SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [SPEC-006 — Online localization](SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-007 — Family and dispatch](SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-012 — Trigger graph](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Paper 007 — Multi-granularity learning](../papers/MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md)
- [EX-005 — Inter-curve alignment](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md)
- [EX-006 — Online growth](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md)

The MVP uses a logical interval-based index, ordered composition trees, immutable generations, and deterministic qualification. Physical database selection, formal machine-readable schemas, distributed consistency, learned indexing, and comparative performance evaluation remain open engineering work. 

> Organize intelligence at the granularity justified by evidence, locate it through variable-size computational access, and preserve the structural paths through which it can be qualified and grown again.
