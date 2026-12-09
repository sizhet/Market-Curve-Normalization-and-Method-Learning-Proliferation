# MCN-MLP — Glossary and Semantic Contracts

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 · **Date:** 2026-12-08  
**Status:** Repository-local terminology and proposed engineering semantics.

## 1. Purpose and interpretation

This glossary provides a shared vocabulary for numerical curve computation, Structural Intelligence (SI), control, diagnosis, method learning and research relay. Definitions are scoped to MCN-MLP; they are not claims that the terms have universal meanings or that the proposed capabilities have been implemented.

The glossary follows the Universal Type and Name (UTN) design principle: distinguish an object's identity, type, role, perspective, scope and version. A human-readable name is not by itself a canonical machine identity. This document is a semantic reference, not an implemented UTN registry.

Where a definition conflicts with an operational contract, the relevant specification governs the proposed computation; evidence records govern empirical claims. Illustrations are explanatory, not independent evidence. See [README](README.md), [START-HERE](START-HERE.md) and [CONTENTS](CONTENTS.md).

## 2. Observation, framing and normalization

| Term | Repository-local meaning and boundary |
|---|---|
| Observation | Source evidence describing a measured or reported event or value; not an inferred structural pattern. |
| Observation snapshot | Immutable, versioned selection of evidence available under a declared cutoff and selection policy. |
| Market curve | Ordered observations with an X coordinate and one or more Y channels, together with units, temporal semantics and provenance. |
| Event time | Time at which an observed event occurred or is assigned to occur. |
| Availability time | Time at which the information became available to the intended decision process. |
| Ingestion time | Time at which the receiving system recorded the evidence. Not necessarily event or availability time. |
| Knowledge-time cutoff | Boundary on information admissible to a computation; prevents future information from entering a historical decision. |
| Watermark | Declared progress boundary for stream processing; not proof that no late evidence will arrive. |
| X framing | Transformation of the independent coordinate, such as origin shift or duration scaling. |
| Y framing | Transformation of a measured channel, such as absolute or relative displacement. |
| Anchor | Reference coordinate or value used by a transformation; its selection rule and fitted value must be retained. |
| Perspective | Declared viewpoint determining relevant attributes, comparison rules and information to preserve. |
| Normalization | Scoped transformation into a representation suitable for comparison; not necessarily invertible or information-preserving. |
| Alignment | Establishment of correspondence between supports, coordinates or structural elements; not identical to normalization. |
| Resampling | Evaluation or approximation on a new coordinate grid; may introduce loss or hide local features. |
| Information preservation | Retention or recoverability of information required by a declared downstream contract, not preservation of every conceivable property. |
| Fitted state | Data-dependent parameters of a method invocation, distinct from the reusable method definition. |
| Causal framing | Framing that uses only information admissible at the relevant knowledge-time cutoff. |
| Retrospective framing | Framing that may use the completed observation interval; must not be represented as causal online computation. |
| Seed population | Bounded initial set used to propose a representative and generation method; not an independent validation population. |
| Generation method | Reusable procedure for constructing a representation or representative; distinguish individual transformation from population-level construction. |
| Representative CCC curve | Scoped structural representative of a population, potentially a skeleton or family rather than a pointwise average. |
| Structural discrepancy | Declared comparison loss between representations under a specific perspective, support and metric. |

**Primary contracts:** [SPEC-001](specs/SPEC-001-Market-Curve-and-Observation-Data-Model.md), [SPEC-002](specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md).

## 3. CCC and structural representation

