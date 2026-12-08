# MCN-MLP-013 — Diagnostic Method Learning and Controlled Delta Experiments

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Version: v0.1.0 | Date: 2026-12-08  
Status: Research proposal and candidate engineering design

![Diagnostic method learning and controlled delta experiments](../figures/Fig-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.png)

## Abstract

Internal Residual and Directional Intelligence (RDI) localizes deficiencies in an intelligence system, but localization alone does not establish which intervention is justified. This paper proposes a complementary architecture in which diagnostic hypotheses are tested through controlled, reversible Delta experiments, and the successful diagnostic procedures themselves become objects of method learning. A diagnostic method is not merely a mapping from an error label to a repair. It is a conditional procedure for selecting observations, identifying candidate structural regions, constructing discriminating interventions, evaluating evidence, and determining whether revision, branching, further observation, or abstention is appropriate. Market curve normalization provides an initial experimental domain in which Object, Knowledge, Method, Control, and Diagnostic planes interact. The proposed architecture combines Two-Ways CCC qualification, Internal RDI, hierarchical Control CCC, and CDE-based reversible evolution. Its central hypothesis is that qualified diagnostic methods can reduce the cost of subsequent learning while generating distinct new method-learning problems. Neither causal identification nor autonomous improvement is assumed merely from successful local repair.

## 1. From fault localization to diagnostic method learning

[MCN-MLP-012](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md) establishes the distinction between a residual and its possible structural origin. A poor normalization result may arise from framing, composition, family assignment, method selection, control inheritance, incomplete observations, or an inadequate diagnostic procedure. Multiple explanations may remain compatible with the same observed residual.

The next question is how to distinguish these explanations economically. Repeatedly rebuilding the entire system is a possible baseline, but it discards the opportunity to reuse already qualified intelligence. A more selective strategy is to learn how to diagnose, not merely how to repair.

Three learning objects must be distinguished:

| Object | Learning question |
|---|---|
| Computational method | How should the curve be normalized? |
| Diagnostic method | How can the source of an unsatisfactory normalization be distinguished? |
| Diagnostic learning method | How can new diagnostic procedures be discovered and qualified? |

The third level is a candidate mechanism of endogenous method-learning proliferation. It does not imply that every diagnostic episode must create a new method.

## 2. Diagnostic problem and evidence contract

Let a versioned system state be S = (O, K, M, C, D), representing the five logical planes. For an observation x and an execution trace p, the system produces y = F(S, x, p). A qualification contract Q evaluates the result against required properties and returns a residual vector r, together with evidence and uncertainty.

A diagnostic episode extends the record introduced in MCN-MLP-012:

    F = (O, M, C, R, L, Delta, E)

Here O identifies observations and relevant object versions, M identifies the executed methods and calling path, C records effective control settings, R records residuals, L records candidate locations, Delta records proposed interventions, and E records evidence. Knowledge and diagnostic plane references are included in L and E, rather than silently omitted from the system state.

The contract must preserve the original observation, execution environment, effective settings, method versions, qualification criteria, and observation availability time. Without these, an apparent repair may merely reflect a changed evaluation procedure or access to future data.

## 3. Diagnostic methods as first-class intelligence objects

A candidate diagnostic method is represented as:

    DM = (A, T, H, P, I, Qd, B, E, V)

A is its applicability scope; T is the residual signature; H is a hypothesis-generation procedure; P is an observation or probing policy; I is an intervention construction procedure; Qd is the diagnostic qualification contract; B is the resource and authority budget; E is accumulated evidence; V is version lineage.

A method may be a simple decision rule, a conditional Calling Path, a bounded search policy, or a composition of diagnostic primitives. The MVP need not implement unrestricted program synthesis. It can begin with a registry of typed probes and a finite library of experiment templates.

Diagnostic methods should be indexed by residual signature, affected plane, applicable method family, effective control context, and evidence strength. The same diagnostic procedure may apply across several curve families, while visually similar residuals may require different diagnostic procedures.

## 4. Controlled Delta experiments

A Delta experiment evaluates a proposed change against a fixed reference state. CDE supplies the engineering mechanism for constructing a candidate state without immediately replacing the qualified baseline.

    S_candidate = apply(S_baseline, Delta)
    y_baseline  = execute(S_baseline, x)
    y_candidate = execute(S_candidate, x)

The experiment records the intended change, actual dependency footprint, held-fixed conditions, evaluation data, and qualification outcome. A nominally single-setting intervention may propagate to several derived objects; those changes must be recorded rather than treated as independent interventions.

