# EX-007 — Growing Normalization Method Dispatch Lab

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Executable synthetic MVP; not empirical market validation

![CCC Curve Families and Method Dispatch Trees](../figures/Fig-009-CCC-Curve-Families-and-Method-Dispatch-Trees.png)

## 1. Objective

Extend EX-006 from online object and knowledge growth to reusable method dispatch. Demonstrate that transformation applicability, method qualification, dispatch authorization and curve-family membership are separate decisions. A new residual may motivate a candidate method or a narrower applicability branch without invalidating existing qualified intelligence.

## 2. Two organizational dimensions

The Knowledge Differential Tree organizes similarity and difference between curve representations. The Method Dispatch Tree organizes predicates, method versions and selection policies. A family-method association is an evidence-bearing many-to-many edge, not an identity relation. A method can transform curves from several families; a family can be represented under multiple methods when the perspective permits. This lab implements a small predicate dispatcher and a frozen family representative, not a persistent general-purpose tree.

## 3. Perspective and dataset

Use completed windows, piecewise-linear interpolation and normalized progress. The primary perspective preserves relative displacement; a separate absolute-displacement perspective permits zero baselines. Do not silently switch perspectives to rescue a failed dispatch.

| Curve | X | Y | Role |
|---|---|---|---|
| A | 0,10,20 | 100,102,104 | Relative training seed |
| B | 0,20,40 | 200,204,208 | Relative qualification fixture |
| C | 0,10,20 | 100,103,104 | Shape counterexample |
| D | 5,20,35 | 50,51,52 | Relative held-out fixture |
| E | 0,10,20 | 0,2,4 | Zero baseline |
| Z | 0,20,40 | 0,3,6 | Absolute qualification fixture |
| H | 5,15,25 | 0,1,2 | Absolute held-out fixture |
| G | 0,10,20 | 100,104,108 | Amplitude counterexample |

All values are synthetic. Roles are fixed before running the experiment. Qualification fixtures are separate from proposal fixtures, but are deliberately constructed, not independent market samples.

## 4. Method contracts

For both methods, u=(x-x0)/(x_last-x0). R@1 uses v=(y-y0)/y0 and requires y0>0. A@1 uses v=y-y0 and requires finite values; its authorized scope in this lab is deliberately restricted to zero-baseline curves under the absolute perspective. Both require strictly increasing finite X, finite Y and at least two points. Retain x0, duration and y0 to reconstruct sampled observations. R@1 and A@1 are different semantic contracts, not interchangeable distance spaces.

## 5. Initial dispatch organization

```text
Requested perspective
  relative-displacement
    positive baseline -> R@1 (qualified fixture scope)
    otherwise -> ABSTAIN
  absolute-displacement
    zero baseline -> unresolved capability (generation 0)
    otherwise -> ABSTAIN (outside authorized scope)
  unknown -> ABSTAIN
```

The fixed external meta-control authorizes only declared methods and scopes. Candidate methods cannot execute through production dispatch. Qualification execution is isolated. A family residual cannot override a method's domain predicate.

## 6. Family qualification

Freeze the relative family F0 at C*(u)=0.04u using A. Compare a transformed curve with F0 on the union of their breakpoints. For piecewise-linear functions on identical support, the maximum absolute difference occurs at a breakpoint. Use tolerance 0.005. PASS is numerical membership under this perspective, not statistical validation. C and G may be transformed successfully by R@1 while failing F0 membership. The absolute perspective has no learned family in this lab.

## 7. Growing the dispatcher

Generation 0: qualify R@1 on fixture B using expected transformed values, inverse reconstruction and domain rejection. D is held out. E requested under the relative perspective must abstain; an absolute method cannot satisfy that request. A separate explicitly authorized absolute request on E exposes a missing dispatch capability. Propose A@1 using E, test on Z and reject malformed inputs. Only then publish generation 1 with the new absolute branch. Evaluate H after publication. The old generation remains replayable. No family representative is changed.

## 8. Reference implementation

Python 3, standard library only. Save the following block as `lab.py` and run `python3 lab.py`.

