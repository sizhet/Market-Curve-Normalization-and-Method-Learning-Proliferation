# EX-010 — Internal RDI Fault Localization Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Synthetic executable reference lab; not empirical market validation.

![Internal RDI and cross-plane fault localization](../figures/Fig-012-Internal-RDI-and-Cross-Plane-Fault-Localization.png)

## 1. Purpose

Internal Residual and Directional Intelligence (RDI) turns a failed computation into a bounded diagnostic and learning problem. Instead of restarting the entire normalization system, it identifies potentially affected intelligence, proposes competing explanations, and selects evidence-bearing next computations. This lab demonstrates a small deterministic instance of the protocol in SPEC-010. It distinguishes observed residual, suspected source, downstream impact, and supported explanation.

## 2. Research questions

- Can a trace and dependency graph narrow diagnostic candidates without excluding known injected faults?
- Can controlled interventions distinguish a wrong transformation from a genuine structural difference?
- Can a control change alter acceptance without repairing the underlying representation?
- Can qualified intelligence be preserved while unresolved evidence generates a new learning problem?

## 3. Five logical planes

| Plane | Diagnostic target |
|---|---|
| Object | Observation support, elementary CCC, transitions, composition |
| Knowledge | Common CCC, family membership, representative |
| Method | Applicability, fitted state, transformation, dispatch |
| Control | Effective settings, inherited constraints, comparison policy |
| Diagnostic | Trace, hypotheses, experiment selection, evidence sufficiency |

CDE supplies reversible, versioned changes across these planes. This lab uses isolated immutable input tuples rather than a persistent CDE engine.

## 4. Synthetic fixtures and oracle

All curves use progress coordinates (0, 0.5, 1). The requested perspective is relative displacement with positive baseline. The frozen family representative is (0, 0.02, 0.04), with tolerance 0.005. The protected fixtures A and B have different price levels but identical relative displacement.

| Fixture | Raw Y | Intended role |
|---|---|---|
| A | 100, 102, 104 | Protected positive |
| B | 200, 204, 208 | Protected positive |
| C | 100, 103, 104 | Genuine shape difference |
| E | 0, 2, 4 | Relative method domain failure |

The declared transformation is v_i = (y_i - y_0)/y_0. The numerical residual is max_i |v_i - C*_i|. Because these fixtures share knots and piecewise-linear interpolation, this is also their supremum distance. No claim is made about unobserved market behavior between samples.

## 5. Fault injection and negative controls

| Case | Intervention in test fixture | Expected diagnostic result |
|---|---|---|
| F1 | Use anchor 200 instead of 100 for A | Method fitted-state mismatch |
| F2 | Use effective tolerance 0.001 instead of authorized 0.005 on near curve N=(100,102.3,104) | Control mismatch |
| F3 | Reuse A's normalized result for C | Stale dependency/cache; false acceptance |
| F4 | Correct execution on C | Structural difference, not a method fault |
| F5 | Request relative normalization on E | Domain abstention; no silent perspective switch |
| F6 | Omit required trace | Unknown; request evidence |

F4 and F5 are negative controls: not every failure is a defect. F3 demonstrates why diagnosis cannot rely exclusively on large numerical residuals.

## 6. Diagnostic record

Use F = (O, M, C, R, L, Delta, E), where O is the observation snapshot, M the method and fitted state, C the effective control, R the observed residual, L the localization result, Delta the proposed intervention, and E the evidence. The record must distinguish the requested contract from the observed execution state.

```yaml
case_id: F1
snapshot: A@1
method: relative-displacement@1
expected_anchor: 100
observed_anchor: 200
control_tolerance: 0.005
residual: 0.52
hypotheses: [anchor_mismatch, structural_difference]
experiment: replay_with_declared_anchor
status: supported_in_synthetic_fixture
publication: not_committed
```

The record is illustrative, not schema-validated.

## 7. Phase I — localization

First verify support, perspective, input identity, trace completeness and method domain. Compare the recorded anchor and control against the pinned contract. A stale input identity is a dependency residual even when the numerical output passes. Missing mandatory trace yields UNKNOWN rather than a guessed diagnosis.

For a proposed write set W, the downstream impact is I(W) = W union Reachable_G(W). This is not the set of causes. A separate upstream traversal can suggest possible sources; a complete trace is needed to exclude alternatives. Unknown dependencies require conservative expansion or abstention.

## 8. Phase II — controlled qualification

![Diagnostic method learning and controlled delta experiments](../figures/Fig-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.png)