| Term | Repository-local meaning and boundary |
|---|---|
| Anchor-centered CCC | Structural object preserving a landmark or transition and its qualified surrounding support; the anchor is not automatically a slicing boundary. |
| Peak / Valley / Cliff CCC | First-tier growing structural word families capturing rising-to-falling, falling-to-rising and significant rapid transitions, respectively. |
| Inflection CCC | Finer-grained candidate object centered on a change in concavity; requires qualified evidence. |
| Filler CCC | Compact representation of remaining non-anchor support, with declared preservation and drill-down contracts. |
| CCC-Encoding Word | Data-backed structural occurrence with a compact symbolic search view and versioned references to its computational content. |
| Head Search Expression | Coarse-grained projection of a structural sentence for candidate localization; not proof of equivalence. |
| Scoring / Decision Plugin | Versioned computational method invoking selected word attributes, structures or evidence under a declared perspective and contract. |
| Bidirectional traceability | Upstream evidence and generation localization plus downstream recorded dependency tracking; not lossless inversion of a symbol. |
| Structural Intelligence (SI) | Research approach that makes structural objects, relations, methods, controls and their evolution explicit and computable. |
| CCC | Generalized structural object used to express and organize commonality, differences and scoped structural knowledge. A CCC record may be a candidate or space-holder; its existence does not establish validated commonality. |
| Elementary CCC | Minimum declared structural granularity under a task, perspective and resolution contract; not necessarily a universal indivisible atom. |
| CCC node | Identifiable structural object or reference with attributes, support, evidence and lifecycle state. |
| CCC link | Explicit typed relation between structural objects, such as ordering, transition, composition or dependency. |
| Node intelligence | Computable knowledge and methods associated with a node, not a claim of autonomous agency. |
| Link intelligence | Computable knowledge and methods associated with a relation or transition. |
| Structural sentence | Ordered or explicitly related CCC references with link semantics and evidence; not necessarily a natural-language sentence. |
| CCC Encoding | Derived numerical or symbolic representation supporting retrieval, comparison or organization of CCC objects; not a substitute for source evidence. |
| Space-holder | Explicit placeholder for a not-yet-qualified structural object or missing capability; must not be mistaken for a validated method. |
| Structural correspondence | Declared mapping between elements or supports under a comparison contract. |
| Structural transition | Change between adjacent structural elements, retained explicitly where relevant to the task. |
| Metric space | Set equipped with a distance satisfying the metric axioms. A generic similarity score need not define a metric. |
| Two-Ways CCC | Qualification approach combining positive commonality/applicability evidence with negative difference, boundary and counterexample evidence. Not merely bidirectional traversal. |
| UTN | Universal Type and Name; a design principle for typed, stable and interoperable identities. Version and scope remain necessary. |

**Primary contract:** [SPEC-003](specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md).

## 4. Composition, granularity and organization

| Term | Repository-local meaning and boundary |
|---|---|
| Support | Observation interval or set over which an object or claim is defined. |
| Granularity | Resolution or extent at which structural objects are represented and compared. |
| Bottom-up composition | Construction of larger structures from elementary or previously qualified children. |
| Homogeneous merge | Construction of a common-pattern block from compatible adjacent supports, subject to whole-support qualification. |
| Heterogeneous composition | Ordered assembly retaining distinct child structures and their relevant transitions. Does not assert homogeneity. |
| Whole-support qualification | Evaluation of the complete proposed merged support against its contract; pairwise compatibility alone is insufficient. |
| Slope spread | Maximum minus minimum slope over a declared support, in the declared frame. |
| Chord residual | Maximum declared deviation from the endpoint chord over the support; depends on interpolation and metric conventions. |
| Composition schedule | Order in which candidate merges or compositions are considered; may change the resulting partition. |
| Multi-granularity frontier | Selected non-overlapping set of structural blocks covering a declared support, avoiding duplicate counting of ancestors and descendants. |
| Object Composition Tree | Part–whole organization of a single object's structural blocks. |
| Knowledge Differential Tree | Organization of structural commonalities and differences across objects or families. Not a part–whole tree. |
| Method Dispatch Tree | Organization of candidate method selection by applicability and context. Not a family taxonomy. |
| Variable-Size Block Index (VSBI) | Index for retrieving blocks by support, granularity and structural identity; distinct from the underlying tree and not itself a qualification procedure. |
| Intra-curve learning | Learning structural organization or methods within an individual curve. |
| Inter-curve learning | Learning commonality, differences, correspondences or methods across curves. |
| Error-certified refinement | Refinement governed by valid bounds on a comparison error; coarse agreement alone is not a certificate. |
| Finite element inspiration | Analogy to elementary discretization, assembly and refinement. CCC composition is not claimed to be finite element analysis. |

