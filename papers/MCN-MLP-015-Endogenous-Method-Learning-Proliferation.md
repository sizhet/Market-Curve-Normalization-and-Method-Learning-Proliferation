# MCN-MLP-015 — Endogenous Method Learning Proliferation

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research hypothesis and specification-oriented conceptual design

![Endogenous Method Learning Proliferation Mechanisms](../figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

## Abstract

A method-learning process need not terminate with the acquisition of a method for its original problem. During representation, decomposition, execution, qualification, diagnosis, and evolution, it may expose additional problems whose resolution requires learning other methods. Some of these methods may improve not only the original computation but also the system's ability to conduct subsequent method learning. This paper introduces **Endogenous Method Learning Proliferation (EMLP)** as a candidate organizational principle for growing intelligence. Market curve normalization provides the motivating engineering case: learning curve composition exposes alignment problems; alignment exposes control problems; control exposes diagnostic problems; diagnosis exposes methods for localized evolution. We propose a typed trigger graph, evidence-qualified learning-problem records, resource-bounded admission, and separate measures of problem proliferation, method acquisition, and learning-capability reinforcement. A branching-process analogy motivates measurable reproduction statistics without implying exponential intelligence growth. The proposed architecture integrates Internal RDI, Two-Ways CCC, Control CCC, and reversible CDE evolution. The claims remain hypotheses pending controlled experiments.

## 1. Research question

Can a method-learning system discover further method-learning problems through its own computational and learning activities, rather than relying exclusively on an externally enumerated task list?

The question is not whether a program can recursively invoke itself. Recursion is an execution mechanism. Nor is it whether a language model can generate many suggestions. The question concerns the emergence of distinct, evidence-supported learning objectives and their conversion into reusable, qualified capabilities.

A second question follows: can some acquired capabilities improve the process by which later capabilities are acquired? This is the reinforcement question developed further in [MCN-MLP-016](MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md).

## 2. From the market curve problem to an endogenous research chain

The original Problem 1A concerns jointly learning a CCC Curve and its Generation Method from a seed population. Problem 1B concerns differential organization of larger populations and the dispatch of normalization methods.

The engineering analysis reveals a chain of additional learning objects:

| Initial activity | Exposed residual | Candidate learning object |
|---|---|---|
| Joint curve normalization | Distorted event duration | X-framing method |
| Elementary CCC composition | Locally compatible but globally inconsistent segments | Merge qualification method |
| Inter-curve alignment | Unmatched meaningful event | Block alignment method |
| Method dispatch | Multiple plausible methods with conflicting settings | Control selection method |
| Settings learning | No admissible setting resolves the failure | Structural diagnostic method |
| Internal RDI | Repeated expensive diagnostic searches | Diagnostic dispatch method |
| Localized evolution | A repair damages previously qualified behavior | Evolution-boundary selection method |

These are not necessarily stages of a fixed pipeline. Different observations may activate different paths. A successful diagnostic method may be reused in several branches, and one residual may require a joint solution rather than several independent methods.

The research hypothesis is that such dependencies can be represented and exploited systematically by a growing system. The human–AI research discussion that motivated this sequence is a qualitative case of problem discovery, not evidence of autonomous machine proliferation.

## 3. Operational definitions

Let a learning problem P contain a task contract, an observation context, a current capability inventory, and a measurable unresolved requirement. A learning episode is represented as:

```
ML(P, S, B) -> (M, E, R, S_candidate)
```

S is the versioned system state; B is a resource budget; M is a set of candidate methods (possibly empty); E is evidence; R is a set of residuals. The candidate state is not automatically committed.

A trigger operator maps a residual and context to a proposed learning problem:

```
T(r, P, S, E) -> P_candidate | NONE
```

A separate admission operator determines whether the proposal is distinct, actionable, justified, authorized, and affordable. Only admitted problems count as qualified offspring. A method becomes acquired intelligence only after its own qualification and authorized commit.

**Endogenous** means that the specific learning objective is derived from evidence generated or exposed during the parent learning episode. It does not mean the system has no external goals, prior knowledge, human guidance, or resource constraints. An externally scheduled task is not endogenous merely because a system executes it automatically.

## 4. Five trigger mechanisms

### 4.1 Decomposition-induced proliferation

A parent problem may require a subproblem for which no qualified method exists. Ordinary execution of a known subroutine does not count. A predefined decomposition can be useful, but its fixed children should be recorded separately from newly discovered learning problems.

### 4.2 Residual-induced proliferation

An observed discrepancy may reveal a limitation of the current representation or method. Internal RDI localizes the discrepancy and proposes a direction for learning. A residual alone is not sufficient: it may be noise, irreducible uncertainty, or an out-of-scope requirement.

### 4.3 Control-induced proliferation

A method may be adequate under some settings but fail under others. Learning an applicability policy, a constraint propagation method, or a new control representation may be necessary. A parameter adjustment within an established search contract is not automatically a new method.

### 4.4 Qualification-induced proliferation

An apparently successful method may lack an adequate counterexample generator, evidence contract, or regression test. The process of qualification then generates a learning problem about qualification itself. This mechanism can improve the reliability of later learning episodes.

### 4.5 Transfer-induced proliferation

A method qualified in one context may be proposed for another. A failed transfer can expose missing invariants or adaptation methods. Transfer proposals must preserve source provenance and qualify target-domain applicability independently.

These mechanisms are nonexclusive. A single problem may have multiple trigger labels, but should not be counted repeatedly simply because it has multiple explanations.

## 5. Three distinct forms of growth

| Growth dimension | Unit | Required evidence |
|---|---|---|
| Problem proliferation | Distinct admitted learning problem | Residual, novelty, actionability and admission record |
| Method proliferation | Qualified method or materially distinct qualified specialization | Method contract, positive and negative tests, version lineage |
| Learning-capability reinforcement | Measured improvement in later learning | Held-out tasks, comparable budgets, baseline and ablation |

A large problem graph can coexist with zero acquired methods. A large method inventory can coexist with poor dispatch and high maintenance costs. A small inventory of diagnostic or control methods may produce substantial learning improvements.

The three dimensions must therefore be measured independently. No scalar count is proposed as a universal measure of intelligence.

## 6. Method Learning Trigger Graph

Represent the process as a typed, versioned graph G = (V, E). Nodes include learning problems, episodes, residuals, candidate methods, qualified methods, evidence records, and control decisions. Edges include `exposes`, `proposes`, `admits`, `depends_on`, `qualifies`, `rejects`, `reuses`, and `reinforces`.

A causal provenance edge connects an episode to a newly admitted problem through the residual that justified it. This is provenance of problem discovery, not proof that a particular system component caused the underlying computational failure.

The episode-level discovery graph is time-ordered. The reusable capability graph may contain cycles, since diagnostic and qualification methods can support each other across episodes. Versioned references distinguish legitimate iterative learning from circular justification within a single qualification decision.

Multiple parents may expose the same problem. Deduplicate using task contracts, applicability scope, required capability, and evidence, not textual similarity alone. Preserve all contributing provenance links while counting the admitted problem once.

## 7. Branching-process analogy and its limits

A neutron multiplication process provides a conceptual analogy: an initiating event may produce further events, which may themselves produce additional events. Likewise, a method-learning episode may generate further learning problems.

For a completed cohort of N processed parent problems, define:

```
k_ML = (number of distinct newly admitted endogenous child problems) / N
```

For shared children, allocate fractional credit across eligible parents so that total credit equals one. Use a declared observation horizon and record censored episodes separately. Report the cohort size, distribution of offspring counts, and admission criteria alongside the mean.

For example, four completed parents producing 2, 0, 1, and 3 distinct admitted children yield k_ML = 1.5. This describes that cohort only. It does not imply that future cohorts will grow at the same rate.

Classical branching models often assume independent offspring distributions and stable reproduction conditions. Method learning violates these assumptions through shared capabilities, deduplication, changing knowledge, finite budgets, and interacting problems. Thus k_ML > 1 is not a criticality theorem, a prediction of exponential growth, or evidence of ASI. A declining k_ML may indicate successful problem resolution rather than deteriorating intelligence.

The engineering goal is useful, controlled proliferation, not maximization of k_ML.

## 8. Integration with the five intelligence planes

The Object Plane exposes composition and representation residuals. The Knowledge Plane exposes family organization and commonality residuals. The Method Plane exposes dispatch and capability gaps. The Control Plane exposes settings, applicability, and constraint residuals. The Diagnostic Plane exposes localization and evidence-acquisition limitations.

Internal RDI provides two-phase localization: identify candidate regions, then drill down to nodes, links, calling paths, or missing capabilities. Two-Ways CCC supplies complementary commonality and counterexample qualification. Control CCC governs admission, execution, and resource allocation. CDE provides reversible state transitions and dependency-aware propagation across planes.

A new problem can cross plane boundaries. For example, a failure in object composition may expose a missing control method. The graph should preserve the observed failure location separately from the proposed learning target.

## 9. Admission and qualification contracts

A proposed problem must pass the following gates before it is admitted:

1. Evidence: a traceable residual or unmet requirement exists.
2. Novelty: no already qualified method adequately resolves it within scope.
3. Actionability: a measurable objective and feasible evaluation can be specified.
4. Relevance: resolution has a plausible connection to an authorized goal.
5. Resource feasibility: the experiment fits remaining budgets.
6. Governance: the proposal does not alter protected constraints or bypass qualification.

Admission is not method qualification. An admitted problem can fail to yield a method. An unresolved proposal may be deferred, merged with another problem, or rejected with a reason. Rejected proposals remain auditable without entering the active learning queue.

For a candidate method, qualification includes applicability boundaries, evidence of improvement, counterexamples, protected capability checks, and reproducibility. A method must not qualify solely by a test it generated and judged itself.

## 10. Candidate record

```yaml
problem_id: LP-017
parent_episode_ids: [LE-004]
origin: endogenous
trigger_types: [residual, control]
residual_ref: R-009
observed_plane: object
learning_target_plane: control
objective: select merge tolerance without global chaining
scope: synthetic piecewise-linear curves
existing_capability_check: no_qualified_policy_found
admission_status: admitted
method_status: not_yet_learned
qualification_contract:
  max_global_slope_span: 0.25
  preserve_event_boundaries: true
  held_out_cases_required: true
budget:
  max_trials: 12
  max_child_depth: 2
provenance:
  state_version: S-004
  evidence_refs: [E-021, E-022]
```

This is an illustrative schema, not a finalized implementation contract. The identifiers, limits, and tolerance are synthetic. See [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md).

## 11. Resource-bounded execution protocol

```text
initialize versioned state and authorized learning queue
while queue is nonempty and budget remains:
    select a problem using qualified control policy
    replay or retrieve relevant existing methods
    execute a bounded learning episode
    record candidates, evidence and residuals
    qualify candidates independently
    commit authorized changes through CDE
    for each residual:
        localize with Internal RDI
        propose a learning problem if justified
        deduplicate against active and resolved problems
        admit, defer or reject under control contracts
    update dependency and provenance graphs
    record resource usage and unresolved obligations
return qualified state, deferred problems and evidence
```

The MVP uses fixed external meta-control. Learning policies may propose changes to scheduling or admission but cannot grant themselves additional authority. Stop conditions include budget exhaustion, repeated non-improving experiments, duplicate proposals, excessive depth, and unresolved evidence dependencies. The system must be able to return an incomplete but auditable result.

## 12. Worked synthetic example

Consider three adjacent elementary segments with slopes 1.0, 1.2, and 1.4. A local merge rule admits adjacent differences no greater than 0.25. Both adjacent comparisons pass, but the global slope span is 0.4, violating a global tolerance of 0.25.

The original composition-learning episode exposes two candidate problems: learn a globally compatible merge method (P1), and learn when a local tolerance should be supplemented by a global constraint (P2). P1 proposes tracking minimum and maximum constituent slopes. P2 proposes a control policy selecting a span check for homogeneous slope composition. Both remain candidates until tested on positive cases, counterexamples, and held-out curves.

Suppose a later diagnostic episode exposes a third problem P3: distinguish tolerance chaining from a genuine event boundary. A diagnostic method could first compare local and global compatibility and then inspect typed event evidence. This method may be reusable beyond the original curve family.

A fourth proposal, changing the global tolerance to 0.4 solely to accept the failing example, is rejected because it violates the protected contract. Another proposal to implement the same min/max rule under a different name is deduplicated.

If the parent episode admitted P1 and P2, its offspring count is two. If P2 subsequently admitted P3, its offspring count is one. Across these two processed parents, k_ML is 1.5. No method acquisition or reinforcement is established by this count. The example is a constructed trace, not an executed experiment.

## 13. Reinforcement of subsequent method learning

A qualified diagnostic method may reduce the cost of locating future residuals. A qualified control method may prune infeasible trials. A qualified transfer method may reduce the amount of new evidence needed to propose an adaptation, while preserving target qualification requirements.

These effects differ from improvements to the original normalization score. Evaluate reinforcement on later learning tasks under equal budgets, with the acquired capability enabled versus disabled. Record qualified success rate, cost per successful learning task, time to qualification, and regression rate. If the capability merely shifts costs to earlier episodes or increases false acceptance, report the full lifecycle cost and failure rate.

A capability should be described as reinforcing learning only when the evidence supports that claim within a declared scope. See MCN-MLP-016 for the extended evaluation framework.

## 14. LLM and SI collaboration

LLMs may propose candidate decompositions, analogies, diagnostic hypotheses, and methods based on implicit learned regularities. SI structures can make the resulting problems, evidence, qualifications, and version histories explicit and reusable. Numerical computation tests claims that require quantitative verification.

An LLM proposal is neither an admitted problem nor a qualified method by itself. Inference-time generation does not establish parameter updates or persistent model learning. A persistent external method inventory can nevertheless support later calls. Whether LLMs exhibit implicit method-learning proliferation is a research question addressed in [MCN-MLP-017](MCN-MLP-017-LLM-as-a-Potential-Pioneer-of-Implicit-Method-Learning-Proliferation.md).

## 15. MVP validation design

Use synthetic curves with planted failure mechanisms and chronological market-data holdouts only after the synthetic contracts are verified. Freeze evaluation sets before adaptive learning. Prevent future observations from entering online framing or dispatch.

| Experiment | Comparison | Primary measures |
|---|---|---|
| E1 Discovery | Fixed decomposition vs residual-triggered admission | Distinct actionable problems, false triggers |
| E2 Deduplication | Text-only vs contract-aware matching | Duplicate rate, missed distinct problems |
| E3 Diagnosis | Global search vs Internal RDI | Localization accuracy, probe cost |
| E4 Control | Unbounded proposal queue vs bounded admission | Qualified yield, resource use, unresolved backlog |
| E5 Accumulation | Relearning vs qualified method reuse | Later task success, lifecycle cost |
| E6 Reinforcement | Acquired diagnostic/control methods enabled vs disabled | Cost and success on held-out learning tasks |
| E7 Preservation | Unrestricted updates vs CDE with protected contracts | Regression rate, rollback cost |

Use repeated seeds, comparable computational budgets, and independent evaluation. Report negative results and deferred problems. Market normalization quality is not evidence of profitable trading.

## 16. Testable hypotheses

The following refine the program-level H10 and H11 themes; numbering should be reconciled with the repository-wide hypothesis registry before release.

- **H10b:** Evidence-triggered admission discovers distinct actionable problems beyond a fixed decomposition baseline under equal budgets.
- **H10c:** Contract-aware deduplication reduces redundant learning episodes without materially reducing discovery of distinct problems.
- **H10d:** Cross-plane localization improves the relevance of proposed learning targets compared with undirected residual expansion.
- **H11e:** Reuse of qualified diagnostic methods improves held-out learning success or cost at matched qualification standards.
- **H11f:** Bounded admission improves qualified-method yield per unit resource compared with indiscriminate proposal expansion.

Failure to improve held-out learning, excessive false admission, or loss of protected capabilities constitutes counterevidence. Thresholds and sample sizes must be specified before experiments, not selected retrospectively to support the claims.

## 17. Open residuals and research relay

Open questions include how to define semantic novelty across different representations, allocate credit among multiple parents, identify missing intelligence without overinterpreting noise, and distinguish genuine learning reinforcement from cached answers or benchmark familiarity. The optimal balance between exploration and exploitation is unknown. Long-lived graphs may incur substantial maintenance and invalidation costs. Recursive qualification may encounter circular evidence or an infinite regress of proposed meta-methods.

The branching analogy should be compared with established work on branching processes, automated planning, meta-learning, continual learning, program synthesis, and active learning. This paper does not claim novelty over those literatures without a systematic review.

Related repository directions:

- [MCN-MLP-014 — Localized Evolution](MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [MCN-MLP-016 — Controlled Proliferation](MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md)
- [EXT-006 — Branching Process Analogy](../extensions/EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md)
- [EX-012 — Proliferation Lab](../examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [Proliferation Metrics](../research/PROLIFERATION-METRICS.md)
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)

## 18. Conclusion

The central proposition is that method learning can become a source of further method-learning problems, and that some qualified outcomes can strengthen the mechanisms of subsequent learning. The market curve case provides a concrete route from application computation to control, diagnosis, qualification, and evolution methods. It does not yet establish autonomous proliferation or general intelligence growth.

The proposed engineering path is to record endogenous triggers, admit only justified problems, qualify methods independently, preserve acquired intelligence, and evaluate reinforcement on later tasks. Growth should be measured by useful and reliable capabilities, not by the number of branches generated.

> **Let method learning discover further method learning; let evidence qualify the resulting intelligence; and let qualified intelligence reinforce the ability to learn again.**
