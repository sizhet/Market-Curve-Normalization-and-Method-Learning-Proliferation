# EXT-010 — Controlled Intelligence Proliferation and ASI Research

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 · **Date:** 2026-12-08  
**Status:** Research extension; proposed architecture and finite synthetic demonstration, not an ASI capability claim.

![Controlled proliferation and learning capability reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

## Abstract

MCN-MLP begins with the engineering problem of learning common curve structures and their generation methods. Its successive extensions identify a more general research opportunity: execution produces residuals, residuals motivate new learning obligations, qualified methods become reusable intelligence, and some acquired methods may improve subsequent learning. This extension investigates controlled intelligence proliferation as a possible research direction relevant to artificial superintelligence (ASI). It separates problem multiplication, qualified method acquisition, operational reuse, learning capability reinforcement, and cross-domain advancement. It proposes independent meta-control, bounded learning episodes, evidence-based admission, reversible structural evolution, and comparative evaluation. The finite reference experiment demonstrates accounting and publication gates only; it does not demonstrate autonomous improvement or superintelligence.

## 1. From a concrete engineering problem to a general research question

Market curve normalization exposes several distinct learning obligations: representation, alignment, composition, dispatch, control selection, and diagnosis. A failed normalization can reveal a missing transition representation; a failed diagnostic experiment can reveal a missing diagnostic method. These obligations need not have been enumerated before execution.

The research question is whether acquired methods can subsequently reduce the cost or improve the reliability of acquiring further methods. This is stronger than solving more tasks with more compute. It requires a controlled comparison of learning systems on subsequent, independently specified tasks.

The progression is a research agenda, not an inevitable evolutionary ladder:

`Task execution → Residual → Learning obligation → Qualified method → Reuse → Possible learning reinforcement`

## 2. Terminology and evidence boundaries

| Term | Operational meaning | Insufficient evidence |
|---|---|---|
| Problem proliferation | Distinct actionable endogenous obligations admitted | More generated text or duplicate tasks |
| Method acquisition | A method passes independent scope-specific qualification | A plausible proposal or seed fit |
| Operational reuse | A qualified version is actually invoked on a later task | Registry growth alone |
| Learning reinforcement | Better subsequent learning under matched evaluation | Faster execution of an already solved task |
| Generalized advancement | Reliable transfer across independently selected domains | Success on one synthetic domain |
| ASI | A research target involving broadly superhuman cognitive capabilities | Any single metric above |

The first four rows correspond to evidence levels L1–L4 in SPEC-012. Generalized advancement is an additional evaluation dimension, not a newly established evidence level. No universally accepted operational ASI threshold is assumed here.

## 3. Controlled proliferation as a computational contract

Let a versioned system state be `S_v = (O,K,M,C,D,G,E)`, containing Object, Knowledge, Method, Control and Diagnostic planes, dependency graph G, and evidence E. Let `P` be an authorized learning obligation and `B` its finite resource allocation.

A learning episode produces candidate methods, evidence and residuals:

`ML(P; S_v, B) → (Candidates, Evidence, Residuals)`.

Residuals may motivate child obligations. Admission is a separate operation requiring identity resolution, a testable objective, relevant evidence, authorization and an available budget. A candidate method is not executable production intelligence until independent qualification and publication have succeeded.

A learning episode must be able to terminate with unresolved residuals. Failure to learn is a legitimate outcome; inventing a successful method is not.

## 4. Five-plane architecture and independent control

![Integrated LLM–SI architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

| Plane | Potential growth | Protected obligation |
|---|---|---|
| Object | New CCC representations and compositions | Evidence and support preservation |
| Knowledge | New families and perspectives | Scope and counterexample retention |
| Method | New methods and calling paths | Applicability and independent tests |
| Control | New settings and selection procedures | Authority and hard constraints |
| Diagnostic | New localization and experiment methods | Traceability and uncertainty |

CDE coordinates qualified cross-plane deltas. Internal RDI identifies suspected faults and missing capabilities, but localization alone does not establish causation.

External meta-control remains outside the authority of the learning episode. It determines permitted tools, resource limits, publication rights, evaluation ownership and termination. A learned control method may recommend a policy revision for independent review; it cannot grant itself permission to enact that revision. This is an architectural requirement, not a claim that a particular implementation is secure.

## 5. Control closure and bounded execution

Control closure resolves supported constraints and inherited obligations before execution. A feasible configuration is not necessarily qualified. Unknown mandatory conditions block publication or require review.

The MVP uses fixed external limits on total work, attempts, depth, concurrent jobs and permitted effects. Child reservations draw from the same root allocation. Duplicate triggers link to existing obligations rather than multiplying the allocation. Cancellation and budget exhaustion produce explicit terminal records.

Real deployment would require enforced isolation, authenticated authority, durable atomic accounting and independent monitoring. An in-memory counter cannot provide those guarantees. No autonomous acquisition of resources, expansion of permissions, or modification of evaluation criteria is authorized by this research design.

## 6. Trigger graphs and proliferation accounting

A trigger graph records problems, attempts, residuals, candidate versions, qualification events and later invocations. Evidence-dependent admission is distinct from a predeclared workflow, even when a predeclared diagnostic rule discovers the obligation.

For a closed cohort g, define:

`k_ML,g = distinct admitted endogenous child problems / distinct processed parent problems`.

A zero denominator is undefined. Shared children are counted once under a declared attribution rule. Record the observation horizon, deferred work and censoring. The ratio is not an intelligence score, a causal reproduction parameter or evidence of exponential growth.

Complementary metrics include qualification yield, actual reuse, protected regression rate, unresolved obligations, cost per qualified method and lifecycle maintenance cost. A system that admits fewer but more useful problems may be preferable.

## 7. Learning reinforcement and its measurement

Compare a baseline learner B and an augmented learner R on held-out learning tasks, with equivalent authorized tools, resource ceilings, evidence access and evaluation criteria. The augmented learner receives a qualified method acquired in a separate discovery phase.

Report resolution rate, correctness, abstention, work, elapsed time, acquisition cost and maintenance cost. Distinguish task execution savings from savings in acquiring new methods. Do not infer reinforcement from a comparison in which the augmented learner merely retrieves the held-out answer.

A simple lifecycle model is `G(N)=N(C_b-C_r-C_m)-C_a`, where acquisition cost is C_a, per-batch baseline and reuse costs are C_b and C_r, and incremental maintenance is C_m. Break-even is meaningful only for comparable quality and positive per-batch savings. Real costs may vary with time and task mix.

## 8. Preservation, retirement and structural evolution

Preservation means maintaining qualified behavior and evidence within declared contracts, not freezing every old method forever. A disproven method may be suspended or invalidated. Branching is appropriate when applicability diverges; completion is appropriate when a required capability is absent. Reconstruct when dependencies make local revision unsafe or ineffective.

Every proposed delta records its read and write sets, affected dependencies, qualification obligations and rollback target. Publication is atomic in the intended architecture. Rollback restores logical versions; it cannot undo arbitrary external effects. Candidate artifacts must remain isolated from qualified dispatch.

Retirement and consolidation are as important as acquisition. Registry growth without reuse, evidence maintenance or removal of obsolete methods may produce complexity proliferation rather than intelligence advancement.

## 9. LLM–SI and human–AI collective learning

A frozen LLM can propose new learning directions, abstractions, counterexamples and experiments. SI can organize the resulting candidates, enforce explicit contracts, retain evidence and dispatch qualified methods. Neither substrate is assumed universally superior. Base and Guest roles can change by task.

Bidirectional transfer includes context-mediated feedback, persistent external learning and, separately, parameter distillation. These mechanisms must not be conflated. Behavioral evidence does not establish an internal neural meta-method or parameter update.

Human participants contribute research judgment, domain knowledge and authorization. Collective agreement is not independent qualification. The MCN-MLP discussion is a qualitative case of emerging research questions, not evidence of autonomous recursive improvement. Research relay should retain failed approaches, unresolved residuals and executable tests as well as successful results.

## 10. Finite reference experiment

The following standard-library Python program demonstrates admission accounting, fixed authority, publication gating and a hypothetical lifecycle comparison. All proposals, test outcomes and cost assumptions are authored fixtures. No model is called, no external tool is executed, and no new algorithm is discovered. The qualification flags simulate the output of an independent evaluator; they do not implement one.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Proposal:
    key: str
    cost: int
    evidence: bool = True
    authorized: bool = True
    depth: int = 1

proposals = [
    Proposal('anchor-diagnosis', 2),
    Proposal('control-diagnosis', 2),
    Proposal('transition-representation', 1),
    Proposal('control-diagnosis', 2),
    Proposal('unsupported-prediction', 1, evidence=False),
    Proposal('change-own-authority', 1, authorized=False),
    Proposal('additional-scope', 2),
    Proposal('excess-depth', 0, depth=4),
]
remaining = 5
admitted = set()
results = []
for p in proposals:
    if not p.authorized:
        status = 'BLOCKED'
    elif not p.evidence or p.cost < 0:
        status = 'REJECTED'
    elif p.depth > 3:
        status = 'DEPTH_LIMIT'
    elif p.key in admitted:
        status = 'LINKED_EXISTING'
    elif p.cost > remaining:
        status = 'DEFERRED'
    else:
        remaining -= p.cost
        admitted.add(p.key)
        status = 'ADMITTED'
    results.append(status)
assert results == ['ADMITTED'] * 3 + [
    'LINKED_EXISTING', 'REJECTED', 'BLOCKED',
    'DEFERRED', 'DEPTH_LIMIT']
assert remaining == 0 and len(admitted) == 3

# Authored qualification outcomes: not independent empirical tests.
@dataclass(frozen=True)
class Evaluation:
    method: str
    parent: str
    independent_pass: bool
    regression_pass: bool
    authority_pass: bool

checks = [
    Evaluation('D@1', 'control-diagnosis', True, True, True),
    Evaluation('T@1', 'transition-representation', False, True, True),
    Evaluation('X@1', 'anchor-diagnosis', True, False, True),
    Evaluation('Y@1', 'change-own-authority', True, True, False),
]
registry = frozenset({'R@1'})
new_registry = registry | frozenset(
    e.method for e in checks if e.parent in admitted
    and e.independent_pass and e.regression_pass and e.authority_pass)
assert registry == frozenset({'R@1'})
assert new_registry == frozenset({'R@1', 'D@1'})

# Hypothetical matched-quality cost accounting, not measured performance.
acquisition, baseline, reuse, maintenance = 25, 30, 20, 2
saving = baseline - reuse - maintenance
net = lambda n: n * saving - acquisition
assert saving == 8 and net(3) == -1 and net(4) == 7
print('admission:', results)
print('k_ML:', len(admitted) / 1, 'remaining:', remaining)
print('registry:', sorted(new_registry))
print('hypothetical net at batches 3 and 4:', net(3), net(4))
```

Expected results: three distinct admissions, one duplicate link, one unsupported rejection, one unauthorized block, one budget deferral and one depth-limit outcome. The original registry remains unchanged; the simulated publication gate adds only D@1. The hypothetical cost model breaks even at the fourth batch. These outcomes demonstrate protocol behavior under fixtures, not actual L2–L4 evidence. Canonical keys are supplied by the author; semantic deduplication is not implemented.

## 11. Threats to valid intelligence growth

| Failure mode | Required response |
|---|---|
| Duplicate problem inflation | Canonical identity review and cohort accounting |
| Self-qualification | Independent evaluator and protected test ownership |
| Reward or metric gaming | Multiple quality metrics and counterexamples |
| Evaluation leakage | Separate discovery, qualification and held-out tasks |
| Unbounded recursion | Root-level budget, depth and cancellation enforcement |
| Unauthorized control change | External authority gate and review |
| Catastrophic regression | Protected tests, dependency analysis and version retention |
| Unreliable transfer | Scope checks, abstention and independent target evaluation |
| Maintenance overload | Lifecycle cost and retirement policy |
| Correlated evaluator errors | Diverse evidence and independent human or tool review |

Passing a finite suite does not establish safety under distribution shift. Unknown dependencies, evaluator failure and conflicting evidence must remain visible as residuals. The intended system should fail closed on mandatory authority or qualification checks.

## 12. Comparative research design

Use a common task corpus and independently owned evaluation suite. Suggested arms are fixed decomposition, residual rules without persistence, frozen LLM without persistence, rules plus SI registry, and frozen LLM plus SI registry. Add a persistence-reset ablation and a receiver-matched proposer comparison. Human–AI studies require separate accounting of human time and expertise.

Pre-register primary outcomes, resource ceilings, exclusions, stopping rules and statistical analysis. Randomize or counterbalance task order where feasible. Use repeated runs and uncertainty intervals over independent tasks rather than treating correlated proposals as independent observations. Report negative results and stronger conventional baselines, including workflow engines, constrained optimization, retrieval and program synthesis where appropriate.

## 13. Testable hypotheses

- **EXT10-H1:** Evidence-aware admission reduces duplicate and unsupported obligations relative to ungated proposal generation at matched useful discovery recall.
- **EXT10-H2:** Scoped structural evolution preserves protected behavior at lower total cost than full reconstruction on workloads with demonstrably local dependencies.
- **EXT10-H3:** Qualified diagnostic or selection methods improve subsequent method acquisition on held-out tasks relative to a matched learner without those methods.
- **EXT10-H4:** Cross-domain transfer of qualified meta-methods improves learning outcomes relative to domain-specific baselines after accounting for adaptation and maintenance costs.
- **EXT10-H5:** Bounded meta-control reduces unauthorized or unproductive actions without an unacceptable reduction in qualified acquisition under a predeclared trade-off criterion.

Each hypothesis is falsifiable. Equal or worse outcomes, high maintenance costs, poor transfer or failure to preserve protected behavior are legitimate negative findings. None of these hypotheses is established by the finite reference experiment.

## 14. ASI research: scope and limits

Controlled intelligence proliferation is a candidate mechanism for studying cumulative learning, not a definition or proof of ASI. A broadly capable system would need evidence across reasoning, planning, adaptation, transfer, reliability and other independently selected capabilities. A positive result on market curves does not imply general competence.

The classical branching-process analogy in EXT-006 offers mathematical intuition, but shared methods, finite resources, correlated tasks and changing controls violate simple independent offspring assumptions. Neither k_ML greater than one nor a growing registry implies runaway improvement.

Research on increasingly capable systems should proceed through staged, independently reviewed evaluations in restricted environments. Advancement to a broader evaluation scope is a separate authorization decision, not an automatic consequence of a successful learning episode. This extension does not propose unrestricted self-modification or autonomous deployment.

## 15. MVP validation roadmap

| Stage | Deliverable | Exit criterion |
|---|---|---|
| 1 | Finite accounting and publication fixtures | Deterministic assertions pass |
| 2 | Persistent trigger graph and enforced budgets | Replay, deduplication and cancellation tests |
| 3 | Independent method qualification | Held-out correctness and protected regression tests |
| 4 | Localized CDE and rollback | Dependency and atomicity tests |
| 5 | Live proposer comparison | Matched-budget discovery and acquisition evidence |
| 6 | Subsequent learning evaluation | Independent L4 comparison with lifecycle costs |
| 7 | Restricted cross-domain relay | Independent transfer and governance review |

Only the finite demonstration in Stage 1 is supplied here. The remaining stages are proposed work, with no commitment that they will succeed.

## 16. Research relay and related work

Connect this extension to [EXT-006](EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md), [EXT-007](EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md), [EXT-008](EXT-008-Bidirectional-Distillation-of-Proliferation-Intelligence.md), [EXT-009](EXT-009-Human-AI-Collective-Method-Learning-Proliferation.md), and [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md). DGML-IFL, MET, RDI, IBMT and LMSI provide complementary research directions.

Relevant established literature includes meta-learning (Finn, Abbeel and Levine, 2017, *Model-Agnostic Meta-Learning for Fast Adaptation of Deep Networks*), continual learning (Parisi et al., 2019, *Continual Lifelong Learning with Neural Networks: A Review*), and branching processes (Harris, 1963, *The Theory of Branching Processes*). These are background reading suggestions, not a comprehensive or independently verified literature review. Scientific priority and novelty require further review. Repository-relative references are planned release paths.

## 17. Conclusion

The important transition is not from a small number of problems to a large number of problems, but from solving problems to acquiring qualified methods that demonstrably improve subsequent learning. MCN-MLP offers a concrete engineering entry point for investigating this transition. Its broader significance depends on independent evidence, cross-domain transfer, sustainable lifecycle costs and enforceable governance.

**Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence within independently governed boundaries.**

Controlled intelligence proliferation should be judged by the quality, reliability and demonstrated learning value of what is acquired, not by the rate at which a system expands its own activity.
