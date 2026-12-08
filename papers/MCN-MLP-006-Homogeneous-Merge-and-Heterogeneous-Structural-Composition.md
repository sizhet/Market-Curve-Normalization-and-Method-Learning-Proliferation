# MCN-MLP-006 — Homogeneous Merge and Heterogeneous Structural Composition

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | Research paper | December 2026  
Status: Proposed computational architecture; experimental validation pending.

![Homogeneous Merge and Heterogeneous Composition](../figures/Fig-006-Homogeneous-Merge-and-Heterogeneous-Composition.png)

## Abstract

Bottom-up curve computation requires more than the aggregation of numerically similar elementary segments. It also requires the construction of higher-granularity objects whose meaning arises from relationships among dissimilar constituents. This paper distinguishes homogeneous merge from heterogeneous structural composition as complementary CCC computing primitives. Homogeneous merge consolidates compatible objects under a shared perspective; heterogeneous composition qualifies ordered, typed relationships to produce a new structural object. Both operations retain constituent evidence, expose residuals, and return objects eligible for further composition. The proposed framework integrates numerical summaries, structural grammar, Two-Ways CCC qualification, reversible composition records, Control CCC, and diagnostic method learning. It distinguishes representational closure from algebraic closure and addresses chaining, ambiguous parses, protected boundaries, online growth, and cross-curve transfer. A synthetic worked example, candidate interfaces, and controlled experiments establish an engineering pathway from fixed composition rules to growing composition method intelligence. Unresolved composition residuals may additionally trigger new method learning problems, providing a concrete laboratory for the MCN-MLP proliferation hypothesis.

**Keywords:** homogeneous merge, heterogeneous composition, CCC, structural grammar, bottom-up computing, multi-granularity, method learning, Two-Ways CCC, residual intelligence.

## 1. Research motivation

MCN-MLP-005 proposes Elementary Curve CCC (ECC) as the starting point of bottom-up curve representation. Elementary objects contain local numerical attributes, structural annotations, and evidence references. A larger object is constructed when a candidate relationship among smaller objects is qualified.

However, the phrase “combine compatible objects” conceals two fundamentally different computational tasks. Adjacent rising segments may be consolidated into a larger rising segment. A rising segment, a falling segment, and a subsequent recovery may instead constitute a higher-level pattern whose meaning depends precisely on their differences and ordering.

The first task discovers commonality within a selected perspective. The second discovers a meaningful organization of distinctions. Treating both as ordinary similarity-based clustering would lose the second kind of intelligence; treating every local similarity as a new semantic pattern would create unnecessary complexity.

The proposed division of labor is therefore:

| Primitive | Primary question | Typical result |
|---|---|---|
| Homogeneous merge | Can these objects be represented together without losing required distinctions? | A consolidated object of a compatible type |
| Heterogeneous composition | Do these objects and their relationships satisfy a higher-level structural rule? | A new typed structural object |
| Qualification | Is the proposed result supported, applicable and information-preserving? | Acceptance, rejection or unresolved candidate |
| Preservation | Can constituent evidence and distinctions still be recovered? | Provenance, children and reversible records |

Neither primitive alone solves inter-curve normalization. Together they provide a reusable intra-curve representation on which cross-curve learning can operate.

## 2. Common computational object

Let a CCC object be represented operationally as

$$C=\langle T,I,F,A,S,L,E,R,V\rangle,$$

where $T$ is its type, $I$ its support interval, $F$ its frame and perspective, $A$ its attributes, $S$ its sufficient or approximate summaries, $L$ its constituent and relation links, $E$ its evidence references, $R$ its unresolved residuals, and $V$ its version.

This is a candidate interface for the present research, not a replacement for the broader CCC formalism. An object may represent an elementary interval, a homogeneous segment, an event sequence, or a composite pattern. Its type and granularity determine which methods are applicable.

Every composition operation should return a candidate result together with evidence and residuals:

$$\mathcal{O}(C_1,\ldots,C_k;M,K)\rightarrow(C^*,Q,R,E),$$

where $M$ is a method, $K$ is the active Control CCC, and $Q$ is a qualification record. An unsuccessful operation need not produce a committed object. It may return a rejected candidate or an unresolved hypothesis.

This common interface allows both primitive families to participate in a recursive construction process without pretending that they have identical semantics.

## 3. Homogeneous merge

Homogeneity is perspective-dependent. Two segments may be homogeneous in direction while heterogeneous in volatility, duration, event context or volume. A merge must therefore identify the perspective under which commonality is asserted.