**Primary contracts:** [SPEC-004](specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md), [SPEC-005](specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md).

## 5. Online growth, families and dispatch

| Term | Repository-local meaning and boundary |
|---|---|
| Offline construction | Initial organization or reconstruction from a bounded evidence snapshot. |
| Online in-situ growth | Evidence-driven update within existing structures, with localization, qualification and dependency-aware propagation. |
| Top-down localization | Search from coarse structural scope toward finer candidate locations. |
| Bottom-up propagation | Recalculation or requalification of affected ancestors and dependent contracts following a local change. |
| Raw locality | Locality of the changed source observation. Does not imply locality of derived representations. |
| Derived locality | Actual scope of changed computed objects, determined by transformation and dependency contracts. |
| Dependency closure | Changed objects plus all potentially affected reachable dependents under the declared dependency graph. |
| CCC curve family | Scoped hypothesis of common structural properties across curves, supported by qualification evidence. |
| Family membership | Result of a declared family comparison and qualification predicate. |
| Method applicability | Whether a method's input, perspective, authority and domain conditions are satisfied. Independent of family membership. |
| Method dispatch | Retrieval, filtering, qualification and selection of an eligible method; may return ambiguity or abstention. |
| Method registry | Versioned store of method definitions, applicability, evidence and lifecycle state. |
| Family–method association | Explicit, potentially many-to-many relationship between a family and an applicable method. |
| Abstention | Explicit refusal to select or qualify a result when evidence, applicability or authorization is insufficient. Not a silent fallback. |
| Incremental equivalence | Agreement with a declared full-replay reference under equivalent inputs and contracts; does not require identical tree shape unless specified. |
| Evidence admission | Recording admissible source evidence, distinct from publishing a qualified interpretation. |

**Primary contracts:** [SPEC-006](specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md), [SPEC-007](specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md).

## 6. Control intelligence

| Term | Repository-local meaning and boundary |
|---|---|
| Setting | Typed configurable value, with units, domain, scope and resolution policy. |
| Constraint | Predicate restricting admissible settings, operations or results; hard constraints cannot be traded against objective gains. |
| Control CCC | Versioned structural control record containing settings, constraints, applicability, evidence, residuals and version/provenance. |
| Control Plane | Logical organization of settings, constraints, selection policies and their qualification and evolution. |
| Scope inheritance | Explicit resolution of parent obligations and permitted child overrides. |
| Effective control | Resolved settings and constraints for a pinned request and registry generation, with provenance. |
| Cross-branch constraint | Explicit obligation linking controls in different scopes; not implicit inheritance. |
| Constraint closure | Propagation of supported constraints to a stable feasible-domain representation or explicit unresolved state. |
| Composition closure | Compatibility of operation contracts for a proposed composition; not universal algebraic closure. |
| Inheritance closure | Resolution of applicable inherited and cross-branch obligations. |
| Control learning feedback loop | Evidence-driven proposal and qualification of control revisions or selection methods. A feedback loop is not a mathematical closure. |
| Feasibility | Satisfaction of declared hard constraints; does not establish task performance. |
| Control qualification | Independent evidence that a feasible control configuration satisfies its scoped task contract. |
| Reusable control intelligence | Qualified control selection or resolution capability applicable beyond the original fitted setting. |
| External meta-control | Independent authority defining budgets, allowed operations, hard constraints and publication rules; fixed in the initial MVP. |
| Control conflict | Incompatible or ambiguous obligations requiring explicit resolution, deferral or rejection. |

**Primary contracts:** [SPEC-008](specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md), [SPEC-009](specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md).

