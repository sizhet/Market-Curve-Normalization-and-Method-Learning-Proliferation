# MCN-MLP-011 — Control Closure and Residual-Driven Settings Learning

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research proposal and specification-oriented design; not experimentally validated.

![Control closure and meta-control architecture](../figures/Fig-011-Control-Closure-and-Meta-Control-Architecture.png)

*Figure 11. Proposed architecture: scoped Control CCCs constrain candidate computation; qualification residuals initiate controlled learning; external meta-control bounds the feedback loop.*

## Abstract

A growing normalization system must learn not only transformations and structural composition methods but also the conditions under which these methods should be selected, configured, and qualified. This paper proposes Control Closure as a family of mechanisms for deriving effective settings, propagating constraints, and reducing unnecessary computation through acquired control intelligence. Residual-Driven Settings Learning complements closure by identifying deficiencies in the current control organization and initiating localized, evidence-qualified changes. The architecture combines hierarchical Control CCCs, Two-Ways CCC qualification, Internal Residual and Directional Intelligence (RDI), and reversible CDE evolution. It distinguishes sound constraint propagation from heuristic search reduction and from empirical learning feedback. A bounded external meta-control authority prevents recursive learning from silently modifying its own acceptance criteria. A synthetic curve example and a finite-domain constraint example illustrate the proposed mechanisms. The central hypothesis is that reusable control knowledge can reduce computational search while preserving admissible alternatives, and that qualified residual-driven learning can improve subsequent method-learning capability. Neither benefit is assumed to hold without comparative experiments.

## 1. Research motivation

Earlier papers established elementary CCC composition, multi-granularity structural sequences, offline construction, online in-situ growth, and differential method dispatch. Each operation introduces decisions about granularity, metric, tolerance, framing, search scope, qualification and resource consumption.

Treating these decisions as independent scalar hyperparameters misses their structural dependencies. A change in X framing can change the units of slope, which can invalidate a merge threshold. A change in segmentation can alter the applicability of a normalization method. A protected event boundary may prohibit a merge even when numerical discrepancy is small.

The research question is therefore not simply how to optimize a parameter vector. It is how to acquire, organize, apply, and evolve knowledge about the relationships among settings, methods, evidence and computational contexts.

Two complementary operations are proposed:

- **Control Closure:** exploit already acquired control knowledge to derive effective constraints and admissible candidates.
- **Residual-Driven Settings Learning:** use unresolved residuals to discover where existing control knowledge is inadequate and propose qualified improvements.

The first operation exploits intelligence; the second develops it. Their interaction may produce reusable learning capability rather than merely a better setting for one curve.

## 2. Control CCC and effective context

Following [MCN-MLP-010](MCN-MLP-010-Structural-Control-Plane-Intelligence.md), represent a control object as

$$K=(S,C,A,E,R,V),$$

where $S$ denotes settings or setting domains, $C$ constraints, $A$ applicability, $E$ evidence, $R$ unresolved residuals, and $V$ version lineage.

A runtime context $q$ includes the task, observation prefix, framing version, perspective, structural region, candidate method, available evidence, and budget. A control object is eligible only when its applicability predicate is satisfied using information available at decision time.

The effective control context combines applicable inherited settings, authorized local overrides, cross-branch constraints, and externally fixed requirements. It must retain the provenance of each effective setting. A scalar value without its units, scope and version is insufficient for reliable reuse.

For the MVP, use a rooted settings hierarchy with explicit cross-links. The hierarchy provides a convenient lookup organization, not a claim that all dependencies are tree-shaped. Conflicting equally authorized settings produce an explicit conflict residual rather than an arbitrary winner.

## 3. Four meanings of control closure

| Closure mechanism | Input | Result | Boundary |
|---|---|---|---|
| Constraint closure | Domains and sound constraints | Derived restrictions or inconsistency | Does not necessarily solve global feasibility |
| Composition closure | Settings and method contracts | A typed effective configuration or explicit failure | Does not imply algebraic closure |
| Inheritance closure | Scoped parent settings and overrides | Resolved context with provenance | Cannot override immutable requirements |
| Learning feedback closure | Execution, qualification and residuals | Candidate control revisions and new learning tasks | An empirical feedback loop, not a mathematical closure operator |

