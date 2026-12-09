# Structural Claims Registry

## Market Curve Normalization and Method Learning Proliferation (MCN-MLP)

**Version:** v0.1.0  
**Date:** 2026-12-08  
**Registry generation:** G0  
**Status:** Specification-first research registry; finite synthetic evidence, open empirical hypotheses

## 1. Purpose

This registry is the identity and evolution layer of the research program. [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) is its companion evidence ledger. The registry identifies what is claimed, where it applies, what supports or challenges it, and which changes require requalification. It does not promote a claim merely because a paper, diagram, or executable example exists.

A claim is a versioned structural object, not an immutable sentence or a confidence score. Its scope, evidence, dependencies and unresolved obligations must remain inspectable. A narrow demonstrated proposition may coexist with a broad open hypothesis under the same canonical claim family.

## 2. Claim object and identity

Define a claim record as `K = (I,V,P,A,D,E+,E-,Q,R,U)`:

| Field | Meaning |
|---|---|
| I | Stable canonical identity, independent of wording |
| V | Immutable revision and registry generation |
| P | Proposition and observable acceptance criterion |
| A | Applicability, assumptions, excluded interpretations |
| D | Typed dependencies and pinned revisions |
| E+ | Supporting evidence references and scope |
| E- | Contrary evidence and counterexamples |
| Q | Qualification state, evaluator and decision record |
| R | Open residuals and next learning obligations |
| U | Authority, provenance and unresolved uncertainty |

C1–C8 and H01–H12 retain the identities established in the overview. Local subclaims use `C1-S01` style identifiers. Revisions use `C1-S01@1`; these are proposed registry identifiers, not new DOI identifiers. Evidence identity should include artifact revision, code hash, fixture identity, execution environment and evaluator. The existing ledger records replay provenance; this registry references it rather than duplicating hashes.

## 3. Qualification semantics

Evidence classes M, S, P, Q, A, H and X retain the ledger meanings: mathematical, synthetic computational, protocol simulation, qualitative, architectural, hypothesis and counterexample. They are not a numerical confidence ladder.

Lifecycle and epistemic status are separate. Lifecycle: DRAFT, ACTIVE, SUPERSEDED, RETIRED. Epistemic status: PROPOSED, SUPPORTED_IN_SCOPE, UNRESOLVED, CONTRADICTED_IN_SCOPE. A record can be ACTIVE and UNRESOLVED. A counterexample to a universal statement does not refute a narrower conditional proposition. UNKNOWN is not PASS. A test replay does not prove generalization. All canonical claims below are ACTIVE at revision 1; their broad empirical interpretations remain unresolved.

## 4. Canonical claim records

### 4.1 C1@1 — Joint learning of CCC Curves and generation methods

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** M/S/A.
- **Applicability:** Declared X/Y framing, retained fitted state, fixed candidate transformations and shared support.
- **Narrow evidence:** Fixed candidate transformations recover authored common curves; shape and domain counterexamples remain.
- **Counterevidence / boundary:** Conditional inverse and synthetic recovery; zero baseline and timing/amplitude differences constrain applicability.
- **Architectural dependencies:** None within C1–C8 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-001](../specs/SPEC-001-Market-Curve-and-Observation-Data-Model.md), [SPEC-002](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md), [SPEC-003](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md), [SPEC-007](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md).
- **Evidence references:** [EX-001](../examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md), [EX-002](../examples/EX-002-Independent-X-Y-Framing-Lab.md), [EX-005](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md), [EX-007](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md).
- **Hypotheses:** H01 H02 H05.
- **Open residual:** Learned method discovery and held-out population advantage remain untested.
- **Next qualification obligation:** Discover methods on unseen populations; compare fixed normalization and alignment baselines.

