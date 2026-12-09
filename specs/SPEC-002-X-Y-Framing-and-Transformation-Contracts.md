# SPEC-002 — X-Y Framing and Transformation Contracts

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed engineering specification; implementation and validation pending.

![Independent X-Y framing and information preservation](../figures/Fig-003-Independent-X-Y-Framing-and-Information-Preservation.png)

## 1. Purpose and scope

This specification defines the contracts by which an observed market curve is transformed into a comparable numerical and structural representation. It builds on SPEC-001 and operationalizes the independent but coupled X-Y framing principle in MCN-MLP-003.

The goal is not to prescribe a universally optimal normalization. It is to make normalization methods explicit, callable, learnable, evidence-qualified, versioned, and locally evolvable. A normalization may be useful for shape comparison while being unsuitable for timing, magnitude, risk, or execution analysis. Every method must declare which comparisons it supports.

The normative keywords MUST, SHOULD, and MAY indicate requirements, recommendations, and permitted options within this proposed contract. They do not imply that a conforming implementation already exists.

## 2. Input and output boundaries

The input MUST be an immutable, version-addressed Curve Snapshot under SPEC-001, together with channel definitions, a knowledge-time cutoff, and an authorized comparison purpose. An implementation MUST distinguish source observation evidence from derived coordinates.

The output is a Transformation Result containing:

- transformed coordinates and validity masks;
- X and Y method identifiers and fitted-state versions;
- source-to-output correspondence, including interpolation support where applicable;
- declared information losses and reconstruction limitations;
- applicability and qualification status;
- residuals, provenance, and dependency references.

The original observations MUST remain addressable. A transformed curve MUST NOT replace its source evidence. Preserving evidence is different from making a transformation mathematically invertible.

## 3. Mathematical framing

Let a snapshot contain ordered observations

$$C = ((x_i, y_i, e_i))_{i=1}^{n},$$

where $x_i$ is the source coordinate, $y_i$ may be a vector of channel values, and $e_i$ references evidence and validity metadata.

For a framing context $q$, define

$$u_i = f_X(x_i;\theta_X,q),\qquad v_i = f_Y(y_i;\theta_Y,q).$$

A resampling or alignment operator $A$ may subsequently construct a common grid:

$$Z = A((u_i,v_i)_{i=1}^{n};\theta_A,q).$$

This factorization is a default interface, not an assertion that all methods are separable. A coupled method may depend on both coordinates or on event anchors. Such dependence MUST be declared explicitly. For example, a Y transformation based on elapsed-time returns depends on X; event-driven X alignment may depend on Y-derived event detection.

A method definition, its fitted parameters, and a particular execution result are distinct versioned objects. Fitting MUST NOT silently occur inside application unless an authorized online update contract explicitly permits it.

## 4. X framing contract

X framing establishes what horizontal correspondence means. Candidate methods include:

| Method | Interpretation | Important limitation |
|---|---|---|
| Identity | Original time or index | Unequal durations remain unequal |
| Relative elapsed time | Time since a declared origin | Absolute origin must remain available |
| Duration scaling | Relative progress within a completed interval | Full duration may be unavailable online |
| Event-anchor alignment | Position relative to qualified events | Anchor uncertainty and missing anchors matter |
| Monotone warping | Flexible correspondence between ordered points | Can conceal timing differences |
| Common-grid resampling | Comparable sampling coordinates | Interpolation and aggregation may lose evidence |

An X method MUST declare coordinate units, origin, anchor selection, domain, ordering constraints, extrapolation policy, and availability requirements. Time zones and trading calendars MUST be explicit when relevant. Event index and elapsed time MUST NOT be treated as interchangeable.

For order-preserving applications, $x_i < x_j$ MUST imply $u_i \le u_j$. Strict invertibility additionally requires injectivity on the applicable domain. Repeated timestamps require a stable tie-breaking or aggregation policy. Warping paths MUST preserve declared ordering and boundary constraints; they are correspondence objects rather than necessarily invertible scalar functions.

