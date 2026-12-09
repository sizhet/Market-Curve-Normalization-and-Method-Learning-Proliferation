# MCN-MLP-008 — Offline Construction and Online In-Situ Growth

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Specification-oriented research proposal; experimental validation pending.

![Offline construction and online in-situ growth](../figures/Fig-008-Offline-Construction-and-Online-In-Situ-Growth.png)

## Abstract

Market curves arrive incrementally, while the structural intelligence used to normalize them may have been acquired from extensive historical observations. Reconstructing the entire intelligence organization for every new observation wastes potentially reusable computation. Conversely, treating the historical organization as immutable prevents adaptation to new structural evidence. This paper proposes a hybrid lifecycle: offline bottom-up construction, online top-down localization, in-situ qualification and growth, and bottom-up delta propagation. It distinguishes temporal extension of an individual curve from knowledge growth across curve families, introduces versioned update contracts across object, knowledge, method, control and diagnostic planes, and uses Internal Residual and Directional Intelligence (RDI) to localize failures. The architecture is intended to preserve qualified acquired intelligence while enabling controlled local revision, branching and further method learning. Its efficiency, fidelity and learning benefits are hypotheses rather than established empirical results.

## 1. The lifecycle problem

The preceding papers establish elementary CCCs, homogeneous merge, heterogeneous composition and multi-granularity inter-curve alignment. These mechanisms describe how structure can be constructed from a finite observation set. A live market introduces another problem: how to maintain and extend the resulting intelligence when observations, evidence and applicable methods change.

Let an observation stream be $o_1,o_2,\ldots$ and let $S_t$ denote the committed structural state after processing the observations available at time $t$. The objective is not simply to compute a new tree, but to find a qualified transition

$$S_{t+1}=\mathrm{Commit}(S_t,\Delta_t),$$

where the delta identifies the affected structures, dependencies, evidence and method versions. A full rebuild remains a valid fallback and reference baseline.

The central research principle is **preserve acquired intelligence, localize new computation, and qualify the consequences of growth**. Preservation does not mean protecting an incorrect conclusion from revision; it means retaining evidence, provenance and unaffected qualified capabilities.

## 2. Offline bottom-up construction

Offline construction operates over a declared historical snapshot. Its advantages include access to complete historical segments, opportunities to compare multiple granularities and the ability to evaluate alternative composition methods before deployment.

A proposed construction pipeline is:

1. Validate timestamps, units, missingness and observation availability.
2. Fit candidate X/Y framing methods using the permitted training interval.
3. Construct Elementary Curve CCCs from minimum-granularity intervals.
4. Qualify adjacent homogeneous merges and heterogeneous compositions.
5. Build per-curve composition trees and variable-size block indexes.
6. Align structural sequences across seed curves and qualify commonality.
7. Organize CCC curve families through differential distinctions.
8. Learn and register generation and normalization methods with applicability conditions.
9. Construct initial Control CCCs and record unresolved residuals.
10. Validate on separate chronological intervals and publish a versioned snapshot.

Offline access to a completed historical curve does not authorize using its future endpoint during simulated online decisions. A retrospective representation and a deployable causal representation must have distinct contracts.

## 3. Online top-down localization

Online computation begins with the acquired organization rather than an empty state. A new observation or partial trajectory provides a query against the active composition frontier, curve-family index and method dispatch tree.

Top-down localization is a search strategy, not a requirement that every query follow exactly one root-to-leaf path. Candidate branches may overlap, and incomplete observations may support multiple hypotheses.

Two-phase localization is proposed:

- **Phase A — candidate retrieval:** use available framing, coarse CCC attributes, index summaries and applicable methods to identify a bounded set of candidate regions.
- **Phase B — structural qualification:** inspect relevant finer-granularity evidence, align variable-size blocks, test required commonality and examine disqualifying residuals.

A retrieval score is not a qualification result. A nearest candidate may be unsuitable; an unqualified candidate must not silently become a learned family member. If the search budget is exhausted, the system returns an unresolved status and records the missing evidence or search limitation.

For an append-only curve, the temporal frontier can often be found directly using the curve identifier and last committed interval. Top-down family localization is a separate operation and need not be repeated for every observation if the active family hypothesis remains qualified.

## 4. Two distinct dimensions of growth

| Dimension | Object of growth | Typical delta | Qualification concern |
|---|---|---|---|
| Temporal growth | One observed curve | Append elementary CCC, extend open segment, close event | Causal availability and composition validity |
| Knowledge growth | Cross-curve family | Add member, refine family boundary, create branch | Independent support and discrimination |
| Method growth | Method dispatch organization | Revise applicability, register alternative method | Reuse, regression and cost |
| Control growth | Settings and constraints | Scoped threshold or policy revision | Feasibility and authority |
| Diagnostic growth | RDI organization | Register failure signature and diagnostic method | Localization accuracy and evidence |

