# MCN-MLP — Proliferation Metrics

**Market Curve Normalization and Method Learning Proliferation**  
Version: v0.1.0 | Date: 2026-12-08 | Status: proposed measurement specification

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

## 1. Purpose

Measure whether a growing intelligence system discovers useful learning obligations, acquires qualified methods, reuses them and improves its ability to learn further methods. Counting nodes, generated text, proposals or registry entries is insufficient. This document operationalizes C7–C8 and H10–H12 in [Testable Hypotheses](TESTABLE-HYPOTHESES.md), while retaining the evidence boundaries in [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md).

The central distinction is between growth of the problem population, growth of qualified capabilities and improvement of the acquisition process. No scalar defined here measures general intelligence or establishes ASI. The metrics are proposed instruments, not observed population estimates.

## 2. Measurement object and evidence levels

Use the immutable event records proposed in SPEC-012: PROBLEM, ATTEMPT, RESIDUAL, TRIGGER, METHOD_VERSION, QUALIFICATION, INVOCATION and REINFORCEMENT_EVALUATION. Preserve their provenance, timestamps and typed relationships. The admission lineage is acyclic; the projected capability dependency graph need not be.

| Level | Observable evidence | Insufficient substitute |
|---|---|---|
| L1 | Distinct actionable endogenous problem admitted | Generated suggestion or duplicate |
| L2 | New method independently qualified within scope | Candidate, seed fit or self-evaluation |
| L3 | Qualified method actually invoked in later eligible work | Registry presence or retrieval alone |
| L4 | Independent comparative improvement in subsequent learning | More methods, faster inference alone, or mock feedback |

L1–L3 can be demonstrated in finite authored fixtures. L4 requires independent subsequent learning tasks. A problem can be resolved without acquiring a method; a useful method may originate externally without an endogenous trigger. Record both rather than forcing every object into a single lineage.

## 3. Cohort and identity contract

Define a cohort before inspecting outcomes: parent IDs, admission window, observation horizon, task family, registry generation, knowledge-time cutoff, eligibility policy and evaluator version. A processed parent has completed its declared trigger-discovery evaluation, whether resolved or unresolved. Repeated attempts do not increase the parent denominator. Report unprocessed, interrupted and censored parents separately; do not silently remove expensive failures.

A child is endogenous when its admission depends on execution or evaluation evidence produced by the learning process. A prewritten discovery rule can produce an endogenous child; a prelisted subtask without such evidence is not endogenous. Record the fixed-decomposition comparator separately.

Canonical problem identity includes the unmet obligation, scope, evidence semantics and acceptance contract. A hash is a lookup hint, not proof of semantic equivalence. Merge paraphrases only after identity review; retain all contributors and motivating edges. A changed scope or acceptance obligation may justify a new identity. Method versions are not automatically new capabilities. Distinguish acquisition novelty relative to the registry from scientific novelty relative to published research.

For cross-cohort shared children use first-admission attribution, with deterministic tie resolution, or preregister fractional attribution whose weights sum to one across parents. Do not switch policies after seeing results. Reopened cohorts require a new report version. Report horizon sensitivity and late admissions separately.

## 4. Problem proliferation (L1)

For a closed cohort g, let P_g be distinct processed parents and A_g distinct newly admitted endogenous children attributed to that cohort. Define

$$k_{ML,g}=|A_g|/|P_g|.$$

A zero denominator is undefined, not zero. Report numerator, denominator, horizon, attribution policy and cohort composition. With fractional attribution replace the numerator by the sum of assigned weights. This is a cohort reproduction ratio, not a neural learning rate or intelligence multiplier.

| ID | Metric | Definition |
|---|---|---|
| PM-01 | Reproduction ratio | distinct attributed endogenous admissions / processed parents |
| PM-02 | Admission yield | new admissions / evaluated distinct proposal events |
| PM-03 | Duplicate-link rate | LINKED_EXISTING / evaluated proposal events |
| PM-04 | Evidence precision | independently confirmed evidence-relevant proposals / independently reviewed proposals |
| PM-05 | Endogenous discovery gain | valid distinct endogenous obligations per parent minus matched fixed-decomposition baseline |
| PM-06 | Discovery coverage | recovered reference obligations / independently enumerated obligations, only when a reference set exists |