A minimal experiment includes:

- A falsifiable hypothesis and a competing explanation.
- An explicit intervention and its allowed scope.
- A baseline snapshot and replayable observation set.
- Positive qualification tests and counterexample tests.
- A resource budget, stopping rule, and rollback condition.

The result may support, contradict, or fail to distinguish the hypothesis. An inconclusive experiment is a valid outcome and may itself identify a useful observation or diagnostic-learning problem.

## 5. Two-Ways CCC qualification

Forward qualification asks whether the proposed Delta resolves the targeted residual under its intended applicability conditions. Reverse qualification asks whether the resulting representation or decision remains consistent with constituent evidence, counterexamples, and required distinctions. These are complementary qualification directions, not an assumption that normalization is mathematically invertible.

For a loss vector J, define a paired improvement on the same evaluation observations:

    improvement(Delta) = J_baseline - J_candidate

A candidate is not accepted solely because one component improves. Hard constraints must hold, critical distinctions must remain recoverable to the required degree, and protected regression cases must pass. Soft objectives such as runtime and complexity may be compared only after mandatory constraints are satisfied.

Qualification criteria are fixed before an experiment. Changing them is a separate authorized Control CCC experiment, not a means of retroactively declaring a failed candidate successful.

## 6. Cross-plane intervention design

| Plane | Example diagnostic intervention | Evidence to preserve |
|---|---|---|
| Object | Split a merged block at an event boundary | Raw points and constituent lineage |
| Knowledge | Reassign a candidate curve family | Prior family memberships and counterexamples |
| Method | Substitute a framing or alignment primitive | Method version and calling trace |
| Control | Override a tolerance within an authorized scope | Effective settings and inheritance trace |
| Diagnostic | Add a discriminating probe | Earlier hypotheses and failed probe outcomes |

Interventions may target a Node, Link, Calling Path, or hypothesized Missing Intelligence. The last case is particularly important: adding a missing capability is a structural completion proposal, not proof that the proposed capability was uniquely necessary.

When two planes interact, isolated interventions may be insufficient. A small factorial experiment can distinguish conditional effects from apparent independent effects. The resulting evidence is conditional on the tested cases and intervention semantics.

## 7. Synthetic worked example: a lost event boundary

Consider the artificial trajectory with x = (0, 1, 2, 3, 4), y = (0, 1, 2, 3, 4), and a typed event at x = 2. The event is available at observation time and must remain a boundary in the structural sentence. The numerical slopes are all 1. A slope-only merge produces one block [0,4], with zero numerical reconstruction error but one missing mandatory boundary.

Two competing explanations are proposed:

- H_C: the method supports event protection, but the effective control setting disables it.
- H_M: the selected merge method does not consume event-boundary information.

For illustration, suppose the original method M0 ignores the event flag, whereas candidate M1 checks it only when protection is enabled. The following outcomes follow from these stipulated rules; they are not measured market results.

| Trial | Method | Protect events | Missing boundaries | Reconstruction error |
|---|---|---|---:|---:|
| Baseline | M0 | false | 1 | 0 |
| Delta C | M0 | true | 1 | 0 |
| Delta M | M1 | false | 1 | 0 |
| Delta CM | M1 | true | 0 | 0 |

The joint intervention yields [0,2] and [2,4], with the shared boundary retained. The isolated interventions fail. Under the specified execution semantics, the interaction between method capability and effective settings explains the outcome. A single-plane diagnosis would have been inadequate.

The candidate must also be tested on a no-event curve, a curve with multiple events, a noisy curve, and a prefix for which the event is not yet observable. The no-event case should not be unnecessarily split solely because protection is enabled. The prefix case must not use the future event label. A hard event-preservation contract cannot be disabled in production; the false-setting cases are sandboxed negative controls.

## 8. Learning the diagnostic procedure from the example

The useful learning result is not simply the rule 'enable event protection.' A reusable diagnostic method may instead be:

1. Detect a structural boundary residual despite acceptable numerical error.
2. Retrieve the effective settings and verify the method's event-consumption contract.
3. Compare the execution trace against that contract.
4. If the two explanations remain indistinguishable, run bounded isolated and joint interventions.
5. Qualify the repair on positive, negative, and temporally valid cases.
6. Store the applicable context, evidence, and unresolved alternatives.

