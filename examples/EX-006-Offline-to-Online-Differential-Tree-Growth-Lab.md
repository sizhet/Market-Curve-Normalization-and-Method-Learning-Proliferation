# EX-006 — Offline-to-Online Differential Tree Growth Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Executed synthetic reference lab; proposed system integration

![Offline construction and online in-situ growth](../figures/Fig-008-Offline-Construction-and-Online-In-Situ-Growth.png)

## 1. Purpose

This lab connects offline bottom-up CCC construction to online top-down localization, in-situ delta qualification, and bottom-up propagation. It distinguishes the Object Composition Tree (part–whole) from the Knowledge Differential Tree (similarity–difference). A new observation modifies an object; a new curve supplies evidence to a knowledge family. Neither operation automatically authorizes a new method.

The central hypothesis is that qualified intelligence can be preserved while computation is localized to the affected support and dependency closure. The executable demonstration tests a narrow append-only case, not arbitrary incremental tree maintenance.

## 2. Prerequisites and contracts

Read [EX-003](EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md), [EX-005](EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md), [SPEC-005](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md), and [SPEC-006](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md). The dispatch and evolution extensions follow SPEC-007 and SPEC-011.

Use Python 3.10+ with the standard library only. No external data, network, or trading execution is required. All data are synthetic.

## 3. Offline construction

Use unit-spaced time and absolute displacement in a frozen frame. Initial observations are y = [0, 1, 2, 4, 6], with elementary slopes [1, 1, 2, 2]. Support [a,b) denotes elementary edges; endpoints a and b are both needed for chord evaluation.

A block qualifies if its whole-support slope spread is at most 0.25 and its maximum observed chord residual is at most 0.15. Both predicates are mandatory. The deterministic policy scans left to right, extending the current last block when qualified, otherwise creating a singleton. A heterogeneous root conceptually contains the resulting frontier and all transitions. The executable representation is a frontier of immutable blocks, not a fully persisted tree.

Initial frontier: [0,2), [2,4). Boundary slope delta is +1. Preserve the raw points, elementary slopes, support and versioned control settings. The root chord is not a substitute for the heterogeneous children.

## 4. Online observation sequence

| Event | Observation | Expected frontier | Interpretation |
|---|---|---|---|
| Offline | (0,0)…(4,6) | [0,2), [2,4) | Two homogeneous blocks |
| APPEND | (5,8) | [0,2), [2,5) | Extend last block |
| APPEND | (6,9) | [0,2), [2,5), [5,6) | New block; transition -1 |
| REVISE | (1,1) → (1,1.4) | [0,1), [1,2), [2,5), [5,6) | Conservative rebuild |

The first append changes only the last block and conceptual ancestors. The second fails whole-support qualification of the extended last block: its slope spread is 1, above 0.25. Keep the previous block and create a new elementary block. This is object composition, not method-family branching.

## 5. Top-down localization and dependency closure

A production tree first locates the tail support using its root and variable-size block index. The lab uses the last frontier element directly as a simplified equivalent for a known append. For a write set W, the affected set includes W and all reachable dependent objects in the versioned dependency graph. This may include ancestors, links, family memberships, fitted transformations and dispatch records. Unknown dependencies require conservative expansion or abstention.

The append algorithm is equivalent to a full replay of the same deterministic policy by induction: a replay of the prefix yields the existing frontier, and the next edge applies exactly the same transition. This argument requires unchanged prefix observations, frame, policy and controls. It does not apply to arbitrary insertions or revisions.

## 6. Raw locality versus derived locality

A tail append can invalidate earlier normalized coordinates. With duration normalization, the coordinate of t=1 changes from 1/4 to 1/5 after extending the initial window. A frozen causal frame avoids that particular global dependency, but does not remove other dependencies. A late correction at t=1 changes two adjacent slopes and can alter subsequent greedy decisions. This lab deliberately uses a full rebuild for correction rather than claiming a safe minimal update.

## 7. Knowledge Differential Tree growth

Use a separate normalized comparison frame with grid [0, 0.5, 1]. The existing family F0 has frozen representative [0, 0.02, 0.04], seeded by A. The tolerance is 0.005 in relative-displacement units.

| Incoming curve | Values | Max residual | Decision |
|---|---|---:|---|
| B | 0, .02, .04 | 0 | Admit to F0 under lab predicate |
| C | 0, .03, .04 | .01 | Unresolved candidate |
| D | 0, .02, .04 | 0 | Admit to F0 under lab predicate |
| G | 0, .04, .08 | .04 | Unresolved candidate |

