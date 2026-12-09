# EX-002 — Independent X-Y Framing Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Synthetic reference experiment; not market validation

![Independent X-Y framing and information preservation](../figures/Fig-003-Independent-X-Y-Framing-and-Information-Preservation.png)

## 1. Purpose

This lab isolates the contribution of X framing and Y framing to curve comparison. It extends EX-001 from joint candidate selection to a factorial experiment in which each axis transformation can be selected separately. The central distinction is between independent transformation contracts and dependent downstream structural attributes. The lab tests numerical behavior, not autonomous discovery of new formulas or trading performance.

## 2. Research questions

1. Which differences disappear under X framing alone, Y framing alone, or their combination?
2. Which structural differences survive the transformations?
3. How do slope and transition CCC attributes depend on both axes?
4. Can original duration, origin, baseline and amplitude be recovered from retained transformation state?
5. When does a framing become unsuitable for causal online use?

## 3. Synthetic population

All coordinates are exact synthetic values. X is elapsed time in arbitrary time units; Y is a synthetic price level.

| Curve | X | Y | Role |
|---|---|---|---|
| A | 0,10,20 | 100,102,104 | Reference |
| B | 0,20,40 | 200,204,208 | Time and price scaling |
| C | 0,10,20 | 100,103,104 | Shape counterexample |
| D | 5,20,35 | 50,51,52 | Origin and scale transfer |
| F | 0,5,20 | 100,102,104 | Internal timing counterexample |
| G | 0,10,20 | 100,104,108 | Relative amplitude counterexample |
| E | 0,10,20 | 0,2,4 | Invalid relative baseline |

A and B are design seeds; C–G and E are challenge cases, not independent statistical samples. Their expected behavior is specified before execution. F distinguishes sample order from elapsed time; G distinguishes shape from relative amplitude.

## 4. Independent framing contracts

X candidates:

- X0: identity, `u=x`.
- X1: origin shift, `u=x-x0`.
- X2: duration scaling, `u=(x-x0)/T`, where `T=xlast-x0>0`.

Y candidates:

- Y0: identity, `v=y`.
- Y1: absolute displacement, `v=y-y0`.
- Y2: relative displacement, `v=(y-y0)/y0`, requiring `y0>0` for this price-domain contract.
- Y3: signed endpoint displacement scaling, `v=(y-y0)/(ylast-y0)`, requiring a nonzero endpoint displacement. This can erase direction when the denominator is negative; direction must be retained separately and this perspective must not be used for direction-sensitive comparison without additional checks.

The twelve combinations are a finite candidate registry, not twelve newly learned methods. Every combination records its units, domain, fitted state and intended invariances. No silent epsilon or missing-value substitution is allowed.

## 5. Factorial comparison protocol

For each X-Y pair, transform A and each challenge curve. Compare piecewise-linear interpolants on the union of their knots, but only when their transformed support endpoints match. Otherwise report SUPPORT_MISMATCH rather than silently extrapolating or comparing only the overlap. On matching supports the maximum absolute difference on the union of knots is the exact supremum difference for these interpolants.

The tolerance of 0.005 applies only to the dimensionless relative displacement perspective X2/Y2. Other perspectives report distances in their own units; their magnitudes are not directly ranked. Exact coincidence is a descriptive property, not a universal qualification criterion.

## 6. Expected controlled contrasts

| Contrast | Expected observation |
|---|---|
| A/B, X0/Y2 | Support mismatch remains |
| A/B, X2/Y0 | Price level difference remains; residual 104 |
| A/B, X2/Y1 | Absolute amplitude difference remains; residual 4 |
| A/B, X2/Y2 | Exact coincidence |
| A/D, X2/Y2 | Exact coincidence despite origin and scale changes |
| A/C, X2/Y2 | Residual 0.01 |
| A/F, X2/Y2 | Residual 0.01 at normalized time 0.25 |
| A/G, X2/Y2 | Residual 0.04 |
| A/G, X2/Y3 | Exact coincidence; amplitude excluded from comparison |
| A/E, X2/Y2 | Domain rejection |

