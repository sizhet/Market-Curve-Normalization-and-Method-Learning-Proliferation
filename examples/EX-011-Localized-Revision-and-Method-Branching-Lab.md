# EX-011 — Localized Revision and Method Branching Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Executable synthetic MVP experiment; not empirical market validation.

![Localized evolution and preservation of acquired intelligence](../figures/Fig-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.png)

## 1. Purpose

This lab connects Internal RDI to CDE-mediated evolution. A residual should initiate a bounded investigation rather than automatically overwrite an existing method. The experiment distinguishes correction of a defective fitted state, specialization of a method contract, branching of a structural family, and reconstruction when dependency locality cannot be established.

The central principle is to preserve acquired intelligence without treating it as immutable. Preservation is conditional on continuing qualification. An invalidated method must not remain operational merely because it was previously accepted.

## 2. Research questions

- Can a faulty fitted state be corrected without changing a qualified method definition?
- Can a new structural family be added without degrading existing family membership decisions?
- Can relaxing a threshold conceal a structural residual without resolving it?
- Can dependency reachability determine the minimum known impact scope?
- Can candidate intelligence remain isolated until independent qualification and regression checks succeed?

## 3. Fixed contracts and evidence

Use a relative-displacement perspective with positive baseline, normalized progress u = [0, 0.5, 1], and v_i = (y_i - y_0)/y_0. Retain the original baseline and observations. The common representative F0 is [0, 0.02, 0.04]. Membership requires maximum absolute residual <= 0.005. All fixtures share the same normalized support; no interpolation or extrapolation is needed.

| Fixture | Raw Y | Role | Expected family |
|---|---|---|---|
| A | 100,102,104 | Protected positive | F0 |
| B | 200,204,208 | Protected positive | F0 |
| C | 100,103,104 | Branch discovery | F1 candidate |
| D | 50,51,52 | Protected positive | F0 |
| J | 200,206,208 | Branch qualification | F1 |
| K | 50,51.5,52 | Held-out branch positive | F1 |
| G | 100,104,108 | Negative control | Neither |
| E | 0,2,4 | Domain negative | Abstain |

These are deliberately constructed fixtures, not statistically independent market samples. Expected labels are fixed before evaluation. C alone defines the candidate F1 representative [0,0.03,0.04]; J and K are not used to fit it. The common normalization method R@1 remains unchanged throughout family branching.

## 4. Evolution decision semantics

| Operation | Required evidence | Protected boundary |
|---|---|---|
| REVISE | Contract violation and supported correction | Unaffected method contracts |
| SPECIALIZE | Explicit narrower applicability and independent evidence | Parent obligations |
| BRANCH | Distinct qualified structural or method scope | Existing valid branches |
| COMPLETE | Demonstrated missing capability | Existing interfaces |
| INVALIDATE | Evidence that prior qualification no longer holds | Historical evidence |
| RECONSTRUCT | Global impact or insufficient dependency knowledge | Rebuild from retained evidence |
| DEFER | Insufficient evidence or budget | No unauthorized publication |

A family branch is not automatically a new normalization method. A new method requires a distinct transformation or selection contract and independent qualification.

## 5. Experiment A — localized revision

Inject a fitted anchor of 200 into A, although its declared anchor is 100. The resulting normalized curve is [-0.5,-0.49,-0.48]. Its residual against F0 is 0.52. Restore the anchor to 100 in an isolated replay. The residual becomes zero. The method definition, B and D, and F0 remain unchanged.

The intervention supports an anchor mismatch explanation in this controlled fixture. It does not establish that every similar residual has the same cause. A production repair must also verify provenance and invalidate dependent cached results.

## 6. Experiment B — distinguish repair from acceptance relaxation

C normalizes to [0,0.03,0.04]. Its residual against F0 is 0.01. Replaying the correct method leaves this residual unchanged. Raising the tolerance to 0.012 makes C pass but also changes the membership contract. This is not a numerical repair. Under the fixed authorized tolerance, the relaxation is an unapproved control delta.

Replacing F0 by C's representative would make A, B and D fail. This is a protected regression, not acceptable evolution under the experiment's objective.

## 7. Experiment C — structural branching

Construct F1 from C as a candidate. Qualify against J and protected A/B/D plus negative G. Evaluate K only after the candidate is fixed. F1 accepts J and K, while F0 retains A/B/D. G remains outside both families. E remains a domain abstention.

The two representatives are separated by 0.01. Because the tolerance is 0.005, their closed acceptance regions can touch. A midpoint curve [0,0.025,0.04] belongs to both under the numerical predicate. Dispatch must return AMBIGUOUS rather than silently choose a branch. The experiment does not claim disjoint family geometry.

## 8. Experiment D — method specialization

To distinguish family growth from method growth, propose a separate candidate dispatch method R-small@1: the same relative transformation, but explicitly scoped to positive baselines <= 100. Its additional contract is a scope guard, not a new numerical formula. D and K are positive scope fixtures; B and E are negative scope fixtures. Qualification here establishes the guard on these fixtures only. It does not demonstrate that the specialization improves cost or accuracy. Keep it as a non-operational candidate until a distinct operational benefit and a conflict-resolution policy are established. R@1 remains the production method.

