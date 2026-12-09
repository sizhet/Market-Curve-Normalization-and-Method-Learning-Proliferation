# EXT-005 — Missing Intelligence and Structural Completion

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | Date: 2026-12-08  
Status: Research extension; synthetic reference experiment, not a validated general theory.

![Internal RDI and cross-plane fault localization](../figures/Fig-012-Internal-RDI-and-Cross-Plane-Fault-Localization.png)

## Abstract

An intelligence system can fail because a capability is incorrectly executed, because an existing capability is insufficient for a new scope, or because a required capability is absent from its accessible qualified intelligence. These conditions require different responses. This extension proposes Missing Intelligence Localization and Structural Completion as a continuation of Internal Residual and Directional Intelligence (RDI). A missing capability is expressed relative to a task contract, an accessible registry generation, an authority boundary, and available evidence. It is not inferred merely from a large numerical residual or unsuccessful search. Completion proceeds through explicit obligations, bounded candidate generation, independent qualification, dependency-aware CDE evolution, and protected regression checks. The resulting architecture provides a possible endogenous source of method learning proliferation without assuming autonomous discovery or unrestricted self-improvement. A deterministic synthetic experiment demonstrates scoped method completion, abstention, ambiguity preservation, and qualified reuse.

## 1. From fault correction to capability completion

A fault is a violation of an existing computational contract. A capability gap is an unmet computational obligation for which no suitable qualified implementation has been established within the declared accessible scope. The distinction is operational rather than metaphysical: a capability may exist elsewhere, be inaccessible, or be poorly indexed.

Internal RDI asks not only which existing component failed but also which component, relationship, representation, or method would be required to discharge an unmet obligation. This is the internal counterpart of the external RDI question, “What have I missed?” Directional Intelligence translates the answer into a bounded next action: retrieve evidence, repair a dependency, qualify a candidate, or propose a new learning problem.

| Condition | Evidence required | Candidate response |
|---|---|---|
| Incorrect execution | Existing contract violated by trace | REVISE execution or fitted state |
| Insufficient scope | Existing method valid elsewhere but not here | EXTEND or SPECIALIZE |
| Missing accessible capability | Required obligation and adequate registry search | COMPLETE |
| Differentiated behavior | Counterexamples to shared representation | BRANCH |
| Candidate without qualification | Candidate exists but evidence is incomplete | QUALIFY |
| Uncertain diagnosis | Missing trace, search coverage, or task semantics | OBSERVE or DEFER |

These conditions may coexist. No single residual magnitude determines the response.

## 2. Task-relative definition of missing intelligence

Let a task contract be Q = (I, O, P, A, H, V), where I and O specify inputs and required outputs, P specifies perspective, A specifies applicability, H specifies hard constraints, and V specifies verification obligations. Let K_g be the accessible qualified capability registry at generation g. Let R(Q,K_g) denote the set of obligations not discharged by a qualified execution plan.

A capability gap candidate is an obligation r in R for which no admissible qualified plan has been established. This is a claim about the declared registry and search procedure, not about all possible algorithms or intelligence systems.

For a finite registry with decidable applicability predicates and complete enumeration, a negative search result can establish absence of an eligible registered capability. For approximate retrieval, open-ended planning, inaccessible registries, or undecidable predicates, absence cannot generally be established. The correct result is UNKNOWN or SEARCH_INCOMPLETE.

Distinguish capability existence, discoverability, authorization, applicability, and qualification. A method blocked by authorization is not a missing method. A method hidden by an index defect is a localization fault. A method with insufficient evidence is an unqualified candidate.

## 3. Missing intelligence across the five planes

| Plane | Example gap | Completion object |
|---|---|---|
| Object | A slope-only CCC cannot express an event transition | Typed event/link representation |
| Knowledge | No qualified family covers a new structural pattern | Candidate CCC family and evidence |
| Method | No eligible transform for a declared zero-baseline absolute perspective | Scoped normalization method |
| Control | No rule resolves overlapping authorized scopes | Resolution method or explicit abstention policy |
| Diagnostic | Existing tests cannot distinguish stale evidence from genuine novelty | Diagnostic experiment method |