A/F illustrates why alignment by sample index is not equivalent to time normalization. A/G illustrates why endpoint scaling is unsuitable when relative amplitude is part of the target CCC contract.

## 7. Structural attribute dependency

For differentiable separable transformations `u=fX(x)` and `v=fY(y)`, where the denominator is nonzero,

`dv/du = (fY'(y)/fX'(x)) * dy/dx`.

For X2/Y2 the multiplier is `T/y0`. For elementary piecewise-linear segments, the same relation holds exactly for these affine transformations. Nonlinear transformations require recomputation under the declared interpolation convention.

| Curve | Raw slopes | X2/Y2 slopes | Transition delta |
|---|---|---|---|
| A | 0.2,0.2 | 0.04,0.04 | 0 |
| B | 0.2,0.2 | 0.04,0.04 | 0 |
| C | 0.3,0.1 | 0.06,0.02 | -0.04 |
| F | 0.4,0.133333 | 0.08,0.026667 | -0.053333 |
| G | 0.4,0.4 | 0.08,0.08 | 0 |

A homogeneous slope predicate must declare its framing and units. Changing either axis invalidates cached dependent attributes unless their exported contracts can be shown unchanged.

## 8. Executable reference implementation

Python 3 standard library only. Save the following block as `ex002.py` and run `python3 ex002.py`. No network, market data or third-party packages are required.

```python
from math import isclose, isfinite
from bisect import bisect_right

CURVES = {
    'A': ([0,10,20], [100,102,104]),
    'B': ([0,20,40], [200,204,208]),
    'C': ([0,10,20], [100,103,104]),
    'D': ([5,20,35], [50,51,52]),
    'F': ([0,5,20], [100,102,104]),
    'G': ([0,10,20], [100,104,108]),
    'E': ([0,10,20], [0,2,4]),
}

def frame(curve, xm, ym):
    x, y = curve
    if xm not in ('X0','X1','X2') or ym not in ('Y0','Y1','Y2','Y3'):
        raise ValueError('UNKNOWN_METHOD')
    if len(x) != len(y) or len(x) < 2 or not all(map(isfinite, x+y)):
        raise ValueError('INVALID_OBSERVATION')
    if any(b <= a for a,b in zip(x,x[1:])):
        raise ValueError('NON_INCREASING_X')
    T, d = x[-1]-x[0], y[-1]-y[0]
    if ym == 'Y2' and y[0] <= 0:
        raise ValueError('INVALID_RELATIVE_BASELINE')
    if ym == 'Y3' and d == 0:
        raise ValueError('ZERO_ENDPOINT_DISPLACEMENT')
    xo = 0 if xm == 'X0' else x[0]
    xs = T if xm == 'X2' else 1
    yo = 0 if ym == 'Y0' else y[0]
    ys = y[0] if ym == 'Y2' else d if ym == 'Y3' else 1
    u = [(z-xo)/xs for z in x]
    v = [(z-yo)/ys for z in y]
    state = dict(xo=xo,xs=xs,yo=yo,ys=ys,duration=T,
                 baseline=y[0],endpoint_delta=d,x_origin=x[0],
                 xm=xm,ym=ym)
    return u,v,state

def reconstruct(f):
    u,v,s = f
    return ([z*s['xs']+s['xo'] for z in u],
            [z*s['ys']+s['yo'] for z in v])

def interp(u,v,t):
    if not u[0] <= t <= u[-1]:
        raise ValueError('OUTSIDE_SUPPORT')
    i = min(bisect_right(u,t)-1,len(u)-2)
    return v[i]+(v[i+1]-v[i])*(t-u[i])/(u[i+1]-u[i])

def residual(a,b):
    u,v,_ = a; w,z,_ = b
    if u[0] != w[0] or u[-1] != w[-1]:
        return None
    return max(abs(interp(u,v,t)-interp(w,z,t))
               for t in sorted(set(u+w)))

def slopes(f):
    u,v,_ = f
    return [(b-a)/(d-c) for a,b,c,d in zip(v,v[1:],u,u[1:])]

def compare(name,xm,ym):
    return residual(frame(CURVES['A'],xm,ym),frame(CURVES[name],xm,ym))

for xm in ('X0','X1','X2'):
    for ym in ('Y0','Y1','Y2','Y3'):
        row = []
        for name in CURVES:
            try:
                f = frame(CURVES[name],xm,ym)
                original = reconstruct(f)
                assert all(isclose(a,b,abs_tol=1e-10) for aa,bb in zip(original,CURVES[name]) for a,b in zip(aa,bb))
                r = compare(name,xm,ym)
                row.append('SUPPORT' if r is None else f'{r:.6f}')
            except ValueError as e:
                row.append(str(e))
        print(xm,ym,*row,sep=' | ')

assert compare('B','X0','Y2') is None
for name,xm,ym,want in [
    ('B','X2','Y0',104),('B','X2','Y1',4),
    ('B','X2','Y2',0),('D','X2','Y2',0),
    ('C','X2','Y2',.01),('F','X2','Y2',.01),
    ('G','X2','Y2',.04),('G','X2','Y3',0)]:
    assert isclose(compare(name,xm,ym),want,abs_tol=1e-10)
for name in ('A','B','C','D','F','G'):
    f = frame(CURVES[name],'X2','Y2')
    raw = slopes(frame(CURVES[name],'X0','Y0'))
    assert all(isclose(a*f[2]['duration']/f[2]['baseline'],b,abs_tol=1e-10)
               for a,b in zip(raw,slopes(f)))
for curve,xm,ym,code in [
    (CURVES['E'],'X2','Y2','INVALID_RELATIVE_BASELINE'),
    (([0,1],[2,2]),'X2','Y3','ZERO_ENDPOINT_DISPLACEMENT'),
    (([0,0],[1,2]),'X2','Y2','NON_INCREASING_X')]:
    try:
        frame(curve,xm,ym)
    except ValueError as e:
        assert str(e)==code
    else:
        raise AssertionError(code)
# Appending changes earlier duration-normalized coordinates.
old = frame(CURVES['A'],'X2','Y2')
new = frame(([0,10,20,30],[100,102,104,106]),'X2','Y2')
assert isclose(old[0][1],.5) and isclose(new[0][1],1/3)
print('All reference assertions passed.')
```