A new observation is not necessarily a new learning problem. Routine temporal extension may require only a small deterministic update. Conversely, a completed historical curve may reveal a knowledge residual without extending any live curve.

Keeping these dimensions distinct avoids turning every market tick into a global method-learning operation.

## 5. In-situ qualification and growth

In-situ computation means performing the update at the relevant structural location, with its applicable methods, constraints and evidence. It does not imply physical co-location or prohibit distributed execution.

The local update operator receives a candidate region $L$, observation evidence $E$, method version $M$ and effective control context $C$:

$$\Delta_L=G(L,E,M,C).$$

Possible outcomes include append, extend, close, merge, compose, revise, branch, defer and reject. The proposed qualification gate is

$$Q(\Delta_L)=Q_{evidence}\land Q_{structure}\land Q_{control}\land Q_{dependencies}.$$

Two-Ways CCC contributes positive tests of commonality and negative tests of distinctions that must not be erased. For example, similar slopes may support extension of a rising segment, while a protected event boundary may prohibit the same extension.

The gate is a proposed Boolean contract; individual tests may use calibrated scores and uncertainty intervals. Missing mandatory evidence produces an unresolved result, not an automatic pass.

Online anchor-centered words may initially be provisional because their right-side context is incomplete. Subsequent observations may confirm, revise, extend or invalidate Peak, Valley, Cliff or Inflection candidates and their support. Filler compression and head expressions may also require revision. Preserve occurrence time separately from confirmation availability, and propagate qualified deltas to affected sentences, indexes, plugin results and method associations. A retrospective anchor must not be represented as known at its occurrence time.

## 6. Bottom-up delta propagation

A local change can affect ancestors, indexes and cross-plane consumers. Updating only the immediate node is insufficient when derived summaries become stale.

For each changed node, the system traverses declared dependency edges and recomputes affected derived values. Propagation may stop when the exported semantic state is unchanged and the dependency contract permits that stopping condition. A matching scalar score alone is insufficient if provenance, applicability or event boundaries changed.

The affected region can include siblings, overlapping blocks and cross-plane references. Thus, bottom-up propagation through a composition tree is only one component of dependency-aware propagation.

For a dependency DAG with affected vertices $V_a$ and edges $E_a$, a topologically ordered traversal costs $O(|V_a|+|E_a|)$ in graph bookkeeping, plus actual recomputation, retrieval and qualification costs. Cyclic dependencies require a separate bounded reconciliation protocol; the MVP should prohibit cyclic synchronous derivations.

If global constraints cannot be certified from local summaries, the update expands its scope or falls back to full validation. Locality is a measured property, not an assumption of constant-time maintenance.

## 7. Five-plane update architecture

The following are logical responsibilities, not necessarily five physical databases.

| Plane | Maintained organization | Online responsibility |
|---|---|---|
| Object | CCC composition trees | Maintain observed and derived curve structure |
| Knowledge | CCC curve differential trees | Maintain qualified family memberships and distinctions |
| Method | Normalization method dispatch trees | Locate and invoke applicable versioned methods |
| Control | Hierarchical Control CCCs | Resolve settings, constraints and update authority |
| Diagnostic | Internal RDI organization | Locate residuals and propose controlled revisions |

CDE (reversible delta-oriented structural evolution) is a cross-plane transition mechanism. Each plane may evolve at a different rate. A temporal append should not automatically promote a new method version. Method promotion should not retroactively overwrite historical outputs without an explicit migration operation.

Cross-plane references carry stable identifiers and version information. An update that invalidates a method's applicability marks dependent hypotheses stale or schedules requalification; it must not leave them presented as currently validated.

## 8. Control CCC and the online decision boundary

A Control CCC supplies scoped settings, constraints, applicability, evidence, residuals and version information. The effective control context is resolved from the applicable hierarchy and explicit cross-branch constraints.

Typical settings include maximum block size, merge tolerance, protected events, retrieval budget, permitted framing transformations, confidence thresholds and maximum diagnostic depth.

The MVP should distinguish hard constraints from tunable settings. For example, the prohibition against future information is a hard constraint, while a slope tolerance may be tunable. A learning process cannot relax a hard constraint merely to improve fit.

Control closure refers here to checking the compatibility and completeness of applicable settings and constraints, not to a claim of algebraic closure. Meta-control authority remains externally fixed in the initial implementation. Learning may propose new settings, but activation requires qualification under the current authority policy.

## 9. Internal RDI and failure localization

