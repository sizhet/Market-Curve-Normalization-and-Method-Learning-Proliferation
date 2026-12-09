# EXT-008 — Bidirectional Distillation of Proliferation Intelligence

**Research program:** Market Curve Normalization and Method Learning Proliferation (MCN-MLP)  
**Version:** v0.1.0  
**Date:** 2026-12-08  
**Status:** Research extension; executable synthetic demonstration and proposed validation program

![LLM–SI integrated growing intelligence architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

## Abstract

This extension investigates bidirectional transfer between implicit language-model meta-method behavior and explicit structural intelligence. Its target is not merely the transfer of a solution or normalization formula, but the transfer of reusable procedures for discovering, admitting, qualifying, organizing and evolving further learning problems. The proposed architecture combines language-mediated candidate generation, Internal Residual and Directional Intelligence (RDI), Two-Ways CCC qualification, Control CCC, and localized CDE evolution. It distinguishes context-mediated transfer, persistent external structural learning, and actual parameter distillation. A deterministic synthetic experiment illustrates evidence-aware extraction and feedback without claiming that a live LLM has learned or that its parameters have changed. The central hypothesis is that independently qualified bidirectional transfer may improve subsequent method acquisition under matched resource and quality constraints.

## 1. Research motivation

EXT-007 proposes that LLMs may exhibit implicit meta-method behaviors: decomposition, analogy, localization, counterexample generation, experimental design and method completion. MCN-MLP provides explicit objects for representing and testing these behaviors. The question is whether each substrate can improve the other's contribution to further method learning.

The term **distillation** is used here in two carefully separated senses. Structural distillation is the extraction and qualification of reusable behavioral contracts. Parameter distillation is an actual training process in which a student model is optimized using teacher-derived targets. Retrieval, prompting and external memory are transfer mechanisms, not evidence of parameter distillation. Bidirectional transfer need not involve weight updates in either direction.

The research extends Base–Guest Distillation in the SI program: a base provides an established capability and a guest provides complementary evidence or methods. These are roles, not permanent identities. Either LLM or SI can act as proposer, critic, teacher or recipient depending on the task. Neither is automatically an authority on correctness.

## 2. What should be distilled?

| Transfer object | Example | Required qualification |
|---|---|---|
| Solution | Relative displacement of a curve | Correctness for the given input |
| Method | Positive-baseline normalization | Domain, invariants, independent examples |
| Selection method | Choose absolute or relative framing | Applicability and abstention tests |
| Diagnostic method | Distinguish numerical change from acceptance-only change | Controlled replay and negative cases |
| Proliferation method | Convert an evidenced residual into a testable learning obligation | Novelty, actionability, budget and downstream utility |
| Meta-control method | Allocate experiments among competing learning obligations | Authority, quality, cost and termination |

The last two objects are the distinctive focus of this extension. A collection of successful answers is not necessarily a collection of methods; a collection of methods is not necessarily a method-learning capability.

A distilled unit should carry an executable or inspectable contract, not merely a persuasive explanation. A concise public rationale, test trace and counterexample are sufficient; private model reasoning is neither required nor treated as a reliable source of internal mechanism evidence.

## 3. Bidirectional architecture

```mermaid
flowchart TD
  E[Execution evidence and residuals] --> R[Internal RDI]
  R --> L[LLM candidate meta-methods]
  L --> A[SI admission and identity resolution]
  A --> T[Controlled experiments]
  T --> Q[Independent Two-Ways CCC qualification]
  Q -->|Pass| C[CDE and versioned method registry]
  Q -->|Fail or unknown| U[Unresolved evidence]
  C --> P[Scoped feedback package]
  U --> P
  P --> L
  C --> N[Subsequent learning tasks]
  N --> E
  X[Independent meta-control] --> A
  X --> Q
  X --> P
```

The arrows represent data and evidence transfer, not automatic mutual validation. The external authority defines permitted actions, budgets, protected contracts and independent evaluation. The LLM cannot authorize a structural commit simply by endorsing its own proposal; SI cannot declare a teacher response correct solely because it matches a previously stored rule.

## 4. Direction A — LLM to SI

### 4.1 Candidate extraction

Given a residual and a version-pinned execution trace, request a bounded candidate package containing the objective, relevant evidence identifiers, proposed diagnostic or learning operation, applicability conditions, counterexample, acceptance test and estimated cost. A candidate may describe a method, a missing link, a calling path or a control obligation.

Extraction is not qualification. A generated formula, code fragment or test must be treated as untrusted input. In an MVP, map proposals onto allowlisted operations and independently implemented evaluators. Do not execute arbitrary generated code in the host process.

### 4.2 Structural organization

Represent the candidate as a typed CCC or method contract with UTN-compatible identity, version, scope, inputs, outputs, constraints, dependencies and evidence. Organize it through the Method Dispatch structure and associate it with relevant Knowledge and Control CCCs. Similarity-based retrieval may propose matches but cannot establish semantic equivalence.

### 4.3 Qualification and commit

Forward qualification checks expected behavior on independent cases. Reverse qualification seeks counterexamples, prohibited scopes, ambiguous cases and protected regressions. A candidate with unknown mandatory obligations remains unqualified. Only a qualified CDE delta may publish a new registry generation. Preserve failed experiments and superseded versions as evidence, subject to retention and access policy.

## 5. Direction B — SI to LLM

The return channel should transmit compact, scoped evidence rather than an indiscriminate transcript of past reasoning. Useful components include:

- Qualified method contracts and their version identifiers.
- Applicability predicates, abstention rules and known counterexamples.
- Diagnostic residuals and controlled replay outcomes.
- Accepted, rejected and duplicate learning obligations with reasons.
- Protected invariants, authority limits and remaining budget.
- Unresolved questions and the next discriminating experiment.

A retrieval layer selects relevant records for the current task and pins their versions. A frozen LLM may use this package to improve current proposals. Persistence occurs in the external registry, not necessarily in the model. A separate optional training pipeline may use curated records for supervised fine-tuning or teacher–student distillation, with explicit authorization, held-out evaluation and rollback to a prior model version.

Negative evidence is particularly valuable: a failed method, an invalid domain or a rejected shortcut may prevent repeated work. However, rejection is scoped to the tested contract and evidence; it must not become a universal prohibition without justification.

## 6. Distillation contract and lifecycle

Define a transfer record as

$$D=(I,S,T,A,C,E^+,E^-,V,B,U)$$

where I is identity, S and T are source and target roles, A is applicability, C is the computational contract, E+ and E− are supporting and contrary evidence, V is provenance and version, B is resource and authority bounds, and U is unresolved uncertainty.

```yaml
id: diagnostic.acceptance-change@1
source_role: candidate_proposer
source_kind: authored_mock
recipient_role: structural_registry
scope: paired_replay_same_metric_and_frame
contract:
  inputs: [residual_before, residual_after, accepted_before, accepted_after]
  outputs: [NUMERICAL_CHANGE, ACCEPTANCE_ONLY, NO_CHANGE]
  equality_absolute_tolerance: 1.0e-12
  interpretation: descriptive_not_causal
qualification:
  status: qualified_on_synthetic_fixtures_only
  evidence: [Q1, Q2, Q3, Q4]
  protected_contract: normalization_threshold_unchanged
feedback:
  mode: context_retrieval
  parameter_update: false
  allowed_use: propose_next_diagnostic_experiment
```

Lifecycle: PROPOSED → EXTRACTED → CANDIDATE → EVALUATING → QUALIFIED or REJECTED/DEFERRED → PUBLISHED → RETRIEVED → REUSED → REEVALUATED. Publication and reuse are separate events. A later counterexample may suspend the record, invalidate its scope or trigger a branch. A feedback package must not silently revive an invalidated version.

## 7. Market curve case: distilling a diagnostic meta-method

Use the established synthetic relative-normalization setting. A and B have normalized values (0, .02, .04); C has (0, .03, .04). With representative A and tolerance .005, C has supremum residual .01 on the shared piecewise-linear grid. A sandbox tolerance of .012 changes acceptance without changing the residual. This is not evidence that the representation improved.

A candidate diagnostic method D@1 distinguishes a change in measured residual from an acceptance-only change. Its scope requires the same input, reference, metric and frame, except for explicitly declared interventions. It does not identify a cause merely from two scalar residuals.

The SI-to-LLM feedback package can state that relaxing tolerance alone is insufficient evidence of improved normalization, that genuine transition differences must be preserved, and that a further experiment should distinguish a representation problem from a family-membership problem. A later proposer may use that record to avoid repeating an already resolved diagnostic question.

## 8. Executable synthetic reference experiment

The following standard-library program demonstrates extraction into an allowlisted contract, independent authored qualification fixtures, immutable publication, retrieval and later invocation. The two proposers are deterministic authored functions. No LLM is called; the experiment tests the receiver and feedback interface, not the empirical effect of feedback on a model.

```python
from dataclasses import dataclass
from math import isclose, isfinite

TAU = .005
REP = (0., .02, .04)

def normalize(y):
    if y[0] <= 0:
        raise ValueError('positive baseline required')
    return tuple((v-y[0])/y[0] for v in y)

def residual(y):
    return max(abs(a-b) for a,b in zip(normalize(y), REP))

def classify(before, after, accepted_before, accepted_after):
    if not all(isfinite(v) and v >= 0 for v in (before, after)):
        raise ValueError('invalid residual')
    if not isclose(before, after, rel_tol=0, abs_tol=1e-12):
        return 'NUMERICAL_CHANGE'
    if accepted_before != accepted_after:
        return 'ACCEPTANCE_ONLY'
    return 'NO_CHANGE'

@dataclass(frozen=True)
class Contract:
    identity: str
    scope: str
    evidence: tuple

Q = (
    ('Q1', .52, 0., False, True, 'NUMERICAL_CHANGE'),
    ('Q2', .01, .01, False, True, 'ACCEPTANCE_ONLY'),
    ('Q3', .003, .003, True, True, 'NO_CHANGE'),
    ('Q4', 0., .01, True, False, 'NUMERICAL_CHANGE'),
)
H = (
    ('H1', .02, .01, False, False, 'NUMERICAL_CHANGE'),
    ('H2', .004, .004, True, False, 'ACCEPTANCE_ONLY'),
    ('H3', .007, .007, False, False, 'NO_CHANGE'),
    ('H4', .001, .003, True, True, 'NUMERICAL_CHANGE'),
)

def qualify(fixtures):
    return tuple(i for i,b,a,p,q,w in fixtures if classify(b,a,p,q)==w)

# Authored candidate extraction: allowlist, not arbitrary code execution.
proposal = {'operation': 'paired_replay_classifier', 'evidence': ('C', 'TOL')}
assert proposal['operation'] == 'paired_replay_classifier'
assert set(proposal['evidence']) == {'C', 'TOL'}
assert len(qualify(Q)) == len(Q)
g0 = ()
d = Contract('D@1', 'same_metric_frame_reference', qualify(Q))
g1 = g0 + (d,)
assert g0 == () and len(g1) == 1

# Scoped retrieval and actual subsequent invocation.
def retrieve(registry, scope):
    return tuple(c for c in registry if c.scope == scope)

assert retrieve(g1, 'different_metric') == ()
feedback = retrieve(g1, 'same_metric_frame_reference')
assert feedback == (d,)
assert len(qualify(H)) == len(H)

# Protected numerical behavior and counterexample.
a,b,c = (100,102,104), (200,204,208), (100,103,104)
assert residual(a) == residual(b) == 0
r = residual(c)
assert isclose(r, .01, abs_tol=1e-12)
assert classify(r,r,r<=TAU,r<=.012) == 'ACCEPTANCE_ONLY'
assert TAU == .005

# Authored receiver behavior, not measured LLM improvement.
def mock_proposer(package):
    if package:
        return ('test_transition_representation',)
    return ('retest_acceptance_change','test_transition_representation')

assert len(mock_proposer(())) == 2
assert len(mock_proposer(feedback)) == 1
print('Qualification:', len(qualify(Q)), '/', len(Q))
print('Later invocations:', len(qualify(H)), '/', len(H))
print('Protected regressions: 0/2')
print('Authored proposal counts: 2 -> 1 (not an LLM effect)')
```

Expected outputs: qualification 4/4; later invocations 4/4; protected regressions 0/2; authored proposal counts 2 to 1. These counts demonstrate a deliberately programmed interface behavior. They cannot establish generalization, autonomous method discovery, causal diagnostic accuracy, or learning capability reinforcement. The immutable tuple is an in-memory illustration, not a transactional registry. The fixture labels are authored independently of the classifier invocation, but are not independent real-world samples.

## 9. Distilling proliferation rather than merely methods

![Controlled proliferation and reinforcement](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

A proliferation contract maps an execution residual and context to a proposed learning obligation. It should specify the evidence dependency, novelty test, expected information gain, acceptance criterion, resource estimate and termination condition. Example: if a coarse comparison passes but a fine transition fails, propose a granularity-selection experiment rather than simply increasing the acceptance threshold.

The trigger graph records parent problems, attempts, residuals, candidate children, qualification and actual reuse. Duplicate descendants link to a canonical obligation. An unresolved candidate is not a qualified method. A method that generates many children is not necessarily valuable: its descendants may be redundant, expensive or unresolvable.

The cohort ratio k_ML is the number of distinct admitted endogenous child problems attributed to a closed cohort divided by processed parent problems. It is undefined for an empty denominator. Report the attribution rule, observation horizon, deferred obligations and censoring. A higher ratio alone does not establish improvement.

## 10. Language Scaling and representation boundaries

Language Scaling may enable more expressive descriptions, composition, transfer and interactive refinement of methods. The structural return channel may help constrain that expressive capacity with explicit identities and evidence. Neither a longer context nor a larger model is by itself evidence of a better meta-method. Compare matched task distributions and account for tokens, tool calls and external computation.

Language descriptions and CCC encodings can coexist. An embedding may help locate a relevant method but is not its executable contract. Preserve the original evidence and typed semantics. In cross-domain transfer, distinguish shared abstract structure from domain-specific assumptions. Requalify units, constraints and task objectives in the receiving domain.

## 11. Base–Guest and cross-substrate transfer

A base registry may supply a stable method and a guest LLM may propose a refinement. Conversely, a base LLM may provide candidate meta-methods and a guest structural unit may provide verified counterexamples. Multiple guests may disagree; agreement is not independent evidence if they share training data or prompts. Use independent tools and test sets where possible.

A useful relay record includes source and target capabilities, what was transferred, what was not transferred, adaptation cost, protected behavior and unresolved residuals. The target should be allowed to abstain rather than force a transfer across incompatible contracts. The aim is complementary specialization, not compulsory convergence of all intelligence into a single substrate.

## 12. Experimental design for live bidirectional transfer

Use a factorial design with a frozen model and the same independent evaluator. Cross two factors: candidate proposer (LLM versus authored residual rules) and qualified feedback (enabled versus disabled). Add a fixed decomposition baseline. For the LLM arms, use the same model snapshot, sampling policy, token and tool budgets. Compare feedback-enabled retrieval with a token-matched irrelevant or nonqualified-history control, and a persistence-reset ablation. Do not leak qualification or held-out answers into the feedback package.

Separate discovery tasks, qualification tasks and subsequent held-out learning tasks by task family and time. Include unfamiliar synthetic structures, ambiguous scopes, invalid domains, stale records and misleading counterexamples. Randomize arm order where appropriate, isolate registries, repeat stochastic runs and report uncertainty across independent task families. Blinded reviewers should score novelty and usefulness using a prespecified rubric; numerical tests should be automated where feasible.

Measure distinct admitted problems, qualification yield, duplicate rate, correct abstention, protected regressions, subsequent successful method acquisition, compute and wall time, and lifecycle cost. Record failed and deferred attempts. A comparison with a larger context or more compute is not a matched-budget test. Parameter-training arms require a separate frozen-student baseline and fresh evaluation sets.

## 13. Reinforcement and lifecycle economics

Define a matched evaluation utility U that rewards independently qualified method acquisition and penalizes resource consumption and regressions. Mandatory safety, correctness and authority constraints remain hard constraints, not tradeable penalties. Compare U on subsequent learning tasks with and without the transferred capability. Report individual components rather than relying solely on an aggregate score.

For comparable task quality, net lifecycle savings after N reuse batches can be modeled as N(C_b − C_r − C_m) − C_a, where acquisition includes extraction and qualification, reuse includes retrieval and inference, and maintenance includes reevaluation and version management. Positive savings are possible only when reuse savings exceed recurring maintenance. This is an accounting model, not a measured result.

A method can be useful without improving learning capability. Reinforcement requires evidence that later learning tasks are solved better or at lower total cost under matched quality and resource conditions. An increase in proposal volume is insufficient.

## 14. Governance and failure modes

| Failure mode | Required response |
|---|---|
| Circular teacher–student agreement | Independent evidence and evaluators |
| Hallucinated evidence identifiers | Verify against immutable evidence store |
| Stale or revoked feedback | Version pinning, invalidation and retrieval filtering |
| Duplicate problem inflation | Canonical identity resolution and uncertainty handling |
| Overgeneralized negative evidence | Preserve tested scope and contrary cases |
| Prompt injection or unauthorized actions | Treat feedback as data; enforce external authority |
| Feedback homogenization | Preserve competing methods and counterexamples |
| Recursive proliferation without progress | Budget, depth, novelty and termination controls |
| Training contamination or sensitive data leakage | Authorized curated datasets, isolation and provenance |

A feedback record must not contain executable authority. A model-generated instruction cannot change meta-control. CDE commits require independent qualification and conflict detection; rollback restores a logical registry version but cannot undo external effects or already completed training.

## 15. Testable hypotheses

| ID | Hypothesis | Falsifying or limiting result |
|---|---|---|
| EXT8-H1 | Structural extraction improves candidate traceability and qualification reproducibility | No improvement over ordinary typed records under matched effort |
| EXT8-H2 | Scoped qualified feedback reduces redundant learning proposals | Duplicate rate unchanged or useful novelty decreases |
| EXT8-H3 | Negative evidence improves abstention and counterexample handling | More false abstentions or protected regressions |
| EXT8-H4 | Bidirectional transfer improves subsequent qualified method acquisition | No improvement over one-way transfer or matched rules |
| EXT8-H5 | Benefits persist after acquisition and maintenance costs | Lifecycle cost exceeds matched baseline without quality gain |

All hypotheses remain open beyond the finite interface demonstration. The relevant comparison is against strong existing methods, not an artificially weak system with no memory or validation.

## 16. MVP roadmap and research relay

1. Implement typed transfer records, evidence identifiers and versioned registry.
2. Reproduce the synthetic classifier and add malformed, ambiguous and stale-record tests.
3. Implement scoped retrieval and independently controlled feedback packaging.
4. Run live frozen-LLM candidate generation with allowlisted operations and matched baselines.
5. Evaluate one-way versus bidirectional transfer on held-out learning episodes.
6. Add persistent CDE, dependency-aware invalidation and lifecycle cost accounting.
7. Explore optional parameter distillation only after external transfer is independently qualified.

Related MCN-MLP assets: [EXT-007](EXT-007-Implicit-Meta-Methods-and-LLM-Language-Scaling.md), [EXT-006](EXT-006-Method-Learning-Proliferation-and-Branching-Process-Analogy.md), [SPEC-012](../specs/SPEC-012-Method-Learning-Trigger-Graph-and-Proliferation-Protocol.md), [EX-013](../examples/EX-013-LLM-Implicit-Proliferation-Lab.md), [EX-014](../examples/EX-014-Integrated-Market-Curve-Intelligence-Lab.md).

Cross-program relay: LMSI for language-mediated representation; IBMT for imitation and transfer; GRMI for growing rule intelligence; DGML-IFL for counterexample-driven learning; MSCWEA and CICWE for cross-substrate encoding and functional division; RDI for diagnostic localization; TCI and MI-SESI for domain qualification. These are proposed integration directions, not completed cross-repository implementations.

Relevant established baselines include teacher–student knowledge distillation, retrieval-augmented generation, case-based reasoning, program synthesis with tests, experience replay, workflow scheduling and conventional versioned rule registries. Compare their capabilities directly before asserting novelty or superiority. A formal literature review is deferred.

## 17. Conclusion and open residuals

Bidirectional distillation of proliferation intelligence is a research proposal for transferring not only methods but also the procedures that generate and qualify further learning obligations. LLM candidate intelligence and SI evidence organization may complement one another, but neither direction is self-validating. The synthetic demonstration establishes only finite contract and feedback-interface behavior. Live LLM effects, generalization, autonomous discovery, actual parameter distillation and long-term reinforcement remain unverified.

> Distill not only what intelligence has learned, but also how it discovers, qualifies and preserves further intelligence. Let each substrate contribute its complementary capabilities, and let independent evidence govern every transfer.
