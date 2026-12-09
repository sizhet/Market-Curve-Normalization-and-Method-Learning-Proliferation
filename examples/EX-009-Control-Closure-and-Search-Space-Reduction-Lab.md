# EX-009 — Control Closure and Search Space Reduction Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Executable synthetic MVP experiment; proposed research protocol

![Control closure and meta-control architecture](../figures/Fig-011-Control-Closure-and-Meta-Control-Architecture.png)

## 1. Purpose

EX-008 learns a scoped setting from a finite candidate space. This lab investigates whether previously acquired control intelligence can reduce that space before expensive qualification. The objective is not to make constraints more restrictive arbitrarily, but to avoid evaluating candidates already known to violate authorized contracts.

The central invariant is preservation of every feasible candidate under the pinned constraint set. Feasibility is necessary, not sufficient, for method qualification. A learning feedback loop may propose new constraints, but cannot silently install them.

## 2. Four meanings of closure

| Mechanism | Operational meaning | Evidence requirement |
|---|---|---|
| Constraint closure | Propagate supported predicates until no further domain reduction occurs | Sound exclusion witness |
| Inheritance closure | Resolve all applicable ancestor and cross-scope obligations | Versioned authority and scope |
| Composition closure | Check compatibility of output and input contracts | Typed interfaces and obligations |
| Learning feedback | Reuse independently qualified control knowledge | Qualification and regression records |

The first mechanism is a finite fixed-point computation in this lab. The other mechanisms are not asserted to be algebraic closure operations. A feedback loop is not a proof of logical completeness.

## 3. Synthetic control space

Let W denote maximum slope spread and Q maximum chord residual, in a fixed normalized coordinate frame. Use integer hundredths internally to avoid floating-point boundary ambiguity.

- W in {0.15, 0.20, 0.25, 0.30, 0.35}.
- Q in {0.05, 0.10, 0.15}.
- H1: W <= 0.30 (external meta-control).
- H2: Q <= 0.10 (inherited precision obligation).
- H3: W + 2Q <= 0.45 (illustrative authorized joint constraint).

H3 is a synthetic policy, not an empirically discovered law of market curves. Its coefficients are defined only for the declared numerical frame. The original grid contains 15 candidates.

## 4. Exact feasibility oracle

Define F = {(w,q) in D : H1 and H2 and H3}. Exhaustive enumeration is the reference oracle. It must be kept separate from the optimized implementation so that accidental pruning can be detected.

| Stage | Remaining candidates |
|---|---:|
| Cartesian product | 15 |
| H1 | 12 |
| H2 | 8 |
| H3 | 7 |

The seven feasible pairs are (0.15,0.05), (0.15,0.10), (0.20,0.05), (0.20,0.10), (0.25,0.05), (0.25,0.10), (0.30,0.05).

The reduction is 8/15 = 53.33%. This is a reduction in candidates sent to downstream qualification, not a measured runtime improvement.

## 5. Constraint propagation and fixed point

Represent each setting by a finite domain. Apply unary constraints, then remove a value only when it has no supporting value in the other domain under the binary predicate. Repeat until the domains stop changing. Every deletion must have a sound witness. The finite domains and deletion-only updates guarantee termination.

Unary propagation leaves W={15,20,25,30}, Q={5,10}. Binary support propagation leaves both domains unchanged: W=30 has support Q=5, and Q=10 has support W=15. Nevertheless, (30,10) is infeasible. Thus a fixed point of domain propagation is not a certificate that every remaining Cartesian pair is feasible. Retain and evaluate the relational predicate.

A contradictory domain produces INFEASIBLE, not an invented default. Unsupported predicates produce UNKNOWN and must not be treated as false or silently omitted.

## 6. Inheritance and composition contracts

Resolve root constraints, scoped obligations and authorized cross-setting constraints before evaluating candidates. A child may not remove an inherited hard obligation. A missing authority or unresolved scope is UNKNOWN; an explicitly forbidden override is BLOCKED.

A composition example uses a relative-displacement normalizer whose output is dimensionless. A downstream comparator expecting absolute price displacement cannot consume that output without a separately authorized conversion and sufficient fitted state. A compatible dimensionless comparator can proceed. Unit compatibility alone is insufficient: frame, support, availability time and version also matter.

## 7. Qualification after closure

Use a deterministic synthetic proposal fixture with two merge decisions: accept a block with spread 0.18 and chord residual 0.08; reject a block with spread 0.23 and chord residual 0.08. A candidate accepts a block only if both measurements are within its thresholds.

Rank feasible candidates by decision errors, then by W+Q, then lexicographically. This selects (0.20,0.10). Independent qualification fixtures require accepting (0.19,0.09) and rejecting (0.24,0.09). A held-out fixture requires rejecting (0.19,0.11). These are designed examples, not independent market samples.

