# MCN-MLP-005 — Elementary CCC and Bottom-Up Curve Composition

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | Research paper | December 2026  
Status: Proposed computational architecture; experimental validation pending.

![Elementary CCC and Bottom-Up Composition](../figures/Fig-005-Elementary-CCC-and-Bottom-Up-Composition.png)

## Abstract

Recursive top-down pattern analysis can require repeated decisions about where to partition a curve, which granularity to inspect, and which representation to employ. This paper proposes an alternative default organization for market curve normalization: begin with elementary, evidence-bearing CCC objects and progressively compose them into larger structural objects. Inspired by finite-element assembly and bottom-up differential-tree construction, the approach separates elementary numerical computation from structural assembly, qualification, and method learning. Homogeneous merge and heterogeneous composition are distinguished; both preserve evidence and produce objects that can participate in subsequent composition. A reversible multi-granularity hierarchy supports selective top-down correction, while online observations require incremental localization and in-situ growth rather than repeated offline reconstruction. The proposed architecture provides an intra-curve foundation for subsequent inter-curve CCC learning, not a substitute for it. Candidate algorithms, a worked synthetic example, complexity boundaries, control contracts, and falsifiable hypotheses establish an MVP research pathway.

**Keywords:** Elementary CCC, bottom-up composition, differential tree, structural sentence, multi-granularity, method learning, market curves, residual localization.

## 1. Research motivation

The original MCN-MLP problem is to learn both a common CCC Curve and the method that generates it from a group of market curves, then organize the resulting curve and method families for large-scale dispatch. The preceding papers establish seed-group learning, X-Y framing, and structural sentence representation.

A natural implementation is recursive pattern zoom-in: identify a coarse pattern, locate inadequately represented regions, subdivide them, and repeat. This is valuable when a known coarse structure guides inspection. However, as a default construction strategy it may repeatedly evaluate partition boundaries, granularity choices, and overlapping subproblems before adequate elementary evidence is available.

The alternative is to compute small local objects first and assemble larger objects only when a candidate relationship is supported. The goal is not to eliminate top-down intelligence but to assign it a more selective role.

The central design principle is:

> Compute elementary evidence locally, compose qualified structures progressively, and revisit only those regions whose residuals justify further computation.

This is a proposed organization, not a claim that every bottom-up algorithm is faster or more accurate than every top-down alternative.

## 2. Inspiration from finite-element assembly and differential trees

Finite-element methods demonstrate how a complex global problem can be expressed through local element contributions, compatibility conditions, assembly, and global constraints. The relevant analogy is organizational: local computations can be simpler than the full problem, while assembly carries much of the structural complexity.

| Organizational idea | Candidate MCN-MLP counterpart |
|---|---|
| Local element | Elementary Curve CCC |
| Local element calculation | Numerical attributes and evidence extraction |
| Compatibility | Boundary, metric, event and semantic constraints |
| Assembly | Qualified merge or composition |
| Global conditions | Pattern-level constraints and information preservation |
| Adaptive refinement | Residual-triggered local resegmentation |

Market curves do not obey finite-element equilibrium equations. No physical equivalence or inherited convergence guarantee is asserted.

Bottom-up differential-tree construction offers a second inspiration: established lower-level distinctions can be reused when constructing higher-level objects. Nevertheless, selecting merge candidates and maintaining global constraints still require computation. The aspiration of avoiding unnecessary work must be evaluated through measured candidate evaluations, memory, latency and reconstruction quality.

## 3. Elementary Curve CCC

Let a framed curve be an ordered sequence of observations

$$P_i=(x_i,y_i,z_i),\quad i=0,\ldots,n-1,$$

where $z_i$ denotes optional event, volume, context and provenance attributes. Within a frame, assume strictly increasing $x_i$ for the slope formulas below. Repeated coordinates, gaps and missing observations require explicit policies rather than silent interpolation.

An Elementary Curve CCC (ECC) is a typed structural object supported by a minimal admissible observation interval or window. For an adjacent pair, define