This procedure may transfer to volume-event preservation, regime-boundary preservation, or other typed structural constraints. Transfer requires new evidence; shared terminology alone does not establish applicability.

A subsequent episode may reveal that event metadata is absent rather than ignored. The existing diagnostic method should then abstain or propose a missing-observation investigation, rather than force the previous repair.

## 9. Probe selection and diagnostic economics

The objective is not to maximize the number of experiments. It is to acquire sufficient discriminating evidence at acceptable cost. Given candidate hypotheses H and permitted probes P, a candidate policy can rank probes by expected reduction in diagnostic uncertainty minus execution and risk costs.

When calibrated probabilities are unavailable, the MVP can use an explicit hypothesis-by-probe outcome table. Prefer probes that distinguish several still-plausible hypotheses, are inexpensive, and preserve the baseline. If all available probes produce the same predicted outcomes, the system should record non-identifiability and request new observations or defer.

An experiment budget includes probe executions, wall-clock time, affected dependencies, and the cost of evaluating regression cases. The overhead of learning and maintaining diagnostic methods must be included in any efficiency comparison.

## 10. Candidate diagnostic method record

```yaml
id: DM-EVENT-BOUNDARY-001
version: 0.1.0
status: candidate
scope:
  domain: market_curve_normalization
  residual: missing_mandatory_event_boundary
  required_evidence: [raw_points, event_availability, execution_trace]
hypotheses:
  - effective_setting_mismatch
  - missing_method_capability
  - method_control_interaction
  - unavailable_event_observation
probe_path:
  - inspect_event_availability
  - inspect_effective_control
  - inspect_method_contract_and_trace
  - conditional_factorial_delta_experiment
qualification:
  hard_constraints: [event_preservation, causal_availability]
  regression_cases: [no_event, multiple_events, noisy_curve]
  outcomes: [supported, contradicted, inconclusive]
budget:
  max_candidate_executions: 8
  production_mutation: false
lineage:
  parent: null
  evidence_status: synthetic_design_only
```

The budget is illustrative. This record is a candidate representation, not a validated diagnostic method or an implementation of SPEC-010.

## 11. Diagnostic dispatch and controlled learning algorithm

```text
DIAGNOSE_AND_LEARN(episode, snapshot, budget):
    verify_replay_contract(episode, snapshot)
    candidates = internal_RDI_localize(episode)
    methods = retrieve_diagnostic_methods(candidates, episode.context)
    hypotheses = propose_competing_hypotheses(methods, episode)
    while budget.remaining() and not stopping_condition(hypotheses):
        probe = choose_permitted_discriminating_probe(hypotheses)
        if probe is NONE: break
        delta = construct_sandbox_delta(probe, snapshot)
        outcome = execute_and_qualify(snapshot, delta, episode)
        record(outcome, delta, effective_dependencies)
        hypotheses = update_supported_alternatives(hypotheses, outcome)
    direction = select_repair_observe_branch_or_abstain(hypotheses)
    if direction proposes repair:
        stage_CDE_candidate(direction)
        require_independent_qualification_before_commit()
    if reusable_diagnostic_gap_is_identified():
        register_deduplicated_learning_problem(evidence, budget)
    return direction, evidence, unresolved_hypotheses
```

Diagnostic method promotion is separate from repair promotion. A repair can pass while the procedure that discovered it remains expensive, unreliable, or too narrowly applicable to reuse.

## 12. CDE and preservation of acquired intelligence

Experiments should use immutable baseline snapshots or equivalent isolation. A Delta must declare its read and write dependencies, expected preconditions, invalidation scope, and inverse or restoration procedure. If a change is not safely reversible, it requires a separate authorization and must not be executed by the ordinary diagnostic loop.

Commit is conditional on version compatibility and qualification of the affected dependency closure. Unaffected qualified objects remain available. A local repair may still require broad requalification if its dependencies are extensive. Rollback restores the earlier operational state while retaining the experiment record as learning evidence.

## 13. Diagnostic method learning proliferation

A diagnostic episode can generate new learning problems in several ways: a residual signature is ambiguous; a probe fails to distinguish alternatives; an intervention exposes a cross-plane dependency; a qualification test is missing; or a successful procedure appears transferable to a new context.

Each proposed child problem should have an explicit parent episode, a distinct unresolved question, an evidence reference, a proposed acceptance test, and a bounded budget. Duplicate or merely renamed problems should be merged. Fixed steps of an existing diagnostic procedure should not automatically be counted as new learning problems.

