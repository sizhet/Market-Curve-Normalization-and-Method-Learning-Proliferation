# MCN-MLP-014 — Localized Evolution and Preservation of Acquired Intelligence

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Research proposal and specification-oriented design; experimental validation pending.

![Localized evolution and preservation of acquired intelligence](../figures/Fig-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.png)

## Abstract

A growing intelligence system should not repeatedly discard its acquired structural, computational, control, and diagnostic intelligence whenever new observations or counterexamples arrive. This paper proposes an evidence-qualified architecture for localized evolution in market curve normalization. It integrates Internal Residual and Directional Intelligence (RDI), hierarchical Control CCC, controlled Delta experiments, and CDE-style reversible state transitions across five logical intelligence planes. The central mechanism is to localize an unresolved residual, identify its dependency and qualification boundaries, propose a minimal sufficient change, evaluate the change against competing explanations and protected capabilities, and propagate only qualified consequences. Preservation is defined as continued validity within a declared scope rather than immutability of every historical object. Revision, completion, specialization, branching, invalidation, and global reconstruction are distinguished as alternative evolution operations. The architecture further connects localized evolution to endogenous method learning proliferation: reusable diagnostic, control, and evolution methods may reinforce subsequent learning. These claims are proposed as testable engineering hypotheses, not established performance results.

**Keywords:** acquired intelligence, localized evolution, CDE, Internal RDI, Control CCC, reversible Delta, method branching, structural preservation, method learning proliferation.

## 1. Research motivation

The preceding papers establish a path from elementary curve observations to multi-granularity CCC composition, inter-curve learning, differential organization, and method dispatch. They further introduce hierarchical control intelligence and diagnostic methods that can identify and investigate failures across organizational planes.

A remaining problem is how to incorporate the results of those investigations without unnecessarily repeating the original learning process. A new market curve may expose an inadequate framing rule, an incorrect structural association, a missing composition method, or a control policy whose applicability was overstated. Rebuilding the entire system may resolve the immediate failure, but it can also consume unnecessary resources, destroy useful lineage, and introduce regressions into unrelated capabilities.

The opposite extreme is equally problematic: preserving every historical decision indefinitely can accumulate obsolete rules, contradictory associations, and technical debt. Localized evolution must therefore distinguish intelligence that remains qualified from intelligence whose qualification has been weakened or revoked.

The research question is:

> How can a growing intelligence system preserve qualified acquired intelligence while localizing the computation required to revise, complete, specialize, or branch its capabilities?

The proposed answer is an evidence-driven evolution protocol rather than a guarantee that every failure admits a local repair.

## 2. What constitutes acquired intelligence?

Acquired intelligence is not merely a collection of cached outputs or numerical parameters. In this program it includes reusable, evidence-qualified objects and relationships.

| Intelligence plane | Examples of acquired intelligence |
|---|---|
| Object | Elementary CCC, composition nodes, structural sentences, observation lineage |
| Knowledge | CCC curve families, differential distinctions, representative structures |
| Method | Framing, alignment, composition, generation and dispatch methods |
| Control | Settings, constraints, applicability conditions, inheritance and closure rules |
| Diagnostic | Residual signatures, diagnostic paths, probe selection and qualification methods |

CDE is a cross-plane evolution mechanism, not an additional mandatory plane. Each plane may contain several trees, indexes, or graphs; the five-plane separation is logical rather than a prescribed physical storage architecture.

An intelligence record should distinguish its identity, version, applicability, evidence, dependencies, qualification status, and unresolved residuals. A qualified record is reusable only under its declared contract. A historical version may remain available for audit even after it ceases to be eligible for dispatch.

## 3. Preservation is conditional validity

Three kinds of preservation must be distinguished:

1. **Evidence preservation:** original observations, transformation lineage, experimental results and counterexamples remain recoverable under the retention policy.
2. **Structural preservation:** unaffected nodes, links, indexes and method associations retain their identities or compatible version references.
3. **Capability preservation:** previously qualified behavior continues to satisfy its contract within the protected applicability scope.

Structural identity alone does not establish capability preservation. An unchanged method can become invalid if a dependency or its input distribution changes. Conversely, an implementation may change while its qualified behavior is preserved.

Let a capability contract be represented by

