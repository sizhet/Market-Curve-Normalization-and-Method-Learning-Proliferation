# MCN-MLP-004 — CCC-Encoded Curve Segments and Structural Sentences

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Status:** Research proposal and candidate engineering design; empirical validation pending.

![CCC-Encoded Curve Segments and Structural Sentences](../figures/Fig-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.png)

## Abstract

Market curves can be represented as numerical trajectories, but numerical proximity alone does not necessarily reveal reusable structural commonality. Conversely, natural-language descriptions of curves may expose meaningful patterns while discarding numerical evidence required for computation. This paper proposes CCC-encoded curve segments and structural sentences as an intermediate representation connecting numerical trajectories, multi-granularity structural computation, and language-mediated method intelligence. Elementary CCC objects are constructed from observations and progressively composed into homogeneous segments and heterogeneous event structures. Each structural sentence preserves references to its underlying observations, framing transformations, composition methods, uncertainty, and unresolved residuals. Cross-curve alignment and joint learning of CCC curves and generation methods operate on these representations without treating linguistic similarity as proof of structural equivalence. The paper specifies candidate interfaces, illustrates a synthetic example, and proposes controlled experiments for evaluating information preservation, method reuse, and LLM-assisted discovery. The proposed benefits remain hypotheses rather than established market performance results.

**Keywords:** CCC Encoding, structural sentence, event sequence, curve segmentation, bottom-up composition, Language Scaling, method learning, differential trees, information preservation.

## 1. Research position

[MCN-MLP-002](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md) defines two coupled tasks: learning a common curve and its generation method within a seed group, and organizing large populations of curves into growing families and method dispatch structures. [MCN-MLP-003](MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md) establishes framing as a learnable, jointly qualified transformation of the X and Y coordinates.

The present paper addresses the representation between framing and method learning. A useful representation must support both numerical comparison and structural interpretation. It must also permit the system to discover where its current vocabulary, segmentation, or composition methods are insufficient.

The central proposition is not that market curves should be converted into prose. It is that a curve may be expressed as a sequence of computable CCC objects whose types, relations, and compositions can also be communicated through language.

## 2. Three complementary representations

| Representation | Primary function | Principal limitation |
|---|---|---|
| Numerical trajectory | Measurement, geometry, derivatives, reconstruction | Structural meaning may remain implicit |
| CCC-encoded structural sentence | Typed events, relations, evidence and reusable composition | Depends on segmentation, vocabulary and qualification |
| Natural-language rendering | Human communication, LLM association and method proposals | Ambiguity and unsupported interpretation |

These are complementary views, not interchangeable substitutes. The numerical trajectory remains the evidence substrate. The structural sentence is a computable organizational layer. Natural language provides a mediated interface for explanation, association, transfer, and proposal generation.

A structural sentence can be rendered in text, serialized in JSON or YAML, indexed in a database, or traversed as a graph. Its identity is not tied to any particular serialization.

## 3. Elementary curve CCC

Let a framed curve be an ordered sequence of observations $P_i=(x_i,y_i)$, with strictly increasing X coordinates within a valid observation run. An elementary interval may be represented by

$$E_i=\langle P_i,P_{i+1},\Delta x_i,\Delta y_i,s_i,A_i,Q_i\rangle,$$

where $s_i=\Delta y_i/\Delta x_i$, $A_i$ contains additional attributes, and $Q_i$ records evidence quality. Additional attributes may include local slope change, volume, volatility, missingness, or measurement uncertainty. A slope change requires neighboring intervals; it must not be attributed to an isolated interval without recording that dependency.

The smallest useful granularity need not be a single sampling interval. A short window may be more appropriate when noise dominates individual differences. The granularity policy is a Control Plane object, not an immutable definition of the market.

Duplicate timestamps, missing observations, and discontinuities require explicit handling. An interval crossing a missing-data gap must not silently become a verified continuous event. For online processing, all attributes must be computable from evidence available at the declared decision time.

## 4. From elementary objects to structural segments

A segment is an ordered composition of elementary or previously composed CCC objects. A candidate segment record is

