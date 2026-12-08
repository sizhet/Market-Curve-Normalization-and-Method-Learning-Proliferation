# MCN-MLP-002 --- Seed Patterns and Joint Learning of CCC Curves and Generation Methods

*From provisional pattern families to growing normalization method dispatch*

  Document metadata   Value
  ------------------- ------------------------------------------------------
  Research program    MCN-MLP
  Document            MCN-MLP-002
  Version             v0.1.0
  Date                2026-12-08
  Status              Research proposal and candidate computational design
  Approach            Specification-first, MVP-oriented, evidence-driven

![Joint learning of CCC curves and generation methods](../figures/Fig-002-Joint-Learning-of-CCC-Curves-and-Generation-Methods.png)

## Abstract

This paper defines the original engineering problem of Market Curve Normalization and Method Learning Proliferation (MCN-MLP). Rather than prescribing a universal normalization transformation, it proposes learning a common structural representation and the reusable method that generates it jointly from provisional seed patterns. Problem 1A concerns a single seed group; Problem 1B extends the operation to a population of curves through differential grouping, qualification, method dispatch and incremental evolution. The central distinction is between a normalized observation, a group-level CCC Curve, and a method capable of generating or recognizing that representation under declared applicability conditions. The paper specifies candidate objectives, structural evidence, method contracts, grouping feedback, online boundaries and a small reproducible numerical example. It also identifies the residuals through which normalization method learning may trigger control, diagnostic and further method learning problems. No empirical superiority or market forecasting capability is claimed.

**Keywords:** seed patterns, CCC Curve, normalization method learning, structural alignment, differential tree, method dispatch, Two-Ways CCC, residual, growing intelligence.

## 1. Research motivation

Market observations differ in duration, amplitude, sampling density, local deformation and context. Some differences are incidental to a particular comparison; others distinguish economically or structurally different processes. Normalization is therefore not simply the removal of variation. It is the controlled selection of which differences may be removed, which must remain visible, and which cannot yet be classified.

A conventional pipeline fixes a transformation and subsequently searches for similar curves. MCN-MLP investigates a complementary pipeline in which the transformation, structural representation, family membership and applicability conditions may all evolve. The target is not a collection of normalized pictures but reusable normalization intelligence.

Three outputs must be distinguished:

-   A normalized observation is the transformed representation of one observed curve.
-   A CCC Curve is a qualified commonality representation of a group under a declared perspective.
-   A Generation Method is an executable or implementable description of how to obtain that representation, including framing, alignment, composition and qualification.

The term generation refers here to construction of a structural representation from observations. It does not imply generation of future market prices or identification of a causal market mechanism.

## 2. Observations, perspectives and seed patterns

Following [MCN-MLP-001](MCN-MLP-001-Overview-and-Research-Foundations.md), write an observation as

$$
C_i=(p_{i,1},\ldots,p_{i,n_i}),\qquad p_{i,j}=(x_{i,j},y_{i,j},z_{i,j}).
$$

The coordinate $x$ is ordered; $y$ is the observed value; $z$ contains context, provenance, uncertainty and optional event attributes. A perspective $P$ declares the comparison purpose, relevant features, admissible transformations, invariants and information availability boundary.

A Seed Pattern is a provisional hypothesis that a collection of curves shares a useful commonality under $P$. It is not a verified class merely because a practitioner or an LLM has named it. Seeds may originate from practitioner experience, synthetic transformations with known ground truth, numerical clustering, an existing CCC family, or residual-driven discovery by an SI or LLM-assisted process.

A seed record should contain positive candidates, explicit negative or ambiguous candidates, selection rationale, source references, perspective, observation cutoff and intended use. Negative candidates are particularly important: a transformation that makes every curve similar has not learned a useful normalization method.

Seed membership may be soft or unresolved. A curve can participate in multiple perspectives without implying that those perspectives are interchangeable. Within a single evaluation perspective, membership rules and any permitted overlap must be explicit.

## 3. Problem 1A: Joint learning within a seed group

Given $G=\{C_1,\ldots,C_m\}$ and perspective $P$, seek

$$
\mathcal L(G,P)=(C^*,M^*,Q^*,R^*).
$$