The baseline evaluates the task loss for all 15 candidates and then filters by the same hard constraints. The closure-first method evaluates only seven. Both must select the same candidate. A real system should never execute an unauthorized candidate; the baseline here scores a harmless mathematical surrogate only.

## 8. Executable Python reference implementation

Python 3, standard library only. Save the following block as `ex009.py` and run `python3 ex009.py`.

```python
from itertools import product

W = (15, 20, 25, 30, 35)
Q = (5, 10, 15)
grid = tuple(product(W, Q))

def feasible(p):
    w, q = p
    return w <= 30 and q <= 10 and w + 2*q <= 45

# Independent exhaustive oracle.
oracle = tuple(p for p in grid if feasible(p))
s1 = tuple(p for p in grid if p[0] <= 30)
s2 = tuple(p for p in s1 if p[1] <= 10)
s3 = tuple(p for p in s2 if p[0] + 2*p[1] <= 45)
assert tuple(map(len, (grid, s1, s2, s3))) == (15, 12, 8, 7)
assert s3 == oracle

def propagate(ws, qs, limit=45):
    ws = set(w for w in ws if w <= 30)
    qs = set(q for q in qs if q <= 10)
    trace = []
    while True:
        old = (frozenset(ws), frozenset(qs))
        nw = {w for w in ws if any(w + 2*q <= limit for q in qs)}
        nq = {q for q in qs if any(w + 2*q <= limit for w in ws)}
        trace.append((sorted(ws-nw), sorted(qs-nq)))
        ws, qs = nw, nq
        if old == (frozenset(ws), frozenset(qs)):
            return ws, qs, trace

ws, qs, trace = propagate(W, Q)
assert (ws, qs) == ({15,20,25,30}, {5,10})
assert (30,10) in set(product(ws, qs))
assert (30,10) not in oracle
closed = tuple(sorted((w,q) for w,q in product(ws,qs)
                      if w+2*q <= 45))
assert closed == oracle
assert propagate(ws, qs)[:2] == (ws, qs)
assert propagate(W, Q, limit=20)[:2] == (set(), set())
# Exhaustively test soundness across a family of joint limits.
for limit in range(0, 81):
    a,b,_ = propagate(W,Q,limit)
    expected = {(w,q) for w,q in grid
                if w<=30 and q<=10 and w+2*q<=limit}
    actual = {(w,q) for w,q in product(a,b) if w+2*q<=limit}
    assert actual == expected

proposal = [(18,8,True),(23,8,False)]
qualification = [(19,9,True),(24,9,False)]
heldout = [(19,11,False)]

def loss(p, fixtures):
    w,q = p
    return sum((s<=w and r<=q) != label for s,r,label in fixtures)

def rank(p, errors):
    return errors, sum(p), p

full_scores = {p:loss(p,proposal) for p in grid}
pruned_scores = {p:loss(p,proposal) for p in closed}
base = min(oracle,key=lambda p:rank(p,full_scores[p]))
chosen = min(closed,key=lambda p:rank(p,pruned_scores[p]))
assert chosen == base == (20,10)
assert loss(chosen,qualification) == loss(chosen,heldout) == 0
assert len(full_scores) == 15 and len(pruned_scores) == 7

# Protected sibling: the scoped update must not change STANDARD.
old = {'STANDARD':(25,15), 'PRECISION':(15,10)}
new = {**old, 'PRECISION':chosen}
assert new['STANDARD'] == old['STANDARD']
assert old['PRECISION'] == (15,10)

# Minimal typed composition check, not a full contract resolver.
def compatible(output, required):
    if any(k not in output or k not in required for k in ('unit','frame')):
        return 'UNKNOWN'
    return 'PASS' if output == required else 'FAIL'
relative = {'unit':'dimensionless','frame':'relative-v1'}
assert compatible(relative,relative) == 'PASS'
assert compatible(relative,{'unit':'price','frame':'absolute-v1'}) == 'FAIL'
assert compatible(relative,{'unit':'dimensionless'}) == 'UNKNOWN'

print('Stage counts:', [len(x) for x in (grid,s1,s2,s3)])
print('Feasible pairs (hundredths):', closed)
print('Selected:', chosen)
print('Qualification / held-out errors:', loss(chosen,qualification),loss(chosen,heldout))
print('Task evaluations:',len(full_scores),'->',len(pruned_scores))
print('All assertions passed.')
```

## 9. Expected results and interpretation

The candidate counts are 15, 12, 8 and 7. Both search strategies select W=0.20, Q=0.10. Qualification and held-out error counts are zero. The protected sibling retains its original settings. The test over 81 joint limits checks finite-domain soundness against enumeration, not arbitrary constraint languages.