A completed-window transformation $u=(x-x_0)/(x_{end}-x_0)$ is retrospective unless the endpoint is known at decision time. An online method may instead use a fixed horizon, elapsed time, or a separately versioned estimated endpoint. These alternatives MUST have distinct method identities or declared modes.

### Anchor detection and support contract

The recommended first-tier structural anchor families are Peak, Valley and Cliff. Inflection-centered objects MAY refine the representation. A derivative-based detector MUST declare coordinate frame, estimation and smoothing method, sign-change and plateau policy, prominence or transition thresholds, minimum support and confirmation policy. Cliff detection MUST distinguish supported rapid transitions from missing-data artifacts.

An anchor reference MUST distinguish the internal landmark from the surrounding object's support boundaries. The support-selection contract MUST declare overlap resolution and the treatment of unconfirmed or ambiguous candidates. Framing MUST preserve required anchor identity, direction, duration, amplitude and observation references. Online confirmation MUST use only evidence available at the declared knowledge-time cutoff; occurrence time and confirmation availability MUST remain distinct.

### Y-Framing Reference and Companion-Run Contract

A Y-framing candidate should declare its reference origin, reference scale, selected anchor references, transformation method, applicability conditions, information-preservation policy, and knowledge-time availability.

Reference candidates may include Peak and Valley CCC values, Cliff entry and exit values, global extrema, and starting and ending values.

Multiple framing candidates may coexist as versioned computational perspectives over a shared observation substrate. Simple transformations may be evaluated lazily through downstream Similarity, Distance, Scoring, and Decision Plugins without materializing every transformed curve.

Zero or invalid reference scales shall result in explicit inapplicability or invocation of a separately qualified fallback method.

Comparative companion runs shall retain their method identities, evaluation contracts, computational costs, and qualification evidence. Method selection shall not rely on unavailable future observations or unqualified candidate results.

## 5. Y framing contract

Y framing establishes the numerical semantics of vertical comparison.

| Method | Definition or intent | Preconditions |
|---|---|---|
| Identity | Preserve source magnitude | Compatible units |
| Baseline subtraction | $v=y-b$ | Valid baseline |
| Relative change | $v=(y-b)/b$ | Nonzero, semantically valid baseline |
| Log ratio | $v=\log(y/b)$ | Positive values and baseline |
| Standardization | $v=(y-\mu)/s$ | Positive scale; declared fit population |
| Range scaling | $v=(y-l)/(h-l)$ | Nonzero range |
| Robust scaling | Median and robust scale | Sufficient support and nonzero scale |
| Clipping or quantization | Bounded or discrete representation | Explicit loss policy |

Each channel MUST declare its unit, domain, missing-value semantics, and transformation eligibility. Price, volume, volatility, and categorical event channels MUST NOT automatically share the same transformation. Joint multichannel methods MUST declare dependencies and output channel meanings.

Zero variance, zero baseline, invalid logarithms, and insufficient observations MUST produce typed failures or explicitly authorized fallback results. An implementation MUST NOT silently add an arbitrary epsilon or replace missing values with zero. Fallbacks require their own provenance and qualification.

## 6. Independent learning and joint qualification

The X and Y method registries SHOULD support independent proposal, fitting, comparison, and evolution. A composite method references compatible versions of both, plus alignment and interpolation policy.

Independence of method organization does not imply independence of effects. If $u=f_X(x)$ and $v=f_Y(y)$ are differentiable and $f'_X(x)\ne0$, then

$$\frac{dv}{du}=\frac{f'_Y(y)}{f'_X(x)}\frac{dy}{dx}.$$

Consequently, slope thresholds, curvature, event duration, and segment similarity may change when either axis changes. A composite method MUST requalify any dependent structural predicates whose semantics are affected.

Candidate selection MAY use a constrained objective

$$J = w_d D_{structure}+w_l L_{information}+w_c C_{compute}+w_s S_{instability},$$

subject to purpose-specific invariants, causality, and evidence requirements. Terms MUST have declared scales and evaluation protocols. Hard constraints cannot be compensated for by a favorable weighted score. Weights and thresholds are Control CCC settings, not universal constants.

