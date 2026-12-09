# EXT-002 — Finite Element Inspiration and Compositional Intelligence

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research extension; analytical proposal and synthetic reference experiment

![Elementary CCC and bottom-up composition](../figures/Fig-005-Elementary-CCC-and-Bottom-Up-Composition.png)

## Abstract

Finite element methods (FEM) provide a mature example of constructing global computational representations from local elements, enforcing compatibility, and adapting resolution in response to estimated error. This extension investigates how those organizational principles can inspire Structural Intelligence (SI), without equating CCC composition with a finite element discretization of a differential equation. We propose a compositional architecture in which elementary CCCs retain local evidence, homogeneous merges compress qualified commonality, heterogeneous compositions preserve meaningful transitions, and residual-driven refinement revisits only the necessary support and dependencies. The construction policy, error allocation, granularity selection, and repair policy themselves become potential objects of method learning. A reproducible synthetic experiment demonstrates why local pairwise compatibility does not imply global compatibility and why a plausible greedy composition schedule need not minimize the number of blocks. The extension identifies qualification requirements and a relay toward general trajectory normalization and trajectory channel intelligence.

## 1. Research motivation

The original market curve problem asks how a population of curves can acquire common CCC representations and reusable generation methods. A purely top-down search may repeatedly subdivide an initially poorly understood object. A complementary approach starts from the smallest declared observation granularity and constructs larger structures from qualified local evidence.

The inspiration from FEM is not that market curves obey a particular physical equation. Rather, it is that a complex computational object can be represented through local units, explicit assembly rules, and controlled refinement. In SI, both the resulting structure and the methods used to construct it are candidates for learning.

## 2. What finite element methods actually contribute

In a conventional finite element formulation, a domain is partitioned into elements. Local approximation spaces and basis functions are selected, element contributions are assembled, and boundary conditions and compatibility requirements are incorporated into a global problem. For a simple linear Galerkin problem, assembly can be written schematically as

$$K=\sum_e A_e^T K_e A_e,\qquad f=\sum_e A_e^T f_e.$$

Here $A_e$ maps global degrees of freedom to local element degrees of freedom. The equation is illustrative of standard linear assembly, not a universal description of all finite element formulations. Discontinuous, mixed, nonlinear and nonconforming formulations have different requirements.

Adaptive FEM may use a solve–estimate–mark–refine cycle. Error estimators, stability and convergence depend on the mathematical problem, approximation spaces, estimator assumptions and refinement strategy. These results cannot be inherited merely by naming a CCC an element.

## 3. Transfer map and limits

| FEM concept | Proposed SI counterpart | Boundary |
|---|---|---|
| Element | Elementary CCC with declared support | Not necessarily a polynomial approximation |
| Mesh | Ordered support partition or structural graph | May include symbolic and event channels |
| Local degrees of freedom | Local CCC attributes and evidence | Not necessarily independent numerical unknowns |
| Assembly | Qualified merge or composition | Not necessarily additive matrix assembly |
| Interface compatibility | Link and transition contracts | Discontinuities may carry essential information |
| Error estimator | Task-specific structural residual or certified bound | Residual is not automatically a numerical error bound |
| Adaptive refinement | Localized structural refinement | No automatic convergence guarantee |
| Coarsening | Qualified compression of commonality | Raw evidence and provenance must remain recoverable |

The analogy is strongest at the level of computational organization. The mathematical validity of each SI operation must be established separately.

## 4. Elementary CCC and declared granularity

Let a sampled trajectory contain ordered observations $(x_i,y_i)$, with strictly increasing $x_i$. For the scalar piecewise-linear MVP, elementary edge $e_i$ covers the half-open index support $[i,i+1)$ and references both endpoint observations. Its attributes include duration, displacement, slope, channel identity, frame, evidence references and generation.

$$m_i=(y_{i+1}-y_i)/(x_{i+1}-x_i).$$

The elementary unit is minimal only relative to the declared sampling and task. A later observation may expose a finer structure. Missing observations must not be silently replaced by invented elementary evidence. Event and categorical channels require their own contracts rather than numerical interpolation by default.