Here $C^*$ is the candidate CCC Curve, $M^*$ the reusable generation and normalization method, $Q^*$ its qualification record, and $R^*$ unresolved residuals and retained distinctions. Failure to find a qualified common representation is an admissible outcome. The system must not force every seed group to converge.

### 3.1 Individual transformation and group construction

Separate the per-observation transformation $N_\theta$ from the group construction operator $A_\phi$:

$$
C^*=A_\phi(N_{\theta_1}(C_1),\ldots,N_{\theta_m}(C_m)).
$$

The method must specify how individual parameters are estimated, not merely retain fitted parameters for the training curves. A new curve must be processed using a declared parameter estimation rule and information cutoff. The group operator may construct a medoid, a constrained prototype, a structural skeleton or a channel family. A fitted prototype alone is not a reusable method.

### 3.2 What constitutes a CCC Curve?

CCC denotes a structured representation of commonality under a comparison perspective. Candidate representations include a numerical prototype with dispersion, an ordered CCC segment sequence with relations and event anchors, a trajectory channel with admissible variation, or a parameterized family with explicit constraints. These are alternative representation choices, not automatically equivalent objects.

A useful CCC Curve retains support counts, uncertainty, member references, alignment mappings and unresolved distinctions. A prototype that cannot be traced back to supporting observations is insufficient for evidence-driven evolution. A channel representation may be preferable when legitimate variation cannot be compressed into a single curve without losing important structure.

### 3.3 Identifiability and representation ambiguity

Different transformation and aggregation pairs can produce similar CCC Curves. Conversely, one reusable method may produce several distinct CCC families. Joint learning is consequently not guaranteed to have a unique solution. The system should retain competing qualified methods when their applicability, cost or information preservation differs. A canonical frame or regularization may reduce ambiguity, but it is a design convention rather than proof of a unique natural market pattern.

## 4. Candidate objective and qualification

A candidate constrained objective is

$$
J=D_P+\lambda_1 L_{info}+\lambda_2 K_M+\lambda_3 S_M.
$$

$D_P$ measures within-family structural discrepancy, $L_{info}$ penalizes loss of declared relevant information, $K_M$ measures method complexity or execution cost, and $S_M$ measures instability under perturbation or held-out observations. Terms must be scaled consistently and weights fixed or selected using development data only. This is a proposed objective family, not a universal loss function.

Hard constraints may include monotonic coordinate mapping, event order, preservation of designated turning events, maximum deformation, provenance and causal availability. An objective improvement cannot compensate for violation of a hard constraint.

Two-Ways CCC provides a candidate qualification discipline: positive evidence tests whether intended commonality is preserved; negative evidence tests whether relevant differences, counterexamples and applicability boundaries remain distinguishable. A small within-group distance is insufficient if negative controls are also mapped into the same representation.

Qualification should evaluate held-out positive curves, held-out negative curves, sensitivity to sampling and noise, structural event preservation, transformation complexity and downstream task utility where relevant. Thresholds and evaluation perspectives must be recorded before final testing. A failed qualification produces evidence and a residual, not an accepted method.

## 5. Bottom-up structural expression and inter-curve learning

The proposed default offline organization begins with elementary CCC units. An interval may carry coordinate increment, value increment, slope, local slope change, direction, uncertainty and evidence references. Noise may require a small window rather than a single interval. The minimum granularity is itself a candidate control choice.

Homogeneous merge combines compatible units; heterogeneous composition constructs higher-order patterns from distinct but related units. Both operations must preserve child references and important event boundaries. Local compatibility does not guarantee global compatibility: chained merges can accumulate unacceptable drift. Composable summaries and explicit global constraints should therefore accompany the merge process.

The resulting multi-granularity CCC sequence is an intra-curve representation, not yet the solution to Problem 1A. Inter-curve learning must align corresponding structures across observations, possibly using variable-size blocks and different segment counts. Alignment may use metric distance, constrained dynamic programming, structural grammar or a combination of these. Unmatched events should remain residuals rather than be silently removed.

The candidate workflow is:

``` text
Raw seed curves + perspective
  -> initial X-Y framing
  -> elementary CCC construction
  -> bottom-up multi-granularity composition
  -> inter-curve alignment and candidate commonality
  -> candidate generation method
  -> positive and negative qualification
  -> retain / revise / split / abstain
```

