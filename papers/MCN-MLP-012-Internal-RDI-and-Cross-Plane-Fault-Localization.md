# MCN-MLP-012 — Internal RDI and Cross-Plane Fault Localization

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
Research paper · v0.1.0 · 2026-12-08  
Status: Proposed architecture and testable research hypotheses

![Internal RDI and cross-plane fault localization](../figures/Fig-012-Internal-RDI-and-Cross-Plane-Fault-Localization.png)

## Abstract

A market curve normalization system may fail despite possessing substantial structural knowledge, reusable methods, and qualified control settings. Rebuilding its entire intelligence organization in response to every failure would discard opportunities for reuse and obscure the origin of the failure. This paper proposes Internal Residual and Directional Intelligence (Internal RDI): an evidence-driven diagnostic mechanism that applies residual localization and directional guidance to the intelligence system itself. The mechanism traverses five logical planes: Object, Knowledge, Method, Control, and Diagnostic. It distinguishes observed residuals, candidate fault locations, missing intelligence, and experimentally supported explanations. Two-phase localization identifies candidate regions before fine-grained evidence inspection; Two-Ways CCC qualification tests proposed commonalities and counterexamples; controlled CDE deltas support reversible investigation and evolution. The resulting diagnostic records may trigger new method-learning problems, including learning better diagnostic methods. This is a specification-first proposal, not evidence of autonomous self-improvement or proven causal diagnosis.

## 1. From external RDI to Internal RDI

External RDI asks what an observer has missed and what observation or action should follow. Internal RDI applies these questions to the computational organization producing an answer:

- What did the system fail to represent, retrieve, select, execute, or qualify?
- Where in its existing intelligence organization is the unresolved distinction located?
- What evidence or controlled intervention would distinguish competing explanations?
- Which acquired intelligence can be retained while the affected region is revised?

The shift is from diagnosing the market to diagnosing the system's treatment of market evidence. A market event may be unexpected without indicating a software fault. Conversely, a numerically plausible normalized curve may conceal an invalid transformation, a missing event, or leakage. Internal RDI therefore requires an explicit qualification contract rather than treating every deviation as a defect.

## 2. Diagnostic problem formulation

Let a normalization invocation be represented by

$$
(O, M, C, K, v) \longrightarrow (Y, E),
$$

where O is the observation, M the selected method, C the effective control settings, K the retrieved structural knowledge, v the versioned execution context, Y the output, and E the execution evidence.

A qualification contract Q produces a residual vector:

$$
R=Q(O,Y,E;v).
$$

Residual components may include alignment error, information loss, event preservation failure, constraint violation, instability, and resource overrun. They should not be combined into a scalar unless the aggregation and units are justified. Hard violations remain separate from soft preferences.

The diagnostic problem is to identify a bounded set of candidate locations L and propose discriminating next actions Delta. A diagnostic record is

$$
F=(O,M,C,R,L,\Delta,E).
$$

K and v are referenced through E and the invocation identifier. F is an evidence-bearing record, not a declaration of root cause. The same residual may arise from several locations, and a single location may contribute to multiple residuals.

## 3. Five logical intelligence planes

| Plane | Primary organization | Typical diagnostic question |
|---|---|---|
| Object | Intra-Curve CCC Composition Tree | Was an elementary observation or event boundary lost? |
| Knowledge | CCC Curve Differential Tree | Was an inappropriate curve family retrieved? |
| Method | Normalization Method Dispatch Tree | Was the selected method outside its applicability domain? |
| Control | Hierarchical Control CCC | Did an inherited setting or incompatible constraint cause failure? |
| Diagnostic | Internal RDI records and diagnostic methods | Did the diagnostic procedure overlook a competing explanation? |

These are logical responsibilities, not a requirement for five separate services. A shared store may implement them provided that identities, versions, and dependencies remain explicit. CDE is a cross-plane reversible evolution mechanism, not a sixth diagnostic plane.

A fault may lie in a cross-plane association rather than within a plane: for example, a valid curve family and a valid method may be connected by an invalid applicability link. The diagnostic traversal must therefore include typed cross-links as well as parent-child tree relations.

## 4. Residual taxonomy and evidence boundaries

| Residual class | Observable evidence | Candidate direction |
|---|---|---|
| Representation | Missing event, inconsistent units, invalid segment | Inspect framing and elementary CCC evidence |
| Composition | Excessive within-block variation or lost boundary | Inspect merge and composition contracts |
| Retrieval | Qualified family omitted from candidate set | Inspect index, metric, and search scope |
| Dispatch | Retrieved method fails applicability contract | Inspect association and dispatch rule |
| Control | Incompatible effective settings | Inspect inheritance and constraint closure |
| Execution | Contract mismatch, numerical failure | Replay versioned invocation |
| Qualification | False acceptance or rejection against reference evidence | Inspect qualification method and labels |
| Diagnostic | Repeated inconclusive or misleading diagnosis | Inspect diagnostic method and evidence coverage |
| Novelty or uncertainty | No supported family or insufficient observations | Abstain, collect evidence, or propose a new branch |

