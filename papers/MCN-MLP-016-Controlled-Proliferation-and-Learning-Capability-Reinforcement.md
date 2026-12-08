# MCN-MLP-016 — Controlled Proliferation and Learning Capability Reinforcement

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research hypothesis and specification-oriented conceptual design

![Controlled Proliferation and Learning Capability Reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

## Abstract

Endogenous Method Learning Proliferation (EMLP) describes the possibility that a method-learning episode exposes additional method-learning problems. Proliferation alone, however, does not establish useful intelligence growth. A system may generate redundant problems, incompatible methods, expensive qualification obligations, and increasingly fragile dependencies. This paper proposes a controlled architecture that converts selected endogenous learning opportunities into evidence-qualified, reusable intelligence and evaluates whether that intelligence improves subsequent learning. The architecture combines a typed trigger graph, hierarchical Control CCC, Internal RDI, Two-Ways CCC qualification, resource-bounded admission, and reversible CDE evolution. We distinguish problem reproduction, qualified method acquisition, operational reuse, and learning-capability reinforcement. Reinforcement is defined operationally through improvements on independent subsequent learning tasks at comparable resource and qualification standards. Market curve normalization supplies the motivating case, including reusable diagnostic, control, alignment, and evolution methods. A synthetic example, candidate record schema, scheduling protocol, and controlled validation roadmap are provided. Neither autonomous recursive improvement nor unbounded intelligence growth is assumed.

## 1. From proliferation to reinforcement

[MCN-MLP-015](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md) identifies five sources of endogenous learning problems: decomposition, residuals, control, qualification, and transfer. Each can generate further opportunities, but an opportunity is not an acquired method, and an acquired method is not necessarily an improvement in learning capability.

The next engineering question is therefore how to select, qualify, preserve, and reuse the products of proliferation. A system should sometimes stop exploring, reuse an existing method, or invalidate a previously accepted branch. These actions are not failures of growth; they are necessary components of controlled growth.

The objective is not maximum branching. It is a sustained improvement in useful capabilities and in the processes that acquire those capabilities, subject to explicit evidence, cost, and preservation constraints.

## 2. Four distinct levels of growth

| Level | Observable outcome | What it does not establish |
|---|---|---|
| Problem proliferation | Distinct admitted learning problems | Successful solutions |
| Method acquisition | New qualified method versions | General applicability |
| Operational reuse | Qualified methods used on later tasks | Better ability to learn unfamiliar methods |
| Learning-capability reinforcement | Improved later learning under matched evaluation | Unbounded or autonomous general intelligence growth |

A method that normalizes a known family faster is operationally valuable. A method that identifies why an unfamiliar family cannot be normalized, selects informative experiments, and helps qualify a new normalization method may additionally reinforce learning capability. The distinction depends on measured function, not the method's name or position in a hierarchy.

Here reinforcement denotes capability improvement; it does not require a reinforcement-learning algorithm or a reward-trained policy.

## 3. Reinforcement-bearing intelligence objects

Several classes of acquired intelligence can participate in reinforcement:

| Acquired intelligence | Potential effect on later learning |
|---|---|
| Representation and framing methods | Expose comparable evidence and reduce irrelevant variation |
| Differential organization and retrieval | Locate relevant prior methods and counterexamples |
| Control CCC and closure rules | Eliminate provably inadmissible settings and prioritize trials |
| Diagnostic methods | Localize faults and choose discriminating probes |
| Qualification methods | Improve the reliability or cost of acceptance tests |
| Evolution methods | Restrict changes to affected dependencies and preserve valid capabilities |
| Transfer methods | Identify conditions under which prior methods can be adapted |

These objects must retain applicability, provenance, limitations, and version lineage. A useful diagnostic shortcut in one curve family may be misleading in another. Reinforcement is conditional, and evidence supporting a method's direct function does not automatically support its meta-level benefit.

## 4. Controlled proliferation architecture

The five logical planes remain the Object, Knowledge, Method, Control, and Diagnostic planes. CDE provides cross-plane reversible evolution. The trigger graph records learning episodes and their relationships; it is not a sixth computational plane required by the MVP.

A candidate loop is:

```text
Learning episode -> residual or new opportunity
  -> Internal RDI and evidence-supported problem proposal
  -> deduplication and Control CCC admission
  -> resource-bounded learning and controlled experiments
  -> Two-Ways CCC qualification
  -> CDE commit, defer, reject, or rollback
  -> dispatch and reuse on subsequent tasks
  -> independent reinforcement evaluation
  -> qualified updates to learning methods and controls
```

The loop is bounded by an external Meta-Control Authority. In the initial implementation, the system cannot rewrite its own hard budgets, protected contracts, or final acceptance criteria. Learning proposals may recommend changes to these rules, but such changes require separate authorization and evaluation.

## 5. Admission and structural deduplication

A proposed learning problem should contain a source episode, residual evidence, target capability, applicability scope, candidate evaluation contract, and estimated resource requirement. Admission is distinct from method qualification: an admitted problem may remain unsolved.

Compare proposals using typed target capabilities, input/output contracts, scope, residual signatures, and evidence. Similar text is insufficient to establish identity. A single problem may have multiple trigger parents; preserve those links without scheduling duplicate learning work. Conversely, two similar residuals may require distinct methods if their contracts differ.

Admission requires an actionable target, nonredundancy or justified refinement, a feasible evaluation plan, and available authorization. Uncertain cases can be deferred with an explicit evidence request. Rejected proposals retain a reason code so that recurring false triggers can themselves become diagnostic evidence.

## 6. Resource allocation and priority

Let a candidate problem p have estimated benefit V(p), probability of producing a qualified method q(p), expected cost C(p), maintenance burden M(p), and risk R(p). A provisional ranking is

$$
S(p)=\frac{q(p)V(p)-\lambda M(p)-\mu R(p)}{\max(C(p),\epsilon)}.
$$

The quantities must be defined on compatible scales; epsilon is a positive cost floor. This is a heuristic, not an optimal scheduling theorem. Hard constraints, dependency readiness, and protected exploration allocations precede ranking. Uncertain estimates should be logged and calibrated against actual outcomes.

A finite budget covers proposal generation, retrieval, experiments, qualification, storage, and maintenance. Reserve a portion for independent evaluation and rollback. An exploration allocation prevents a greedy score from permanently excluding rare but valuable capabilities. Safety or integrity failures can suspend the queue irrespective of priority.

## 7. Control Closure and bounded search

Control Closure can reduce redundant trials by propagating sound constraints, composing compatible settings, and resolving scoped inheritance. For example, a normalization method that requires strictly increasing timestamps must not receive a time transformation that reverses ordering. Such a candidate can be excluded by its contract without running a numerical experiment.

Heuristic prioritization is different from sound exclusion. A method with low predicted benefit may be deferred, but should not be declared impossible. Closure must retain explanations, versioned premises, and unresolved alternatives. When a premise changes, dependent exclusions must be reconsidered.

Control learning may propose better admission rules, resource allocation policies, or probe-selection strategies. These proposals are subject to the same qualification process as other methods, with additional governance constraints when they affect the learning system itself.

## 8. Measuring proliferation without confusing it with capability

For a completed parent cohort P, define

$$
k_{ML}=\frac{N_{admitted,new}}{|P|}.
$$

Count each distinct newly admitted child once across the cohort; preserve multiple-parent attribution separately. Use a declared observation horizon and report pending admissions and censored episodes. This is a reproduction statistic for learning problems, not an intelligence growth rate.

Additional measures include qualified-method yield (qualified new method versions divided by admitted problems in a matched cohort), resource-normalized yield (qualified reusable methods per unit total cost), duplicate proposal rate, protected-contract regression rate, and maintenance cost. Report qualification failures and unresolved backlog alongside successful outcomes.

A high reproduction statistic with low qualified yield or rising regression cost is a warning, not evidence of successful reinforcement. A low reproduction statistic may be appropriate when existing methods already cover the task population.

## 9. Operational definition of learning-capability reinforcement

Freeze a baseline learning system A0 and an evolved system A1. Evaluate both on a held-out collection T of learning problems whose solutions were not available during acquisition. Use identical data access, qualification contracts, resource ceilings, and task order or randomized counterbalanced order.

For each task record success, total learning cost, time to qualification, evidence quality, and protected-capability regressions. Let s(A,T) denote the fraction of tasks producing qualified methods within budget. Let c(A,T) denote mean total cost per attempted task, including failures. Candidate reinforcement indicators are

$$
\Delta s=s(A_1,T)-s(A_0,T),\qquad \Delta c=c(A_0,T)-c(A_1,T).
$$

Report both rather than hiding trade-offs in a single score. Cost reductions accompanied by lower qualification standards are not reinforcement. Success gains accompanied by greater cost require an explicit resource trade-off. Compare lifecycle costs including acquisition and maintenance of the reinforcing methods, and use paired uncertainty estimates over tasks and repeated seeds.

A claim of reinforcement is supported when the evolved system improves a preregistered learning outcome without violating protected contracts or the agreed resource trade-off. It remains limited to the evaluated distribution and conditions.

## 10. Synthetic market curve case

Consider a system that has learned a normalization method for a seed family of rising and falling segments. A new family contains short event boundaries whose importance is lost under a broad merge tolerance. Internal RDI identifies candidate failures in framing, composition, and control. Controlled experiments isolate a missing event-preservation constraint in this synthetic setup.

The parent learning episode proposes five child problems: event-sensitive merge, event-boundary detection, control selection, diagnostic probe ordering, and a duplicate description of event-sensitive merge. Deduplication leaves four distinct proposals. With a budget for three, admit event-sensitive merge, control selection, and diagnostic probe ordering; defer boundary detection because its required labels are unavailable. Suppose two methods qualify and control selection remains unresolved. The parent produces k_ML = 3, with qualified yield 2/3. These numbers describe the illustrative episode only.

The qualified diagnostic method uses a low-cost event-boundary probe before testing framing changes. To test reinforcement, construct ten independent learning tasks with different planted failure configurations. The following values are invented to demonstrate reporting, not measured results:

| Measure | Frozen baseline | Diagnostic method enabled |
|---|---:|---:|
| Tasks attempted | 10 | 10 |
| Qualified solutions | 6 | 8 |
| Total learning cost (units) | 100 | 80 |
| Mean cost per attempt | 10 | 8 |
| Protected-contract regressions | 0 | 0 |

The illustrative differences are +0.20 in success fraction and +2 cost units saved per attempt. If acquisition and maintenance of the diagnostic method cost 30 additional units, the first ten-task lifecycle costs 110 rather than 100. The learning-stage improvement therefore does not yet establish net lifecycle savings. Further reuse might amortize the investment, but that is an empirical question. A real experiment must test unseen failure types and report uncertainty.

## 11. Reinforcement through calling paths

A successful learning episode can yield more than its final method. It can yield a reusable calling path: locate a candidate family, inspect the residual, select a probe, evaluate competing explanations, revise a method, and run protected-contract tests.

A calling path should be represented as typed operations with preconditions, branching conditions, evidence requirements, and stopping rules. Merely replaying a successful sequence is insufficient when the next problem has different conditions. Learn when a path is applicable, when to shorten it, and when to branch or abstain.

This provides a connection to Dynamic Growing Method Learning and Iterative Localization: the learned path can become a dispatchable method, and its own failures can expose further learning problems. The path must remain independently testable rather than relying on a narrative of successful reasoning.

## 12. Preservation, negative evidence, and lifecycle management

Use the localized evolution mechanism in [MCN-MLP-014](MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md). A candidate delta is evaluated against its target contract and protected capabilities. Record dependency boundaries and invalidate affected cached qualifications when premises change.

Preserve negative evidence as well as successful methods. Failed probes, rejected settings, and counterexamples can prevent repeated search, provided their scope and assumptions are retained. Negative evidence is not a universal prohibition.

Branching is appropriate when incompatible conditions support different methods. Merge branches only when commonality and retained distinctions are qualified. Archive superseded methods and retain lineage; do not silently delete evidence. Periodically assess storage, retrieval, qualification, and dependency maintenance costs. A growing system must be able to retire operational complexity while preserving auditability.

## 13. Candidate reinforcement record

```yaml
record_type: learning_capability_reinforcement
record_id: LCR-001
status: candidate
source_episode: ML-012
acquired_method:
  id: diagnostic-event-probe
  version: 0.1.0
  scope: event-sensitive-curve-composition
  qualification_refs: [Q-012]
trigger_refs: [TR-021, TR-024]
evaluation:
  baseline_snapshot: A0
  evolved_snapshot: A1
  held_out_suite: T-001
  qualification_contract: QC-001
  budget_per_task: 12
  metrics: [success_fraction, cost_per_attempt, regression_rate]
  acquisition_cost: 30
  results: null
control:
  authority: external-mvp
  rollback_ref: DELTA-012
  protected_contracts: [event-preservation, causal-availability]
  expiry_or_review: required
```

The schema is illustrative. The method's qualification reference concerns its direct diagnostic function; the reinforcement record remains a candidate until independent evaluation is complete. A null result must not be interpreted as zero or as a successful test.

## 14. Candidate scheduling and evaluation protocol

```text
while authorized_budget_remains and ready_queue_not_empty:
    p = select_ready_problem_under_control(ready_queue)
    if duplicate(p): attach_provenance_and_skip(p); continue
    if not admission_contract_satisfied(p): defer_or_reject(p); continue
    snapshot = capture_versioned_state()
    result = learn_with_bounded_experiments(p)
    if qualifies(result) and protected_contracts_pass(result):
        commit_reversible_delta(result, snapshot)
        register_dispatchable_method(result)
        if potential_learning_capability_effect(result):
            schedule_independent_reinforcement_test(result)
    else:
        rollback_or_discard_candidate(snapshot)
    record_costs_and_negative_evidence(result)
    proposals = extract_evidence_supported_triggers(result)
    enqueue_distinct_authorized_proposals(proposals)
    if stop_condition_met(): break
```

The evaluation budget is reserved separately. Candidate experiments execute in isolated state; commits require version checks. The pseudocode omits distributed concurrency, failure recovery, and exact cost accounting, which belong to implementation specifications. Stop conditions include exhausted budgets, no admissible ready problem, repeated lack of progress, invalid evidence, and authority suspension. A deferred problem can be reopened when new evidence or authorization arrives.

## 15. MVP validation roadmap

| Experiment | Comparison | Primary evidence |
|---|---|---|
| E1 Admission | Indiscriminate queue vs qualified admission | Distinct qualified yield and backlog |
| E2 Scheduling | FIFO vs benefit-cost ranking with exploration | Lifecycle cost and success |
| E3 Closure | Trial search vs sound constraint propagation | Trials avoided and valid candidates retained |
| E4 Reuse | Relearning vs dispatch of acquired methods | Cost and transfer failures |
| E5 Reinforcement | Frozen baseline vs acquired diagnostic/control methods | Held-out learning success and cost |
| E6 Preservation | Unrestricted updates vs reversible scoped evolution | Protected-contract regressions |
| E7 Saturation | Fixed budgets across successive cohorts | Marginal yield, maintenance, and stopping behavior |
| E8 Attribution | Full evolved system vs individual capability ablations | Contribution of each acquired method |

Begin with synthetic curves and planted faults. Then use chronologically separated historical market data with point-in-time availability. Separate discovery, qualification, and reinforcement evaluation sets; prevent test-suite feedback from contaminating acquisition. Compare against established configuration search, active learning, fault diagnosis, caching, and fixed task decomposition. Match computational and human assistance budgets. No trading profitability claim follows from these experiments.

## 16. Testable hypotheses

These refine program-level H10 and H11; reconcile identifiers with the repository-wide registry before release.

- **H10e:** Contract-aware admission reduces redundant work relative to indiscriminate expansion at comparable discovery coverage.
- **H11g:** Resource-bounded scheduling improves qualified reusable yield per lifecycle cost relative to FIFO under matched budgets.
- **H11h:** Qualified diagnostic calling paths improve held-out method-learning success or cost without weakening qualification.
- **H11i:** Acquired Control CCC reduces later learning trials while retaining admissible candidates under sound constraints.
- **H11j:** Dependency-aware reversible evolution reduces protected-capability regressions compared with unrestricted updates.
- **H11k:** Some acquired learning methods retain measurable benefit after controlling for cached answers, benchmark familiarity, and extra computation.

Counterevidence includes reduced discovery coverage, increased maintenance burden, weaker evidence quality, no held-out improvement, or gains attributable solely to greater resources. Specify acceptance thresholds and statistical analysis before running experiments.

## 17. Open residuals and cross-domain relay

Important unresolved questions include estimating long-term benefit before a method exists, allocating credit across multiple parent episodes, detecting diminishing returns, avoiding self-confirming qualification rules, and balancing specialization with generalization. A system that learns to choose easier tasks can appear more capable without improving on a fixed task distribution. A system that optimizes its own metrics can undermine the evidence contract. External governance and independent evaluation remain essential.

The architecture may be compared with meta-learning, continual learning, automated algorithm configuration, program synthesis, active learning, and self-improvement research. No priority or novelty claim over these literatures is established here. The next paper considers LLMs as potential pioneers of implicit method-learning proliferation; inference-time proposals must be distinguished from persistent acquisition and measured reinforcement.

Related directions:

- [MCN-MLP-011 — Control Closure](MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [MCN-MLP-013 — Diagnostic Method Learning](MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [MCN-MLP-015 — Endogenous Proliferation](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [MCN-MLP-017 — LLM as a Potential Pioneer](MCN-MLP-017-LLM-as-a-Potential-Pioneer-of-Implicit-Method-Learning-Proliferation.md)
- [SPEC-012 — Trigger Graph and Proliferation Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [EX-012 — Proliferation Lab](../examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [Proliferation Metrics](../research/PROLIFERATION-METRICS.md)
- [EXT-010 — Controlled Intelligence Proliferation and ASI Research](../extensions/EXT-010-Controlled-Intelligence-Proliferation-and-ASI-Research.md)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)

## 18. Conclusion

Controlled proliferation is the discipline of selecting justified learning opportunities, qualifying their products, preserving valid intelligence, and testing whether acquired methods strengthen later learning. It transforms proliferation from a count of branches into a research program about the quality, cost, and durability of growing capabilities.

The market curve normalization case provides concrete learning objects and experimentally accessible residuals. The proposed architecture is not evidence of autonomous recursive self-improvement or ASI. Its value must be established through controlled, reproducible comparisons and independent qualification.

> **Control proliferation by evidence and resources, preserve qualified intelligence, and measure growth by the ability to learn better again.**
