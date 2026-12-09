# Future Directions

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
*From Bottom-Up Structural Composition and Growing Control Intelligence to Endogenous Method Learning Proliferation*

Version: v0.1.0 | Date: 2026-12-08 | Status: Prospective research agenda

![MCN-MLP integrated architecture](figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

*Conceptual illustration; written specifications and evidence records govern the interpretation of all claims.*

## 1. Purpose and research horizon

MCN-MLP begins with a bounded computational problem: learning common CCC curve representations together with the methods that generate them, and organizing those methods for a growing population of observations. Its broader research question is whether acquired method intelligence can improve the process of acquiring further method intelligence.

This document identifies prospective research directions beyond the initial release. It complements rather than replaces the [open residual ledger](research/OPEN-RESIDUALS-AND-RELAY.md), [validation roadmap](research/MVP-VALIDATION-ROADMAP.md), and [testable hypotheses](research/TESTABLE-HYPOTHESES.md). The FD identifiers introduced here are agenda identifiers, not new validated claims or replacements for H01–H12.

Three horizons organize the agenda:

- **Near horizon:** reliable structural computation, causal framing, incremental updates, and reproducible method dispatch.
- **Intermediate horizon:** growing control, diagnosis, qualified method acquisition, and controlled endogenous trigger discovery.
- **Long horizon:** independent learning reinforcement, cross-domain transfer, language-mediated intelligence, and collective research infrastructure.

These are dependency-oriented horizons, not calendar commitments. Negative results can redirect or terminate a research direction.

## 2. FD-01 — Learnable framing and information preservation

X and Y framing should become independently selectable method objects with explicit coupling where necessary. A useful normalization is not simply one that makes curves appear similar: it must preserve the information required by the declared downstream task. Duration, amplitude, direction, event order and knowledge-time availability may each be essential in different perspectives.

Future work should learn when to use absolute displacement, relative displacement, fixed-horizon framing, duration normalization, or constrained temporal alignment. The system should retain fitted transformation state, source observations and reconstruction contracts. A retrospective endpoint-normalized curve must not silently become an online causal feature.

**Next experiment:** generate paired curves with independently varied duration, amplitude, internal timing and transition shape. Compare fixed normalization, DTW and learned dispatch under chronological holdout. Report structural error, reconstruction error, abstention, and leakage checks separately. A method that collapses meaningful amplitude differences is not qualified merely because alignment error falls.

**Dependencies:** H01–H02, OR-01–03; [transformation contracts](specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md).

## 3. FD-02 — Compositional intelligence and adaptive granularity

![Elementary CCC composition](figures/Fig-005-Elementary-CCC-and-Bottom-Up-Composition.png)

The finite-element analogy motivates construction from elementary units, but does not establish equivalence with finite-element numerical analysis. Future work should investigate the selection of elementary granularity, merge schedules, heterogeneous composition rules and error allocation across hierarchical frontiers.

Local pairwise compatibility is insufficient for global qualification. The slope sequence 1.0, 1.2, 1.4 has adjacent differences of 0.2 but a whole-support spread of 0.4. Under a spread limit of 0.25, adjacent pairs can pass while the complete union fails. Such counterexamples should remain regression fixtures rather than be discarded after a new algorithm is introduced.

**Next experiment:** compare left-greedy, right-greedy, minimum-spread greedy, dynamic programming and established segmentation algorithms on identical supports. Measure block count, fidelity, transition retention, runtime and memory. A minimum-block solution is not necessarily the best representation for inter-curve learning.

Research should also explore certified coarse-to-fine comparisons. Under a common metric and valid approximation bounds, coarse residuals can bound fine residuals; uncertain cases should trigger refinement rather than premature membership decisions.

**Dependencies:** H02–H03, OR-04–05; [compositional intelligence extension](extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md).

## 4. FD-03 — Online in-situ growth and dependency-aware evolution

Offline bottom-up construction and online top-down localization provide complementary computational strategies. The next step is to determine when a local update can preserve existing qualified objects and when its dependency impact requires broader recomputation.

A new terminal observation can change every previously normalized X coordinate if the endpoint determines duration. A late observation can alter a fitted anchor, a family representative or a dispatch boundary. Raw locality therefore does not imply derived locality.

**Next experiment:** replay append, late insertion, revision, retraction and policy-change events against an immutable observation ledger. Compare incremental execution with full reconstruction under the same pinned contracts. Measure affected objects, runtime, storage, equivalence and protected regression. When dependencies are unknown, expand the affected set or defer publication.

Future implementations should investigate persistent interval indexes, immutable generations, transactional publication and bounded dependency propagation. No sublinear update complexity is assumed.

**Dependencies:** H04, H09, OR-06, OR-11; [online delta protocol](specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md).

## 5. FD-04 — General trajectory intelligence and channel computation

Market curves are a restricted instance of ordered trajectories. A trajectory may contain multichannel measurements, events, state transitions and relational CCC objects. Normalization should preserve the structural dimensions relevant to the task rather than reduce every trajectory to a scalar curve.

A promising relay with Trajectory Channel Intelligence (TCI) is to connect normalized trajectory families with channel cross-sections, membership, switching and residual-driven channel evolution. MCN-MLP supplies framing and composition methods; TCI supplies candidate channel representations and channel-relative residuals. Neither supplies automatic qualification for the other.

**Next experiment:** use synthetic multichannel trajectories with known timing changes, amplitude changes and branch transitions. Compare progress framing and channel-relative framing on held-out trajectories. Test whether channel localization retains branch distinctions and whether normalization distorts cross-sectional geometry.

Begin with ordered trajectories and declared coordinate systems. Partial orders, interacting agents and non-Euclidean representations are later extensions. Real market evaluation should account for regime shifts, data revisions and chronological availability; normalization quality alone does not establish predictive or trading value.

**Dependencies:** OR-19–20; [general trajectory extension](extensions/EXT-001-From-Market-Curves-to-General-Trajectory-Normalization.md).

## 6. FD-05 — Growing control intelligence and settings ecology

Control CCC should organize settings, constraints, applicability, evidence, residuals and versions. Future work should move beyond fitting numerical thresholds toward learning reusable procedures for selecting and qualifying settings in a declared context.

Research questions include scope discovery, inherited constraints, cross-branch conflicts, perspective selection, control-policy consolidation and sound constraint propagation. Feasibility, empirical qualification and reusable control intelligence must remain distinct. A threshold that admits more observations does not necessarily improve structural representation.

**Next experiment:** compare global settings, scoped settings, constraint-first search and learned control selection on held-out scopes. Verify exact feasible-set preservation for finite closure problems. Evaluate objective calls and total cost, including propagation overhead. Test contradictory inherited constraints and unknown applicability.

External meta-control remains fixed and independently governed in the MVP. Learning a control policy must not authorize that policy to enlarge its own permissions or remove hard constraints.

**Dependencies:** H06–H07, OR-08–09, OR-18; [control ecology](extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md).

## 7. FD-06 — Internal RDI and diagnostic method intelligence

Internal RDI treats the intelligence system itself as a partially observed object. A failed normalization may originate in observations, framing, composition, family knowledge, method selection, control settings, or missing diagnostic capability.

The research direction is to learn diagnostic methods that distinguish competing explanations, request discriminating evidence and recommend bounded interventions. Localization identifies candidates; it does not establish causality. A correction of stale evidence may increase a residual while improving correctness.

**Next experiment:** construct blinded fault-injection cases containing wrong anchors, stale sources, control mismatches, genuine structural differences, missing traces and simultaneous faults. Compare rule-based diagnosis, dependency traversal, model-based diagnosis and RDI-assisted selection. Evaluate localization accuracy, causal test adequacy, abstention, intervention cost and protected regression.

Diagnostic methods should themselves have applicability contracts, negative evidence and independent qualification. A diagnostic residual may trigger a further diagnostic learning problem, subject to bounded recursion and external governance.

**Dependencies:** H08–H09, OR-10–11; [general diagnostic RDI](extensions/EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md).

## 8. FD-07 — Missing intelligence and structural completion

An unmet obligation is not necessarily evidence that a new method is required. The needed capability may already exist but be inaccessible, unindexed, unqualified or incompatible with the requested perspective. The system should distinguish these cases before creating new intelligence objects.

Future work should develop explicit obligation graphs and search-completeness contracts. Candidate completion may involve a node, link, calling path, method composition, control policy or diagnostic capability. A deliberately forbidden operation is not a structural gap to be repaired.

**Next experiment:** construct finite registries with known missing capabilities, hidden eligible methods, duplicate methods and unauthorized paths. Evaluate whether the system correctly selects retrieval, composition, specialization, new method acquisition, abstention or escalation. Preserve negative evidence and test rollback of proposed additions.

**Dependencies:** OR-07, OR-11–13; [structural completion](extensions/EXT-005-Missing-Intelligence-and-Structural-Completion.md).

## 9. FD-08 — Endogenous method learning proliferation

![Endogenous proliferation mechanisms](figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

A method learning process can expose further learning obligations through decomposition, residual discovery, control learning, qualification and transfer. The central hypothesis is that some obligations depend on evidence obtained during execution or evaluation, rather than merely enumerating a predetermined task tree.

The research challenge is semantic identity: paraphrases, retries and multiple parents must not inflate the number of distinct admitted problems. A predeclared discovery rule can still expose an endogenous obligation if its activation depends on newly acquired evidence.

**Next experiment:** compare fixed decomposition, fixed residual rules and adaptive proposal mechanisms under identical admission contracts and budgets. Use blinded review of novelty, actionability and evidence relevance. Report the number of distinct admitted obligations per processed parent, duplicate rate, qualification yield and unresolved backlog.

The cohort ratio k_ML is descriptive, not a measure of intelligence. A branching-process analogy motivates investigation but does not imply independent offspring, stationary reproduction or exponential growth in a shared, resource-constrained intelligence system.

**Dependencies:** H10, OR-12–13, OR-18; [branching-process analogy](extensions/EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md), [trigger protocol](specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md).

## 10. FD-09 — Learning capability reinforcement

![Controlled proliferation and reinforcement](figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

This is the central long-horizon scientific question. Can acquired methods improve the ability to acquire further qualified methods, rather than merely accelerate execution of known solutions?

Four evidence levels must remain separate: L1 distinct admitted learning obligations; L2 qualified method acquisition; L3 actual operational reuse; L4 independent comparative learning reinforcement. L1–L3 do not automatically establish L4.

**Next experiment:** freeze an initial registry and acquire a diagnostic or control method on a discovery cohort. Compare later independent learning tasks with and without access to that acquired method, using matched evidence, tools, resources and acceptance criteria. Include a strong direct-rule baseline, a persistence-reset arm and a retrieval-only arm. Measure acquisition success, cost per successful acquisition, time to qualification, regression and lifecycle cost. Apply the prespecified H11 decision rules; report inconclusive or negative results without redefining success.

A mature system might generate fewer new obligations because it has already acquired effective diagnostic and control methods. Consequently, maximizing proliferation is not the objective. Useful, qualified and economically sustainable learning is the objective.

**Dependencies:** H11, OR-14–15, OR-20; [proliferation metrics](research/PROLIFERATION-METRICS.md).

## 11. FD-10 — LLM implicit meta-methods and Language Scaling

LLMs may exhibit transferable method-selection, decomposition, diagnostic and refinement behaviors. Such behavior motivates the hypothesis of implicit meta-method intelligence; it does not establish a particular internal neural representation or autonomous learning mechanism.

Future work should distinguish inference-time adaptation, external persistent structural acquisition and parameter learning. A frozen model can generate useful candidates without changing its parameters. External memory can improve a system without demonstrating that the underlying model has learned.

**Next experiment:** implement the H12 factorial design: fixed rules versus frozen LLM proposal generation, crossed with a basic versus SI structural receiver. Include fixed decomposition and persistence-reset comparisons. Pin model version, prompts, sampling policy, tools, budgets and evaluator. Repeat independent cases and report uncertainty. Cross-model comparisons alone cannot establish a scaling law.

Language Scaling is a prospective research direction encompassing expressive coverage, composition, transfer, interaction and persistent organization. Its empirical relationship to method acquisition remains open.

**Dependencies:** H12, OR-16–17; [implicit meta-methods](extensions/EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md).

## 12. FD-11 — Bidirectional distillation and distributed intelligence

LLM-to-SI distillation can extract candidate methods, applicability predicates, diagnostic hypotheses and control procedures from observable outputs. SI-to-LLM transfer can provide qualified structures, counterexamples and residuals as context or external tools. Parameter distillation is a separate research activity requiring its own training and evaluation protocol.

Base and Guest roles may change with the task. Neither subsystem should be presumed universally authoritative. Independent qualification should govern the admission of transferred intelligence.

**Next experiment:** compare raw language summaries, structured relay packets and qualified executable method contracts on independent receiving tasks. Measure semantic fidelity, actual reuse, acquisition cost and failure detection. Separate retrieval effects from transfer to novel learning problems. Evaluate whether compact representations preserve counterexamples and applicability limits.

A distributed ecology of specialized Brain Units may provide alternative perspectives and complementary methods. Its advantages over a single integrated system require matched comparative evaluation, including communication and maintenance costs.

**Dependencies:** H12, OR-16–17, OR-20; [bidirectional distillation](extensions/EXT-008-Bidirectional-Distillation-of-Proliferation-Intelligence.md).

## 13. FD-12 — Human–AI collective learning and research relay

The development of MCN-MLP is a retrospective qualitative case of conceptual expansion through human–AI discussion. It motivates prospective research on collective learning but does not demonstrate causal synergy or L4 reinforcement.

Future research should treat relay packets as structured research objects containing obligations, qualified methods, evidence, negative results, dependencies, uncertainty, budgets and acceptance conditions. A successful relay should reduce unnecessary repeated work while preserving the ability to challenge inherited conclusions.

**Next experiment:** compare human-only, frozen-LLM-only, human–LLM, human–LLM–SI and human–rules–SI configurations on comparable research tasks. Use consented provenance, independent evaluation and matched resource accounting. Test whether receivers can reproduce results, detect planted errors and acquire further methods without unnecessary repetition.

Research records should preserve observable contributions without claiming access to private reasoning or inferring exclusive scientific priority. Privacy, attribution and authorization remain independent governance obligations.

**Dependencies:** OR-12–17, OR-20; [human–AI case record](research/HUMAN-AI-RESEARCH-CASE-RECORD.md), [collective learning extension](extensions/EXT-009-Human-AI-Collective-Method-Learning-Proliferation.md).

## 14. FD-13 — SI-SQL and persistent intelligence infrastructure

The initial implementation should remain small and reproducible. A later SI-SQL interface could expose observation snapshots, structural support queries, family membership candidates, method applicability, control resolution, dependency impact and qualification records through relationally accessible contracts.

This direction connects MCN-MLP with Residual and Directional Intelligence (RDI) and Market Informetrics and Structural Intelligence (MI-SESI). SQL should serve as an evidence and computation interface, not as a substitute for structural semantics or independent qualification.

**Next experiment:** implement a local persistent registry with immutable generations and transactional publication. Compare indexed structural queries against exhaustive reference evaluation. Inject interrupted writes, duplicate events and stale versions. Verify replay, authorization, atomic budget reservations and logical rollback. External side effects require separate compensation contracts.

Only after local correctness is established should distributed execution, federation and cross-registry alignment be investigated.

**Dependencies:** S0–S6, OR-06–13, OR-18; [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 15. FD-14 — Controlled proliferation and ASI research boundaries

A system that acquires methods, learns meta-methods and improves later learning could be relevant to research on increasingly general intelligence. However, no result in the initial MCN-MLP release establishes autonomous recursive self-improvement, unrestricted generalization, or ASI.

Research should investigate bounded learning, independent governance, consolidation, retirement of invalid methods and termination conditions. Increasing capability must not imply increasing authority. Resource budgets, protected contracts and external authorization must remain enforceable even when candidate methods are generated by powerful models.

**Next experiment:** use restricted synthetic tasks to stress-test admission, duplicate suppression, dependency failures, budget exhaustion, invalid qualification and unauthorized proposals. Require zero verified hard-constraint violations in the tested scope. Compare lifecycle value against simpler systems. A failed governance gate blocks deployment regardless of apparent performance gains.

The long-term question is whether qualified intelligence can support further intelligence acquisition under independently enforceable constraints, not whether a system can maximize its own expansion.

**Dependencies:** H10–H12, OR-18, OR-20; [controlled intelligence proliferation](extensions/EXT-010-Controlled-Intelligence-Proliferation-and-ASI-Research.md).

## 16. Cross-domain relay map

| Research direction | Candidate SI relay | Transfer object | Required qualification |
|---|---|---|---|
| FD-01–04 | MI-SESI / TCI | Framing, composition, channel localization | Causal replay and structural fidelity |
| FD-05–07 | RDI / CDE | Control, diagnosis, localized deltas | Fault tests and protected regression |
| FD-08–09 | DGML-IFL / MET / GRMI | Triggers, method contracts, meta-methods | Independent acquisition and reinforcement |
| FD-10–11 | LMSI / CICWE / MSCWEA / IBMT | Language-mediated and encoded method transfer | Receiver-side qualification |
| FD-12 | Collective Learning Relay | Evidence and research packets | Reproduction and independent continuation |
| FD-13–14 | SI-SQL / growing intelligence research | Persistent governance and bounded evolution | Integrity, authority and lifecycle tests |

These are proposed conceptual interfaces, not claims of existing integrated implementations. Each receiving domain must declare its own evidence, task and applicability contracts.

## 17. Priority and decision framework

| Horizon | Directions | Exit evidence |
|---|---|---|
| Near | FD-01–03, foundational FD-13 | Reproducible computation, causal data, replay equivalence |
| Intermediate | FD-05–08, FD-10, FD-13 | Qualified control and diagnosis, bounded trigger admission, persistent reuse |
| Long | FD-04, FD-09, FD-11–12, FD-14 | Independent comparative reinforcement, qualified transfer, enforceable governance |

Some work may proceed in parallel, but no long-horizon claim bypasses its evidence prerequisites. FD-09 is the central theoretical priority; foundational integrity and governance are the immediate engineering priorities.

At each research checkpoint, choose one of five actions: continue, refine, branch, defer or retire. Record the evidence and rationale. An experiment that refutes a hypothesis is a valid research outcome. Do not promote a candidate solely because it produces an attractive diagram, a lower residual, or more learning proposals.

The existing [claims ledger](research/CLAIMS-AND-EVIDENCE.md), [baselines](research/BASELINES-AND-RELATED-WORK.md) and [structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md) remain the canonical sources for evidence status and comparison design.

## 18. Conclusion

MCN-MLP opens a path from market curve normalization to the study of growing method intelligence. Its practical value should first be established through bounded, reproducible structural computation. Its broader scientific value depends on whether acquired intelligence can independently demonstrate improved further learning.

The proposed future directions are invitations to test, criticize, extend and relay the research, not declarations of completed capabilities.

> Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence.

> From learning methods to learning how methods generate and reinforce further method learning.

Return to [README](README.md), [START-HERE](START-HERE.md), or the [complete contents](CONTENTS.md).
