# RDI as a General Intelligence System Diagnostic Mechanism

**MCN-MLP Extension EXT-004 | v0.1.0 | 2026-12-08**  
**Status:** Research proposal and executable synthetic illustration; not a validated general diagnostic theory.

![Internal RDI and cross-plane fault localization](../figures/Fig-012-Internal-RDI-and-Cross-Plane-Fault-Localization.png)

## Abstract

Residual and Directional Intelligence (RDI) asks what is missing from an observation or computation and what action should follow. This extension proposes turning that inquiry inward: an intelligence system becomes an object of structural observation, diagnosis and controlled evolution. Internal RDI localizes discrepancies across object, knowledge, method, control and diagnostic planes, proposes discriminating experiments, and guides qualified CDE deltas. It does not equate discrepancy with defect, localization with causation, or repair with method acquisition. A bounded synthetic experiment illustrates why residual magnitude alone is insufficient for diagnosis. The proposed generalization connects MCN-MLP with RDI, DGML-IFL, TCI and method learning proliferation.

## 1. From external to internal RDI

External RDI compares partial observations of a domain with historical experience to identify missing evidence and useful next observations. Internal RDI applies analogous operations to the execution and organization of the intelligence system itself. Its observation space includes input snapshots, intermediate representations, selected methods, fitted states, control resolution traces, dependencies and qualification outcomes. The two applications may share localization primitives, but their evidence contracts differ. An internal trace is not automatically a complete or truthful description of a system.

The proposed transition is from a system that computes an answer to a system that can also inspect the conditions under which that answer was produced. Self-diagnosis here is an engineering capability, not a claim about consciousness or introspective access to neural mechanisms.

## 2. The intelligence system as a diagnostic object

Represent a pinned system generation by S_v = (O, K, M, C, D, G, E), where O is object representation, K knowledge organization, M method registry, C control registry, D diagnostic capability, G declared dependency graph and E evidence. A diagnostic case references this generation and a reproducible execution, rather than an unversioned description of the system.

| Plane | Diagnostic target | Typical residual |
|---|---|---|
| Object | Elementary CCC, support, links, composition | Lost transition or missing observation |
| Knowledge | Family, representative, differential organization | Ambiguous or unsupported membership |
| Method | Definition, fitted state, dispatch, calling path | Domain failure or incorrect fitted state |
| Control | Effective settings, authority, closure | Conflicting or unauthorized threshold |
| Diagnostic | Localization and experiment selection | Unsupported attribution or missing test |

CDE is a cross-plane evolution mechanism, not a sixth diagnostic plane. Indexes and dependency graphs support localization but are not substitutes for evidence.

## 3. Residual semantics

A residual is a discrepancy relative to a declared expectation, contract or comparison perspective. Distinguish numerical residual, structural residual, evidence residual, applicability residual, control residual, dependency residual and capability residual. A valid novel structure can produce a large residual; a stale source can produce a deceptively small one. A missing capability is a hypothesis until the required task and existing alternatives have been examined.

Every residual record should include the observed value, expected contract, metric or predicate, support, source versions, uncertainty, and the consequence of leaving it unresolved. Unknown is distinct from zero and from failure.

## 4. Two-phase localization

Phase I identifies candidate locations using support overlap, violated contracts, trace events, differential organization and dependency traversal. Approximate encoding retrieval may prioritize candidates but must not exclude mandatory dependency checks. Phase II distinguishes competing explanations using controlled replay, independent evidence and counterexamples. Candidate ranking is not causal probability.

Separate upstream suspicion from downstream impact. If W is the proposed write set, the conservative impact set is I(W) = W union Reachable_G(W), with edges directed from dependency to dependent. Unknown dependencies require expansion or deferral. Cycles require a bounded supported evaluation policy or escalation.

## 5. Directional intelligence as experiment selection