For adjacent objects $A$ and $B$, a candidate homogeneous merge requires:

- compatible types, frames and support boundaries;
- a declared commonality predicate and applicable metric;
- acceptable aggregate dispersion and approximation residual;
- preservation of protected events and task-relevant distinctions;
- satisfaction of applicable control and causality constraints.

For example, two rising intervals can be merged if their slope dispersion is within a qualified tolerance and neither contains a boundary that must remain visible at the target granularity. The resulting rising segment retains both elementary intervals as evidence.

For positive durations $w_i=\Delta x_i$, a duration-weighted mean slope is

$$\bar{s}=\frac{\sum_i w_i s_i}{\sum_i w_i}.$$

The summaries $W=\sum w_i$, $U=\sum w_i s_i$, and $Z=\sum w_i s_i^2$ can be added across disjoint constituent intervals. The population weighted variance is $Z/W-(U/W)^2$. The minimum and maximum slope can also be maintained incrementally. Numerical implementations should use stable variance accumulation where cancellation matters.

These summaries permit inexpensive candidate checks without rereading every sample. They do not capture all shape, event or contextual information; evidence links and additional summaries remain necessary.

## 4. Chaining and global compatibility

Consider three adjacent elementary slopes 1.0, 1.2 and 1.4. Under a neighbor-only tolerance of 0.25, both neighboring pairs qualify. Yet the entire group has a slope range of 0.4. If the declared group-wide tolerance is 0.25, the three-way merge must be rejected.

This example illustrates why local compatibility does not imply group compatibility. The appropriate qualification rule may use a range, variance, approximation bound, robust statistic or task-specific invariant. The rule itself is a method learning object.

Two-Ways CCC provides an organizational principle: search for positive evidence of commonality and actively inspect negative evidence that challenges the proposed grouping. A protected event or a violated aggregate bound may defeat an otherwise strong similarity score.

Hard constraints must not be averaged away by high scores on unrelated attributes. Soft criteria can be combined only under an explicit, versioned evaluation policy.

Even with group-wide checks, greedy merging can depend on candidate order. In the example, either the first pair or the last pair may be merged first. A deterministic tie-break improves reproducibility but does not establish optimality. Alternative partitions, bounded search or dynamic programming may be appropriate when the objective and constraints permit them.

## 5. Heterogeneous structural composition

Heterogeneous composition does not require constituents to be similar. It requires their typed relationships to support a higher-level interpretation.

A candidate rule can be expressed as

$$T_1\xrightarrow{r_1}T_2\xrightarrow{r_2}\cdots\xrightarrow{r_{k-1}}T_k\Rightarrow T^*,$$

subject to a predicate over constituent attributes, ordering, relations, context and evidence.

For example:

```text
ADVANCE → PULLBACK → RECOVERY
    ⇒ CONTINUATION_CANDIDATE
```

The rule may require positive initial displacement, a bounded retracement, a recovery above a specified reference level, and the absence of a disqualifying event. The output is a structural description of an observed sequence, not a prediction that the market will continue rising.

The distinction between the two primitives is semantic rather than merely syntactic. A composition rule can contain repeated types, and a homogeneous merge can retain heterogeneous secondary attributes. The decisive question is whether the operation consolidates a shared property or constructs a new relational meaning.

A higher-level object must retain role assignments. An advance and a recovery may both have positive slopes, yet they occupy different roles in the composite pattern. Collapsing them into an unordered bag of rising segments destroys that relationship.

## 6. Structural sentences and typed composition grammar

The structural sentences introduced in MCN-MLP-004 can serve as inputs and outputs of composition methods. A sentence is an ordered, evidence-bearing structure rather than merely a natural-language description.

Candidate grammar rules may include adjacency, temporal precedence, bounded gaps, containment, relative amplitude, event relations and contextual predicates. For the initial MVP, rules should be small, deterministic and explicitly typed. Later research can learn rule thresholds, optional constituents, variable-length productions and alternative perspectives.

A natural-language explanation can help a human or LLM propose a rule, but execution requires an explicit predicate and evidence contract. For example, “a shallow pullback followed by a strong recovery” must specify the amplitude reference, admissible duration, recovery condition and handling of missing observations before it becomes an executable method.

DFT (discrete Fourier transform) or other numerical analyses may contribute frequency-domain evidence when appropriate. Such evidence is supplementary: a frequency summary alone does not preserve event ordering or establish the validity of a structural production.