$$K_i=(A_i,T_i,B_i,E_i,V_i),$$

where $A_i$ is applicability, $T_i$ the evaluation procedure, $B_i$ acceptance bounds, $E_i$ evidence references, and $V_i$ the dependency version set. Preservation requires that the contract remains valid or is explicitly requalified under the new state. Historical evidence is not silently promoted to evidence for a changed contract.

A protected capability set is selected before an experiment. It is not permissible to remove a failed protected test merely to make a candidate Delta pass. If a contract itself needs revision, that revision requires separate authorization and evidence.

## 4. Residual-driven localization and evolution boundaries

Internal RDI first identifies candidate regions across the five planes and then drills down to nodes, links, calling paths, or missing intelligence. The diagnostic record may be expressed as

$$F=(O,M,C,R,L,\Delta,E),$$

where $O$ identifies observations, $M$ the executed method, $C$ effective control settings, $R$ residuals, $L$ candidate localization, $\Delta$ proposed changes, and $E$ supporting or opposing evidence.

Localization identifies where investigation should proceed. It does not by itself prove causal responsibility. A residual may be caused by interacting faults, incomplete observations, stochastic variation, or an invalid evaluation contract.

For a versioned dependency graph $G=(V,E_G)$, define an edge $u\to v$ to mean that $v$ depends on $u$. Given a proposed changed set $W$, a conservative affected set is

$$I(W)=W\cup\operatorname{Reachable}_G(W).$$

This set is an upper bound on potential impact only if relevant dependencies have been recorded. Semantic compatibility certificates may justify stopping propagation at particular boundaries. Unknown dependencies, cycles, and cross-plane invariants require conservative handling, including expansion of the affected set when necessary.

The smallest syntactic edit is not necessarily the smallest safe evolution. A local edit to a widely inherited control rule may have global consequences. The evolution boundary must therefore be defined by semantic impact, not simply by tree depth or file count.

## 5. Evolution operations

| Operation | Intended use | Qualification requirement |
|---|---|---|
| Extend | New observations fit an existing contract | Verify continued applicability and update evidence |
| Revise | A correctable defect exists in an existing object | Requalify affected dependents and protected capabilities |
| Complete | A required node, link or method is missing | Demonstrate the new object fills the identified gap |
| Specialize | A narrower scope requires different behavior | Establish scope boundaries and dispatch precedence |
| Branch | Competing qualified methods serve distinct conditions | Qualify both branches and their selection rule |
| Invalidate | Evidence no longer supports an existing contract | Remove active eligibility and propagate invalidation |
| Reconstruct | Local evolution is unsafe or uneconomic | Rebuild under explicit authorization and compare baselines |

Branching should not be used to hide a general defect. If the original method fails within its declared applicability, that contract must be reconsidered. Conversely, a counterexample outside the original scope need not invalidate the original method.

Discovering an intervention or a new market regime may motivate a branch, but a detected structural difference alone does not establish the identity or intention of an intervening subject.

## 6. CDE and reversible Delta semantics

Let $S_v$ denote a consistent versioned state containing the five planes, their cross-plane associations, evidence references and active dispatch configuration. A candidate Delta is a typed change set:

$$\delta=(v,W,P,Q,D,U),$$

where $v$ is the base version, $W$ the write set, $P$ preconditions, $Q$ postconditions, $D$ dependency information and $U$ undo or restoration information.

Candidate execution produces a sandbox state $S'=\operatorname{Apply}(S_v,\delta)$. Qualification precedes promotion. A rejected candidate must not alter active dispatch. A committed Delta should support restoration of the prior logical state through an inverse operation or a retained snapshot.

Reversibility is scoped. Restoring a state does not reverse external market transactions, elapsed time, consumed compute resources, or irreversible external actions. The MVP therefore operates on recorded observations and sandbox computations, not live trading execution.

Concurrent updates require base-version checks and conflict detection. If the base state changes before promotion, the candidate must be rebased and requalified or rejected. A cross-plane update must be published atomically at the logical version boundary so that readers cannot observe a new method with obsolete control or dispatch references.

## 7. Two-Ways CCC qualification of evolution

Two-Ways CCC is used here as a bidirectional evidence discipline:

- Forward qualification asks whether the candidate change resolves the targeted residual and satisfies its proposed applicability and transformation contract.
- Reverse qualification challenges the candidate using counterexamples, excluded cases, protected distinctions, and alternative explanations.

The reverse direction is not assumed to be an algebraic inverse of the forward computation. Its role is to test the limits of the claimed commonality and applicability.

A candidate is eligible for promotion only if hard constraints hold, required protected capabilities pass, the targeted improvement is supported by evidence, and unresolved risks are within the externally authorized policy. Unknown outcomes may require further observation rather than acceptance or rejection.

For noisy metrics, use repeated trials, paired comparisons and uncertainty estimates where appropriate. A single favorable result is insufficient to qualify a broadly applicable method.

## 8. Minimal sufficient evolution as a constrained search

Let $L_T$ be target residual loss, $L_P$ protected capability degradation, $C_E$ evaluation and evolution cost, and $C_S$ structural complexity introduced by a Delta. A candidate ranking objective is

$$J(\delta)=L_T(S')+\lambda_P L_P(S',S_v)+\lambda_E C_E(\delta)+\lambda_S C_S(\delta).$$

This objective is subordinate to hard constraints. In particular, an improvement on the target cannot compensate for violation of a protected hard contract. The weights, measurement units and budgets belong to Control CCC and are versioned. A no-change option and a reconstruction option should be retained when feasible.

The term minimal sufficient means the least costly qualified candidate found under a declared search policy, not a proof of globally minimal change. Search may be bounded, and a larger coordinated revision may outperform a sequence of small repairs.

## 9. Worked example: preserving an established curve family

Consider three synthetic curves sampled at equal time intervals. Their first differences are:

| Curve | Values | First differences |
|---|---|---|
| A | 0, 1, 2, 3 | 1, 1, 1 |
| B | 0, 2, 4, 6 | 2, 2, 2 |
| C | 0, 1, 3, 4 | 1, 2, 1 |

An existing method $M_0$ normalizes by endpoint range and represents monotone linear curves by the template $[0,1/3,2/3,1]$. A and B match exactly. C normalizes to $[0,1/4,3/4,1]$. Its maximum pointwise deviation from the template is $1/12\approx0.0833$.

Suppose the declared illustrative tolerance is 0.05 and a protected contract requires preservation of a known internal slope-change event. Internal RDI identifies competing explanations: a too-strict tolerance, a missing structural method, or incorrect dispatch applicability.

A controlled experiment compares the following alternatives:

| Candidate | Result on C | Protected event | Consequence |
|---|---|---|---|
| No change | Error 0.0833 | Not represented by template | Reject C under M0 |
| Raise tolerance to 0.10 | Numerical criterion passes | Still absent | Reject as insufficient |
| Replace template globally with C's normalized shape | Error 0 on C | Representable if explicitly encoded | A and B now deviate by 0.0833 |
| Add scoped method M1 | Error 0 on C | Retained in typed structure | A and B remain on M0 |

For the final candidate, M1 uses a three-segment representation with normalized increments $[1/4,1/2,1/4]$ and explicitly records both slope-change boundaries. Its dispatch rule distinguishes the linear family from the nonuniform increment family. The original method is preserved for A and B, while C becomes evidence for a candidate specialized family.

The example demonstrates why a branch can be preferable to a global replacement. It does not establish generalization: M1 fits its seed example exactly and must remain a candidate until independent positive and negative cases qualify the method and its dispatch rule. The numerical values and tolerance are illustrative, not empirical market findings.

## 10. Cross-plane Delta propagation

The example may require coordinated changes rather than a single method insertion:

- Object plane: retain the elementary segments and event boundaries for C.
- Knowledge plane: propose a distinct family or subfamily with explicit evidence.
- Method plane: register M1 and a candidate association with that family.
- Control plane: introduce scoped applicability and event-preservation constraints.
- Diagnostic plane: retain the failed tolerance-only experiment and the competing hypotheses.

Only the affected dependency closure is recomputed. Unaffected qualified objects retain their version references. If an inherited setting changes, descendants and cross-branch constraints must be checked before propagation terminates.

A staged update may preserve candidate evidence without activating the new method. Qualification status and active dispatch eligibility must remain separate. This permits the system to accumulate useful negative evidence even when no candidate repair is yet accepted.