### 4.2 C2@1 — Elementary CCC and bottom-up multi-granularity composition

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** M/S/X/A.
- **Applicability:** Ordered elementary intervals, fixed whole-support predicates and piecewise-linear fixtures.
- **Narrow evidence:** Whole-support checks reject pairwise chaining; dynamic programming provides a finite minimum-block baseline.
- **Counterevidence / boundary:** Adjacent similarity is not transitive; greedy minimum spread can produce three blocks instead of two.
- **Architectural dependencies:** C1 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-003](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md), [SPEC-004](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md), [SPEC-005](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md).
- **Evidence references:** [EX-003](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md), [EX-004](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md), [EX-005](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md).
- **Hypotheses:** H02 H03.
- **Open residual:** No general efficiency or optimality claim for greedy composition.
- **Next qualification obligation:** Compare fidelity and cost with top-down segmentation and dynamic programming.

### 4.3 C3@1 — Offline bottom-up and online top-down growth with delta propagation

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** S/A.
- **Applicability:** Fixed prefix, frozen frame, fixed controls and deterministic append policy.
- **Narrow evidence:** Fixed-frame append replay agrees with deterministic rebuild on authored fixtures.
- **Counterevidence / boundary:** Duration scaling can change earlier coordinates; arbitrary revisions require conservative impact discovery.
- **Architectural dependencies:** C1, C2 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-005](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md), [SPEC-006](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md).
- **Evidence references:** [EX-006](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md).
- **Hypotheses:** H04.
- **Open residual:** Arbitrary corrections, cross-plane atomicity and update speed are not established.
- **Next qualification obligation:** Test late arrivals, revisions, dependency completeness and actual update cost.

### 4.4 C4@1 — Control CCC, hierarchical settings and control closure

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** M/S/A.
- **Applicability:** Finite settings domains, declared scope, explicit constraints and external meta-control.
- **Narrow evidence:** Scoped settings preserve protected behavior; finite constraint filtering retains exact feasible pairs.
- **Counterevidence / boundary:** Feasibility does not imply task qualification; candidate reduction is not runtime reduction.
- **Architectural dependencies:** None within C1–C8 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-008](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md), [SPEC-009](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md).
- **Evidence references:** [EX-008](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md), [EX-009](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md).
- **Hypotheses:** H06 H07.
- **Open residual:** Autonomous scope discovery and superiority to mature configuration tools remain open.
- **Next qualification obligation:** Compare mature constraint solvers and configuration search; test scope discovery.

### 4.5 C5@1 — Internal RDI and diagnostic method learning

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** S/P/A.
- **Applicability:** Trusted trace, injected faults, declared metric and controlled replay.
- **Narrow evidence:** Injected faults distinguish numerical error, acceptance error, stale data and genuine difference.
- **Counterevidence / boundary:** Correcting stale evidence may increase residual; threshold relaxation may change acceptance only.
- **Architectural dependencies:** C1, C4 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-010](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md).
- **Evidence references:** [EX-010](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md), [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md).
- **Hypotheses:** H08.
- **Open residual:** Unknown and interacting faults and learned diagnostic selection remain open.
- **Next qualification obligation:** Blind fault localization, interacting faults, missing traces and causal alternatives.

### 4.6 C6@1 — RDI-guided localized CDE evolution

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** S/A.
- **Applicability:** Immutable finite snapshots, explicit applicability and protected regression fixtures.
- **Narrow evidence:** Scoped family branching preserves authored protected cases; immutable snapshots demonstrate logical preservation.
- **Counterevidence / boundary:** Local branch may introduce ambiguity; unknown dependencies can require broad reconstruction.
- **Architectural dependencies:** C3, C4, C5 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-006](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md), [SPEC-011](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md).
- **Evidence references:** [EX-011](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md).
- **Hypotheses:** H09.
- **Open residual:** No persistent transactional CDE, general impact completeness or lifecycle advantage established.
- **Next qualification obligation:** Persistent atomic CDE, concurrency, impact completeness and lifecycle cost.

### 4.7 C7@1 — Endogenous method learning proliferation and reinforcement

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** P/S/Q/H.
- **Applicability:** Finite trigger admission, canonical identities, authored proposals and bounded resources.
- **Narrow evidence:** Finite trigger admission, deduplication and authored classifier reuse demonstrated; qualitative research case motivates hypothesis.
- **Counterevidence / boundary:** Duplicate proposals do not count twice; authored classifier reuse is not L4 reinforcement.
- **Architectural dependencies:** C5, C6 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-010](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md), [SPEC-011](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md), [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md).
- **Evidence references:** [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md), [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md).
- **Hypotheses:** H10 H11.
- **Open residual:** Autonomous discovery and independent learning capability reinforcement not established.
- **Next qualification obligation:** Discover endogenous problems prospectively and test later learning under matched resources.

