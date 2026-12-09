# MCN-MLP-003 — X-Y Framing Alignment and Information Preservation

**Market Curve Normalization and Method Learning Proliferation (MCN-MLP)**  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research proposal and specification-oriented design; empirical validation pending.

![Independent X-Y Framing and Information Preservation](../figures/Fig-003-Independent-X-Y-Framing-and-Information-Preservation.png)

## Abstract

Market curves cannot be meaningfully compared merely because they have been resampled to the same length or scaled to the same numerical range. Their horizontal and vertical coordinates express different observational conditions, temporal structures, amplitudes, and potentially consequential market events. This paper proposes X-Y Framing Alignment as a learnable structural operation rather than a fixed preprocessing convention. X framing determines the progression coordinate under which observations are compared; Y framing determines the value coordinate and associated metric perspective. The two operations are separately representable and searchable but require joint qualification because transformations alter derivatives, event relationships, and downstream composition decisions. A framing method must preserve access to original observations, disclose information losses, respect causal availability, and retain distinctions relevant to its intended application. The proposed architecture integrates CCC-encoded structural sentences, bottom-up composition, Two-Ways CCC qualification, Control CCC, internal Residual and Directional Intelligence (RDI), and reversible method evolution. A synthetic example and a staged validation protocol establish an engineering entry point without claiming market predictability or demonstrated performance.

**Keywords:** X-Y framing, market curves, CCC encoding, normalization method learning, information preservation, structural alignment, causal availability, Control CCC, RDI.

## 1. Research position

The seed-group problem defined in [MCN-MLP-002](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md) asks for both a common structural curve and a reusable method that produces it. Framing is a prerequisite for meaningful comparison, but a provisional frame is not evidence of structural equivalence.

A frame answers two distinct questions:

- **X:** Under what progression coordinate should observations be compared?
- **Y:** Under what value representation should their differences be measured?

The appropriate answer depends on the perspective, task, available evidence, and operational mode. A shape retrieval task may intentionally suppress duration and amplitude; a market impact study may need both. There is no universal normalization that is optimal for all downstream tasks.

This paper develops C1 and the proposed H01 from [the research overview](MCN-MLP-001-Overview-and-Research-Foundations.md). Its primary claim is architectural: framing should be represented as a method with explicit applicability, controls, evidence, and residuals. Its performance advantage remains a hypothesis.

## 2. Observation, frame, and transformation

Let a curve be an ordered observation sequence

$$
C=(p_0,\ldots,p_n),\qquad p_i=(t_i,y_i,z_i),
$$

where $t_i$ is the observation coordinate, $y_i$ the measured value, and $z_i$ auxiliary evidence such as volume, event annotations, quality flags, and source references. Observations retain stable identities and availability timestamps.

Define a framing method $F=(F_X,F_Y,P,K)$, where $P$ is the perspective and $K$ the control and constraint contract. The framed sequence is

$$
\tilde p_i=(u_i,v_i,\tilde z_i),\qquad u_i=F_X(t_i;C,K),\quad v_i=F_Y(y_i,t_i;C,K).
$$

The notation permits context-dependent transformations. It does not imply that the axes are statistically independent or that every transformation is invertible. Resampling, smoothing, and event aggregation are additional operators whose effects must be recorded separately.

A framing result includes the framed observations, transformation parameters, source mapping, retained auxiliary attributes, loss declarations, applicability conditions, and qualification evidence. Original observations remain immutable. A frame is a view of evidence, not a replacement for evidence.

## 3. X framing: progression intelligence

### 3.1 Candidate progression coordinates

| X method | Coordinate | Main limitation |
|---|---|---|
| Physical time | Elapsed seconds or trading time | Different durations may obscure shape similarity |
| Relative time | Fraction of a defined window | Suppresses absolute duration |
| Event-relative time | Time relative to an identified anchor | Anchor ambiguity and availability |
| Event index | Ordered event number | Suppresses inter-event timing |
| Volume time | Cumulative traded volume | Flat intervals and volume quality |
| Constrained warping | Monotone alignment to reference | Excessive flexibility can manufacture similarity |

Trading time and wall-clock time are not interchangeable. Session boundaries, overnight gaps, halts, and missing observations require explicit policies. Event index and volume time may produce ties; derivatives on such coordinates require aggregation or another declared convention.