$$S=\langle T,I,F,A,C,M,E,R,Q\rangle,$$

where $T$ is a type, $I$ an observation interval, $F$ the framing reference, $A$ numerical attributes, $C$ ordered children, $M$ the construction method, $E$ evidence references, $R$ residuals, and $Q$ qualification state.

Two composition operations must remain distinct:

- **Homogeneous merge:** combine neighboring objects with sufficiently consistent properties, such as two rising intervals.
- **Heterogeneous composition:** organize different child types into a meaningful higher-level structure, such as a rise followed by a pullback and recovery.

A homogeneous merge is not justified solely by adjacent similarity. A chain of locally similar slopes may have excessive global variation. Candidate merges should therefore test aggregate statistics, protected event boundaries, and the relevant negative evidence. Heterogeneous composition requires a relational rule and cannot be reduced to averaging child features.

Composition preserves ordered child references. A parent summary may be lossy, but the underlying evidence remains available for drill-down and reversible reorganization. Detailed algorithms are reserved for [MCN-MLP-005](MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md) and [MCN-MLP-006](MCN-MLP-006-Homogeneous-Merge-and-Heterogeneous-Structural-Composition.md).

## 5. Structural vocabulary and typed events

An initial vocabulary may include RISE, FALL, FLAT, TURN, GAP, PULLBACK, RECOVERY, RANGE, and BREAKOUT_CANDIDATE. These are candidate types rather than universal market laws. A TURN can be a boundary event rather than a segment; the schema must distinguish these roles. PULLBACK and RECOVERY are contextual types whose qualification depends on a reference structure. A breakout candidate requires an explicitly defined reference boundary and does not imply future continuation.

Each type should have a stable UTN-compatible identifier, a versioned definition, required attributes, applicability constraints, and evidence requirements. Unknown or ambiguous segments should remain UNKNOWN or retain multiple candidate types rather than being forced into the closest known category.

Vocabulary growth is itself a method learning problem. A recurring residual that cannot be expressed by existing types may trigger a new type proposal, a refinement of an existing type, or a perspective-specific branch. Such changes require evidence and compatibility checks.

### 5.1 Growing anchor word families and filler words

Peak (P), Valley (V) and Cliff (C) are first-class anchor-centered CCC families. Their internal children preserve the structural transition and its surrounding context. Inflection CCCs may provide finer-grained words. RISE, FALL and FLAT remain useful elementary or connecting structures; they do not replace the complete anchor-centered word.

P, V and C are growing families with qualified differential subtypes, for example P2, V2, V7 and C3. These labels are illustrative identifiers, not a prescribed taxonomy. A word may participate in a higher-level sentence while its family has its own differential organization. A word occurrence, its type, its revision and its family membership are distinct. New subtypes require evidence and qualification; a residual may instead require revision, ambiguity or abstention.

A sentence may be rendered as `P – F – V – F – C`, or at a finer type resolution as `P2 – F – V7 – F – C3`. F denotes a compressed non-anchor filler occurrence, not an assertion that the interval is empty or irrelevant. Its support and evidence remain accessible. The representation may be expanded when a task or residual requires further detail.

## 6. Structural sentences and relations

A structural sentence is an ordered collection of CCC objects and typed relations under a declared perspective and granularity:

$$\mathcal{S}^{(g,p)}=\langle (S_1,\ldots,S_k),\mathcal{L},F,p,g,E,R\rangle.$$

Relations may include PRECEDES, ADJACENT_TO, CONTAINS, RETRACES, RECOVERS, EXCEEDS_REFERENCE, and ALIGNED_WITH. Their semantics must be defined independently of their textual labels. For example, RECOVERS requires a reference level and tolerance; PRECEDES only establishes ordering. Cross-curve alignment links are distinct from within-curve temporal relations.

A sentence may be rendered as `RISE → PULLBACK → RECOVERY`, but that rendering is only a view. Durations, amplitudes, evidence, confidence, framing, and relation parameters remain in the structured record. A sentence may contain nested sentences and alternative interpretations. A graph is therefore a more general storage model than a flat token string, while ordered sequences remain useful for efficient matching.

