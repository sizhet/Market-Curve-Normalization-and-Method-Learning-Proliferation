# EXT-006 — Method Learning Proliferation and Branching Process Analogy

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Research extension; mathematical analogy and proposed validation framework

![Endogenous method learning proliferation](../figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

## Abstract

A method-learning episode can expose previously unspecified computational obligations: missing representations, inadequate control settings, ambiguous dispatch, insufficient qualification, or defective diagnostic procedures. These obligations can become new method-learning problems. Their solutions may subsequently improve both task execution and the process of learning methods. This extension investigates branching processes as a mathematical analogy for this phenomenon. It distinguishes problem proliferation, qualified method acquisition, operational reuse, and learning capability reinforcement. It proposes evidence-linked trigger graphs, cohort-based reproduction metrics, multi-type models, resource-bounded admission, and controlled experiments. Classical branching-process results are presented as conditional reference models, not as established laws of intelligence growth. An executable synthetic experiment illustrates the distinction between proposal counts, admitted problems, and independently qualified methods. The central research question is whether qualified intelligence can generate and reinforce further qualified intelligence at sustainable lifecycle cost.

## 1. Motivation and origin

The MCN-MLP investigation began with a concrete normalization problem. Learning a common CCC curve and its generation method led to questions about X-Y framing, elementary CCC construction, composition scheduling, control closure, internal RDI, and localized evolution. Each question exposed further computational obligations.

This is a qualitative human–AI research case, not evidence of autonomous machine learning. Nevertheless, it motivates a testable architectural hypothesis: the execution and qualification of one learning process can supply evidence for another learning process whose objective was not fully specified before execution.

The analogy with multiplication in a branching process concerns the production of descendants by existing entities. It does not imply that intelligence obeys physical multiplication laws, that growth is necessarily exponential, or that every generated descendant is valuable.

## 2. Four levels of evidence

| Level | Observable event | Required evidence |
|---|---|---|
| L1 — Problem proliferation | A distinct actionable learning problem is admitted | Parent execution, residual, novelty, objective, test and budget |
| L2 — Qualified acquisition | A method version satisfies a declared contract | Independent qualification and counterexamples |
| L3 — Operational reuse | A qualified method is invoked in a later episode | Pinned version, applicability and invocation trace |
| L4 — Learning reinforcement | Later learning improves under matched comparison | Independent tasks, common scoring, cost and regression evidence |

A proposal is not an admitted problem. A candidate method is not a qualified method. A qualified method that has never been invoked does not establish operational reuse. Reuse alone does not establish reinforcement.

These levels are evidence categories rather than a universal one-to-one progression: one method may resolve several problems, and one problem may require several methods.

## 3. Endogenous triggers

Represent an episode as

$$ML(P;K,C,B)\rightarrow(M,E,R),$$

where P is the learning problem, K the available qualified intelligence, C the control contract, B the resource budget, M the candidate or qualified methods, E the execution evidence, and R the unresolved residuals.

A trigger maps an evidence-bearing residual to a proposed learning obligation. Admission is a separate operation.

| Trigger type | Example |
|---|---|
| Decomposition | Execution reveals an unanticipated subproblem in curve alignment |
| Residual | A genuine transition remains unexplained by a homogeneous representation |
| Control | A threshold change alters acceptance without correcting the numerical discrepancy |
| Qualification | Existing tests cannot distinguish competing explanations |
| Transfer | A qualified method encounters a new domain with different applicability conditions |

A predefined trigger rule can discover an endogenous problem. The defining property is dependence on newly obtained execution evidence, not whether the trigger code itself was learned. A fixed task list known before execution is a useful baseline, not evidence of endogenous discovery.

## 4. Classical branching process as a reference model

In a single-type Galton–Watson process, let Z_g denote the number of individuals in generation g and X_{g,i} the number of offspring of individual i:

$$Z_{g+1}=\sum_{i=1}^{Z_g}X_{g,i}.$$

Under independent identically distributed offspring counts with finite mean m, and deterministic initial population Z_0,

$$\mathbb{E}[Z_g]=Z_0m^g.$$

The probability generating function is f(s)=E[s^X]. Under the classical assumptions, extinction probability from one ancestor is the smallest fixed point q=f(q) in [0,1]. For a nondegenerate process, extinction is almost sure when m is at most one; when m exceeds one, survival has positive probability. The deterministic one-offspring process is an important exception to the critical extinction statement.

These results require assumptions that MCN-MLP does not currently establish. Learning problems share evidence, compete for budgets, merge into canonical identities, and change the available method registry. Offspring distributions can depend on history, scope and control. Thus an observed reproduction ratio above one does not establish a supercritical stochastic process or sustained intelligence growth.

Extinction of a problem lineage may be desirable: a resolved problem should not generate artificial descendants merely to maintain growth.

## 5. Cohort-based proliferation metrics

For a closed cohort of processed parent problems P_g, define

$$k_{ML,g}=\frac{|A_g|}{|P_g|},$$

where A_g is the set of distinct newly admitted endogenous child problems attributed to that cohort within a declared observation horizon. If the denominator is zero, the metric is undefined, not zero.

Use canonical problem identity, not textual uniqueness. A shared child is counted once under a declared first-admission attribution policy; fractional attribution is an alternative provided weights sum to one. Deferred proposals are not admitted descendants until actually admitted. Report open cohorts and censoring separately.

Additional metrics:

- Admission yield: distinct admitted problems divided by proposals.
- Qualification yield: distinct admitted problems resolved by at least one independently qualified method divided by admitted problems in a closed evaluation cohort.
- Method acquisition count: distinct qualified method versions, reported separately from resolved problems.
- Reuse coverage: eligible later tasks with recorded qualified reuse divided by eligible later tasks.
- Protected regression rate: violated protected obligations divided by evaluated protected obligations.
- Lifecycle cost: acquisition, qualification, indexing, maintenance, invocation and retirement costs.

No one of these quantities measures total intelligence. Report their denominators, observation horizon, task mix and unresolved outcomes.

## 6. Multi-type branching analogy

Distinguish learning problems by primary obligation: representation, method, control, qualification and diagnosis. Let B_ij be the expected number of newly admitted type-j children per processed type-i parent in a stationary reference model. With row-vector population z_g,

$$\mathbb{E}[z_{g+1}\mid z_g]=z_g B.$$

Under a fixed multi-type branching model, the spectral radius rho(B) describes asymptotic mean growth under appropriate accessibility conditions. For example, a hypothetical two-type matrix

$$B=\begin{pmatrix}0.4&0.8\\0.6&0.3\end{pmatrix}$$

has dominant eigenvalue approximately 1.045. This is an illustrative model, not a fitted MCN-MLP estimate. In practice, shared descendants, nonstationarity and budget competition invalidate a direct interpretation as an independent branching process. Estimate type-specific transition rates descriptively before attempting a stochastic model. Report uncertainty and distinguish inaccessible types from observed zero counts.

## 7. Trigger graph rather than a literal tree

A practical system requires a typed provenance graph. Nodes include problem, attempt, residual, trigger, method version, qualification, invocation and reinforcement evaluation. Edges record production, motivation, admission, qualification, use and supersession.

The time-ordered admission lineage must not contain cycles. A projected capability dependency graph may contain cycles; these require bounded evaluation and explicit termination rules. Multiple parent problems can motivate one canonical child. A duplicate proposal creates an evidence association, not a new descendant.

A reinforcement edge is recorded only after a completed comparative evaluation. An expected future benefit is a hypothesis, not a reinforcement edge.

See [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md) for the proposed protocol.

## 8. Resource-bounded proliferation and control closure

A proposed child must have a supported unmet obligation, an explicit scope, a testable acceptance contract, a novelty decision, authorization and a feasible resource reservation. Outcomes are ADMITTED, LINKED_EXISTING, DEFERRED, REJECTED or BLOCKED.

External meta-control limits depth, child count, attempts, compute and wall time. Reservations must be atomic in a concurrent implementation. A child cannot enlarge its own budget or weaken its own qualification contract. Repeated failure without new evidence triggers termination or escalation.

Control closure removes infeasible candidate settings before expensive experiments. It does not establish task qualification. A high reproduction ratio with low qualification yield, increasing regression or excessive maintenance cost may indicate complexity proliferation rather than intelligence growth.

## 9. From proliferation to reinforcement

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

Let K_0 be a frozen qualified registry and K_1 its qualified extension. Compare learning episodes on matched independent tasks under identical external control. Measure resolution rate, quality, cost, time, abstention and protected regression. A method that improves task execution may not improve method learning; use learning tasks as the evaluation object for L4.

For equal-quality batches, an illustrative lifecycle net benefit is

$$G(N)=N(C_b-C_r-C_m)-C_a,$$

where C_b is baseline cost per batch, C_r reuse cost, C_m incremental maintenance cost per batch, and C_a acquisition and qualification cost. Positive benefit requires the per-batch saving to be positive and enough subsequent batches to amortize acquisition. This accounting is not a universal utility function; quality and mandatory safety constraints remain separate.

## 10. Synthetic market-curve case

Use the normalized representative F0=(0,0.02,0.04) and observation C=(0,0.03,0.04) on progress grid (0,0.5,1). The maximum pointwise residual is 0.01, exceeding the fixed tolerance 0.005. The two segment slopes are 0.06 and 0.02, giving transition -0.04.

A replay of the correct anchor leaves the discrepancy unchanged. A sandbox tolerance of 0.012 changes membership acceptance but not the numerical residual. This motivates three distinct learning obligations: anchor diagnosis, control diagnosis, and transition representation. A paraphrase of the control obligation is linked to the same canonical problem. An unsupported market prediction proposal is rejected. A further evidence-supported proposal may be deferred by budget.

The control diagnostic classifier can distinguish numerical change from acceptance-only change; it is not a causal attribution method. Transition representation remains a candidate until independently qualified. The anchor hypothesis may be resolved without acquiring any new method.

## 11. Executable reference experiment

The following standard-library experiment uses authored proposals and fixtures, not a live LLM or autonomous discovery. Canonical identities and evidence are supplied by the fixture. It tests finite admission accounting and an illustrative diagnostic classifier. It does not estimate a real branching distribution.

```python
from dataclasses import dataclass
from math import isclose

@dataclass(frozen=True)
class Proposal:
    key: str
    evidence: bool
    cost: int


def admit(proposals, budget):
    seen = set()
    outcomes = []
    for p in proposals:
        if not p.evidence or p.cost <= 0:
            status = 'REJECTED'
        elif p.key in seen:
            status = 'LINKED_EXISTING'
        elif p.cost > budget:
            status = 'DEFERRED'
        else:
            seen.add(p.key)
            budget -= p.cost
            status = 'ADMITTED'
        outcomes.append(status)
    return outcomes, budget


def diagnose(before, after, accepted_before, accepted_after):
    if not isclose(before, after, rel_tol=0, abs_tol=1e-12):
        return 'NUMERICAL_CHANGE'
    if accepted_before != accepted_after:
        return 'ACCEPTANCE_ONLY'
    return 'NO_CHANGE'


f0 = (0, .02, .04)
c = (0, .03, .04)
r = max(abs(a-b) for a,b in zip(f0,c))
assert isclose(r, .01)
assert not r <= .005 and r <= .012
assert isclose((c[2]-c[1])/.5-(c[1]-c[0])/.5, -.04)

proposals = [Proposal('anchor', True, 1),
             Proposal('control', True, 2),
             Proposal('transition', True, 2),
             Proposal('control', True, 2),
             Proposal('prediction', False, 1),
             Proposal('new-perspective', True, 2)]
status, remaining = admit(proposals, 5)
assert status == ['ADMITTED']*3 + ['LINKED_EXISTING',
                                  'REJECTED', 'DEFERRED']
assert remaining == 0
k0 = status.count('ADMITTED') / 1
assert k0 == 3

# A separate authored second cohort, not a stochastic forecast.
status2, remaining2 = admit([Proposal('test-design', True, 1),
                             Proposal('scope', True, 1),
                             Proposal('scope', True, 1)], 2)
k1 = status2.count('ADMITTED') / 3
assert isclose(k1, 2/3)

# Independent authored classifier fixtures.
fixtures = [(.52, 0, False, True, 'NUMERICAL_CHANGE'),
            (.01, .01, False, True, 'ACCEPTANCE_ONLY'),
            (.01, .01, False, False, 'NO_CHANGE'),
            (0, .01, True, False, 'NUMERICAL_CHANGE')]
assert all(diagnose(*f[:4]) == f[4] for f in fixtures)

# Illustrative lifecycle accounting, not measured runtime.
cb, cr, cm, ca = 30, 20, 0, 25
net = lambda n: n*(cb-cr-cm)-ca
assert net(2) == -5 and net(3) == 5
print('Cohort 0:', status, 'k =', k0)
print('Cohort 1:', status2, 'k =', k1)
print('Classifier fixtures:', len(fixtures), '/', len(fixtures))
print('Illustrative net benefit at 2 and 3 batches:', net(2), net(3))
```

Expected results: three admitted children from one processed parent, one duplicate, one rejection and one deferral; two admitted children from three processed parents in a separately authored cohort; four classifier fixtures passing; positive illustrative lifecycle benefit beginning at the third batch. The second cohort is not generated by the first cohort's methods. The classifier is an authored candidate evaluated on finite fixtures; no general qualification, later reuse or L4 reinforcement is established by this code.

## 12. LLM as a potential pioneer

A frozen LLM can propose new learning obligations, analogies, counterexamples and candidate methods during inference. Its implicit associations may help discover useful problem transformations. This motivates a hypothesis of implicit method-learning proliferation, but generated text does not prove a particular internal neural mechanism or persistent learning.

An SI receiver can record evidence, resolve duplicate identities, constrain scope, execute independent tests and publish qualified versions. Retrieval and in-context reuse are distinct from parameter updates. Bidirectional distillation is a separate research direction requiring explicit training and evaluation contracts.

## 13. Testable hypotheses

| ID | Hypothesis | Falsification direction |
|---|---|---|
| MLP-E6-H1 | Residual-triggered admission discovers useful obligations beyond fixed decomposition | No additional independently judged useful obligations at matched budget |
| MLP-E6-H2 | Canonical identity and evidence gates improve useful admission yield | Duplicate or unsupported admission remains unchanged or useful recall deteriorates |
| MLP-E6-H3 | Multi-type descriptions improve prediction of resource demand | No improvement over single-rate or historical-average baselines on held-out cohorts |
| MLP-E6-H4 | Qualified diagnostic reuse improves subsequent learning | Matched learning quality or lifecycle cost does not improve, or protected regressions increase |
| MLP-E6-H5 | External meta-control limits unproductive proliferation | Budget violations, excessive unresolved work or loss of essential learning obligations |

All hypotheses are proposed, not established by the synthetic experiment.

## 14. Comparative validation design

Compare fixed decomposition, residual-triggered rules without persistence, rules with a qualified registry, frozen LLM proposals without persistence, and frozen LLM proposals with the same SI registry and admission protocol. Match input evidence, task mix, compute budget and scoring. Use chronological holdout for market data and keep discovery, qualification and final evaluation separate.

Use a persistence-reset ablation to isolate registry benefit. Compare against direct diagnostic rules, workflow scheduling, active learning and conventional constrained search. Record failed attempts, abstentions and maintenance costs. Use independent cases as statistical units; descendants sharing a parent are not independent samples. Report uncertainty with cluster-aware resampling or an appropriate hierarchical analysis. Predefine stopping rules and avoid selecting successful lineages retrospectively.

## 15. MVP roadmap and implementation boundaries

1. Record immutable evidence and parent episodes.
2. Implement deterministic trigger and admission contracts.
3. Resolve canonical identity and shared-parent attribution.
4. Enforce bounded budgets and independent qualification.
5. Record actual reuse and protected regressions.
6. Compare matched learning episodes with and without registry access.
7. Estimate descriptive multi-type transition rates and evaluate whether a branching model adds explanatory value.

The reference experiment is an in-memory sequential simulation. It lacks persistent CDE, atomic concurrent reservation, semantic identity discovery, live LLM integration, real market data and empirical reinforcement evaluation. It cannot establish autonomous learning, exponential growth or ASI. The proposed architecture must preserve evidence and acquired intelligence while allowing invalidated methods to be retired.

## 16. Related work and research relay

Classical background: T. E. Harris, *The Theory of Branching Processes* (1963); K. B. Athreya and P. E. Ney, *Branching Processes* (1972). These are background reading pointers, not a claim that their results directly apply to intelligence. Bibliographic details have not been independently checked online for this extension.

Internal relay:

- [MCN-MLP-015 — Endogenous Method Learning Proliferation](../papers/MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [MCN-MLP-016 — Controlled Proliferation and Learning Capability Reinforcement](../papers/MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md)
- [EX-012 — Method Learning Proliferation Lab](../examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [EX-013 — LLM Implicit Proliferation Lab](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md)
- [Proliferation Metrics](../research/PROLIFERATION-METRICS.md) (planned)
- [EXT-007 — Implicit Meta-Methods and LLM Language Scaling](EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md) (planned)

Cross-program relay: DGML-IFL supplies residual-driven method learning; MET and IBMT motivate transfer and imitation; GRMI motivates rule growth; RDI supports diagnosis and directional guidance; TCI and MI-SESI provide concrete application environments. These are proposed integration directions, not completed cross-repository implementations. Relative links require release-time verification.

## 17. Conclusion

The branching analogy is useful because it separates the production of new learning obligations from their resolution and makes the costs and governance of growth explicit. The desired outcome is not a permanently expanding problem population. It is a system that resolves useful problems, preserves qualified methods, detects genuine missing intelligence, and learns more effectively when evidence supports that conclusion.

> Let qualified intelligence generate further testable learning obligations; admit only useful and feasible descendants, and measure reinforcement by independently demonstrated improvements in learning rather than by the multiplication of problems.

Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence.
