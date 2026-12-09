# Market Curve Normalization and Method Learning Proliferation (MCN-MLP)

### From Bottom-Up Structural Composition and Growing Control Intelligence to Endogenous Method Learning Proliferation

**Version:** v0.1.0 · **Date:** 2026-12-08  
**Status:** Specification-first research program with finite synthetic reference experiments; integrated MVP and comparative validation remain open.

![MCN-MLP research overview](figures/Fig-001-MCN-MLP-Research-Overview.png)

> Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence.

## 1. Research overview

MCN-MLP begins with a concrete computational problem: how can a population of market curves be organized into reusable structural representations and normalization methods, while preserving the information needed for subsequent comparison, diagnosis and evolution?

The research extends this problem into a broader investigation of growing method intelligence. When normalization fails, the system should not simply restart optimization or relax its acceptance threshold. It should identify the relevant structural residual, locate the missing or inadequate capability, propose a bounded learning obligation, and independently qualify a revision, extension or branch.

This creates a potential endogenous source of further method learning. The central scientific question is whether acquired methods can improve the system's subsequent ability to acquire additional methods—not merely increase the size of its method library.

The repository is part of the Structural Intelligence (SI) research program. Its initial application is market curve normalization, not price prediction, trading advice or a claim of profitable trading.

## 2. Start here

