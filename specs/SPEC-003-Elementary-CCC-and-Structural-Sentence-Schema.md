# SPEC-003 — Elementary CCC and Structural Sentence Schema

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and conformance validation pending.

![CCC-encoded curve segments and structural sentences](../figures/Fig-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.png)

## 1. Purpose and scope

This specification defines the elementary structural objects from which multi-granularity market curve intelligence may be constructed. It establishes a typed interface between numerical observations, CCC encoding, structural sentences, bottom-up composition, inter-curve comparison, and method learning.

An Elementary CCC is elementary relative to a declared perspective, task, resolution and control contract. It is not necessarily an indivisible physical observation, a universal semantic atom, or an already qualified common pattern. A two-point segment may be elementary for slope comparison but insufficient for curvature estimation. The same evidence may support multiple elementary objects under different perspectives.

The MVP uses deterministic numerical extraction and explicit records. LLM proposals may supplement these records but cannot replace numerical evidence or qualification. The keywords MUST, SHOULD and MAY express proposed normative requirements, not claims of implemented compliance.

## 2. Architectural position

The processing sequence is:

```text
Observation Evidence (SPEC-001)
    -> X-Y Transformation (SPEC-002)
    -> Elementary CCC Extraction (SPEC-003)
    -> Structural Sentence Construction (SPEC-003)
    -> Merge / Composition (SPEC-004)
    -> Multi-Granularity Organization (SPEC-005)
    -> Inter-Curve Learning / Method Dispatch (SPEC-007)
```

This sequence describes dependencies rather than a mandatory one-pass execution order. Online localization may revisit an existing elementary object and initiate a local refinement. The Control Plane constrains extraction and composition; the Diagnostic Plane may identify insufficient resolution or an inappropriate descriptor. CDE provides reversible structural evolution without erasing original evidence.

## 3. Object roles and qualification states

| Object | Responsibility |
|---|---|
| Observation | Source evidence with temporal and revision semantics |
| Elementary CCC | Typed, scoped structural description of an observation support |
| Structural Sentence | Ordered or explicitly related CCC references with link semantics |
| CCC Encoding | Derived representation used for candidate retrieval or comparison |
| CCC Family | Inter-object commonality hypothesis with qualification evidence |
| Method | Versioned procedure for extraction, comparison, composition or qualification |

A single segment description is not evidence of commonality across a population. A CCC object may serve as a candidate or space-holder before inter-object qualification. Implementations MUST distinguish `candidate`, `qualified`, `rejected`, `superseded` and `invalidated`. Qualification MUST identify its purpose and scope; a qualified slope descriptor does not imply a qualified trading pattern.

## 4. Elementary support and granularity

Let a curve snapshot contain ordered observation references $o_0,\ldots,o_n$. A segment support is defined by a selected channel and an ordered interval of these references. The MVP represents a segment by inclusive endpoint indices $[i,j]$, with $i<j$ for slope extraction. Adjacent segments may share a boundary observation but MUST NOT double-count the corresponding edge in additive aggregation.

A point object may use $i=j$ when the descriptor requires no interval. Gaps, discontinuities and event boundaries MUST be explicit. No interpolation across a missing interval is permitted unless an applicable transformation or extraction contract authorizes it.

Granularity is governed by sampling resolution, minimum support, noise tolerance, maximum permitted gap, event boundaries and the purpose of comparison. A refinement creates new versioned child objects; it does not silently redefine the parent support. An elementary object may become a composite object in a finer perspective while retaining its original identity and evidence lineage.

## 5. Elementary CCC logical schema

The following YAML illustrates a proposed logical record, not a complete machine-validated schema. Identifiers and values are synthetic.