Replay the same input with one declared change at a time. Keep the perspective, representative and evaluation metric fixed. Compare both numerical residual and acceptance. A control-only intervention may change acceptance without changing the residual. Check protected A/B fixtures before proposing publication. A supported diagnosis in this synthetic deterministic environment does not establish general causal identification under hidden confounding.

## 9. Executable reference implementation

Python 3, standard library only. Save this block as `ex010.py` and run `python3 ex010.py`.

```python
from dataclasses import dataclass, replace
from math import isclose

CURVES = {'A': (100,102,104), 'B': (200,204,208),
          'C': (100,103,104), 'N': (100,102.3,104),
          'E': (0,2,4)}
REP = (0,.02,.04)
TOL = .005
EPS = 1e-12

@dataclass(frozen=True)
class Trace:
    query: str
    source: str
    anchor: float
    tolerance: float = TOL
    complete: bool = True

@dataclass(frozen=True)
class Result:
    residual: float | None
    accepted: bool | None
    status: str

def execute(t):
    if not t.complete:
        return Result(None,None,'UNKNOWN')
    if CURVES[t.query][0] <= 0 or t.anchor <= 0:
        return Result(None,None,'DOMAIN_ABSTAIN')
    values = tuple((y-t.anchor)/t.anchor for y in CURVES[t.source])
    r = max(abs(a-b) for a,b in zip(values,REP))
    return Result(r,r <= t.tolerance+EPS,'EVALUATED')

def clean(q):
    return Trace(q,q,CURVES[q][0])

def localize(t):
    if not t.complete:
        return ('TRACE_MISSING',)
    if CURVES[t.query][0] <= 0:
        return ('DOMAIN_FAILURE',)
    candidates = []
    if t.source != t.query:
        candidates.append('DEPENDENCY_STALE')
    if t.anchor != CURVES[t.query][0]:
        candidates.append('ANCHOR_MISMATCH')
    if not isclose(t.tolerance,TOL,abs_tol=EPS):
        candidates.append('CONTROL_MISMATCH')
    if execute(t).accepted is False:
        candidates.append('STRUCTURAL_DIFFERENCE')
    return tuple(candidates)

GRAPH = {'observation': {'fitted_state','elementary'},
         'fitted_state': {'normalized'},
         'normalized': {'elementary','comparison'},
         'elementary': {'composition'},
         'composition': {'comparison'},
         'representative': {'comparison'},
         'control': {'comparison'},
         'comparison': {'membership'},
         'membership': {'diagnostic'}}

def impact(writes):
    seen = set(writes)
    todo = list(writes)
    while todo:
        for child in GRAPH.get(todo.pop(),set()):
            if child not in seen:
                seen.add(child)
                todo.append(child)
    return seen

cases = {
    'F1': replace(clean('A'),anchor=200),
    'F2': replace(clean('N'),tolerance=.001),
    'F3': replace(clean('C'),source='A'),
    'F4': clean('C'),
    'F5': clean('E'),
    'F6': replace(clean('A'),complete=False),
}
protected = tuple(execute(clean(q)) for q in ('A','B'))
for name,t in cases.items():
    print(name, execute(t), localize(t))

# Isolated interventions; never modify the original trace.
f1 = cases['F1']
r1 = execute(replace(f1,anchor=100))
assert isclose(execute(f1).residual,.52)
assert r1.accepted and isclose(r1.residual,0,abs_tol=EPS)
assert 'ANCHOR_MISMATCH' in localize(f1)

f2 = cases['F2']
r2 = execute(replace(f2,tolerance=TOL))
assert execute(f2).accepted is False and r2.accepted
assert isclose(r2.residual,.003)
assert isclose(r2.residual,execute(f2).residual)
assert 'CONTROL_MISMATCH' in localize(f2)

f3 = cases['F3']
r3 = execute(replace(f3,source='C'))
assert execute(f3).accepted and r3.accepted is False
assert isclose(r3.residual,.01)
assert 'DEPENDENCY_STALE' in localize(f3)

f4 = cases['F4']
assert localize(f4) == ('STRUCTURAL_DIFFERENCE',)
assert isclose(execute(f4).residual,.01)
# Unauthorized relaxed threshold is sandbox-only, not a repair.
relaxed = execute(replace(f4,tolerance=.012))
assert relaxed.accepted and isclose(relaxed.residual,.01)
assert execute(f4).accepted is False
assert execute(cases['F5']).status == 'DOMAIN_ABSTAIN'
assert execute(cases['F6']).status == 'UNKNOWN'
assert localize(cases['F6']) == ('TRACE_MISSING',)
assert impact({'control'}) == {'control','comparison','membership','diagnostic'}
assert 'membership' in impact({'fitted_state'})
assert 'representative' not in impact({'fitted_state'})
assert protected == tuple(execute(clean(q)) for q in ('A','B'))
assert all(r.accepted for r in protected)
print('All assertions passed.')
```

