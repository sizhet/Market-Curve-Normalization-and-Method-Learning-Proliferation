# EX-004 — Homogeneous and Heterogeneous Composition Lab

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Synthetic reference experiment; not market validation

![Homogeneous merge and heterogeneous composition](../figures/Fig-006-Homogeneous-Merge-and-Heterogeneous-Composition.png)

## 1. Purpose

This lab extends EX-003 from elementary construction to the selection of composition operations and paths. Homogeneous merge qualifies commonality over the entire proposed support. Heterogeneous composition preserves ordered differences and their relations within a larger structural object. A failed merge is not evidence that composition is impossible, nor is successful composition evidence of homogeneity.

The experiment asks whether different merge schedules produce different qualified frontiers, whether a greedy schedule can be suboptimal, and how a composite representation can preserve transition intelligence even when a single chord is inadequate.

## 2. Prerequisites and scope

Read [SPEC-003](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md), [SPEC-004](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md), and [EX-003](EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md). Use a fixed identity coordinate frame, unit-spaced observations, piecewise-linear interpolation and a single slope perspective. All data are synthetic. The elementary granularity is one observed edge, not a universal atomic unit.

## 3. Dataset and declared control

The following curves are specified by elementary slopes; cumulative sums starting at zero produce their Y coordinates. X coordinates are consecutive integers.

| ID | Slopes | Role |
|---|---|---|
| H | 1, 1, 1, 1 | Exact homogeneous structure |
| T | 1, 1, 2, 2 | Positive slope transition |
| C | 1, 1.2, 1.4 | Non-transitive local compatibility |
| R | 1, 1, -1, -1 | Direction reversal |
| S | 1, 1.2, 1.3, 1.5 | Schedule counterexample |

Fix slope spread tolerance at 0.25 and maximum chord residual at 0.15 before evaluating these cases. These are illustrative settings, not learned market parameters. Use a numerical comparison epsilon of 1e-9. Supports [a,b) index elementary edges; the terminal observation at b is required to compute the chord.

## 4. Elementary and whole-support attributes

For an interval [a,b), compute duration D=b-a, displacement Y[b]-Y[a], chord slope m=(Y[b]-Y[a])/D, slope spread W=max(m_i)-min(m_i), and chord error Q=max over j=a..b of abs(Y[j]-Y[a]-m*(j-a)). Because the source is piecewise linear, the maximum chord error occurs at an observed vertex. This does not bound error relative to an unobserved physical trajectory.

A homogeneous block MUST satisfy W <= 0.25 and Q <= 0.15 over its entire support. Every elementary edge is admissible under this contract. Approximate homogeneous blocks retain their source evidence; their chord is a summary, not a lossless replacement.

## 5. Two composition primitives

**Homogeneous merge:** require adjacent, nonoverlapping children in the same frame and generation. Recompute the whole-support attributes and qualify both constraints. Preserve child references and boundary evidence. Never infer whole-support compatibility from pairwise compatibility alone.

**Heterogeneous composition:** require ordered, adjacent children covering the declared parent support without gaps or duplicated edges. Retain each child and the boundary transition. The parent may export a chord for coarse retrieval, but MUST NOT claim homogeneous qualification when its constraints fail. A heterogeneous parent is a qualified composition only with respect to its coverage and representation contract, not necessarily a qualified predictive model.

For adjacent children meeting at edge boundary b, retain the elementary transition m[b]-m[b-1]. The difference between child chord slopes is a separate coarse attribute and must not replace the elementary transition.

## 6. Merge scheduling experiment

Start with the elementary frontier. At each step enumerate adjacent pairs whose union passes whole-support qualification. Compare three deterministic schedules:

- LEFT: choose the leftmost qualified pair.
- RIGHT: choose the rightmost qualified pair.
- MIN_SPREAD: choose the qualified pair with smallest union spread; break ties by leftmost position.

Stop when no adjacent pair qualifies. A single remaining block is homogeneous. Otherwise create an ordered heterogeneous parent over the final frontier. Each merge reduces frontier length by one, so the procedure terminates. This local stopping condition does not establish global optimality.

## 7. Exact segmentation baseline

For this finite synthetic problem, use dynamic programming to minimize the number of qualified contiguous blocks. Let F(0)=0 and F(b)=min over a<b with qualified [a,b) of F(a)+1. Store the predecessor path; break ties lexicographically by the interval sequence. This baseline optimizes block count only, not total lifecycle cost, prediction quality or tree depth. The recurrence considers every possible final block and is exact for the declared objective. The straightforward implementation repeatedly scans source support and is not a performance-optimized baseline.