### 4.8 C8@1 — LLMs as potential pioneers of implicit proliferation

- **Lifecycle:** ACTIVE. **Broad claim status:** UNRESOLVED.
- **Evidence classes:** P/Q/H.
- **Applicability:** Observable LLM proposal behavior and explicit SI receiver contracts.
- **Narrow evidence:** Mock proposal receiver and feedback interfaces demonstrate feasibility of integration.
- **Counterevidence / boundary:** Mock feedback is not a live LLM effect; behavior does not identify neural mechanisms.
- **Architectural dependencies:** C7 (design dependencies, not logical entailment).
- **Contracts:** [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md).
- **Evidence references:** [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md).
- **Hypotheses:** H12.
- **Open residual:** No live LLM experiment, parameter change or internal neural mechanism established.
- **Next qualification obligation:** Live frozen-model comparisons, persistence ablations and independent evaluation.

## 5. Narrow claim registry

The following records are deliberately smaller than their parent claims. Support applies only to the stated conditions. No record certifies a production implementation.

| ID | Proposition and scope | Evidence | Status | Invalid extrapolation |
|---|---|---|---|---|
| C1-S01 | Positive baseline and duration framing is invertible on retained sampled coordinates with fitted state | M; EX-002 | SUPPORTED_IN_SCOPE | All semantic information is preserved |
| C1-S02 | Fixed candidate relative framing recovers authored A/B/D common curve | S; EX-001 | SUPPORTED_IN_SCOPE | Autonomous formula discovery |
| C2-S01 | Whole-support slope spread can fail despite passing adjacent pairs | M/X; EX-003 | SUPPORTED_IN_SCOPE | Pairwise similarity is transitive |
| C2-S02 | Fixed interval DP minimizes block count; greedy can be suboptimal | M/X; EX-004 | SUPPORTED_IN_SCOPE | All objectives or runtimes are optimal |
| C2-S03 | Certified approximation bounds support safe coarse screening under a common metric | M; EX-005 | SUPPORTED_IN_SCOPE | Arbitrary coarse matches certify fine matches |
| C3-S01 | Fixed-frame append frontier matches deterministic replay | M/S; EX-006 | SUPPORTED_IN_SCOPE | Arbitrary correction locality or speedup |
| C4-S01 | Scoped setting revision preserves authored protected fixtures | S; EX-008 | SUPPORTED_IN_SCOPE | Autonomous scope learning |
| C4-S02 | Declared finite constraint filtering retains exactly seven feasible pairs of fifteen | M/S; EX-009 | SUPPORTED_IN_SCOPE | Solver superiority |
| C5-S01 | Controlled replay distinguishes injected numerical and acceptance faults | S; EX-010 | SUPPORTED_IN_SCOPE | General causal diagnosis |
| C6-S01 | Scoped branch preserves three protected fixtures where global replacement fails | S; EX-011 | SUPPORTED_IN_SCOPE | Universal superiority of local change |
| C7-S01 | Finite admission deduplicates authored triggers and respects budget | P; EX-012/013 | SUPPORTED_IN_SCOPE | Autonomous discovery |
| C7-S02 | Authored D@1 passes finite qualification and later invocation fixtures | S; EX-012/013 | SUPPORTED_IN_SCOPE | Independent L4 reinforcement |
| C7-S03 | Newly acquired methods improve subsequent independent learning | H; H11 | UNRESOLVED | Guaranteed recursive improvement |
| C8-S01 | Mock proposer and SI receiver exchange bounded proposals | P; EX-013 | SUPPORTED_IN_SCOPE | Live LLM effect |
| C8-S02 | LLMs possess transferable implicit meta-method capabilities | H; H12 | UNRESOLVED | Proven neural mechanism |