```python
from dataclasses import dataclass
from math import isfinite, isclose

DATA = {
    'A': ((0,10,20),(100,102,104)),
    'B': ((0,20,40),(200,204,208)),
    'C': ((0,10,20),(100,103,104)),
    'D': ((5,20,35),(50,51,52)),
    'E': ((0,10,20),(0,2,4)),
    'Z': ((0,20,40),(0,3,6)),
    'H': ((5,15,25),(0,1,2)),
    'G': ((0,10,20),(100,104,108)),
}
REL, ABS = 'relative', 'absolute'
TOL = .005

def valid(curve):
    x,y = curve
    return (len(x)==len(y) and len(x)>=2
            and all(isfinite(v) for v in (*x,*y))
            and all(a<b for a,b in zip(x,x[1:])))

def applicable(method, curve):
    if not valid(curve): return False
    y0=curve[1][0]
    return (method=='R@1' and y0>0) or (method=='A@1' and y0==0)

def transform(method, curve):
    if not applicable(method,curve): raise ValueError('DOMAIN')
    x,y=curve; t=x[-1]-x[0]; b=y[0]
    u=tuple((v-x[0])/t for v in x)
    w=tuple((v-b)/b if method=='R@1' else v-b for v in y)
    return u,w,(x[0],t,b)

def inverse(method, result):
    u,w,(x0,t,b)=result
    return tuple(x0+t*v for v in u),tuple(b+b*v if method=='R@1' else b+v for v in w)

def same(a,b):
    return len(a)==len(b) and all(isclose(x,y,abs_tol=1e-12) for x,y in zip(a,b))

def qualify_fixture(method, curve, expected):
    result=transform(method,curve)
    recovered=inverse(method,result)
    return same(result[1],expected) and all(same(a,b) for a,b in zip(curve,recovered))

@dataclass(frozen=True)
class Rule:
    perspective: str
    method: str
    evidence: str

@dataclass(frozen=True)
class Generation:
    version: int
    rules: tuple

def dispatch(gen, perspective, curve):
    if not valid(curve): return 'INVALID_INPUT',None
    matches=[r for r in gen.rules if r.perspective==perspective and applicable(r.method,curve)]
    if len(matches)!=1: return ('AMBIGUOUS' if matches else 'ABSTAIN'),None
    return 'DISPATCHED',matches[0].method

def family_residual(result):
    u,w,_=result
    # Reference is linear; union breakpoints add no interior reference knots.
    return max(abs(v-.04*t) for t,v in zip(u,w))

def evaluate(gen, perspective, curve):
    status,method=dispatch(gen,perspective,curve)
    if method is None: return status,None,None
    result=transform(method,curve)
    if perspective!=REL: return status,method,None
    r=family_residual(result)
    return ('FAMILY_PASS' if r<=TOL else 'FAMILY_FAIL'),method,r

assert qualify_fixture('R@1',DATA['B'],(0,.02,.04))
assert not applicable('R@1',DATA['E'])
g0=Generation(0,(Rule(REL,'R@1','fixture-B'),))
assert dispatch(g0,ABS,DATA['E'])[0]=='ABSTAIN'
# Candidate proposal is separate from the published dispatcher.
candidate=Rule(ABS,'A@1','fixture-Z')
assert qualify_fixture(candidate.method,DATA['Z'],(0,3,6))
assert not applicable(candidate.method,DATA['A'])
assert not applicable(candidate.method,((0,0),(0,1)))
assert not applicable(candidate.method,((0,1),(0,float('nan'))))
g1=Generation(1,g0.rules+(candidate,))
assert g1.rules[0] is g0.rules[0]
assert dispatch(g0,ABS,DATA['E'])[0]=='ABSTAIN'
assert dispatch(g1,REL,DATA['E'])[0]=='ABSTAIN'
assert dispatch(g1,ABS,DATA['H'])==('DISPATCHED','A@1')
assert qualify_fixture('A@1',DATA['H'],(0,1,2))
assert qualify_fixture('R@1',DATA['D'],(0,.02,.04))
for key,expected in [('A',0),('B',0),('C',.01),('D',0),('G',.04)]:
    old=evaluate(g0,REL,DATA[key]); new=evaluate(g1,REL,DATA[key])
    assert old==new and isclose(new[2],expected,abs_tol=1e-12)
    print(key,new[0],new[1],f'{new[2]:.3f}')
assert evaluate(g1,ABS,DATA['E'])==('DISPATCHED','A@1',None)
assert dispatch(g1,'unknown',DATA['A'])[0]=='ABSTAIN'
assert dispatch(Generation(2,g1.rules+(g1.rules[0],)),REL,DATA['A'])[0]=='AMBIGUOUS'
print('E relative:',dispatch(g1,REL,DATA['E'])[0])
print('E absolute G0/G1:',dispatch(g0,ABS,DATA['E'])[0],dispatch(g1,ABS,DATA['E'])[0])
print('H absolute:',dispatch(g1,ABS,DATA['H'])[0])
print('All assertions passed.')
```

## 9. Expected results