## 7. Recursive closure and multi-granularity organization

The proposed closure is representational: a qualified result conforms to the CCC interface and can become an input to another applicable method. It does not mean that every pair of CCC objects admits a valid composition, or that the operations are associative, commutative or total.

A possible hierarchy is:

```text
L0: Elementary intervals
L1: Homogeneous rise, fall and flat segments
L2: Advance, correction and recovery structures
L3: Continuation or reversal candidates
L4: Larger contextual pattern structures
```

Levels are illustrative rather than universally fixed. Granularity may depend on support duration, structural complexity, evidence resolution and application perspective.

The primary composition tree records the constituent hierarchy of one selected representation. Alternative parses may share evidence and are better represented by a candidate graph or separate perspective-specific trees. They must not be counted as independent observations merely because they are represented by different nodes.

The composition tree is distinct from the differential tree used to organize families of similar objects or methods. The former answers what a structure is made of; the latter supports localization among alternative structures and methods. Cross-links allow the two organizations to cooperate.

## 8. Worked synthetic example

Consider eleven observations at unit-spaced coordinates $x=0,1,\ldots,10$:

| x | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| y | 100 | 102 | 104 | 106 | 105 | 104 | 104 | 105 | 107 | 109 | 111 |

The elementary slopes are $2,2,2,-1,-1,0,1,2,2,2$. Use an illustrative homogeneous rule requiring identical direction and a group slope range no greater than 1.0. Assume no protected internal events for this first pass.

| L1 object | Support | Displacement | Mean slope | Type |
|---|---|---:|---:|---|
| A | [0,3] | +6 | 2 | RISE |
| B | [3,5] | -2 | -1 | FALL |
| C | [5,6] | 0 | 0 | FLAT |
| D | [6,10] | +7 | 1.75 | RISE |

The adjacent intervals share endpoints but not elementary edges. Durations and displacements are counted once per edge.

A heterogeneous rule can compose B and C into a CORRECTION object if a falling segment followed by a flat segment satisfies the declared duration and amplitude conditions. A second rule assigns A the ADVANCE role, the composite B-C the CORRECTION role, and D the RECOVERY role.

The retracement ratio is $2/6=1/3$. The recovery displacement is 7, exceeding the preceding decline of 2, and the final observed value 111 exceeds the prior peak 106. Under illustrative conditions requiring retracement no greater than 0.5 and recovery above the previous peak, the sequence qualifies as an observed continuation-pattern candidate.

```text
CONTINUATION_CANDIDATE [0,10]
├── ADVANCE [0,3] → A
├── CORRECTION [3,6]
│   ├── FALL [3,5] → B
│   └── FLAT [5,6] → C
└── RECOVERY [6,10] → D
```

The root displacement is +11 and duration is 10. Neither summary alone conveys the correction and recovery. The composite representation preserves these roles and the original evidence.

Now introduce a protected event at x=8. D can no longer be treated as a single undifferentiated segment at a granularity where that event must remain explicit. The method may split D at the event, or retain D with an explicit protected child if the downstream contract permits it. The higher-level continuation rule must then be requalified. This is a local representation change, not an automatic reason to rebuild A, B and C.

All values and thresholds in this example are synthetic and illustrative. No market forecasting performance is implied.

## 9. Candidate computation and reversible assembly

A practical first implementation separates homogeneous candidate generation from heterogeneous rule matching, while permitting feedback between them.

```text
build(curve, frame, controls, method_registry):
    frontier = elementary_CCCs(curve, frame)
    archive = evidence_store(frontier)
    queue = adjacent_merge_candidates(frontier)
    while queue has admissible candidates:
        candidate = pop_by_declared_priority(queue)
        if candidate is stale: continue
        result = evaluate_merge(candidate, controls)
        record(result.evidence, result.residual)
        if result.qualified:
            commit_reversible_merge(frontier, archive, result)
            refresh_affected_neighbors(queue, result)
    for rule in applicable_composition_rules(method_registry):
        for match in bounded_typed_matches(frontier, archive, rule):
            result = evaluate_composition(match, rule, controls)
            retain_candidate_with_evidence(result)
    select_qualified_parse_under_budget()
    return representation, alternatives, residuals, provenance
```

A production implementation must define termination, candidate invalidation, overlap policy, deterministic replay and version consistency. Heterogeneous rules may operate recursively, but repeated application without new support or a meaningful type transition must be prevented. Candidate budgets and explicit cycle checks are required.