$$\Delta x_i=x_{i+1}-x_i,\qquad \Delta y_i=y_{i+1}-y_i,$$

$$s_i=\Delta y_i/\Delta x_i.$$

A slope-change feature may be computed from consecutive slopes when both are available. For irregular sampling, a curvature proxy should account for the distance between interval midpoints. At boundaries, unavailable derivatives are marked missing, not zero.

A candidate ECC contains:

- observation and frame identifiers, interval boundaries and evidence references;
- displacement, duration, slope, extrema and optional local derivative features;
- direction or other typed structural attributes, with uncertainty;
- protected events, missingness and sampling-quality indicators;
- applicable metric and control versions;
- residuals and qualification status.

Elementary does not necessarily mean one sample interval. A noisy or irregularly sampled curve may require a small adaptive window. The elementary granularity itself is a method-learning object. Overlapping windows may supply features, but the primary assembly partition must define ownership of observations and avoid double counting.

## 4. Structural closure and recursive composition

Define a common interface for elementary and composite CCC objects. A composite retains its support, ordered children, summary attributes, relations, method reference, evidence and residuals. This allows a composite to participate in a subsequent operation without pretending that its semantics are identical to those of an elementary object.

A candidate operation is

$$\mathrm{Compose}(A,B;M,C)\rightarrow (D,R,E),$$

where $M$ is a method, $C$ is a control profile, $D$ is the proposed composite, $R$ is its residual record, and $E$ is qualification evidence. Rejection is an explicit outcome; the original objects remain available.

The basic primitives are Compare, Qualify, Merge, Compose and Preserve. Compare proposes a relationship; Qualify tests applicability and constraints; Merge or Compose creates a candidate; Preserve retains evidence and reversible lineage. Closure here means compatibility with a common structural interface, not unrestricted algebraic closure, associativity or guaranteed existence of a valid composition.

### 4.1 Homogeneous merge

Adjacent objects with compatible properties may be merged into a larger object of the same structural type. For example, two rising segments may form a larger rising segment if slope dispersion, protected events, duration and other constraints permit.

### 4.2 Heterogeneous composition

Objects with different properties may form a meaningful higher-level pattern. A fall followed by a stable interval may form a candidate correction structure; a rise, correction and recovery may form a candidate continuation structure. These are structural descriptions, not predictions of future market behavior.

Heterogeneous composition requires typed relations, ordering and context. It cannot be reduced to numerical similarity. See [MCN-MLP-006](MCN-MLP-006-Homogeneous-Merge-and-Heterogeneous-Structural-Composition.md) for the detailed treatment.

## 5. Composable summaries and global compatibility

Local compatibility is insufficient to guarantee compatibility of an entire merged interval. Suppose three consecutive slopes are 1.0, 1.2 and 1.4, with an illustrative tolerance of 0.25. Each neighboring pair passes a difference test, but the complete range is 0.4 and fails a global range constraint.

To avoid this chaining effect, maintain composable summaries. For adjacent non-overlapping intervals with shared boundary points, displacement and duration add, extrema combine by minimum and maximum, and the global secant slope is total displacement divided by total duration. It is not generally the unweighted mean of child slopes.

For interval slope statistics, maintain duration weights $w_i=\Delta x_i$, total weight $W$, weighted sum $S=\sum_i w_i s_i$, and weighted square sum $Q=\sum_i w_i s_i^2$. Then the weighted mean is $S/W$ and the population variance is $Q/W-(S/W)^2$ (subject to numerical precision). These summaries can be combined without rereading all leaves. Stable variance accumulation is preferable in implementation.

Other properties are not safely reducible to these statistics. Event order, local excursions, shape residuals and semantic relations may require retained child references or selective evidence drill-down. The parent must not silently discard such distinctions.

Two-Ways CCC qualification is used here as a design principle: assess both the commonality supporting composition and the distinctions opposing it. A protected event or a hard constraint violation can reject a candidate even when aggregate similarity is high.

## 6. Worked synthetic example

Consider a framed curve with unit-spaced observations:

| x | y |
|---:|---:|
| 0 | 0 |
| 1 | 1.0 |
| 2 | 2.1 |
| 3 | 3.1 |
| 4 | 2.6 |
| 5 | 2.1 |
| 6 | 2.1 |
| 7 | 2.2 |
| 8 | 3.2 |
| 9 | 4.3 |
| 10 | 5.3 |

The ten elementary slopes are 1.0, 1.1, 1.0, -0.5, -0.5, 0, 0.1, 1.0, 1.1, 1.0.

For demonstration only, use direction classes RISE for slope above 0.2, FALL below -0.2, and FLAT otherwise. Require the full within-merge slope range to be at most 0.15 and prohibit crossing protected event boundaries. Assume no additional protected events for this example.

| Level-1 object | Support | Displacement | Secant slope | Type |
|---|---|---:|---:|---|
| A | [0,3] | 3.1 | 1.0333 | RISE |
| B | [3,5] | -1.0 | -0.5 | FALL |
| C | [5,7] | 0.1 | 0.05 | FLAT |
| D | [7,10] | 3.1 | 1.0333 | RISE |

The homogeneous merge preserves turning boundaries at x=3,5,7. A heterogeneous grammar may propose CORRECTION(B,C), supported by a fall and subsequent stabilization. A higher-level grammar may propose ADVANCE_CORRECTION_RECOVERY(A,CORRECTION,D). These labels remain candidates until their explicit structural conditions are checked.

The complete displacement is 5.3 and the global secant slope is 0.53. Replacing the curve by that single slope would obscure the correction. A valid composite therefore retains the ordered children and their turning events even when its coarse summary is useful.

```text
ADVANCE_CORRECTION_RECOVERY [0,10] (candidate)
├── RISE [0,3]
├── CORRECTION [3,7] (candidate)
│   ├── FALL [3,5]
│   └── FLAT [5,7]
└── RISE [7,10]
```

This is a hand-worked illustration, not an experimental result. Thresholds are illustrative and are not calibrated market settings.

## 7. Bottom-up construction algorithm

A minimal implementation starts with deterministic numerical features and adjacent candidates. It need not call an LLM for every elementary operation.

```text
build(curve, frame, control):
    leaves = elementary_objects(curve, frame, control)
    active = ordered_partition(leaves)
    queue = adjacent_candidates(active)
    while queue is not empty and budget remains:
        candidate = pop_best(queue)
        if candidate is stale: continue
        result = qualify(candidate, control)
        if rejected(result):
            record_rejection(candidate, result)
            continue
        parent = compose(candidate, result)
        retain_children_and_evidence(parent)
        replace_adjacent_support(active, candidate, parent)
        enqueue_affected_neighbors(queue, active, parent)
    return hierarchy, active, unresolved_residuals
```

The queue priority may use compatibility, information gain, estimated residual or computational cost. A deterministic tie-breaking policy and versioned candidate identities support reproducibility. Rejected candidates may be reconsidered only when their relevant context, method or control changes. Termination follows for a fixed finite partition when each accepted operation reduces the active object count and reconsideration is bounded.

Heterogeneous rules may require more than two children. A bounded-arity matcher can be added after the homogeneous MVP. Multiple competing parses may be retained in separate perspectives or a shared evidence graph; an individual tree is one qualified organization, not necessarily the unique structure.

Greedy merge order can influence the result. It is therefore important to compare left-to-right merging, priority-based merging, alternative tie-breaking and bounded competing hypotheses. No global optimality claim is made.

Anchor-centered slicing is compatible with bottom-up construction. Elementary intervals remain the evidence substrate; candidate Peak, Valley and Cliff CCCs are composed over qualified supports that preserve their internal transitions. Inflection-centered objects may refine these supports. Remaining filler structures may be merged or compressed subject to whole-support compatibility and protected-anchor constraints. Overlapping candidates require explicit resolution or separate interpretations; an anchor is not necessarily a cut boundary.

## 8. Complexity and computational boundaries