### 6.1 Data-backed words and bidirectional traceability

Every CCC-Encoding Word is a data-backed structural object, not merely a text label. Its compact surface representation refers to a versioned identity, numerical attributes, internal CCCs and relations, observation support, generation method, control and qualification evidence. A type symbol is a search view; it is not the full occurrence record.

At the surface level, searching CCC words and sentences can resemble ordinary language word and sentence search. During detailed computation, Similarity, Distance, Scoring and Decision Plugins selectively invoke the underlying data and structures required by their declared perspectives. Different plugins may use different attributes, metrics and evidence. A generic similarity score need not be a mathematical distance. Coarse search need not expand every word or impose one universal metric at encoding time.

The representation supports upstream localization to constituent CCCs, original observations, generation methods and qualification evidence, and downstream tracking to containing sentences, family associations, plugin invocations, scores, decisions and dependent methods. These paths require explicit versioned references and recorded dependencies. They do not imply lossless inversion from a compressed symbol. Conventional language systems can also attach external data; the distinguishing design choice here is to make data support and traceability native contracts of the CCC word.

## 7. Worked synthetic example

Consider observations with X coordinates 0 through 8 and Y values:

| X | Y |
|---:|---:|
| 0 | 100 |
| 1 | 102 |
| 2 | 104 |
| 3 | 103 |
| 4 | 102 |
| 5 | 102 |
| 6 | 104 |
| 7 | 106 |
| 8 | 108 |

For illustration, use $x'=x/8$ and $y'=(y-100)/100$. This X transformation uses the known final endpoint and is an offline framing choice. It cannot be used unchanged for an unfinished online curve.

The elementary raw slopes are +2, +2, -1, -1, 0, +2, +2, +2. A simple deterministic policy merges consecutive equal slopes, producing four segments:

| Segment | Raw interval | Type | Raw amplitude | Framed amplitude |
|---|---|---|---:|---:|
| S1 | [0,2] | RISE | +4 | +0.04 |
| S2 | [2,4] | FALL | -2 | -0.02 |
| S3 | [4,5] | FLAT | 0 | 0 |
| S4 | [5,8] | RISE | +6 | +0.06 |

The first rise establishes a reference peak of 104. The fall retraces 50% of the first rise. The final rise reaches the reference peak at X=6 and exceeds it afterward. A higher-level candidate interpretation is ADVANCE → CORRECTION → RECOVERY_AND_EXTENSION, with CORRECTION composed from S2 and S3. The final segment can retain a recovery boundary at X=6 even though its slope remains unchanged.

This illustrates why homogeneous merging alone is insufficient: a meaningful event boundary can exist inside a numerically homogeneous segment. A higher-level residual may request a local split or an embedded event marker without rebuilding the entire curve.

```yaml
structural_sentence:
  id: SYN-SENT-001
  perspective: shape_and_event
  granularity: segment
  framing_ref: SYN-FRAME-001
  evidence_ref: SYN-CURVE-001
  segments:
    - {id: S1, type: RISE, interval: [0, 2], delta_y: 4}
    - {id: S2, type: FALL, interval: [2, 4], delta_y: -2}
    - {id: S3, type: FLAT, interval: [4, 5], delta_y: 0}
    - {id: S4, type: RISE, interval: [5, 8], delta_y: 6}
  relations:
    - {type: RETRACES, source: S2, target: S1, fraction: 0.5}
  embedded_events:
    - {type: REFERENCE_RECOVERY, x: 6, y: 104, reference: S1}
  candidate_composition: [ADVANCE, CORRECTION, RECOVERY_AND_EXTENSION]
  qualification: synthetic_example_only
```

The record is illustrative; production records must include versioned methods, coordinate units, child references, and complete provenance. No trading outcome is implied.

## 8. CCC Encoding and metric comparison