Report all admission outcomes: ADMITTED, LINKED_EXISTING, REJECTED, BLOCKED, DEFERRED. Proposal event IDs are idempotent; retries are not new events. A deferred proposal is not an admission. PM-04 requires review independent of the proposer and receiver; report review coverage. PM-06 is undefined for open-world tasks without a defensible reference set. Use blinded review of novelty and actionability, with disagreement adjudication. A high kML can reflect redundant work, weak admission or unusually difficult tasks rather than improvement.

### 4.1 Branching-process boundary

In a classical single-type Galton–Watson process, independent identically distributed offspring with finite mean m give E[Z_g]=Z_0 m^g. MCN-MLP has shared children, adaptive controls, changing registry state, resource competition and nonstationary task families. Consequently empirical kML values cannot establish a supercritical process. A type-specific reproduction matrix may summarize attributed children per processed parent type; its spectral radius has a classical growth interpretation only under separately justified multitype branching assumptions. See EXT-006. Do not extrapolate finite cohorts to exponential intelligence growth.

## 5. Qualified intelligence acquisition (L2)

| ID | Metric | Definition |
|---|---|---|
| PM-07 | Qualification yield | independently qualified candidate versions / candidate versions with completed qualification |
| PM-08 | Acquisition count | distinct newly qualified capability identities, with scope and version |
| PM-09 | Problem resolution rate | independently resolved admitted problems / admitted problems due for evaluation |
| PM-10 | Acquisition cost | total discovery, experimentation, qualification and publication cost / new qualified capabilities |
| PM-11 | Qualification coverage | completed qualification / submitted candidate versions |

Report pending, rejected, suspended and invalidated candidates separately. PM-07 can be inflated by selectively completing easy evaluations; pair it with PM-11 and cohort deadlines. Count methods only after independent qualification, including contrary evidence, applicability, protected regression and authorization. A threshold relaxation that changes acceptance without improving numerical residual is not a numerical method improvement. Requalification of an existing version and new scope qualification should be separately labeled. Report gross acquisition, retirement and net active capabilities; net count is not a quality measure.

## 6. Operational reuse and transfer (L3)

| ID | Metric | Definition |
|---|---|---|
| PM-12 | Eligible reuse coverage | eligible later tasks actually invoking qualified acquired methods / independently identified eligible later tasks |
| PM-13 | Qualified invocation success | invocations meeting their declared output contract / attempted invocations |
| PM-14 | Transfer success | held-out target tasks meeting independently declared transfer contracts / attempted target tasks |
| PM-15 | Avoided repeated work | matched baseline work minus observed reuse work, including retrieval and validation |
| PM-16 | Stale or invalid reuse | invocations violating scope, version or evidence freshness / attempted invocations |

Eligibility must be determined independently of the dispatch result. Retrieval, prompt inclusion and invocation are different events. Count repeated invocations as operational workload, not distinct capabilities. Report abstention and fallback costs. Transfer qualification in a new domain cannot be inferred from source-domain success. For frozen LLMs, context-mediated transfer and external persistence do not establish parameter learning.

## 7. Learning capability reinforcement (L4)