## 7. Internal RDI, diagnosis and evolution

| Term | Repository-local meaning and boundary |
|---|---|
| RDI | Residual and Directional Intelligence: localization of unmet obligations or discrepancies and evidence-guided next actions. |
| Internal RDI | Application of RDI to the intelligence system's own representations, methods, controls and diagnostic capabilities. |
| Residual | Difference, unmet obligation or unresolved evidence relative to a declared contract; not necessarily numerical error. |
| Directional guidance | Bounded proposal for observation, experiment, revision or other next action; not automatic authority to execute. |
| Two-phase localization | Coarse scope identification followed by finer evidence-based investigation and qualification. |
| Diagnostic Plane | Organization of diagnostic traces, hypotheses, methods, evidence and unresolved fault records. |
| Diagnostic hypothesis | Candidate explanation of a residual, subject to competing explanations and controlled tests. |
| Fault localization | Identification of a suspected object, relation or scope; not proof of causation. |
| Controlled delta experiment | Bounded comparison of a declared change against a pinned baseline, with protected conditions and evidence recording. |
| Diagnostic method learning | Acquisition and independent qualification of reusable procedures for diagnosing future residuals. |
| CDE | Reversible, dependency-aware structural delta and evolution mechanism in the SI research program. Controlled delta experiments may supply evidence for CDE; they are not synonymous with the entire CDE mechanism. |
| Delta | Typed proposed change with affected objects, preconditions, evidence and update/undo semantics. |
| Localized evolution | Scoped revision, extension, completion, specialization, branching, invalidation or reconstruction with impact analysis. |
| Preservation of acquired intelligence | Retention of still-valid evidence, methods and contracts where possible; not immunity from correction. |
| Protected regression | Degradation of a previously protected capability under its declared evaluation contract. |
| Missing intelligence | Unmet capability obligation relative to a declared accessible registry and search scope; not proof of universal absence. |
| Logical rollback | Restoration of a prior published interpretation or registry generation; cannot erase external effects or historical evidence. |
| Branch | Distinct scoped alternative with explicit lineage and qualification status; not automatically a production method. |
| Independent qualification | Evaluation separated from candidate construction, using declared acceptance criteria and suitable independent evidence. |

**Primary contracts:** [SPEC-010](specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md), [SPEC-011](specs/SPEC-011-Localized-Method-Evolution-and-Branching-Protocol.md).

## 8. Method learning and proliferation

| Term | Repository-local meaning and boundary |
|---|---|
| Method | Versioned reusable procedure with input, output, applicability and evaluation contracts. |
| Method learning | Acquisition or improvement of a reusable procedure; distinct from fitting parameters for a single invocation. |
| Meta-method | Procedure for discovering, selecting, diagnosing, qualifying or evolving methods. |
| Learning obligation | Distinct actionable problem with scope, evidence, acceptance criteria and bounded resources. |
| Endogenous trigger | Learning obligation discovered from execution or evaluation evidence, rather than merely enumerated by a fixed decomposition. |
| Method Learning Proliferation (MLP) | Hypothesized process in which method learning generates further distinct learning obligations and potentially qualified methods. MLP here does not mean multilayer perceptron. |
| Trigger admission | Evidence, novelty, testability, authority and budget checks before a learning obligation enters the active queue. |
| Trigger graph | Typed provenance graph of problems, attempts, residuals, triggers, methods, qualification, invocation and reinforcement evaluation. |
| Canonical problem identity | Semantic identity of a learning obligation under a declared scope; a hash or text match alone is insufficient. |
| Duplicate linkage | Linking a proposal to an existing obligation without counting a new admitted problem. |
| Problem proliferation | Growth in distinct admitted learning obligations; not necessarily growth in acquired methods. |
| Qualified method acquisition | Admission of a method after independent evaluation under its applicability contract. |
| Operational reuse | Actual invocation of a qualified method in a subsequent eligible task. |
| Learning Capability Reinforcement (LCR) | Demonstrated improvement in subsequent method acquisition under independent matched comparative evaluation; not mere execution reuse. |
| Controlled proliferation | Bounded discovery and acquisition governed by authority, resource limits, qualification and termination rules. |
| Consolidation | Evidence-guided combination or retirement of redundant capabilities, with preservation of relevant contracts. |
| Proliferation reproduction ratio | Distinct admitted endogenous child problems attributed to a closed cohort divided by distinct processed parent problems. Undefined for zero denominator; not an intelligence score. |
| Lifecycle value | Benefit from reuse or improved learning net of acquisition, maintenance and other declared costs. |
| Branching-process analogy | Inspiration from offspring processes; actual learning graphs have shared dependencies, budgets and non-independent triggers, so exponential growth is not implied. |