```yaml
schema_version: '0.1.0'
object_id: ccc:A:edge:0
revision: 1
object_type: curve.segment.elementary
perspective_id: normalized.shape.v1
purpose: shape_comparison
status: candidate
support:
  snapshot_id: snapshot:A:1
  transformation_result_id: transform:A:1
  channel_id: price
  start_index: 0
  end_index: 1
  observation_refs: [obs:A:0:r1, obs:A:1:r1]
  boundary_policy: shared_endpoint
  available_as_of: '2026-12-08T12:00:10Z'
features:
  - {name: delta_x, value: 0.5, unit: normalized_progress}
  - {name: delta_y, value: 0.02, unit: relative_change}
  - {name: slope, value: 0.04, unit: relative_change_per_progress}
  - {name: curvature, value: null, status: insufficient_support}
structure:
  type: rising_segment
  classification_method_ref: method:direction:1
control_ref: control:shape:1
extraction_method_ref: method:edge_features:1
encoding_refs: []
evidence_refs: [obs:A:0:r1, obs:A:1:r1]
qualification_refs: []
residual_refs: []
dependency_refs: [snapshot:A:1, transform:A:1, control:shape:1]
```

Object identity and revision MUST be distinct. A reference used for reproducibility MUST resolve to an exact revision. Features MUST declare units or a dimensionless convention, and unavailable values MUST carry a reason rather than silently becoming zero. A categorical type MUST identify its classification method and control contract. The `available_as_of` field denotes the declared knowledge cutoff, not the time at which the segment necessarily occurred.

## 6. Numerical descriptors and uncertainty

For a segment with transformed endpoints $(x_i,y_i)$ and $(x_j,y_j)$:

$$\Delta x=x_j-x_i,\quad \Delta y=y_j-y_i,\quad s=\Delta y/\Delta x.$$

Slope is defined only when the coordinate contract permits the division and the denominator exceeds the declared numerical tolerance. For an irregularly sampled interior point, a candidate curvature-related descriptor is the difference of adjacent slopes divided by the distance between their interval midpoints. It requires three valid points and compatible coordinates. It is not a universal geometric curvature estimator.

| Descriptor | Minimum evidence | Important limitation |
|---|---|---|
| Level | One point | Depends on Y framing |
| Displacement | Two points | Depends on coordinate units |
| Slope | Two distinct X positions | Sensitive to X and Y scaling |
| Direction | Valid displacement or slope | Threshold-dependent |
| Turning point | Adjacent valid segments | Noise and boundary sensitivity |
| Fit residual | Support and fitted model | Model- and metric-dependent |

Uncertainty MAY be represented by intervals, measurement quality flags or a declared statistical model. A confidence score MUST NOT be interpreted as a calibrated probability without a calibration contract. Extraction MUST preserve the distinction between missing evidence, numerical failure, and a valid feature value of zero.

## 7. Structural Sentence semantics

A Structural Sentence is a machine-readable organization of typed CCC objects and typed relationships. It may express temporal succession, adjacency, overlap, containment, transition, contrast or an explicitly qualified correspondence. Natural-language renderings are optional views, not the authoritative computational record.

The MVP uses a directed ordered path with explicit links. General graphs and nested sentences are extensions. Temporal succession does not imply causation. A sentence MUST declare its perspective, support, ordering semantics and boundary policy. Link attributes may themselves become CCC objects when their intelligence warrants independent learning.

```yaml
schema_version: '0.1.0'
sentence_id: sentence:A:shape
revision: 1
perspective_id: normalized.shape.v1
purpose: shape_comparison
status: candidate
ordering: transformed_x_ascending
nodes:
  - {position: 0, object_ref: 'ccc:A:edge:0@1'}
  - {position: 1, object_ref: 'ccc:A:edge:1@1'}
links:
  - link_id: link:A:0:1
    source_position: 0
    target_position: 1
    relation_type: adjacent_shared_endpoint
    attributes: {slope_delta: 0.0}
    method_ref: method:adjacency:1
    evidence_refs: [obs:A:1:r1]
support_ref: snapshot:A:1
control_ref: control:shape:1
qualification_refs: []
residual_refs: []
```

Every node reference MUST resolve. Every link MUST refer to valid positions and satisfy its declared relation. Repeated node references are permitted only if the sentence semantics explicitly allow them. The MVP forbids cycles in a temporal succession path, but does not impose that restriction on every future structural graph.

## 8. Encoding and the language-mediated interface