Cross-plane gaps may require several objects. A new representation can require a method, a control contract, a schema migration, and diagnostic tests. Completion of one node does not establish completion of the whole dependency path.

The CDE mechanism coordinates changes across planes; it is not an additional independent intelligence plane. The dependency graph must include exported contracts and consumers, not merely the location where a new object is inserted.

## 4. Structural holes and completion obligations

A structural hole is an explicitly identified unmet obligation in a typed computational structure. Examples include an absent node, missing typed link, incomplete calling path, absent perspective, unsupported control scope, or unavailable evidence acquisition method.

A missing link is not necessarily a missing capability: it may be an intentionally forbidden dependency. A disconnected graph is not inherently defective. Completion is justified only by a declared task and admissible contract.

Represent a completion proposal as G = (Q, r, L, K_g, E, U, B), where L identifies candidate locations, E records supporting and contrary evidence, U records uncertainty, and B is the authorized resource budget. Its output is a proposed obligation, not an executable permission.

Each obligation specifies an input domain, output contract, preservation requirements, acceptance tests, protected behavior, and termination condition. An obligation that cannot be tested should remain a research question rather than enter the executable learning queue.

## 5. Two-phase localization and competing explanations

Phase I uses task contracts, differential organization, method dispatch, traces, and dependency information to identify candidate planes and locations. Phase II tests competing explanations through controlled replay, registry inspection, counterexamples, and targeted evidence acquisition.

A useful diagnostic sequence is:

1. Verify the observation snapshot, knowledge-time cutoff, and requested perspective.
2. Verify the effective control and authority contracts.
3. Search the qualified registry and admissible composition paths within the declared budget.
4. Distinguish an existing method's execution failure from inapplicability, inaccessible capability, and incomplete search.
5. Check whether a candidate already exists but lacks qualification.
6. Record a scoped gap only if the evidence supports it; otherwise defer.

Search completeness is itself a diagnostic obligation. A nearest-neighbor search returning no candidate cannot certify registry absence. In the MVP, finite exhaustive enumeration is the reference oracle; indexed retrieval is an optimization that must preserve required coverage or report uncertainty.

## 6. Structural Completion operators

![Localized evolution and preservation](../figures/Fig-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.png)

Completion can introduce a typed node, link, method version, control scope, diagnostic test, or qualified calling path. It can also connect existing capabilities through a newly qualified composition rather than invent a new primitive.

Prefer reuse when an existing capability satisfies the obligation. Compare retrieval repair, composition, specialization, new implementation, and deferral. A new method is not automatically superior to a new dispatch edge.

A proposed delta identifies its base generation, read/write sets, preconditions, postconditions, dependencies, qualification evidence, and rollback reference. The affected set is the write set plus its reachable downstream dependents. Unknown dependencies require conservative expansion or deferral. Publication must be atomic in a production implementation; the reference experiment only models immutable generations.

Preservation does not mean retaining disproven intelligence indefinitely. Existing qualified behavior is protected within its contract; invalidated behavior is explicitly withdrawn with provenance.

## 7. Two-Ways CCC qualification

Forward qualification tests whether the proposed completion discharges the intended obligation. Reverse qualification searches for counterexamples, scope violations, lost information, unauthorized substitutions, and regressions. This is an operational interpretation of Two-Ways CCC, not a proof of universal correctness.

A candidate must satisfy hard constraints before scoring. Qualification data must be separate from discovery data; held-out evidence must not be used to tune the candidate. A successful seed fit is insufficient. Unknown mandatory checks block publication.

For a finite test suite, PASS means only that the declared suite and contract passed. Generalization to unseen distributions requires additional evidence. A candidate that reduces residual by erasing task-required information must fail even if its numerical score improves.

## 8. Reference case: a missing scoped normalization method