A residual is an observed discrepancy relative to a contract. A fault is a supported explanation of a discrepancy. Novelty, ambiguity, and insufficient evidence must remain valid outcomes. In particular, a large market price movement is not automatically a normalization fault.

## 5. Two-phase cross-plane localization

### 5.1 Phase I: candidate region localization

Use the residual signature, execution trace, dependency graph, effective settings, and known failure signatures to retrieve candidate regions. A coarse search may operate on plane, subtree, method family, or invocation stage. Candidate rankings may combine trace proximity, historical diagnostic utility, and residual compatibility, but scores are not causal probabilities unless calibrated as such.

Include an explicit unknown candidate. A bounded search that misses the true location must not be represented as proof that no other location exists.

### 5.2 Phase II: fine-grained localization

Inspect the selected regions at the required granularity. Retrieve constituent evidence, effective configuration provenance, rejected alternatives, and relevant counterexamples. Follow dependency links in both directions where necessary. A candidate may be refined to a node, link, calling path, or missing structural capability.

Stop when the next action is sufficiently discriminating, the diagnosis is qualified for its intended use, or the resource budget is exhausted. Expand the search if local evidence is inconsistent. Preserve unresolved alternatives.

## 6. Node, link, path, and missing intelligence

**Node localization** concerns the content or behavior of an identified object: a segment descriptor, family prototype, method implementation, or control record.

**Link localization** concerns an invalid relation, such as a method-family applicability association or an inherited setting applied outside its scope.

**Calling-path localization** concerns the ordered composition of otherwise valid operations. A volatility normalization applied before a required unit conversion can fail even when both operations are individually correct.

**Missing-intelligence localization** concerns a capability for which no adequate object or relation currently exists. It should be expressed as a bounded capability gap with evidence and acceptance criteria, not as an invented node identifier. Failure to retrieve a method is not proof that the method is absent; index coverage and search limitations must first be considered.

These four targets are complementary. A diagnosis may identify a path containing several candidate links and an unresolved capability gap.

## 7. Directional guidance and Two-Ways CCC

A directional proposal should specify the next observation, replay, controlled change, or learning problem expected to reduce uncertainty. It need not immediately propose a production fix.

Two-Ways CCC is used here as a proposed qualification discipline: the forward direction asks whether a candidate explanation accounts for the relevant commonality of observed failures; the reverse direction seeks cases where the candidate condition holds without failure, or where failure persists without the condition. Such counterexamples can narrow applicability or reject a proposed explanation. Neither direction alone establishes causality.

For example, a permissive merge threshold may occur in several failed invocations. If it also occurs in successful invocations with no protected event boundary, the useful explanation may be the interaction between threshold and event-preservation policy rather than the threshold alone.

A next action can be ranked by expected diagnostic discrimination, execution cost, risk, and reversibility. If these quantities cannot be estimated reliably, the MVP should use a transparent priority rule and record its limitations.

## 8. Worked synthetic example: a missing reversal

Consider a curve with times 0 through 5 and values [100, 102, 104, 103, 102, 104]. Its elementary increments are [2, 2, -1, -1, 2]. A contract requires preservation of the sign-changing boundaries at times 2 and 4. Assume the original evidence explicitly supports these boundaries.

A candidate method merges adjacent segments if their slope difference is at most 3, using the length-weighted mean slope. Under a greedy merge policy with no event protection, the first positive segment (slope 2, length 2) and the negative segment (slope -1, length 2) can merge into slope 0.5. The resulting reconstructed block from time 0 to 4 has values [100, 100.5, 101, 101.5, 102]. It preserves endpoints but removes the reversal at time 2. The boundary at time 4 is also no longer a negative-to-positive reversal in the reconstructed curve.

The maximum absolute reconstruction error on the first block is 3 at time 2. Both required reversal boundaries are absent in the reconstructed slope signs. Endpoint preservation alone is therefore insufficient.

Candidate locations include:

| Candidate | Evidence to inspect | Discriminating action |
|---|---|---|
| Object node | Original increments and boundary tags | Verify that tags existed before composition |
| Method node | Merge implementation and sign handling | Replay with a fixed input and settings |
| Control link | Effective threshold and event policy provenance | Compare inherited and local settings |
| Calling path | Ordering of boundary extraction and merge | Replay with boundary extraction before merge |
| Qualification node | Endpoint-only acceptance | Test explicit reversal preservation |