**Primary contract:** [SPEC-012](specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md). See [Proliferation metrics](research/PROLIFERATION-METRICS.md).

## 9. LLM–SI integration and collective learning

| Term | Repository-local meaning and boundary |
|---|---|
| LLM | Large Language Model; a candidate source of linguistic, procedural and cross-domain proposals. |
| Implicit method intelligence | Operationally observed method-like behavior not yet represented as an explicit qualified procedure; not a claim about a particular neural mechanism. |
| Implicit proliferation | Hypothesis that LLM behavior can support discovery of further method-learning obligations. Not established by fluent candidate generation. |
| Inference-time adaptation | Context-conditioned changes in behavior during inference; does not imply parameter updates. |
| Persistent structural learning | Acquisition of externally stored, versioned and qualified structural capabilities. |
| Parameter learning | Modification of model parameters through a training process; distinct from inference and external persistence. |
| Language Scaling | Research perspective on expansion of language-mediated expression, composition, transfer and interaction capabilities; not a proven quantitative scaling law here. |
| LLM-to-SI distillation | Extraction of candidate methods or hypotheses into explicit structural records for independent qualification. |
| SI-to-LLM distillation | Provision of qualified structures, constraints and feedback to an LLM; parameter distillation requires a separate training process. |
| Bidirectional distillation | Proposed two-way transfer of useful intelligence between LLM and SI, with provenance and qualification. |
| Base–Guest roles | Context-dependent roles of intelligence provider and receiving or adapting system; not fixed identities. |
| Collective Learning Relay | Transfer of qualified knowledge, evidence, counterexamples and open obligations to another research participant or system. |
| Research Relay Piece | Bounded research package with dependencies, evidence, experiments, resources and acceptance conditions. |
| Human–AI research case | Retrospective or prospective record of contributions and research evolution; not by itself causal evidence of synergy. |
| ASI | Artificial superintelligence; a long-range research context, not a demonstrated MCN-MLP capability. |

**Related records:** [Human–AI case](research/HUMAN-AI-RESEARCH-CASE-RECORD.md), [Open residuals and relay](research/OPEN-RESIDUALS-AND-RELAY.md).

## 10. Five logical planes and cross-plane services

| Plane | Primary responsibility |
|---|---|
| Object | Observation-derived CCC objects and part–whole composition. |
| Knowledge | Differential families, commonality, differences and structural correspondence. |
| Method | Method definitions, applicability, qualification and dispatch. |
| Control | Settings, constraints, scoped policies and control learning. |
| Diagnostic | Residual localization, competing explanations and diagnostic methods. |

These are logical responsibilities, not a requirement for five separate processes. Evidence storage, indexing, dependency tracking, CDE, qualification and external meta-control may serve multiple planes. Diagnostic localization can cross all five. The planes are independent of the L1–L4 evidence levels; there is no one-to-one mapping.

## 11. Evidence, status and research identifiers