| Curve | Relative dispatch | F0 residual | F0 membership |
|---|---|---:|---|
| A | R@1 | 0 | PASS |
| B | R@1 | 0 | PASS |
| C | R@1 | .010 | FAIL |
| D | R@1 | 0 | PASS |
| G | R@1 | .040 | FAIL |
| E | ABSTAIN | N/A | Not evaluated |

Absolute dispatch for E changes from ABSTAIN to DISPATCHED between generations. H is dispatched under generation 1. No absolute family membership is asserted. All five previously dispatched relative curves retain their results. This is a finite regression fixture, not a guarantee over all inputs.

## 10. Candidate dispatch record

```yaml
trigger_id: dispatch-gap-001
source: E
requested_perspective: absolute-displacement
residual: MISSING_DISPATCH_CAPABILITY
parent_generation: 0
candidate_method: A@1
scope: zero-baseline-completed-window
proposal_fixture: E
qualification_fixture: Z
held_out_fixture: H
protected_rule: R@1
publication: generation-1
family_membership: NOT_EVALUATED
```

Illustrative record only; not validated against a formal schema.

## 11. Two-phase localization and qualification

Phase I retrieves candidate branches by requested perspective, domain and declared scope. Phase II checks the complete applicability contract and authorized method version. For family membership, independently compare transformed evidence at the required granularity. In larger systems approximate CCC encoding may assist retrieval but cannot replace mandatory domain checks. Multiple matching rules require an explicit tie policy or abstention; this MVP abstains.

## 12. CDE and internal RDI

The proposed delta adds one scoped dispatch rule without changing the previous rule or F0. Read set: generation 0, perspective contract, method definitions, fixtures and meta-control. Write set: new rule and generation pointer. A production implementation must check dependency closure, regression obligations and compare-and-publish atomically. The immutable Python generations demonstrate replay and logical preservation only. Internal RDI distinguishes domain failure, missing dispatch capability, family mismatch and ambiguous dispatch. These diagnoses are contract-level observations, not inferred market causes.

## 13. Method learning proliferation

E exposes a missing capability only when the absolute perspective is explicitly requested. It motivates a bounded method proposal. C and G instead motivate family organization or perspective research, not automatic replacement of R@1. Additional research problems include learning scope predicates, selecting among qualified methods, calibrating rejection thresholds and reducing qualification cost. Register evidence, novelty, objective and budget before admitting a child problem. Candidate generation alone is not qualified method acquisition; fixture success alone is not demonstrated learning reinforcement.

## 14. Baselines and evaluation plan

Compare fixed R-only dispatch, unconditional fallback, perspective-aware predicate dispatch and learned dispatch on chronologically separated market windows. Report authorized coverage, invalid dispatch rate, abstention, family false acceptance/rejection, protected regression and lifecycle cost. Never reward a fallback for violating requested semantics. Include overlapping scopes, missing metadata, stale versions, nonfinite inputs, late observations and adversarially similar curves. Measure actual computational cost separately from rule reuse. Endpoint-dependent framing is retrospective unless the window endpoint is known at decision time.

## 15. Conformance checklist

| ID | Check | Coverage |
|---|---|---|
| T01 | Relative fixture reconstruction | Executable |
| T02 | Zero baseline rejected by R | Executable |
| T03 | Missing absolute branch abstains | Executable |
| T04 | Absolute candidate fixture | Executable |
| T05 | Scope rejection | Executable |
| T06 | Invalid X and nonfinite Y rejected | Executable |
| T07 | Previous generation replay | Executable |
| T08 | No silent perspective fallback | Executable |
| T09 | Held-out synthetic fixtures | Executable |
| T10 | Family mismatch distinct from applicability | Executable |
| T11 | Ambiguous/unknown dispatch abstains | Executable |
| T12 | Atomic publication and persistent dependency resolution | Future integration |

## 16. Boundaries and relay

The candidate formula, scope and tests are manually designed; the lab demonstrates controlled dispatch growth, not autonomous discovery of normalization formulas or learned predicates. The exact zero-baseline predicate is a deliberate synthetic scope restriction, not a general financial convention. No timing advantage, market generalization or trading benefit is established. Floating-point checks are appropriate for these fixtures, not a general numerical stability guarantee. Future work should test learned dispatch against fixed policies and independently qualified data, and connect control selection to EX-008.

Related: [SPEC-007](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md), [SPEC-008](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md), [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md), [EX-006](EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md), [EX-008](EX-008-Hierarchical-Control-CCC-Learning-Lab.md). Repository-relative links are planned for release integration.

> Grow method dispatch through qualified applicability, preserve existing contracts, and let structural residuals motivate new intelligence without silently changing the requested perspective.