## 7. Information preservation contract

Each transformation MUST classify its information behavior per relevant attribute:

| Class | Meaning |
|---|---|
| EXACT | Reconstruction within declared numerical precision |
| CONDITIONAL | Reconstruction requires retained parameters or auxiliary evidence |
| APPROXIMATE | Reconstruction is bounded by a declared error measure |
| LOSSY | Some distinctions cannot be reconstructed from the result |
| NOT_APPLICABLE | Attribute is outside the transformation purpose |

A method may preserve order but lose absolute duration, or preserve shape while losing absolute price. The contract MUST state which attributes remain available through source references and which remain recoverable from transformed coordinates and retained parameters alone.

Clipping, downsampling, aggregation, and many-to-one alignment MUST NOT be labeled exactly invertible. An inverse operation MUST return a reconstruction status and error report, not fabricate unobserved samples. Raw evidence retrieval is not an inverse transformation.

## 8. Knowledge-time and fitting contract

Every fit and application MUST carry a knowledge-time cutoff $\tau$. Only evidence available under the declared actor and data policy at $\tau$ may participate in a causal result. For live replay, actual ingestion and processing availability must also be respected. A corrected historical dataset is not automatically a valid reconstruction of earlier knowledge.

Training, calibration, validation, and chronological holdout partitions MUST be explicit. Statistics learned from a population MUST NOT incorporate future holdout observations. Overlapping windows and shared event episodes require leakage controls appropriate to the experiment.

Retrospective descriptive analysis MAY use complete intervals, but its results MUST be marked RETROSPECTIVE and cannot be silently promoted into causal online dispatch.

## 9. Proposed method definition schema

```yaml
method_id: mcn.transform.relative-progress-baseline
version: 0.1.0
status: CANDIDATE
purpose: completed_window_shape_comparison
execution_mode: RETROSPECTIVE
x:
  operator: duration_scaling
  input_unit: seconds
  output_unit: dimensionless
  origin: first_valid_observation
  endpoint: last_valid_observation
  require_positive_duration: true
  ordering: strict_if_source_strict
y:
  channels:
    price:
      operator: baseline_relative_change
      baseline: first_valid_observation
      require_positive_baseline: true
      output_unit: dimensionless
alignment:
  operator: identity
  extrapolation: forbidden
information:
  absolute_time: CONDITIONAL
  absolute_price: CONDITIONAL
  sample_order: EXACT
  required_auxiliary: [origin, duration, baseline]
control_ref: control.normalization.shape@0.1.0
qualification_ref: null
```

The schema is illustrative. A production schema MUST define types, enumerations, identifier resolution, units, required fields, and operator-specific constraints. Candidate status does not authorize operational dispatch.

## 10. Fitted-state and result schemas

```yaml
fit_id: fit.example.001
method_ref: mcn.transform.relative-progress-baseline@0.1.0
snapshot_ref: curve.A@1
knowledge_cutoff: '2026-12-08T18:00:00Z'
parameters:
  x_origin_seconds: 0
  x_duration_seconds: 20
  price_baseline: 100
fit_scope: single_completed_snapshot
fit_evidence_refs: [curve.A@1]
```

```yaml
result_id: result.example.001
fit_ref: fit.example.001
snapshot_ref: curve.A@1
mode: RETROSPECTIVE
coordinates:
  x: [0.0, 0.5, 1.0]
  price: [0.0, 0.02, 0.04]
validity: [true, true, true]
source_mapping: [[obs.A.1], [obs.A.2], [obs.A.3]]
loss_report:
  resampling: none
  absolute_coordinates: recoverable_with_fit_state
qualification_status: UNTESTED
residual_refs: []
```

These identifiers and values are synthetic. Result identity SHOULD incorporate the source version, method version, fitted state, control version, and execution configuration. Implementations SHOULD record numerical precision and deterministic execution settings where relevant.

## 11. API contracts

