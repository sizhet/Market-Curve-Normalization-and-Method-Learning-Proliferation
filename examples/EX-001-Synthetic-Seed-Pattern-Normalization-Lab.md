# EX-001 — Synthetic Seed Pattern Normalization Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Proposed reproducible MVP lab; analytical fixtures, not empirical market validation.

![Joint learning of CCC curves and generation methods](../figures/Fig-002-Joint-Learning-of-CCC-Curves-and-Generation-Methods.png)

## 1. Purpose

Problem 1A asks whether a seed population of curves can support joint learning of a common structural representation and a method for constructing it. This lab isolates that question from market prediction, trading, online updating and large-population indexing. It provides known transformations, a structural counterexample, a held-out positive example and a runnable reference calculation.

The intended output is `(C*, M*, Q*, R*)`: a common CCC curve, a generation method, scoped qualification evidence and unresolved residuals. A common curve is not necessarily an arithmetic mean. Here a pointwise median is a deliberately simple candidate constructor under a fixed perspective.

## 2. Research questions

- Can independent X and Y framing recover a known shared shape?
- Can the same normalization method remain applicable to a curve that does not belong to the learned family?
- Can the system preserve duration, baseline and original observations rather than confuse normalized equivalence with raw equivalence?
- Can a residual trigger a distinct learning question without automatically creating a qualified method or family?

## 3. Experimental scope and prerequisites

Use Python 3.10 or later, with only the standard library. No market feed, LLM, external service or trading account is required. All timestamps are synthetic elapsed-time coordinates. The complete curve is available before transformation: duration normalization in this lab is retrospective, not causal online processing.

The lab uses a single perspective: relative price displacement against normalized elapsed progress. This perspective intentionally ignores absolute price and duration in the comparison metric, but preserves both as reconstruction metadata. It does not establish that these attributes are irrelevant to other tasks.

## 4. Synthetic data and ground truth

| ID | X | Y | Role | Ground truth |
|---|---|---|---|---|
| A | 0, 10, 20 | 100, 102, 104 | Seed | Linear relative shape |
| B | 0, 20, 40 | 200, 204, 208 | Seed | Same relative shape, different duration and baseline |
| C | 0, 10, 20 | 100, 103, 104 | Negative fixture | Distinct midpoint and transition |
| D | 5, 20, 35 | 50, 51, 52 | Held-out positive | Same relative shape, shifted origin |
| E | 0, 10, 20 | 0, 2, 4 | Invalid for relative-Y method | Zero baseline |

A and B are the only training seeds. C, D and E are evaluation fixtures. Their known labels are used for scoring, not method fitting or threshold adjustment. The dataset is intentionally small and does not provide statistical generalization evidence.

## 5. Candidate transformation registry

Let `x0` and `y0` denote the first observation, and `T = x_last - x0`.

- `M0`: raw X and raw Y (identity baseline).
- `M1`: X duration framing and Y absolute displacement, `u=(x-x0)/T`, `v=y-y0`.
- `M2`: X duration framing and Y relative displacement, `u=(x-x0)/T`, `v=(y-y0)/y0`.
- `M3`: X duration framing and Y endpoint-range framing, `v=(y-y0)/(y_last-y0)`.

All candidates are registered before evaluation. M2 requires a strictly positive baseline in this lab. M3 requires nonzero endpoint displacement. Invalid domains produce explicit residuals, never silent epsilon substitution. The fixed comparison grid is `(0, 0.5, 1)`; no interpolation is needed for the fixtures. Other grids are outside this lab's contract.

M0 and M1 illustrate different comparison spaces; their raw numerical losses must not be compared directly to dimensionless losses without a declared conversion. M3 is a useful baseline but removes endpoint return magnitude from its comparison coordinates. The target perspective requires that magnitude, so M3 is not eligible for selection under this contract. It may be eligible under a different perspective.

## 6. Predeclared qualification contract

The target representation must retain relative endpoint displacement in its comparison coordinates, support a common normalized progress grid, and reconstruct the original sampled coordinates using retained metadata. Seed maximum absolute residual must not exceed 0.005 in relative displacement units (0.5 percentage points). Reconstruction error must be below `1e-9` in the original coordinate units for these fixtures.

The tolerance is an illustrative fixed control setting, not learned from C or D and not recommended for actual markets. Selection uses seed evidence and declared semantic requirements only. Evaluation labels remain outside selection.

## 7. CCC curve construction

For each normalized curve, represent each adjacent pair as an elementary interval CCC containing its support, endpoints, slope and source observation references. At the shared midpoint, represent the transition as the difference between the second and first slopes.

For A and B under M2, the normalized coordinates are `(0,0), (0.5,0.02), (1,0.04)`. Both elementary slopes are 0.04 and the transition is zero. For C the slopes are 0.06 and 0.02, and the transition is -0.04. Thus the direction alone is insufficient to distinguish the curves.