## 8. Executable Python reference experiment

Save the following code as `ex004.py` and run `python3 ex004.py`. Python 3 standard library only.

```python
from itertools import accumulate
from math import isclose

DATA = {
    'H': [1, 1, 1, 1],
    'T': [1, 1, 2, 2],
    'C': [1, 1.2, 1.4],
    'R': [1, 1, -1, -1],
    'S': [1, 1.2, 1.3, 1.5],
}
WMAX, QMAX, EPS = .25, .15, 1e-9

def points(slopes):
    return [0] + list(accumulate(slopes))

def attrs(y, a, b):
    assert 0 <= a < b < len(y)
    slopes = [y[i+1]-y[i] for i in range(a,b)]
    m = (y[b]-y[a])/(b-a)
    return dict(duration=b-a, displacement=y[b]-y[a], slope=m,
                spread=max(slopes)-min(slopes),
                error=max(abs(y[j]-y[a]-m*(j-a))
                          for j in range(a,b+1)))

def qualifies(y, a, b):
    v = attrs(y,a,b)
    return v['spread'] <= WMAX+EPS and v['error'] <= QMAX+EPS

def greedy(y, policy):
    frontier = [(i,i+1) for i in range(len(y)-1)]
    history = []
    while True:
        options = []
        for i, ((a,b),(c,d)) in enumerate(zip(frontier,frontier[1:])):
            assert b == c
            if qualifies(y,a,d):
                options.append((i,attrs(y,a,d)['spread']))
        if not options:
            return frontier, history
        if policy == 'LEFT':
            i = options[0][0]
        elif policy == 'RIGHT':
            i = options[-1][0]
        elif policy == 'MIN_SPREAD':
            i = min(options,key=lambda z:(round(z[1],9),z[0]))[0]
        else:
            raise ValueError(policy)
        left,right = frontier[i:i+2]
        parent = (left[0],right[1])
        history.append((parent,left,right))
        frontier[i:i+2] = [parent]

def optimal(y):
    paths = {0: ()}
    for b in range(1,len(y)):
        paths[b] = min((paths[a]+((a,b),) for a in range(b)
                        if qualifies(y,a,b)), key=lambda p:(len(p),p))
    return list(paths[len(y)-1])

def compose(y, frontier):
    assert frontier[0][0] == 0 and frontier[-1][1] == len(y)-1
    assert all(b == c for (_,b),(c,_) in zip(frontier,frontier[1:]))
    assert all(qualifies(y,a,b) for a,b in frontier)
    children = [dict(support=(a,b), **attrs(y,a,b)) for a,b in frontier]
    links = []
    for (_,b),(_,_) in zip(frontier,frontier[1:]):
        links.append(dict(boundary=b, delta=(y[b+1]-y[b])-(y[b]-y[b-1])))
    return dict(kind='HOMOGENEOUS' if len(frontier)==1 else 'HETEROGENEOUS',
                children=children, links=links, **attrs(y,0,len(y)-1))

def reconstruct(y, frontier):
    out = []
    for a,b in frontier:
        m = attrs(y,a,b)['slope']
        out.extend(y[a]+m*(j-a) for j in range(a,b))
    return out+[y[-1]]

for name, slopes in DATA.items():
    y = points(slopes)
    exact = optimal(y)
    for policy in ('LEFT','RIGHT','MIN_SPREAD'):
        f,h = greedy(y,policy)
        root = compose(y,f)
        assert len(f) >= len(exact)
        assert len(h) == len(slopes)-len(f)
        assert sum(c['duration'] for c in root['children']) == len(slopes)
        assert isclose(sum(c['displacement'] for c in root['children']),y[-1])
        assert max(abs(a-b) for a,b in zip(y,reconstruct(y,f))) <= QMAX+EPS
        assert greedy(y,policy) == (f,h)
        print(name,policy,f,'optimal=',len(exact),'root=',root['kind'])

c = points(DATA['C'])
assert qualifies(c,0,2) and qualifies(c,1,3) and not qualifies(c,0,3)
s = points(DATA['S'])
assert len(greedy(s,'MIN_SPREAD')[0]) == 3
assert len(greedy(s,'LEFT')[0]) == len(optimal(s)) == 2
assert len(greedy(s,'RIGHT')[0]) == 2
t = points(DATA['T'])
assert isclose(compose(t,greedy(t,'LEFT')[0])['links'][0]['delta'],1)
r = points(DATA['R'])
assert isclose(compose(r,greedy(r,'LEFT')[0])['links'][0]['delta'],-2)
assert not qualifies(t,0,4)
print('ALL ASSERTIONS PASSED')
```