For n elementary objects, a single binary assembly tree contains at most n-1 accepted merges. Under constant-time summary qualification, bounded neighbor updates, a priority queue, and no unbounded reconsideration, the basic adjacent-merge implementation can run in O(n log n) time and O(n) structural storage. A simple restricted linear scan may be cheaper for fixed rules.

These bounds do not cover arbitrary grammar search, competing perspectives, expensive evidence retrieval, cross-curve alignment, LLM calls, or repeated method optimization. Copying all descendant evidence into every parent can also defeat linear storage; use references and composable summaries instead.

The proposed advantage is selective computation, not a universal asymptotic improvement. Measure the number of candidate evaluations, evidence reads, method calls, accepted merges, reversals, wall-clock cost and peak memory alongside structural quality.

## 9. Multi-granularity organization and selective correction

The hierarchy should expose a frontier at a requested granularity or information budget. Different branches may terminate at different depths. A structural sentence can therefore contain variable-size blocks rather than a uniform resampling grid.

Top-down correction remains essential. A higher-level pattern may reveal that a previously merged interval contains a meaningful event, or that an elementary boundary was poorly chosen. The system should localize the affected subtree, retrieve its evidence, propose a revised partition or perspective, qualify the delta and propagate changed summaries to dependent ancestors.

A local correction may change neighboring compatibility or global pattern semantics. Dependency tracking must determine the actual affected region. If local repair cannot satisfy the constraints, broader reconstruction is permitted and its cost recorded.

## 10. Offline construction and online in-situ growth

Offline construction can exploit a complete observed sequence. Online operation cannot assume access to future observations or future-dependent framing anchors.

Two distinct updates must be supported:

1. Temporal growth: append a newly observed elementary interval, update the active tail and compose locally when qualified.
2. Knowledge growth: locate a new curve or partial structure within existing differential families and method dispatch structures using top-down search; qualify insertion, revision or branching in situ.

Changed summaries propagate bottom-up along affected dependencies. Provisional online patterns may be revised when later observations arrive, but historical decisions must retain their original as-of-time evidence and method versions. No retrospective rewrite should be presented as a causal online result.

See [MCN-MLP-008](MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md) for the  online protocol.

## 11. Intra-curve composition versus inter-curve learning

The output of this paper is a multi-granularity representation of an individual curve. It does not by itself solve Problem 1A: learning a CCC Curve and Generation Method from a group of curves.

Inter-curve learning must align compatible structural blocks, possibly of unequal support sizes, across different trees and frames. It must assess commonality and retained differences, learn a generation method, and qualify the resulting family against positive and negative examples. A variable-size block index can support candidate retrieval, but it does not establish correspondence by itself.

Problem 1B further requires differential grouping and method dispatch across large curve populations. The intra-curve composition tree, inter-curve CCC family tree and method dispatch tree have distinct responsibilities and need not have identical topology.

## 12. Control CCC and diagnostic intelligence

Elementary granularity, slope metrics, merge tolerance, protected events, grammar rules, queue priority and stopping conditions form a structured Control Plane. They should be versioned and scoped rather than treated as independent global constants.

```yaml
composition_method:
  id: CM-RISE-001
  status: candidate
  input_types: [RISE, RISE]
  operation: homogeneous_merge
  applicability:
    adjacent_support: required
    compatible_frame: required
  control_profile: CP-DEMO-001
  qualification:
    max_slope_range: 0.15
    protected_boundary_crossing: forbidden
  output_type: RISE
  preserve: [children, evidence_refs, extrema, event_order]
  residual_policy: record_and_localize
  version: 0.1.0
```

This is a candidate schema, not a normative implementation. If a turning event disappears, Internal RDI should consider elementary granularity, framing, event encoding, merge control, composition grammar and their interactions as possible causes. A residual is evidence of a discrepancy, not proof of a particular cause. Controlled delta experiments and independent regression checks are required before committing changes.

## 13. Composition as a method-learning process

Initially, merge and composition rules can be manually specified. Method learning begins when execution evidence is used to propose, qualify, retain, revise or branch those rules. A learned method record should include applicability, control dependencies, positive examples, counterexamples, residuals, cost and version history.

