# EXT-003 — Multi-Plane Control Intelligence and Settings Ecology

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0 | **Date:** 2026-12-08  
**Status:** Research extension; proposed architecture and synthetic reference experiment

![Hierarchical Control CCC Intelligence](../figures/Fig-010-Hierarchical-Control-CCC-Intelligence.png)

## Abstract

This extension investigates control intelligence as a growing structural capability rather than a collection of static configuration values. It develops a multi-plane architecture in which settings, constraints, applicability, evidence, residuals and versions are organized as Control CCCs. The proposed Settings Ecology supports scoped inheritance, cross-plane dependencies, competing control perspectives, independent qualification and reversible evolution. A finite synthetic experiment illustrates why a context-dependent control policy may preserve acquired intelligence more effectively than a single global threshold. The extension distinguishes parameter optimization from reusable control-method learning and identifies endogenous learning problems arising from control conflicts, ambiguity, and lifecycle costs. The architecture is a research proposal, not evidence of autonomous control learning or superiority over established configuration and optimization systems.

## 1. From settings to control intelligence

A setting is a value used by a computation. A control method is a procedure for selecting, resolving, validating or evolving settings. A control CCC is an organized representation of the conditions under which those values and procedures may be used. These three objects must not be conflated.

For example, a maximum slope spread of 0.25 is a setting; choosing a spread threshold using a held-out error criterion is a control method; a versioned record of the threshold, its units, scope, constraints and supporting evidence is a Control CCC. A successful threshold search does not by itself establish a reusable threshold-selection method.

The proposed progression is static settings → scoped configuration → qualified Control CCCs → reusable control methods → growing control ecology. Existing configuration systems, constrained optimization and adaptive control already provide substantial parts of this progression. The research question is whether structural organization and residual-driven learning add measurable value beyond those baselines.

## 2. Control CCC as a computational object

Use the contract established in SPEC-008:

`K = (S, C, A, E, R, V)`

| Component | Meaning |
|---|---|
| S | Typed settings and selection-policy references |
| C | Hard constraints and declared soft objectives |
| A | Applicability predicate, perspective and scope |
| E | Evidence, qualification results and provenance |
| R | Unresolved control residuals and obligations |
| V | Immutable version and dependency references |

A setting definition includes a stable UTN identifier, type, unit, frame, valid domain, inheritance policy and missing-value behavior. A constraint additionally declares its evaluator, required inputs, evaluation phase and authority. A value without a compatible frame or unit is not eligible for silent conversion.

Control CCCs are not necessarily numerical vectors. Boolean constraints, categorical policies, structured predicates and executable method references can coexist. Encodings may accelerate retrieval but do not replace exact constraint evaluation.

## 3. Five planes and their control relationships

| Plane | Control inputs | Evidence returned to control |
|---|---|---|
| Object | Granularity, support, merge bounds | Reconstruction error, transitions, support gaps |
| Knowledge | Family metric, membership threshold | Overlap, uncovered observations, instability |
| Method | Applicability, ranking, execution budget | Domain failure, cost, qualification outcomes |
| Control | Inheritance, constraints, policy selection | Conflicts, infeasible domains, unresolved settings |
| Diagnostic | Localization depth, experiment budget | Competing explanations, repair evidence, uncertainty |

These are logical organizational planes, not necessarily separate services. CDE supplies cross-plane versioned evolution; it is not a sixth independent evidence plane. The Control Plane governs permitted computation but does not acquire authority to rewrite evidence or declare its own success.

A threshold change can affect a composition frontier, which can alter family comparison and subsequent dispatch. Conversely, a family ambiguity can motivate a new control perspective. This feedback is meaningful only when dependencies and evidence are explicit.

## 4. Settings Ecology: organization rather than proliferation of values

A Settings Ecology is a versioned collection of control scopes, contracts, selection methods, dependencies and qualification evidence. Its purpose is to make suitable control intelligence discoverable and reusable without uncontrolled configuration growth.

The primary hierarchy represents scope specialization, not similarity. A separate differential organization may group control contracts with similar behavior. Method dispatch selects applicable control methods. Cross-branch associations represent explicit obligations or shared settings. These relations must remain distinguishable.

A parent may provide defaults and hard bounds. A child may inherit, replace, tighten or conjoin settings only as authorized by the parent and external meta-control. Multiple applicable scopes require a declared resolution policy; ambiguity is a legitimate result. Scope must be established from permitted caller context, not inferred from whichever threshold makes an observation pass.