## 5. Local composition and global qualification

For contiguous support $[a,b)$ define slope spread $W=\max m_i-\min m_i$ and maximum chord residual

$$Q=\max_{a\le i\le b}|y_i-y_a-(y_b-y_a)(x_i-x_a)/(x_b-x_a)|.$$

A homogeneous merge is eligible only if the complete union satisfies $W\le w$ and $Q\le q$, together with frame, support and evidence compatibility. Pairwise eligibility alone is insufficient.

A heterogeneous composition preserves an ordered collection of children and the transition evidence at their boundaries. Its root chord may be a useful summary, but it is not a qualified homogeneous replacement. Composition and compression are different operations.

![Homogeneous and heterogeneous composition](../figures/Fig-006-Homogeneous-Merge-and-Heterogeneous-Composition.png)

## 6. Synthetic counterexamples

Use unit spacing and fixed controls $w=0.25$, $q=0.15$.

For slopes [1, 1.2, 1.4], each adjacent pair has spread 0.2 and chord residual 0.1. The full union has spread 0.4 and chord residual 0.2. Both pairs qualify separately; the union does not. This rejects transitive chaining as a sufficient merge criterion.

For slopes [1, 1.2, 1.3, 1.5], a minimum-spread greedy policy first merges the middle pair. Neither adjacent triple then qualifies, leaving three blocks. A left-to-right policy obtains two qualified blocks. An exact dynamic program also obtains two blocks. Thus a local similarity heuristic need not optimize a global composition objective.

These examples concern fixed synthetic contracts, not market prediction or general FEM error behavior.

## 7. Executable reference experiment

The following Python standard-library experiment constructs cumulative observations, evaluates whole-support eligibility, compares two greedy schedules with an exact minimum-block dynamic program, and checks the counterexamples. It uses a numerical tolerance of 1e-9 solely for floating-point comparisons.

```python
from itertools import accumulate

EPS = 1e-9
W, Q = .25, .15

def metrics(slopes, a, b):
    y = [0.0] + list(accumulate(slopes[a:b]))
    n = b-a
    spread = max(slopes[a:b])-min(slopes[a:b])
    error = max(abs(v-y[-1]*i/n) for i,v in enumerate(y))
    return spread, error

def eligible(s, a, b):
    w,q = metrics(s,a,b)
    return w <= W+EPS and q <= Q+EPS

def greedy(s, policy):
    blocks = [(i,i+1) for i in range(len(s))]
    while True:
        options = [(i, metrics(s,blocks[i][0],blocks[i+1][1])[0])
                   for i in range(len(blocks)-1)
                   if eligible(s,blocks[i][0],blocks[i+1][1])]
        if not options:
            return blocks
        i = (options[0][0] if policy == 'left' else
             min(options,key=lambda z:(round(z[1],9),z[0]))[0])
        blocks[i:i+2] = [(blocks[i][0],blocks[i+1][1])]

def optimal(s):
    dp = [()] + [None]*len(s)
    for b in range(1,len(s)+1):
        candidates = [dp[a]+((a,b),) for a in range(b)
                      if dp[a] is not None and eligible(s,a,b)]
        dp[b] = min(candidates,key=lambda p:(len(p),p))
    return dp[-1]

c = [1,1.2,1.4]
assert eligible(c,0,2) and eligible(c,1,3)
assert not eligible(c,0,3)
s = [1,1.2,1.3,1.5]
assert len(greedy(s,'spread')) == 3
assert len(greedy(s,'left')) == len(optimal(s)) == 2
for curve in ([1,1,1,1],[1,1,2,2],c,s,[1,1,-1,-1]):
    for blocks in (greedy(curve,'left'),greedy(curve,'spread'),optimal(curve)):
        assert blocks[0][0] == 0 and blocks[-1][1] == len(curve)
        assert all(a[1] == b[0] for a,b in zip(blocks,blocks[1:]))
        assert all(eligible(curve,a,b) for a,b in blocks)
        assert len(blocks) >= len(optimal(curve))
print('Pairwise chaining rejected; greedy counterexample verified.')
print('Minimum-spread:',greedy(s,'spread'))
print('Left:',greedy(s,'left'),'Optimal:',optimal(s))
```