A coarse endpoint screen can reject G but cannot qualify C. Full grid comparison rejects C. These are exact residuals for the declared piecewise-linear common grid, not for unknown between-sample market behavior. Candidate records preserve evidence without automatically establishing a new qualified family or normalization method. The representative remains frozen; adaptive representative updates would require requalification of affected members.

## 8. CDE transaction design

Separate evidence admission from intelligence publication. An observation may be accepted while its interpretation remains pending. A proposed delta pins the base generation, read and write sets, controls, dependencies and evidence. Execute in isolation, compare against the declared reference, then publish atomically only if preconditions still hold. A failed experiment preserves the old generation and records the residual. Logical rollback does not erase observations or undo external effects.

Illustrative record (not a machine-validated schema):

```yaml
delta_id: ex006-append-01
base_generation: g0
operation: EXTEND
observation: {x: 5, y: 8}
frame: frozen-unit-time-absolute-displacement
read_support: [[2, 4]]
write_support: [[2, 5]]
control: {max_slope_spread: 0.25, max_chord_residual: 0.15}
protected_support: [[0, 2]]
required_checks: [whole_support, coverage, replay_equivalence, version_match]
status: candidate
```

The record is a design example. The Python lab checks numerical and structural invariants but does not implement transactional storage, concurrency or a complete dependency registry.

## 9. Executable reference implementation

Save the following block as `ex006.py` and run `python ex006.py`.

```python
from dataclasses import dataclass
from math import isclose

W,Q=.25,.15
@dataclass(frozen=True)
class Block:
    a:int
    b:int
    slopes:tuple
    error:float

def block(y,a,b):
    s=tuple(y[i+1]-y[i] for i in range(a,b))
    m=(y[b]-y[a])/(b-a)
    e=max(abs(y[i]-y[a]-m*(i-a)) for i in range(a,b+1))
    return Block(a,b,s,e)

def valid(b):
    return max(b.slopes)-min(b.slopes)<=W+1e-12 and b.error<=Q+1e-12

def rebuild(y):
    out=[]
    for i in range(len(y)-1):
        out=append_edge(y,out,i)
    return out

def append_edge(y,old,i):
    if old:
        candidate=block(y,old[-1].a,i+1)
        if valid(candidate):
            return old[:-1]+[candidate]
    return old+[block(y,i,i+1)]

def signature(bs):
    return [(b.a,b.b) for b in bs]

def residual(y,ref):
    assert len(y)==len(ref)
    return max(abs(a-b) for a,b in zip(y,ref))

# Object-plane experiment: frozen unit time and absolute displacement.
y=[0,1,2,4,6]
frontier=rebuild(y)
assert signature(frontier)==[(0,2),(2,4)]
for v,expected in [(8,[(0,2),(2,5)]),(9,[(0,2),(2,5),(5,6)])]:
    old=frontier
    y=y+[v]
    frontier=append_edge(y,old,len(y)-2)
    assert signature(frontier)==expected
    assert frontier==rebuild(y)
    assert frontier[0] is old[0]
    assert sum(b.b-b.a for b in frontier)==len(y)-1
    print('append',v,signature(frontier),'reused',sum(any(b is a for a in old) for b in frontier))
# Late correction: conservative rebuild; old generation remains intact.
old_y=tuple(y); old_frontier=tuple(frontier)
corrected=list(y); corrected[1]=1.4
new=rebuild(corrected)
assert signature(new)==[(0,1),(1,2),(2,5),(5,6)]
assert old_y[1]==1 and old_frontier[0].b==2
print('correction',signature(new))
# Endpoint-dependent framing changes earlier coordinates.
assert not isclose(1/4,1/5)
# Knowledge-plane experiment: frozen representative, common grid.
ref=(0,.02,.04); tol=.005
queries={'B':(0,.02,.04),'C':(0,.03,.04),'D':(0,.02,.04),'G':(0,.04,.08)}
qualified=['A']; pending={}; seen=set()
for key,yq in queries.items():
    assert key not in seen; seen.add(key)
    r=residual(yq,ref)
    if r<=tol: qualified.append(key)
    else: pending[key]=r
    print('dispatch',key,round(r,3),'PASS' if r<=tol else 'CANDIDATE')
assert qualified==['A','B','D'] and set(pending)=={'C','G'}
assert isclose(pending['C'],.01) and isclose(pending['G'],.04)
assert ref==(0,.02,.04)
# Coarse endpoint screening rejects G but cannot qualify C.
assert abs(queries['C'][-1]-ref[-1])<=tol
assert abs(queries['G'][-1]-ref[-1])>tol
print('all assertions passed')
```

