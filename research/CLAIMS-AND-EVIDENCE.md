# Claims and Evidence

## Market Curve Normalization and Method Learning Proliferation (MCN-MLP)

**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Research evidence ledger; specification-first, finite synthetic validation  
**Scope:** Papers, specifications, examples, extensions and prospective research

![MCN-MLP research overview](../figures/Fig-001-MCN-MLP-Research-Overview.png)

## 1. Purpose and evidence policy

This ledger separates the proposed architecture from what has actually been demonstrated. The program begins with market curve normalization and extends toward endogenous method learning proliferation, internal diagnosis, structural completion and learning capability reinforcement. A successful finite reference experiment is not evidence of general autonomous learning, market profitability or artificial superintelligence (ASI).

The eight canonical claims C1–C8 and twelve hypotheses H01–H12 retain their identities from the overview paper. Subclaims below refine their evidence boundaries rather than replace them. A specification defines a proposed contract; it does not establish implementation conformance. A diagram communicates a design; it does not establish a causal mechanism.

## 2. Evidence classification

| Code | Evidence class | Interpretation |
|---|---|---|
| M | Mathematical | Conditional derivation or exact finite calculation under stated assumptions |
| S | Synthetic computational | Executable authored fixtures; finite behavioral evidence |
| P | Protocol simulation | Authored proposals, rules or qualification flags; interface behavior only |
| Q | Qualitative | Retrospective research observation, not controlled causal evidence |
| A | Architectural | Proposed representation, interface or integration |
| H | Hypothesis | Empirical proposition awaiting suitable evaluation |
| X | Counterexample | Evidence against a stronger or unrestricted proposition |

These codes are categories, not an ordinal score. Multiple codes may apply. A claim can have a supported narrow subclaim and an unresolved general hypothesis. A missing observation is not negative evidence. A failed test must not be erased by changing the acceptance criterion after observing its result.

## 3. Canonical claim ledger

| ID | Canonical claim | Evidence | Narrow supported result | Examples | Hypotheses | Open boundary |
|---|---|---|---|---|---|---|
| C1 | Joint learning of CCC Curves and generation methods | M/S/A | Fixed candidate transformations recover authored common curves; shape and domain counterexamples remain. | [EX-001](../examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md), [EX-002](../examples/EX-002-Independent-X-Y-Framing-Lab.md), [EX-005](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md), [EX-007](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md) | H01 H02 H05 | Learned method discovery and held-out population advantage remain untested. |
| C2 | Elementary CCC and bottom-up multi-granularity composition | M/S/X/A | Whole-support checks reject pairwise chaining; dynamic programming provides a finite minimum-block baseline. | [EX-003](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md), [EX-004](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md), [EX-005](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md) | H02 H03 | No general efficiency or optimality claim for greedy composition. |
| C3 | Offline bottom-up and online top-down growth with delta propagation | S/A | Fixed-frame append replay agrees with deterministic rebuild on authored fixtures. | [EX-006](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md) | H04 | Arbitrary corrections, cross-plane atomicity and update speed are not established. |
| C4 | Control CCC, hierarchical settings and control closure | M/S/A | Scoped settings preserve protected behavior; finite constraint filtering retains exact feasible pairs. | [EX-008](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md), [EX-009](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md) | H06 H07 | Autonomous scope discovery and superiority to mature configuration tools remain open. |
| C5 | Internal RDI and diagnostic method learning | S/P/A | Injected faults distinguish numerical error, acceptance error, stale data and genuine difference. | [EX-010](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md), [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md) | H08 | Unknown and interacting faults and learned diagnostic selection remain open. |
| C6 | RDI-guided localized CDE evolution | S/A | Scoped family branching preserves authored protected cases; immutable snapshots demonstrate logical preservation. | [EX-011](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md) | H09 | No persistent transactional CDE, general impact completeness or lifecycle advantage established. |
| C7 | Endogenous method learning proliferation and reinforcement | P/S/Q/H | Finite trigger admission, deduplication and authored classifier reuse demonstrated; qualitative research case motivates hypothesis. | [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md), [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md) | H10 H11 | Autonomous discovery and independent learning capability reinforcement not established. |
| C8 | LLMs as potential pioneers of implicit proliferation | P/Q/H | Mock proposal receiver and feedback interfaces demonstrate feasibility of integration. | [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md) | H12 | No live LLM experiment, parameter change or internal neural mechanism established. |