Consider the established relative displacement method R@1, defined for positive baseline y0 as (y-y0)/y0. The task requests an explicit absolute displacement perspective for a zero-baseline curve E=(0,2,4). The accessible registry initially contains only R@1. A finite exhaustive search establishes that no registered method is eligible for this request.

A@1 is proposed as y-y0, scoped in this experiment to zero-baseline absolute requests. This scope is a deliberate experimental dispatch restriction, not the mathematical domain of subtraction. The method formula is supplied by the researcher; the experiment does not discover it autonomously.

Discovery E is distinct from qualification Z=(0,3,6) and held-out H=(0,1,2). Protected relative curves A=(100,102,104), B=(200,204,208), D=(50,51,52) must retain their normalized outputs. A relative request for E must still abstain: an absolute transform is not a silent substitute for relative displacement.

A@1 completes an accessible method obligation, not an entire absolute CCC family. No family membership or trading prediction is inferred from dispatch success.

## 9. Executable synthetic reference experiment

The following Python 3 standard-library experiment uses immutable tuples and explicit scope predicates. It tests finite registry coverage, authorization, candidate qualification, protected behavior, and ambiguity. It does not implement a persistent registry, a secure sandbox, a general planner, or an autonomous learning engine.

```python
from dataclasses import dataclass
from math import isclose

@dataclass(frozen=True)
class Method:
    name: str
    perspective: str
    scope: str

R = Method('R@1', 'relative', 'positive')
A = Method('A@1', 'absolute', 'zero')
G0 = (R,)

def eligible(m, y, perspective):
    return (m.perspective == perspective and
            ((m.scope == 'positive' and y[0] > 0) or
             (m.scope == 'zero' and y[0] == 0)))

def execute(m, y):
    if m.perspective == 'relative':
        return tuple((v-y[0])/y[0] for v in y)
    return tuple(v-y[0] for v in y)

def dispatch(registry, y, perspective, complete=True, authorized=True):
    if not authorized:
        return 'BLOCKED', None
    if not complete:
        return 'SEARCH_INCOMPLETE', None
    if not y or perspective not in ('relative', 'absolute'):
        return 'INVALID_REQUEST', None
    candidates = [m for m in registry if eligible(m,y,perspective)]
    if not candidates:
        return 'NO_ELIGIBLE_REGISTERED_METHOD', None
    if len(candidates) != 1:
        return 'AMBIGUOUS', None
    return 'PASS', execute(candidates[0],y)

E,Z,H = (0,2,4),(0,3,6),(0,1,2)
protected = ((100,102,104),(200,204,208),(50,51,52))
assert dispatch(G0,E,'absolute')[0] == 'NO_ELIGIBLE_REGISTERED_METHOD'
assert dispatch(G0,E,'absolute',complete=False)[0] == 'SEARCH_INCOMPLETE'
assert dispatch(G0,E,'absolute',authorized=False)[0] == 'BLOCKED'
assert execute(A,E) == (0,2,4)  # discovery, not qualification
# Independently authored expected result; candidate scope is checked.
assert eligible(A,Z,'absolute') and execute(A,Z) == (0,3,6)
assert not eligible(A,Z,'relative')
assert not eligible(A,protected[0],'absolute')
# Candidate generation; publication follows protected checks.
candidate = G0 + (A,)
for y in protected:
    before = dispatch(G0,y,'relative')
    after = dispatch(candidate,y,'relative')
    assert before == after and before[0] == 'PASS'
    assert all(isclose(a,b,abs_tol=1e-12)
               for a,b in zip(after[1],(0,.02,.04)))
G1 = candidate
assert G0 == (R,)  # prior generation preserved
assert dispatch(G1,H,'absolute') == ('PASS',(0,1,2))
assert dispatch(G1,E,'relative')[0] == 'NO_ELIGIBLE_REGISTERED_METHOD'
assert dispatch(G1,protected[0],'absolute')[0] == 'NO_ELIGIBLE_REGISTERED_METHOD'
# A second eligible method is not silently selected.
A2 = Method('A@2-candidate', 'absolute', 'zero')
assert dispatch(G1+(A2,),H,'absolute')[0] == 'AMBIGUOUS'
# Logical rollback selects an old generation, not deletion of evidence.
assert dispatch(G0,H,'absolute')[0] == 'NO_ELIGIBLE_REGISTERED_METHOD'
print('Registry size:',len(G0),'->',len(G1))
print('Protected regressions: 0/3')
print('Independent synthetic qualification: 1/1')
print('Held-out absolute dispatch: 1/1')
print('All assertions passed')
```