## 6. Hypothesis registry

All twelve hypotheses remain open as general comparative research propositions. Finite examples inform experimental design but do not close them.

| ID | Canonical hypothesis and evaluation direction |
|---|---|
| H01 | Learnable X-Y framing improves structural recovery under admissible transformations; measure recovery and information loss. |
| H02 | CCC-encoded structural sentences improve cross-curve alignment; compare with numerical representations under matched budgets. |
| H03 | Bottom-up composition reduces construction cost at comparable structural fidelity; compare with recursive top-down methods. |
| H04 | Hybrid offline-online growth reduces update cost at comparable quality; compare with full reconstruction. |
| H05 | Joint CCC-method learning improves reuse on held-out curve groups; compare with fixed normalization pipelines. |
| H06 | Hierarchical Control CCC reduces unsuccessful settings trials; compare with independent and established configuration search. |
| H07 | Control closure reduces infeasible configurations without eliminating required valid configurations. |
| H08 | Internal RDI improves diagnostic localization under known injected faults and ambiguous residuals. |
| H09 | Localized evolution reduces modification cost and regression loss relative to broader revision where locality is appropriate. |
| H10 | Method learning generates distinct, actionable new learning problems beyond fixed task decomposition. |
| H11 | Newly qualified methods improve later learning performance on independent tasks under matched resources. |
| H12 | LLM-assisted inference produces useful learning triggers, and explicit SI organization improves their qualification and reuse. |

## 7. Dependency and evidence organization

The architectural dependency graph in Section 4 is a proposed acyclic view for G0. It is not a proof graph. Evidence can be shared by several claims without becoming independent evidence. Hypotheses can test several claims; a failed hypothesis does not automatically invalidate every related architectural contract. Distinguish REQUIRES_CONTRACT, SUPPORTS, CHALLENGES, TESTS, REFINES and SUPERSEDES edges. Only explicit requalification dependencies participate in mandatory impact propagation. A projected research association graph may contain cycles; immutable revision lineage must not.

For a changed evidence item or claim revision W, compute the conservative impact set `W union Reachable_G(W)` along declared requalification edges. Incomplete dependency information requires expanded review or deferral. Impact means review required, not automatic refutation.

## 8. Internal RDI and Two-Ways CCC qualification

A contradiction, missing trace, changed metric, failed reproduction or scope mismatch initiates a diagnostic residual. First localize the affected claim family, evidence and dependent records; then inspect exact assumptions, fixture, evaluator and alternative explanations. Separate incorrect claims from missing evidence, insufficient scope, and inaccessible evidence.

Forward qualification asks whether the proposition predicts the observed result within its declared contract. Reverse qualification actively seeks admissible counterexamples and protected regressions. Neither direction alone establishes a general claim. Record the evaluator independently of the candidate author where possible. Freeze criteria before evaluation; a changed criterion requires a new version and replay. Preserve negative evidence even when a narrower claim survives.

## 9. CDE evolution contract

Allowed operations: EXTEND (add evidence), REVISE (correct proposition), SPECIALIZE (narrow scope), BRANCH (distinct applicability), COMPLETE (add missing record), INVALIDATE (withdraw support), RETIRE (end active use). Each delta records base generation, read/write set, reason, evidence, affected dependencies, proposed state, reviewer and rollback target. Publication is conditional on identity uniqueness, evidence resolution, scope consistency, authority and independent qualification. A rollback restores a logical registry view; it does not erase evidence or reverse external actions.

A failed reproduction must remain recorded. An unresolved claim must not become supported merely because its author approves it. External meta-control governs publication; a learned control method cannot waive its own qualification.

## 10. Illustrative machine-readable record

```yaml
claim_id: C2-S01
revision: 1
registry_generation: G0
lifecycle: ACTIVE
qualification: SUPPORTED_IN_SCOPE
proposition: Adjacent qualified pairs need not form a qualified union.
applicability:
  slopes: [1.0, 1.2, 1.4]
  max_spread: 0.25
  metric: whole_support_slope_spread
parent: C2@1
supporting_evidence: [EX-003, EX-004]
contrary_to: [unrestricted_pairwise_transitivity]
open_residual: Generalize qualification to other structural predicates.
publication_authority: external_reviewer
```

