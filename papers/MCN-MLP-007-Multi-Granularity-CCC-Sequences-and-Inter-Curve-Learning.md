# MCN-MLP-007 — Multi-Granularity CCC Sequences and Inter-Curve Learning

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | Research paper | December 2026  
Status: Candidate computational design; experimental validation pending.

![Multi-granularity intra-curve and inter-curve learning](../figures/Fig-007-Multi-Granularity-Intra-Curve-and-Inter-Curve-Learning.png)

## Abstract

Bottom-up composition constructs a hierarchy of meaningful CCC objects within an individual curve, but does not by itself establish commonality among different curves. This paper connects intra-curve multi-granularity composition with inter-curve structural alignment and joint learning of CCC Curves and Generation Methods. Curves are represented by ordered, evidence-bearing CCC sequences at multiple granularities, including heterogeneous compositions and alternative perspectives. A Variable-size Block Index supports candidate retrieval across unequal segment counts and durations. Coarse structural localization is followed by constrained fine alignment, Two-Ways CCC qualification, and selective residual-driven refinement. The proposed approach preserves unmatched events, alignment ambiguity, original observations, and method applicability boundaries rather than forcing every curve into a common shape. It integrates differential family organization, Control CCC, online prefix matching, Internal RDI, and localized method evolution. A worked synthetic example and a staged validation program provide an engineering bridge between elementary structural computing and growing normalization method intelligence. No empirical advantage or market forecasting capability is claimed.

**Keywords:** multi-granularity CCC, structural sequence, inter-curve learning, variable-size block, alignment, CCC Curve, normalization method, Two-Ways CCC, residual-driven learning.

## 1. Research motivation and scope

The preceding papers establish a bottom-up construction process in which elementary curve objects are merged or composed into larger structural objects. A curve may consequently be represented as a sequence of elementary intervals, a sequence of homogeneous segments, or a higher-level sequence of composite events.

The original MCN-MLP problem, however, is not merely to describe individual curves. Problem 1A asks whether a provisional group of curves shares a qualified CCC Curve and whether a reusable Generation Method can be learned from that group. Problem 1B extends this operation to a population of curves and evolving method families.

Two distinct computational dimensions must therefore be connected:

| Dimension | Input | Primary operation | Output |
|---|---|---|---|
| Intra-curve | Observations of one curve | Bottom-up merge and composition | Multi-granularity CCC representation |
| Inter-curve | Representations of multiple curves | Retrieval, alignment, qualification and commonality learning | CCC Curve, Generation Method and residuals |

The first dimension reduces representational complexity while preserving evidence. The second investigates which structures can legitimately be shared across observations. Neither implies the other: a well-composed individual curve may have no qualified counterpart in a seed family.

The central research question is how to exploit already constructed intelligence rather than repeatedly aligning all raw samples or rebuilding all structural trees.

## 2. Multi-granularity sequence representation

Let curve $i$ have ordered observations $X_i=(p_{i,0},\ldots,p_{i,n_i})$ and a declared framing method $F_i$. Its composition structure is denoted $T_i$. A selected frontier of that structure defines a sequence

$$S_i^{(g,P)}=(C_{i,1},\ldots,C_{i,m}),$$

where $g$ denotes a granularity policy and $P$ a perspective. Each object has a support interval, typed attributes, constituent links, evidence references and a version. A frontier used as a partition must cover the relevant interval without double-counting elementary intervals; shared endpoints are permitted. Alternative overlapping pattern hypotheses may be retained separately as candidate views, not counted as independent observations.

Granularity need not be uniform across the curve. A stable trend may be represented by one coarse object while a structurally significant turning region remains fine-grained. The resulting mixed-granularity frontier is a valid computational representation provided its coverage and ordering constraints are explicit.

| Granularity | Example expression | Typical computation |
|---|---|---|
| Elementary | Local interval, slope, direction | Numerical summaries |
| Segment | Rise, fall, stable range | Homogeneous merge |
| Event | Turning point, breakout, pause | Typed event qualification |
| Composite | Advance–correction–recovery | Heterogeneous composition |
| Family | Qualified common pattern across curves | Inter-curve learning |

Family membership is not simply another level of an individual composition tree. It belongs to a different organizational dimension and should be linked explicitly to the supporting curve objects.

## 3. Variable-size blocks and structural indexing