Suppose trace inspection confirms that boundary tags existed, but the effective policy did not protect them. Two sandbox interventions are then proposed:

1. Reduce the slope-difference threshold from 3 to 1 while holding all other settings fixed.
2. Keep the threshold at 3 but forbid merging across protected boundaries.

Both interventions prevent the problematic merge on this example. Neither alone establishes the generally preferable policy. A second synthetic case with same-sign slopes [1, 3] and no protected boundary distinguishes their behavior: intervention 1 prevents the merge, while intervention 2 permits it under the stated threshold. Additional fidelity and global compatibility contracts must still be checked.

The diagnostic result is therefore a qualified local observation and a candidate policy distinction, not a validated universal rule. It motivates a learning problem: determine when event-aware protection improves preservation without unnecessary fragmentation. The example is hand-constructed and has not been executed against a market dataset.

## 9. Diagnostic evidence record

The following illustrative YAML is a candidate interface, not a finalized specification.

```yaml
diagnostic_id: diag-012-001
invocation_ref: normalization-run-001
snapshot_ref: snapshot-v1
status: candidate
residuals:
  - type: protected_boundary_loss
    expected: [2, 4]
    observed: []
  - type: max_absolute_reconstruction_error
    value: 3.0
    unit: input_price_unit
candidate_locations:
  - plane: control
    target_kind: link
    target_ref: effective-event-policy-association
    evidence_refs: [settings-trace-001]
  - plane: method
    target_kind: path
    target_ref: boundary-extraction-to-merge
    evidence_refs: [execution-trace-001]
  - target_kind: unknown
proposed_directions:
  - action: sandbox_replay
    delta: {merge_threshold: 1}
  - action: sandbox_replay
    delta: {protect_event_boundaries: true}
qualification:
  causal_status: unestablished
  production_change_authorized: false
  required_checks: [event_preservation, fidelity, regression]
lineage:
  parent_diagnostic: null
  evidence_type: synthetic_illustration
```

Real records should include immutable evidence references, time-of-availability metadata, method and contract versions, effective settings, uncertainty, resource usage, and the reasons for excluding or retaining alternatives.

## 10. Candidate localization algorithm

```text
INTERNAL_RDI(invocation, contract, budget):
    residual = qualify(invocation, contract)
    if residual is acceptable:
        return NO_DIAGNOSTIC_REQUIRED
    snapshot = freeze_versions_and_evidence(invocation)
    regions = retrieve_candidate_regions(residual, snapshot)
    retain UNKNOWN as an alternative
    while budget permits:
        region = select_region(regions)
        evidence = inspect_nodes_links_paths(region, snapshot)
        hypotheses = refine_candidate_explanations(evidence)
        directions = propose_discriminating_actions(hypotheses)
        if evidence supports a bounded next action:
            return diagnostic_record(hypotheses, directions)
        if local evidence is insufficient:
            expand_or_reprioritize(regions)
        if no informative action remains:
            break
    return UNRESOLVED with evidence and remaining alternatives
```

The algorithm does not commit production changes. Its output may be consumed by a separately authorized controlled experiment protocol. Search cost depends on graph size, candidate retrieval quality, evidence access, and replay cost; no universal sublinear complexity is claimed.

## 11. Internal RDI and reversible CDE evolution

A diagnostic direction may lead to a CDE delta targeting a local method, setting, relation, or structural region. The delta must declare its preconditions, affected dependencies, evidence, validation requirements, and rollback information. A sandbox result is distinct from an authorized production commit.

The affected region is determined by dependency closure, not merely by the location of the edited node. A small setting change may invalidate many derived structures. Preserve unaffected qualified artifacts only when their dependency contracts remain valid. If the affected region cannot be bounded reliably, escalate to broader requalification or reconstruction.

The next paper develops controlled delta experiments; MCN-MLP-014 develops preservation of acquired intelligence. Internal RDI supplies the diagnostic direction for both.

## 12. Diagnostic method learning and proliferation

Repeated diagnostic cases can support learning reusable failure signatures, evidence retrieval methods, candidate-ranking policies, discriminating probes, and diagnostic stopping rules. Such learning is distinct from correcting an individual invocation.

An endogenous learning trigger may arise when existing diagnostic methods repeatedly confuse control failures with method failures, or when a new residual class cannot be represented. A proposed trigger must identify a distinct actionable problem, evidence, expected utility, acceptance criteria, and resource budget. Duplicate or trivial decompositions should not count as new qualified learning problems.

A diagnostic method that reduces the cost or improves the accuracy of later diagnoses may reinforce subsequent method learning. This is a testable capability-reinforcement hypothesis, not a claim that diagnostic recursion necessarily produces intelligence growth.

## 13. LLM and SI division of labor