Expected output: registry size 1 to 2; zero protected regressions across three fixtures; one qualification fixture and one held-out absolute dispatch pass. The ambiguity test deliberately injects a second eligible record into a sandbox registry; it is not a qualified production publication.

## 10. Completion record and lifecycle

```yaml
completion_id: gap-absolute-zero-001
base_generation: G0
plane: METHOD
obligation: absolute_displacement_for_zero_baseline
perspective: absolute
search:
  strategy: exhaustive_finite_registry
  coverage: complete_for_declared_registry
  result: NO_ELIGIBLE_REGISTERED_METHOD
candidate: A@1
operation: COMPLETE
scope: zero_baseline_absolute_request
qualification:
  discovery: [E]
  independent_fixture: [Z]
  held_out: [H]
  protected: [A, B, D]
  forbidden_substitution: relative_to_absolute
publication: G1
limitations: synthetic_fixture_only
```

This is an illustrative record, not a production schema or transaction log. A production lifecycle should distinguish OBSERVED, LOCALIZED, GAP_SUPPORTED, PROPOSED, QUALIFYING, QUALIFIED, PUBLISHED, REJECTED, DEFERRED, and INVALIDATED. The diagnostic plane may propose completion but must not grant itself publication authority.

## 11. Completion and method learning proliferation