Different curves may express a similar event with different numbers of samples or constituent CCCs. One coarse rise in curve A may correspond to two rising segments separated by a short pause in curve B. Fixed-length subsequence matching may therefore be unnecessarily restrictive.

A block is an ordered contiguous subsequence of a selected frontier, together with its union support and constituent references. A Variable-size Block Index (VBI) stores or retrieves candidate blocks using attributes such as type sequence, endpoint displacement, duration, event signature, metric summaries, frame and perspective.

The index should support both a pre-existing composite node and a bounded on-demand block assembled from adjacent nodes. It must not assume that any retrieved block is a qualified composite. Retrieval is a proposal operation; composition and alignment qualification remain separate.

Candidate generation may be restricted by maximum block length, support duration, protected event boundaries, compatible types and search budget. This avoids enumerating every possible subsequence. The index can use ordinary range summaries, inverted event indexes or approximate vector retrieval; the specific implementation is a learnable engineering choice.

Index entries must be versioned against the underlying composition tree and framing method. A local structural delta invalidates affected entries, not necessarily the entire index. Retrieval recall should be measured separately from alignment accuracy, since an omitted candidate cannot be recovered by a perfect downstream scorer.

## 4. Coarse-to-fine inter-curve localization

The proposed default is a two-phase process rather than unrestricted recursive comparison.

**Phase I — coarse localization.** Retrieve plausible families or blocks using coarse CCC sequences, event signatures and compatible framing perspectives. Identify approximate correspondences, protected anchors and ambiguous regions. Maintain several candidates where the evidence does not support a unique choice.

**Phase II — fine qualification.** Descend only into regions where coarse summaries are insufficient, alignment is ambiguous, or a residual threatens a required distinction. Compare smaller blocks and original numerical evidence as necessary. If the evidence remains inadequate, return an unresolved candidate rather than inventing a correspondence.

This is complementary to bottom-up construction. The existing hierarchy supplies accumulated intelligence; top-down localization decides where further computation is warranted. Selective refinement can also revise an earlier segmentation or composition decision through a reversible delta.

A coarse rejection is safe only when supported by a valid exclusion criterion. Approximate retrieval scores should not be treated as hard exclusion proofs. A fallback search or abstention policy is required for high-value unresolved cases.

## 5. Constrained block alignment

Let $A=(A_1,\ldots,A_m)$ and $B=(B_1,\ldots,B_n)$ be two selected frontiers. An alignment is an ordered collection of correspondences between contiguous blocks, including explicit unmatched blocks. A correspondence may be one-to-one, one-to-many, many-to-one or bounded many-to-many.

For a fixed framing and perspective, a candidate objective is

$$J(\pi)=\sum_{(U,V)\in\pi}d_P(U,V)+\lambda_w W(\pi)+\lambda_g G(\pi)+\lambda_l L(\pi),$$

where $d_P$ is a structural and numerical discrepancy, $W$ penalizes excessive deformation, $G$ penalizes unmatched support, and $L$ measures loss of required distinctions. The coefficients and feature scales belong to the Control Plane. They are not universal market constants.

Hard constraints may prohibit reversal of event order, crossing correspondences, removal of protected events, incompatible frames or use of future information in online mode. A low objective value cannot override these constraints.

A bounded dynamic programming baseline uses states $(a,b)$ representing consumed prefixes. From each state it considers admissible block pairs of lengths $u,v$ up to $K$, plus explicit gap transitions. For fixed additive costs and local constraints, the recurrence minimizes cumulative cost over predecessor states. With constant-time block costs, its time is $O(mnK^2)$ and its score storage is $O(mn)$; traceback, block construction and nonlocal constraints may add costs. Coarse bands or anchors may reduce explored states but can exclude valid alignments. This is a baseline, not a complexity claim for the complete system.

If higher-level grammar or global compatibility cannot be represented by the state, additional state, search or post-qualification is necessary. Greedy alignment is another baseline, not an assumed optimal method.

## 6. Two-Ways CCC qualification

A candidate alignment must support both the proposed commonality and the preservation of relevant differences.

The positive direction asks whether corresponding blocks share compatible types, ordering, numerical characteristics and structural roles under the selected perspective. The negative direction asks which distinctions contradict the proposed commonality or are lost by the transformation. Examples include an additional reversal, different event order, excessive time deformation, an unmatched protected event or a contextual condition that changes applicability.

