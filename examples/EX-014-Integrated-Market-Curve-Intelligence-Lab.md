# EX-014 — Integrated Market Curve Intelligence Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Executable synthetic integration example; research prototype, not a trading system.

![Integrated growing intelligence architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

## 1. Purpose

This capstone connects the preceding thirteen laboratories into a bounded, reproducible reference workflow. The objective is not to maximize predictive returns but to demonstrate how observation, structural representation, method dispatch, control, diagnosis, localized evolution and further learning can cooperate while preserving acquired intelligence.

The executable example implements a deliberately small subset of the proposed architecture. Its fixed rules and synthetic fixtures are not evidence of autonomous method discovery or market generalization.

## 2. Research questions

1. Can a new observation be normalized under a declared perspective without silently changing the task?
2. Can elementary CCCs be composed while preserving transition evidence?
3. Can family mismatch be distinguished from method failure?
4. Can a new family and a new scoped dispatch capability be added without breaking protected contracts?
5. Can residuals motivate distinct, bounded learning problems and can a qualified diagnostic method be reused?

These questions connect H01–H12 in the research program, but the finite fixtures do not establish those general hypotheses.

## 3. Integrated architecture

| Plane | Responsibility | Reference implementation |
|---|---|---|
| Object | Raw observation, elementary CCC, composition | Immutable tuples, slopes, contiguous blocks |
| Knowledge | Common CCC families and differences | Versioned representatives and explicit ambiguity |
| Method | Transformation and dispatch | Relative and absolute displacement rules |
| Control | Settings, applicability, inherited obligations | Frozen control and finite feasibility filter |
| Diagnostic | Residual localization and directional guidance | Contract checks and controlled replay |

CDE is a cross-plane evolution mechanism, not a sixth independent knowledge tree. The trigger registry records potential learning problems across planes. A future LLM adapter may propose candidates, but is not authorized to publish methods or execute arbitrary generated code.

## 4. Synthetic observation stream

All observations are complete retrospective curves. X coordinates are strictly increasing. The common normalized grid is (0, 0.5, 1). Each curve has three equally spaced X samples, so no interpolation is required in this example.

| ID | X | Y | Role |
|---|---|---|---|
| A | 0,10,20 | 100,102,104 | F0 discovery seed |
| B | 0,20,40 | 200,204,208 | F0 qualification |
| D | 5,20,35 | 50,51,52 | Protected held-out positive |
| C | 0,10,20 | 100,103,104 | F1 discovery seed |
| J | 0,10,20 | 200,206,208 | F1 qualification |
| K | 0,10,20 | 50,51.55,52 | F1 held-out |
| G | 0,10,20 | 100,104,108 | Negative control |
| P | 0,10,20 | 100,102.5,104 | Ambiguous boundary |
| E | 0,10,20 | 0,2,4 | Absolute capability discovery |
| Z | 0,10,20 | 0,3,6 | Absolute qualification |
| H | 0,10,20 | 0,1,2 | Absolute held-out |

These roles are declared before evaluation. J and B are separate fixtures, not statistically independent market samples. P tests ambiguity rather than training either family. A/B/D are protected against regression. No future market observations are used for trading decisions.

## 5. Framing and transformation contracts

For a complete curve, define normalized progress u=(x-x0)/(xlast-x0). Relative method R@1 returns v=(y-y0)/y0 for y0>0. Absolute method A@1 returns v=y-y0; this lab authorizes it only for an explicitly requested absolute perspective and zero baseline. This scope is a policy choice, not the mathematical domain of subtraction.

Preserve original observations, baseline, duration, perspective and method version. Relative and absolute values are not directly comparable. A relative request with zero baseline must abstain even after A@1 is added. Endpoint-dependent X framing is retrospective; appending observations can change every earlier normalized coordinate. A production online system needs a frozen causal frame or dependency-aware recomputation.

## 6. Elementary CCC and composition

For each adjacent normalized pair, store support, slope and displacement. Links retain the signed slope difference. Homogeneous merge requires contiguous support and whole-block slope spread <= W and chord residual <= Q. Heterogeneous composition preserves ordered children and transitions rather than pretending that a single chord is an exact representation.

Use W=0.025 and Q=0.005 in normalized relative units. These are lab-local controls, not the raw-unit settings of EX-008. A has slopes (0.04,0.04), while C has (0.06,0.02). A merges into one block; C retains two blocks and transition -0.04. The executable composition uses deterministic left-to-right greedy merging, not a proof of globally optimal partitioning.

## 7. Family and dispatch organization

F0 is the frozen normalized representative of A: (0,.02,.04). Family distance is maximum absolute coordinate difference on the declared common grid. Tolerance is .005 inclusive with numerical epsilon 1e-12.

G0 contains F0 and R@1. G1 adds F1, the representative of C: (0,.03,.04), after qualification against J and protected regression checks. K is evaluated after candidate construction and qualification. G2 adds A@1 after Z qualifies its transformation and reconstruction contract. H is held out. No absolute family is constructed.

The family registry and method registry are separate. F1 uses the same R@1 as F0. P matches both families and must return AMBIGUOUS. G matches neither and remains UNRESOLVED. A successful transformation does not imply successful family membership.

## 8. Control and closure

The immutable root control specifies W, Q and family tolerance. A proposed tolerance relaxation to .012 is prohibited by the fixed external limit .005. It may be evaluated in a sandbox for diagnosis, but cannot govern production dispatch.

A small independent closure fixture reproduces EX-009: integer hundredths W in {15,20,25,30,35}, Q in {5,10,15}; constraints W<=30, Q<=10, W+2Q<=45. The feasible set contains seven of fifteen combinations. These dimensionless fixture values are separate from the normalized composition settings in section 6. Exhaustive enumeration verifies the staged filter. This demonstrates feasibility preservation, not superiority to mature constraint solvers.

## 9. Internal RDI and controlled evolution

The observed C residual is .01. Phase I localizes candidate explanations to method fitted state, control and structural representation. Phase II replays the declared anchor and compares an unauthorized sandbox relaxation. The correct anchor does not eliminate C's residual; relaxing tolerance changes acceptance but not numerical distance. C also contains a nonzero slope transition. These observations motivate a family branch candidate, not a causal claim about market behavior.

Replacing F0 with C would reject A/B/D. Adding F1 preserves their assignments. The candidate is qualified on J before evaluation on K. The code checks immutable generation snapshots and protected results. Persistent CDE transactions, dependency closure and durable rollback are not implemented; generation replacement is an in-memory demonstration only.

## 10. Endogenous learning trigger registry

The residual and domain abstention motivate three distinct problems: anchor diagnosis, control diagnosis and absolute dispatch capability. A duplicate control proposal links to the existing identity. Admission requires evidence, a unique key and available budget. The fixed registry allows three problems; a fourth distinct problem is deferred. These are hand-authored trigger rules driven by observed execution results, not autonomous problem discovery.

For the single processed root workflow, k_ML=3/1=3. The denominator is one explicitly defined integration learning episode, not the number of curves. This count measures admitted problems, not intelligence quantity or long-term growth. The diagnostic method D@1 classifies numerical change, acceptance-only change or no change. It is qualified on separate synthetic fixtures and reused in a subsequent replay. No learning reinforcement claim is made without a matched lifecycle-cost experiment.

## 11. Executable reference implementation

Save the following block as `ex014.py` and run `python3 ex014.py` (Python 3.10+, standard library only). Assertions are executable conformance checks. Run without the `-O` flag.

```python
from dataclasses import dataclass, replace
from itertools import product
from math import isclose

EPS = 1e-12
DATA = {
    'A': ((0,10,20),(100,102,104)),
    'B': ((0,20,40),(200,204,208)),
    'D': ((5,20,35),(50,51,52)),
    'C': ((0,10,20),(100,103,104)),
    'J': ((0,10,20),(200,206,208)),
    'K': ((0,10,20),(50,51.55,52)),
    'G': ((0,10,20),(100,104,108)),
    'P': ((0,10,20),(100,102.5,104)),
    'E': ((0,10,20),(0,2,4)),
    'Z': ((0,10,20),(0,3,6)),
    'H': ((0,10,20),(0,1,2)),
}

@dataclass(frozen=True)
class Control:
    spread: float = .025
    chord: float = .005
    tolerance: float = .005

@dataclass(frozen=True)
class Generation:
    version: int
    families: tuple
    methods: tuple
    control: Control = Control()

def transform(key, perspective, methods):
    x,y = DATA[key]
    assert len(x)==len(y)==3 and x[0]<x[1]<x[2]
    u = tuple((v-x[0])/(x[-1]-x[0]) for v in x)
    assert u == (0,.5,1)
    if perspective=='relative' and y[0]>0 and 'R@1' in methods:
        m='R@1'; v=tuple((z-y[0])/y[0] for z in y)
        recovered=tuple(y[0]*(1+z) for z in v)
    elif perspective=='absolute' and y[0]==0 and 'A@1' in methods:
        m='A@1'; v=tuple(z-y[0] for z in y)
        recovered=tuple(y[0]+z for z in v)
    else:
        return None
    assert all(isclose(a,b,abs_tol=EPS) for a,b in zip(y,recovered))
    return m,u,v,(x[0],x[-1]-x[0],y[0])

def distance(a,b):
    assert len(a)==len(b)
    return max(abs(x-y) for x,y in zip(a,b))

def compose(u,v,control):
    slopes=tuple((v[i+1]-v[i])/(u[i+1]-u[i]) for i in range(len(u)-1))
    def qualifies(a,b):
        s=slopes[a:b]
        chord=max(abs(v[i]-(v[a]+(v[b]-v[a])*(u[i]-u[a])/(u[b]-u[a])))
                  for i in range(a,b+1))
        return max(s)-min(s)<=control.spread+EPS and chord<=control.chord+EPS
    blocks=[]; a=0
    for b in range(2,len(u)):
        if not qualifies(a,b):
            blocks.append((a,b-1)); a=b-1
    blocks.append((a,len(u)-1))
    assert all(qualifies(a,b) for a,b in blocks)
    assert [i for a,b in blocks for i in range(a,b)]==list(range(len(slopes)))
    return tuple(blocks),slopes,tuple(b-a for a,b in zip(slopes,slopes[1:]))

def evaluate(key,perspective,g):
    t=transform(key,perspective,g.methods)
    if t is None: return ('ABSTAIN',None,())
    m,u,v,state=t
    if perspective!='relative': return ('NOT_EVALUATED',m,())
    matches=tuple(name for name,rep in g.families
                  if distance(v,rep)<=g.control.tolerance+EPS)
    status='UNIQUE' if len(matches)==1 else 'AMBIGUOUS' if matches else 'UNRESOLVED'
    return status,m,matches

def diagnostic(before,after,accept_before,accept_after):
    if abs(before-after)>EPS: return 'NUMERICAL_CHANGE'
    if accept_before!=accept_after: return 'ACCEPTANCE_ONLY'
    return 'NO_CHANGE'

r=('R@1',)
f0=transform('A','relative',r)[2]
g0=Generation(0,(('F0',f0),),r)
protected={k:evaluate(k,'relative',g0) for k in ('A','B','D')}
assert all(v==('UNIQUE','R@1',('F0',)) for v in protected.values())
assert evaluate('C','relative',g0)[0]=='UNRESOLVED'
assert evaluate('E','absolute',g0)[0]=='ABSTAIN'
_,u,c,_=transform('C','relative',r)
assert compose(u,f0,g0.control)[0]==((0,2),)
blocks,slopes,links=compose(u,c,g0.control)
assert blocks==((0,1),(1,2)) and isclose(links[0],-.04,abs_tol=EPS)
res=distance(c,f0)
assert isclose(res,.01,abs_tol=EPS)
# RDI: correct anchor replay and sandbox control intervention.
assert distance(transform('C','relative',r)[2],f0)==res
assert res>g0.control.tolerance and res<=.012
assert .012>.005  # external policy blocks publication
# Compare replacement with branch.
replacement=replace(g0,families=(('F0',c),))
assert sum(evaluate(k,'relative',replacement)!=v for k,v in protected.items())==3
candidate=replace(g0,version=1,families=g0.families+(('F1',c),))
assert evaluate('J','relative',candidate)==('UNIQUE','R@1',('F1',))
assert all(evaluate(k,'relative',candidate)==v for k,v in protected.items())
g1=candidate
assert evaluate('K','relative',g1)==('UNIQUE','R@1',('F1',))
assert evaluate('P','relative',g1)[0]=='AMBIGUOUS'
assert evaluate('G','relative',g1)[0]=='UNRESOLVED'
# Scoped method completion; no silent perspective change.
candidate=replace(g1,version=2,methods=r+('A@1',))
assert transform('Z','absolute',candidate.methods)[2]==(0,3,6)
assert all(evaluate(k,'relative',candidate)==v for k,v in protected.items())
g2=candidate
assert transform('H','absolute',g2.methods)[2]==(0,1,2)
assert evaluate('E','absolute',g2)==('NOT_EVALUATED','A@1',())
assert evaluate('E','relative',g2)[0]=='ABSTAIN'
assert evaluate('A','absolute',g2)[0]=='ABSTAIN'
assert g0.methods==r and len(g0.families)==1
# Closure fixture: exact integer arithmetic.
space=list(product((15,20,25,30,35),(5,10,15)))
s1=[p for p in space if p[0]<=30]
s2=[p for p in s1 if p[1]<=10]
s3=[p for p in s2 if p[0]+2*p[1]<=45]
oracle={p for p in space if p[0]<=30 and p[1]<=10 and p[0]+2*p[1]<=45}
assert [len(s) for s in (space,s1,s2,s3)]==[15,12,8,7]
assert set(s3)==oracle
# Bounded learning problem admission.
registry={}; budget=3
def admit(key,evidence):
    global budget
    if not evidence: return 'REJECTED'
    if key in registry: return 'LINKED_EXISTING'
    if budget==0: return 'DEFERRED'
    registry[key]=evidence; budget-=1
    return 'ADMITTED'
assert admit('anchor-diagnosis',res>.005)=='ADMITTED'
assert admit('control-diagnosis',res<=.012 and res>.005)=='ADMITTED'
assert admit('absolute-dispatch',evaluate('E','absolute',g0)[0]=='ABSTAIN')=='ADMITTED'
assert admit('control-diagnosis',True)=='LINKED_EXISTING'
assert admit('branch-selection',True)=='DEFERRED'
assert admit('market-prediction',False)=='REJECTED'
assert len(registry)==3 and budget==0
# D@1 qualification: separate from C proposal evidence.
fixtures=[(.02,.01,False,False,'NUMERICAL_CHANGE'),
          (.004,.004,False,True,'ACCEPTANCE_ONLY'),
          (.002,.002,True,True,'NO_CHANGE'),
          (.01,.02,True,False,'NUMERICAL_CHANGE')]
assert all(diagnostic(*f[:4])==f[4] for f in fixtures)
assert diagnostic(.007,.007,False,True)=='ACCEPTANCE_ONLY' # later reuse fixture
print('composition A/C:',compose(u,f0,g0.control)[0],blocks)
print('closure counts:',[len(s) for s in (space,s1,s2,s3)])
for key in ('A','B','C','D','J','K','G','P','E'):
    print(key,evaluate(key,'relative',g0),evaluate(key,'relative',g2))
print('absolute E/H:',evaluate('E','absolute',g2),evaluate('H','absolute',g2))
print('protected regressions: 0; families: 1 -> 2; methods: 1 -> 2')
print('admitted problems:',len(registry),'k_ML:',len(registry)/1)
print('D@1 qualification: 4/4; later reuse: 1/1')
print('All assertions passed.')
```

## 12. Expected results and interpretation

| Measure | G0 | G2 |
|---|---:|---:|
| Relative families | 1 | 2 |
| Scoped transformation methods | 1 | 2 |
| Protected regressions against G0 | 0 | 0 |
| C assignment | Unresolved | F1 |
| P assignment | F0 | Ambiguous |
| E absolute dispatch | Abstain | A@1 |
| E relative dispatch | Abstain | Abstain |

P is deliberately not a protected unique-assignment fixture. Its changed status reveals a new branch-selection problem rather than a hidden regression against the declared protection contract. The closure reduces the illustrative candidate set by 8/15 (53.33%). Three learning problems are admitted; one duplicate is linked; one additional problem is deferred; one unsupported proposal is rejected. D@1 is separately qualified and reused. Counts must not be added together as a single measure of intelligence.

## 13. Integration record and publication boundary

Illustrative YAML (not a validated schema):

```yaml
integration_run: ex014-001
knowledge_time_policy: retrospective_complete_curve
base_generation: 0
proposed_generation: 2
changes:
  - operation: BRANCH
    plane: knowledge
    target: F1
    discovery: C
    qualification: J
    held_out: K
  - operation: COMPLETE
    plane: method
    target: A@1
    discovery: E
    qualification: Z
    held_out: H
protected_fixtures: [A, B, D]
control_delta: none
ambiguity_policy: abstain_from_unique_assignment
publication: in_memory_only
market_prediction: NOT_EVALUATED
```

Production publication requires pinned versions, dependency impact discovery, independent evidence, authorization, compare-and-publish and durable rollback. The sample does not implement those facilities. Never execute an LLM proposal directly; parse it as untrusted candidate data, validate its scope and evidence, and run only authorized sandbox evaluators.

## 14. Conformance and baseline plan

| Check | Coverage |
|---|---|
| Frame domain and reconstruction | Executable |
| Elementary support coverage and transitions | Executable |
| Family versus method distinction | Executable |
| Protected regression and branch ambiguity | Executable |
| Scoped completion and abstention | Executable |
| Closure feasible-set equivalence | Executable |
| Trigger deduplication, evidence and budget | Executable |
| Diagnostic qualification and reuse | Executable |
| Immutable old generation | Executable |
| Online dependency-aware correction | Planned |
| Durable CDE publication and rollback | Planned |
| Live LLM and matched learning reinforcement | Planned |

Compare with fixed normalization plus DTW, piecewise segmentation, conventional hierarchical clustering, context-specific configuration, constraint-first filtering and dependency-aware debugging. The reference implementation is not a performance benchmark. A matched experiment must count acquisition, validation, storage, maintenance, inference and downstream costs, not just successful calls. Report abstention, ambiguity, protected regressions, coverage, fidelity and resource consumption separately. Use chronological holdout and prevent future endpoint leakage in any online evaluation.

## 15. Implementation and research relay

A practical next step is a SQL-friendly observation store with immutable observation versions, availability timestamps, method contracts, fitted states, family representatives, control scopes, diagnostic evidence and trigger identities. Introduce a variable-size block index and explicit dependency graph before claiming localized online computation. Keep raw evidence admission separate from interpretation publication. Use CDE for reversible interpretation deltas; do not erase original evidence.

For MI-SESI integration, expose a normalization service returning the transformed curve, provenance, elementary CCCs, composition frontier, family candidates, residuals and method/control versions. Event sequences and trajectory channels may consume this result under their own qualification contracts. Trading signals, execution, costs and predictive evaluation belong to a separate research layer.

Future relays: adaptive framing, multi-granularity alignment, branch selection, scope learning, diagnostic experiment scheduling, live frozen-LLM proposal generation, semantic problem identity, budget reservation and measured learning reinforcement. The capstone is a starting point for these investigations, not their completion.

## 16. Related assets and closing principle

- [Research foundations](../papers/MCN-MLP-001-Overview-and-Research-Foundations.md)
- [Integrated growing intelligence](../papers/MCN-MLP-018-LLM-SI-Integrated-Growing-Intelligence-and-Cross-Domain-Relay.md)
- [Trigger graph protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Localized evolution lab](EX-011-Localized-Revision-and-Method-Branching-Lab.md)
- [Proliferation lab](EX-012-Method-Learning-Proliferation-Lab.md)
- [LLM implicit proliferation lab](EX-013-LLM-Implicit-Proliferation-Lab.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Relative links target the planned repository layout and require release-time verification.

> Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence.

The integrated workflow demonstrates finite, controlled structural growth and diagnostic reuse. It does not establish autonomous learning, general intelligence reinforcement, or profitable market prediction.
