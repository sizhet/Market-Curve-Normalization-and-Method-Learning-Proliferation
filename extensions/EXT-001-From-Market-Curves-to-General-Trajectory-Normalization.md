# EXT-001 — From Market Curves to General Trajectory Normalization

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Research extension; proposed architecture and analytical examples, not empirical validation.

![Integrated growing intelligence architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

## Abstract

Market curve normalization provides a concrete entry point into a broader problem: learning how heterogeneous trajectories can be represented, compared, organized and evolved without discarding task-relevant distinctions. This extension generalizes the MCN-MLP architecture from scalar market curves to trajectories containing numerical coordinates, events, categorical states, relations and constraints. It proposes perspective-dependent framing, typed transformation contracts, multi-granularity structural composition, joint learning of common trajectory structures and their generation methods, and residual-driven evolution. It also identifies interfaces to Trajectory Channel Intelligence (TCI), Residual and Directional Intelligence (RDI), and Market Informetrics (MI-SESI). The objective is not a universal normalization formula but a growing ecology of qualified normalization methods.

## 1. The generalization opportunity

A market curve is a particularly accessible trajectory: an ordered sequence of observations with a time coordinate and one or more measured quantities. Its simplicity permits explicit numerical experiments. Yet the underlying computational questions recur in robotics, manufacturing, geological exploration, legal processes and software execution.

Across these domains, the system must determine which differences are irrelevant to a particular comparison, which differences express meaningful structural variation, and which differences indicate missing observations or an unsuitable method. These decisions cannot generally be made by a single distance metric or scaling operation.

The transferable contribution of MCN-MLP is therefore the architecture for learning, qualifying, dispatching and evolving transformations, rather than the transfer of market-specific formulas or thresholds.

## 2. General CCC trajectory model

Represent a trajectory as an ordered or partially ordered collection of observations:

$$T=(V,E,\prec,\mathcal{F},\mathcal{P})$$

Here V contains CCC observation nodes, E contains typed relations, the ordering relation specifies temporal or procedural precedence, F identifies coordinate frames, and P records provenance. A simple curve is the special case of a totally ordered chain with scalar numerical observations.

An observation may contain:

| Component | Examples | Required semantics |
|---|---|---|
| Progress coordinates | time, distance, process stage | units, order, clock or stage definition |
| Numerical channels | position, velocity, price, pressure | frame, units, uncertainty |
| Discrete state | tool engaged, contract signed | typed state vocabulary |
| Event | collision, transaction, approval | occurrence and availability time |
| Relations | dependency, contact, authority | typed endpoints and direction |
| Evidence | sensor record, document, execution trace | source, version, quality |

Missing values are not zero. Unknown order is not simultaneous occurrence. A categorical state must not be interpolated as though it were a continuous coordinate. A partial order must not be silently converted into a unique sequence.

For the initial MVP, restrict the computational object to a totally ordered sequence with typed channels and explicit missingness. Partial-order and branching trajectories are research extensions requiring separate alignment and composition semantics.

## 3. Generalizing X-Y framing

X framing becomes progress framing; Y framing becomes observation-channel framing. The two remain independently specified but may be coupled by physical or procedural constraints.

Progress may be elapsed time, arc length, event count, normalized stage or a qualified correspondence between landmarks. Observation framing may include translation, rotation, unit conversion, relative displacement, categorical mapping or a learned representation.

For a perspective p, write:

$$N_{p,\theta}(T)=A_p(F_{X,\theta_x}(T),F_{Y,\theta_y}(T))$$

The alignment operation A must declare its support, correspondence policy, interpolation policy and treatment of missing evidence. The parameters may be coupled; for example, velocity changes under time reparameterization. If u=f(t) is differentiable and strictly increasing, then dq/du=(dq/dt)/(df/dt). A normalized derivative cannot automatically be interpreted as physical velocity.

An endpoint-dependent time frame is retrospective unless its endpoint was available at the declared knowledge-time cutoff. Online use requires a causal or explicitly provisional alternative.

## 4. Perspective-dependent invariance and preservation

Normalization defines an intended invariance, not an unconditional equivalence relation on all trajectories. A transformation suitable for shape retrieval may be inappropriate for safety verification or process timing.

A proposed contract contains:

- Perspective and task objective.
- Allowed transformations and parameter domains.
- Required invariants and protected attributes.
- Information-loss classification and reconstruction obligations.
- Alignment, uncertainty and acceptance policies.
- Applicability scope, evidence versions and residual outputs.

Distinguish exact preservation, conditional reconstruction using retained fitted state, approximate preservation with a stated error bound, and deliberate lossy abstraction. These categories apply per attribute, not merely per trajectory.

For a family of invertible transformations forming a group, orbit membership may define an equivalence relation. General normalization pipelines with lossy operations, restricted domains or tolerance-based comparisons need not satisfy that property. In particular, pairwise tolerance matches need not be transitive. Whole-family qualification remains necessary.

## 5. Elementary CCC and bottom-up composition

Elementary CCC is the smallest declared computational unit under a particular perspective and evidence resolution. It may be a sampled interval, a state transition, an event relation or a bounded process fragment. It is not a universal indivisible unit.

For a numerical segment, attributes may include duration, displacement, chord deviation and local derivative. For a discrete transition, attributes may include predecessor state, successor state, triggering event and guard condition. For a mixed segment, both numerical and symbolic attributes may be required.

Homogeneous merge requires compatible frames, adjacent support and whole-support qualification. Heterogeneous composition preserves the ordered children and meaningful boundary transitions. For partially ordered trajectories, composition additionally requires dependency preservation; the linear interval algorithm is not directly sufficient.

The Object Composition Tree represents part-whole relations. The Knowledge Differential Tree organizes similarities and differences among trajectories or fragments. The Method Dispatch Tree organizes method applicability. These structures must not be conflated.

A Variable-Size Block Index may accelerate retrieval by support, granularity and structural attributes. Its approximate search results cannot substitute for complete mandatory dependency discovery during evolution.

## 6. Joint learning of common trajectories and generation methods

For a set of seed trajectories, the learning result is proposed as:

$$\mathcal{L}(\{T_i\},p)=(C^*,M^*,Q^*,R^*)$$

C* is a common structural representation, M* is a qualified generation or normalization method, Q* is the qualification record, and R* contains unresolved differences. A common representation may be a skeleton, a family of structural sentences, a distribution or a channel rather than a single averaged trajectory.

A candidate objective combines structural discrepancy, information loss, complexity and instability, subject to hard domain constraints. Weights and metrics must be declared in comparable units or normalized by an explicit policy. Safety and legal constraints are not merely soft penalties.

The common structure and its generation method are separately versioned. A new structural family may reuse an existing method; a new method may serve multiple families. The many-to-many qualification relations are explicit.

## 7. Analytical example: robot motion

Consider two one-dimensional trajectories sampled at three points:

| Trajectory | Time (s) | Position (m) |
|---|---|---|
| A | 0, 1, 2 | 0, 1, 2 |
| B | 0, 2, 4 | 10, 12, 14 |
| C | 0, 1, 2 | 0, 1.5, 2 |

Apply u=(t-t0)/(t_end-t0) and v=(q-q0)/(q_end-q0), with positive nonzero endpoint displacement. A and B both become (0,0), (0.5,0.5), (1,1). C becomes (0,0), (0.5,0.75), (1,1). On the common piecewise-linear support, the maximum absolute residual between A and B is zero; between A and C it is 0.25.

A and B have identical normalized shape but different absolute displacement and duration. Their physical segment velocities are both 1 m/s. C has segment velocities 1.5 and 0.5 m/s. Under an illustrative speed limit of 1.2 m/s, C violates the limit even though its total displacement and duration equal A's.

The normalized shape alone cannot certify physical feasibility. Retain origin, duration, displacement, original frame and evidence. For zero displacement, this particular method must abstain or dispatch to a separately qualified alternative; silently adding epsilon changes the contract.

## 8. Analytical example: mixed process trajectories

Consider two manufacturing runs with identical normalized temperature profiles and stage progress. Run A has the event sequence CLAMP → HEAT → RELEASE. Run B has HEAT → CLAMP → RELEASE. A numerical-only comparison may report zero residual. A typed event-order comparison identifies a structural mismatch.

If the declared process requires CLAMP before HEAT, B fails a hard constraint. No numerical tolerance relaxation can repair this violation. The system should preserve both the numerical commonality and the symbolic counterexample.

This illustrates why heterogeneous composition and multiple perspectives are necessary. A numerical representation can be useful without being sufficient for process qualification.

## 9. Analytical example: observation trajectories in geology

A borehole observation sequence may contain depth, lithology, assay values, measurement uncertainty and missing intervals. Two boreholes may align under a geological horizon perspective while differing substantially in absolute depth and thickness.

Depth scaling must not erase thickness information relevant to resource estimation. Missing assays must remain unknown, not be interpreted as zero concentration. Horizon alignment requires geological evidence and uncertainty bounds; geometric resemblance alone does not establish continuity of an ore body.

RDI can use the aligned evidence to identify missing observations and propose additional sampling. This is a directional hypothesis, not a geological discovery or a guarantee of economic value.

## 10. Interface to Trajectory Channel Intelligence

TCI studies trajectory cross-sections, channels, channel selection and channel evolution. Normalization can provide a common progress frame and compatible observation coordinates for channel construction.

A proposed interface returns the normalized trajectory, original support mapping, transformation and fitted-state versions, uncertainty, protected attributes and residuals. TCI may then construct cross-sections using aligned observations and an explicitly declared geometry.

For a progress coordinate u, a cross-section may summarize the set of compatible observations at u. The resulting channel is not automatically a feasible region: observed passage, convex enclosure and safety-certified reachability have different meanings. Nonlinear normalization can distort distances and cross-sectional geometry. Physical cross-sections may require inverse mapping or a separate metric.

The relationship is bidirectional. A channel residual may expose inadequate alignment, missing trajectory classes or an unsuitable perspective, triggering new normalization method learning. Channel membership must not be used circularly as the sole evidence that the normalization which constructed the channel is correct.

## 11. Interface to Residual and Directional Intelligence

RDI supplies two-phase localization of missing or inconsistent intelligence and proposes next observations or computational actions. Within trajectory normalization, residuals may include frame mismatch, unsupported correspondence, missing channel, event-order conflict, excessive approximation, family ambiguity or unavailable method capability.

Separate observed residual, candidate explanation, affected dependency closure and supported diagnosis. A localization result is not proof of causation. Controlled experiments should hold unrelated inputs fixed and compare both forward qualification and reverse counterexamples.

A directional output may recommend acquiring a missing observation, changing a perspective, refining a block, testing a new alignment method or deferring a decision. Each recommendation requires a scope, evidence references, expected information gain or other declared objective, and resource constraints.

## 12. Offline construction and online in-situ growth

Offline construction may proceed bottom-up from elementary observations. Online updates begin with top-down localization of affected support and dependency contracts, followed by local qualification and bottom-up propagation.

Raw locality does not guarantee derived locality. Appending a point changes the denominator of duration normalization and can invalidate every earlier normalized progress coordinate. Revising a landmark may change correspondences far beyond its immediate neighborhood.

CDE should record immutable base generation, read and write sets, proposed delta, protected contracts, evidence and publication checks. Expand the computation when dependencies are unknown or global. Rollback restores a logical interpretation generation; it does not undo external physical actions or erase raw evidence.

## 13. Growing Control Intelligence and method proliferation

A Control CCC organizes settings, constraints, applicability, evidence, residuals and versions. Domain-specific controls inherit common contracts only where compatible. Units, frame definitions and authority boundaries must be explicit. A fixed external meta-control governs admissible learning operations in the initial MVP.

New trajectory domains may expose new learning problems: how to align landmarks, choose a progress coordinate, preserve a discrete transition, compare uncertain observations, select a channel metric or estimate the value of additional evidence.

These problems are candidates for endogenous Method Learning Proliferation when their admission depends on execution or qualification evidence. Deduplicate them, bound their scope and reserve resources before scheduling. Distinguish admitted problems, qualified methods, actual reuse and measured learning reinforcement. Cross-domain transfer is a hypothesis requiring new qualification, not automatic inheritance of validity.

LLMs may propose typed mappings, candidate methods and counterexamples. Numerical and symbolic validators should independently qualify them. Frozen-model inference, external registry accumulation and parameter training are distinct processes.

## 14. Proposed service contract

The following YAML is illustrative, not a deployed API:

```yaml
request:
  trajectory_id: robot-run-A
  observation_version: obs-001
  perspective: shape-retrieval
  knowledge_time_cutoff: retrospective-complete
  requested_method: endpoint-progress-and-displacement@1
  protected_attributes: [physical_duration, physical_displacement, event_order]
  control_version: robot-shape-control@1
response:
  status: CANDIDATE
  normalized_support: [0.0, 0.5, 1.0]
  normalized_position: [0.0, 0.5, 1.0]
  fitted_state:
    time_origin_s: 0.0
    duration_s: 2.0
    position_origin_m: 0.0
    displacement_m: 2.0
  reconstruction: CONDITIONAL
  qualification_scope: shape-retrieval
  physical_safety_qualification: NOT_EVALUATED
  evidence_refs: [obs-001]
  residuals: []
```

The service should separate propose, fit, transform, align, reconstruct, qualify and update operations. An SQL-friendly implementation may store observations, typed channels, relations, frames, fitted states, method versions, qualification edges and residual records in separate tables. Large numerical arrays may use external immutable storage with content identifiers. Evidence admission and intelligence publication remain distinct transactions.

## 15. Cross-domain validation roadmap

| Stage | Experiment | Acceptance or falsification condition |
|---|---|---|
| 1 | Scalar and vector synthetic trajectories | Known invariants preserved; protected differences recoverable |
| 2 | Mixed numerical and event trajectories | Event-order counterexamples rejected even with zero numerical residual |
| 3 | Irregular sampling and missing channels | No silent extrapolation or unknown-to-zero conversion |
| 4 | TCI integration | Cross-sections retain declared geometry and uncertainty |
| 5 | Online updates | Equivalent to declared full replay; protected regressions detected |
| 6 | Cross-domain method transfer | Independent target-domain qualification; compare against native methods |
| 7 | Proliferation and reuse | Distinct evidence-driven problems, qualified reuse and matched learning-cost comparison |

Baselines include unit conversion, rigid registration, Procrustes alignment, dynamic time warping, arc-length parameterization, piecewise approximation, event-sequence alignment and domain-specific process models. Use appropriate baselines for each domain rather than assuming one method is universally applicable.

Record fidelity, reconstruction error, constraint violations, ambiguity, abstention, runtime, memory, update cost and evidence preservation. For market data use chronological splits and knowledge-time controls; for other domains split by independent runs, subjects or sites as appropriate. Separate acquisition and maintenance costs from reuse costs. No trading, safety, legal or geological outcome claim follows from synthetic normalization tests.

## 16. Open residuals and research relay

The most important open questions are how to learn progress coordinates without erasing meaningful timing; how to organize mixed numerical-symbolic structural sentences; how to qualify approximate correspondences under uncertainty; how to select between incompatible perspectives; and how to transfer methods without transferring invalid assumptions.

A useful next Relay Piece would implement a small typed trajectory service with two numerical channels and one discrete event channel, a fixed set of transformations, explicit protected attributes and an independently tested method dispatcher. A second relay could connect its output to TCI cross-section computation and test whether channel residuals produce actionable normalization learning problems.

## 17. Related research and repository navigation

- [MCN-MLP-003 — X-Y Framing](../papers/MCN-MLP-003-X-Y-Framing-Alignment-and-Information-Preservation.md)
- [MCN-MLP-005 — Elementary CCC](../papers/MCN-MLP-005-Elementary-CCC-and-Bottom-Up-Curve-Composition.md)
- [SPEC-002 — Transformation Contracts](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-006 — Online Delta Protocol](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [EX-014 — Integrated Lab](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md)
- [Residual and Directional Intelligence](https://github.com/sizhet/Residual-and-Directional-Intelligence)
- [Market Informetrics and Structural Intelligence](https://github.com/sizhet/Market-Informetrics-and-Structural-Intelligence)
- Trajectory Channel Intelligence (TCI): companion research program; repository locator to be confirmed at release.

Repository links are intended navigation targets and have not been checked against a complete release snapshot.

## Conclusion

The transition from market curves to general trajectories is a transition from scalar normalization to perspective-governed structural transformation intelligence. The central problem is not merely making trajectories look alike, but learning which commonalities are computationally useful, which differences must remain visible, and which residuals should generate further learning.

**Normalize what the task permits, preserve what the task requires, and let unresolved differences guide further qualified method learning.**