Qualification returns an accepted correspondence, a rejected correspondence or an unresolved correspondence, together with evidence and residuals. An unmatched block is not automatically noise. It may be incidental under one perspective and decisive under another.

The system should preserve the distinction between missing evidence and evidence of absence. For example, sparse sampling may prevent confirmation of a short reversal. It does not prove that the reversal did not occur.

## 7. Worked synthetic example

Consider three curves with equally spaced original observations. Values are artificial and have no predictive interpretation.

| Curve | Observations | Provisional role |
|---|---|---|
| A | 100, 102, 104, 102, 105, 108 | Seed |
| B | 50, 51, 52, 52, 51, 52.5, 54 | Seed |
| C | 100, 104, 101, 105, 102, 108 | Counterexample candidate |

For illustration use $y'=y/y_0-1$ and retain original sample times. A and B have relative values respectively:

- A: 0, .02, .04, .02, .05, .08.
- B: 0, .02, .04, .04, .02, .05, .08.
- C: 0, .04, .01, .05, .02, .08.

With exact sign-based elementary typing and homogeneous merging, the coarse frontiers are:

| Curve | Frontier |
|---|---|
| A | RISE[0:2], FALL[2:3], RISE[3:5] |
| B | RISE[0:2], FLAT[2:3], FALL[3:4], RISE[4:6] |
| C | RISE[0:1], FALL[1:2], RISE[2:3], FALL[3:4], RISE[4:5] |

Indices denote inclusive endpoints of support intervals; adjacent intervals share endpoints without sharing elementary edges.

Under a shape perspective that permits a short unprotected pause, a candidate alignment matches A's first rise to B's rise-plus-flat block, A's fall to B's fall, and their final rises to each other. The pause is retained as a residual annotation and in the original evidence. Under a duration-sensitive or pause-sensitive perspective this same correspondence may fail qualification.

A candidate CCC Curve uses relative event levels $(0,.04,.02,.08)$ with ordered roles ADVANCE, CORRECTION, RECOVERY. This is a structural skeleton, not a pointwise mean or a unique continuous curve. A and B share these anchor levels exactly in this constructed example; their durations differ. The method records relative framing, sign-based segmentation, a bounded pause rule, event order and the original support mapping.

C reaches the same final relative level but has an additional reversal. An unconstrained warp or endpoint-only comparison could conceal this distinction. If reversals are protected, C cannot join this family through the same method without an unresolved residual or a new qualified perspective. It is a counterexample to endpoint-only equivalence, not proof that C is economically different.

This example demonstrates the intended computation by construction. It does not establish robustness to noise, generalization, or superiority over conventional alignment.

## 8. Joint learning of CCC Curves and Generation Methods

For a provisional group $G$, the target is a tuple $(C^*,M^*,Q^*,R^*)$: common representation, generation method, qualification evidence and residuals. A method includes framing, elementary representation, composition, block retrieval, alignment, aggregation and qualification contracts.

A practical initial learner alternates between proposing correspondences under a fixed method, updating a common structural skeleton from accepted correspondences, testing bounded method deltas, and requalifying family membership. Robust anchor statistics, observed representative curves or trajectory-channel cross-sections may be used where appropriate. Multimodal alternatives should remain separate rather than be averaged into an unsupported structure.

The common representation and method are coupled: changing the framing or composition policy changes the available correspondences; changing the common skeleton changes which method appears appropriate. Alternation is a candidate search organization, not a guarantee of convergence. Versioned states, stopping budgets, held-out qualification and rollback prevent uncontrolled cycling.

A group may yield multiple valid representations under different perspectives. A Generation Method must declare its applicability rather than claiming universal normalization.

## 9. Differential organization and method dispatch

Three linked structures have distinct roles:

| Structure | Responsibility |
|---|---|
| Intra-Curve Composition Tree | Constituent hierarchy and evidence drill-down |
| CCC Curve Differential Tree | Qualified commonality and distinctions among curve families |
| Normalization Method Dispatch Tree | Applicable methods, constraints, qualification and alternatives |

A method can serve several families, and a family can admit several methods. The relationship is many-to-many; the dispatch tree is a perspective-specific retrieval organization, not a requirement that the underlying method knowledge be a strict tree.