The next action need not be a repair. It can be an observation, a replay, an applicability check, a counterexample search or an escalation. An experiment contract specifies a hypothesis, intervention, fixed context, expected outcome, competing explanations, cost, and acceptance criteria. Prefer experiments that discriminate among explanations while preserving protected behavior and respecting authority. Information gain can be a useful objective when a calibrated uncertainty model exists; otherwise use explicit coverage and cost proxies without calling them probabilities.

![Diagnostic method learning and controlled experiments](../figures/Fig-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.png)

## 6. Two-Ways CCC qualification

Forward qualification tests whether a proposed explanation predicts the observed failure and whether a proposed repair meets its declared contract. Reverse qualification searches for counterexamples, alternative explanations and protected regressions. Reverse checks need not prove logical equivalence or universal absence of defects. Mandatory checks return PASS, FAIL or UNKNOWN; an unknown mandatory check blocks publication.

A threshold relaxation may change acceptance without changing the numerical discrepancy. A correction of stale evidence may increase the residual while improving correctness. Both cases show why optimizing residual magnitude alone is inadequate.

## 7. Diagnostic record and controlled evolution

A diagnostic record follows F = (O, M, C, R, L, Delta, E): observed execution, method, effective control, residual, candidate localization, proposed delta and evidence. The following illustrative YAML is not a normative replacement for SPEC-010.

```yaml
case_id: ext004-stale-source
base_generation: g0
query: C
observed_source: A
expected_source: C
residual_before: 0.0
hypothesis: stale_dependency
experiment: replay_with_pinned_query_source
residual_after: 0.01
expected_decision: reject_family_membership
proposed_operation: REVISE
publication: candidate_only
```

CDE operations include EXTEND, REVISE, COMPLETE, SPECIALIZE, BRANCH, INVALIDATE and RECONSTRUCT. Select the operation by evidence and applicability, not residual magnitude. A delta must declare read/write sets, base generation, preconditions, protected contracts and rollback information. Compare-and-publish against the current generation only after qualification. Rollback restores logical state, not external side effects or historical evidence.

## 8. Executable synthetic diagnostic experiment

Use a fixed progress grid (0, 0.5, 1), relative displacement normalization with positive anchor, representative (0, .02, .04), and tolerance .005. A, B and C follow the earlier MCN-MLP fixtures. N is a near-boundary curve. All numbers and faults are deliberately constructed; no market inference is intended.

```python
from dataclasses import dataclass
from math import isclose

RAW = {'A': (100,102,104), 'B': (200,204,208),
       'C': (100,103,104), 'N': (100,102.3,104),
       'E': (0,2,4)}
REP = (0,.02,.04)
TOL = .005

@dataclass(frozen=True)
class Trace:
    query: str
    source: str
    anchor: float
    tolerance: float = TOL
    complete: bool = True

def evaluate(t):
    if not t.complete:
        return None, 'UNKNOWN'
    if t.anchor <= 0:
        return None, 'ABSTAIN'
    y = tuple((v-t.anchor)/t.anchor for v in RAW[t.source])
    r = max(abs(a-b) for a,b in zip(y, REP))
    return r, 'PASS' if r <= t.tolerance+1e-12 else 'FAIL'

def clean(q):
    return Trace(q,q,RAW[q][0])

def localize(t):
    if not t.complete:
        return 'MISSING_TRACE'
    if t.source != t.query:
        return 'STALE_SOURCE'
    if RAW[t.query][0] <= 0:
        return 'DOMAIN_FAILURE'
    if t.anchor != RAW[t.source][0]:
        return 'ANCHOR_MISMATCH'
    if t.tolerance != TOL:
        return 'CONTROL_MISMATCH'
    return 'STRUCTURAL_DIFFERENCE' if evaluate(t)[1]=='FAIL' else 'NONE'

cases = [Trace('A','A',200), Trace('N','N',100,.001),
         Trace('C','A',100), clean('C'), clean('E'),
         Trace('A','A',100,complete=False)]
expected = ['ANCHOR_MISMATCH','CONTROL_MISMATCH','STALE_SOURCE',
            'STRUCTURAL_DIFFERENCE','DOMAIN_FAILURE','MISSING_TRACE']
assert [localize(t) for t in cases] == expected
for t in cases:
    print(t.query, localize(t), evaluate(t), evaluate(clean(t.query)))
assert isclose(evaluate(cases[0])[0],.52)
assert evaluate(clean('A')) == (0.0,'PASS')
assert evaluate(cases[1])[1]=='FAIL' and evaluate(clean('N'))[1]=='PASS'
assert isclose(evaluate(cases[1])[0],evaluate(clean('N'))[0])
assert evaluate(cases[2])==(0.0,'PASS')
assert evaluate(clean('C'))[1]=='FAIL'
assert isclose(evaluate(clean('C'))[0],.01)
relaxed = Trace('C','C',100,.012)
assert evaluate(relaxed)[1]=='PASS'
assert isclose(evaluate(relaxed)[0],evaluate(clean('C'))[0])
assert evaluate(clean('E'))==(None,'ABSTAIN')
assert evaluate(cases[-1])==(None,'UNKNOWN')
assert all(evaluate(clean(q))[1]=='PASS' for q in ('A','B'))
print('All assertions passed.')
```

