# EX-003 — Elementary CCC Bottom-Up Composition Lab

**Project:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Synthetic executable reference lab; not market validation

![Elementary CCC and bottom-up composition](../figures/Fig-005-Elementary-CCC-and-Bottom-Up-Composition.png)

## 1. Purpose

This lab implements a minimal bottom-up structural construction pipeline. It starts with observed points, constructs elementary CCCs and transition links, qualifies homogeneous merges, and retains heterogeneous compositions when a single homogeneous representation is insufficient. The resulting tree preserves access to the original observations.

The finite-element analogy concerns discretization and assembly only. This lab does not solve a differential equation or claim equivalence to finite-element analysis. Elementary means the smallest declared support in this experiment, not an indivisible universal intelligence unit.

## 2. Research questions

- Can elementary attributes and transition links be computed reproducibly from observations?
- Can a whole-support qualification prevent locally compatible segments from being merged into an incompatible aggregate?
- Can heterogeneous composition preserve distinctions without losing a higher-level representation?
- Can a multi-granularity query recover a complete, non-overlapping frontier?

These questions operationalize portions of MCN-MLP-005 through MCN-MLP-007. The experiment does not establish superiority over conventional piecewise segmentation.

## 3. Synthetic observations and perspective

Use a frozen coordinate frame with unit X spacing and dimensionless Y. All observations are available before this retrospective experiment. No interpolation beyond observed support is permitted. Between observations, assume piecewise linear behavior for this lab only.

| Curve | X | Y | Purpose |
|---|---|---|---|
| H | 0,1,2,3,4 | 0,1,2,3,4 | Uniform positive control |
| T | 0,1,2,3,4 | 0,1,2,4,6 | Transition between two homogeneous regimes |
| C | 0,1,2,3 | 0,1,2.2,3.6 | Chaining counterexample |
| R | 0,1,2,3,4 | 0,1,2,1,0 | Direction reversal |

Freeze the control settings before evaluation: maximum slope spread = 0.25; maximum absolute chord residual = 0.15. These thresholds are illustrative, not learned or market-calibrated. All comparisons use the same frame and units.

## 4. Elementary CCC construction

For consecutive points p_i=(x_i,y_i), p_(i+1), define an elementary node E_i with edge-index support [i,i+1), duration d_i, displacement h_i, slope m_i=h_i/d_i, direction sign(m_i), frame identifier, and observation references. Require finite coordinates and strictly increasing X. Reject malformed observations rather than silently sorting or imputing them.

The half-open support convention counts elementary edges, not physical points. Adjacent nodes share a boundary observation without double-counting an edge.

For T:

| Node | Support | Duration | Displacement | Slope |
|---|---|---:|---:|---:|
| E0 | [0,1) | 1 | 1 | 1 |
| E1 | [1,2) | 1 | 1 | 1 |
| E2 | [2,3) | 1 | 2 | 2 |
| E3 | [3,4) | 1 | 2 | 2 |

## 5. Transition CCC links

For adjacent nodes, define L_i=(E_i,E_(i+1),m_(i+1)-m_i,boundary observation). In T the transition sequence is [0,1,0]. In R it is [0,-2,0]. A link is not merely a pointer: it carries a typed relationship and evidence support. Direction reversal is retained as a distinct transition.

A structural sentence is the ordered alternating sequence of elementary nodes and transition links. A higher-level node may summarize the sentence but must not erase its evidence.

## 6. Whole-support merge qualification

For a candidate support [a,b), calculate:

- duration D=x_b-x_a and displacement H=y_b-y_a;
- chord slope M=H/D (not an unweighted mean for unequal durations);
- slope spread W=max(m_i)-min(m_i) over all elementary edges;
- chord residual Q=max over observed vertices j in [a,b] of |y_j-(y_a+M(x_j-x_a))|.

A homogeneous merge passes only when W <= 0.25 and Q <= 0.15. These tests concern the declared piecewise-linear representation; they cannot certify unobserved behavior. A homogeneous summary is approximate unless Q=0 within numerical tolerance. Raw evidence remains reconstructable through children regardless of summary loss.

For C, slopes [1,1.2,1.4] have adjacent differences 0.2 and 0.2. Both adjacent pairs pass the slope test and have chord residual 0.1. The entire support has spread 0.4 and chord residual 0.2, so it fails both tests. Pairwise compatibility is not transitive.

## 7. Bottom-up algorithm

Initialize the frontier with elementary nodes. Scan adjacent nodes from left to right. If the union passes whole-support qualification, replace the pair with a homogeneous parent retaining both children. Restart the scan after each successful merge. Stop when no adjacent pair passes. If multiple frontier nodes remain, create a heterogeneous root with those ordered children and boundary links. A single frontier node is already the root.

The scan order is a deterministic MVP policy, not an optimal segmentation algorithm. Alternative merge orders can produce different valid trees. A heterogeneous root is a composition, not a failed homogeneous node mislabeled as qualified.

## 8. Executable reference implementation

Python 3.10+; standard library only. Copy the following block into `ex003.py` and run `python ex003.py`. No external data or packages are required.