Top-down correction is reserved for evidence that a higher-level structure requires reconsideration of a local boundary or framing choice. See Papers 003--008 for the planned detailed treatment.

## 6. Worked synthetic example: a qualified comparison, not a market result

Consider three equally spaced observations with five samples each. The perspective is shape under positive affine amplitude changes and uniform duration scaling; event order and turning structure are retained. The following data are invented for illustration.

  Curve   X coordinates   Y coordinates             Role
  ------- --------------- ------------------------- ------------------
  A       0, 1, 2, 3, 4   100, 104, 102, 106, 108   Seed
  B       0, 2, 4, 6, 8   50, 58, 54, 62, 66        Seed
  C       0, 1, 2, 3, 4   20, 24, 26, 22, 28        Negative control

For this offline example define $u=(x-x_0)/(x_{last}-x_0)$ and $v=(y-y_0)/(\max y-\min y)$, provided both denominators are positive. All three curves have normalized X coordinates 0, 0.25, 0.5, 0.75, 1.

  Curve   Normalized Y            Elementary direction sequence
  ------- ----------------------- -------------------------------
  A       0, 0.5, 0.25, 0.75, 1   +, −, +, +
  B       0, 0.5, 0.25, 0.75, 1   +, −, +, +
  C       0, 0.5, 0.75, 0.25, 1   +, +, −, +

A and B have identical normalized samples. Their arithmetic mean is the same sequence and is a candidate numerical CCC Curve. Homogeneous merge of the final two rising intervals yields a three-part structural skeleton: rise, pullback, recovery. C also has the same endpoints and range, but its turning events occur at different coordinates. Its root-mean-square discrepancy from the prototype is $\sqrt{0.5/5}\approx0.3162$.

A candidate method could require exact direction-sequence agreement and a normalized RMSE no greater than 0.1 for this noiseless toy case. A and B satisfy the rule; C does not. These thresholds are illustrative, not learned or validated. A held-out positive example, a larger negative set and noise perturbations are needed before qualification beyond this demonstration.

The transformation discards absolute amplitude and duration from the comparison, but the method record must preserve them. It also uses the complete observation range and final coordinate; it is not valid for online prefix decisions. A causal variant requires a different scale estimator and separate qualification. Constant curves and zero-duration observations require an explicit rejection or alternative method.

This example illustrates why a CCC Curve and its Generation Method must be retained together. The same prototype without the transformation contract, event constraints and negative evidence is not sufficient to reproduce the decision.

## 7. Method representation and lifecycle

A candidate Method Record should be structured enough to support dispatch, execution, diagnosis and evolution.

``` yaml
method_id: MN-SYN-001
version: 0.1.0-candidate
perspective: positive-affine-shape-offline
applicability:
  ordered_coordinates: true
  minimum_samples: 5
  positive_duration: true
  positive_value_range: true
  information_mode: offline_complete
calling_path:
  - relative_duration_framing
  - relative_range_framing
  - elementary_direction_encoding
  - aligned_prototype_comparison
qualification:
  status: candidate
  positive_evidence: [synthetic-A, synthetic-B]
  negative_evidence: [synthetic-C]
  held_out_validation: pending
preserve:
  - raw_observation_reference
  - duration
  - value_range
  - turning_event_order
residuals:
  - online_scale_estimation
  - noise_robustness
  - variable_sampling_alignment
```

This illustrative record is not the final normative schema. The planned SPEC-007 defines family and dispatch contracts. UTN-based identity, versioning, evidence references and explicit control dependencies should allow a method to be reproduced and compared with alternatives.

A candidate method may be proposed, tested, qualified for a limited scope, suspended, revised, branched or retired. Qualification is conditional on perspective, data regime, method version and evaluation protocol. A revision must not silently inherit evidence that no longer applies.

## 8. Problem 1B: Population-level differential organization

Given a population of curves, the main problem is to learn an Overall Market Curves Normalization Methods Dispatch Tree. Initial grouping may use inexpensive numerical descriptors or practitioner seeds. Problem 1A is then applied to provisional groups. The resulting commonality and method residuals inform regrouping.

Grouping and normalization are mutually dependent. A method learned from a poor group may erase meaningful differences; a group formed under a poor method may exclude legitimate members. The system therefore alternates candidate grouping, method learning and qualification rather than treating either as permanently fixed.