A CCC object can carry numerical features, categorical attributes, relational descriptors, and optionally a learned embedding. An embedding is a perspective-dependent index or comparison aid, not the complete object. A candidate metric may combine normalized feature distances, type compatibility, and relational mismatch:

$$d_p(A,B)=w_n d_n(A,B)+w_t d_t(A,B)+w_r d_r(A,B).$$

Weights, scaling, missing-value policies, and admissible comparisons belong to a versioned Control CCC. Hard incompatibilities may reject a comparison before scoring. This expression is a candidate dissimilarity; metric axioms are not guaranteed unless separately established.

The Euclidean representation may fold structurally distinct events into nearby points. Two-Ways CCC qualification should therefore inspect both supporting commonality and disqualifying distinctions, with drill-down to original evidence. An embedding neighbor is a candidate, not a validated equivalent.

## 9. Multi-granularity and cross-curve learning

Intra-curve composition builds a hierarchy within one trajectory. Inter-curve learning compares and aligns structures across trajectories. These are separate tasks.

A short pullback in one curve may correspond to several lower-level segments in another. Variable-size block matching can propose one-to-many or many-to-many correspondences, subject to ordering, coverage, distortion, and protected-event constraints. A cross-curve alignment record should preserve unmatched blocks rather than silently deleting them.

The common structural sentence may contain shared event types and relations, ranges of attributes, alternative realizations, and explicit residual branches. It is not necessarily a single averaged sentence. Its generation method must specify how evidence is selected, aligned, aggregated, and qualified. A CCC Curve and its Generation Method remain joint learning outputs.

## 10. Language-mediated and numerical intelligence

The structural sentence provides a common interface between deterministic algorithms and LLM-assisted research. Numerical algorithms calculate derivatives, distances, alignments, reconstruction errors, and evidence statistics. SI organizes candidate structures, applicability conditions, differential families, and method dispatch. An LLM may propose alternative segmentation rules, contextual event types, relational grammars, or cross-domain analogies.

LLM outputs must be parsed into candidate objects and checked against numerical evidence and schema constraints. Fluent descriptions are not qualification evidence. A model may suggest a recovery event, but the referenced level, crossing condition, and available observations must be verified by computation.

Frequency-domain methods, including the discrete Fourier transform (DFT), can provide supplementary periodicity descriptors. Global spectra alone do not establish event order or local structural equivalence. Local spectral methods or wavelets may be more appropriate for nonstationary behavior, subject to validation. DFT here means discrete Fourier transform, not differential tree.

This division of labor connects LMSI's language-mediated intelligence with CCC Encoding without assuming that language tokens and CCC objects are identical.

## 11. Online growth and revision

Offline processing may construct elementary objects and compose them bottom-up using the complete observation set. Online processing receives a prefix and must distinguish provisional from confirmed structures.

A new observation can extend the current tail, trigger a local composition, or invalidate a provisional event. Existing knowledge and method trees support top-down localization of candidate families and methods. Accepted local changes propagate upward as deltas. Historical decision records must remain immutable with respect to later evidence, even when the current interpretation is revised.

A suitable lifecycle is Candidate → Provisional → Qualified, with explicit Rejected and Superseded states. Qualification is scoped to a method, perspective, evidence window, and task. It is not a permanent guarantee of correctness.

## 12. Control Plane and Internal RDI

Representation settings include elementary window size, derivative estimation, noise thresholds, merge tolerances, protected events, vocabulary version, embedding configuration, alignment constraints, and LLM calling policy. These settings interact: a change in X framing can alter slope magnitudes and invalidate a previously qualified merge tolerance.

Control CCC objects should organize compatible settings with inheritance, applicability, and evidence. Internal RDI can use representation residuals to localize candidate faults. A missing turning event might originate in sampling, framing, segmentation, merge policy, or vocabulary. Localization ranks hypotheses; it does not prove causality.

Controlled local experiments can compare candidate deltas under fixed evaluation conditions. CDE preserves reversible changes and supports branching when a new method is useful only in a restricted context. Regression checks must protect previously qualified structures.

## 13. Representation-induced method learning proliferation