An unsuccessful normalization may arise from the observation itself, framing, composition, family organization, dispatch, control or a missing method. Restarting the whole construction process is rarely the only possible response.

Internal RDI first retrieves candidate failure regions and then inspects their evidence and dependencies. A diagnostic record should include the observation, invoked method, control context, residual, candidate location, proposed delta and supporting evidence.

Example: a newly observed reversal does not fit a rising-segment family. Possible explanations include a genuine new event, a timestamp error, an inappropriate X framing, an overly restrictive merge threshold or a missing heterogeneous composition rule. The residual alone does not establish which explanation is correct.

Controlled delta experiments vary one declared component where practical, compare against the unchanged baseline and check protected outputs. A candidate revision can be rejected, retained in shadow mode, promoted or branched. Diagnostic localization is not by itself causal attribution.

## 10. Worked synthetic example

Consider unit-spaced observations with values $100,102,104,106,108,107,106$. At the historical cutoff, only the first five values are available. Use an illustrative absolute slope tolerance of 0.25 and a protected reversal boundary. These are pedagogical settings, not market-calibrated parameters.

| Available time | New evidence | Local operation | Result |
|---|---|---|---|
| 0–4 | Four intervals of slope +2 | Offline merge | Rising CCC covering [0,4] |
| 5 | Interval slope -1 | Close rising CCC; append falling CCC | Reversal candidate at time 4 |
| 6 | Second interval slope -1 | Qualify homogeneous extension | Falling CCC covering [4,6] |

At time 5 the reversal is first observable from the supplied sequence; its structural boundary is time 4. The system must record both boundary time and detection time. It must not claim that the reversal was known at time 4.

The rising segment's evidence and method remain unchanged. The root now represents a rising-to-falling heterogeneous composition if the relevant rule is available and qualified. If the rule requires two falling intervals, the candidate remains provisional until time 6.

Suppose the historical family contains only rising trajectories. The new curve prefix may be provisionally unmatched. The system can retain the observed structure without forcing it into that family. A new reversal family is only a candidate until independently supported. One example can motivate a learning problem but cannot establish population-level generalization.

This example illustrates the difference between temporal growth, structural composition, family branching and method learning. It does not demonstrate predictive trading performance.

## 11. Candidate online update protocol

```text
PROCESS(event, snapshot):
    validate event identity, availability and ordering
    resolve effective control context
    locate temporal frontier and relevant family candidates
    retrieve applicable method versions
    propose local object delta
    qualify evidence, structure and control constraints
    if qualification fails:
        record residual and invoke bounded Internal RDI
        return unresolved or qualified alternative
    determine affected dependency region
    recompute derived summaries and check invariants
    if scope or cost exceeds policy:
        defer or escalate to broader reconstruction
    atomically commit object delta and required derived changes
    register knowledge/method candidates separately
    return versioned output and provenance
```

A failed qualification must not discard valid raw observations. The raw evidence store and derived structural state have different commit responsibilities. A durable event log can retain the observation while the derived update remains pending.

## 12. Candidate delta record

```yaml
update_id: delta-0006
base_snapshot: snapshot-0005
observation_ids: [obs-0006]
operation: extend_segment
plane: object
location: curve-A/falling-01
method_version: homogeneous-merge@0.1.0
control_version: curve-A-control@0.1.0
before:
  interval: [4, 5]
  slope: -1
  interval_count: 1
after:
  interval: [4, 6]
  slope: -1
  interval_count: 2
qualification:
  status: candidate
  required_checks: [evidence, structure, control, dependencies]
affected_dependencies: [curve-A/root, curve-A/block-index]
rollback: restore_prior_version
knowledge_promotion: not_requested
```

This illustrative record is not the normative schema. The implementation must additionally define transaction identity, evidence references, detection time, availability time, dependency versions and conflict handling. See [SPEC-006](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md).

## 13. Streaming correctness and operational safeguards

Online processing requires explicit handling of duplicate observations, out-of-order arrivals, corrections, gaps and concurrent updates. Idempotency keys prevent duplicate application. Late observations may trigger a bounded historical repair; the original as-of output remains available for audit. A watermark can define the provisional frontier, but its policy must be recorded.

Use optimistic version checks or serialized per-curve transactions to prevent lost updates. Publish a consistent snapshot or mark derived indexes pending; do not expose mixed-version results as fully qualified. Rollback restores a prior logical state while preserving the event and audit log. External actions, if any, cannot be assumed reversible merely because an internal delta is reversible.

For an MVP, a relational event store, versioned node tables, dependency edges and a transactional update journal are sufficient. Distributed execution, autonomous meta-control and live trading are not prerequisites.