The object hierarchy records what was composed; the method knowledge structure records how and under which conditions composition was justified. A method may serve many object nodes, and one object may admit several candidate methods.

Composition failures can also trigger new learning problems: adaptive elementary granularity, event preservation, grammar induction, compatibility diagnosis or merge-order selection. This is a concrete candidate instance of Method Learning Proliferation. A trigger is not counted as a learned method until qualification and persistence occur. Reinforcement requires evidence that the new method improves subsequent learning tasks.

## 14. MVP validation plan

| Experiment | Comparison | Primary measurements |
|---|---|---|
| E1: elementary extraction | Fixed intervals vs adaptive windows | Feature stability, event recall, cost |
| E2: construction | Bottom-up vs recursive top-down | Runtime, candidate evaluations, reconstruction and event preservation |
| E3: chaining | Neighbor-only vs global summary constraints | Invalid merge rate, fragmentation |
| E4: composition | Homogeneous-only vs typed heterogeneous rules | Structural label accuracy, evidence retention |
| E5: repair | Local reversible correction vs full rebuild | Update cost, quality and regression loss |
| E6: online | Incremental growth vs causal prefix reconstruction | Latency, agreement, memory, as-of-time validity |

Begin with synthetic curves having known boundaries, perturbations, irregular sampling, noise, protected events and deliberately misleading local similarities. Then use historical market curves with chronological splits and independently defined evaluation criteria. Compare methods at comparable representation quality and resource budgets. Report failure cases and sensitivity to thresholds. Market pattern recovery is not evidence of profitable trading.

## 15. Testable hypotheses and limitations

These refinements of the overview's H03 and H04 are proposed, not validated:

- **H03a:** For a specified class of curves, bottom-up composition reduces candidate evaluations relative to recursive top-down analysis at comparable structural quality.
- **H03b:** Composable global summaries reduce chaining-induced invalid merges relative to neighbor-only qualification without unacceptable fragmentation.
- **H03c:** Typed heterogeneous composition preserves meaningful higher-level patterns more effectively than homogeneous merging alone under a fixed representation budget.
- **H04a:** Residual-triggered local repair reduces update cost relative to full reconstruction for localized changes while maintaining qualification criteria.

Each hypothesis can fail. Noise, nonlocal dependencies, ambiguous segmentation, unstable framing and greedy order sensitivity may favor other approaches. Evaluation must include strong segmentation and hierarchical clustering baselines, not merely deliberately weak alternatives. The finite-element analogy does not establish convergence, and the proposed hierarchy does not guarantee unique or optimal normalization.

## 16. Related documents and relay directions

- [MCN-MLP-001 — Overview and Research Foundations](MCN-MLP-001-Overview-and-Research-Foundations.md)
- [MCN-MLP-002 — Seed Patterns and Joint Learning](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md)
- [MCN-MLP-003 — X-Y Framing](MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md)
- [MCN-MLP-004 — Structural Sentences](MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
- [SPEC-004 — Bottom-Up Merge and Composition Primitives](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [EX-003 — Elementary CCC Bottom-Up Composition Lab](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md)
- [EXT-002 — Finite-Element Inspiration and Compositional Intelligence](../extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md)

Forward links and the figure reference are repository assets. Cross-domain relay opportunities include trajectory channels, industrial processes, geological sequences and software execution traces. Their transfer conditions require independent validation. A systematic related-work review is reserved for the research directory.

## 17. Conclusion

Elementary CCC and bottom-up composition provide a candidate computational foundation for multi-granularity market curve representation. Their central value is the separation of simple local computation from qualified structural assembly, with evidence retained at every level. Offline construction, online localization, selective top-down correction and bottom-up delta propagation are complementary rather than competing mechanisms.

The larger research opportunity is to learn not only the composed structures but also the methods and controls that make composition effective, and to let unresolved residuals guide further learning without unnecessarily discarding acquired intelligence.

> **Compute locally, compose progressively, qualify globally, and revisit selectively.**