## 9. Expected frontier results

| Curve | LEFT | RIGHT | MIN_SPREAD | Exact minimum blocks |
|---|---|---|---|---:|
| H | [0,4) | [0,4) | [0,4) | 1 |
| T | [0,2), [2,4) | same | same | 2 |
| C | [0,2), [2,3) | [0,1), [1,3) | [0,2), [2,3) | 2 |
| R | [0,2), [2,4) | same | same | 2 |
| S | [0,2), [2,4) | same | [0,1), [1,3), [3,4) | 2 |

For S, the middle pair has spread 0.1, smaller than the outer pairs (0.2). Selecting it first prevents either subsequent merge: both three-edge unions have spread 0.3. LEFT and RIGHT obtain two qualified blocks, while MIN_SPREAD obtains three. The smallest local difference is not necessarily the best global composition decision.

## 10. Heterogeneous intelligence and representation fidelity

T has whole-support chord slope 1.5, spread 1 and error 1. Its two homogeneous children have slopes 1 and 2, zero chord error and a boundary transition +1. R has zero total displacement but contains a +1 to -1 reversal with transition -2; its root chord error is 2. A zero-displacement summary is therefore not evidence of absent movement.

The ordered child-chord reconstruction of T and R is exact at observed vertices. Approximate blocks in C and S retain nonzero within-block residuals. All original vertices remain accessible from the evidence layer. Reconstruction fidelity, evidence preservation and structural qualification are separate contracts.

## 11. Illustrative structural record

```yaml
object_id: T.root
frame_id: identity-v1
source_generation: synthetic-v1
kind: HETEROGENEOUS
support: [0, 4]
support_convention: half_open_edges
children:
  - {id: T.block.0, support: [0, 2], slope: 1, chord_error: 0}
  - {id: T.block.1, support: [2, 4], slope: 2, chord_error: 0}
links:
  - {boundary: 2, elementary_slope_delta: 1, evidence_edges: [1, 2]}
summary: {slope: 1.5, spread: 1, chord_error: 1}
qualification:
  composition: PASS
  homogeneous: FAIL
  predictive: NOT_EVALUATED
control: {slope_spread_max: 0.25, chord_error_max: 0.15}
```

This is an illustrative record, not a validated serialization schema. Production implementations require resolvable immutable child IDs and evidence references.

## 12. Conformance checklist

| ID | Requirement | Coverage |
|---|---|---|
| C01 | Whole-support qualification | Executable |
| C02 | Non-transitive compatibility counterexample | Executable |
| C03 | Ordered gap-free frontier | Executable |
| C04 | Duration conservation | Executable |
| C05 | Displacement conservation | Executable |
| C06 | Reconstruction error bound | Executable |
| C07 | Deterministic schedule | Executable |
| C08 | Merge termination | Executable |
| C09 | Exact block-count baseline comparison | Executable |
| C10 | Positive and reversal transition preservation | Executable |
| C11 | Persistent evidence and version resolution | Deferred |
| C12 | Online delta and cross-plane regression | Deferred |

## 13. Method learning relay

Treat schedule selection as a new candidate learning problem, not as a solved problem merely because a counterexample exists. Candidate methods include lookahead, dynamic programming, learned scheduling and hybrid coarse-to-fine search. Compare them on unseen synthetic families with predeclared fidelity constraints and matched budgets. Measure block count, transition retention, runtime, memory, evidence retrieval and update costs separately.

The S counterexample supplies evidence for a trigger of type RESIDUAL: local scheduling fails the declared global block-count objective. Admission requires novelty, testability and authorization under [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md). A new scheduler must pass independent qualification before replacing a dispatch policy. Do not count each failed pair as a distinct learning problem.

## 14. Baselines and limitations

Compare against fixed-width segmentation, greedy piecewise-linear approximation and optimal constrained segmentation. The present experiment does not establish an advantage over these established techniques. It demonstrates a small structural contract and a scheduling residual. The exact baseline minimizes block count under fixed thresholds; different objectives may favor different trees. No noise, missing observations, irregular sampling, online mutation, market forecasting or trading performance is tested. The finite-element analogy concerns assembly, not equivalence to a finite-element solver.

## 15. Next steps

[EX-005](EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md) moves from intra-curve composition to inter-curve comparison. [SPEC-005](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md) supplies the indexing contract. Keep part-whole composition separate from family similarity and method dispatch. Future online implementations must account for changed framing and dependency closure before reusing a frontier.

## 16. Closing principle

> Merge where commonality is qualified, compose where differences carry intelligence, and learn the composition path when local decisions fail the declared global objective.