### 3.2 Relative framing

For a completed interval with $t_b>t_a$,

$$u_i=(t_i-t_a)/(t_b-t_a).$$

The duration $D=t_b-t_a$ is retained as a CCC attribute. Relative framing removes duration from the primary coordinate, not from the evidence. For an unfinished online interval, the final endpoint is unknown. A fixed horizon, elapsed time, or a provisional prefix frame may be used instead, but must have its own version and applicability label.

### 3.3 Event anchors and constrained warping

An anchor may be a session open, a detected turning event, or another qualified event. Its detection rule, confidence, and availability time are part of the method. An anchor recognized retrospectively cannot be silently treated as known at its occurrence time.

A candidate warping path must preserve order and satisfy declared bounds on local stretch, anchor displacement, and permitted unmatched intervals. Dynamic time warping is a useful baseline, not a license to remove all temporal differences. A many-to-one alignment is not an invertible coordinate transformation; source correspondence must remain explicit.

### 3.4 Anchor-centered structural time slicing

Peaks, valleys and cliffs are recommended as three first-class structural anchor families for market curve framing and time slicing. For a sufficiently smooth curve, a peak or valley can be detected by a first-derivative zero crossing with a positive-to-negative or negative-to-positive sign change, respectively. A second-derivative sign change identifies a candidate inflection point and can support finer-grained refinement. A zero derivative alone is insufficient. Discrete observations require qualified estimation, including plateau and non-smooth turning-point policies.

Cliffs capture significant rapid transitions, including steep rises, steep falls and jumps. Their detection may use local rate, displacement, duration, neighborhood contrast or change-point evidence. A missing-data gap must not be silently classified as a verified price jump. Curve morphology alone does not establish an economic cause.

The anchor is an internal structural reference, not automatically a slicing boundary. Extract complete Peak CCCs, Valley CCCs and Cliff CCCs with qualified surrounding support before organizing the remaining filler intervals. A Peak CCC preserves the rising-to-falling transition; a Valley CCC preserves the falling-to-rising transition; a Cliff CCC preserves the transition and its before/after context. Support boundaries and overlaps require explicit qualification. First-tier priority is a preservation policy, not a mandatory serial detection order.

Filler intervals may be merged or compressed more aggressively where task-relevant information remains protected. Retain duration, amplitude, direction, anchor identity, coordinate contracts and observation references. Derivative estimation, support selection, compression and confirmation policies are learnable control and method objects. Online use must distinguish provisional anchors from confirmed anchors and their actual availability times. This is a recommended initial engineering strategy, not a claim of universally optimal segmentation.

### 3.5 Anchor-Assisted Y-Framing and Companion-Run Method Learning

While structural anchors provide relatively direct references for X-framing, their roles in Y-framing are more perspective-dependent. Peak, Valley, and Cliff CCCs nevertheless provide valuable structural reference candidates for Y-axis normalization.

The initial Y-framing reference space may be constructed from the Y-values of qualified peaks and valleys, the entry and exit levels of cliffs, global maximum and minimum values, and starting and ending values. Cliff transitions additionally provide structurally meaningful amplitude and scale references.

Rather than prematurely selecting a universally preferred Y-framing method, multiple candidate methods may be executed as companion computational perspectives throughout the normalization, localization, comparison, and qualification process.

Candidate methods may include start-relative framing, global-range framing, peak–valley framing, cliff-relative framing, endpoint-relative framing, and multi-anchor framing. An unnormalized representation should also be retained as a baseline where appropriate.

The comparative effectiveness of these methods should be evaluated under declared downstream tasks, information-preservation requirements, structural residuals, retrieval quality, and computational costs. The resulting evidence may support differential organization of framing methods and the learning of context-dependent normalization method dispatch.

For simple affine transformations, candidate framing perspectives may share the same observation and CCC substrate while retaining separate reference origins, scales, and provenance. Detailed transformed values may be generated on demand by downstream computational plugins.

All reference values used in online computation must respect knowledge-time availability. Future extrema, final endpoints, and subsequently confirmed anchors must not be treated as information already available at an earlier decision time.

## 4. Y framing: value and metric intelligence