CCC Encoding is a derived representation, not a substitute for the object record. A vector, token sequence, symbolic expression or hybrid representation MAY be attached to an object or sentence. The encoding contract MUST declare feature ordering, units, missing-value policy, encoder version, perspective and comparison metric.

```yaml
encoding_id: enc:A:edge:0:1
source_ref: ccc:A:edge:0@1
encoder_ref: encoder:shape_features:1
perspective_id: normalized.shape.v1
feature_order: [delta_x, delta_y, slope]
values: [0.5, 0.02, 0.04]
missing_mask: [false, false, false]
metric_ref: metric:weighted_euclidean:1
information_preservation: lossy
```

A short encoding may fold distinct original structures into the same representation. Candidate retrieval using Euclidean distance SHOULD therefore be followed by evidence drill-down and structural qualification. Encodings from incompatible versions or perspectives MUST NOT be compared without an explicit alignment method.

UTN-compatible identifiers SHOULD distinguish object types, relation types, operations and method identities. The MVP does not prescribe a universal UTN vocabulary. An LLM may render a sentence as `rising segment followed by rising segment with unchanged slope`, or propose a different segmentation. Such a proposal MUST be parsed, type-checked and numerically verified before becoming an accepted structural assertion. A fluent description is not qualification evidence.

### 8.1 Anchor-centered words, data support and plugin access

A structural word MAY represent an elementary or composed CCC. The recommended first-tier anchor families are Peak, Valley and Cliff. An anchor-centered word MUST preserve its declared transition context and internal landmark reference. It MUST NOT automatically split at the landmark. Inflection-centered words MAY provide finer-grained refinement. Remaining filler words MAY use compressed representations under an explicit preservation contract.

Each word occurrence MUST resolve to an exact object revision, distinct from its family/type identifier and surface label. It MUST retain or reference its observation support, framing, attributes, constituent objects and relations, generation method, control, qualification state and evidence. Family subtype references MUST resolve to versioned definitions. Compressed filler words MUST retain support and declared drill-down paths; unknown or unavailable details MUST NOT be silently treated as zero or equivalent.

Similarity, Distance, Scoring and Decision Plugins MUST declare their required inputs, perspective, method and control revisions, applicability and output semantics. Invocations MUST record the exact word revisions and evidence used, and the resulting score or decision references. Missing required evidence MUST result in an explicit unresolved, deferred or inapplicable outcome rather than fabricated values.

Upstream references MUST support localization to the declared evidence and generation dependencies. Downstream dependency records MUST support identification of recorded consumers, including containing sentences, scores and decisions. Traceability does not imply mathematical invertibility or complete knowledge of unrecorded consumers. The surface word sequence is a derived search view, not a replacement for the data-backed objects.

## 9. Worked synthetic example

Consider the normalized curves from the preceding transformation specification. All have X coordinates `[0, 0.5, 1]`.

| Curve | Y coordinates | Edge slopes | Slope transition |
|---|---|---|---|
| A | 0, 0.02, 0.04 | 0.04, 0.04 | 0 |
| B | 0, 0.02, 0.04 | 0.04, 0.04 | 0 |
| C | 0, 0.03, 0.04 | 0.06, 0.02 | -0.04 |

All three sentences have the coarse direction sequence `[UP, UP]` if the positive threshold is below 0.02 in slope units. However, C differs from A and B in the slope-transition descriptor. Its interior deviation from the endpoint chord is 0.01, whereas A and B have zero deviation.

Under an illustrative homogeneous merge contract requiring both slope difference <= 0.01 and maximum chord deviation <= 0.005, A and B are eligible for merge; C is not. C may still be represented as a heterogeneous composite preserving both segments and their transition. This is a candidate decision under chosen thresholds, not an empirical market result.

The example illustrates why a structural sentence must preserve link intelligence in addition to node types. Coarse directional equivalence may be useful for retrieval while being insufficient for detailed qualification. The original duration and price scale also remain distinct even when normalized A and B coincide.

## 10. Bottom-up composition interface