## 4. Mathematical and structural evidence

### 4.1 Framing and preservation (C1)

For a positive baseline b and duration T > 0, the declared transformation u=(x-x0)/T, v=(y-b)/b has inverse x=x0+Tu, y=b(1+v) on its domain when fitted state is retained. This supports conditional reconstruction of sampled coordinates, not preservation of every semantic attribute under arbitrary alignment or compression. A zero baseline is outside this relative method's contract. Duration normalization can alter all earlier normalized coordinates after an append. A causal frozen horizon is a different contract from retrospective endpoint framing.

### 4.2 Composition and counterexamples (C2)

For consecutive unit-duration slopes 1, 1.2, 1.4, adjacent pairs have spread 0.2 but the full interval has spread 0.4. A tolerance of 0.25 therefore cannot justify a transitive merge. The full endpoint-chord residual is 0.2, versus 0.1 for either adjacent pair. Whole-support qualification is necessary for this merge rule.

For slopes 1, 1.2, 1.3, 1.5, minimum-spread greedy composition yields three blocks while a feasible two-block partition exists. The finite dynamic programming recurrence F(b)=min[F(a)+1] over qualified intervals [a,b) minimizes block count under fixed interval predicates; it does not minimize arbitrary computational or semantic objectives.

For a shared metric and support, approximation errors eA and eB bound the true distance d by max(0,d_coarse-eA-eB) <= d <= d_coarse+eA+eB. Coarse screening is conclusive only when these bounds justify a decision. Otherwise refine or abstain.

### 4.3 Locality and control (C3–C6)

The append-only greedy frontier can be maintained by extending its last block or adding a singleton under fixed frame, fixed controls and fixed prefix. Induction over appends gives equivalence to that particular left-to-right replay, not to every construction policy. Raw-data locality does not imply derived-data locality.

For a declared dependency graph G and changed set W, W union Reachable_G(W) is a conservative impact set only to the extent that dependencies are complete. Unknown dependencies require expansion or deferral. A local change is not automatically cheaper or safer than reconstruction.

Finite constraint filtering removes only assignments failing declared predicates. It preserves the feasible set by construction if predicates are evaluated correctly and completely. It does not establish task qualification, solver scalability or an execution-time reduction.

## 5. Computational evidence register

All 14 example Python blocks and nine extension Python blocks were extracted and rerun individually with the available Python interpreter on 2026-12-08. All 23 processes exited successfully. This is a local reference-code replay, not a clean-room replication, full repository integration test or security audit. EXT-001 contains no Python block. The appendix records source and code hashes to identify the replayed inputs.

| Experiment | Replayed result | Limitation |
|---|---|---|
| [EX-001](../examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md) | A/B/D residual 0; C 0.01; E domain abstention. | Fixed candidates and synthetic seed patterns, not learned formulas. |
| [EX-002](../examples/EX-002-Independent-X-Y-Framing-Lab.md) | 12 framing combinations; F residual 0.01, G 0.04 under X2/Y2. | Conditional reconstruction; no statistical market sample. |
| [EX-003](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md) | H homogeneous; T/C/R heterogeneous; chaining rejected. | Fixed merge predicates and authored sequences. |
| [EX-004](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md) | Minimum-spread greedy 3 blocks versus optimum 2 on S. | Counterexample, not a speed benchmark. |
| [EX-005](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md) | F passes endpoint and midpoint screens but fails union-knot comparison at 0.01. | Shared piecewise-linear support; no universal alignment guarantee. |
| [EX-006](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md) | Append frontiers match replay; correction conservatively rebuilt. | No measured asymptotic speedup. |
| [EX-007](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md) | Absolute E abstains before registry extension and dispatches afterward; C/G family fail. | Method applicability distinct from family membership. |
| [EX-008](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md) | Precision qualification and held-out errors each 1 to 0; protected errors 0. | Authored labels and fixed scope; not autonomous settings discovery. |
| [EX-009](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md) | 15 to 12 to 8 to 7 feasible pairs; selected (0.20,0.10). | 53.33% candidate reduction; not wall-clock improvement. |
| [EX-010](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md) | Wrong anchor repaired; stale source corrected; missing trace unknown. | Injected faults and trusted trace; not general causal diagnosis. |
| [EX-011](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md) | Global replacement 3 protected regressions; scoped branch 0; midpoint ambiguous. | Finite family fixtures; no production CDE. |
| [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md) | 3 admitted children; D@1 4/4 qualification and 10/10 reuse; proxy 30 to 20. | Authored classifier and proxy; no independent L4 reinforcement. |
| [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md) | 3 admitted, budget exhausted; D@1 4/4 qualification and 4/4 later reuse. | Mock LLM proposals; no live model call. |
| [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md) | Families 1 to 2, methods 1 to 2, zero protected regressions; D@1 later reuse 1/1. | Integrated finite fixture, not production system. |