These mechanisms should be implemented and measured separately. In particular, a feedback loop that revisits settings is not evidence of a mathematical closure property or of convergence.

### 3.1 Constraint closure

Let $D=(D_1,\ldots,D_m)$ be finite setting domains and $C_q$ the active hard constraints. Define the feasible set

$$F_q(D)=\{s\in\prod_i D_i: C_q(s)=\mathrm{true}\}.$$

A sound propagator $P$ produces restricted domains $D'=P(D)$ satisfying

$$D'_i\subseteq D_i,\qquad F_q(D')=F_q(D).$$

Repeated application of deterministic, contracting, monotone propagators on finite domains reaches a fixed point under fair scheduling. The fixed point is relative to the chosen propagators. It need not detect every inconsistent combination or establish global satisfiability.

For continuous settings, numerical termination requires separate tolerances or certified bounds; the finite-domain argument does not transfer automatically.

### 3.2 Composition closure

A composed configuration must satisfy the contracts of all participating methods. For example, a derivative threshold expressed in price per minute cannot be directly applied to a derivative expressed in normalized price per normalized time. A typed composition operation must convert it with an appropriate transformation contract or return an incompatibility residual.

The output of composition is a reusable Control CCC or an explicit failure record. This is representational closure over typed outcomes, not an assertion of associativity or commutativity.

### 3.3 Inheritance closure

A child inherits defaults within the parent's declared scope. Hard constraints remain active unless an external authority explicitly changes them. Local settings can override authorized defaults but cannot silently weaken protected requirements. Cross-branch constraints are evaluated after inheritance resolution.

A resolved context is cached only with its dependency versions. A change to a parent, framing contract or method invalidates dependent cached resolutions.

### 3.4 Learning feedback closure

Execution produces evidence and residuals. A diagnostic process identifies candidate deficiencies, proposes experiments, and qualifies revisions. Accepted revisions become available to subsequent control resolution. This closes an engineering feedback loop while leaving its learning effectiveness an open empirical question.

## 4. Sound pruning versus heuristic selection

Three categories of control knowledge must remain distinct:

1. **Hard requirements:** externally authorized invariants, data availability, units, protected events and method preconditions.
2. **Derived restrictions:** logical consequences of hard requirements and verified contracts.
3. **Empirical preferences:** rankings or approximate exclusions learned from observations.

Only the first two may support a claim of preserving all feasible configurations, and only if the derivation is sound. Empirical preferences may reduce expected cost but can suppress useful alternatives under distribution shift. They should rank candidates, support budgeted exploration, or explicitly record approximate pruning and its risk.

For a finite search space, report reduction as $1-|D'|/|D|$, where cardinalities refer to Cartesian products. This is not a runtime speedup: propagation itself has a cost, and surviving candidates may have unequal evaluation costs.

A separate feasible-candidate retention measure compares the retained feasible configurations with an exhaustive oracle on small test cases. If no feasible configuration exists, report inconsistency rather than a retention percentage.

## 5. Worked example: finite-domain control closure

Consider an artificial configuration space with X framing in {physical, normalized}, merge tolerance in {0.1, 0.2, 0.4}, and boundary policy in {preserve, ignore}. There are twelve combinations.

For a particular task, suppose the externally declared contract requires physical time, protected event preservation, and a tolerance no greater than 0.2 in physical slope units. Sound propagation leaves two candidates: (physical, 0.1, preserve) and (physical, 0.2, preserve).

The candidate reduction is 10/12, or approximately 83.3%. Both remaining candidates satisfy the stated constraints. A learned preference for 0.2 can determine evaluation order, but it does not establish that 0.1 is inadmissible.

This example demonstrates the mechanism, not its measured effectiveness on market data. The hard tolerance limit is an illustrative task contract, not a universal normalization rule.

## 6. Worked example: residual-driven merge settings

Consider a synthetic curve with time points 0, 1, 2, 3 and values 0, 1, 2.2, 3.6. Its elementary slopes are 1.0, 1.2 and 1.4.