SPEC-004 defines the merge and composition algorithms. SPEC-003 supplies the typed operands and evidence references. A composition request MUST identify the child revisions, ordered support, perspective, method and control revision. It MUST declare whether the operation is homogeneous merge or heterogeneous composition.

A parent descriptor MUST be recomputed from sufficient statistics or underlying evidence where necessary. For adjacent non-overlapping edges, displacement and duration are additive; slope is total displacement divided by total duration, not an unweighted average of child slopes. Maximum chord deviation generally cannot be recovered from child slopes alone. A parent MUST retain access to the support needed for its qualification.

A rejected merge MUST NOT destroy the children. A composite may preserve heterogeneous transitions without claiming homogeneous equivalence. Intra-curve composition is distinct from inter-curve family learning: combining adjacent segments is not the same operation as establishing commonality among independent curves.

## 11. Two-Ways CCC qualification interface

The forward direction evaluates whether the candidate representation satisfies the declared structural and numerical contract. The reverse direction seeks evidence against the candidate, including hidden differences, counterexamples, unsupported assumptions and violated constraints. The precise reverse algorithm is method-specific; it need not be a literal inverse transformation.

A qualification record MUST identify the claim, comparison scope, evidence revisions, metric, thresholds, counterevidence, outcome and method version. The reverse check may invalidate a coarse equivalence for one purpose while retaining it for another. A qualification result is scoped, versioned and revisable. Neither direction alone establishes general predictive validity.

## 12. Control, residual and diagnostic interfaces

Control CCC supplies minimum support, admissible descriptors, threshold values, missing-data policies, precision rules and permitted composition operations. Settings MUST be resolved before extraction. A child may specialize a setting only within its authorization and inherited constraints.

| Residual code | Meaning |
|---|---|
| SUPPORT_INSUFFICIENT | Descriptor requires more observations |
| GAP_UNAUTHORIZED | Support crosses a prohibited gap |
| X_DEGENERATE | Coordinate difference is unsuitable for division |
| PERSPECTIVE_MISMATCH | Incompatible structural interpretations |
| FEATURE_UNDEFINED | Descriptor cannot be computed under contract |
| ENCODING_INCOMPATIBLE | Encoder or metric mismatch |
| LINK_INVALID | Relationship assertion fails validation |
| MERGE_REJECTED | Candidate homogeneous composition fails |
| EVIDENCE_STALE | A dependency has been revised |
| CONTROL_CONFLICT | Effective settings are inconsistent |

Internal RDI may localize a residual to an object, link, extraction method, control setting or missing capability. A residual is a diagnostic observation, not automatically a proven root cause. Repeated residuals MAY trigger a new method learning problem under SPEC-012. The system MUST deduplicate such triggers and preserve the evidence behind them.

## 13. Online updates and preservation

New observations may extend a sentence, insert a late segment, revise an existing support or invalidate a derived feature. The system MUST identify affected object revisions and dependent links, encodings, composites and family qualifications. Unaffected objects SHOULD remain reusable. An append may affect more than the last edge if the framing method depends on the full curve; dependency analysis rather than positional proximity determines the update scope.

A proposed CDE delta MUST distinguish new evidence ingestion from intelligence qualification. Evidence may remain valid even if a proposed structural update fails. Old revisions MUST remain traceable according to retention policy. Rollback restores an earlier logical interpretation, not the external market state. Concurrent publication SHOULD use revision checks or equivalent transactional protection.

## 14. Proposed API contracts

| Operation | Input | Output |
|---|---|---|
| extract_elementary | Snapshot, transform, support, control, method | CCC candidates and residuals |
| validate_ccc | Exact object revision | Schema and semantic validation result |
| build_sentence | Ordered object references, relation method | Sentence candidate and link residuals |
| encode | Object or sentence, encoder contract | Versioned encoding |
| qualify | Claim, evidence, qualification contract | Scoped qualification record |
| refine | Object revision, refinement proposal | Candidate children and dependency delta |
| localize_affected | Observation or control delta | Affected dependency closure |
| render_sentence | Sentence revision, rendering method | Human-readable or LLM-facing view |