### 5.1 Extension evidence

| Extension | Replayed result or status | Boundary |
|---|---|---|
| [EXT-001](../extensions/EXT-001-From-Market-Curves-to-General-Trajectory-Normalization.md) | Conceptual trajectory relay | No executable block |
| [EXT-002](../extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md) | Chaining and greedy counterexamples | FEM inspiration, not mathematical equivalence |
| [EXT-003](../extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md) | Scoped errors reduced; closure 15 to 7 | Reuses authored control fixtures |
| [EXT-004](../extensions/EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md) | Injected diagnostic cases replayed | No autonomous diagnostic learning |
| [EXT-005](../extensions/EXT-005-Missing-Intelligence-and-Structural-Completion.md) | Registry 1 to 2; qualification and held-out 1/1; regressions 0/3 | Authored candidate, finite registry |
| [EXT-006](../extensions/EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md) | Cohort ratios 3 and 2/3; classifier 4/4 | Authored cohorts, not stochastic process estimation |
| [EXT-007](../extensions/EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md) | Three admitted proposals; D@1 4/4 and reuse 4/4 | Mock proposer |
| [EXT-008](../extensions/EXT-008-Bidirectional-Distillation-of-Proliferation-Intelligence.md) | Qualification and reuse 4/4; authored proposal count 2 to 1 | Not a measured LLM effect |
| [EXT-009](../extensions/EXT-009-Human-AI-Collective-Method-Learning-Proliferation.md) | Three distinct admissions, budget exhausted | Synthetic human and AI proposals; qualitative case separate |
| [EXT-010](../extensions/EXT-010-Controlled-Intelligence-Proliferation-and-ASI-Research.md) | Three admissions; registry R@1 plus D@1 | Simulated qualification flags; not autonomous acquisition |

## 6. Negative evidence and non-equivalences

| Observation | Stronger claim that must not be made |
|---|---|
| Endpoint framing hides amplitude or timing differences | All normalized matches preserve all original information |
| Pairwise merges pass but full-support merge fails | Similarity is transitive under threshold tests |
| Greedy schedule yields extra blocks | Greedy composition is universally optimal |
| Coarse screen misses an interior deviation | Coarse agreement qualifies full-resolution membership |
| Correct stale-source replay increases residual from 0 to 0.01 | Smaller residual always means better intelligence |
| Relaxing tolerance changes acceptance without changing residual | Acceptance improvement proves method improvement |
| Relative method abstains at zero baseline | System should silently switch perspective |
| New family overlaps old family at midpoint | A unique family must always be returned |
| Duplicate proposal linked to existing problem | Every proposal counts as new learning |
| Mock feedback reduces authored proposal count | Real LLM learning capability improved |

These counterexamples are valuable evidence, not defects to conceal. Preserve the original fixture, contract, output and interpretation when revising the architecture.

## 7. Proliferation evidence ladder

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

| Level | Required evidence | v0.1.0 status |
|---|---|---|
| L1 | Distinct actionable endogenous learning problem, evidence-linked admission | Protocol demonstrated with authored proposals; autonomous generation open |
| L2 | Independently qualified reusable method | Authored D@1 and A@1 pass finite synthetic fixtures; autonomous acquisition open |
| L3 | Actual later invocation within qualified scope | Finite reference invocations demonstrated |
| L4 | Independent matched comparison of subsequent learning ability | Not established; proxy costs and scripted feedback are insufficient |

The cohort ratio k_ML = distinct admitted endogenous child problems / processed parent problems is defined only for a nonempty processed cohort with declared attribution and observation horizon. Shared children count once. The finite ratios 3 and 2/3 do not estimate a stationary reproduction parameter. Classical branching-process expectations require assumptions not established here. More problems, more methods and more intelligence are not interchangeable quantities.