![Endogenous method learning proliferation](../figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

A supported gap can generate a new learning problem. A completion attempt can expose further gaps: a new method may require scope selection, a new representation may require alignment, and a new diagnostic test may require evidence acquisition. These are potential endogenous triggers rather than guaranteed proliferation.

For each trigger record its parent episode, evidence, distinct obligation, admission decision, budget, and expected verification. Deduplicate semantically equivalent obligations. A failed attempt, a paraphrase, or a new parameter trial is not automatically a new learning problem.

Four evidence levels remain distinct: L1 admitted distinct problem; L2 independently qualified method; L3 observed reuse; L4 measured reinforcement of later learning capability under matched comparisons. The reference experiment illustrates a supplied candidate and finite qualification/reuse; it does not measure autonomous L1 discovery or L4 reinforcement.

## 12. Missing intelligence versus missing information

A missing observation can prevent an existing method from operating. A missing method can prevent available observations from being interpreted. A missing representation can prevent relevant differences from being expressed. These gaps have different remedies.

For example, absent timestamps require evidence acquisition or an explicitly qualified alternative frame, not invented timestamps. An unrepresented transition may require a new CCC link type. A zero denominator requires a domain decision, not an arbitrary epsilon. A missing diagnostic trace may make historical execution unverifiable even if a new replay succeeds.

A useful RDI direction is the least costly authorized experiment that discriminates among these explanations, subject to preservation and risk constraints. Information acquisition and method acquisition should be recorded separately.

## 13. Cross-domain relay

| Research system | Possible completion obligation | Qualification boundary |
|---|---|---|
| TCI | Missing cross-section method for disconnected passages | Preserve topology and passage evidence |
| RDI | Missing observation selection method | Compare information gain and task outcome |
| MI-SESI | Missing event sequence representation | Chronological evidence; no trading claim |
| LMSI | Missing typed language-to-structure mapping | Semantic and executable contract tests |
| SI-SQL | Missing query operator or lineage edge | Query equivalence, authorization, provenance |
| Robotics | Missing transition planner | Simulation and independent safety validation |

The common architecture is transferable; actual methods and thresholds require target-domain qualification. LLMs can propose missing obligations and candidate completions, but their suggestions are not evidence of absence or correctness. Bidirectional distillation between LLM and explicit SI registries is a proposed research direction.

## 14. Testable hypotheses and baselines

| ID | Hypothesis | Proposed falsification test |
|---|---|---|
| H-MI-01 | Explicit gap taxonomy improves diagnostic routing | Compare against undifferentiated failure handling on blinded injected cases |
| H-MI-02 | Contract-aware retrieval distinguishes absence from incomplete search | Compare indexed search with exhaustive finite oracle |
| H-MI-03 | Scoped completion reduces protected regressions | Compare global replacement and scoped extension on matched fixtures |
| H-MI-04 | Reusable completion methods reduce later acquisition cost | Compare persistent registry with reset registry, including acquisition and maintenance costs |
| H-MI-05 | Bounded residual triggers produce useful distinct learning problems | Compare fixed decomposition, rule triggers, and LLM-assisted proposals under equal budgets |

Baselines include ordinary plugin registries, typed service discovery, dependency resolution, rule-based fault diagnosis, program synthesis, and configuration management. These are established alternative approaches, not straw-man systems. The experiment does not establish superiority over them.

Report false gap declarations, missed gaps, search coverage, abstention, qualification yield, protected regressions, reuse frequency, and lifecycle cost. For empirical comparisons use independent cases, fixed scoring, uncertainty intervals, and equal resource budgets. A gap count is not a measure of total intelligence.

## 15. MVP validation roadmap

1. Implement finite typed registry and explicit obligation contracts.
2. Inject execution faults, missing capabilities, blocked capabilities, stale indexes, and missing evidence.
3. Validate diagnostic taxonomy against an exhaustive reference oracle.
4. Add candidate composition and independent forward/reverse qualification.
5. Implement dependency-aware CDE transactions and versioned evidence.
6. Introduce bounded trigger admission and compare persistent reuse against reset baselines.
7. Extend to real chronological market data and cross-domain trajectory cases, with separate downstream qualification.

External meta-control fixes authorization, budget, mandatory tests, and termination. Recursive diagnosis is bounded. Stop when the obligation is discharged, no admissible experiment remains, evidence is insufficient, or the budget is exhausted. Do not turn every unknown into an executable learning task.

## 16. Open residuals and research relay

How can a system discover an obligation for which it has no existing vocabulary? How can it distinguish a missing primitive from a missing composition path? How can approximate retrieval certify adequate coverage? How can completion preserve semantic contracts when schemas evolve? How can the cost of acquiring new capabilities be compared with long-term reuse benefits? How can a diagnostic system recognize gaps in its own diagnostic methods without circular self-qualification?

These questions remain open. A useful relay contribution should provide a concrete task contract, reproducible evidence, competing explanations, a bounded completion proposal, independent tests, and explicit limitations. Negative results and unresolved cases are valuable research assets.

Related repository documents: [Internal RDI specification](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md), [Localized evolution specification](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md), [Proliferation protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md), [Internal RDI extension](EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md), and [Integrated lab](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md). Relative links are planned repository paths and require release-time verification.

## 17. Conclusion

Missing Intelligence Localization extends Internal RDI from correction of existing behavior to identification of unmet computational obligations. Structural Completion provides a disciplined path from such obligations to qualified new capabilities. The central research opportunity is not merely to add components, but to learn how to identify, acquire, organize, qualify, and reuse the capabilities required by evolving tasks.

The synthetic experiment demonstrates only a finite, researcher-authored completion case. General capability discovery, autonomous learning, cross-plane transaction safety, and learning reinforcement remain hypotheses or engineering tasks.

> Discover what is missing, distinguish absence from uncertainty, complete only what the task requires, and preserve qualified intelligence while enabling further bounded learning.