| Y method | Expression or principle | Retained context |
|---|---|---|
| Absolute displacement | $y_i-y_a$ | Baseline and units |
| Relative displacement | $(y_i-y_a)/y_a$ | Nonzero baseline |
| Log displacement | $\log(y_i/y_a)$ | Positive values and baseline |
| Range scaling | $(y_i-y_{min})/(y_{max}-y_{min})$ | Extrema and range |
| Standardization | $(y_i-\mu)/\sigma$ | Estimation window and statistics |
| Volatility scaling | Displacement divided by a declared volatility scale | Estimator, horizon and units |
| Multi-channel representation | Price, volume, volatility and event attributes | Channel-specific metrics and availability |

Degenerate denominators, nonpositive values for logarithms, outliers, and missing values require explicit reject, fallback, or branch policies. A method must not silently substitute a numerical epsilon without recording its meaning and effect.

Range scaling can erase economically important amplitude distinctions. Volatility scaling can change the relative importance of observations in different regimes. A local adaptive scale can even alter apparent turning behavior. These effects are not necessarily errors, but must be qualified against the intended perspective.

## 5. Independent learning and joint qualification

X and Y framing have separate candidate families, settings, and evidence. This reduces the need to search arbitrary monolithic normalization programs. Nevertheless, the selected pair must be tested jointly.

For differentiable strictly monotone $u=f(t)$ and $v=g(y)$,

$$\frac{dv}{du}=\frac{g'(y)}{f'(t)}\frac{dy}{dt}.$$

For affine framing $u=(t-a)/D$, $v=(y-b)/A$ with positive scales,

$$\frac{dv}{du}=\frac{D}{A}\frac{dy}{dt},\qquad \frac{d^2v}{du^2}=\frac{D^2}{A}\frac{d^2y}{dt^2}.$$

Thus a merge tolerance calibrated in one frame cannot automatically be reused in another. If $g$ explicitly depends on time, its partial time derivative also contributes to the slope. Discrete differences, irregular sampling, and interpolation require their own numerical contracts.

The control dependency is therefore not merely X plus Y. It is X and Y plus the downstream metric, segmentation, event detection, and composition methods. This motivates the Control CCC architecture in [MCN-MLP-010](MCN-MLP-010-Structural-Control-Plane-Intelligence.md).

## 6. Information preservation and Two-Ways CCC

The positive direction asks whether the framing reveals a reproducible commonality. The negative direction asks which distinctions have been suppressed, whether they matter, and whether the apparent commonality survives counterexamples.

Distinguish three kinds of preservation:

1. **Evidence preservation:** original observations and provenance remain retrievable.
2. **Representational preservation:** selected structural features remain available in the framed view or explicit auxiliary CCC attributes.
3. **Task preservation:** information needed for a declared downstream task remains sufficiently accessible and useful.

Evidence preservation alone does not guarantee task preservation. A downstream algorithm that never consults retained duration may still make an invalid decision. Conversely, a lossy view may be acceptable for retrieval if the qualification stage consults original evidence before accepting a match.

For a candidate method, maintain a residual vector covering anchor displacement, event order, duration suppression, amplitude suppression, reconstruction error where applicable, local geometric distortion, and downstream performance. Each component has units, a reference, and an applicability flag. Missing measurements are not zero residuals.

A candidate objective is

$$J(F)=D_{struct}(F)+\lambda_L L_P(F)+\lambda_C C(F)+\lambda_S S(F),$$

where $D_{struct}$ measures within-group structural discrepancy, $L_P$ perspective-dependent information loss, $C$ complexity or execution cost, and $S$ instability on independent evidence. Terms must be scaled and weights declared before evaluation. Hard constraints such as causal availability and protected event order are not traded away for a lower objective. This is a proposed objective family, not a validated universal metric.

## 7. Worked synthetic example

Consider two completed curves sampled at four corresponding events:

| Event | A time | A value | B time | B value |
|---|---:|---:|---:|---:|
| Start | 0 | 100 | 0 | 200 |
| Rise | 2 | 104 | 4 | 220 |
| Pullback | 4 | 102 | 8 | 210 |
| Recovery | 6 | 106 | 12 | 230 |

Relative time produces $u=(0,1/3,2/3,1)$ for both. Baseline-relative displacement gives A $(0,.04,.02,.06)$ and B $(0,.10,.05,.15)$. The curves share an event sequence but not the same relative amplitude.

