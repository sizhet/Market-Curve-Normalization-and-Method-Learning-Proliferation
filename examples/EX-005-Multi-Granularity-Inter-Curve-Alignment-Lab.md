# EX-005 — Multi-Granularity Inter-Curve Alignment Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Synthetic reference experiment; proposed engineering contracts

![Multi-granularity intra-curve and inter-curve learning](../figures/Fig-007-Multi-Granularity-Intra-Curve-and-Inter-Curve-Learning.png)

## 1. Purpose

EX-003 and EX-004 construct CCC composition trees within individual curves. This lab introduces a second organizational operation: alignment and qualification across independently constructed curves. A part-whole composition edge is not a similarity edge. The original object trees remain intact while cross-curve evidence is accumulated in a separate knowledge organization.

The experiment asks whether a shared coarse representation survives finer structural examination, whether different sampling partitions can express the same function, and whether a common representative can be constructed without erasing meaningful residuals.

## 2. Research questions

- Can different elementary supports represent the same piecewise-linear curve?
- Can a coarse match conceal a fine-scale counterexample?
- Can local commonality be retained when whole-curve membership fails?
- Can alignment evidence support a new learning problem rather than an automatic new family?

This lab uses a declared normalized progress coordinate, not an inferred time warp. It tests alignment under a fixed perspective, not discovery of an optimal alignment method.

## 3. Synthetic dataset

All coordinates are already expressed in a shared dimensionless frame. Each curve has support [0,1]. A and B are training seeds; D is a held-out positive; C and F are counterexamples. These labels are assigned by construction, not learned from market observations.

| Curve | Progress coordinates | Values | Role |
|---|---|---|---|
| A | 0, .5, 1 | 0, .02, .04 | Seed |
| B | 0, .25, .5, .75, 1 | 0, .01, .02, .03, .04 | Differently sampled seed |
| C | 0, .5, 1 | 0, .03, .04 | Shape counterexample |
| D | 0, .2, .8, 1 | 0, .008, .032, .04 | Held-out positive |
| F | 0, .25, .5, 1 | 0, .02, .02, .04 | Local timing/shape counterexample |

F agrees with A over the second half and at the midpoint but differs within the first half. Its plateau is intentional. No extrapolation or missing-data imputation is permitted.

## 4. Independent object organization

An elementary CCC represents one observed interval with endpoints, duration, displacement, slope and evidence references. Its support is half-open for edge ownership; the final endpoint remains available for numerical evaluation. Adjacent links encode slope changes. A homogeneous block is qualified using all elementary evidence in its support, not just the summaries of its immediate children.

The reference constructor uses left-to-right maximal qualified blocks with maximum slope spread 0.025 and maximum chord residual 0.005. These thresholds are fixed before the experiment. A root retains its child blocks even when its chord is a poor approximation. The root chord is a projection, not the complete root intelligence.

## 5. Alignment contract

A comparison requires a common frame, compatible value semantics, overlapping declared support and a declared interpolation model. This experiment requires identical full support. For curves A and B, construct the sorted union of their breakpoints within the requested interval, including both interval endpoints. Evaluate both piecewise-linear functions on that union.

For interval I, define

`r_I(A,B) = max_{u in I} |A(u)-B(u)|`.

For piecewise-linear functions, the maximum is attained at a breakpoint of either function or an interval endpoint. The union grid therefore computes the exact maximum for the declared interpolants, up to floating-point error. It does not establish what happened between real observations.

A cross-curve alignment record references original object nodes and support intersections. It MUST NOT overwrite object-tree identities. Splitting an interval for comparison creates a virtual view, not a new observation. Unequal support produces abstention under this lab's policy.

## 6. Three comparison granularities

1. **Endpoint projection:** compare values at 0 and 1 only. This is a cheap screening operation, not final qualification.
2. **Midpoint projection:** compare at 0, .5 and 1. This can expose some shape differences but can still miss interior residuals.
3. **Evidence-level alignment:** compare on the union of all breakpoints. This qualifies the declared piecewise-linear representation.

With tolerance 0.005, all five curves pass endpoint screening. C fails midpoint screening, whereas F passes it. F fails evidence-level alignment. Coarse acceptance MUST NOT authorize family membership without the required fine qualification. A coarse sampled residual above tolerance is a valid rejection witness for the same fine metric; a low sampled residual is only a lower bound.

## 7. Common CCC construction

Construct the training representative on the union grid of A and B by pointwise median. In this experiment both seed interpolants coincide, so the representative is exactly the same linear function. The median construction is a predefined candidate method, not a newly discovered formula.

Freeze the representative and tolerance before evaluating D, C and F. Record the representative's support, frame, constructor identity, seed IDs and comparison policy. Never use the held-out labels to adjust the representative or tolerance.

A failed family membership check does not imply that the normalization transformation itself is invalid. It may reveal a structural difference within an otherwise valid frame.

## 8. Executable Python reference implementation