Lifecycle value N(Cb-Cr-Cm)-Ca is a conditional accounting model. For acquisition cost 25, baseline cost 30, reuse cost 20 and maintenance 2, break-even occurs at batch 4. These are illustrative units, not measured performance. Include failed trials, qualification, storage, retrieval and retirement costs in future comparisons.

## 8. Hypothesis-to-evidence matrix

| ID | Primary test | Required comparator | Present status |
|---|---|---|---|
| H01 | Structural recovery and information loss under admissible transforms | Fixed min-max, z-score, resampling | Finite framing evidence; comparative generalization open |
| H02 | Alignment accuracy at matched support and budget | Numerical features, DTW, piecewise representations | Finite counterexamples; comparative benefit open |
| H03 | Construction cost at comparable fidelity | Top-down segmentation, DP, established change-point methods | Composition correctness fixtures; cost claim open |
| H04 | Update cost and agreement with rebuild | Full deterministic reconstruction | Append agreement demonstrated; cost and general updates open |
| H05 | Held-out reuse and abstention | Fixed normalization pipeline | Finite dispatch; population benefit open |
| H06 | Unsuccessful settings trials and protected quality | Hierarchical config, grid/random/constrained search | Scoped fixture; general trial reduction open |
| H07 | Feasible-set recall and infeasible candidate reduction | Exhaustive enumeration and constraint-first search | Exact finite grid verified; scalability open |
| H08 | Localization accuracy and calibrated abstention | Trace-only, fixed rules, dependency debugging | Injected fault fixtures; general diagnosis open |
| H09 | Change cost and protected regression | Global revision, rebuild, established versioned updates | Finite branching evidence; lifecycle advantage open |
| H10 | Distinct evidence-dependent learning problems | Fixed decomposition and residual rules | Authored admission only; autonomous discovery open |
| H11 | Subsequent learning success, cost and quality | Matched no-reuse and direct-rule baselines | Not established |
| H12 | Useful triggers, qualification and reuse | Frozen LLM, rules, matched receiver and persistence ablations | Mock receiver only; live comparison open |

## 9. Prospective validation protocol

Freeze task definitions, evidence cutoffs, candidate budgets, protected cases, scoring rules and stopping conditions before evaluation. Separate proposal, qualification and held-out fixtures. Authored fixtures may be distinct without being statistically independent. Repeated variants of a single curve or research session must not be treated as independent samples. Report uncertainty across independent task groups and retain failures and abstentions.

For market data, use chronological splits, availability-time cutoffs, point-in-time universe membership, corporate-action policies and causal transformations. Fit normalization only on authorized evidence. No trading claim follows from curve alignment; a separate evaluation would need execution costs, slippage, risk and out-of-sample performance.

For LLM experiments, compare fixed decomposition, residual rules, frozen LLM, LLM with SI and rules with the same SI receiver. Match tools, evidence and resource limits; reset persistence in a separate ablation. Record model version, prompts, outputs and tool calls, not inaccessible private reasoning. Evaluate independent subsequent tasks rather than rewarding proposal count. Distinguish context adaptation, external persistent learning and parameter training.

For human–AI experiments, use matched tasks, participant experience, randomized or counterbalanced order where feasible, blinded outcome scoring and consent for recorded material. A retrospective discussion is qualitative evidence only.

## 10. Qualification and governance

Every candidate method needs a declared applicability contract, positive evidence, counterexamples, protected regression checks and authority. Use Two-Ways CCC qualification as a proposed framework for forward support and reverse challenge. Candidate status does not authorize production use. Unknown mandatory evidence blocks publication or causes abstention. CDE changes must preserve provenance and evaluate dependency impact; logical rollback does not undo external effects.

External meta-control fixes resource ceilings, authority, independent evaluation and termination. Learned control methods cannot grant themselves permission to bypass these gates. Simulated flags are evidence of gate logic only, not of the validity of the methods passing the gate. No unrestricted recursive self-improvement is required for the MVP.

## 11. Evidence record schema

A minimal record (illustrative YAML, not a persistent implementation):

```yaml
claim_id: C7
hypothesis_id: H10
evidence_id: EX-013-admission-v0.1.0
evidence_class: P
source: examples/EX-013-LLM-Implicit-Proliferation-Lab.md
status: finite_protocol_replayed
scope: authored_mock_proposals
observed:
  admitted: 3
  processed_parents: 1
  remaining_budget: 0
limitations:
  - no_live_llm
  - no_autonomous_problem_discovery
  - no_L4_reinforcement_evidence
next_test: matched_live_proposer_comparison
```