## 10. Expected results

| Case | Before residual | After controlled replay | Interpretation |
|---|---:|---:|---|
| F1 | 0.52 | 0 | Correcting anchor restores expected output |
| F2 | 0.003 | 0.003 | Authorized tolerance restores acceptance, not shape |
| F3 | 0 | 0.01 | Correcting stale source exposes hidden difference |
| F4 | 0.01 | 0.01 | Genuine shape difference remains |
| F5 | N/A | N/A | Domain abstention |
| F6 | N/A | N/A | Evidence insufficient |

For F4, the slopes are 0.06 and 0.02 rather than the representative's 0.04 and 0.04. A transition-aware candidate representation may be useful, but one curve does not qualify a new family. Raising tolerance to 0.012 in a sandbox changes acceptance only; it is not a qualified control revision.

## 11. Directional guidance

| Supported finding | Next computation | Candidate evolution |
|---|---|---|
| Anchor mismatch | Replay with correct fitted state; inspect fit provenance | REVISE |
| Control mismatch | Resolve inherited authorized settings | REVISE |
| Stale source | Invalidate stale result; replay dependent nodes | INVALIDATE / REVISE |
| Structural difference | Preserve evidence; compare transition-aware candidates | BRANCH candidate |
| Domain failure | Ask for authorized perspective or new applicable method | COMPLETE candidate |
| Trace missing | Recover mandatory evidence | DEFER |

Do not treat an increased acceptance rate as a successful repair when correctness requires rejection. F3 is an explicit example of this principle.

## 12. Two-Ways CCC qualification

Forward qualification predicts the effect of a proposed intervention. Reverse qualification seeks counterexamples: protected positives, expected negatives, domain failures, stale dependencies and missing evidence. The lab verifies isolated replay effects and unchanged protected fixtures; it does not implement a general reverse-search engine. A production change must additionally qualify the full affected dependency closure and pass independent evidence checks.

## 13. CDE and preservation

Pin the input generation, method version, control version and evaluation contract. Record the proposed write set, dependency closure, before/after results, and rollback reference. Publish only after qualification and version conflict checks. Preserve the frozen representative and raw evidence unless a separate authorized revision qualifies. In this lab no production publication occurs; immutable trace replacement demonstrates isolation only.

## 14. Baselines and validation plan

Compare against residual-only alerts, full deterministic replay, fixed rule-based debugging, and dependency-aware debugging. Residual-only alerts miss F3 by construction. Full replay is a useful correctness oracle, not necessarily a weaker algorithm. Measure fault localization recall, candidate count, false attribution, abstention quality, protected regression, and total diagnostic cost including trace collection. Use blinded fault injection, compound faults, unknown faults, and independent chronological market fixtures in later studies. The present hand-designed cases do not estimate population accuracy or runtime advantage.

## 15. Conformance checklist

| Check | Coverage |
|---|---|
| Anchor mismatch detection and repair | Executable |
| Control mismatch detection | Executable |
| Acceptance versus numerical residual distinction | Executable |
| Stale-source false acceptance detection | Executable |
| Genuine structural difference preserved | Executable |
| Domain abstention | Executable |
| Missing trace abstention | Executable |
| Dependency reachability | Executable |
| Protected fixture regression | Executable |
| Sandbox intervention isolation | Executable |
| Persistent evidence/version resolution | Planned |
| Atomic CDE publication and rollback | Planned |

## 16. Method Learning Proliferation and relay

A diagnostic residual may generate a new learning problem: anchor selection, cache invalidation, control resolution, transition representation, or trace acquisition. Admit it only with a distinct objective, evidence, budget, acceptance criteria and deduplication. A candidate problem is not a qualified method; a qualified method is not proof of reinforcement. Compare subsequent diagnostic performance with and without the acquired method on independent matched tasks, including acquisition and maintenance costs.

The next lab, [EX-011](EX-011-Localized-Revision-and-Method-Branching-Lab.md), studies localized revision and branching. Related specifications: [SPEC-010](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md), [SPEC-011](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md), and [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md). Relative links are intended for the assembled repository.

> Localize the residual, distinguish its source from its propagation, qualify the proposed intervention, and preserve acquired intelligence while unresolved evidence motivates further learning.