Candidate operations include retaining a qualified group, splitting a group with systematic residuals, merging groups whose commonality and method compatibility are jointly qualified, revising a method without changing membership, or leaving observations unresolved. A merge must be tested against both original families and negative controls. A split should be supported by reproducible differences rather than arbitrary threshold noise.

A practical initial algorithm is:

``` text
Initialize provisional groups using cheap descriptors and seed evidence.
For each group within the computation budget:
    learn candidate CCC and method using Problem 1A
    qualify on independent evidence
    record unresolved members and residuals
    propose bounded merge, split or method revision if justified
    evaluate the proposal against the current qualified baseline
    commit only qualified deltas; otherwise retain baseline or abstain
Index qualified families and methods for dispatch.
```

Termination may be based on a fixed budget, lack of qualified improvement, stable assignments or an explicit unresolved status. No global convergence guarantee is asserted. Candidate search can be expensive, and local improvement may not discover a globally preferable organization.

## 9. Dual differential organization and method dispatch

The CCC Curve Differential Tree organizes what structural commonalities have been learned. The Normalization Method Dispatch Tree organizes how they can be generated or recognized, under what conditions and with what evidence. They should not be forced into a one-to-one correspondence.

  ------------------------------------------------------------------------------------------------------------------------
  Organization            Typical node content                                            Primary question
  ----------------------- --------------------------------------------------------------- --------------------------------
  CCC Curve family        Shared structure, residual distinctions, support, perspective   What is common?

  Method family           Shared procedure, applicability, control deltas, evidence       How can it be computed?

  Cross-reference         Family-method compatibility, version and qualification          Which method is suitable here?
  ------------------------------------------------------------------------------------------------------------------------

Parent nodes may retain shared structure or shared method constraints; children express qualified distinctions or deltas. A tree is a useful dispatch view, but reusable components and multiple perspectives may require a graph underneath. Cross-links should be explicit and versioned rather than duplicated as independent knowledge.

For a new curve, dispatch first evaluates cheap applicability conditions and coarse structural evidence, then invokes more expensive candidate methods only where necessary. Multiple candidates may remain active. The result may be a qualified family assignment, a set of plausible families, a new candidate branch or abstention. A confidence score is not a calibrated probability unless calibration has been established.

## 10. Offline construction and online growth

Offline learning can use complete historical curves, bottom-up construction and batch regrouping. Online operation receives a new point or prefix without access to future observations. Two distinct update processes are relevant: extension of the current curve's local composition structure, and insertion or revision of knowledge in an existing family or method tree.

The former may use local bottom-up composition at the active tail. The latter normally begins with top-down localization in existing knowledge, followed by in-situ qualification and bottom-up propagation of affected summaries. Historical evidence and versioned methods should remain available. Rebuilding the entire tree is not the default, but broader reorganization may be necessary when local updates fail qualification.

Prefix normalization must not use final duration, future extrema or future event anchors. Chronological splits and information cutoffs are required for market experiments. Overlapping windows should be separated or otherwise controlled to avoid leakage between development and evaluation. Normalization quality alone does not establish forecasting or trading utility; any downstream evaluation requires independent testing and realistic costs.

## 11. Control, diagnosis and further method learning

The candidate pipeline exposes many settings: framing choice, elementary granularity, merge tolerance, event preservation, alignment flexibility, representation type, dispatch budget and qualification criteria. Independent search over all settings may be inefficient. Control CCC and hierarchical settings organization are proposed to express reusable, constrained control profiles. Their benefits require comparison with ordinary configuration search.

When normalization fails, the observed residual may arise from framing, segmentation, alignment, grouping, control interaction or a missing method. Internal RDI proposes localizing candidate causes through execution evidence and controlled delta experiments. Localization is not causal proof. CDE-style reversible modification and regression testing can support revision or branching while preserving previously qualified intelligence.

A failure to preserve a turning event, for example, may trigger a new learning problem concerning merge control. If a qualified control method subsequently improves other normalization tasks, it becomes a candidate example of method learning reinforcement. This connection motivates Papers 010--017, but the present paper does not establish autonomous proliferation.

LLMs may propose seed patterns, structural sentences, alternative methods and diagnostic hypotheses. Numerical execution, independent evidence and explicit qualification remain necessary. A deterministic baseline should be retained so that the incremental contribution of LLM assistance can be measured.

