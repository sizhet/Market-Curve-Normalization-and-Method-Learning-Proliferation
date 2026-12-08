# SPEC-007 — CCC Curve Family and Method Dispatch Schema

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed MVP specification; not experimentally validated

![CCC Curve Families and Method Dispatch Trees](../figures/Fig-009-CCC-Curve-Families-and-Method-Dispatch-Trees.png)

## 1. Purpose and scope

This specification defines the persistent objects and computational contracts required to learn common curve representations and their generation methods jointly, organize a large population by structural differences, and dispatch normalization methods under explicit applicability and evidence contracts.

Problem 1A starts with a seed population and learns a CCC Curve together with the method by which it can be generated. Problem 1B extends this capability to a larger population through differential grouping and method organization. Neither problem is reducible to clustering alone. A useful family must retain the transformation, comparison purpose, evidence, and residuals that justify its commonality. A useful method must have a callable contract and independently evaluated applicability.

The specification consumes the observation snapshots of SPEC-001, transformations of SPEC-002, structural sentences of SPEC-003, composition primitives of SPEC-004, indexes of SPEC-005, and online evolution protocol of SPEC-006. It does not define a trading signal, expected return, or profitable strategy.

Normative language: MUST denotes a required MVP conformance condition; SHOULD denotes a recommended default; MAY denotes an optional extension. All identifiers and thresholds below are illustrative unless explicitly designated as contract requirements.

## 2. Separation of organizational planes

| Object | Organizational relation | Responsibility |
|---|---|---|
| Object Composition Tree | Part–whole | Represent a single curve at multiple granularities |
| CCC Curve Family Differential Tree | Commonality–difference | Organize multiple curves under qualified perspectives |
| Normalization Method Dispatch Tree | Applicability–selection | Locate and select callable methods |
| Control CCC Tree | Scoped constraints | Govern admissible transformations and qualification |
| Diagnostic RDI records | Residual–direction | Locate failures and propose corrective experiments |

The family tree and dispatch tree MUST remain independently versioned. A family is not a method, and membership is not authorization to invoke a method. A method may serve several families; a family may admit several methods. Cross-plane associations are explicit, versioned edges rather than implicit identity.

The MVP uses a tree within each fixed perspective and generation. Overlapping family membership across perspectives is permitted. More general family DAGs are deferred. Alternative branches and candidate families must not be silently interpreted as qualified partitions.

## 3. Joint learning contract

For a seed population S, perspective p, control contract c and knowledge cutoff t, define the learning result:

$$L(S,p,c,t)=(C^*,M^*,Q^*,R^*).$$

Here C* is the common structural representation, M* is a versioned generation method or method bundle, Q* is the qualification record, and R* contains unresolved structural and computational residuals. The star denotes a selected candidate under the declared objective, not a proven global optimum.

Individual normalization N_theta maps an observation snapshot to a comparison representation. Group construction A_phi maps a set of such representations to a common structure. These operations MUST be distinguishable, even when a composite implementation executes both.

A candidate objective is:

$$J= D_{struct}+\lambda_L L_{info}+\lambda_C C_{method}+\lambda_S S_{instability}.$$

Terms are normalized under a versioned evaluation contract. Hard causal, information-preservation and evidence constraints are checked before ranking. No improvement in the scalar objective may compensate for a hard violation. A common curve may be a representative, skeleton, bounded channel or structural sentence; the MVP uses a deterministic representative and explicit residual envelope.

## 4. CCC Curve Family schema

A family record MUST identify the comparison space and the support for every membership assertion. The representative is a derived object, not a replacement for member observations.

```yaml
family_id: family.linear.relative
version: 1
perspective_ref: perspective.shape.v1
control_ref: control.shape.v1
status: QUALIFIED
parent_ref: null
representation:
  kind: REPRESENTATIVE_CURVE
  object_ref: curve.normalized.A.v1
  frame_contract_ref: frame.relative.v1
  granularity_ref: granularity.edge.v1
  construction_method_ref: method.medoid.v1
  residual_envelope: {metric: max_abs_y, limit: 0.005}
qualification_ref: qualification.family.linear.v1
membership_refs: [membership.A.v1, membership.B.v1]
child_refs: []
residual_refs: []
knowledge_cutoff: '2026-01-01T00:00:00Z'
generation_ref: generation.001
```

Membership is a separate record containing family version, curve snapshot version, transformation result reference, structural alignment reference, measured residual vector, evidence references, cutoff and status. Membership MUST be requalified if any material dependency changes. A family can preserve historical membership without asserting that it is valid for the current generation.

Family statuses are CANDIDATE, QUALIFIED, SUSPENDED, RETIRED and REJECTED. A suspended family is unavailable for new qualified assertions until its affected contract is revalidated. Historical records remain accessible.