## 14. From online residuals to method learning proliferation

Online operation provides recurring opportunities to discover missing intelligence. A failed local update may reveal a new framing problem, a missing composition rule, an inadequate diagnostic method or an overly broad control policy.

A residual becomes a learning trigger only when it is distinct, actionable, evidence-supported and within a resource budget. Duplicate residuals should be aggregated. Routine maintenance should remain routine maintenance.

A qualified diagnostic method may subsequently reduce the cost of learning other methods. This is a possible reinforcement mechanism: the system acquires not only a normalization method but also a better method for locating and resolving normalization failures.

The trigger graph must record parent problem, child problem, evidence, novelty, qualification and cost. The number of generated tasks is not a measure of intelligence. See [MCN-MLP-015](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md) and [MCN-MLP-016](MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md).

## 15. MVP validation design

Compare the hybrid lifecycle with full reconstruction, fixed-model streaming updates and periodic batch rebuilding under the same observation and information-availability contracts.

| Experiment | Perturbation | Primary measurements |
|---|---|---|
| A | Stable append-only stream | Update latency, affected nodes, fidelity |
| B | Reversal and protected event | Boundary preservation, detection delay |
| C | Late correction and duplicate | Replay consistency, idempotency |
| D | Novel curve family | False acceptance, abstention, branch qualification |
| E | Deliberately wrong settings | Diagnostic localization accuracy, repair cost |
| F | Cross-plane dependency change | Stale references, regression rate |
| G | Repeated residual families | Qualified trigger yield, subsequent learning cost |

Measure median and tail latency, memory, index maintenance, qualification cost and total computation, including amortized offline construction. Report structural agreement against a reference reconstruction where the same causal information and objective are available. A full retrospective optimum is a separate oracle, not a fair online baseline.

Use synthetic streams with known event boundaries and chronological market holdouts. Freeze evaluation settings before testing. Report abstentions and fallback frequency, not only successful local updates. No profitability claim follows from normalization fidelity.

## 16. Testable hypotheses

- **H04b — localized update efficiency:** for streams with bounded affected regions, the hybrid lifecycle reduces amortized computation relative to full rebuilding at comparable structural fidelity.
- **H04c — dependency-aware consistency:** explicit dependency propagation reduces stale derived states compared with immediate-node-only updates.
- **H09a — preservation through local evolution:** qualified local revision reduces unrelated regressions compared with unconstrained reconstruction or global parameter replacement.
- **H11b — online residual triggers:** distinct online residuals can yield actionable learning problems beyond a fixed decomposition, under controlled novelty and cost criteria.

These are proposed refinements of the program-level hypotheses. Counterexamples include widespread regime change, unstable framing, highly connected dependencies and excessive qualification overhead. Negative results should be recorded as evidence about the applicability boundary rather than concealed through selective reporting.

## 17. Related research and relay

Internal connections:

- [MCN-MLP-005 — Elementary CCC and Bottom-Up Curve Composition](MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [MCN-MLP-007 — Multi-Granularity CCC Sequences and Inter-Curve Learning](MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md)
- [MCN-MLP-009 — Differential Organization and Normalization Method Dispatch](MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md)
- [MCN-MLP-012 — Internal RDI and Cross-Plane Fault Localization](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [EX-006 — Offline-to-Online Differential Tree Growth Lab](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md)
- [SPEC-011 — Localized Method Evolution and Branching Protocol](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)

External research directions include incremental view maintenance, streaming segmentation, online clustering, concept drift, event sourcing, incremental computation and dynamic indexes. These are relevant comparison families, not claims of novelty over established techniques. A systematic literature comparison belongs in [BASELINES-AND-RELATED-WORK](../research/BASELINES-AND-RELATED-WORK.md).

Cross-program relay opportunities include RDI for diagnostic localization, TCI for evolving trajectory channels, DGML-IFL for counterexample-driven method learning, and MI-SESI for causal market-event processing. The repository links and figure reference may remain unresolved until their corresponding assets are created.

## 18. Conclusion

Offline bottom-up construction and online top-down localization are complementary computational strategies. The former acquires reusable structural and method intelligence; the latter uses that intelligence to identify where new computation belongs. In-situ qualification and dependency-aware delta propagation connect them into a growing lifecycle.

The proposed architecture does not promise that all updates remain local, that all residuals become useful methods, or that normalization predicts market outcomes. It offers an explicit framework for testing when acquired intelligence can be preserved, when new evidence requires broader reconstruction, and when a localized failure can become a productive method-learning opportunity.

> **Build from evidence, locate with acquired intelligence, grow in situ, propagate qualified deltas, and learn from unresolved residuals.**