The dynamic program minimizes block count for this fixed interval eligibility predicate. It does not optimize transition semantics, memory, downstream utility or future update cost. The naive implementation repeatedly scans intervals; no complexity advantage over mature segmentation algorithms is claimed.

## 8. Multi-granularity composition as a computational resource

A composition tree retains part–whole relationships, while a differential knowledge tree organizes similarity and difference across objects. A method dispatch tree organizes applicability and selection. These are separate logical organizations, even when they share identifiers and evidence.

A query selects a nonoverlapping frontier covering the requested support. It may use coarse summaries for screening and refine where necessary. A Variable-size Block Index supports interval localization and access to alternative granularities; it does not by itself guarantee that a chosen frontier is valid.

For a common metric space, if coarse representations have certified approximation bounds $\epsilon_A,\epsilon_B$, the triangle inequality gives

$$\max(0,d(A_c,B_c)-\epsilon_A-\epsilon_B)\le d(A,B)\le d(A_c,B_c)+\epsilon_A+\epsilon_B.$$

A threshold decision can stop when these bounds certify acceptance or rejection. Otherwise refine or abstain. The bound requires a shared metric and valid approximation certificates; arbitrary embedding distances or symbolic residuals do not automatically satisfy it.

## 9. Offline construction and online adaptation

![Offline construction and online growth](../figures/Fig-008-Offline-Construction-and-Online-In-Situ-Growth.png)

Offline construction can explore multiple composition schedules and retain qualified alternatives. Online computation should localize affected support and dependencies top-down, qualify an in-situ delta, and propagate changed contracts bottom-up and across planes.

An append under a frozen causal frame may affect only a tail block and its ancestors. Under duration normalization or global standardization, the same append may change earlier normalized coordinates. Raw locality is therefore not derived locality. When dependency coverage is uncertain, expand the repair scope or defer publication.

The adaptive loop is: observe, estimate residual, localize, propose refinement or coarsening, qualify, publish, and monitor. Unlike a classical FEM adaptive loop, it may also revise the representation language, dispatch method or control policy.

## 10. Control intelligence and error allocation

Control CCCs should explicitly specify the frame, eligible support, merge thresholds, protected transitions, refinement budget, evidence requirements and version. Hierarchical settings may specialize within authorized bounds. Hard constraints must not be traded away for a lower compression objective.

A proposed optimization is to minimize a weighted combination of representation error, block count, query cost and update cost, subject to information-preservation and qualification contracts. Error allocation across blocks is itself a learning problem. For a supremum norm on disjoint supports, a global bound can be the maximum of certified local bounds; for additive squared error it may be a sum of squared contributions under compatible integration measures. Neither rule transfers automatically to arbitrary structural metrics.

## 11. Internal RDI and localized repair

A failed composition may arise from a frame error, missing observation, incompatible element, lost transition, stale dependency, inappropriate control or missing computational capability. Internal RDI first localizes candidate sources and affected dependencies, then tests competing explanations. A smaller residual after relaxing a threshold is not evidence of numerical repair.

CDE should retain old generations, declare read/write sets, qualify protected behavior, and publish a versioned delta only after mandatory checks. A local repair is preferred when sufficient, not when it conceals global inconsistency. Rollback refers to logical state, not reversal of external effects.

## 12. Compositional method learning and proliferation

| Observed residual | Potential new learning problem |
|---|---|
| Greedy schedule produces excess blocks | Learn composition schedule selection |
| Coarse summary hides a transition | Learn representation and refinement criteria |
| Error budget exhausted | Learn error allocation and granularity control |
| New event type cannot be represented | Learn elementary CCC schema extension |
| Local repair repeatedly becomes global | Learn dependency-aware repair selection |
| Multiple valid frontiers compete | Learn task-specific frontier dispatch |

These are candidate learning problems, not automatically new methods. Admission requires evidence, novelty, testability and budget. A solution must be independently qualified before reuse. Learning reinforcement requires a matched evaluation of subsequent learning, including acquisition and maintenance costs.