## 5. Control perspectives and lifecycle

A perspective defines the computational purpose and the information that must be preserved. A compression perspective may favor fewer blocks; a transition-sensitive perspective may demand finer granularity. Neither is universally superior.

The lifecycle is DRAFT → CANDIDATE → QUALIFIED, with SUSPENDED and RETIRED states for subsequent evidence or policy changes. Candidate settings are isolated from production dispatch. Qualification is scoped to the tested contract, not a permanent endorsement. A new version supersedes an older version within the same scope; a new scope is a different organizational operation.

Perspective creation, selection, suspension and consolidation are themselves possible learning tasks. Retain rejected evidence so that later proposals do not repeat already refuted experiments without a changed premise.

## 6. Control closure and external meta-control

![Control Closure and Meta-Control](../figures/Fig-011-Control-Closure-and-Meta-Control-Architecture.png)

Three closure notions are useful: constraint closure propagates supported implications; composition closure checks compatibility of operation contracts; inheritance closure resolves all applicable inherited obligations. A learning feedback loop is not equivalent to mathematical closure.

For a finite candidate set D and supported hard predicates H, the feasible set is `F = {s in D : all h(s) are true for h in H}`. Unknown predicates remain unresolved; they are not silently treated as true. Feasibility does not establish empirical qualification. For cyclic or unsupported evaluators, use bounded evaluation and defer rather than claiming convergence.

External meta-control fixes authorization, protected contracts, resource limits, allowed evaluators and publication requirements for the MVP. It cannot be relaxed by a candidate control method to make its own qualification succeed. Future learning of meta-control requires a separate authority and evaluation boundary.

## 7. Synthetic experiment: scoped settings versus global settings

Consider adjacent unit-duration elementary segments with slopes m. Let W be the maximum whole-support slope spread and Q the maximum endpoint-chord error. A merge passes only if both bounds hold. Use Q = 0.15, external W <= 0.30, and a finite candidate grid W in {0.15, 0.20, 0.25, 0.30, 0.35}. The last value is infeasible.

STANDARD inherits W = 0.25. PRECISION initially uses W = 0.15. The experiment asks whether a scoped revision to PRECISION can improve declared fixture outcomes without altering STANDARD. Scope labels and desired outcomes are supplied independently before evaluation. They are synthetic requirements, not learned market labels.

| Stage | Slopes | Desired merge |
|---|---|---|
| Proposal P1 | 1, 1.18 | yes |
| Proposal P2 | 1, 1.23 | no |
| Proposal P3 | 1, 1 | yes |
| Qualification Q1 | 2, 2.19 | yes |
| Qualification Q2 | 2, 2.24 | no |
| Held-out H1 | 3, 3.17 | yes |
| Held-out H2 | 3, 3.22 | no |
| Held-out H3 | 1, 1.2, 1.4 | no |

Protected STANDARD fixtures are P1 and P2 with desired outcomes yes and yes. Their different requirements demonstrate the importance of declared context. The proposal search selects the feasible W minimizing proposal errors, with smaller W as deterministic tie-breaker. Qualification and held-out fixtures are not used for selection.

## 8. Executable reference experiment

Python 3, standard library only. Save the following block as `control_ecology.py` and run it. All costs and fixtures are synthetic.