A structural sentence can expose learning problems that were difficult to identify in the raw numerical curve. Repeated UNKNOWN segments may trigger vocabulary learning. Inconsistent boundaries may trigger segmentation method learning. Failed cross-curve correspondences may trigger alignment or granularity selection learning. Unreliable event labels may trigger qualification method learning.

These triggers are candidate learning opportunities, not automatically useful new methods. A trigger record should identify its source evidence, residual, proposed learning target, novelty, resource budget, and qualification status. Successful methods may reinforce later representation and diagnostic tasks. This is a concrete candidate mechanism for the broader proliferation hypothesis in [MCN-MLP-015](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md).

## 14. MVP experiments and falsifiable hypotheses

Use synthetic trajectories with known transformations, protected events, noise, and deliberately incompatible structures before testing real historical market data. Split real data chronologically and avoid fitting vocabulary, thresholds, or embeddings on held-out observations. Report costs, uncertainty, and failure cases.

| Experiment | Comparison | Measures |
|---|---|---|
| E1 | Raw resampled curves vs typed segments | Alignment accuracy, event retention |
| E2 | Flat sequence vs multi-granularity sentence | Correspondence accuracy, search cost |
| E3 | Numerical features vs features plus relations | False equivalence rate, retrieval quality |
| E4 | Deterministic proposals vs LLM-assisted proposals | Qualified method yield per budget |
| E5 | Fixed segmentation vs residual-triggered revision | Reconstruction error, protected events, update cost |
| E6 | Offline vs causal online processing | Prefix consistency, latency, revision rate |

Candidate hypotheses refining H02 are:

- H02a: Typed structural sentences improve alignment of curves with known shared event structure relative to a specified numerical baseline.
- H02b: Explicit relations reduce false equivalence between curves with similar aggregate features but different event order.
- H02c: Multi-granularity representations improve alignment under variable event duration at acceptable computational cost.
- H02d: LLM-assisted proposals increase the yield of independently qualified representation methods under matched resource budgets.

Predefine success thresholds and evaluation datasets. A negative result is useful evidence: it may identify an unsuitable vocabulary, an overly costly representation, or a domain where simpler numerical methods suffice. Market pattern similarity must not be treated as evidence of predictive profitability.

## 15. Engineering boundaries and relay

The first implementation should use a small deterministic vocabulary, explicit numerical attributes, reversible composition, and evidence references. Add learned embeddings, richer grammar, and LLM-assisted proposals only when residuals justify their cost. The full architecture is not a prerequisite for the first laboratory.

Related repository assets:

- [SPEC-003 — Elementary CCC and Structural Sentence Schema](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-004 — Bottom-Up Merge and Composition Primitives](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [EX-003 — Elementary CCC Bottom-Up Composition Lab](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md)
- [EX-005 — Multi-Granularity Inter-Curve Alignment Lab](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md)
- [MCN-MLP-007 — Multi-Granularity CCC Sequences and Inter-Curve Learning](MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md)

Cross-program relay targets include Language-Mediated Structural Intelligence, Comparative Intelligence of CCC Encoding and Word Encoding, Metric Space CCC Words Encoding and Applications, Trajectory Channel Intelligence, and Dynamic Growing Method Learning and Iterative Localization. These are conceptual dependencies, not claims of demonstrated interoperability. A systematic related-work comparison with time-series segmentation, symbolic aggregate approximation, shapelets, sequence alignment, and hierarchical representations remains necessary.

## 16. Conclusion

CCC-encoded structural sentences offer a candidate bridge between numerical curve evidence and reusable structural method intelligence. Their value depends on explicit semantics, multi-granularity organization, preserved provenance, qualification, and the ability to revise representations locally. Language-mediated intelligence can expand the space of candidate methods, while numerical and structural verification determine which candidates deserve persistent reuse.

The proposed representation is not the final normalization solution. It is an engineering substrate on which normalization, control, diagnosis, and further method learning can operate together.

> **Encode the structure, preserve the evidence, and let the sentence become a computable carrier of growing method intelligence.**