## 10. Observed execution results

The reference implementation was executed during preparation of this lab. All assertions passed.

```text
append 8 [(0, 2), (2, 5)] reused 1
append 9 [(0, 2), (2, 5), (5, 6)] reused 2
correction [(0, 1), (1, 2), (2, 5), (5, 6)]
dispatch B 0 PASS
dispatch C 0.01 CANDIDATE
dispatch D 0 PASS
dispatch G 0.04 CANDIDATE
all assertions passed
```

Reused means Python object identity of an unchanged immutable block. It does not measure CPU savings. The implementation rescans the last block to compute its exact chord residual and copies a frontier list; it therefore does not establish constant-time or sublinear updates. A long homogeneous tail may require scanning the entire curve.

## 11. Qualification and preservation

Forward qualification tests whether the new observation is covered and the new block satisfies its contract. Reverse qualification checks that protected prefix blocks are unchanged and that the incremental frontier equals the deterministic replay. A family admission must independently pass the declared membership predicate. Neither membership nor a successful append implies generalization to other markets.

The lab's family decisions are numerical predicate decisions, not independently validated production family qualifications. In particular, a single counterexample is insufficient to establish a new method. A branch proposal needs a testable applicability predicate, independent evidence and regression evaluation.

## 12. Internal RDI and further method learning

| Residual | Directional guidance | Candidate learning problem |
|---|---|---|
| Tail extension fails | Locate transition and preserve prefix | Transition-sensitive composition |
| Global frame changes | Expand dependency scope | Causal framing selection |
| Late correction changes boundaries | Replay affected policy or rebuild | Incremental repair localization |
| Coarse screen misses C | Refine comparison | Granularity selection |
| Candidate family has insufficient evidence | Retain unresolved evidence | Branch applicability learning |
| Tail scan grows expensive | Measure cost and explore certified summaries | Incremental summary learning |

Each candidate must pass novelty, testability, evidence and budget gates before admission to the trigger graph of SPEC-012. These are proposed learning problems, not learned methods.

## 13. Conformance checklist

| Check | Status |
|---|---|
| Initial deterministic frontier | Executed |
| Qualified append extension | Executed |
| Failed merge creates new block | Executed |
| Append equals full replay | Executed |
| Prefix object identity preserved | Executed |
| Complete append support coverage | Executed |
| Correction rebuild and old snapshot preservation | Executed |
| Endpoint-dependent frame counterexample | Executed |
| Frozen family representative preserved | Executed |
| Family residual and coarse-screen counterexample | Executed |
| Persistent index and dependency closure | Planned |
| Atomic commit, concurrent version checks and rollback | Planned |

## 14. Baselines and measurement plan

Compare deterministic full replay, incremental append, and a conventional online segmentation baseline under identical framing, thresholds and evidence. Measure wall time, elementary points inspected, allocations, index maintenance, memory, qualification errors and regression violations. Report cumulative costs including construction and maintenance. Use fixed seeds, multiple curve lengths and transition frequencies, and separate chronological evaluation. Compare exact frontier equality only for the same deterministic policy; other policies require semantic contract comparison. Do not infer speedup from reused block count alone.

## 15. Extensions and relay

Implement actual versioned Object and Knowledge Trees, variable-size block lookup, explicit transition records, immutable evidence IDs and a dependency graph. Add INSERT_LATE, RETRACT and POLICY_CHANGE, with idempotency and knowledge-time cutoffs. Test duplicate delivery, stale versions, missing dependencies, failed publication and replay after restart. Add adaptive family representatives only with independent qualification and affected-member revalidation. Relay to EX-007 for growing normalization dispatch and EX-011 for localized method revision and branching.

## 16. Conclusion

Offline construction and online growth are complementary. Bottom-up construction supplies reusable qualified structure; top-down localization selects the support that may need change; delta qualification determines whether a change is admissible; bottom-up propagation updates dependent intelligence. The synthetic execution demonstrates this principle for a restricted deterministic append policy and a frozen family predicate. Persistent tree growth, cross-plane transactions, performance advantages and real-market generalization remain open engineering tasks.

> Preserve qualified structure, localize the actual dependency impact, and expand computation whenever the evidence requires it.