## 9. Information preservation

All valid transformations in this lab are invertible on the original sampled coordinates given the fitted state, within floating-point tolerance. This is conditional reconstruction, not proof that the transformed comparison preserves every economically meaningful attribute. For example, A and G coincide under X2/Y3 while their relative endpoint changes differ. Retain the original samples, fitted state, transformation version and excluded attributes. Resampling or aggregation would require a separate preservation contract.

## 10. Offline versus online framing

X2 and Y3 depend on a terminal observation. If the endpoint is not yet known, these are retrospective transforms or explicitly provisional prefix transforms, not fixed causal features. Appending A with `(30,106)` changes its earlier normalized midpoint from 0.5 to 1/3. A frozen externally declared horizon can avoid that particular global dependency, but defines a different method. Y2 can be causal when its baseline is known and frozen at the decision time. Record observation time, availability time and fitted-state version. Never evaluate a historical decision using a future endpoint.

## 11. Example joint learning record

```yaml
record_id: ex002-framing-001
perspective: elapsed_progress_relative_displacement
candidate_method: {x: X2, y: Y2}
fit_scope: per_curve_completed_window
mode: retrospective
reference: A
qualification:
  metric: piecewise_linear_supremum
  tolerance: 0.005
  tolerance_units: relative_displacement
  positive_cases: [B, D]
  counterexamples: [C, F, G]
  domain_rejected: [E]
  status: synthetic_contract_only
preservation:
  original_observations: retained
  fitted_state: retained
  reconstruction: conditional
residuals:
  - {curve: F, type: INTERNAL_TIMING_DIFFERENCE}
  - {curve: G, type: RELATIVE_AMPLITUDE_DIFFERENCE}
```

## 12. Method learning and control relay