| Case | Before | Controlled replay | Interpretation |
|---|---|---|---|
| Wrong anchor | .520, FAIL | 0, PASS | Correct fitted state |
| Wrong tolerance | .003, FAIL | .003, PASS | Restore authorized control |
| Stale source | 0, PASS | .010, FAIL | Correct evidence despite larger residual |
| Genuine difference | .010, FAIL | .010, FAIL | Preserve difference; consider branch |
| Zero baseline | ABSTAIN | ABSTAIN | Domain failure, not numerical defect |
| Missing trace | UNKNOWN | New clean execution | Original execution remains unverified |

The rule-based localizer assumes one dominant injected fault and trustworthy metadata. It does not identify arbitrary interacting faults. Clean replay is a new execution, not recovery of a missing historical trace. The protected A/B checks are finite fixtures, not universal regression guarantees.

## 9. Diagnostic method learning

A successful repair can be a one-off correction. A reusable diagnostic method requires a declared applicability scope, input/output contract, independent qualification and versioned evidence. A failed diagnosis can generate useful exclusion evidence without producing a qualified method. Candidate learning targets include fault localization, experiment selection, repair selection, dependency discovery and diagnostic abstention. Compare against established rule-based debugging, model-based diagnosis, program slicing, dependency tracing and statistical fault localization. The proposed SI organization is not evidence of superiority over those techniques.

## 10. Diagnosing missing intelligence

A system may fail because no available method can satisfy the required contract. Before declaring a missing capability, distinguish missing data, unavailable resources, incorrect dispatch, invalid task specification, unsupported scope and genuinely absent computational capability. Search existing qualified methods and authorized alternatives. If none can meet the contract, record a bounded learning problem with testable acceptance criteria. This is the bridge to EXT-005, Missing Intelligence and Structural Completion.

## 11. Recursive diagnosis and meta-control

Internal RDI itself may fail. A diagnostic residual may motivate learning a better diagnostic method, but unrestricted self-diagnosis can consume all resources or permit self-qualification. Use a fixed external meta-control in the MVP: finite depth, attempt and cost budgets, independent qualification, immutable evidence and escalation. A diagnostic method must not authorize its own production promotion. Preserve failed trials and terminate when no discriminating experiment is available. Higher-order diagnosis is a research direction, not a requirement for unbounded recursion.

## 12. Method learning proliferation

A diagnostic episode can produce distinct learning problems concerning anchor selection, control diagnosis, branch selection or dependency-aware repair. Admission requires evidence, novelty, testability, authorization and budget. Link duplicates rather than counting them as new problems. The proliferation coefficient k_ML counts distinct admitted endogenous children per processed parent in a closed cohort; it is undefined for zero parents. Distinguish problem proliferation, qualified acquisition, actual reuse and measured reinforcement. A diagnostic method improves learning capability only if matched subsequent learning experiments demonstrate benefit after accounting for acquisition and maintenance cost.