## 9. Dependency closure and CDE

Let W be the directly modified nodes and G a directed graph from prerequisites to dependents. The known impact set is I(W) = W union Reachable_G(W). A fitted-anchor change affects its normalization result, membership and dependent summaries. A family representative change affects membership decisions for every dependent query. Unknown or incomplete dependencies require conservative expansion or reconstruction.

A CDE proposal contains base generation, read/write sets, evidence, preconditions, candidate changes, qualification outcomes and rollback target. The reference implementation uses immutable in-memory generations. It does not implement durable transactions or external side-effect rollback.

## 10. Two-Ways CCC qualification

Forward qualification tests the proposed improvement on declared positive evidence. Reverse qualification challenges applicability, negative evidence, protected contracts and ambiguity. Mandatory UNKNOWN results block publication. A decrease in residual is neither necessary nor sufficient for an improvement in correctness.

For the branch experiment, forward evidence is J; reverse evidence is A/B/D and G. K is a held-out check. The midpoint fixture verifies explicit ambiguity handling rather than a forced family assignment.

## 11. Executable reference implementation

Python 3, standard library only. Run the following block as a standalone script. The implementation deliberately uses a small exact fixture set and a fixed candidate constructor.

```python
from dataclasses import dataclass
from collections import deque
from math import isclose

TAU = 0.005
EPS = 1e-12
RAW = {
    'A': (100,102,104), 'B': (200,204,208),
    'C': (100,103,104), 'D': (50,51,52),
    'J': (200,206,208), 'K': (50,51.5,52),
    'G': (100,104,108), 'E': (0,2,4),
}

def normalize(y, anchor=None):
    a = y[0] if anchor is None else anchor
    if y[0] <= 0 or a <= 0:
        return None
    return tuple((v-a)/a for v in y)

def residual(v, rep):
    if v is None:
        return None
    if len(v) != len(rep):
        raise ValueError('support mismatch')
    return max(abs(a-b) for a,b in zip(v,rep))

def accepts(v, rep, tau=TAU):
    r = residual(v,rep)
    return r is not None and r <= tau + EPS

@dataclass(frozen=True)
class Family:
    name: str
    rep: tuple

@dataclass(frozen=True)
class Generation:
    version: int
    families: tuple
    method: str = 'R@1'
    tau: float = TAU

def classify(v, gen):
    if v is None:
        return 'ABSTAIN'
    matches = [f.name for f in gen.families if accepts(v,f.rep,gen.tau)]
    if not matches:
        return 'UNRESOLVED'
    return matches[0] if len(matches)==1 else 'AMBIGUOUS'

F0 = Family('F0', (0,.02,.04))
g0 = Generation(0,(F0,))
V = {k:normalize(y) for k,y in RAW.items()}
protected = ('A','B','D')
assert all(classify(V[k],g0)=='F0' for k in protected)

# A: isolated fitted-state repair.
bad = normalize(RAW['A'],200)
fixed = normalize(RAW['A'],100)
assert isclose(residual(bad,F0.rep),.52)
assert isclose(residual(fixed,F0.rep),0)
assert g0.method == 'R@1'

# B: acceptance relaxation is not a numerical repair.
r = residual(V['C'],F0.rep)
assert isclose(r,.01)
assert not accepts(V['C'],F0.rep)
assert accepts(V['C'],F0.rep,.012)
assert isclose(residual(V['C'],F0.rep),r)
replacement = Generation(1,(Family('F0',V['C']),))
regressions = sum(classify(V[k],replacement)!='F0' for k in protected)
assert regressions == 3

# C: candidate branch, independently qualified before publication.
f1 = Family('F1',V['C'])
trial = Generation(1,g0.families+(f1,))
forward = classify(V['J'],trial)=='F1'
reverse = (all(classify(V[k],trial)=='F0' for k in protected)
           and classify(V['G'],trial)=='UNRESOLVED'
           and classify(V['E'],trial)=='ABSTAIN'
           and classify((0,.025,.04),trial)=='AMBIGUOUS')
assert forward and reverse
assert classify(V['K'],trial)=='F1'  # fixed candidate held-out check
# In-memory publication only; original generation remains immutable.
g1 = trial
assert g1.families[0] is g0.families[0]
assert g1.method == g0.method
assert len(g0.families)==1
assert classify(V['C'],g0)=='UNRESOLVED'
assert classify(V['C'],g1)=='F1'
assert classify(V['G'],g1)=='UNRESOLVED'
assert classify(V['E'],g1)=='ABSTAIN'

# D: scope guard candidate, not published.
def small_scope(y):
    return 0 < y[0] <= 100
assert small_scope(RAW['D']) and small_scope(RAW['K'])
assert not small_scope(RAW['B']) and not small_scope(RAW['E'])
assert g1.method == 'R@1'

# Known dependency impact; cycles handled by visited set.
def impact(graph, writes):
    seen = set(writes)
    queue = deque(writes)
    while queue:
        for child in graph.get(queue.popleft(),()):
            if child not in seen:
                seen.add(child)
                queue.append(child)
    return seen

G = {'anchor:A':('norm:A',), 'norm:A':('membership:A',),
     'membership:A':('summary:F0',), 'anchor:B':('norm:B',),
     'norm:B':('membership:B',), 'membership:B':('summary:F0',),
     'rep:F0':('membership:A','membership:B','membership:D'),
     'membership:D':('summary:F0',)}
assert impact(G,['anchor:A']) == {'anchor:A','norm:A','membership:A','summary:F0'}
assert impact(G,['rep:F0']) == {'rep:F0','membership:A','membership:B','membership:D','summary:F0'}
assert impact({'a':('b',),'b':('a',)},['a'])=={'a','b'}

print('Anchor repair:', round(residual(bad,F0.rep),3), '->', round(residual(fixed,F0.rep),3))
print('Tolerance relaxation: residual unchanged', round(r,3))
print('Replacement protected regressions:', regressions)
for k in RAW:
    print(k, classify(V[k],g0), '->', classify(V[k],g1))
print('Midpoint:', classify((0,.025,.04),g1))
print('All assertions passed.')
```