## 11. Candidate evolution record

```yaml
evolution_record:
  id: EVO-014-001
  base_version: state-v17
  status: candidate
  residual_ref: R-curve-C-template-mismatch
  diagnostic_ref: DIAG-014-001
  operation: specialize_and_branch
  changed_objects:
    - plane: method
      id: M1
      action: create_candidate
    - plane: knowledge
      id: family-nonuniform-increments
      action: create_candidate
    - plane: control
      id: scope-M1
      action: create_candidate
  protected_contracts:
    - linear-family-template-accuracy
    - typed-event-preservation
    - causal-observation-availability
  evidence:
    positive: [synthetic-curve-C]
    negative: [tolerance-only-repair]
    regression: [synthetic-curve-A, synthetic-curve-B]
    independent_validation: pending
  propagation:
    dependency_snapshot: graph-v17
    affected_set: pending_resolution
  rollback:
    strategy: restore_versioned_snapshot
    snapshot_ref: state-v17
  promotion_authority: external-meta-control
  active_dispatch: false
```

This schema is illustrative. The executable protocol and field validation belong to SPEC-011; references in this example are local demonstration identifiers rather than existing experimental assets.

## 12. Candidate evolution algorithm

```text
EVOLVE(state, residual, budget):
    base = snapshot(state)
    hypotheses = InternalRDI(base, residual, budget)
    candidates = propose_deltas(hypotheses, base.control)
    include_no_change_and_reconstruction_when_feasible(candidates)
    qualified = []
    for delta in prioritize(candidates):
        if budget.exhausted(): break
        if not authorized(delta, base): continue
        impact = conservative_dependency_closure(base, delta)
        sandbox = apply_to_snapshot(base, delta)
        evidence = controlled_experiment(base, sandbox, impact, budget)
        result = two_ways_qualify(evidence, protected_contracts(base))
        archive_candidate_evidence(delta, result)
        if result == QUALIFIED:
            qualified.append((delta, impact, evidence))
    if qualified is empty:
        return unresolved_with_direction(hypotheses)
    selected = rank_under_control_policy(qualified)
    if not version_matches(state, base): return REBASE_REQUIRED
    if not promotion_authorized(selected): return CANDIDATE_ONLY
    atomically_publish(selected, expected_version=base.version)
    return new_version_and_evolution_record()
```

The pseudocode abstracts storage, scheduling and transaction implementation. An MVP can use a single writer, immutable snapshots and a deterministic replay harness. Distributed atomic publication is a later engineering problem.

## 13. Complexity, fallback and lifecycle management

With a complete adjacency index, dependency traversal costs $O(|V_I|+|E_I|)$ for the visited region. This is not the total evolution cost: candidate generation, numerical recomputation, regression testing and evidence qualification may dominate. The affected region may approach the entire system.

A local evolution policy should compare its accumulated cost with a reconstruction baseline. Repeated local patches may produce fragmentation, duplicated methods, unstable dispatch, or conflicting control inheritance. Periodic consolidation can be justified by measured maintenance cost and qualified equivalence, rather than by a presumption that fewer nodes are always better.

Retirement, archival and garbage collection require explicit retention policies. Historical evidence and version lineage should remain sufficient to reproduce relevant decisions. Preserving intelligence does not require retaining every transient candidate indefinitely.

## 14. From localized evolution to method learning proliferation

The evolution process itself generates new learning problems. A costly dependency traversal may motivate learning a better impact-localization method. Repeated regressions may motivate a better protected-test selection method. Frequent conflicting branches may motivate a better dispatch or consolidation method. Inadequate rollback may motivate improved Delta representation.

These are endogenous learning opportunities because they arise from the operation of the existing learning system rather than exclusively from an externally supplied task list.

A residual is not automatically a new method learning problem. It must be actionable, distinguishable from existing problems, evidence-supported and admitted under a resource budget. Qualified solutions may subsequently reinforce the system's learning capability through better localization, lower experiment cost, or improved qualification reliability.

The next two papers formalize proliferation and reinforcement separately. A growing number of branches or learning tasks alone is not evidence of improved intelligence.

## 15. MVP validation design