| Operation | Inputs | Output |
|---|---|---|
| propose | Purpose, evidence summary, control | Candidate method definitions |
| check_applicability | Method, snapshot, context | Eligibility and typed residuals |
| fit | Method, authorized evidence, cutoff | Immutable fitted state |
| transform | Snapshot, fitted state, context | Result and loss report |
| align | Results, alignment contract | Correspondence and aligned views |
| reconstruct | Result, auxiliary state, target attributes | Reconstruction and error status |
| qualify | Candidate, evaluation evidence, control | Scoped qualification record |
| update | Prior state, observation delta, policy | Candidate delta and impact report |

Operations MUST distinguish invalid input, inapplicable method, numerical failure, and failed qualification. Qualification MUST be separate from successful execution. An LLM MAY propose a method contract, but numerical execution and qualification MUST use authorized evidence and deterministic checks where possible.

## 12. Transformation execution procedure

```text
transform_snapshot(snapshot, method, fit, context):
    verify_versions_and_dependencies(snapshot, method, fit)
    verify_knowledge_time(snapshot, fit, context)
    eligibility = check_applicability(method, snapshot, context)
    if not eligibility.accepted:
        return typed_failure(eligibility.residuals)
    u, x_trace = apply_x(snapshot, fit, method.x)
    v, y_trace = apply_y(snapshot, fit, method.y, u_if_declared)
    z, mapping = align_if_requested(u, v, method.alignment)
    loss = assess_information_contract(z, mapping, fit, snapshot)
    residuals = check_joint_invariants(z, loss, context.control)
    return versioned_result(z, mapping, loss, residuals,
                            x_trace, y_trace, status=UNTESTED)
```

An implementation MAY use a different dependency order for declared coupled operators. Cyclic dependencies require an explicit bounded solver contract, convergence criterion, and failure behavior. Undeclared dependencies are contract violations.

## 13. Worked synthetic example

Consider two completed curves:

| Curve | X (seconds) | Y (price units) |
|---|---|---|
| A | 0, 10, 20 | 100, 102, 104 |
| B | 0, 20, 40 | 200, 204, 208 |

With duration scaling and baseline relative change, both yield $u=(0,0.5,1)$ and $v=(0,0.02,0.04)$. Their normalized shapes match exactly in this example. Their original durations and absolute price changes differ. Retaining origin, duration, and baseline permits reconstruction of these sampled coordinates, but the normalized shape alone cannot distinguish them.

A third curve C has X=(0,10,20), Y=(100,103,104). Its normalized Y is (0,0.03,0.04). Against A on the common grid, the maximum absolute vertical residual is 0.01. If a shape tolerance is 0.005, C fails that particular comparison. This does not prove that C belongs to a different economic regime. Internal RDI may investigate segment shape, anchor choice, or an unsuitable tolerance; any revised method or branch requires separate evidence.

For an online observation at time 10, A's eventual duration of 20 is not yet known unless provided by an independently available fixed-window contract. A retrospective normalization using the observed final endpoint cannot be used as a causal online result at that earlier time.

## 14. Online growth and CDE integration

A new observation may extend a fixed frame, invalidate an estimated endpoint, change a fitted scale, or introduce a new event anchor. The update protocol MUST distinguish append-only transformation from a refit that changes earlier derived coordinates.

A refit creates a new fitted-state version and an explicit dependency impact set. Affected CCC segments, curve-family membership, dispatch qualifications, and control predicates MUST be marked for re-evaluation. Unaffected qualified objects SHOULD remain available. A candidate delta MUST NOT overwrite the active method before qualification and authorized commit.

Late observations and revisions follow SPEC-001 and SPEC-006. Rollback restores a prior logical interpretation, not a deletion of newly received evidence. If local repair cannot satisfy global invariants, broader reconstruction is permitted and its cost must be recorded.

## 15. Residuals and diagnostic interface