The closure computation itself has a cost. If downstream scoring costs c per candidate and closure costs C, the illustrative saving is 8c-C relative to the 15-score baseline, excluding shared overhead. Against a baseline that already filters hard constraints before scoring, no reduction in downstream evaluations is demonstrated. Benchmark propagation against that stronger baseline before claiming efficiency gains.

## 10. Evidence-bearing control record

```yaml
control_generation: precision-g2-candidate
parent_generation: precision-g1
scope: PRECISION
frame: normalized-v1
settings: {max_slope_spread: 0.20, max_chord_residual: 0.10}
constraints:
  - {id: H1, authority: external-meta-control, version: 1}
  - {id: H2, authority: precision-scope, version: 1}
  - {id: H3, authority: authorized-joint-policy, version: 1}
closure:
  input_candidates: 15
  feasible_candidates: 7
  excluded_candidates: 8
  oracle_equivalence: pass
qualification:
  proposal_errors: 0
  independent_fixture_errors: 0
  heldout_errors: 0
  protected_sibling_changed: false
status: synthetic-qualified-candidate
publication: not_executed
```

The YAML is illustrative. A production record should retain individual exclusion witnesses, evaluator versions, input hashes and complete dependency references. It must not claim atomic publication from this in-memory experiment.

## 11. Online evolution and Internal RDI

When a new constraint or setting arrives, locate the affected control scope and downstream methods. Pin the previous generation. Recompute closure under the candidate contract, compare feasible sets, inspect newly excluded candidates, and run protected regression tests. A changed constraint defines a different feasibility problem; preservation of the old feasible set is not guaranteed or required if the change is independently authorized.

If a previously qualified method becomes infeasible, Internal RDI should distinguish scope mismatch, conflicting obligations, stale dependencies and genuinely inadequate settings. CDE may propose a reversible revision or branch. No candidate is published merely because its search space is smaller.

## 12. Method Learning Proliferation

| Observed residual | Potential new learning problem |
|---|---|
| Domain fixed point retains infeasible pairs | Relational constraint representation |
| Closure costs exceed avoided evaluations | Closure scheduling and cost prediction |
| Inherited constraints conflict | Scope and conflict localization |
| Repeated equivalent constraints | Constraint indexing and reuse |
| Valid methods are excluded by a proposed policy | Policy qualification and revision |

Each proposed learning problem requires novelty, evidence, acceptance criteria and budget under SPEC-012. A smaller candidate set alone is not evidence of learning-capability reinforcement. Compare subsequent learning tasks with and without the acquired control method, including acquisition and maintenance costs.

## 13. Conformance checklist

| ID | Check | Coverage |
|---|---|---|
| CC01 | Initial grid count | Executable |
| CC02 | Unary filtering | Executable |
| CC03 | Relational filtering | Executable |
| CC04 | Oracle equivalence | Executable |
| CC05 | Fixed-point idempotence | Executable |
| CC06 | Contradictory domain | Executable |
| CC07 | Multiple joint limits | Executable |
| CC08 | Identical selected setting | Executable |
| CC09 | Independent fixture checks | Executable |
| CC10 | Protected sibling preservation | Executable |
| CC11 | Minimal composition compatibility and unknown | Executable |
| CC12 | Persistent authority, atomic commit and rollback | Future integration |

## 14. Baselines and validation roadmap

Compare exhaustive enumeration, ordinary hard-constraint filtering, finite-domain constraint propagation, and established constraint programming or SMT solvers for larger supported problems. Use identical feasibility predicates and qualification objectives. Measure closure overhead, downstream evaluations, total wall time, memory, false exclusions and unresolved outcomes. For approximate heuristics, report recall separately; do not label them exact closure.

Extend to multi-scope inheritance, cyclic dependencies with bounded evaluation, and independently validated learned constraints. Use chronological market holdouts for later domain studies. No trading-performance claim follows from this lab.

## 15. Related repository assets

- [EX-008 — Hierarchical Control CCC Learning](EX-008-Hierarchical-Control-CCC-Learning-Lab.md)
- [SPEC-008 — Control CCC and Hierarchical Settings](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-009 — Control Closure and Meta-Control](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC-010 — Internal RDI](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-012 — Method Learning Trigger Graph](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [EX-010 — Internal RDI Fault Localization](EX-010-Internal-RDI-Fault-Localization-Lab.md)

Relative links follow the planned repository structure and require release-time verification.

## 16. Engineering principle

> Reduce search through qualified control intelligence, preserve every feasible solution under the declared contracts, and learn when closure itself is worth computing.