| Experiment | Comparison | Primary measurements |
|---|---|---|
| E1: Local repair | Full reconstruction vs dependency-local repair | Runtime, target residual, protected regressions |
| E2: Scoped branch | Global replacement vs specialization | Family accuracy, dispatch errors, complexity |
| E3: Propagation | Full recomputation vs dependency-aware update | Recomputed objects, consistency violations |
| E4: Rollback | Snapshot restoration vs replay/inverse Delta | State equivalence, recovery time, lineage completeness |
| E5: Fault interaction | Single-plane vs coordinated Delta | Qualification success, probe cost, residual interactions |
| E6: Lifecycle | Unbounded branching vs budgeted consolidation | Reuse, maintenance cost, unresolved residuals |
| E7: Reinforcement | Fixed evolution policy vs learned evolution methods | Later-task success, cost and regression rate |

Begin with synthetic curves and injected faults whose ground truth is known. Progress to chronological historical-market replay with frozen training and evaluation boundaries. Compare equivalent resource budgets and include failed or inconclusive experiments in reporting. No trading profitability claim follows from normalization or evolution accuracy.

## 16. Testable hypotheses

The following are proposed refinements of the program-level H09, H10 and H11 hypotheses; final registry identifiers should be reconciled before release.

- **H09-L1:** Dependency-local evolution reduces median recomputation cost relative to full reconstruction on sparse-impact updates while meeting the same protected contracts.
- **H09-L2:** Scoped branching reduces regressions relative to global replacement when distinct applicability regions are independently qualified.
- **H09-L3:** Versioned cross-plane publication and rollback reduce inconsistent active states under injected update failures.
- **H09-L4:** Dependency-aware qualification detects more affected-contract violations than qualification restricted to the edited node alone, at a measurable additional cost.
- **H10-L1:** Evolution residuals produce distinct actionable learning problems beyond those generated by a fixed initial decomposition.
- **H11-L1:** Qualified evolution and diagnostic methods improve subsequent learning outcomes under matched evaluation budgets.

Each hypothesis can fail. Dense dependencies, inaccurate scope classifiers, weak regression coverage, or excessive qualification overhead may eliminate the expected advantage. Report the conditions under which local evolution is inferior.

## 17. Open residuals and cross-domain relay

Open questions include how to infer missing dependencies, qualify semantic equivalence, maintain valid scopes under distribution shift, estimate the value of additional tests, and decide when to consolidate or reconstruct. A further question is how to distinguish genuine capability reinforcement from increased storage, search effort or benchmark familiarity.

The architecture is intended to support relay into trajectory channel intelligence, event-sequence analysis, SQL-oriented RDI, and general method learning systems. Transfer requires new domain contracts and validation; market-curve evidence does not automatically qualify another domain.

Relevant research connections include incremental computation, truth maintenance, software regression testing, dependency tracking, continual learning, versioned databases, and fault diagnosis. A systematic related-work comparison is reserved for the research registry; no priority or novelty claim over those fields is established here.

## 18. Related repository assets

- [Offline construction and online growth](MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md)
- [Internal RDI and cross-plane fault localization](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [Diagnostic method learning and controlled Delta experiments](MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [Endogenous method learning proliferation](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [Controlled proliferation and reinforcement](MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md)
- [SPEC-006 — Online localization and in-situ Delta protocol](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-011 — Localized method evolution and branching protocol](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [EX-011 — Localized revision and method branching lab](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md)
- [Claims and evidence](../research/CLAIMS-AND-EVIDENCE.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links to planned assets are provisional until repository assembly and release checks.

## 19. Conclusion

Localized evolution is the proposed bridge between acquired intelligence and sustained growing intelligence. Internal RDI provides direction, controlled experiments provide discriminating evidence, Control CCC defines the qualification and authorization boundaries, and CDE provides a reversible mechanism for integrating qualified changes. The system preserves what remains valid, revises what is demonstrably deficient, branches where distinct conditions justify distinct methods, and reconstructs when local evolution cannot safely satisfy its contracts.

The broader hypothesis is that the methods used to evolve intelligence can themselves become acquired intelligence, enabling subsequent learning to become more effective. That hypothesis requires independent validation and controlled resource comparisons.

> **Preserve qualified intelligence, localize new computation, evolve through reversible evidence-qualified deltas, and learn the methods that make future evolution more effective.**