A framing registry should distinguish method definition, fitted state and transformed result. Candidate selection must be driven by the declared invariance contract rather than by minimum numerical distance across incompatible units. A Control CCC can specify required invariances, protected attributes, admissible methods, tolerance units and online mode. A residual may trigger learning of timing-sensitive predicates, amplitude-sensitive comparison, framing applicability or causal horizon selection. Each trigger is a candidate learning problem subject to SPEC-012 admission, not an automatically acquired method.

## 13. Conformance checklist

- [ ] All twelve framing combinations are enumerated.
- [ ] X and Y method identifiers are independently recorded.
- [ ] Support mismatch is explicit; no extrapolation is performed.
- [ ] Relative baseline and endpoint displacement domains are checked.
- [ ] Valid sampled coordinates reconstruct within numerical tolerance.
- [ ] A/B and A/D coincide under X2/Y2.
- [ ] C and F retain shape and timing residuals respectively.
- [ ] G retains amplitude residual under X2/Y2.
- [ ] X2/Y3 coincidence does not imply amplitude equivalence.
- [ ] Slope dependency is verified on both axes.
- [ ] Endpoint-dependent framing is marked retrospective or provisional.
- [ ] No cross-unit distance ranking or market-performance claim is made.

## 14. Baselines and future experiments

Compare against index-based alignment, fixed-window normalization, z-score scaling and dynamic time warping using independently specified invariance and preservation criteria. Add irregular sampling, noise, missing observations, negative endpoint displacement, flat curves and chronological holdouts. Measure false merges, false splits, reconstruction error, computation and update cost. This tiny synthetic population cannot estimate generalization or demonstrate superiority to established methods. Future method learning should search over candidate transformations and their applicability predicates using separate training and qualification evidence.

A follow-up lab should compare fixed-window slicing, extrema-boundary slicing, and anchor-centered P/V/C slicing with optional inflection refinement and filler compression. Compare coarse-head retrieval against full-detail retrieval, with the same evidence and candidate budget. Include plateaus, steep transitions, missing observations, noisy extrema, overlapping supports, and pairs with identical heads but different internal attributes. Measure anchor/support accuracy against declared references, candidate recall, alignment residual, protected information loss, compression ratio, evidence reads, runtime and online confirmation delay. Verify upstream evidence retrieval and downstream dependency tracking. No results are asserted for this proposed experiment.

### Companion-Run Evaluation of Y-Framing Methods

A further recommended experiment is to execute multiple Y-framing candidates over the same market curve observations and structural CCC representations.

Candidate methods should include start-relative, global-range, peak–valley, cliff-relative, endpoint-relative, and multi-anchor framing, together with an unnormalized baseline where applicable.

The experiment should compare structural alignment quality, candidate retrieval recall, information preservation, residual behavior, noise sensitivity, downstream scoring consistency, and total computational cost.

Particular attention should be given to whether different curve families and computational tasks favor different framing methods, and whether accumulated comparative evidence can improve subsequent normalization method dispatch.

The experiment should also compare full materialization of transformed curves with lazy, plugin-driven transformation over a shared evidence substrate. Online evaluations must use only reference values available at the declared knowledge-time cutoff.

## 15. Related specifications

- [EX-001 — Synthetic Seed Pattern Normalization Lab](EX-001-Synthetic-Seed-Pattern-Normalization-Lab.md)
- [SPEC-002 — X-Y Framing and Transformation Contracts](../specs/SPEC-002-X-Y-Framing-and-Transformation-Contracts.md)
- [SPEC-003 — Elementary CCC and Structural Sentence Schema](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-006 — Online Localization and In-Situ Delta Protocol](../specs/SPEC-006-Online-Localization-and-In-Situ-Delta-Protocol.md)
- [SPEC-008 — Control CCC and Hierarchical Settings Schema](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [SPEC-012 — Method Learning Trigger Graph and Proliferation Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)

## 16. Closing principle

**Select X and Y framing independently where their contracts permit, recompute their coupled structural consequences, preserve excluded information, and let meaningful residuals guide further method learning.**