Save the following block as `ex005.py` and run `python3 ex005.py`. Python standard library only.

```python
from dataclasses import dataclass
from bisect import bisect_right
from statistics import median
from math import isclose, isfinite

EPS = 1e-12
TOL = .005
SPREAD = .025

@dataclass(frozen=True)
class Curve:
    id: str
    x: tuple
    y: tuple
    def __post_init__(self):
        if len(self.x) != len(self.y) or len(self.x) < 2:
            raise ValueError('INVALID_LENGTH')
        if not all(isfinite(v) for v in self.x + self.y):
            raise ValueError('NONFINITE')
        if any(b <= a for a,b in zip(self.x,self.x[1:])):
            raise ValueError('INVALID_ORDER')
    def at(self, u):
        if not self.x[0] <= u <= self.x[-1]:
            raise ValueError('OUTSIDE_SUPPORT')
        i = min(bisect_right(self.x,u)-1,len(self.x)-2)
        a,b = self.x[i:i+2]
        p,q = self.y[i:i+2]
        return p+(q-p)*(u-a)/(b-a)

A = Curve('A',(0,.5,1),(0,.02,.04))
B = Curve('B',(0,.25,.5,.75,1),(0,.01,.02,.03,.04))
C = Curve('C',(0,.5,1),(0,.03,.04))
D = Curve('D',(0,.2,.8,1),(0,.008,.032,.04))
F = Curve('F',(0,.25,.5,1),(0,.02,.02,.04))
curves = [A,B,C,D,F]

def slopes(c):
    return tuple((b-a)/(v-u) for a,b,u,v in
                 zip(c.y,c.y[1:],c.x,c.x[1:]))

def links(c):
    s = slopes(c)
    return tuple(b-a for a,b in zip(s,s[1:]))

def chord_error(c,a,b):
    x0,x1 = c.x[a],c.x[b]
    y0,y1 = c.y[a],c.y[b]
    return max(abs(c.y[i]-(y0+(y1-y0)*(c.x[i]-x0)/(x1-x0)))
               for i in range(a,b+1))

def blocks(c):
    s = slopes(c)
    out=[]
    a=0
    while a<len(s):
        b=a+1
        while b<len(s):
            trial=s[a:b+1]
            if max(trial)-min(trial)>SPREAD+EPS or chord_error(c,a,b+1)>TOL+EPS:
                break
            b+=1
        out.append((a,b))
        a=b
    return tuple(out)

def union_grid(cs,lo=0,hi=1):
    if not lo<hi or any(c.x[0]>lo or c.x[-1]<hi for c in cs):
        raise ValueError('INCOMPATIBLE_SUPPORT')
    return sorted({lo,hi}|{u for c in cs for u in c.x if lo<u<hi})

def residual(a,b,grid):
    return max(abs(a.at(u)-b.at(u)) for u in grid)

def align(a,b,lo=0,hi=1):
    if (a.x[0],a.x[-1]) != (b.x[0],b.x[-1]):
        raise ValueError('INCOMPATIBLE_SUPPORT')
    grid=union_grid([a,b],lo,hi)
    return residual(a,b,grid)

def common(seeds):
    grid=union_grid(seeds)
    return Curve('CCC-AB',tuple(grid),tuple(median(c.at(u) for c in seeds) for u in grid))

ref=common([A,B])
expected={'A':0,'B':0,'C':.01,'D':0,'F':.01}
for c in curves:
    coarse=residual(ref,c,[0,1])
    middle=residual(ref,c,[0,.5,1])
    fine=align(ref,c)
    frontier=blocks(c)
    assert isclose(coarse,0,abs_tol=EPS)
    assert coarse<=middle+EPS and middle<=fine+EPS
    assert isclose(fine,expected[c.id],abs_tol=EPS)
    assert frontier[0][0]==0 and frontier[-1][1]==len(c.x)-1
    assert all(p[1]==q[0] for p,q in zip(frontier,frontier[1:]))
    for a,b in frontier:
        ss=slopes(c)[a:b]
        assert max(ss)-min(ss)<=SPREAD+EPS
        assert chord_error(c,a,b)<=TOL+EPS
    print(c.id, 'blocks',frontier,'residuals',
          tuple(round(v,6) for v in (coarse,middle,fine)),
          'PASS' if fine<=TOL+EPS else 'FAIL')
assert len(blocks(A))==len(blocks(B))==len(blocks(D))==1
assert len(blocks(C))==2 and len(blocks(F))==3
assert isclose(residual(ref,F,[0,.5,1]),0,abs_tol=EPS)
assert isclose(align(ref,F,0,.5),.01,abs_tol=EPS)
assert isclose(align(ref,F,.5,1),0,abs_tol=EPS)
assert all(abs(v)<EPS for v in links(B))
assert isclose(links(C)[0],-.04,abs_tol=EPS)
assert isclose(align(A,B),align(B,A),abs_tol=EPS)
try:
    align(A,Curve('short',(0,.5),(0,.02)))
except ValueError as e:
    assert str(e)=='INCOMPATIBLE_SUPPORT'
else:
    raise AssertionError('support mismatch accepted')
print('All reference assertions passed.')
```