## 12. MVP and evaluation design

The initial MVP should be deliberately small: known synthetic transformations, a few positive and negative pattern families, a deterministic elementary CCC implementation, bounded candidate transformations, explicit evidence records and a simple method dispatch index. Real historical data can be introduced after the synthetic contracts are reproducible.

  ----------------------------------------------------------------------------------------------------------------------
  Stage                   Deliverable                                Evaluation focus
  ----------------------- ------------------------------------------ ---------------------------------------------------
  A                       Synthetic seed groups and fixed baseline   Known transformation recovery, negative rejection

  B                       Candidate framing and CCC representation   Event preservation, information loss

  C                       Joint group and method learning            Held-out family assignment, method reuse

  D                       Differential grouping and dispatch         Merge/split quality, candidate execution cost

  E                       Causal prefix and incremental updates      Leakage checks, update cost, stability

  F                       Control and diagnostic extensions          Local repair cost, regression, reusable methods
  ----------------------------------------------------------------------------------------------------------------------

Baselines should include min-max or z-score normalization with resampling, constrained DTW, simple piecewise representation and fixed-rule grouping. Spectral features may serve as an additional perspective. Comparisons should use identical data partitions, information constraints and evaluation budgets. Report failed cases, runtime, memory, event preservation, negative rejection and held-out structural discrepancy. Ablations should isolate the contribution of learned framing, bottom-up representation, joint learning and dispatch.

The primary test is not whether the proposed method produces an attractive prototype, but whether it produces a reproducible, qualified representation and a reusable method with declared boundaries. No experiments have been executed for this paper; the synthetic arithmetic is illustrative and the validation program is proposed.

## 13. Research hypotheses and open residuals

This paper primarily supports C1 and H05 of the overview, with dependencies on H01--H04. The joint-learning hypothesis predicts that learning the representation and its generation method together can improve reuse or held-out structural qualification relative to fixed normalization under comparable resources. A null or negative result must be retained if the joint method adds cost without improving these outcomes.

Open residuals include representation identifiability, perspective selection, seed bias, minimum useful granularity, alignment ambiguity, nonstationary market regimes, computational scaling and online causal qualification. It is also unresolved how much grouping should be learned jointly versus initialized by conventional clustering. These are research opportunities, not reasons to declare the architecture complete.

## 14. Repository connections and relay

The following planned documents provide complementary responsibilities:

-   [MCN-MLP-003 --- X-Y Framing Alignment and Information Preservation](MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md)
-   [MCN-MLP-004 --- CCC-Encoded Curve Segments and Structural Sentences](MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
-   [MCN-MLP-007 --- Multi-Granularity CCC Sequences and Inter-Curve Learning](MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md)
-   [MCN-MLP-009 --- Differential Organization and Normalization Method Dispatch](MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md)
-   [SPEC-007 --- CCC Curve Family and Method Dispatch Schema](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
-   [EX-001 --- Synthetic Seed Pattern Normalization Lab](../examples/EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md)
-   [EX-007 --- Growing Normalization Method Dispatch Lab](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md)

The broader research dependencies are MI-SESI for market application, TCI for trajectory channels, MSCWEA and CICWE for CCC encoding, LMSI for structural language, DGML-IFL for growing method learning, and RDI and CDE for localized diagnosis and evolution. These are conceptual research dependencies; their integration is not asserted to be implemented. A systematic related-work review and empirical comparison remain pending.

## 15. Conclusion

The fundamental object of normalization method learning is not a normalized curve in isolation. It is a qualified relationship among observations, a comparison perspective, a common structural representation, a reusable generation method and the evidence that defines their applicability.

Problem 1A learns this relationship within a provisional seed group. Problem 1B organizes and evolves such relationships across a population. The two problems form a feedback system in which grouping informs method learning and method learning informs grouping.

A useful normalization system must know not only which differences it can remove, but which differences it must preserve and which differences require further learning. The resulting residuals provide a concrete engineering entry point for growing control intelligence, diagnostic intelligence and the broader hypothesis of method learning proliferation.

**Learn the commonality, learn the method that produces it, preserve the evidence, and let unresolved distinctions guide the next learning step.**