A neighboring-slope tolerance of 0.25 permits both adjacent comparisons. A transitive merge would produce a group whose maximum slope difference is 0.4, violating a group-diameter constraint of 0.25.

The failure is not necessarily a bad tolerance. It may be a missing global compatibility check in the merge method. Increasing the tolerance to 0.4 merely to make the result pass would conceal the residual.

A diagnostic experiment compares:

- A: adjacent-only qualification at 0.25;
- B: adjacent and group-diameter qualification at 0.25;
- C: a separately authorized alternative representation retaining the three slopes as heterogeneous constituents.

A fails the declared group requirement. B can produce a valid two-element group plus a singleton, depending on the deterministic tie-break rule. C preserves all three elementary slopes without claiming homogeneity. Neither B nor C is automatically preferable: the task contract and held-out evidence determine suitability.

If B is accepted, the acquired knowledge may be a reusable group-compatibility method rather than a new numeric tolerance. This is an example of a settings residual triggering method learning at a different structural level.

## 7. Residual taxonomy and directional guidance

| Residual | Possible deficiency | Candidate learning direction |
|---|---|---|
| No eligible configuration | Missing applicability branch or contradictory constraints | Diagnose conflict; propose scoped branch |
| Excessive merge distortion | Tolerance, metric, framing or merge method | Controlled comparison across plausible causes |
| Lost protected event | Boundary policy or representation contract | Restore event evidence; test protection rule |
| Excessive candidate evaluations | Weak retrieval or missing dependency constraint | Learn ranking or verified propagation rule |
| Unstable online decisions | Context drift or inappropriate inheritance | Test scoped settings and stability criteria |
| Repeated diagnostic failure | Missing diagnostic method or evidence | Learn a probe or diagnostic dispatch rule |

A residual is evidence of a discrepancy relative to a declared expectation, not proof of its cause. Internal RDI should first localize candidate planes and then refine the location to nodes, links, paths or missing intelligence. It should preserve competing explanations until discriminating evidence is obtained.

The directional output should specify a candidate action, its target scope, expected observable effect, required evidence, cost and rollback condition.

## 8. Controlled settings learning

Let $L(s;E)$ be a declared task loss on evidence $E$. A candidate change $\delta$ transforms an effective configuration or control policy $K$ into $K'$. Evaluate the change using a fixed qualification protocol, for example

$$J(K')=L(K';E_{val})+\lambda_c Cost(K')+\lambda_r Regression(K',K).$$

The coefficients and measurement scales must be fixed before the comparison or selected using separate development evidence. Hard constraints remain outside this soft objective and cannot be traded away by a lower score.

Candidate changes include a setting update, a scoped override, a new applicability predicate, a constraint derivation, a method-dispatch change, or a new diagnostic probe. A change to the qualification method itself requires a separate experiment against an independently fixed acceptance contract.

Use chronological development and validation partitions for market sequences. Fit framing, thresholds and policies only on eligible past evidence. The final holdout must not become an iterative settings-learning resource.

## 9. Hierarchical growth and preservation of acquired intelligence

A failure in one structural region should not automatically invalidate a global default. The preferred sequence is:

1. Resolve the current effective settings and their provenance.
2. Localize the residual and affected dependencies.
3. Propose the smallest meaningful reversible change.
4. Evaluate local improvement and regression on unaffected contexts.
5. Commit a scoped revision, create a branch, or reject the candidate.
6. Propagate invalidation and qualified deltas through dependent structures.

A branch is appropriate when evidence supports distinct applicability conditions. Repeated failure alone does not establish a useful branch; a branch needs an observable discriminator and adequate supporting evidence.

CDE records the before and after versions, affected dependencies, qualification results and inverse or compensating operation. Evidence is append-only in the MVP; rollback restores the prior active state without deleting the experiment history.

## 10. Meta-control and bounded recursion

Control learning creates a second-order question: which settings govern the learning of settings? The MVP deliberately does not resolve this by unbounded recursive self-modification.

External meta-control fixes authorization, immutable task requirements, evaluation partitions, maximum experiment count, maximum trigger depth, compute budget, and acceptance and rollback policy. Learned Control CCCs may propose changes to these items but cannot activate them without explicit external authorization.