The restricted adjacent merge stage may admit efficient priority-queue implementations under the assumptions described in MCN-MLP-005. General heterogeneous parsing, alternative search and nonlocal constraints can be substantially more expensive. No universal complexity bound is claimed for the combined system.

## 10. Composition method records and Control CCC

A candidate method record makes the distinction between the object and the method that constructs it explicit.

```yaml
method_id: COMP-CONTINUATION-001
version: 0.1.0
operation: heterogeneous_composition
input_roles:
  - {role: advance, type: RISE}
  - {role: correction, type: CORRECTION}
  - {role: recovery, type: RISE}
output_type: CONTINUATION_CANDIDATE
constraints:
  ordered: true
  contiguous_support: true
  positive_advance: true
  max_retracement_ratio: 0.5
  recovery_above_prior_peak: true
control_ref: CONTROL-PATTERN-001
preserve:
  - constituent_roles
  - protected_events
  - raw_evidence_refs
qualification:
  status: candidate
  evidence_refs: []
  counterexample_refs: []
  online_applicability: pending
```

This illustrative schema is not an implemented interface. A Control CCC can govern tolerance, candidate priority, admissible rule families, protected event policy, search budget and granularity. Parent controls may provide defaults, while local controls express qualified deltas. Hard constraints cannot be silently overridden by descendants.

Method and control qualification are coupled. A slope tolerance calibrated in one X-Y frame may be invalid after a framing change. The method record should therefore identify compatible frame and control versions, rather than treating settings as globally interchangeable constants.

## 11. Learning composition methods

The initial MVP can use manually specified merge predicates and structural productions. Method learning begins when the system can propose, compare, qualify and retain alternatives based on evidence.

For homogeneous merge, learnable objects include metric selection, feature weights, tolerance, robust summaries, protected boundary policy and candidate priority. For heterogeneous composition, they include constituent roles, relation predicates, optional segments, amplitude and duration constraints, and alternative production rules.

Positive examples alone are insufficient. A method that accepts every sequence as a continuation candidate has high coverage but no meaningful discrimination. Counterexamples should include reversals, incomplete recoveries, misleading local similarities, missing events and changes of frame.

A candidate objective may combine structural error, information loss, rule complexity and instability under perturbation, subject to hard constraints. Weights and acceptance criteria must be fixed or independently qualified before evaluation. Learning must not lower the acceptance standard merely to retain a preferred rule.

A Composition Method Dispatch Tree can organize reusable methods by applicable type, perspective, granularity and residual conditions. A newly qualified method may be retained as a contextual branch rather than replacing a mature method globally. GRMI and DGML-IFL provide related research directions for rule growth and iterative method localization.

## 12. Online growth and internal diagnosis

Offline construction starts from a collection of elementary evidence. Online growth starts from an existing representation and a newly available observation. The latter cannot assume access to a complete future curve.

A new observation can extend a tail segment, introduce a new segment, complete a pending heterogeneous pattern or invalidate a provisional interpretation. Existing knowledge and method trees support top-down localization of applicable branches; local composition and bottom-up delta propagation update affected summaries and ancestors.

For the synthetic example, at x=6 the recovery is not yet observed. A continuation candidate cannot be qualified using x=10. The system may maintain an incomplete pattern state and update it as evidence arrives. Historical evaluation must reproduce this as-of-time boundary.

When a result is unsatisfactory, Internal RDI can localize candidate causes: framing, elementary segmentation, homogeneous tolerance, role assignment, missing production, protected event policy or incompatible method-control links. A residual identifies a diagnostic opportunity, not necessarily a unique cause.

Controlled local experiments can compare candidate deltas against the original representation, measure improvement and regression, and retain only qualified changes. CDE records support rollback and contextual branching. Nonlocal dependencies may require escalation beyond the initially suspected subtree.

## 13. Inter-curve learning and proliferation

Intra-curve composition provides structured sequences for inter-curve alignment. Two curves may share an advance-correction-recovery organization despite different sample counts and segment lengths. Their corresponding blocks can be compared under compatible frames and perspectives, with unmatched events and timing differences retained as residuals.

A shared structural sentence does not establish that the curves have the same numerical shape or the same generation method. Group-level CCC learning must separately qualify alignment, commonality, information preservation and method applicability.

Composition failures also provide a concrete source of method learning proliferation. A lost event may trigger boundary-policy learning; repeated invalid merges may trigger metric or tolerance learning; a missing pattern may trigger grammar learning; ambiguous parses may trigger selection-method learning. A successful diagnostic method may subsequently reduce the cost of learning other composition rules.