## 5. Differential organization

A differential node expresses a tested distinction under a named perspective. Each child inherits the parent contract unless an explicitly authorized specialization changes its scope. A child cannot claim a stronger qualification than its evidence supports.

The MVP uses deterministic predicates on typed structural attributes, such as slope spread, transition delta, duration class or residual envelope. A split MUST record its predicate, units, threshold, missing-value policy, parent support, child support and qualification evidence.

Within a declared partition, siblings MUST be disjoint and collectively cover the admitted population, including an unresolved bucket if necessary. Across independent perspectives, overlap is allowed. The system MUST NOT infer global equivalence from adjacent pairwise similarity. Family-wide qualification checks all members or a certified bound that covers all members.

A split may be useful when a common representation exceeds its residual tolerance, a subgroup needs a distinct transformation, or a meaningful distinction is hidden by a coarse perspective. A split is not justified merely because an additional branch can be created. Minimum support, stability and complexity budgets govern admission.

## 6. Normalization Method record

A method record defines a callable operation and the conditions under which it may be selected. A generation method may be a single transformation or a composite pipeline with explicit dependency ordering.

```yaml
method_id: method.relative.return
version: 1
status: QUALIFIED
operation_type: NORMALIZE_XY
implementation_ref: implementation.relative_return.v1
input_contract_ref: contract.curve_snapshot.v1
output_contract_ref: contract.normalized_curve.v1
applicability:
  predicate_refs: [predicate.positive_baseline.v1]
  required_channels: [price]
  permitted_modes: [RETROSPECTIVE, ONLINE_FIXED_FRAME]
  missing_policy: REJECT
parameters:
  x_frame: fixed_elapsed_scale
  y_frame: relative_change
  fitted_state_policy: FROZEN_PER_INVOCATION
preservation_contract_ref: preservation.relative.v1
qualification_ref: qualification.relative.v1
control_ref: control.normalization.v1
cost_profile_ref: cost.relative.v1
residual_refs: []
```

A method's applicability is a necessary condition, not proof of fitness for every input. Method qualification is scoped to tested input classes, operating modes and evaluation contracts. An implementation version or parameter policy change MUST create a new version or explicitly qualified variant.

## 7. Family–method association

```yaml
association_id: association.linear.relative
version: 1
family_ref: family.linear.relative.v1
method_ref: method.relative.return.v1
role: MEMBER_NORMALIZATION
status: QUALIFIED
scope_ref: scope.shape.fixed_frame.v1
qualification_ref: qualification.association.001
priority_policy_ref: priority.cost_quality.v1
valid_from_generation: generation.001
```

Roles include MEMBER_NORMALIZATION, FAMILY_CONSTRUCTION, ALIGNMENT, QUALIFICATION and DIAGNOSTIC. An association MUST specify its role; a method qualified to construct a family is not thereby qualified to normalize individual observations. Several associations may coexist with different scopes. A qualified family association does not override a method's hard input constraints.

## 8. Method Dispatch Tree schema

```yaml
dispatch_node_id: dispatch.root
version: 1
control_ref: control.dispatch.v1
predicate_ref: predicate.input_mode.v1
branches:
  - outcome: ONLINE_FIXED_FRAME
    target_ref: dispatch.online.v1
  - outcome: RETROSPECTIVE
    target_ref: dispatch.retrospective.v1
  - outcome: UNKNOWN
    target_ref: dispatch.unresolved.v1
fallback_policy: ABSTAIN
candidate_method_refs: []
generation_ref: generation.001
```

Internal nodes route by qualified predicates; leaves contain candidate method references, not unconditional execution commands. Predicate outcomes include TRUE, FALSE and UNKNOWN where applicable. Missing evidence MUST NOT be treated as FALSE unless the predicate contract explicitly permits it.

The dispatch tree MUST be acyclic, have bounded traversal depth and resolve references within a consistent generation. Candidate retrieval MAY use VSBI, CCC Encoding or family associations. Approximate retrieval is not qualification. If a retrieval budget truncates candidates, the result must disclose that coverage is incomplete.

## 9. Two-phase dispatch and circularity avoidance

Phase I localizes candidates using observable attributes, raw or independently available structural features, previously qualified associations and compatible operating modes. Phase II evaluates applicability, control closure, preservation and numerical evidence.

A family that can only be identified after normalization cannot be used as the sole precondition for choosing that normalization. The MVP resolves this circularity by proposing methods from pre-transformation evidence, executing bounded candidates in isolation, then qualifying the resulting family membership. Family–method pairs may be evaluated jointly. No candidate output may enter the active registry before qualification.