| Identifier | Meaning |
|---|---|
| L1 | Distinct actionable learning problem admitted. |
| L2 | Independently qualified method acquired. |
| L3 | Qualified method actually reused in another eligible task. |
| L4 | Subsequent learning capability improved in independent comparative evaluation. Open research question. |
| E0–E4 | Roadmap evidence maturity: specification, reference computation, integrated MVP, comparative validation, transfer/reinforcement. Separate from L1–L4. |
| C1–C8 | Canonical structural research claims. |
| H01–H12 | Testable research hypotheses. |
| B01–B39 | Baseline families and related-work comparison entries. |
| PM01–PM28 | Proliferation and governance metrics. |
| OR-01–OR-20 | Open research residuals. |
| RP-MCN-001–008 | Proposed research relay packages. |
| S0–S8 | Stage-gated MVP roadmap stages. |
| P0–P2 | Suggested research execution priorities, not scientific importance rankings. |

Candidate, qualified, rejected, superseded and invalidated describe lifecycle states, not universal confidence levels. PASS, FAIL and UNKNOWN are evaluation outcomes relative to a specific contract. Admission, feasibility, qualification, publication and invocation are distinct events. Exact enum spellings and transitions are defined by each specification.

See [Claims and evidence](research/CLAIMS-AND-EVIDENCE.md), [Structural claims registry](research/STRUCTURAL-CLAIMS-REGISTRY.md), [Testable hypotheses](research/TESTABLE-HYPOTHESES.md), [Baselines](research/BASELINES-AND-RELATED-WORK.md), and [MVP roadmap](research/MVP-VALIDATION-ROADMAP.md).

## 12. Notation and interpretation rules

| Notation | Meaning in its declared context |
|---|---|
| `(C*, M*, Q*, R*)` | Joint output: representative CCC, method, qualification contract and residual record. |
| `Nθ`, `Aφ` | Individual normalization and population-level representative construction, respectively. |
| `[a,b)` | Half-open elementary-edge support; terminal vertex b may still be needed for computation. |
| `K=(S,C,A,E,R,V)` | Control CCC: settings, constraints, applicability, evidence, residuals and version/provenance. |
| `F=(O,M,C,R,L,Δ,E)` | Diagnostic record: observation, method, control, residual, localization, proposed delta and evidence. |
| `I(W)=W ∪ Reachable_G(W)` | Conservative dependency impact set for changed objects W in graph G. |
| `k_ML,g` | Cohort-based endogenous child-to-processed-parent ratio for generation g, with declared attribution and horizon. |
| `E+`, `E−` | Supporting and contrary evidence, respectively. |

Symbols are local to their defining contracts. In particular, C may denote a curve, a constraint or a control record; R may denote a residual or a diagnostic scope. Do not infer type identity from symbol identity.

## 13. Semantic boundary checks

The following distinctions are mandatory reading conventions for this repository:

- Similarity is not applicability; applicability is not result qualification.
- Local compatibility is not whole-support compatibility.
- A local observation update is not necessarily a local derived update.
- Feasibility is not qualification; a fitted setting is not a reusable control method.
- Fault localization is not causal attribution; residual reduction is not necessarily intelligence improvement.
- Evidence admission is not interpretation publication; rollback does not erase historical evidence.
- Problem proliferation is not method acquisition; acquisition is not reuse; reuse is not learning reinforcement.
- Inference-time adaptation is not parameter learning.
- A conceptual architecture is not an implemented system; a synthetic assertion is not independent comparative validation.
- Market curve normalization is not evidence of predictive accuracy or profitable trading.

## 14. Glossary evolution and relay

A proposed terminology revision should identify the existing term, affected contracts, proposed meaning, scope, counterexamples, compatibility impact and migration policy. Preserve prior definitions where necessary for replay. Do not silently reinterpret archived evidence or merge terms solely because their labels resemble one another.

The initial glossary is intentionally repository-local. Cross-repository alignment with RDI, TCI, MI-SESI, DGML-IFL, MET, IBMT, GRMI, LMSI, CICWE and MSCWEA remains a research relay opportunity rather than an assertion of completed ontology integration.

> Preserve acquired intelligence, localize new computation, and preserve the semantic contracts that make qualified intelligence reusable.