Such triggers should be recorded, deduplicated, budgeted and qualified. A new problem is not a new validated method, and a new method is not necessarily a measurable improvement in learning capability. The proliferation and reinforcement hypotheses require separate evaluation.

## 14. MVP experiments and evaluation

| Experiment | Comparison | Primary measurements |
|---|---|---|
| E1 | Neighbor-only merge vs aggregate compatibility | Invalid merges, fragmentation, candidate evaluations |
| E2 | Homogeneous-only vs typed composition | Pattern recovery, event preservation, representation size |
| E3 | Greedy parse vs bounded alternative search | Structural quality, ambiguity, runtime |
| E4 | Fixed rules vs learned rules and controls | Held-out precision, recall, stability, learning cost |
| E5 | Local repair vs full rebuild | Update latency, regression, retained evidence |
| E6 | Composition-based alignment vs numerical baselines | Cross-curve correspondence, information loss, cost |
| E7 | Fixed diagnostic policy vs retained diagnostic methods | Subsequent learning cost and qualified reuse |

Begin with synthetic sequences with known constituent roles, protected boundaries, noise and negative examples. Then evaluate historical market curves using chronological splits, causal online replay and independently defined labels or task metrics. Include piecewise approximation, change-point detection, hierarchical segmentation and suitable grammar or sequence models as baselines. Compare at matched budgets and quality targets where possible.

Report uncertainty, order sensitivity, threshold sensitivity, failure cases and resource consumption. For E7, measure downstream learning performance on held-out tasks rather than counting generated proposals. No experiments are reported as completed in this paper.

## 15. Testable hypotheses and limitations

The following refinements extend H03 and H05 of the overview:

- **H03d:** Aggregate compatibility checks reduce chaining-induced false merges relative to neighbor-only checks at comparable representation quality.
- **H03e:** Typed heterogeneous composition improves recovery of independently labeled relational patterns relative to homogeneous-only representation under a matched resource budget.
- **H05a:** Explicit role-bearing composition records improve cross-curve method reuse relative to untyped segment summaries on a specified task family.
- **H11a:** Retained, qualified diagnostic methods reduce the cost of subsequent composition method learning on held-out problems without degrading acceptance criteria.

These hypotheses may fail. Noise, nonstationarity, ambiguous semantics, incompatible perspectives and long-range dependencies may make local composition inadequate. A grammar can overfit its seed patterns; learned controls can amplify selection bias; alternative parses can exhaust resources. Representation closure does not guarantee semantic correctness, convergence or global optimality. Market structure recognition does not establish trading profitability.

## 16. Related documents and relay directions

- [MCN-MLP-004 — CCC-Encoded Curve Segments and Structural Sentences](MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
- [MCN-MLP-005 — Elementary CCC and Bottom-Up Curve Composition](MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [MCN-MLP-007 — Multi-Granularity CCC Sequences and Inter-Curve Learning](MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md)
- [MCN-MLP-008 — Offline Construction and Online In-Situ Growth](MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md)
- [MCN-MLP-010 — Structural Control Plane Intelligence](MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [MCN-MLP-015 — Endogenous Method Learning Proliferation](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [SPEC-004 — Bottom-Up Merge and Composition Primitives](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [EX-004 — Homogeneous and Heterogeneous Composition Lab](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)
- [EXT-002 — Finite-Element Inspiration and Compositional Intelligence](../extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md)

Forward links and the figure reference are planned assets. Potential relay domains include industrial event sequences, robot trajectories, geological observations and software execution traces. Each requires independent type, relation and qualification contracts. A systematic related-work comparison is reserved for the research directory; no priority or novelty claim over established segmentation, grammar induction or hierarchical methods is made here.

## 17. Conclusion

Homogeneous merge and heterogeneous structural composition provide complementary mechanisms for bottom-up structural computing. The first consolidates qualified commonality; the second constructs qualified meaning from relationships among constituents. Both preserve evidence and expose residuals, enabling recursive multi-granularity representation without requiring every distinction to be recomputed.

The larger objective is not simply to build a composition tree, but to learn the methods that construct, control, diagnose and evolve such trees. This makes composition a concrete engineering laboratory for growing method intelligence and its potential proliferation.

> **Merge qualified commonality, compose meaningful differences, preserve constituent evidence, and learn the methods that make structure grow.**