A possible method-learning experiment compares fixed left-to-right, minimum-spread, dynamic programming and a learned policy on held-out curve families. A learned policy must beat or complement strong baselines under a declared objective, rather than merely reproduce the synthetic example.

## 13. Relay to general trajectories and TCI

General trajectories may include position, velocity, categorical state, events and constraints. Local CCCs can preserve each channel under its own transformation contract. A robot trajectory, for example, may permit spatial translation but require absolute clearance and contact-event order to remain intact. A normalized trajectory is not necessarily safe or executable.

TCI can consume qualified local representations and multi-granularity frontiers for channel and cross-section computation. Cross-section residuals can expose insufficient normalization or granularity. RDI can localize the discrepancy and propose further observation or method learning. This is a proposed cross-program interface, not an implemented integration.

## 14. Testable hypotheses and baselines

| ID | Hypothesis | Falsification or comparison |
|---|---|---|
| EXT2-H1 | Whole-support qualification prevents chaining failures | Find a passing union violating its declared contract |
| EXT2-H2 | Adaptive frontiers reduce comparison work at equal decision correctness | Compare against full-resolution and certified multiresolution baselines |
| EXT2-H3 | Localized repair reduces lifecycle cost | Compare with full replay and mature incremental algorithms |
| EXT2-H4 | Learned composition dispatch improves held-out utility | Compare with greedy, exact segmentation and change-point methods |
| EXT2-H5 | Composition residuals generate useful new learning problems | Compare with fixed decomposition and residual-rule baselines |

H1 is a contract-level property for the implemented predicate, not an empirical universal claim. H2–H5 remain research hypotheses. Use chronological splits for market data, independent synthetic generators, matched resource budgets, protected regression fixtures, and explicit abstention metrics. Record fidelity, transition preservation, block count, memory, latency, update cost and qualification yield separately.

## 15. MVP implementation roadmap

1. Implement immutable observation snapshots and elementary CCC records.
2. Implement whole-support qualification and ordered heterogeneous composition.
3. Compare deterministic schedules and exact segmentation on synthetic fixtures.
4. Add certified coarse-to-fine comparison and a support index.
5. Add frozen-frame append and dependency-aware correction experiments.
6. Add Control CCC, Internal RDI and versioned CDE publication.
7. Admit residual-driven learning problems and test qualified policy reuse.

The reference experiment covers only steps 2–3 at the numerical predicate and partition level. Persistent trees, indexes, cross-plane transactions, autonomous discovery and real-world validation remain open.

## 16. Related work and research boundaries

Useful established reference points include Ciarlet, *The Finite Element Method for Elliptic Problems* (1978); Ainsworth and Oden, *A Posteriori Error Estimation in Finite Element Analysis* (2000); and Killick, Fearnhead and Eckley, *Optimal Detection of Changepoints With a Linear Computational Cost* (2012). These are background reading suggestions, not evidence of equivalence or novelty. Relevant adjacent approaches include adaptive meshes, multiresolution approximation, piecewise-linear segmentation, hierarchical clustering and incremental computation.

No FEM convergence theorem, market prediction result, autonomous method discovery or general learning reinforcement is established by this extension. The synthetic experiment demonstrates narrowly specified numerical properties. Future comparisons should explicitly distinguish structural fidelity from predictive or operational utility.

## 17. Research relay and conclusion

Related repository texts:

- [Elementary CCC and bottom-up composition](../papers/MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [Homogeneous merge and heterogeneous composition](../papers/MCN-MLP-006-Homogeneous-Merge-and-Heterogeneous-Structural-Composition.md)
- [Composition primitives](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [Composition lab](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)
- [General trajectory normalization](EXT-001-From-Market-Curves-to-General-Trajectory-Normalization.md)
- [Endogenous method learning proliferation](../papers/MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)

The principal relay is to move from fixed compositional computation toward qualified learning of compositional methods. The finite element analogy offers a productive starting point, but SI must establish its own contracts, error semantics and evidence boundaries.

> Construct from qualified local evidence, preserve meaningful interfaces, refine where residuals demand it, and learn the methods that govern composition itself.