Construct `C*` by taking the pointwise median of A and B at each grid coordinate. Retain source membership and the constructor identifier. Do not replace the raw observations with this representative.

## 8. Reference implementation

Save the following block as `ex001.py` and run `python3 ex001.py`. It implements a narrow, deterministic fixture rather than a production normalization engine.

```python
from math import isfinite
from statistics import median

DATA = {
    'A': ([0, 10, 20], [100, 102, 104]),
    'B': ([0, 20, 40], [200, 204, 208]),
    'C': ([0, 10, 20], [100, 103, 104]),
    'D': ([5, 20, 35], [50, 51, 52]),
    'E': ([0, 10, 20], [0, 2, 4]),
}
GRID = (0., .5, 1.)
TOL = .005
EPS = 1e-9


def transform(curve, method):
    x, y = curve
    if len(x) != len(y) or len(x) < 2:
        raise ValueError('INVALID_LENGTH')
    if not all(isfinite(z) for z in x + y):
        raise ValueError('NONFINITE_OBSERVATION')
    if any(b <= a for a, b in zip(x, x[1:])):
        raise ValueError('INVALID_X_ORDER')
    x0, y0, duration = x[0], y[0], x[-1] - x[0]
    if method == 'M0':
        return tuple(x), tuple(y), (0., 0., 1., 1.)
    if method == 'M1':
        scale = 1.
    elif method == 'M2':
        if y0 <= 0:
            raise ValueError('INVALID_RELATIVE_BASELINE')
        scale = y0
    elif method == 'M3':
        scale = y[-1] - y0
        if scale == 0:
            raise ValueError('ZERO_ENDPOINT_DISPLACEMENT')
    else:
        raise ValueError('UNKNOWN_METHOD')
    return (tuple((z-x0)/duration for z in x),
            tuple((z-y0)/scale for z in y),
            (x0, y0, duration, scale))


def reconstruct(result):
    u, v, (x0, y0, duration, scale) = result
    return ([x0 + duration*z for z in u],
            [y0 + scale*z for z in v])


def residual(a, b):
    if len(a) != len(b):
        raise ValueError('GRID_MISMATCH')
    return max(abs(x-y) for x, y in zip(a, b))


def check_grid(u):
    if residual(u, GRID) > EPS:
        raise ValueError('GRID_MISMATCH')


def representative(vectors):
    return tuple(median(col) for col in zip(*vectors))


def slopes(u, v):
    return tuple((b-a)/(d-c) for a,b,c,d in
                 zip(v, v[1:], u, u[1:]))

# Semantic eligibility is declared before inspecting evaluation data.
# Only M2 preserves relative endpoint displacement in this registry.
selected = 'M2'
seeds = [transform(DATA[i], selected) for i in ('A', 'B')]
for u, v, metadata in seeds:
    check_grid(u)
common = representative([r[1] for r in seeds])
assert all(residual(r[1], common) <= TOL for r in seeds)
print('Representative:', common)

for name in DATA:
    try:
        result = transform(DATA[name], selected)
        u, v, metadata = result
        check_grid(u)
        rx, ry = reconstruct(result)
        assert residual(rx, DATA[name][0]) < EPS
        assert residual(ry, DATA[name][1]) < EPS
        error = residual(v, common)
        s = slopes(u, v)
        member = error <= TOL + EPS
        print(name, 'residual=', round(error, 6),
              'member=', member, 'slopes=', s,
              'transition=', round(s[1]-s[0], 6))
        assert member == (name in ('A', 'B', 'D'))
    except ValueError as exc:
        assert name == 'E' and str(exc) == 'INVALID_RELATIVE_BASELINE'
        print(name, 'ABSTAIN:', exc)

# Baseline comparison: same grid but distinct semantics.
for method in ('M1', 'M2', 'M3'):
    a = transform(DATA['A'], method)[1]
    b = transform(DATA['B'], method)[1]
    c = transform(DATA['C'], method)[1]
    print(method, 'A/B distance=', residual(a,b),
          'A/C distance=', residual(a,c))
```

## 9. Expected analytical results

| Curve | M2 normalized Y | Maximum residual | Decision |
|---|---|---:|---|
| A | 0, .02, .04 | 0 | Seed compatible |
| B | 0, .02, .04 | 0 | Seed compatible |
| C | 0, .03, .04 | .01 | Family membership fails |
| D | 0, .02, .04 | 0 | Held-out fixture compatible |
| E | Undefined | N/A | Abstain |

For M1 the A/B distance is 4 in absolute price units. For M2 it is zero in relative units. For M3 it is zero in endpoint-scaled units; A/C distance is 0.25. These numbers have different meanings and are not a cross-method performance ranking.