A learning episode terminates when a qualified solution is accepted, the budget is exhausted, no eligible proposal remains, a repeated state is detected, or the task is deferred. Unresolved residuals remain available for later authorized research.

This design separates autonomous candidate generation from authority to alter the rules of acceptance. It is a conservative MVP boundary rather than a claim about the ultimate limits of growing intelligence.

## 11. Candidate control record

```yaml
control_id: CTRL-MERGE-017
version: 0.1.1
parent_version: 0.1.0
status: candidate
scope:
  operation: homogeneous_merge
  perspective: physical_time_slope
  framing_version: frame-physical-v1
settings:
  adjacent_tolerance: {value: 0.25, unit: value_per_time}
  group_diameter_limit: {value: 0.25, unit: value_per_time}
constraints:
  - preserve_protected_events
  - group_diameter_within_limit
  - causal_observation_only
provenance:
  inherited: [preserve_protected_events, causal_observation_only]
  proposed: [group_diameter_within_limit]
evidence:
  development: [synthetic-slope-chain-001]
  validation: []
residuals:
  - id: R-CHAIN-001
    type: global_compatibility_failure
    status: under_investigation
meta_control:
  authority: external-mvp-policy-v1
  activation_requires: independent_qualification
rollback:
  restore_active_version: 0.1.0
```

This illustrative record is not a finalized interchange schema. The empty validation list intentionally prevents it from being treated as a qualified production policy.

## 12. Candidate execution protocol

```text
CONTROLLED_EXECUTION(task, context, budget):
    snapshot = pin_active_versions(context)
    K = resolve_scoped_control(snapshot, task)
    D = propagate_sound_constraints(K.domains, K.hard_constraints)
    if D is inconsistent:
        return record_conflict_and_propose_diagnosis(K)
    candidates = rank_without_claiming_heuristic_soundness(D, K)
    for candidate in candidates within budget:
        result = execute_with_causal_evidence(candidate, snapshot)
        report = qualify(result, fixed_contract)
        if report.accepted:
            return result, report
        residual = preserve_residual(report, candidate, snapshot)
        proposals = internal_RDI(residual, remaining_budget)
        enqueue_distinct_authorized_learning_tasks(proposals)
    return unresolved_with_evidence()

LEARN_CONTROL(task, budget):
    proposals = generate_reversible_deltas(task)
    for delta in proposals within budget:
        sandbox = apply_to_isolated_snapshot(delta)
        report = compare_with_baseline_and_regression_suite(sandbox)
        if fixed_meta_control_accepts(report):
            commit_version_checked_delta(delta, report)
            invalidate_and_propagate_affected_dependencies()
        else:
            retain_rejection_evidence(delta, report)
    return learning_episode_record()
```

The protocol assumes versioned state and a finite or budgeted candidate generator. It does not imply global optimization. Concurrent commits require version checks and conflict reconciliation; an MVP can initially serialize commits.

## 13. Control-induced method learning proliferation

A settings residual may generate a new learning problem that was not present in the original normalization task. For example, repeated invalid merges can motivate learning a group qualification method. Repeated expensive qualification can motivate learning a sound constraint propagator. Repeated incorrect diagnosis can motivate learning a diagnostic probe.

The resulting trigger graph distinguishes the original task, residual evidence, proposed learning task, qualification outcome, and reusable method artifact. Deduplicate by problem scope, contract and evidence lineage; do not count repeated retries as distinct learning problems.

A useful cohort statistic is

$$k_{ML}=\frac{\text{distinct qualified new learning problems generated}}{\text{processed learning problems}}.$$

Report the cohort window, eligibility rules, denominator and resource consumption. This statistic is not a measure of intelligence or a guarantee of exponential growth. A high value can indicate unnecessary fragmentation. Reinforcement requires independent evidence that acquired methods improve later learning cost, quality or reliability.

The control plane is particularly relevant because an acquired propagation or diagnostic method can influence many subsequent learning tasks, rather than just one normalization output.

## 14. MVP experiments and baselines