```python
from itertools import product
from dataclasses import dataclass

EPS = 1e-9
Q = .15
GRID = (.15, .20, .25, .30, .35)
P = [((1,1.18),True), ((1,1.23),False), ((1,1),True)]
V = [((2,2.19),True), ((2,2.24),False)]
H = [((3,3.17),True), ((3,3.22),False), ((1,1.2,1.4),False)]
S = [((1,1.18),True), ((1,1.23),True)]

def metrics(slopes):
    assert slopes
    y = [0.0]
    for m in slopes:
        y.append(y[-1] + m)
    n = len(slopes)
    return max(slopes)-min(slopes), max(abs(v-i*y[-1]/n) for i,v in enumerate(y))

def merge(slopes,w):
    spread, chord = metrics(slopes)
    return spread <= w+EPS and chord <= Q+EPS

def errors(fixtures,w):
    return sum(merge(m,w)!=label for m,label in fixtures)

@dataclass(frozen=True)
class Generation:
    version: int
    standard: float
    precision: float
    def resolve(self,scope):
        return {'STANDARD':self.standard,'PRECISION':self.precision}.get(scope)

g0 = Generation(0,.25,.15)
feasible = [w for w in GRID if w <= .30+EPS]
w = min(feasible,key=lambda w:(errors(P,w),w))
assert w == .20
assert errors(V,w)==0 and errors(H,w)==0
candidate = Generation(1,g0.standard,w)
assert errors(S,candidate.standard)==errors(S,g0.standard)==0
assert g0.precision==.15 and candidate.resolve('UNKNOWN') is None
assert errors(V,g0.precision)==1 and errors(H,g0.precision)==1
assert not merge((1,1,1,1,1.2,1.2,1.2,1.2),.25)
print('Proposal errors:',[(x,errors(P,x)) for x in feasible])
print('Qualification errors:',errors(V,g0.precision),errors(V,w))
print('Held-out errors:',errors(H,g0.precision),errors(H,w))
print('Protected errors:',errors(S,g0.standard),errors(S,candidate.standard))
print('Global alternatives (precision held-out, standard):',
      [(x,errors(H,x),errors(S,x)) for x in feasible])
# Separate illustrative closure experiment, not the merge contract above.
D=list(product(GRID,(.05,.10,.15)))
D1=[(w,q) for w,q in D if w<=.30+EPS]
D2=[(w,q) for w,q in D1 if q<=.10+EPS]
D3=[(w,q) for w,q in D2 if w+2*q<=.45+EPS]
assert [len(x) for x in (D,D1,D2,D3)]==[15,12,8,7]
assert (.30,.10) not in D3
print('Closure cardinalities:',[len(x) for x in (D,D1,D2,D3)])
```

The separate closure experiment uses an artificial joint constraint W + 2Q <= 0.45 in dimensionless fixture units. It illustrates joint feasibility, not a physically meaningful relationship between arbitrary slope and error units. Seven feasible pairs remain from fifteen; a constraint-first baseline can obtain the same reduction.

## 9. Interpretation and counterexamples

The scoped candidate reduces qualification errors from one to zero and held-out errors from one to zero, while preserving both STANDARD fixtures. These are finite fixture results, not statistical accuracy estimates. A context-dependent conventional rule table can implement the same behavior.

The long-support fixture demonstrates that passing a slope-spread test does not imply passing a chord-error test. The closure experiment demonstrates that individually feasible marginal values need not form a feasible pair. Both counterexamples motivate explicit joint contracts rather than independent threshold tuning.

The experiment constructs a candidate generation in memory; it does not publish a production control version. It neither learns the scope labels nor discovers the candidate grid or selection objective.

## 10. Cross-plane dependency and Internal RDI

When an observed result fails, Internal RDI should distinguish an incorrect setting value, a wrong scope, a missing control capability, an incompatible frame, a stale dependency and a genuine structural difference. A residual is a localization signal, not proof of causal responsibility.

For changed control nodes W and a complete directed dependency graph G, the conservative affected set is W union all downstream nodes reachable from W. Missing dependency information requires broader replay or abstention. A local control edit may have global derived effects.

Controlled experiments pin observation, method, frame, generation and evaluation contract. Compare a setting repair with an unchanged-control replay and competing structural explanations. Reducing rejection counts by relaxing a threshold is not equivalent to reducing numerical residuals. Record both separately.

## 11. CDE evolution and preservation

A proposed control delta declares its base generation, read set, write set, impact set, preconditions, evidence and rollback target. Evaluate in isolation; check hard constraints, forward qualification, reverse counterexamples and protected regressions before publication. A stale base version requires requalification or rejection.

Possible operations include REVISE, SPECIALIZE, BRANCH, COMPLETE, INVALIDATE and RECONSTRUCT. Preserve qualified intelligence unless evidence invalidates it. Rollback restores a logical generation, not external side effects or historical observations. Persistent atomic publication and concurrent reservation are required future engineering tasks.

Illustrative record:

```yaml
control_delta:
  id: ext003-precision-revision
  base_generation: 0
  operation: REVISE
  scope: PRECISION
  setting: max_slope_spread
  before: 0.15
  proposed: 0.20
  protected_scope: STANDARD
  external_upper_bound: 0.30
  qualification_errors: 0
  held_out_errors: 0
  protected_errors: 0
  status: SYNTHETIC_CANDIDATE
```

## 12. From parameter search to control-method learning

A selected value is not a learned method. A reusable control method must specify inputs, scope, candidate construction, selection objective, evidence requirements, cost and failure behavior. Evaluate it on new tasks where the appropriate setting is not already supplied. Compare against fixed settings, grid search, random search, constrained optimization and conventional context-dependent rules under matched budgets.