Two-Ways CCC is operationalized here through positive commonality evidence and explicit difference or counterexample tests. Both directions are required under the relevant contract; this is not a claim that a mathematical inverse exists.

## 10. Dispatch algorithm

```text
DISPATCH(snapshot, purpose, cutoff, budget, generation):
    validate snapshot, cutoff and generation
    controls = resolve_scoped_controls(purpose, generation)
    candidates = retrieve_from_dispatch_tree(snapshot, controls)
    candidates += retrieve_eligible_associations(snapshot, purpose)
    candidates = deduplicate_and_rank(candidates, fixed_policy)
    results = []
    for method in candidates within budget:
        if applicability(method, snapshot, controls) != PASS:
            record residual; continue
        trial = execute_isolated(method, snapshot, cutoff)
        q = qualify(trial, controls, preservation, evidence)
        if q == PASS:
            results.append(trial, q, measured_cost)
        else:
            preserve_failure_evidence(trial, q)
    if results is empty:
        return ABSTAIN with residuals and coverage status
    selected = deterministic_select(results, fixed_policy)
    return selected with trace, alternatives and coverage status
```

A dispatch result is scoped to its input and cutoff. A successful invocation does not automatically qualify a new method version or update a family. Registry changes require a separate CDE transaction. Selection MUST be reproducible for identical inputs, generation, budget and deterministic policy. Stochastic proposals require recorded seeds or equivalent replay evidence.

## 11. Numerical example: common shape and distinct applicability

Consider three synthetic curves with elapsed times and prices:

| Curve | X | Y |
|---|---|---|
| A | 0, 10, 20 | 100, 102, 104 |
| B | 0, 20, 40 | 200, 204, 208 |
| C | 0, 10, 20 | 100, 103, 104 |

For completed windows, let u=(x-x0)/(x_end-x0) and v=(y-y0)/y0. A and B both produce v=[0,0.02,0.04] at u=[0,0.5,1]. C produces [0,0.03,0.04]. With A as representative, maximum absolute Y residual is zero for B and 0.01 for C. Under an illustrative limit of 0.005, A and B qualify for the linear relative-shape family; C does not. C may be retained as an unresolved member or candidate branch, not automatically a qualified family.

A and B differ in duration and absolute price movement. Their commonality is therefore scoped to the relative-shape perspective. The completed-window transformation is retrospective; it cannot be used for causal online decisions before the endpoint is available. An online method with a predetermined horizon may produce a different comparison space and requires separate qualification.

For a zero-baseline curve D, relative change is undefined. A baseline-subtraction method might be applicable, but its output units differ. It must not be compared directly against the relative-return representative without a separately qualified bridge. This illustrates why family organization and method dispatch must be distinct.

## 12. Online evolution and dependency closure

A new observation is admitted independently of interpretation. SPEC-006 localizes affected transformation results, structural nodes, memberships, representatives, associations and dispatch predicates. The write set is expanded by explicit dependency closure. Global fitting may invalidate a larger scope than the raw observation interval.

Candidate changes are staged in an isolated generation. Unaffected qualified objects are reused by reference. A revised representative triggers requalification of dependent memberships; a revised method triggers requalification of affected associations. The system MUST atomically publish mutually consistent active references or defer publication. Historical snapshots and negative evidence are preserved.

## 13. Control and diagnostic interfaces

Control CCC supplies admissible perspectives, thresholds, evidence requirements, minimum support, resource budgets and selection policies. The MVP uses fixed externally authorized meta-control. A method MUST NOT relax its own acceptance threshold to make itself pass.

| Residual code | Meaning / diagnostic direction |
|---|---|
| FAMILY_SCOPE_MISMATCH | Check perspective and comparison space |
| FAMILY_RESIDUAL_EXCEEDED | Locate member or representative mismatch |
| PARTITION_INCOMPLETE | Inspect unresolved or missing membership |
| METHOD_NOT_APPLICABLE | Inspect input predicate and fitted state |
| FRAME_INCOMPATIBLE | Inspect units and transformation lineage |
| CAUSALITY_VIOLATION | Inspect availability and fitting cutoff |
| ASSOCIATION_STALE | Requalify dependent family–method edge |
| DISPATCH_UNRESOLVED | Inspect candidate coverage and missing evidence |
| QUALIFICATION_FAILED | Drill down into positive and negative tests |
| BUDGET_EXHAUSTED | Defer or abstain with coverage disclosure |
| GENERATION_CONFLICT | Refresh dependency closure and retry safely |
| DISPATCH_CYCLE | Reject invalid organization |

Internal RDI localizes the residual across planes and proposes a direction. Localization is not causal proof. A corrective experiment must isolate the proposed change and preserve competing explanations.