## 9. Expected results

| Curve | Endpoint residual | Midpoint residual | Evidence-level residual | Final membership |
|---|---:|---:|---:|---|
| A | 0 | 0 | 0 | PASS (seed fit) |
| B | 0 | 0 | 0 | PASS (seed fit) |
| C | 0 | .01 | .01 | FAIL |
| D | 0 | 0 | 0 | PASS (held-out synthetic positive) |
| F | 0 | 0 | .01 | FAIL |

A and B have different elementary node counts but identical interpolants. F demonstrates that even midpoint agreement is insufficient. A, B and D each produce one homogeneous block; C produces two and F three under the fixed constructor.

## 10. Local commonality and residual localization

For F, the first half has residual .01 and the second half has residual zero. The whole-curve membership fails, but the second-half commonality remains valid under the declared local comparison. Do not discard it merely because the root failed. Conversely, local agreement does not imply whole-curve membership.

The local residual is a candidate Internal RDI input. It identifies where the mismatch occurs, not its cause. A diagnostic experiment may compare alternative timing representations, segmentation rules or transition predicates. No time warp is automatically authorized.

## 11. Cross-curve evidence record

```yaml
alignment_id: align-AB-F-001
perspective: normalized-progress-relative-value-v1
reference: CCC-AB
reference_seeds: [A, B]
query: F
support: [0, 1]
interpolation: piecewise-linear
metric: maximum-absolute-residual
threshold: 0.005
projection_residuals:
  endpoint: 0.0
  midpoint: 0.0
  union_breakpoints: 0.01
local_evidence:
  - support: [0, 0.5]
    residual: 0.01
    status: FAIL
  - support: [0.5, 1]
    residual: 0.0
    status: PASS
membership: FAIL
object_tree_mutation: false
learning_candidate: fine-granularity-alignment-selection
```

This illustrative record is not a validated machine schema. Production records must include immutable evidence and method versions, knowledge-time cutoff, source-node IDs and frame contracts.

## 12. Variable-size block index and query planning

A future index can retrieve nodes intersecting a requested support, select a non-overlapping frontier, and expand nodes when their summaries cannot certify the comparison. A block summary may prune a comparison only when its error bounds justify that decision. For two approximations with certified errors e1 and e2, the true interpolant residual lies between max(0, r_summary-e1-e2) and r_summary+e1+e2. If the interval straddles the threshold, refine or abstain. This bound assumes compatible support and metric.

The reference code scans breakpoints directly; it does not implement the index or establish a performance advantage. Compare a future indexed implementation with this exact reference.

## 13. Conformance checklist

| Test | Coverage |
|---|---|
| Different sampling partitions, identical function | Executable |
| Endpoint projection false acceptance | Executable |
| Midpoint projection false acceptance | Executable |
| Exact union-grid residual | Executable |
| Held-out positive without refitting | Executable |
| Local residual isolation | Executable |
| Non-overlapping frontier coverage | Executable |
| Whole-support merge qualification | Executable |
| Transition preservation | Executable |
| Symmetric residual | Executable |
| Unequal support rejection | Executable |
| Persistent evidence resolution and index equivalence | Future integration |

## 14. Baselines and extensions

Compare endpoint-only and fixed-grid screening, exact union-grid alignment, resampling with declared error bounds, and DTW with explicit warping constraints. DTW may be useful under a timing-invariant perspective but can suppress differences that matter under the present perspective. Compare methods using matched information-preservation requirements, not raw distances in incompatible spaces.

Future experiments should introduce irregular sampling, noise, missing intervals, unequal duration, multiple valid perspectives and chronological holdouts. Separate training, method selection and final evaluation. Measure computation, false acceptance, false rejection and information loss. The five curves are not statistical evidence of market generalization.

## 15. Method learning relay

| Observed residual | Candidate learning problem |
|---|---|
| Coarse projection misses F | Granularity selection learning |
| Different partitions represent the same function | Support alignment method learning |
| Local agreement but global rejection | Partial commonality organization |
| Expensive exact comparisons | Certified refinement scheduling |
| Timing differences across perspectives | Perspective selection learning |

These are candidate triggers under SPEC-012, not automatically admitted problems or qualified methods. Admission requires novelty, evidence, testability and budget. Reinforcement requires independent downstream evaluation.

## 16. Related contracts and conclusion

- [SPEC-003](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-004](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [SPEC-005](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [SPEC-007](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Next lab: offline-to-online growth](EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md)

**Align comparable supports rather than forcing identical trees; qualify commonality at the granularity required by the task; preserve local agreement and meaningful residuals as distinct intelligence.**

This lab establishes a small reproducible numerical example, not a production family-learning system, learned alignment formula, or trading strategy. Repository links are planned relative paths and require release-time verification.