New curves may be localized against existing families before learning a new method. Residuals may lead to membership rejection, a family split, a method revision, a new method branch or a new perspective. Family changes should not silently invalidate previously qualified methods.

## 10. Candidate interface and algorithm

```yaml
InterCurveLearningRecord:
  version: 0.1.0
  perspective: shape_with_protected_reversals
  seed_group: [A, B]
  input_tree_versions: [A-v1, B-v1]
  framing_method: relative_initial_value
  block_policy:
    max_constituents: 2
    preserve_order: true
    protected_events: [REVERSAL]
  correspondence:
    left: [A-rise-1]
    right: [B-rise-1, B-flat-1]
    status: Candidate
    evidence_refs: [A-raw, B-raw]
    residuals: [pause_duration_difference]
  output:
    ccc_curve_ref: candidate-skeleton-1
    generation_method_ref: candidate-method-1
    qualification_status: Pending
```

```text
learn_group(seed_group, control, budget):
    frontiers = construct_or_reuse_trees(seed_group, control)
    candidates = retrieve_coarse_correspondences(frontiers, control)
    for candidate in candidates within budget:
        alignment = constrained_block_alignment(candidate)
        alignment = refine_unresolved_regions(alignment, frontiers, budget)
        record positive evidence, negative evidence and unmatched support
    skeleton = propose_common_representation(accepted_correspondences)
    method = propose_generation_method(skeleton, control)
    result = qualify_on_independent_cases(skeleton, method)
    if result passes declared gates:
        register versioned family and method links
    else:
        retain candidate and diagnostic residuals
    return result
```

These interfaces are illustrative. In particular, candidate correspondence acceptance and independent family qualification are separate gates. A small seed group can support proposal generation but cannot supply strong independent generalization evidence by itself.

## 11. Control Plane and computational division of labor

Control CCC should organize compatible choices for framing, granularity, block size, metric weights, anchor constraints, refinement budget and qualification. Changing one choice may invalidate another: time scaling changes slope units, for example, and may require a corresponding change in merge thresholds.

Numerical methods execute measurable transformations and costs. SI organizes evidence, structural relationships, candidate localization and method lifecycle. LLMs may propose semantic correspondences, grammar rules or alternative methods, but their suggestions require independent numerical and structural qualification. Local DFT or other spectral methods may provide auxiliary evidence for oscillatory structures; they do not replace event ordering or phase-sensitive comparison.

A fixed Meta-Control policy should initially govern budget, protected distinctions, evaluation and rollback. A learned control profile must not weaken its own qualification gates merely to obtain acceptance.

## 12. Online prefix alignment and in-situ growth

Offline learning may use complete observed curves. Online inference must operate only on the prefix available at decision time. Future extrema, completed-event labels and full-curve scaling statistics are not admissible unless already known independently.

For a new observation, extend the local elementary representation, compose affected tail objects, localize the updated prefix against existing family and method structures, and propagate accepted deltas through affected summaries and indexes. Multiple candidate families may remain active. An unfinished recovery is not a confirmed recovery.

Prefix matching requires a distinct treatment of unobserved future support versus observed unmatched events. An online candidate should not be penalized for a suffix that has not yet occurred in the same way as for a contradictory observed event.

Online evaluation must use chronological replay, point-in-time features and versioned methods. Offline family reconstruction quality alone is not evidence of online usefulness or trading profitability.

## 13. Internal RDI and localized evolution

When inter-curve qualification fails, Internal RDI localizes the residual across object, knowledge, method and control structures. Potential causes include an inappropriate frame, an overly coarse frontier, an omitted block candidate, a faulty alignment cost, a missing grammar rule or a genuinely distinct family.

A diagnostic score identifies suspects, not causes. Controlled delta experiments should change one bounded component or a declared interacting set, replay the affected cases, and compare structural preservation, independent qualification, cost and regressions. CDE retains the base version and supports rollback or branching. If a residual is systemic, escalation to broader reorganization remains necessary.

## 14. Alignment-induced method learning proliferation

Inter-curve learning can expose learning problems that were not visible within individual curves. A repeated failure to match unequal segment counts may trigger block retrieval method learning; inconsistent anchor matches may trigger framing method learning; protected-event loss may trigger qualification method learning; recurring ambiguity may trigger diagnostic or perspective-selection method learning.