This YAML is illustrative, not a deployed registry schema. A production record must resolve evidence to immutable artifact revisions and evaluator identities.

## 11. Executable registry evolution fixture

The following standard-library example checks immutable revisions, dependency impact, scope-sensitive qualification and preservation of contrary evidence. It is an authored protocol fixture, not a learned evaluator or persistent transaction system.

```python
from dataclasses import dataclass, replace

@dataclass(frozen=True)
class Claim:
    id: str
    revision: int
    status: str
    evidence: tuple
    contrary: tuple = ()

base = (Claim('C2-S01', 1, 'SUPPORTED_IN_SCOPE', ('EX-003',)),
        Claim('C3-S01', 1, 'SUPPORTED_IN_SCOPE', ('EX-006',)),
        Claim('C7-S03', 1, 'UNRESOLVED', ()))
edges = {'EX-003': {'C2-S01'}, 'C2-S01': {'C3-S01'}}

def impact(seed):
    seen = set(seed)
    todo = list(seed)
    while todo:
        for node in edges.get(todo.pop(), ()):
            if node not in seen:
                seen.add(node)
                todo.append(node)
    return seen

def publish(registry, candidate, authorized, independently_checked):
    old = next(c for c in registry if c.id == candidate.id)
    if not authorized or not independently_checked:
        return registry
    if candidate.revision != old.revision + 1:
        return registry
    if not set(old.contrary) <= set(candidate.contrary):
        return registry
    return tuple(candidate if c.id == candidate.id else c for c in registry)

assert impact({'EX-003'}) == {'EX-003', 'C2-S01', 'C3-S01'}
# New evidence requires review; it does not automatically refute dependents.
revision = replace(base[0], revision=2, contrary=('X-NEW',),
                   status='UNRESOLVED')
assert publish(base, revision, False, True) == base
assert publish(base, revision, True, False) == base
updated = publish(base, revision, True, True)
assert updated[0].revision == 2 and base[0].revision == 1
assert updated[1:] == base[1:]
erase = replace(updated[0], revision=3, contrary=())
assert publish(updated, erase, True, True) == updated
assert updated[2].status == 'UNRESOLVED'
print('Registry fixture: all assertions passed')
```

The authorization and independent-check flags are supplied by the fixture. They do not implement authentication, scientific evaluation, or atomic storage. The unchanged dependent record is pending review in the external impact set; it is not automatically requalified. Production dispatch must consult that pending-review state.

## 12. Proliferation and research relay

A claim residual may generate a new learning obligation only when it has evidence, a distinct identity, a bounded test and an acceptance contract. Link duplicates to existing obligations while preserving contribution provenance. The registry may record L1 problem admission, L2 qualified acquisition, L3 actual reuse and L4 independent reinforcement separately. No count of claims, papers, descendants or successful replays substitutes for L4 evidence.

Relay packets should include the pinned registry generation, relevant evidence, failed approaches, applicability, executable fixtures, pending reviews and next experiment. Human–AI research observations are qualitative until independently evaluated. A DOI release preserves a snapshot, not a certification of scientific novelty.

## 13. Implementation and release checklist

1. Resolve stable identities and evidence hashes against the release snapshot.
2. Validate typed edges, scope contracts and immutable revision lineage.
3. Replay fixtures and record environment and results.
4. Preserve counterexamples and explicitly mark pending reviews.
5. Implement transactional publication and independent authorization before operational use.
6. Compare prospective methods against mature baselines under matched budgets.
7. Evaluate L4 separately on independent subsequent learning tasks.

The current registry is a Markdown research artifact. It is not a database, a security boundary, a complete formal proof system, or evidence of ASI. The companion ledger supplies prior replay results; this document does not claim a new replay of all repository experiments.

## 14. Research principle

> Preserve the identity and evidence of acquired intelligence, localize changes to its claims, and let independently qualified evidence govern every evolution of the registry.