## 13. LLM and SI functional cooperation

A frozen LLM may propose hypotheses, counterexamples and experiment plans from traces. Treat generated statements as candidates, not execution evidence. SI can ground references, enforce schemas, select bounded experiments and retain qualified methods. Use allowlisted operations rather than executing arbitrary generated code. A persistent registry may improve later inference through retrieval without changing model parameters. Whether LLMs possess distinctive implicit diagnostic meta-methods remains an empirical question; this extension does not inspect hidden reasoning or train a model.

## 14. Cross-domain relay

| Domain | Internal diagnostic object | Possible directional action |
|---|---|---|
| TCI | Channel membership and cross-section construction | Check alignment or refine cross-section |
| MI-SESI | Event sequence and normalization pipeline | Replay as-of evidence and check leakage |
| RDI applications | Observation localization and direction ranking | Acquire missing evidence or revise scope |
| SQL systems | Query plan, data lineage and derived views | Inspect dependency or recompute affected view |
| Robotics | Planning and controller contracts | Test in simulation; require safety authorization |

These are proposed transfers, not validated deployments. Domain-specific safety, temporal and evidence contracts remain mandatory. In particular, a market diagnostic result does not establish predictive or trading performance.

## 15. Testable hypotheses and baselines

- H-EXT004-1: cross-plane trace localization improves fault localization coverage relative to residual-only ranking at matched budget.
- H-EXT004-2: discriminating experiments reduce incorrect repair proposals relative to a fixed repair order.
- H-EXT004-3: dependency-aware deltas reduce recomputation without violating protected contracts relative to full replay.
- H-EXT004-4: qualified diagnostic reuse reduces subsequent diagnostic learning cost at matched resolution quality relative to a nonpersistent baseline.
- H-EXT004-5: explicit abstention improves reliability under incomplete evidence relative to forced diagnosis.

Use independently injected single and interacting faults, clean negative controls, chronological holdouts where applicable, and fixed evaluation budgets. Measure localization precision/recall, false attribution, repair correctness, abstention coverage, protected regressions, execution cost and lifecycle cost. Include mature dependency debugging and direct rule-based diagnosis as strong baselines. Report uncertainty and failed hypotheses; do not treat synthetic fixture success as statistical evidence.

## 16. MVP roadmap and open residuals

Stage 1: versioned trace capture and reproducible replay. Stage 2: typed residuals and deterministic localization. Stage 3: controlled experiments and counterexample checks. Stage 4: dependency-aware candidate CDE deltas and protected regression. Stage 5: diagnostic registry and scoped reuse. Stage 6: bounded trigger graph and comparative reinforcement evaluation. Stage 7: LLM proposal adapter and cross-domain transfer.

Open residuals include incomplete dependency graphs, interacting faults, diagnostic scope discovery, cost-aware experiment selection, calibration of uncertainty, persistent atomic publication and reliable recovery from external side effects. These remain research tasks. The executable example covers only deterministic synthetic localization and replay; it does not implement the complete architecture.

## 17. Related work within the research program

- [Internal RDI and Cross-Plane Fault Localization](../papers/MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [Diagnostic Method Learning and Controlled Delta Experiments](../papers/MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [Internal RDI and Diagnostic Evidence Protocol](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [Internal RDI Fault Localization Lab](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [Localized Revision and Method Branching Lab](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md)
- [Method Learning Proliferation Lab](../examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)

Repository-relative links follow the planned release structure and require release-time verification. External repository contents have not been independently reviewed for this extension.

## Conclusion

Internal RDI proposes an evidence-governed bridge between computation and the evolution of the intelligence that performs computation. Its value lies not in labeling every discrepancy a defect, but in identifying what is missing, deciding what evidence is needed next, and preserving qualified intelligence while enabling justified change.

**Diagnose before revising, qualify before publishing, preserve before expanding, and let unresolved diagnostic evidence generate further bounded method learning.**