An LLM may propose candidate explanations, translate traces into structural descriptions, suggest counterexamples, or generate candidate replay plans. SI structures provide explicit identities, dependencies, applicability, versioning, and evidence retrieval. Numerical execution and contract checks provide independent qualification.

LLM-generated explanations must remain candidates until checked. Textual plausibility is not a substitute for trace evidence. Sensitive or untrusted trace content should be treated as data, not executable instructions. The MVP should compare LLM-assisted diagnosis with deterministic trace-based diagnosis under matched budgets.

## 14. MVP validation design

| Experiment | Baseline | Primary measurement |
|---|---|---|
| Single injected fault | Full trace scan | Top-k localization recall and inspection cost |
| Cross-plane link fault | Node-only diagnosis | Link localization recall |
| Calling-path fault | Independent component tests | Correct path identification |
| Multiple interacting faults | Single-fault assumption | Coverage and false attribution |
| Novelty or missing evidence | Forced classification | Appropriate abstention and false diagnosis |
| Controlled local revision | Full rebuild | End-to-end cost and regression rate |
| Diagnostic method reuse | Fixed diagnostic rules | Later-case accuracy and cost under equal budgets |

Use synthetic fault injection with known ground truth before historical replay. Separate injected faults from naturally occurring residuals whose causes may remain unknown. Use chronological holdouts for market-derived evidence, and prevent future observations from entering online diagnosis. Report localization recall, precision, calibration where applicable, evidence coverage, time, replay count, unresolved rate, and downstream regression. Include failed experiments and the cost of maintaining indexes and traces.

## 15. Testable hypotheses

- **H08a:** Two-phase cross-plane localization reduces inspected evidence relative to exhaustive diagnosis at a matched localization recall.
- **H08b:** Explicit link and calling-path targets improve localization of relational and sequencing faults relative to node-only diagnosis.
- **H08c:** Explicit unknown and missing-evidence outcomes reduce unsupported fault attribution without unacceptable loss of actionable diagnoses.
- **H09b:** RDI-guided local CDE proposals reduce end-to-end revision cost while maintaining specified regression bounds relative to full reconstruction.
- **H11e:** Qualified diagnostic residuals generate distinct actionable method-learning problems beyond a fixed task decomposition.
- **H12a:** LLM-assisted candidate generation combined with structural qualification improves useful diagnostic coverage under matched resource budgets relative to either unqualified LLM proposals or a specified deterministic baseline.

These are refinements of the repository-level research hypotheses, not established results. Predefine thresholds and evaluation protocols before testing.

## 16. Limitations and open residuals

Internal RDI depends on observability. Missing traces, hidden dependencies, noisy labels, and changing market regimes can prevent reliable localization. Faults can interact nonlinearly; local interventions can have nonlocal effects. Counterexamples can falsify a broad explanation without identifying the correct alternative. Diagnostic methods themselves may be defective, creating a recursion that must be bounded by external meta-control, resource limits, and escalation.

Relevant established comparison families include program slicing, dependency-based debugging, spectrum-based fault localization, model-based diagnosis, causal intervention, configuration debugging, and active testing. The proposed contribution is their integration with growing CCC organizations, method dispatch, control intelligence, and reversible evolution; novelty relative to the literature remains to be assessed. No trading profitability or autonomous general intelligence claim follows from this architecture.

## 17. Repository connections and relay

- [MCN-MLP-010 — Structural Control Plane Intelligence](MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [MCN-MLP-011 — Control Closure](MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [MCN-MLP-013 — Diagnostic Method Learning](MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [MCN-MLP-014 — Localized Evolution](MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [SPEC-010 — Internal RDI and Diagnostic Evidence Protocol](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [EX-010 — Internal RDI Fault Localization Lab](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [EXT-004 — RDI as a General Diagnostic Mechanism](../extensions/EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md)
- [EXT-005 — Missing Intelligence and Structural Completion](../extensions/EXT-005-Missing-Intelligence-and-Structural-Completion.md)
- [Residual and Directional Intelligence research repository](https://github.com/sizhet/Residual-and-Directional-Intelligence)

Relative links refer to the planned repository structure. The figure and companion documents may be produced in subsequent relay steps.

## 18. Conclusion

Internal RDI turns a failed computation into a structured opportunity to inspect the intelligence that produced it. Its purpose is not to declare a root cause prematurely, but to localize uncertainty, preserve acquired intelligence, and identify qualified next actions. The distinction between node, link, calling path, and missing intelligence opens several complementary directions for diagnostic method learning. When bounded, evidence-qualified, and reusable, these methods may reinforce the system's subsequent learning capability.

> **Localize the residual, distinguish the missing intelligence, preserve what remains qualified, and let evidence guide the next method-learning step.**