| Code | Meaning |
|---|---|
| X_INVALID_DOMAIN | Invalid X origin, duration, or coordinate |
| X_ORDER_VIOLATION | Required ordering is violated |
| X_ANCHOR_MISSING | Required anchor unavailable |
| Y_INVALID_DOMAIN | Invalid channel value or baseline |
| Y_DEGENERATE_SCALE | Zero or insufficiently supported scale |
| ALIGNMENT_UNSUPPORTED | Correspondence cannot satisfy constraints |
| INFORMATION_CONTRACT_FAILED | Required attribute preservation fails |
| KNOWLEDGE_TIME_VIOLATION | Evidence unavailable at cutoff |
| JOINT_INVARIANT_FAILED | Composite structural predicate fails |
| VERSION_MISMATCH | Dependency or fitted-state mismatch |
| QUALIFICATION_FAILED | Evaluation does not meet acceptance contract |

Residual records SHOULD include the failing plane, source references, method and control versions, affected interval, observed and expected values, severity, and candidate diagnostic directions. A residual localizes a discrepancy; it does not by itself establish its cause. Internal RDI and controlled delta experiments are responsible for testing competing explanations.

## 16. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | Identity on valid observations | Coordinates and source mapping preserved |
| T02 | Synthetic A/B normalization | Equal normalized shapes; unequal original duration retained |
| T03 | Reconstruction with auxiliary state | Original sampled coordinates recovered within tolerance |
| T04 | Zero-duration window | Typed X failure |
| T05 | Zero baseline or scale | Typed Y failure or authorized fallback |
| T06 | Nonpositive log input | Typed domain failure |
| T07 | Missing channel values | Mask preserved; no silent imputation |
| T08 | Downsampling | Loss and many-to-one mapping declared |
| T09 | Future endpoint in causal mode | Rejected unless independently known at cutoff |
| T10 | X-only method revision | Dependent joint predicates requalified |
| T11 | Late observation | New version and explicit impact set |
| T12 | Failed candidate update | Active method preserved; evidence retained |
| T13 | Population fit with holdout leakage | Qualification rejected |
| T14 | Synthetic C residual | Maximum deviation 0.01; fails tolerance 0.005 |

These are proposed acceptance tests, not reported experimental outcomes. Numerical tolerances, fixture generation, and automated assertions remain implementation work.

## 17. Learning and research boundaries

The MVP SHOULD begin with simple deterministic framing operators and a small registry of explicitly qualified combinations. Baselines SHOULD include identity, fixed resampling, min-max scaling, standardization, and constrained alignment. More sophisticated methods must demonstrate benefit against these baselines under matched evidence and computational budgets.

Method learning may discover a new framing operator, applicability rule, control setting, or diagnostic method. Each is a distinct candidate intelligence object. The discovery of a normalization failure may trigger endogenous method learning, but problem discovery is not equivalent to method acquisition or learning capability reinforcement.

Normalization quality does not establish predictive value, trading profitability, or economic causality. These require separate chronological evaluations and domain-specific contracts. The proposed schema is database-neutral and SQL-friendly; no physical storage engine, numerical library, or production latency target is mandated.

## 18. Related documents and relay

- [SPEC-001 — Market Curve and Observation Data Model](SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [SPEC-003 — Elementary CCC and Structural Sentence Schema](SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-006 — Online Localization and In-Situ Delta Protocol](SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-007 — CCC Curve Family and Method Dispatch Schema](SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-008 — Control CCC and Hierarchical Settings Schema](SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-010 — Internal RDI and Diagnostic Evidence Protocol](SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [MCN-MLP-003 — X-Y Framing, Alignment and Information Preservation](../papers/MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md)
- [EX-002 — Independent X-Y Framing Lab](../examples/EX-002-Independent-X-Y-Framing-Lab.md)
- [EXT-001 — From Market Curves to General Trajectory Normalization](../extensions/EXT-001-From-Market-Curves-to-General-Trajectory-Normalization.md)

Links refer to the repository structure. Cross-domain relay to trajectory channels, engineering measurements, and other ordered observations requires target-specific units, invariants, and evidence qualification.

> Learn X and Y framing independently where possible, qualify their structural consequences jointly, preserve the evidence behind every transformation, and let residuals guide the evolution of normalization intelligence.