Record source version, hash, runtime, data provenance, evaluation contract, result, contrary evidence, limitations, reviewer and supersession history. Never silently upgrade a claim when only its specification changes.

## 12. Research relay and release boundary

The structural claims registry should track individual propositions and dependencies; the testable hypotheses file should define prospective experiments; proliferation metrics should define cohort and lifecycle accounting; the roadmap should prioritize bounded engineering validation. This ledger is the evidence interpretation layer connecting them.

Related work and scientific novelty require a systematic literature review. Acquisition novelty within the current system is not scientific novelty. The FEM and branching-process analogies are research inspiration, not equivalence proofs. The ASI extension is a research horizon, not an achieved capability or a predicted inevitable trajectory.

The strongest release-level statement is that MCN-MLP proposes a coherent specification-first architecture and supplies executable finite synthetic examples of several constituent operations. The general claims about autonomous method discovery, learning reinforcement, market utility and cross-domain advancement remain open.

## Appendix A. Local replay provenance

Each row identifies the exact Markdown bytes and extracted Python block used in the local replay. Hashes are SHA-256; rerun after any source change. The replay was performed with normal Python execution (assertions enabled), one subprocess per block. The interpreter version is recorded below. No external API was called. Figures and repository-wide relative links have not been validated in this replay.

Interpreter: Python 3.13.5.