## 14. Logical API contracts

| API | Required result |
|---|---|
| learn_seed_family(seed, purpose, controls) | Candidate C, M, Q, R bundle |
| qualify_membership(curve, family, frame) | Scoped qualification and residual vector |
| propose_split(family, predicate) | Candidate partition and evidence |
| register_method(method_contract) | Versioned candidate method |
| qualify_association(family, method, role) | Scoped association record |
| locate_methods(input, purpose, generation) | Candidate references and coverage |
| dispatch(input, purpose, cutoff, budget) | Selected result or abstention with trace |
| apply_delta(delta, expected_generation) | Qualified commit or conflict record |
| diagnose_dispatch(residual, generation) | Localization and candidate directions |

All APIs MUST return typed status, version references and evidence lineage. Failure is a first-class result. No API may silently replace an unresolved result with a fabricated family or method.

## 15. Endogenous method learning triggers

Repeated family residuals may trigger representative-construction learning. Unstable splits may trigger differential predicate learning. Repeated dispatch failures may trigger applicability learning. High qualification cost may trigger evaluation-method learning. Negative transfer may trigger a new framing or bridge method.

Each proposed learning problem is recorded with parent task, residual evidence, novelty, expected benefit, budget and acceptance criteria. SPEC-012 governs admission and deduplication. Merely producing more candidate methods is not learning capability reinforcement. Reinforcement requires independent held-out learning tasks and lifecycle cost comparison, as described in MCN-MLP-016.

## 16. MVP conformance tests

| ID | Test | Expected result |
|---|---|---|
| T01 | A and B under completed-window relative framing | Both qualify under example tolerance |
| T02 | C against A representative | Residual 0.01; membership rejected |
| T03 | Zero baseline | Relative-change method rejected |
| T04 | Incompatible output units | Direct comparison rejected |
| T05 | Future endpoint unavailable | Retrospective method blocked online |
| T06 | One method associated with two families | Independent scoped edges retained |
| T07 | Two methods associated with one family | Both retained; policy selects eligible method |
| T08 | Unknown predicate | Explicit unresolved route |
| T09 | Cyclic dispatch graph | Registration rejected |
| T10 | Pairwise similarity chain | Family-wide contract still evaluated |
| T11 | Overlapping siblings in partition | Partition rejected |
| T12 | Changed representative version | Dependent memberships requalified |
| T13 | Changed method version | Stale associations unavailable for new dispatch |
| T14 | Budget truncates search | Incomplete coverage disclosed |
| T15 | No qualified candidate | Abstention with residuals |
| T16 | Concurrent generation conflict | No partial active commit |
| T17 | Repeated deterministic dispatch | Same selected result and trace semantics |
| T18 | Failed candidate trial | Evidence retained; active registry unchanged |

These are proposed acceptance tests, not executed results. Evaluation should compare fixed normalization, hierarchical clustering plus fixed dispatch, and joint family–method learning under matched budgets and chronological holdout. Measure structural fidelity, coverage, abstention, retrieval recall, dispatch cost, stability and regression. Trading performance is outside this specification.

## 17. Implementation boundaries and open residuals

A SQL-friendly implementation may use separate versioned tables for families, memberships, methods, associations, dispatch nodes, edges and qualifications. Exact indexes and deterministic predicates are sufficient for the first MVP. Approximate embedding retrieval, adaptive perspectives, overlapping family DAGs and learned dispatch policies are optional extensions.

The YAML examples are logical contracts, not complete machine-validatable schemas. Thresholds, minimum support, objective weights and resource budgets require empirical calibration. The architecture does not establish optimality, market predictability or autonomous recursive learning. Cross-domain transfer requires fresh qualification.

## 18. Related artifacts and engineering principle

- [MCN-MLP-002 — Seed Patterns and Joint Learning](../papers/MCN-MLP-002-Seed-Patterns-and-Joint-Learning-of-CCC-Curves-and-Generation-Methods.md)
- [MCN-MLP-009 — Differential Organization and Method Dispatch](../papers/MCN-MLP-009-Differential-Organization-and-Normalization-Method-Dispatch.md)
- [SPEC-002 — X-Y Framing](SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-005 — Multi-Granularity Tree and VSBI](SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [SPEC-006 — Online Localization](SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-008 — Control CCC](SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-012 — Method Learning Trigger Graph](SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- [EX-007 — Growing Normalization Method Dispatch Lab](../examples/EX-007-Growing-Normalization-Method-Dispatch-Lab.md)

**Engineering principle:** Organize commonality and difference in the knowledge plane, organize applicability in the method plane, qualify their associations through evidence, and let residuals guide the growth of both.