```python
from dataclasses import dataclass
from math import isfinite, isclose

EPS = 1e-12
SPREAD, CHORD = 0.25, 0.15
DATA = {
    'H': ([0,1,2,3,4], [0,1,2,3,4]),
    'T': ([0,1,2,3,4], [0,1,2,4,6]),
    'C': ([0,1,2,3], [0,1,2.2,3.6]),
    'R': ([0,1,2,3,4], [0,1,2,1,0]),
}

@dataclass(frozen=True)
class Node:
    a: int
    b: int
    kind: str
    duration: float
    displacement: float
    slope: float
    spread: float
    residual: float
    children: tuple = ()
    links: tuple = ()


def validate(x, y):
    if len(x) != len(y) or len(x) < 2:
        raise ValueError('INVALID_LENGTH')
    if not all(isfinite(v) for v in [*x, *y]):
        raise ValueError('NONFINITE_OBSERVATION')
    if any(b <= a for a,b in zip(x,x[1:])):
        raise ValueError('NONINCREASING_X')


def make_node(x, y, a, b, kind, children=()):
    slopes = [(y[i+1]-y[i])/(x[i+1]-x[i]) for i in range(a,b)]
    d, h = x[b]-x[a], y[b]-y[a]
    m = h/d
    q = max(abs(y[j]-(y[a]+m*(x[j]-x[a]))) for j in range(a,b+1))
    links = tuple((c.b, (y[c.b+1]-y[c.b])/(x[c.b+1]-x[c.b])
                   -(y[c.b]-y[c.b-1])/(x[c.b]-x[c.b-1]))
                  for c in children[:-1])
    return Node(a,b,kind,d,h,m,max(slopes)-min(slopes),q,tuple(children),links)


def qualifies(n):
    return n.spread <= SPREAD+EPS and n.residual <= CHORD+EPS


def build(x,y):
    validate(x,y)
    frontier = [make_node(x,y,i,i+1,'ELEMENTARY') for i in range(len(x)-1)]
    while True:
        for i in range(len(frontier)-1):
            l,r = frontier[i:i+2]
            assert l.b == r.a
            n = make_node(x,y,l.a,r.b,'HOMOGENEOUS',(l,r))
            if qualifies(n):
                frontier[i:i+2] = [n]
                break
        else:
            break
    root = frontier[0] if len(frontier)==1 else make_node(
        x,y,0,len(x)-1,'HETEROGENEOUS',frontier)
    return root, tuple(frontier)


def leaves(n):
    return [n] if not n.children else [e for c in n.children for e in leaves(c)]


def check_tree(n):
    if n.kind == 'HOMOGENEOUS':
        assert qualifies(n)
    if n.children:
        assert n.children[0].a == n.a and n.children[-1].b == n.b
        assert all(l.b == r.a for l,r in zip(n.children,n.children[1:]))
        assert isclose(sum(c.duration for c in n.children),n.duration)
        assert isclose(sum(c.displacement for c in n.children),n.displacement)
        assert len(n.links)==len(n.children)-1
        for c in n.children:
            check_tree(c)


def supports(nodes):
    return [(n.a,n.b) for n in nodes]


expected = {'H':[(0,4)], 'T':[(0,2),(2,4)],
            'C':[(0,2),(2,3)], 'R':[(0,2),(2,4)]}
for name,(x,y) in DATA.items():
    root,frontier = build(x,y)
    check_tree(root)
    assert supports(frontier)==expected[name]
    assert supports(leaves(root))==[(i,i+1) for i in range(len(x)-1)]
    assert root == build(x,y)[0]
    print(name, root.kind, supports(frontier),
          'spread=',round(root.spread,6),'residual=',round(root.residual,6),
          'links=',root.links)

x,y=DATA['C']
assert qualifies(make_node(x,y,0,2,'TEST'))
assert qualifies(make_node(x,y,1,3,'TEST'))
assert not qualifies(make_node(x,y,0,3,'TEST'))
assert isclose(make_node(x,y,0,3,'TEST').residual,0.2)
assert build(*DATA['T'])[0].links == ((2,1.0),)
assert build(*DATA['R'])[0].links == ((2,-2.0),)
# Unequal durations: chord slope must be duration-weighted.
assert isclose(make_node([0,1,3],[0,1,5],0,2,'TEST').slope,5/3)
for x,y in [([0,0],[1,2]),([0,1],[1,float('nan')]),([0],[1])]:
    try:
        build(x,y)
    except ValueError:
        pass
    else:
        raise AssertionError('Invalid input accepted')
print('All reference assertions passed.')
```

## 9. Expected results

| Curve | Root kind | Qualified frontier | Root spread | Root chord residual |
|---|---|---|---:|---:|
| H | HOMOGENEOUS | [0,4) | 0 | 0 |
| T | HETEROGENEOUS | [0,2), [2,4) | 1 | 1 |
| C | HETEROGENEOUS | [0,2), [2,3) | 0.4 | 0.2 |
| R | HETEROGENEOUS | [0,2), [2,4) | 2 | 2 |