| Experiment | Baseline | Proposed comparison | Primary measurements |
|---|---|---|---|
| E11-1 finite closure | Exhaustive enumeration | Sound propagation plus enumeration | Feasible retention, total cost |
| E11-2 settings inheritance | Flat independent settings | Scoped inheritance and overrides | Resolution correctness, reuse |
| E11-3 merge failure | Threshold-only tuning | RDI-guided method revision | Constraint violations, distortion |
| E11-4 search reduction | Random or grid search | Constraint propagation plus ranking | Evaluations, wall time, held-out loss |
| E11-5 online drift | Fixed policy or global retuning | Scoped CDE revision | Regression, adaptation cost |
| E11-6 learning feedback | Fixed decomposition | Residual-triggered learning | Qualified distinct tasks, cost |
| E11-7 reinforcement | Frozen control library | Qualified growing control library | Later task success and learning cost |

Use matched budgets, repeated seeds where applicable, identical causal evidence, and explicit failure accounting. Include the cost of diagnosis, propagation, storage and qualification. Compare against conventional constraint satisfaction, hierarchical configuration, hyperparameter optimization and fault diagnosis; the proposed integration is not evidence of superiority over these established approaches.

Ablate inheritance, sound propagation, empirical ranking, Internal RDI and CDE separately. Small exhaustive cases test soundness; larger cases test practical cost. Market holdouts test normalization fidelity and robustness, not trading profitability.

## 15. Testable hypotheses

- **H06c:** Scoped control reuse reduces total configuration effort relative to independent settings search at matched qualification quality.
- **H07b:** Sound finite-domain propagation reduces candidate space while retaining all feasible configurations under the same fixed constraints.
- **H07c:** Typed inheritance and cross-branch constraint resolution reduce invalid configurations relative to untyped override mechanisms.
- **H09b:** Residual-guided local control revision reduces adaptation cost without unacceptable regression relative to global retuning.
- **H11e:** Control residuals generate distinct, actionable learning problems beyond a fixed decomposition under matched budgets.
- **H12a:** Qualified reusable control methods improve subsequent learning efficiency on held-out tasks relative to a frozen control library.

These are proposed refinements of the program hypotheses, not validated findings. Failure to improve after including propagation and qualification costs would weaken the efficiency claim. Any loss of a feasible candidate under a claimed sound propagator falsifies its soundness for that case.

## 16. Open residuals and research boundaries

Important unresolved questions include continuous-domain propagation, nonmonotone policies, uncertain applicability, conflicting perspectives, transfer of constraints across framing contracts, and the cost of cross-plane dependency maintenance. An LLM may propose constraints or diagnostic experiments, but its proposals require independent verification. Natural-language plausibility is not a soundness certificate.

The relationship between learned control policies and conventional constraint programming, configuration management, Bayesian optimization and adaptive control requires systematic comparison. This paper proposes an integration and research direction, not priority claims about those established techniques.

## 17. Repository connections

- [Structural Control Plane Intelligence](MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [Internal RDI and Cross-Plane Fault Localization](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [Diagnostic Method Learning and Controlled Delta Experiments](MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [Endogenous Method Learning Proliferation](MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [Control CCC and Hierarchical Settings Schema](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [Control Closure and Meta-Control Protocol](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [Control Closure and Search Space Reduction Lab](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md)
- [Multi-Plane Control Intelligence and Settings Ecology](../extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md)
- [MVP Validation Roadmap](../research/MVP-VALIDATION-ROADMAP.md)

Links refer to the planned repository structure; companion assets may not yet exist at the time of drafting.

## 18. Conclusion

Control Closure and Residual-Driven Settings Learning connect the exploitation of acquired control intelligence with its continuing evolution. Sound constraint propagation reduces avoidable search; typed composition and inheritance make control knowledge reusable; Internal RDI and CDE enable localized, reversible improvements. External meta-control bounds the learning process and preserves independent qualification.

The proposed architecture moves beyond tuning isolated parameters toward learning the structural conditions and methods that govern computation itself. Its value must be demonstrated through soundness tests, controlled comparisons, and evidence of subsequent learning reinforcement.

> **Close what is justified, preserve what remains possible, localize what fails, and learn the control intelligence that makes future computation and learning more effective.**