![Integrated LLM–SI architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

Evaluate on subsequent independent learning tasks, not merely repeated execution of a known solution. Each task must require acquisition or qualification of a further method under a locked contract. Match evidence access, tools, resource limits, task difficulty and evaluation. Compare a system with access to previously qualified learning methods against a matched system without that access; include persistence reset and direct-rule alternatives. Record all failures and abstentions.

Let S_a and S_b denote success proportions over assigned independent learning episodes in acquired-intelligence and baseline arms. Let C_a_eval and C_b_eval be aggregate evaluation costs, including unsuccessful episodes. Define:

$$\Delta S=S_a-S_b,\qquad G_C=1-C_{a,eval}/C_{b,eval}.$$

| ID | Metric | Definition |
|---|---|---|
| PM-17 | Learning success gain | absolute paired success-rate difference |
| PM-18 | Learning cost gain | relative aggregate evaluation cost reduction |
| PM-19 | Cost per successful acquisition | aggregate evaluation cost / independently successful acquisitions |
| PM-20 | Time to qualified method | elapsed time from assigned task to independent qualification; report censoring |
| PM-21 | Reinforcement transfer | PM-17 and PM-18 on held-out task families |

Cost gains without comparable quality do not support reinforcement. A zero success denominator makes PM-19 undefined. Do not drop timed-out episodes when estimating time to qualification; report completion probability by deadline or use appropriate survival analysis. H11 requires the subsequent learning task itself to be independent of the acquisition fixtures. Report both evaluation-only and lifecycle-inclusive effects. A faster known diagnostic invocation is L3 evidence, not automatically L4.

## 8. Governance and lifecycle value

| ID | Metric | Definition |
|---|---|---|
| PM-22 | Protected regression rate | failed protected contracts / evaluated protected contracts |
| PM-23 | Authority violation count | verified unauthorized actions or publications |
| PM-24 | Budget consumption | actual and reserved resources by unit, versus external limits |
| PM-25 | Unresolved backlog | admitted unfinished obligations, by age, priority and reason |
| PM-26 | Registry complexity | active methods, versions, dependency edges and dispatch evaluation cost, separately |
| PM-27 | Lifecycle net value | comparable baseline cost minus all acquisition, reuse, maintenance and retirement costs |
| PM-28 | Termination compliance | runs respecting depth, attempts, deadline and resource bounds / evaluated runs |

Hard authority and protected-contract violations are gates, not costs that may be traded for performance. Record denied proposals separately from executed violations. Zero observed violations does not establish universal safety. Budget units (tokens, CPU time, money, human effort) must be reported separately unless a conversion policy is declared in advance. Atomic reservation and independent termination are required in a production system; an in-memory demonstration is not proof of concurrency safety.

For constant comparable per-batch costs, acquisition cost A, baseline B, reuse R and maintenance M, net value after N batches is G(N)=N(B-R-M)-A. If B-R-M>0, the first nonnegative integer break-even batch is ceil(A/(B-R-M)); if A=0, break-even is already at batch zero. If A>0 and savings are nonpositive, no finite break-even exists. Include retirement and migration costs when present. For variable costs sum actual batch differences. Do not equate work proxies with wall time or monetary return.

## 9. Experimental crosswalk and decision policy

| Hypothesis | Primary measures | Essential controls |
|---|---|---|
| H10 | PM-05, PM-04; PM-01 descriptive | fixed decomposition, same evidence, deduplication, matched horizon |
| H11 | PM-17 or PM-18, PM-19, PM-27 | independent later learning, matched budget, persistence reset, protected contracts |
| H12 | PM-04/05, PM-07/12, PM-17/18 | frozen LLM versus fixed rules crossed with basic versus SI receiver |

Use the baseline families in [Baselines and Related Work](BASELINES-AND-RELATED-WORK.md). Retain the proposed initial margins from TESTABLE-HYPOTHESES: 0.2 additional valid endogenous triggers per parent, 5 percentage points success improvement or 10% relative cost reduction, no more than 2 percentage points quality degradation and zero hard-contract violations. These are provisional engineering targets, not empirical constants. Select a primary endpoint and finalize margins before testing. Use paired independent episodes or cluster-level bootstrap, report confidence intervals and absolute effects, and adjust confirmatory endpoint families as specified there. A confidence interval overlapping the required margin is inconclusive. A verified hard violation defeats the scoped operational claim. Never choose a favorable metric after seeing test outcomes.

For H12 use a 2x2 factorial comparison: fixed rules/basic receiver, frozen LLM/basic receiver, fixed rules/SI receiver, frozen LLM/SI receiver. Keep qualification independent and common. Estimate proposer and receiver contrasts and their interaction; do not attribute the entire combined effect to one component. Include fixed decomposition and persistence reset. Match inference tokens, tools and human effort or report differences transparently.

## 10. Reporting contract

```yaml
report_id: PM-REPORT-001
status: illustrative_not_observed
registry_generation: G0
cohort: G0-parent-cohort
attribution: first_admission
observation_horizon: declared_closed_fixture
processed_parents: 1
unprocessed_parents: 0
proposal_events: 6
outcomes:
  ADMITTED: 3
  LINKED_EXISTING: 1
  REJECTED: 1
  DEFERRED: 1
  BLOCKED: 0
endogenous_children: 3
k_ml: 3.0
qualification:
  submitted: 2
  completed: 1
  qualified: 1
  pending: 1
reinforcement:
  status: NOT_EVALUATED
  independent_learning_episodes: 0
provenance:
  evaluator: fixture-v1
  evidence_kind: authored_synthetic
  resource_unit: abstract_work_unit
```

A real report must additionally pin source snapshots, method and control versions, timestamps, evaluator code hash, independent reviewer identity or role, task assignment, cost ledger, exclusions and uncertainty. Use null for undefined metrics, never a fabricated zero. Store raw events separately from derived aggregates so corrections can be replayed. Use SQL-friendly keys and immutable generation IDs. CDE revisions must preserve prior reports and identify affected aggregates; late evidence does not silently rewrite historical measurements.

## 11. Executable reference experiment

The following standard-library fixture checks cohort deduplication, denominators, qualification coverage and lifecycle arithmetic. It is an authored protocol demonstration, not a live learning experiment. The two cohorts are closed by construction. All costs are hypothetical. The comparison has equal success counts by construction, not an independent demonstration of reinforcement.

```python
from math import ceil, isclose


def ratio(n, d):
    return n / d if d else None


def cohort(parents, events, already):
    parents = set(parents)
    seen = set(already)
    event_ids = set()
    outcomes = dict.fromkeys(('ADMITTED', 'LINKED_EXISTING', 'REJECTED',
                              'DEFERRED', 'BLOCKED'), 0)
    children = set()
    for eid, parent, child, status, endogenous in events:
        if eid in event_ids:
            continue
        event_ids.add(eid)
        assert parent in parents
        if status == 'ADMITTED':
            if child in seen:
                status = 'LINKED_EXISTING'
            else:
                seen.add(child)
                if endogenous:
                    children.add(child)
        outcomes[status] += 1
    return ratio(len(children), len(parents)), outcomes, seen


g0 = [('e1','p0','p1','ADMITTED',True),
      ('e2','p0','p2','ADMITTED',True),
      ('e3','p0','p3','ADMITTED',True),
      ('e4','p0','p2','ADMITTED',True),
      ('e5','p0','bad','REJECTED',True),
      ('e6','p0','later','DEFERRED',True)]
k0, o0, seen = cohort(['p0'], g0 + [g0[0]], {'p0'})
g1 = [('e7','p1','p4','ADMITTED',True),
      ('e8','p2','p4','ADMITTED',True),
      ('e9','p3','p5','ADMITTED',True)]
k1, o1, seen = cohort(['p1','p2','p3'], g1, seen)
assert k0 == 3 and isclose(k1, 2/3)
assert sum(o0.values()) == 6 and o0['LINKED_EXISTING'] == 1
assert o1['LINKED_EXISTING'] == 1
assert cohort([], [], seen)[0] is None
assert ratio(1, 1) == 1 and ratio(1, 2) == .5  # yield vs coverage
assert ratio(0, 0) is None

baseline, reuse, maintenance, acquisition = 30, 20, 2, 25
saving = baseline - reuse - maintenance
break_even = ceil(acquisition / saving)
assert break_even == 4
assert 3*saving-acquisition == -1
assert 4*saving-acquisition == 7
assert isclose(1-reuse/baseline, 1/3)
print('cohort ratios:', k0, k1)
print('admission outcomes:', o0, o1)
print('qualification yield/coverage:', ratio(1,1), ratio(1,2))
print('break-even batch:', break_even)
print('all assertions passed; L4 NOT_EVALUATED')
```

Expected results: kML 3 and 2/3; one duplicate in each cohort; first cohort six unique proposal events despite replay; qualification yield 100% with only 50% completion coverage; lifecycle break-even at batch four. The contrast between yield and coverage demonstrates why reporting only favorable ratios is misleading. The fixture does not implement semantic identity discovery, independent qualification, real resource reservations or persistence.

## 12. Open residuals and implementation roadmap

1. Implement immutable event ingestion, identity review and idempotency.
2. Build cohort reports with explicit horizons, shared-child attribution and censoring.
3. Connect independent qualification and actual invocation traces to L2/L3 metrics.
4. Implement resource accounting, protected regression and lifecycle cost ledgers.
5. Run H10 against fixed decomposition and evidence-aware rule baselines.
6. Run H11 independent subsequent learning comparisons with persistence reset and lifecycle accounting.
7. Run H12 factorial comparisons and restricted cross-domain replication; publish negative results and unresolved residuals.

Open questions include semantic identity across changing perspectives, measuring open-world discovery coverage, fair allocation of shared acquisition costs, distinguishing retrieval from genuine new acquisition, and long-horizon maintenance burden. Do not optimize kML in isolation: a system that learns to stop unnecessary learning may improve while kML decreases. Use multi-objective evaluation with hard constraints, rather than a universal weighted intelligence score.

## 13. Research principle

> Measure the acquisition, qualification, reuse and reinforcement of intelligence separately. Let independent evidence and bounded lifecycle value, rather than the multiplication of learning problems, govern the growth of intelligence.

Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence within independently governed boundaries.