T preserves the boundary transition +1; R preserves -2. C retains its unresolved gradual slope drift rather than forcing a homogeneous root. The choice of left pair in C is a scan-order decision; the right pair is also valid.

## 10. Multi-granularity retrieval

For T, three valid frontiers are the root [0,4), the two qualified blocks [0,2),[2,4), and four elementary edges. Each covers exactly four edges. Never aggregate a parent and its descendants as independent support. The root is useful as an overview, but its chord alone loses the transition. Drill down to the children and link when the perspective requires it.

A production Variable-size Block Index should index node identity, frame, support, version and parent-child relationships. This reference implementation uses in-memory traversal, not a persistent index.

## 11. Illustrative structural record

```yaml
record_type: CCC_COMPOSITION
curve_id: T
frame_id: frozen-unit-frame-v1
control_id: merge-control-v1
support: [0, 4]
support_semantics: half_open_edge_indices
kind: HETEROGENEOUS
children:
  - {id: T-B01, support: [0, 2], slope: 1.0}
  - {id: T-B23, support: [2, 4], slope: 2.0}
transition_links:
  - {boundary_index: 2, delta_slope: 1.0}
summary: {duration: 4, displacement: 6, chord_slope: 1.5, chord_residual: 1.0}
evidence: {dataset: synthetic-T, observation_indices: [0, 1, 2, 3, 4]}
qualification:
  homogeneous: FAIL
  structural_composition: PASS_SYNTHETIC_CONTRACT
  market_generalization: NOT_TESTED
```

This YAML is illustrative rather than a machine-validated schema. A production record must additionally pin immutable evidence and method versions, qualified control and applicability references.

## 12. Two-Ways CCC qualification

Forward qualification asks whether the aggregate expresses the intended common behavior and satisfies the declared error bounds. Reverse qualification seeks counterexamples: chaining, direction reversal, invalid support, loss of transition evidence, or regression under finer inspection. This is an operational lab interpretation, not a complete implementation of Two-Ways CCC.

Preserve rejected merge evidence. Do not treat a failed merge as a failed curve. A rejected homogeneous representation may be a valid heterogeneous sentence.

## 13. Conformance checklist

| ID | Test | Reference coverage |
|---|---|---|
| CT01 | Strictly increasing X | Executable |
| CT02 | Finite observations | Executable |
| CT03 | Valid input length | Executable |
| CT04 | Exact elementary support coverage | Executable |
| CT05 | Homogeneous whole-support qualification | Executable |
| CT06 | Chaining counterexample rejection | Executable |
| CT07 | Positive transition retained | Executable |
| CT08 | Direction reversal retained | Executable |
| CT09 | Duration and displacement conservation | Executable |
| CT10 | Unequal-duration slope calculation | Executable |
| CT11 | Deterministic tree construction | Executable |
| CT12 | Persistent evidence/version resolution | Future integration |

## 14. Baselines and complexity

Compare against fixed-width segmentation, greedy piecewise-linear approximation, and optimal segmentation under a declared objective. Use identical observations, error contracts and support semantics. Report residuals, number of blocks, transition retention, runtime, memory, and order sensitivity. The current implementation repeatedly scans raw support and restarts after merges; it is intentionally simple and does not promise linear or sublinear runtime. Cached extrema and sufficient statistics may reduce work, but chord residual needs its own correct update contract. Benchmark before claiming efficiency.

## 15. Method learning relay

| Residual | Candidate learning problem |
|---|---|
| Merge order changes frontier | Merge scheduling method learning |
| Fixed thresholds over/under-segment | Control CCC learning |
| Gradual drift fails homogeneous contract | Alternative structural representation learning |
| Transition links insufficient for a task | Link intelligence learning |
| Repeated support scans costly | Incremental summary method learning |

These are candidate triggers, not admitted learning problems or acquired methods. Apply SPEC-012 admission and qualification before counting proliferation. Online updates require SPEC-006 dependency localization and versioned deltas; this offline lab does not implement them.

## 16. Related specifications and next steps

- [EX-002 — Independent X-Y Framing](EX-002-Independent-X-Y-Framing-Lab.md)
- [SPEC-003 — Elementary CCC](../specs/SPEC-003-Elementary-CCC-and-Structural-Sentence-Schema.md)
- [SPEC-004 — Merge and composition](../specs/SPEC-004-Bottom-Up-Merge-and-Composition-Primitives.md)
- [SPEC-005 — Multi-granularity index](../specs/SPEC-005-Multi-Granularity-Tree-and-Variable-Size-Block-Index.md)
- [EX-004 — Homogeneous and heterogeneous composition](EX-004-Homogeneous-and-Heterogeneous-Composition-Lab.md)

Repository links are planned relative paths. The next lab will compare composition policies and qualify their applicability more explicitly. No real-market performance, trading benefit, autonomous method discovery, or superiority over conventional segmentation has been demonstrated here.

**Compose from qualified elementary evidence, preserve the transitions that resist merging, and make every higher-level representation accountable to its underlying support.**