## 10. Joint learning output

```yaml
lab_id: EX-001
perspective: relative_displacement_vs_elapsed_progress
training_ids: [A, B]
evaluation_ids: [C, D, E]
common_curve:
  grid: [0.0, 0.5, 1.0]
  values: [0.0, 0.02, 0.04]
  constructor: pointwise_median_v1
method:
  normalization: M2
  construction: pointwise_median_v1
  selection_basis: predeclared_semantic_eligibility_and_seed_fit
  execution_mode: retrospective
qualification:
  status: fixture_only
  tolerance: 0.005
  evidence_scope: synthetic_fixed_grid
  generalization_claim: false
residuals:
  - curve: C
    code: FAMILY_STRUCTURE_MISMATCH
    magnitude: 0.01
  - curve: E
    code: INVALID_RELATIVE_BASELINE
    magnitude: null
```

This is a human-readable example record, not a formally validated serialization schema. The selected method is applicable to C even though C fails the family contract. A single applicable transformation does not imply universal family membership.

## 11. Two-Ways CCC qualification

Forward checks establish shared structure on A/B, successful reconstruction and compatibility of the held-out positive D. Reverse checks challenge the candidate using C and E. C must not be silently warped into the representative; E must not be accepted using an invented denominator. Preserve the evidence and the comparison perspective for each decision.

The fixture suite is a minimal illustration of supporting and contrary evidence, not a complete implementation of the general Two-Ways CCC framework.

## 12. Internal RDI and learning triggers

For C, localize the maximum residual at normalized progress 0.5. Candidate explanations include anchor error, inappropriate tolerance, or a genuinely different transition structure. The residual alone does not establish causality. In this constructed dataset the ground truth is a changed midpoint; a real system would require independent evidence.

A candidate learning problem is: discover a transition-sensitive family predicate that separates persistent shape differences from measurement noise. Its admission requires novelty, a testable objective, evidence and a budget. E suggests a separate applicability problem for zero-baseline observations; do not automatically create a new normalization method when abstention is sufficient.

Neither trigger counts as qualified method acquisition or learning capability reinforcement.

## 13. Conformance checklist

| ID | Test | Expected outcome |
|---|---|---|
| T01 | A/B relative framing | Identical normalized coordinates |
| T02 | X origin shift in D | Identical progress grid |
| T03 | C midpoint difference | Residual 0.01 |
| T04 | C family qualification | Fail at tolerance 0.005 |
| T05 | C method applicability | Pass domain checks |
| T06 | E baseline zero | Explicit abstention |
| T07 | Reconstruction | Error below 1e-9 |
| T08 | C transition | -0.04 |
| T09 | Seed isolation | Only A/B construct representative |
| T10 | Method semantics | M3 not eligible for this perspective |
| T11 | Provenance | Raw values and framing metadata retained |
| T12 | Online boundary | No causal claim from full-duration framing |

T01–T08 are directly exercised or reported by the reference code. T09–T12 also require inspection of the declared experimental contract. Additional negative tests should cover missing values, duplicate timestamps, unequal grids and zero endpoint displacement.

## 14. Extensions and experimental roadmap

1. Generate larger seed and held-out populations with independently sampled baselines, durations, origins and noise. Freeze random seeds and publish generation parameters.
2. Add competing shapes, including equal endpoints with different internal transitions and unequal endpoint returns with similar endpoint-scaled shapes.
3. Compare eligible methods within a common evaluation contract. Measure false merges, false splits, abstentions, reconstruction error and computational cost.
4. Introduce chronological splits and causal framing for online tasks. Never use a future endpoint in an online decision.
5. Compare fixed candidate selection against genuinely learned framing and constructor selection. The current lab does not learn a new transformation formula; it constructs a representative and illustrates constrained method selection from a predefined registry.

## 15. Related specifications and next lab

- [SPEC-001 — Market Curve and Observation Data Model](../specs/SPEC-001-Market-Curve-and-Observation-Data-Model.md)
- [SPEC-002 — X-Y Framing and Transformation Contracts](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-003 — Elementary CCC and Structural Sentence Schema](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-007 — CCC Curve Family and Method Dispatch Schema](../specs/SPEC-007-CCC-Curve-Family-and-Method-Dispatch-Schema.md)
- [SPEC-010 — Internal RDI and Diagnostic Evidence Protocol](../specs/SPEC-010-Internal-RDI-and-Diagnostic-Evidence-Protocol.md)
- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)
- Next: [EX-002 — Independent X-Y Framing Lab](EX-002-Independent-X-Y-Framing-Lab.md).

## 16. Closing principle

Normalize what the declared perspective permits, preserve what the transformation leaves outside that perspective, and let remaining structural differences guide further learning rather than forcing artificial agreement.