A qualified diagnostic method can reinforce subsequent method learning by reducing localization cost, improving experiment selection, or increasing the reliability of qualification. This reinforcement must be measured on later episodes not used to construct the method. A higher count of diagnostic methods is not itself evidence of increased intelligence.

## 14. LLM and SI division of responsibility

An LLM may propose alternative explanations, interpret typed traces, suggest probes, or express a diagnostic procedure as a structured Calling Path. SI components maintain versioned evidence, enforce scope and contracts, execute authorized experiments, and qualify results. Numerical methods supply reproducible measurements. LLM-generated explanations are hypotheses until supported by evidence; fluent reasoning is not causal identification.

The architecture allows bidirectional learning: structured diagnostic records can improve subsequent LLM-assisted proposals, while useful LLM proposals can become candidate SI methods. Inference-time reuse is not equivalent to updating model parameters.

## 15. MVP validation plan

| Experiment | Comparison | Primary measurements |
|---|---|---|
| E1 | Full rebuild vs localized diagnostic repair | Total cost, regressions |
| E2 | Single-plane vs cross-plane localization | Candidate recall, localization precision |
| E3 | Isolated probes vs conditional factorial probes | Correct interaction identification, probe count |
| E4 | Greedy repair vs Two-Ways CCC qualification | False acceptance, evidence preservation |
| E5 | Fixed diagnostic library vs growing library | Held-out diagnostic success, total learning cost |
| E6 | LLM proposals alone vs qualified hybrid | Unsupported attribution, accepted useful probes |
| E7 | Unbounded trigger generation vs budgeted deduplication | Distinct qualified problems, cost, unresolved backlog |

Begin with synthetic fault injection where ground truth is known, including multiple faults, no-fault cases, and indistinguishable hypotheses. Separate development, qualification, and held-out episodes. For historical market data, use chronological partitions and causal observation availability. Report uncertainty across seeds and fault classes, including abstentions. Market trading performance is outside the diagnostic validation claim.

## 16. Testable hypotheses and evidence boundaries

- **H08a — Diagnostic discrimination:** controlled probes improve fault discrimination over residual-only attribution on identifiable injected faults.
- **H08b — Cross-plane interactions:** conditional joint interventions identify interaction faults missed by isolated probes under matched budgets.
- **H09b — Reversible diagnosis:** localized CDE experiments reduce total repair cost without increasing protected regression failures in suitable dependency structures.
- **H10b — Diagnostic problem generation:** failed or incomplete probes generate distinct actionable learning problems beyond a fixed decomposition baseline.
- **H11e — Reinforcement:** qualified diagnostic methods improve held-out subsequent learning efficiency after maintenance and qualification costs are included.
- **H12a — Hybrid qualification:** structured evidence and execution contracts reduce unsupported LLM-assisted diagnostic acceptance relative to unqualified proposals.

These are local candidate refinements of the repository's research agenda; identifiers should be reconciled with the central hypothesis registry before release. None is presented as experimentally established. Controlled interventions identify effects within the specified experimental system; they do not automatically establish unique causal explanations in observational financial markets. Fault injection may favor the proposed architecture, so independent fault families and conventional debugging, ablation, and experiment-design baselines are necessary.

## 17. Repository integration and relay

- [Internal RDI](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [Localized evolution](MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [Endogenous proliferation](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [Diagnostic evidence protocol](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [Localized evolution protocol](../specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [Trigger graph protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [Fault localization lab](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [Localized revision lab](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md)
- [Proliferation lab](../examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [General diagnostic mechanism](../extensions/EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md)
- [MVP validation roadmap](../research/MVP-VALIDATION-ROADMAP.md)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)

Links to planned repository assets are intentional. A release check should verify their availability. Related-work comparison with fault localization, model-based diagnosis, design of experiments, active learning, and automated debugging remains a research task rather than a claim of novelty over those disciplines.

## 18. Conclusion

Internal RDI identifies where additional intelligence may be required. Controlled Delta experiments help distinguish competing explanations without unnecessarily replacing acquired intelligence. Diagnostic Method Learning converts qualified diagnostic experience into reusable procedures, and unresolved diagnostic residuals can become new method-learning problems. The proposed architecture therefore links diagnosis, experimentation, localized evolution, and controlled learning proliferation in one testable engineering loop.

> Diagnose with evidence, experiment with controlled deltas, preserve qualified intelligence, and learn the methods that make future diagnosis and learning more effective.