| Source | Markdown SHA-256 | Python block SHA-256 | Exit |
|---|---|---|---|
| [EX-001](../examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md) | `e71595a5b791ef2ea26ebd3fbe95db69c1184099abe42665a677497b900b8875` | `1c132f583fe0d3510407d75ee9dd220794da8bc8dfc26c74444ca64d338ec771` | 0 |
| [EX-002](../examples/EX-002-Independent-X-Y-Framing-Lab.md) | `098f78c284188c880ce21a9ec78db4e82ae28e9aeed39c8d82e597235a169424` | `5e6dc20404e74d854248bc4f592e77dfab6c272bbd59590ff7aed169a4feb5ec` | 0 |
| [EX-003](../examples/EX-003-Elementary-CCC-Bottom-Up-Composition-Lab.md) | `692505cc8ce914ea874a79dec1f0dc1b345d5f3ee24f6d45572454127953c64e` | `8ebb68da4a4734eb086a5cd1bb34d4be801648b4cc3b639d3fccf76135338b98` | 0 |
| [EX-004](../examples/EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md) | `7fa74b5735140daf561f94e8789911a915816c4330528d2879e8f2089ab60d59` | `d698729cb446c247939ab23ca4571a7cbe34488d4f4b28b1fff652a3f460e9b4` | 0 |
| [EX-005](../examples/EX-005-Multi-Granularity-Inter-Curve-Alignment-Lab.md) | `14884709d136e67ecad0f122b51fb5baf64671631b13463e040053cec53c5bdf` | `fdf97d79181d3fe77e6daee121b7457d15d086f10b14364c46c54461fe9789b2` | 0 |
| [EX-006](../examples/EX-006-Offline-to-Online-Differential-Tree-Growth-Lab.md) | `24a97ab4e2e56ec9a1174e95e791f3232c91bb45504477a68e2dfc8221f79055` | `e21871af7982348674594c7a39725cd6d6561d4d89fbe4117293e73308ed69e4` | 0 |
| [EX-007](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md) | `feec0d22d9d35d7ba528adc8bf69e0aa3eae0bc5f6ace32a4d8a4e84b14c07bd` | `7ddb2297eb356bfa1d00932a3bc95dc8dd45239a8976abf8dab424840b9c3b2b` | 0 |
| [EX-008](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md) | `020f1137d5fde2debad0063b5708baed582c80eb5cbc71f93abc8c12bf2ba830` | `b0cc13483da7062e5413e2835ee5a13e88fcdbba01c5ae1bc6ee354f5579e535` | 0 |
| [EX-009](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md) | `21cb11c7dd4d5f75bc6acd251edd998037cdab87b5f28efc65b0cfca7794af12` | `11efaec7a5186451e69dbb1b3ca0afff486d8da878acc630d34f9d5304880535` | 0 |
| [EX-010](../examples/EX-010-Internal-RDI-Fault-Localization-Lab.md) | `025c0b77f262326daaf21c83457655719ffde4638a0166ff66705d20ba675314` | `e81dd34fdabb046b78b566ed2d6ec9fb1f76508937625fb8b5b56425c373edfa` | 0 |
| [EX-011](../examples/EX-011-Localized-Revision-and-Method-Branching-Lab.md) | `2dec155b289e5092374e55e8eccbfaeac65c3b8801a281a12d5c05a675075174` | `3786f5ca57b3eeab3a033bc56171a0451f4a8485102ea20fea16049d8e81b044` | 0 |
| [EX-012](../examples/EX-012-Method-Learning-Proliferation-Lab.md) | `8b4801005b48e7c9d4bbab6eca6e62905a4cc14f0d76854523a21ce8951a914d` | `40cc4be3990a604268d433c13029f2f41b351338d718dfee2bcd26ed2c243362` | 0 |
| [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md) | `c5defca0a2e07acf441734f97303d0d6bb6f46e10b3b836dc60e523daf3ed95a` | `c56d9d9a4f002fc1dbd0187174c816b0c1a6260f5fef7f420e4b1a151fab2e1b` | 0 |
| [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md) | `a450b14e4b93e0ecb8f444e6c55e91c64bdd6a3942757879b4d22bb10af8be53` | `15342bcdd21067660228db1b5dd5db28d25e56f2f1bbbde331a8fd7489231451` | 0 |
| [EXT-002](../extensions/EXT-002-Finite-Element-Inspiration-and-Compositional-Intelligence.md) | `6817766838e7d27a253920657773c0d12c448ab382e89cc729229cc8a9f74570` | `fdc2d7ccc310b0f0184fbccbebb84e33aa7302fe48808956f1e30d94ed7e1383` | 0 |
| [EXT-003](../extensions/EXT-003-Multi-Plane-Control-Intelligence-and-Settings-Ecology.md) | `ac56915de3ff4bb3136db87738f168a70e3b7218357dc2eef87221690bd490bd` | `a1ec5edf3b687333df2463a7aee22ef07628d5318dc2ecc437a90483ab82d684` | 0 |
| [EXT-004](../extensions/EXT-004-RDI-as-a-General-Intelligence-System-Diagnostic-Mechanism.md) | `f612a6608c7ad5c4562e8c1ac9dcae6b2b7998b30b09df06e121dad592594e1c` | `5e26a7e372d9ac7f7ffb4adb0dd087b27409093b578e13f155a856c516240dd3` | 0 |
| [EXT-005](../extensions/EXT-005-Missing-Intelligence-and-Structural-Completion.md) | `56e32816c5ce05c07850df00063653f914a110ba8efcab8a2af7a67f7820f411` | `bbb23e7b2e78c89f2606a16d047aa38b34162c01c47f77949e80378f5abd4e78` | 0 |
| [EXT-006](../extensions/EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md) | `819b8fde6e5af6e0ace34aea38f54d136e5686481a68dcec01d5d0d4c7a1ac21` | `e200b45e5f2dec1d459c35989e8eef82ee8841f5dc90324a12b75f8158b54894` | 0 |
| [EXT-007](../extensions/EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md) | `311212b5967827e2df77d8d961f8715a15ba4cda99c86c1a75aa76257939ca87` | `43c801454c1ead9245ad72d350d6f6d33df6ebf51717928382dc10fb333f938d` | 0 |
| [EXT-008](../extensions/EXT-008-Bidirectional-Distillation-of-Proliferation-Intelligence.md) | `a4045cac59ce212aae8ee5cafb05d0658c627819267a5a821045c2fc2ba584b0` | `12f054ad5e90b0e250402941b171a7bde3d44fedd79625e0decf82229d5b62ce` | 0 |
| [EXT-009](../extensions/EXT-009-Human-AI-Collective-Method-Learning-Proliferation.md) | `c0269570ef8a19fd40eda86c0eaaa6f5db064414882e3b2e0e38eedda3f9ce26` | `b6ab70f48f9e73b16fcc35ba65c8af2457838b322a2d32293718f9978f8bfdd7` | 0 |
| [EXT-010](../extensions/EXT-010-Controlled-Intelligence-Proliferation-and-ASI-Research.md) | `1bc40a786267214786701c22a44d48fdff6a36f8ba1f8a243f45071ef89ae1ca` | `7cda636cf7cba459f5168a0e7cc47da74af76e48f87bf0be3e3456955a9edd34` | 0 |

---

**Research principle:** Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence. Let evidence, not architectural ambition, determine the strength of every claim.