## 12. Expected and reproducible results

| Intervention | Residual / outcome | Decision |
|---|---|---|
| Restore A anchor | 0.520 to 0.000 | REVISE fitted state |
| Relax tolerance | 0.010 unchanged | Block unauthorized control change |
| Replace F0 | 3 protected regressions | Reject |
| Add F1 | J and K pass; 0 protected regressions | Qualified synthetic family branch |
| Midpoint query | Two matching families | AMBIGUOUS |
| Zero baseline | No valid relative transformation | ABSTAIN |
| R-small candidate | Scope fixtures pass | DEFER operational publication |

The old generation remains queryable. Logical rollback can select g0 again, but durable publication, concurrency and external effects are outside this experiment.

## 13. Illustrative CDE record

```yaml
delta_id: ex011-family-branch-001
base_generation: 0
operation: BRANCH
plane: knowledge
read_set: [F0, R@1, tolerance-005, evidence-C, evidence-J]
write_set: [F1, family-dispatch-generation-1]
protected_contracts: [F0, R@1, tolerance-005]
proposal_evidence: [C]
qualification_evidence: [J, A, B, D, G, E, midpoint]
held_out_evidence: [K]
qualification:
  forward: PASS
  reverse: PASS
  protected_regressions: 0
  ambiguity_policy: ABSTAIN_FROM_UNIQUE_ASSIGNMENT
publication: IN_MEMORY_ONLY
rollback_target: 0
```

This is an illustrative record, not a formally validated schema. A real write set must include all affected indexes, associations and exported contracts discovered by dependency closure.

## 14. Conformance checklist

| Check | Coverage |
|---|---|
| Correct anchor restoration | Executable |
| Residual independent of acceptance threshold | Executable |
| Protected replacement regression detected | Executable |
| Separate proposal and qualification fixtures | Executable |
| Held-out branch check | Executable |
| Existing representative identity preserved | Executable |
| Ambiguous family assignment explicit | Executable |
| Domain failure abstains | Executable |
| Specialization scope guard | Executable |
| Dependency reachability and cycle handling | Executable |
| Durable atomic commit and rollback | Deferred |
| Persistent evidence and complete dependency resolution | Deferred |

## 15. Baselines and method learning relay

Compare against full reconstruction, global representative replacement, global threshold relaxation, and ordinary versioned rule dispatch. The synthetic experiment demonstrates semantic preservation, not superiority over mature incremental computation or versioned configuration systems. Future benchmarks should measure end-to-end cost including dependency discovery, candidate qualification, maintenance and rollback.

Residuals may motivate new learning problems: anchor-selection repair, branch applicability discovery, ambiguity resolution, dependency-aware repair scheduling, and deciding when reconstruction is preferable. Each problem requires novelty checks, a bounded budget, acceptance criteria and independent evidence. A candidate branch is not evidence of autonomous method proliferation. A reusable diagnostic or selection method must be qualified separately, and reinforcement requires comparative evaluation on later tasks.

## 16. Related assets and limitations

- [Localized evolution paper](../papers/MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [Localized evolution protocol](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [Internal RDI lab](EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [Method learning proliferation lab](EX-012-Method-Learning-Proliferation-Lab.md)

The fixed tolerance, synthetic labels, branch constructor, dependency graph and scope guard are explicit design choices. The implementation does not discover arbitrary methods, infer causal explanations from observational market data, or establish trading profitability. Relative repository links are planned integration targets.

**Preserve qualified intelligence, revise demonstrated defects, branch when applicability diverges, and expand the computation whenever local evidence is insufficient.**