Range scaling produces $(0,2/3,1/3,1)$ for both. Under this frame the sample geometry is identical, but the original durations are 6 and 12, the absolute ranges are 6 and 30, and the relative ranges are 6% and 15%. A shape-oriented CCC may accept the commonality while retaining these differences as auxiliary attributes. A duration-sensitive or amplitude-sensitive method must not infer equivalence from the framed geometry alone.

A third synthetic curve with values $(100,102,104,106)$ has the same endpoints and range as A but lacks the pullback. It provides a negative example against a normalization method that compares only endpoints and extrema.

These calculations illustrate the distinction between shape alignment and information preservation. They do not establish any trading advantage.

## 8. Framing and bottom-up CCC composition

The initial frame supplies a coordinate system for Elementary CCC construction. Each elementary interval should retain raw and framed increments, source identities, coordinate units, and quality flags. Adjacent units can be compared and merged under the selected metric. Higher levels compose heterogeneous event structures into structural sentences.

The frame itself may need revision when higher-level evidence reveals a missing anchor or distorted event. Such a revision is a candidate method delta, not a silent mutation of existing CCCs. Recompute affected elementary features and propagate changes through dependent composition nodes. A globally changed scale may invalidate the entire curve; locality must be determined from dependencies rather than assumed.

See [MCN-MLP-005](MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md) and [MCN-MLP-007](MCN-MLP-007-Multi-Granularity-CCC-Sequences-and-Inter-Curve-Learning.md).

## 9. Offline and online contracts

Offline discovery may use completed curves, retrospective event anchors, and whole-window statistics. Online execution must use only observations and statistics available at the decision timestamp. An offline-qualified method is not automatically online-qualified.

For decision time $\tau$, define $\mathcal I_\tau$ as the information actually available by that time. Every online transformation parameter, anchor, and dispatch decision must be a function of $\mathcal I_\tau$. Event occurrence time and availability time are distinct.

A prefix replay test runs the online method using only successive prefixes and checks that its historical outputs agree with recorded online outputs. Later evidence may create a revised retrospective view, but must not overwrite the original decision record. Training and validation splits should respect temporal order, overlapping windows, and data revisions.

## 10. Framing method learning and dispatch

A practical learning loop is:

```text
Qualified seed group and negative examples
  -> choose perspective and protected information
  -> propose X and Y candidates separately
  -> prune incompatible pairs using Control CCC
  -> execute feasible pairs and construct CCC sequences
  -> evaluate positive commonality and negative residuals
  -> qualify, reject, revise or branch
  -> retain method, evidence and applicability
  -> dispatch on new curves; learn from unresolved residuals
```

The search can start with a small deterministic candidate library. LLM proposals may later introduce anchors, metrics, or new transformation families, but executable contracts and independent evidence are required before qualification. A learned method should outperform or complement fixed baselines on held-out tasks, not merely fit its seed group.

The framing method family can be organized by differential commonality: shared constraints at parent nodes and qualified deltas at child nodes. Cross-links may express compatibility with multiple CCC curve families. The dispatch structure need not be a strict tree if reusable methods have multiple parents or applicability contexts.

## 11. Candidate framing record

```yaml
framing_method:
  id: FRAME-SHAPE-001
  version: 0.1.0
  status: candidate
  perspective: shape_retrieval
  mode: offline_completed_window
  x:
    method: relative_time
    parameters: [start_time, end_time]
    preserve: [duration, session_boundaries]
  y:
    method: range_scaling
    parameters: [minimum, maximum]
    zero_range_policy: reject_or_dispatch_flat_branch
    preserve: [baseline, range, relative_range]
  constraints:
    preserve_event_order: true
    source_mapping_required: true
    online_qualified: false
  dependencies:
    metric: framed_geometry
    composition_controls: require_joint_qualification
  evidence_refs: []
  residuals: []
  qualification: pending
```

This illustrative record is not a normative schema. The corresponding contract is [SPEC-002](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md). In implementation, parameter values, source mappings, availability timestamps, and evidence references must be populated per execution.

## 12. Internal RDI and localized evolution

When normalization performs poorly, the residual may originate in the X coordinate, Y scale, anchor detector, interpolation, composition threshold, dispatch decision, or their interaction. RDI first localizes the suspect subsystem and then examines candidate nodes, links, and control dependencies. Localization is not causal proof.