Operations MUST return explicit failure or partial-result states. Idempotent requests SHOULD use a stable request key derived from input revisions and method versions. Numerical execution and external LLM calls SHOULD record sufficient configuration for audit; identical LLM output is not guaranteed.

## 15. Reference extraction procedure

```text
extract_sentence(snapshot, transform, control, method):
    validate_snapshot_and_transform(snapshot, transform)
    resolve_effective_control(control)
    assert_knowledge_cutoff(snapshot, transform)
    supports = method.partition(transform, control)
    nodes = []
    residuals = []
    for support in supports:
        result = method.extract(support, transform, control)
        validate_typed_features(result)
        residuals.extend(result.residuals)
        if result.has_valid_object:
            nodes.append(result.object)
        else:
            record_explicit_gap(support)
    links = build_typed_links(nodes, supports, control)
    sentence = construct_candidate(nodes, links, residuals)
    validate_sentence(sentence)
    persist_candidate_with_exact_dependencies(sentence)
    return sentence
```

This procedure does not silently bridge failed supports. Link construction MUST consult the original support partition and represent gaps explicitly. Candidate persistence does not imply successful qualification. The procedure is illustrative pseudocode, not executable production software.

## 16. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Two valid distinct X endpoints | Correct displacement and slope |
| T02 | Equal X endpoints | Undefined slope and X_DEGENERATE |
| T03 | Two-point curvature request | Explicit insufficient support |
| T04 | Missing observation interval | No unauthorized interpolation or adjacency |
| T05 | Shared endpoint composition | No duplicate edge contribution |
| T06 | A and B normalized shape | Equal declared shape descriptors |
| T07 | C coarse UP sequence | Fine transition residual remains visible |
| T08 | Incompatible encoder versions | Comparison rejected or explicitly aligned |
| T09 | Dangling sentence reference | Validation failure |
| T10 | Future observation in causal snapshot | Knowledge-cutoff violation |
| T11 | Revised source observation | Dependent revisions identified |
| T12 | Rejected merge | Original children remain accessible |
| T13 | LLM proposes unsupported turning point | Proposal rejected or deferred |
| T14 | Same evidence, different perspective | Separate scoped objects retained |

Tests SHOULD use synthetic fixtures first, followed by chronological market-data fixtures. Tolerances MUST be specified before evaluation. Passing these tests establishes limited contract conformance, not superiority to conventional time-series methods.

## 17. Implementation and research boundaries

The MVP may use relational tables for observations, object revisions, features, sentence nodes, links, encodings, qualification records and dependencies. JSON columns may carry extensible descriptors. Referential integrity and revision-aware keys are more important than a particular database choice. Vector indexes are optional retrieval accelerators, not authoritative evidence stores.

Open questions include adaptive elementary granularity, noise-aware segmentation, uncertainty propagation, cross-perspective alignment, learned link intelligence, compact sufficient statistics and LLM-assisted descriptor discovery. These are research opportunities rather than required capabilities of the initial implementation. Compare against ordinary piecewise linear segmentation, feature sequences and conventional hierarchical time-series organization before attributing gains to the CCC representation.

No machine-readable validation schema, runtime implementation or empirical conformance result is supplied by this document. The synthetic thresholds are illustrative and must not be adopted as market defaults without validation.

## 18. Related documents and relay

- [CCC-Encoded Curve Segments and Structural Sentences](../papers/MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
- [Elementary CCC and Bottom-Up Curve Composition](../papers/MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [Observation Data Model](SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [X-Y Framing](SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [Merge and Composition Primitives](SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [Multi-Granularity Tree and Block Index](SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [Control CCC](SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [Internal RDI](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [Method Learning Trigger Graph](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Elementary CCC Composition Lab](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md)
- [Homogeneous and Heterogeneous Composition Lab](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence)
- [Comparative Intelligence of CCC Encoding and Word Encoding](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding)

> Define elementary intelligence relative to its purpose, preserve the evidence behind every structural assertion, and let qualified nodes and links compose into growing intelligence without erasing their distinctions.
