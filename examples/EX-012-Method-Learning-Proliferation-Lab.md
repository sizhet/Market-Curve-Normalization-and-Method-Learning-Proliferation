# EX-012 — Method Learning Proliferation Lab

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Executable synthetic MVP; research hypothesis, not empirical market validation.

![Endogenous method learning proliferation](../figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

## 1. Purpose

Investigate whether evidence produced during method learning can motivate distinct subsequent learning problems, whether qualified solutions can be reused, and whether reuse can improve later learning under matched evaluation conditions. This lab connects EX-007 through EX-011 to SPEC-012. It does not assume autonomous discovery, exponential growth, or general intelligence improvement.

## 2. Four evidence levels

| Level | Required evidence | Insufficient evidence |
|---|---|---|
| L1 | Distinct actionable endogenous problem admitted | More prompts or repeated trials |
| L2 | Independently qualified method version | Candidate formula or seed fit |
| L3 | Recorded invocation of qualified method on later task | Method stored in registry |
| L4 | Matched comparison of subsequent learning outcomes and costs | More methods or lower residual alone |

The levels are not interchangeable. Report each separately.

## 3. Seed problem and observed residual

Use the relative-displacement method R@1 with duration-normalized X and positive initial Y. A = [100,102,104], B = [200,204,208], C = [100,103,104]. Their normalized Y sequences are respectively [0,.02,.04], [0,.02,.04], [0,.03,.04]. The frozen family representative is [0,.02,.04], with tolerance .005. C produces a maximum absolute residual of .01. The method remains applicable; membership fails.

The root problem P0 is to learn and qualify a normalization and family assignment procedure. Its execution trace motivates three competing directions: anchor diagnosis, acceptance-control diagnosis, and transition-sensitive representation. A paraphrase of the control problem is not a fourth distinct problem.

## 4. Trigger graph and admission

A trigger is an evidence-bearing proposal, not a new qualified method. Use immutable problem identities, parent attempt references, evidence references, declared objective, acceptance test, and budget reservation. A trigger is endogenous here if its motivating evidence arises during execution, even if the rule detecting it was written beforehand.

| Trigger | Evidence | Child objective | Admission |
|---|---|---|---|
| T1 | C fails membership | Test anchor integrity | P1 |
| T2 | C fails membership | Distinguish acceptance change from numerical repair | P2 |
| T3 | C has unequal slopes | Test transition-sensitive representation | P3 |
| T4 | Same evidence and objective as T2 | Reworded control diagnosis | LINKED_EXISTING |

The canonical identity in this toy lab is an explicit objective key. Real semantic deduplication requires evidence and may return UNKNOWN. A root budget admits at most three children; duplicate proposals consume no child slot. A further distinct proposal is deferred when the budget is exhausted. Admission does not certify a diagnosis.

## 5. First-generation diagnostic experiments

P1: replay C with its correct anchor of 100. The residual remains .01, refuting the proposed anchor defect for this fixture. No new method is acquired.

P2: change the tolerance in a sandbox from .005 to .012. Membership changes from FAIL to PASS while the numerical residual remains .01. The change is unauthorized for publication. The experiment motivates a reusable diagnostic procedure that distinguishes numerical repair from acceptance-only change.

P3: calculate normalized slopes on [0,.5,1]. A has slopes [.04,.04], C has [.06,.02]. The transition delta is -.04 for C. This is evidence for a candidate representation, not independent qualification of a new family or method.

## 6. Qualifying a diagnostic method

Candidate D@1 classifies a controlled replay using two observations: whether the numerical residual changes, and whether the acceptance decision changes. Its outputs are NUMERICAL_CHANGE, ACCEPTANCE_ONLY, or NO_CHANGE. This is a deliberately limited diagnostic classification contract, not causal inference.

Proposal fixture: (.01,.01,.005,.012) -> ACCEPTANCE_ONLY.

Independent synthetic qualification fixtures (before residual, after residual, before tolerance, after tolerance):

| Fixture | Inputs | Expected |
|---|---|---|
| Q1 | .02,.02,.01,.03 | ACCEPTANCE_ONLY |
| Q2 | .02,.004,.01,.01 | NUMERICAL_CHANGE |
| Q3 | .004,.004,.01,.01 | NO_CHANGE |
| Q4 | .02,.015,.01,.01 | NUMERICAL_CHANGE |

Q4 prevents equating numerical change with an acceptance flip. Protected fixtures include the original family memberships of A and B; D@1 does not alter normalization or control state. Qualification is restricted to finite nonnegative residuals and tolerances with a declared numerical epsilon. Invalid inputs must abstain or raise a contract error.

## 7. Reuse and reinforcement experiment

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

Use a later batch of ten diagnostic learning tasks, disjoint from proposal and qualification fixtures. Each task asks the learner to select a diagnostic procedure from three candidate classifications. The baseline evaluates all three; the reuse strategy calls D@1 once and verifies the resulting classification against the same acceptance oracle. Both must produce identical correct labels. Count classification evaluations as a synthetic work proxy, not CPU time. The oracle labels are fixed before execution. The baseline is intentionally simple; a direct rule-based baseline can match D@1, so this does not establish superiority over conventional debugging.

For the declared proxy, baseline cost is 30 evaluations, reuse cost is 10 calls plus 10 checks = 20 units. Both resolve 10/10 tasks. Assume a separate illustrative acquisition cost of 25 units. Break-even requires three batches if savings remain 10 units per batch and maintenance is zero. This is a conditional cost model, not a measured acquisition cost or general learning reinforcement result.

## 8. Proliferation metrics

For a closed cohort g, define k_ML,g = distinct admitted endogenous child problems attributed to g / distinct processed parent problems in g. Count shared children once, using first admission attribution; zero denominator is undefined. Declare the observation horizon and report deferred problems separately.

For the root cohort: four initial proposals, three distinct admissions, one duplicate, one processed parent; k_ML,0 = 3. An additional budget test produces one deferred proposal, not an admission. A hypothetical next closed cohort of three processed parents and two admitted children would have k_ML,1 = 2/3. The latter is illustrative, not executed growth evidence. Neither value measures intelligence or implies exponential growth.

Report admission yield (3/4 for the initial proposals), qualification yield among evaluated method candidates (1/1 here; P3 remains unevaluated), actual reuse count, resolution quality, protected regressions, and lifecycle cost. Do not count refuted hypotheses as acquired methods.

## 9. Executable Python reference implementation

Python 3, standard library only. Save the following block as `ex012.py` and run `python3 ex012.py`. No network, market data, or LLM is required.

```python
from math import isfinite
from dataclasses import dataclass

EPS = 1e-12

def normalize(y):
    if y[0] <= 0:
        raise ValueError('invalid anchor')
    return tuple((v-y[0])/y[0] for v in y)

def residual(a, b):
    assert len(a) == len(b)
    return max(abs(x-y) for x,y in zip(a,b))

def accepted(r, t):
    return r <= t + EPS

@dataclass(frozen=True)
class Trigger:
    key: str
    evidence: str
    parent: str = 'P0'

class Registry:
    def __init__(self, budget):
        self.budget = budget
        self.admitted = {}
        self.log = []
    def admit(self, t):
        if not t.evidence or not t.key:
            result = 'REJECTED'
        elif t.key in self.admitted:
            result = 'LINKED_EXISTING'
        elif len(self.admitted) >= self.budget:
            result = 'DEFERRED'
        else:
            self.admitted[t.key] = t
            result = 'ADMITTED'
        self.log.append((t, result))
        return result

def diagnose(r0,r1,t0,t1):
    if not all(isfinite(v) and v >= 0 for v in (r0,r1,t0,t1)):
        raise ValueError('invalid diagnostic evidence')
    if abs(r0-r1) > EPS:
        return 'NUMERICAL_CHANGE'
    if accepted(r0,t0) != accepted(r1,t1):
        return 'ACCEPTANCE_ONLY'
    return 'NO_CHANGE'

A,B,C = map(normalize, ([100,102,104],[200,204,208],[100,103,104]))
F = (0,.02,.04)
r = residual(C,F)
assert abs(r-.01)<EPS and not accepted(r,.005)
assert residual(A,F)<EPS and residual(B,F)<EPS
reg = Registry(3)
for key in ('anchor','control','transition','control'):
    reg.admit(Trigger(key,'C-membership-failure'))
assert [s for _,s in reg.log] == ['ADMITTED']*3+['LINKED_EXISTING']
assert reg.admit(Trigger('new-scope','additional-evidence')) == 'DEFERRED'
assert reg.admit(Trigger('missing','')) == 'REJECTED'
assert len(reg.admitted)==3
assert abs(residual(normalize([100,103,104]),F)-r)<EPS
assert not accepted(r,.005) and accepted(r,.012)
slopes = tuple((C[i+1]-C[i])/.5 for i in range(2))
assert abs(slopes[1]-slopes[0]+.04)<EPS
Q = [((.02,.02,.01,.03),'ACCEPTANCE_ONLY'),
     ((.02,.004,.01,.01),'NUMERICAL_CHANGE'),
     ((.004,.004,.01,.01),'NO_CHANGE'),
     ((.02,.015,.01,.01),'NUMERICAL_CHANGE')]
assert all(diagnose(*x)==label for x,label in Q)
try:
    diagnose(-1,0,0,0)
except ValueError:
    pass
else:
    raise AssertionError('invalid input accepted')
# Later tasks and predeclared labels, distinct from Q.
T = [((.03,.03,.02,.04),'ACCEPTANCE_ONLY'),
     ((.06,.01,.02,.02),'NUMERICAL_CHANGE'),
     ((.002,.002,.003,.003),'NO_CHANGE'),
     ((.04,.04,.05,.03),'ACCEPTANCE_ONLY'),
     ((.01,.03,.005,.005),'NUMERICAL_CHANGE'),
     ((.07,.07,.02,.03),'NO_CHANGE'),
     ((.09,.08,.1,.1),'NUMERICAL_CHANGE'),
     ((.008,.008,.006,.009),'ACCEPTANCE_ONLY'),
     ((0,0,.001,.002),'NO_CHANGE'),
     ((.05,.015,.02,.02),'NUMERICAL_CHANGE')]
labels = ('NUMERICAL_CHANGE','ACCEPTANCE_ONLY','NO_CHANGE')
# Independent contract oracle for evaluating candidate labels.
def oracle(x, label):
    a,b,c,d=x
    changed=abs(a-b)>EPS
    flip=(a<=c+EPS)!=(b<=d+EPS)
    return {'NUMERICAL_CHANGE':changed,
            'ACCEPTANCE_ONLY':not changed and flip,
            'NO_CHANGE':not changed and not flip}[label]
base_cost=reuse_cost=0
base_correct=reuse_correct=0
for x, expected in T:
    matches=[]
    for label in labels:
        base_cost+=1
        if oracle(x,label): matches.append(label)
    assert len(matches)==1
    base_correct+=matches[0]==expected
    prediction=diagnose(*x)
    reuse_cost+=1
    valid=oracle(x,prediction)
    reuse_cost+=1
    reuse_correct+=valid and prediction==expected
assert base_correct==reuse_correct==10
assert (base_cost,reuse_cost)==(30,20)
assert residual(A,F)<EPS and residual(B,F)<EPS
print('Initial proposals=4; admitted=3; duplicate=1; k_ML=3.0')
print('Additional budget probe=DEFERRED; missing evidence=REJECTED')
print('D@1 qualification=4/4; reuse=10/10; protected regressions=0/2')
print('Matched synthetic work proxy: baseline=30, reuse=20')
print('All assertions passed.')
```

## 10. Expected results

```text
Initial proposals=4; admitted=3; duplicate=1; k_ML=3.0
Additional budget probe=DEFERRED; missing evidence=REJECTED
D@1 qualification=4/4; reuse=10/10; protected regressions=0/2
Matched synthetic work proxy: baseline=30, reuse=20
All assertions passed.
```

The implementation demonstrates admission bookkeeping, scoped classification qualification and later reuse. The L4 comparison is a toy work-proxy demonstration, not proof that a general method-learning capability has improved.

## 11. Evidence-bearing trigger record

Illustrative YAML, not a validated schema instance:

```yaml
trigger_id: T2
parent_problem: P0
parent_attempt: normalize-C-001
trigger_type: CONTROL
evidence_refs: [C-membership-failure, sandbox-tolerance-replay]
canonical_objective: control
admission: ADMITTED
child_problem: P2
candidate_method: D@1
qualification:
  scope: synthetic-diagnostic-classification
  fixtures: [Q1, Q2, Q3, Q4]
  result: PASS
publication_scope: lab-only
reinforcement:
  later_tasks: 10
  baseline_work_proxy: 30
  reuse_work_proxy: 20
  quality_equal: true
  general_learning_improvement: NOT_ESTABLISHED
```

## 12. Controls and failure modes

Use fixed external meta-control, bounded depth and total work, explicit admission identities, separate evidence sets, and immutable qualification records. Production implementation must reserve budgets atomically, reject cyclic admission lineage, preserve failed attempts, and distinguish candidate from published methods. Capability dependencies may be cyclic in a projected graph, but time-ordered admission events must not create circular provenance. Unknown identity or insufficient evidence requires defer rather than forced admission. A large k_ML may indicate duplication, poor problem framing or uncontrolled search rather than progress.

## 13. Baselines and ablations

Compare fixed task decomposition, residual-triggered search without reuse, direct hand-coded diagnostic rules, and the full trigger-and-reuse workflow. Match task sets, acceptance contracts, budgets and evidence access. Ablate deduplication, qualification, and reuse separately. For future experiments measure wall time, memory, human effort, acquisition and maintenance costs, quality and protected regression. Include negative tasks where reuse is inapplicable. The present code executes only the simple exhaustive-label baseline and reuse comparison; the other baselines are proposed.

## 14. Conformance checklist

| Check | Coverage |
|---|---|
| Root residual computed | Executable |
| Distinct admission | Executable |
| Duplicate linked | Executable |
| Budget exhaustion deferred | Executable |
| Missing evidence rejected | Executable |
| Anchor replay refutes fixture hypothesis | Executable |
| Acceptance-only change distinguished | Executable |
| Independent method fixtures | Executable |
| Invalid diagnostic input rejected | Executable |
| Later reuse and equal quality | Executable |
| Protected family regression | Executable |
| Atomic budget reservation and durable provenance | Deferred integration |

## 15. Method learning relay

The next problems are to learn trigger admission policies, discover diagnostic methods rather than hand-code them, choose discriminating experiments, identify duplicate objectives semantically, and learn when reuse is economically justified. Each proposed problem needs its own evidence, acceptance contract and budget. A frozen LLM may propose such problems or candidate procedures; this is not evidence of parameter learning or persistent autonomous intelligence. EX-013 explores that distinction. EX-014 integrates the planes. Future studies should compare endogenous discovery with fixed decomposition under matched resources and evaluate reinforcement on unseen task families.

## 16. Related specifications and conclusion

- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [SPEC-010 — Internal RDI](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [MCN-MLP-015 — Endogenous Method Learning Proliferation](../papers/MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [MCN-MLP-016 — Controlled Proliferation and Reinforcement](../papers/MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md)
- [Proliferation metrics](../research/PROLIFERATION-METRICS.md)

**Let qualified evidence generate new learning problems, let independent qualification turn solutions into reusable intelligence, and measure whether reuse improves subsequent learning rather than merely multiplying complexity.**

All fixtures, rules and labels are manually designed. No real market generalization, autonomous discovery, durable CDE publication, or general learning reinforcement is established. Relative repository links are planned and require release-time verification.