Each trigger should record its source residual, evidence, candidate learning objective, expected reuse, dependencies and budget. Duplicate problems should be consolidated. A newly qualified alignment or diagnostic method may subsequently improve other learning tasks, providing a candidate mechanism for learning capability reinforcement.

The appearance of additional problems is not sufficient evidence of effective proliferation. The system must measure qualified methods, reuse and subsequent learning performance under comparable resources.

## 15. MVP validation and hypotheses

Begin with synthetic families having known amplitude, duration, sampling and bounded deformation changes. Include protected-event counterexamples and ambiguous cases. Then evaluate real historical curves with independently defined tasks and chronological splits; overlapping windows must not leak across training and evaluation boundaries.

| Experiment | Comparison | Primary measurement |
|---|---|---|
| E1 | Fixed resampling versus multi-granularity frontiers | Structural recovery and information loss |
| E2 | Sample-level DTW versus constrained block alignment | Event preservation and alignment accuracy |
| E3 | Fixed-size versus variable-size retrieval | Candidate recall, cost and memory |
| E4 | Full refinement versus selective refinement | Quality–cost tradeoff |
| E5 | Fixed method versus joint family/method learning | Held-out family qualification and reuse |
| E6 | Full rebuild versus localized online update | Update cost and agreement with reference rebuild |
| E7 | Fixed diagnostic policy versus learned residual routing | Qualified repair rate and regression cost |

Use comparable resource budgets and report abstentions, false merges, false splits, alignment ambiguity, protected-event violations, latency and storage. Where ground truth is unavailable, use declared independent structural annotations and sensitivity analysis rather than treating the learner's own score as ground truth.

Candidate refinements of the program hypotheses:

- **H02e:** Multi-granularity CCC frontiers improve protected-event alignment under unequal sampling relative to fixed-resolution baselines.
- **H03f:** Selective refinement reduces computation at matched qualification quality relative to full refinement.
- **H05b:** Joint family and method learning improves held-out applicability relative to a fixed normalization method.
- **H10a:** Repeated alignment residuals can yield nonduplicate, computable method learning problems whose solutions are reusable.

Each hypothesis may fail. For example, index overhead may dominate on short curves, coarse retrieval may miss rare patterns, or joint learning may overfit seed groups. Negative results should be retained as applicability evidence.

## 16. Research boundaries and related work

Hierarchical time-series representation, piecewise approximation, dynamic time warping, multiple sequence alignment, motif discovery, hierarchical clustering and time-series indexing provide established comparison families. The proposed contribution is their candidate integration with CCC evidence-bearing composition, explicit method dispatch, residual localization and controlled method evolution, not a claim that hierarchical alignment or variable-length matching is new. A systematic literature comparison remains future work.

Market patterns may change with regime, liquidity and participant behavior. Structural similarity does not establish causal equivalence, future continuation or economic value. Real-market evaluation must separately address nonstationarity, costs and point-in-time data availability.

## 17. Repository connections and conclusion

- [Seed Patterns and Joint Learning](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md)
- [X-Y Framing](MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md)
- [Structural Sentences](MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
- [Elementary CCC](MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [Homogeneous and Heterogeneous Composition](MCN-MLP-006-Homogeneous-Merge-and-Heterogeneous-Structural-Composition.md)
- [Offline Construction and Online Growth](MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md)
- [Method Dispatch](MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md)
- [Multi-Granularity Tree and Variable-Size Block Index](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [Inter-Curve Alignment Lab](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md)
- [General Trajectory Normalization](../extensions/EXT-001-From-Market-Curves-to-General-Trajectory-Normalization.md)

The architecture also provides a relay to Trajectory Channel Intelligence (TCI), where aligned structural regions may support cross-section and channel-family learning, and to RDI, where partial observations and unmatched structures guide further localization. These are proposed connections rather than validated integrations.

The transition from intra-curve composition to inter-curve learning is a transition from constructing individual structural intelligence to discovering qualified shared intelligence and the methods that produce it. Multi-granularity organization allows computation to begin with accumulated representations, while variable-size blocks and residual-driven refinement preserve the flexibility required for unequal observations.

> **Compose within curves, align across curves, preserve meaningful differences, and learn the methods that make commonality reusable.**

---

*MCN-MLP v0.1.0 — Specification-first research and open collective learning relay.*