For example, a lost pullback may result from an overly aggressive Y scale combined with a merge threshold calibrated under a different X frame. A controlled experiment changes one compatible control bundle while holding the remaining pipeline fixed. Compare event retention, structural fit, cost, and regression on previously qualified groups. If a change helps only a particular regime, branch the method rather than replacing the base method globally.

This creates a potential learning trigger: failure of a framing method can motivate a new anchor detection method, metric conversion method, or control compatibility method. Record the trigger and qualify the new learning problem separately. Such a trigger is not itself evidence of successful method learning proliferation.

## 13. MVP validation laboratory

[EX-002](../examples/EX-002-Independent-X-Y-Framing-Lab.md) should begin with synthetic curves with known transformations and protected events, followed by historical market observations under time-respecting splits.

| Experiment | Comparison | Primary measurements |
|---|---|---|
| A | Fixed relative time and range scaling | Shape recovery, amplitude and duration loss |
| B | Independent candidate X/Y search | Feasible pair count, cost, held-out fit |
| C | Joint qualification with protected events | False matches, event retention |
| D | Constrained versus unconstrained alignment | Anchor displacement, warp distortion |
| E | Offline versus causal prefix framing | Leakage violations, online stability |
| F | Residual-guided revision versus full search | Evaluation cost, regression, recovery |

Include negative examples with similar endpoints but different event order, flat curves, irregular samples, missing intervals, and regime changes. Use identical resource budgets and predeclared evaluation rules for comparisons. Report uncertainty across independent groups rather than treating overlapping windows as independent samples.

Useful baselines include fixed resampling with min-max or z-score scaling, constrained DTW, and piecewise event-based alignment. A frequency-domain perspective may supplement these baselines, but frequency magnitude alone does not preserve phase or event order.

No empirical results are reported in this paper.

## 14. Research hypotheses and open residuals

- H01a: separately represented X/Y candidates with compatibility pruning reduce unnecessary search relative to an equivalent unstructured candidate search.
- H01b: joint qualification reduces false structural matches relative to independent axis selection without downstream checks.
- H01c: retained auxiliary attributes and evidence drill-down improve discrimination of task-relevant differences compared with geometry-only matching.
- H01d: causal prefix framing can support useful online retrieval without retrospective information leakage, although its performance may differ from offline framing.

These are refinements of the program-level H01, not additional validated claims. A negative result may indicate that a fixed framing method is sufficient for a particular domain, that the added control cost exceeds its benefit, or that the selected structural metrics are inadequate.

Open residuals include anchor uncertainty, adaptive scale stability, cross-regime comparability, noninvertible transformations, dependence between channels, and the selection of task-specific information preservation criteria. The relation between normalization quality and subsequent trading performance requires a separate evaluation including transaction costs and market interference.

## 15. Conclusion

X-Y Framing Alignment is a candidate intelligence layer between raw observation and structural method learning. Its purpose is not to make every curve look alike, but to establish a qualified comparison perspective in which relevant commonality becomes computable and consequential differences remain accessible.

Separate the axes for method expression and search. Reunite them for structural qualification. Preserve original evidence, record transformations, and allow unresolved residuals to guide controlled method evolution.

**Normalize the representation, not away the intelligence.**

## Related repository documents

- [MCN-MLP-001 — Overview and Research Foundations](MCN-MLP-001-Overview-and-Research-Foundations.md)
- [MCN-MLP-002 — Seed Patterns and Joint Learning](MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md)
- [MCN-MLP-004 — CCC-Encoded Curve Segments and Structural Sentences](MCN-MLP-004-CCC-Encoded-Curve-Segments-and-Structural-Sentences.md)
- [MCN-MLP-008 — Offline Construction and Online In-Situ Growth](MCN-MLP-008-Offline-Construction-and-Online-In-Situ-Growth.md)
- [MCN-MLP-012 — Internal RDI and Cross-Plane Fault Localization](MCN-MLP-012-Internal-RDI-and-Cross-Plane-Fault-Localization.md)
- [SPEC-002 — X-Y Framing and Transformation Contracts](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [EX-002 — Independent X-Y Framing Lab](../examples/EX-002-Independent-X-Y-Framing-Lab.md)