Possible reusable methods include scope discovery, constraint propagation, setting selection, conflict resolution, experiment selection and control-version consolidation. A method is qualified only within its demonstrated applicability; reuse and reinforcement require separate evidence.

## 13. Endogenous method learning proliferation

Control residuals can motivate new learning problems: conflicting scopes motivate resolution learning; repeated expensive search motivates selection learning; overlapping families motivate perspective selection; unstable controls motivate robustness learning; excessive configuration growth motivates consolidation learning.

Use the SPEC-012 trigger protocol. Admit only distinct, actionable, evidence-grounded problems with bounded resources and acceptance criteria. A repeated parameter trial is not a new learning problem. The proliferation coefficient counts admitted endogenous child problems per processed parent cohort, not intelligence quantity. Qualified reuse must be recorded separately from comparative learning reinforcement.

LLMs may propose control hypotheses or candidate scopes. Their proposals remain untrusted candidates until exact constraints and independent evidence qualify them. Frozen-model inference does not update model parameters. No LLM invocation is performed in this extension.

## 14. Lifecycle economics and ecology governance

A control ecology can become more expensive than the computations it governs. Track acquisition, qualification, storage, dispatch, maintenance and retirement costs. Compare total lifecycle cost with the baseline at matched quality and safety requirements. Do not treat hard constraints as costs that may be traded away.

Consolidate duplicate scopes only when their contracts and protected behavior are compatible. Retire obsolete versions without deleting evidence needed for reproducibility. Maintain explicit ownership and authority boundaries. Monitor ambiguity, abstention, regression, scope count, reuse frequency and unresolved obligations rather than rewarding raw configuration growth.

## 15. Testable hypotheses and baselines

| Hypothesis | Test and falsification direction |
|---|---|
| E3-H1: scoped controls preserve heterogeneous requirements | Compare flat and scoped policies on unseen contexts; reject advantage if flat/contextual baseline matches results at equal cost |
| E3-H2: explicit closure reduces expensive evaluations | Compare exhaustive and constraint-first methods; reject added value if conventional filtering matches lifecycle cost |
| E3-H3: cross-plane RDI improves repair localization | Inject known faults; measure localization, abstention, regressions and cost against dependency-aware debugging |
| E3-H4: qualified control methods improve subsequent learning | Freeze methods before held-out tasks; compare matched budgets, quality and total lifecycle cost |
| E3-H5: control residuals generate useful new learning problems | Compare evidence-driven admission against fixed decomposition and residual rules; measure novelty, qualification and reuse |

Use chronological partitions for market observations, independent task families for transfer, and explicit negative controls. Report uncertainty, failed experiments and resource consumption. No trading prediction or profitability follows from this extension.

## 16. MVP roadmap and cross-domain relay

First implement typed settings, deterministic scope resolution and exact constraints. Next introduce versioned control records and dependency-aware replay. Add isolated qualification and protected regression checks before persistent CDE publication. Then evaluate reusable selection methods and trigger admission under fixed external budgets. Finally compare LLM-assisted proposals with rule-based proposals and test cross-domain transfer.

MI-SESI may consume qualified normalization and dispatch controls; TCI may use channel granularity and cross-section contracts; RDI may use localization and observation budgets. Each target domain requires independent units, applicability and evidence. Safety-critical engineering controls require domain-specific verification and authorization beyond this research MVP.

## 17. Related repository assets and closing principle

- [Structural Control Plane Intelligence](../papers/MCN-MLP-010-Structural-Control-Plane-Intelligence.md)
- [Control Closure and Residual-Driven Settings Learning](../papers/MCN-MLP-011-Control-Closure-and-Residual-Driven-Settings-Learning.md)
- [Control CCC Schema](../specs/SPEC-008-Control-CCC-and-Hierarchical-Settings-Schema.md)
- [Control Closure Protocol](../specs/SPEC-009-Control-Closure-and-Meta-Control-Protocol.md)
- [Hierarchical Control Lab](../examples/EX-008-Hierarchical-Control-CCC-Learning-Lab.md)
- [Control Closure Lab](../examples/EX-009-Control-Closure-and-Search-Space-Reduction-Lab.md)
- [Proliferation Protocol](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md)

These relative links target the planned repository layout and require release-time verification. The reference experiment is finite and deterministic; the broader ecology, persistent transactions, autonomous method discovery and comparative reinforcement remain research proposals.

> Organize settings as qualified control intelligence, preserve their authority and applicability, and learn the methods that govern their selection and evolution without allowing control to qualify itself.