| Reader | Recommended entry |
|---|---|
| New reader | [Overview paper](papers/MCN-MLP-001-Overview-and-Research-Foundations.md) |
| Numerical engineer | [Seed normalization lab](examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md), [Composition primitives](specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md) |
| System architect | [Integrated architecture](papers/MCN-MLP-018-LLM-SI-Integrated-Growing-Intelligence-and-Cross-Domain-Relay.md), [Integrated lab](examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md) |
| Method learning researcher | [Proliferation](papers/MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md), [Reinforcement](papers/MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md) |
| Critical reviewer | [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [Hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines](research/BASELINES-AND-RELATED-WORK.md) |
| Relay contributor | [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md), [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md) |

## 3. Two initial computational problems

**Problem 1A — Seed population.** Given a bounded population of curves, jointly construct a representative CCC curve or family and a reusable generation/normalization method. Individual transformations and population-level representative construction are distinct operations. Their joint output includes a representative, method, qualification contract and residual record `(C*, M*, Q*, R*)`.

**Problem 1B — Growing population.** Organize additional curves by structural commonality and difference, construct differential families, and develop a method dispatch structure. Family similarity, method applicability and result qualification are separate predicates. Family–method relationships may be many-to-many; ambiguous or unsupported requests may abstain.

X and Y framing should be separately specified, with any coupling declared. Duration, amplitude, anchor, original units, event ordering and transformation provenance must not silently disappear. Retrospective endpoint normalization must not be used as if it were causal online computation.

## 4. Structural computation: bottom-up and online

![Bottom-up composition](figures/Fig-005-Elementary-CCC-and-Bottom-Up-Composition.png)

Elementary CCC objects represent the minimum declared granularity of a curve under a particular observation and framing contract. Ordered nodes and links form structural sentences. Homogeneous merging constructs a qualified same-pattern representation over adjacent supports; heterogeneous composition retains distinct structural children and their transitions. Neither operation implies arbitrary averaging or additive superposition.

Local compatibility does not imply whole-support compatibility. For unit intervals with slopes 1.0, 1.2 and 1.4, both adjacent pairs have spread 0.2, but the full spread is 0.4. A tolerance of 0.25 admits either pair but rejects a homogeneous merge of all three. This finite counterexample motivates explicit whole-support qualification.

Three distinct organizations cooperate:

- Object Composition Tree: part–whole structure within a curve.
- Knowledge Differential Tree: commonality and difference across curves or families.
- Method Dispatch Tree: applicability and selection of versioned methods.

A Variable-Size Block Index supports multi-granularity retrieval without replacing evidence or dependency tracking. Offline construction proceeds bottom-up; online updates localize top-down, qualify a delta in situ and propagate affected contracts bottom-up and across planes. Raw observation locality does not guarantee derived computation locality: changing an endpoint-dependent frame may affect the entire curve.

### Anchor-centered structural words and head search

Market curve time slicing should preferentially extract three first-class anchor families: Peak (P), Valley (V), and Cliff (C). Preserve each as a complete structural CCC with its surrounding context rather than cutting through a peak or valley into separate Up and Down words. Inflection-centered CCCs provide finer-grained refinement. Remaining non-anchor intervals can be represented by more compact filler CCCs, subject to information-preservation requirements.

A compressed sentence such as `P2 – F – V7 – F – C3` provides a coarse-grained Head Search Expression for differential-tree localization and candidate normalization method dispatch. P, V and C are growing families, not fixed atomic symbols. Each word has explicit data and structural support accessible to Similarity, Distance, Scoring and Decision Plugins. The surface search can resemble language search, while the underlying computation supports upstream evidence localization and downstream dependency tracking. A matching head retrieves candidates; it does not establish structural equivalence.

See [framing](papers/MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md), [structural words](papers/MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md) and [method dispatch](papers/MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md).

## 5. Integrated growing intelligence architecture

![LLM–SI integrated growing intelligence architecture](figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

The normative architecture distinguishes five logical planes:

| Plane | Responsibility |
|---|---|
| Object | Observations, elementary CCC, structural sentences and composition |
| Knowledge | Differential families, representative CCC and evidence |
| Method | Transformation contracts, fitted state, dispatch and qualification |
| Control | Scoped settings, constraints, inheritance and control learning |
| Diagnostic | Internal RDI, competing explanations and controlled experiments |

CDE is a cross-plane versioned evolution mechanism. An independent, fixed external meta-controller governs authorization, budgets, evaluation and publication in the MVP. It is not a learned policy that can rewrite its own authority.

Control CCC organizes settings, constraints, applicability, evidence, residuals and versions. Constraint closure, composition closure and inheritance closure are distinct from the learning feedback loop. Feasibility does not imply qualification or reusable control intelligence.

Internal RDI applies Residual and Directional Intelligence to the intelligence system itself. Coarse localization identifies suspect regions and dependencies; fine localization compares competing explanations using controlled experiments. Localization alone does not establish causality. CDE supports bounded revision, extension, completion, specialization, branching, invalidation and reconstruction, with explicit impact discovery and protected regression checks. Preservation means retaining still-valid contracts, not preserving disproven intelligence.

## 6. Endogenous method learning proliferation

![Proliferation mechanisms](figures/Fig-015-Endogenous-Method-Learning-Proliferation-Mechanisms.png)

Method learning may generate new learning obligations through decomposition, residual discovery, control learning, qualification and transfer. An obligation is endogenous when its discovery depends on execution or evaluation evidence rather than merely enumerating a fixed task decomposition. Predefined detection rules can still discover endogenous obligations.

Candidate obligations require evidence, semantic identity, testability, authority and resource checks. Duplicate proposals link to existing obligations; unsupported or unauthorized proposals are rejected or blocked; incomplete or unaffordable work may be deferred. Method candidates require independent qualification before operational publication.

The cohort reproduction ratio `k_ML` is the number of distinct admitted endogenous child problems attributed to a closed cohort divided by the number of processed parent problems. Shared children are counted once under a declared attribution policy; a zero denominator is undefined. This is a problem-discovery metric, not a measure of intelligence or proof of exponential growth.

| Evidence level | Required observation |
|---|---|
| L1 | Distinct actionable learning problem admitted |
| L2 | Independently qualified method acquired |
| L3 | Actual method reuse in a subsequent eligible task |
| L4 | Improved subsequent method acquisition under independent matched comparison |

L4 is the principal open hypothesis. More problems, methods or invocations do not establish reinforcement. Acquisition, maintenance, regression and governance costs must be included in lifecycle evaluation.

## 7. LLM and SI: complementary research directions

LLMs may provide implicit meta-method behavior, candidate hypotheses, structural descriptions and cross-domain analogies. SI provides explicit representation, qualification, dispatch, provenance and controlled evolution. Bidirectional distillation is a proposed research interface: LLM-to-SI extraction and qualification; SI-to-LLM feedback through context, retrieval or separately authorized training.

Frozen-model inference does not update model parameters. External persistent method acquisition is distinct from parameter learning. The hypothesis that LLMs are potential pioneers of implicit method learning proliferation requires live controlled experiments; mock proposals and fluent explanations do not establish an internal neural mechanism.

The retrospective [human–AI research case](research/HUMAN-AI-RESEARCH-CASE-RECORD.md) records the conceptual development of this program, including the finite-element inspiration, internal diagnosis and proliferation hypothesis. It is qualitative motivation, not a controlled synergy experiment.

## 8. Repository organization

The v0.1.0 repository contains 18 papers, 12 specifications, 14 examples, 10 extensions, 8 research records and 18 figures, together with root navigation, release metadata and implementation/relay entry points.

```text
Market-Curve-Normalization-and-Method-Learning-Proliferation/
├── papers/          # 18 research papers
├── specs/           # 12 computational contracts
├── examples/        # 14 finite reference labs
├── extensions/      # 10 research extensions
├── research/        # evidence, hypotheses, metrics and roadmap
├── figures/         # 18 conceptual illustrations
├── implementation/ # proposed engineering entry point
├── relay/          # collective learning entry point
└── README.md
```

## 9. Research paper series

- [MCN MLP 001 Overview and Research Foundations](papers/MCN-MLP-001-Overview-and-Research-Foundations.md)
- [MCN MLP 002 Seed Patterns and Joint Learning of CCC Curves and Generation Methods](papers/MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md)
- [MCN MLP 003 X Y Framing Alignment and Information Preservation](papers/MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md)
- [MCN MLP 004 CCC Encoded Curve Segments and Structural Sentences](papers/MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
- [MCN MLP 005 Elementary CCC and Bottom Up Curve Composition](papers/MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [MCN MLP 006 Homogeneous Merge and Heterogeneous Structural Composition](papers/MCN-MLP-006-Homogeneous-Merge-and-Heterogeneous-Structural-Composition.md)
- [MCN MLP 007 Multi Granularity CCC Sequences and Inter Curve Learning](papers/MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md)
- [MCN MLP 008 Offline Construction and Online In Situ Growth](papers/MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md)
- [MCN MLP 009 Differential Organization and Normalization Method Dispatch](papers/MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md)
- [MCN MLP 010 Structural Control Plane Intelligence](papers/MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [MCN MLP 011 Control Closure and Residual Driven Settings Learning](papers/MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [MCN MLP 012 Internal RDI and Cross Plane Fault Localization](papers/MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [MCN MLP 013 Diagnostic Method Learning and Controlled Delta Experiments](papers/MCN-MLP-013-Diagnostic-Method-Learning-and-Controlled-Delta-Experiments.md)
- [MCN MLP 014 Localized Evolution and Preservation of Acquired Intelligence](papers/MCN-MLP-014-Localized-Evolution-and-Preservation-of-Acquired-Intelligence.md)
- [MCN MLP 015 Endogenous Method Learning Proliferation](papers/MCN-MLP-015-Endogenous-Method-Learning-Proliferation.md)
- [MCN MLP 016 Controlled Proliferation and Learning Capability Reinforcement](papers/MCN-MLP-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.md)
- [MCN MLP 017 LLM as a Potential Pioneer of Implicit Method Learning Proliferation](papers/MCN-MLP-017-LLM-as-a-Potential-Pioneer-of-Implicit-Method-Learning-Proliferation.md)
- [MCN MLP 018 LLM SI Integrated Growing Intelligence and Cross Domain Relay](papers/MCN-MLP-018-LLM-SI-Integrated-Growing-Intelligence-and-Cross-Domain-Relay.md)

## 10. Computational specifications

- [SPEC 001 Market Curve and Observation Data Model](specs/SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [SPEC 002 X Y Framing and Transformation Contracts](specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC 003 Elementary CCC and Structural Sentence Schema](specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC 004 Bottom Up Merge and Composition Primitives](specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [SPEC 005 Multi Granularity Tree and Variable Size Block Index](specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [SPEC 006 Online Localization and In Situ Delta Protocol](specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC 007 CCC Curve Family and Method Dispatch Schema](specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC 008 Control CCC and Hierarchical Settings Schema](specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC 009 Control Closure and Meta Control Protocol](specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [SPEC 010 Internal RDI and Diagnostic Evidence Protocol](specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC 011 Localized Method Evolution and Branching Protocol](specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md)
- [SPEC 012 Method Learning Trigger Graph and Proliferation Protocol](specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)

## 11. Reference experiments

- [EX 001 Synthetic Seed Pattern Normalization Lab](examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md)
- [EX 002 Independent X Y Framing Lab](examples/EX-002-Independent-X-Y-Framing-Lab.md)
- [EX 003 Elementary CCC Bottom Up Composition Lab](examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md)
- [EX 004 Homogeneous and Heterogeneous Composition Lab](examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)
- [EX 005 Multi Granularity Inter Curve Alignment Lab](examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md)
- [EX 006 Offline to Online Differential Tree Growth Lab](examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md)
- [EX 007 Growing Normalization Method Dispatch Lab](examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md)
- [EX 008 Hierarchical Control CCC Learning Lab](examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md)
- [EX 009 Control Closure and Search Space Reduction Lab](examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md)
- [EX 010 Internal RDI Fault Localization Lab](examples/EX-010-Internal-RDI-Fault-Localization-Lab.md)
- [EX 011 Localized Revision and Method Branching Lab](examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md)
- [EX 012 Method Learning Proliferation Lab](examples/EX-012-Method-Learning-Proliferation-Lab.md)
- [EX 013 LLM Implicit Proliferation Lab](examples/EX-013-LLM-Implicit-Proliferation-Lab.md)
- [EX 014 Integrated Market Curve Intelligence Lab](examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md)

## 12. Research extensions

- [EXT 001 From Market Curves to General Trajectory Normalization](extensions/EXT-001-From-Market-Curves-to-General-Trajectory-Normalization.md)
- [EXT 002 Finite Element Inspiration and Compositional Intelligence](extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md)
- [EXT 003 Multi Plane Control Intelligence and Settings Ecology](extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md)
- [EXT 004 RDI as a General Intelligence System Diagnostic Mechanism](extensions/EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md)
- [EXT 005 Missing Intelligence and Structural Completion](extensions/EXT-005-Missing-Intelligence-and-Structural-Completion.md)
- [EXT 006 Method Learning Proliferation and Branching Process Analogy](extensions/EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md)
- [EXT 007 Implicit Meta Methods and LLM Language Scaling](extensions/EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md)
- [EXT 008 Bidirectional Distillation of Proliferation Intelligence](extensions/EXT-008-Bidirectional-Distillation-of-Proliferation-Intelligence.md)
- [EXT 009 Human AI Collective Method Learning Proliferation](extensions/EXT-009-Human-AI-Collective-Method-Learning-Proliferation.md)
- [EXT 010 Controlled Intelligence Proliferation and ASI Research](extensions/EXT-010-Controlled-Intelligence-Proliferation-and-ASI-Research.md)

The initial structural-word sprint should include first-tier P/V/C candidate extraction, qualified support selection, optional inflection refinement, filler compression, versioned word references and coarse-head retrieval. A simple deterministic plugin registry should support evidence-backed similarity and decision calls with recorded dependencies. Keep the original elementary evidence and compare against fixed-window and extrema-boundary baselines before claiming any advantage.

## 13. Research governance and evidence

- [BASELINES AND RELATED WORK](research/BASELINES-AND-RELATED-WORK.md)
- [CLAIMS AND EVIDENCE](research/CLAIMS-AND-EVIDENCE.md)
- [HUMAN AI RESEARCH CASE RECORD](research/HUMAN-AI-RESEARCH-CASE-RECORD.md)
- [MVP VALIDATION ROADMAP](research/MVP-VALIDATION-ROADMAP.md)
- [OPEN RESIDUALS AND RELAY](research/OPEN-RESIDUALS-AND-RELAY.md)
- [PROLIFERATION METRICS](research/PROLIFERATION-METRICS.md)
- [STRUCTURAL CLAIMS REGISTRY](research/STRUCTURAL-CLAIMS-REGISTRY.md)
- [TESTABLE HYPOTHESES](research/TESTABLE-HYPOTHESES.md)

## 14. Two-track MVP roadmap

Track A builds the normalization engine; Track B learns from its actual computational residuals. The proposed stages are:

| Stage | Deliverable |
|---|---|
| S0 | Immutable evidence, knowledge-time integrity and replay |
| S1 | X–Y framing and elementary CCC |
| S2 | Composition and multi-granularity organization |
| S3 | Online growth and method dispatch (Milestone A) |
| S4 | Structural control and internal RDI |
| S5 | Localized evolution and trigger admission |
| S6 | Persistent acquisition and reuse (Milestone B) |
| S7 | Independent reinforcement and live LLM–SI experiments (Milestone C) |
| S8 | Market robustness and cross-domain relay (Milestone D) |

Python, NumPy, SQLite and pytest are suggested starting technologies, not established implementation dependencies. Begin with deterministic finite replay, then persistence, independent qualification and controlled comparison. No installation command or production API is claimed for this release.

## 15. Evidence boundaries and reproducibility

The repository defines eight canonical claims C1–C8, twelve testable hypotheses H01–H12, 39 baseline entries B01–B39, 28 proliferation metrics PM01–PM28, 20 open residuals OR-01–OR-20 and eight proposed research relays RP-MCN-001–008. Their detailed definitions reside in the research records above.

The reference labs contain finite authored numerical examples, counterexamples and protocol simulations. Readers can reproduce individual Python blocks using the instructions in each lab; these are not a packaged production system or independent replication. Examples include fixed candidate normalization, non-transitive merge compatibility, greedy versus exact finite segmentation, scoped constraint filtering, injected fault diagnosis, protected branching and mock LLM proposal admission.

The figures are conceptual illustrations, not benchmark reports. Where a schematic simplifies the architecture or suggests a performance gain, the written specifications and evidence ledger take precedence. Numerical claims require reproducible supporting evidence.

The following remain open: generalization to real market populations; comparative efficiency against strong baselines; persistent transactional cross-plane evolution; autonomous discovery of useful methods; live LLM contribution; and independent L4 reinforcement. No ASI or trading performance claim is established.

Use chronological and knowledge-time-aware splits for market experiments. Separate discovery, qualification and held-out evaluation. Freeze acceptance criteria before evaluation, preserve counterexamples and report inconclusive or negative results. Experiment completion is not hypothesis confirmation.

## 16. Cross-domain research relay

The following related SI research programs provide conceptual interfaces rather than independently validated evidence for MCN-MLP:

- [Market Informetrics and Structural Intelligence](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence): market event sequences and method learning.
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence): residual localization and directional guidance.
- [Dynamic Growing Method Learning and Iterative Localization](https://github.com/sizhet/Dynamic-Growing-Method-Learning-and-Iterative-Localization): growing method intelligence and counterexamples.
- [Method Evolution and Transfer](https://github.com/sizhet/Method-Evolution-and-Transfer): method acquisition and transfer.
- [Language-Mediated Structural Intelligence](https://github.com/sizhet/Language-Mediated-Structural-Intelligence): language-mediated representation and Language Scaling.
- [Comparative Intelligence of CCC Encoding and Word Encoding](https://github.com/sizhet/Comparative-Intelligence-of-CCC-Encoding-and-Word-Encoding): complementary encoding and structural computation.

Trajectory Channel Intelligence (TCI), metric-space CCC encoding, imitation-based method transfer and growing rule intelligence provide further potential relay directions. Transfer requires a new domain contract and independent evidence.

## 17. Collective learning invitation

Researchers, engineers and AI-assisted research teams are invited to select an open residual, reproduce a reference experiment, supply a counterexample, implement a bounded specification or compare a proposed method against a strong baseline. A useful relay contribution should identify its source obligation, scope, evidence, dependencies, resource assumptions, acceptance criteria and unresolved residuals. Negative results are valuable contributions.

Start with [Open Residuals and Relay](research/OPEN-RESIDUALS-AND-RELAY.md). Preserve qualified prior work while making proposed changes explicit and reversible. Do not silently promote candidates or change the meaning of existing claim identifiers.

## 18. Citation, release and license

Repository: https://github.com/sizhet/Market-Curve-Normalization-and-Method-Learning-Proliferation

Initial release: v0.1.0. DOI assignment and release publication are pending confirmation. Use the repository's final `CITATION.cff` and published archival record when available; no DOI is invented here. The repository's `LICENSE` file governs reuse once supplied by the maintainer.

---

## 📚 DBM-SI Series Navigation

See:\
[./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md](./research/DBM-SI-Series-of-gitHub-Repositories/DBM-SI-Series-of-gitHub-Repositories.md)

---

**From learning methods to learning how methods generate and reinforce further method learning.**

MCN-MLP is an open research program, not a claim of completed general intelligence. Its purpose is to make the path from structural computation to growing method intelligence explicit, testable and available for collective learning relay.
