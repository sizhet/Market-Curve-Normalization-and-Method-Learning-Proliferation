# MCN-MLP — Testable Hypotheses

**Market Curve Normalization and Method Learning Proliferation**  
Version: v0.1.0 | Date: 2026-12-08 | Status: prospective research protocol

![Research overview](../figures/Fig-001-MCN-MLP-Research-Overview.png)

## 1. Purpose and evidence boundary

This document converts the canonical H01–H12 hypotheses into prospective experiments. It complements [Claims and Evidence](CLAIMS-AND-EVIDENCE.md) and the [Structural Claims Registry](STRUCTURAL-CLAIMS-REGISTRY.md). The canonical statements below retain their identities and wording from MCN-MLP-001. Operational endpoints and thresholds are proposed for review, not reported measurements or retroactively registered criteria.

The existing examples demonstrate finite numerical behavior and protocol mechanics. They do not establish population-level superiority, autonomous discovery, general learning reinforcement, market profitability, or ASI. A successful replay is not independent replication. A negative result is a research residual, not permission to change the acceptance criterion after observing the test data.

## 2. Common experimental contract

Two tracks share a versioned evidence and evaluation layer: Track A (H01–H05) studies curve representation and computation; Track B (H06–H12) studies control, diagnosis, evolution and further learning. Each run pins the dataset snapshot, knowledge-time cutoff, transformation and fitted-state versions, method registry generation, controls, seed, evaluator, hardware and resource limits. Record attempted, rejected, deferred, failed and abstained cases as well as successes.

Use synthetic ground truth first, then independently generated stress cases, then chronological real-data evaluation where authorized. Split by underlying trajectory family or independent episode, not by overlapping windows. Fit transformations and select thresholds on development data only. Qualification and final evaluation are separate. Online tests may use only evidence available at the decision cutoff; retrospective endpoint normalization is a distinct perspective. Retain raw evidence and transformation provenance. Do not silently exclude invalid-domain cases.

### 2.1 Proposed decision policy

For comparative hypotheses, define paired differences at the independent case or episode level. As initial engineering targets, propose a 10% relative improvement in the designated cost or error endpoint, or a 5 percentage-point absolute improvement in a designated success endpoint, with no more than 2 percentage points of degradation in a declared quality endpoint. These margins are illustrative design choices; finalize them using domain requirements and development-only pilots before locking the test. Hard safety, authority, information-preservation and protected-contract obligations have zero tolerated violations in the test suite. Zero observed violations is not proof of universal safety.

Use paired cluster bootstrap intervals or an appropriate paired randomization test, with independent episodes as resampling units. For cost ratios use the ratio of aggregate costs, not an average of unstable per-case ratios. Report absolute effects as well as relative effects; a zero baseline denominator makes a relative effect undefined. For a positive claim require the lower confidence bound to exceed the preregistered benefit margin and the upper bound on quality loss to remain within its margin. An interval entirely below the required benefit, or a verified hard-contract violation, defeats the operational claim in that scope. Overlapping intervals are inconclusive, not proof of equivalence. H07 uses exact finite-set equivalence rather than statistical superiority for soundness. Use Holm adjustment for confirmatory endpoint families, and label exploratory analyses. Determine sample size by development-only variance estimates and power simulation; no sample size is asserted adequate here.

## 3. Track A — Structural curve computation

### H01 — Learnable X–Y framing

**Canonical hypothesis:** Learnable X-Y framing improves structural recovery under admissible transformations; measure recovery and information loss.

**Design:** Generate latent piecewise curves with known time shifts, positive duration changes, amplitude scales, noise and irregular sampling. Include zero anchors, sign reversals, noninvertible transformations and out-of-scope warps as negative controls. Compare raw coordinates, fixed min-max, z-score, duration-relative displacement and a learned selector over the same declared transformation library. A separate oracle knows the generating transformation but is not a deployable baseline.

**Independent variables:** transformation family, selector, noise, sampling and causal versus retrospective frame. **Primary endpoint:** held-out latent shape recovery error on common support (10% relative reduction). **Guardrails:** reconstruction error in original units, preserved duration/amplitude/direction metadata, invalid-domain abstention, no future leakage. Use exact reconstruction checks where invertibility is claimed. Failure to improve recovery, or erasing required distinctions, defeats the scoped claim. EX-001/002 provide finite framing demonstrations, not selector generalization evidence. C1.

### H02 — Structural sentences and alignment

**Canonical hypothesis:** CCC-encoded structural sentences improve cross-curve alignment; compare with numerical representations under matched budgets.

**Design:** Use independently generated trajectories with known segment correspondences, transitions and local insertions. Compare numerical interpolation, DTW with tuned constraints, piecewise descriptors, and CCC node/link structural sentences. Match input information, training access and search budget. Ablate links, encoding, and granularity separately; include a numerical baseline supplied the same slope and transition features.

**Primary endpoint:** correspondence F1 (5 percentage-point improvement); secondary endpoints boundary error, shape residual, compute and abstention. Guard against loss of short transitions and unsupported alignment across gaps. A feature-matched baseline matching or outperforming CCC defeats the proposed incremental advantage in that scope. EX-003/005 illustrate representations and coarse-screen counterexamples. C1/C2.

### H03 — Bottom-up composition

**Canonical hypothesis:** Bottom-up composition reduces construction cost at comparable structural fidelity; compare with recursive top-down methods.

**Design:** Compare left/right greedy merge, minimum-spread greedy, recursive top-down segmentation and exact dynamic programming on tractable cases. Use identical whole-support slope-spread and chord-error contracts, and distinguish homogeneous merging from heterogeneous composition. Vary length, noise, transition density and tolerance. Count preprocessing, indexing, evidence retention and qualification work.

**Primary endpoint:** total construction cost (10% reduction); guardrails: full support coverage, no overlapping frontier, contract compliance, reconstruction error and retained transition evidence. Report block count separately; exact DP is an optimality reference only for its declared block-count objective. EX-004 demonstrates that greedy order can yield three blocks where two suffice. Do not claim universal optimality or asymptotic advantage. C2.

### H04 — Offline–online in-situ growth

**Canonical hypothesis:** Hybrid offline-online growth reduces update cost at comparable quality; compare with full reconstruction.

**Design:** Replay chronological append, late insertion, revision, retraction and policy-change streams. Compare full rebuild, incremental baseline and hybrid top-down localization plus bottom-up propagation. Separate frozen causal frames from endpoint-dependent global frames. Include dependency expansion and fallback costs.

**Primary endpoint:** total update cost per independent stream (10% reduction). Guardrails: semantic equivalence to full replay under pinned policy, evidence consistency, no missed mandatory dependencies, valid historical snapshots. Compare tree identities only where canonical structure is required. Global framing changes may legitimately require reconstruction. EX-006 establishes a restricted append replay demonstration; general locality is unverified. C3.

### H05 — Joint CCC-method learning

**Canonical hypothesis:** Joint CCC-method learning improves reuse on held-out curve groups; compare with fixed normalization pipelines.

**Design:** Compare fixed pipeline, tuned method selector without family organization, family clustering with fixed normalization, and jointly learned family/method registry. Keep the method library and discovery budget matched. Hold out entire curve groups and include novel and ambiguous families. Separate applicability of a method from membership in a CCC family.

**Primary endpoint:** independently qualified reuse coverage (5 percentage-point improvement over the strongest matched baseline); secondary endpoints dispatch cost, false acceptance, ambiguity and new-method acquisition cost. Guard against circular family qualification and silent perspective switching. EX-001/007/014 are finite registry demonstrations. C1.

## 4. Track B — Growing method learning

### H06 — Hierarchical Control CCC

**Canonical hypothesis:** Hierarchical Control CCC reduces unsuccessful settings trials; compare with independent and established configuration search.

**Design:** Compare independent per-scope grid search, shared global settings, random or Bayesian configuration search where suitable, and hierarchical Control CCC with inheritance. Match objective evaluations and information access. Include conflicting scopes, distribution shift and forbidden overrides. Separate learning a setting value from learning a reusable selection method.

**Primary endpoint:** unsuccessful trials per successfully qualified task (10% reduction), with failure rates reported separately; include all overhead and report undefined ratios if no tasks qualify. Guardrails: scope-specific quality, inherited constraints and protected settings. EX-008 demonstrates finite scoped threshold selection. C4.

### H07 — Control closure

**Canonical hypothesis:** Control closure reduces infeasible configurations without eliminating required valid configurations.

**Design:** For finite enumerated domains, compare exhaustive feasibility oracle, constraint-first filtering, standard constraint propagation and proposed closure. Test joint constraints, missing inputs, contradictions and cross-branch obligations. For larger domains use independently checked certificates or explicitly report incomplete search.

**Primary endpoints:** exact equality of retained feasible assignments to the oracle on decidable finite cases, and reduction in expensive objective evaluations relative to exhaustive evaluation. Compare total cost against constraint-first baselines; pruning alone does not establish superiority. Unknown feasibility must remain unknown rather than be accepted or discarded silently. Any required feasible assignment lost defeats soundness for the tested contract. EX-009's 15-to-7 fixture illustrates filtering, not general performance. C4.

### H08 — Internal RDI diagnosis

**Canonical hypothesis:** Internal RDI improves diagnostic localization under known injected faults and ambiguous residuals.

**Design:** Inject wrong anchors, stale sources, wrong controls, missing traces, dependency faults and genuine structural differences. Include multiple simultaneous faults and observationally indistinguishable explanations. Compare trace inspection, rule-based diagnosis, dependency slicing and RDI two-phase localization with controlled experiments. Hide injection labels from the diagnostic system.

**Primary endpoint:** top-k localization recall at fixed k and matched budget (5 percentage-point improvement); report precision, diagnostic cost, false causal attribution and calibrated abstention. Require independent intervention evidence for causal conclusions. A correct repair may increase residual; acceptance changes alone are not numerical improvement. EX-010 provides authored fault fixtures. C5.

### H09 — Localized evolution

**Canonical hypothesis:** Localized evolution reduces modification cost and regression loss relative to broader revision where locality is appropriate.

**Design:** Compare full reconstruction, ordinary dependency-aware incremental revision and RDI-guided CDE. Predeclare local and nonlocal change strata using dependency contracts, not observed performance. Test revision, specialization, branching, invalidation and rollback of logical generations. Include unknown dependencies and concurrent generation conflicts in later implementation tests.

**Primary endpoint:** total modification and requalification cost (10% reduction in local stratum); co-primary regression loss relative to broader revision, with a prespecified noninferiority margin when baseline loss is zero. Require zero protected-contract violations and correct new-scope behavior. Report nonlocal fallback costs separately. Preservation is not immunity from correction. EX-011 demonstrates finite branch preservation, not transactional production CDE. C6.

![Controlled proliferation](../figures/Fig-016-Controlled-Proliferation-and-Learning-Capability-Reinforcement.png)

### H10 — Endogenous learning problems

**Canonical hypothesis:** Method learning generates distinct, actionable new learning problems beyond fixed task decomposition.

**Design:** Freeze a baseline decomposition before execution. Compare it with residual rules and evidence-dependent trigger generation under the same receiver, parent tasks and budget. Independent reviewers, blinded to proposer, judge novelty relative to the accessible registry, evidence relevance, actionability and nonduplication. Predeclared trigger rules may discover endogenous problems if the actual obligation depends on execution evidence. Mere paraphrases and planned subtasks do not count.

**Primary endpoint:** distinct independently accepted endogenous obligations per processed parent, with a proposed minimum gain of 0.2 per parent over fixed decomposition and no degradation in acceptance precision beyond the quality margin. Record cohort closure, shared-child attribution, censoring and costs. Report k_ML by generation, not as a measure of intelligence. A higher count of unsupported or duplicate proposals is not support. EX-012/013/014 and EXT-006/009 demonstrate finite admission mechanics or qualitative observations; actual autonomous discovery remains open. C7, L1.

### H11 — Learning capability reinforcement

**Canonical hypothesis:** Newly qualified methods improve later learning performance on independent tasks under matched resources.

**Design:** Acquire and qualify a diagnostic or learning method on discovery tasks. Freeze the registry. Randomize independent later learning episodes between qualified reuse, registry reset, and a strong direct-rule baseline. Match evidence, tools, compute, time and evaluator; prevent access to held-out answers. Include acquisition and maintenance in lifecycle analysis. Distinguish applying an existing task solution from acquiring a new qualified method on a later task.

**Primary endpoint:** proportion of later episodes acquiring a new independently qualified method within fixed budget (5 percentage-point gain); secondary endpoint cost per qualified acquisition, transfer coverage, quality and lifecycle value. A separate cost-reduction hypothesis can be registered before evaluation. Report failures and abstentions. Require no protected regression and independent qualification. If reuse merely solves known tasks or fails to improve later learning, L4 is not supported. EX-012 and EXT-008 illustrate authored methods and cost/feedback interfaces, not independent L4 evidence. C7, L4.

### H12 — LLM-assisted proliferation and SI organization

**Canonical hypothesis:** LLM-assisted inference produces useful learning triggers, and explicit SI organization improves their qualification and reuse.

![LLM and SI architecture](../figures/Fig-018-LLM-SI-Integrated-Growing-Intelligence-Architecture.png)

**Design:** Use a factorial comparison: frozen LLM versus fixed residual-rule proposer; basic evidence receiver versus SI receiver with explicit identity, qualification and persistent registry. Add fixed decomposition and persistence-reset controls. All arms retain the same independent evaluation and authority gate. Pin model version, prompts, context access, sampling parameters, tool access and total resource budget; record model failures and repeat stochastic runs. Evaluate unseen problem families and perturb wording to test transfer rather than memorized templates.

**Co-primary endpoints:** (a) independently accepted useful endogenous triggers per processed parent at matched budget (proposed gain 0.2); (b) independently qualified reuse coverage on later tasks (5 percentage-point gain for SI organization). Require both effects for the compound claim, and report proposer-by-receiver interaction and separate ablations. Include token, latency, tool and human review costs. A mock proposer cannot establish either live LLM effect. Observable behavioral transfer does not establish a particular internal neural mechanism or parameter update. EX-013 and EXT-007/008 provide interface demonstrations. C8; L1–L3, with L4 evaluated separately under H11.

## 5. Measurement dictionary

| Metric | Definition / unit |
|---|---|
| Shape residual | Declared distance on matched support; units and perspective pinned |
| Preservation loss | Reconstruction or task-relevant information loss in original units |
| Qualified reuse coverage | Eligible held-out requests served by independently qualified methods / all eligible requests |
| Protected regression | Violated protected obligations / tested protected obligations |
| k_ML,g | Distinct admitted endogenous children attributed to closed cohort g / distinct processed parents in g |
| Qualification yield | Distinct independently qualified method candidates / distinct evaluated candidates |
| Learning success | Later independent episodes acquiring a new qualified method / assigned episodes |
| Lifecycle cost | Acquisition + qualification + execution + maintenance + review + retirement costs |

Zero denominators are undefined, not zero. Count shared children once using a frozen attribution rule; record deferred children and observation horizons. Report eligibility criteria before outcomes, and include abstention coverage. Cost units must be declared; proxy work units are not wall-clock measurements. Report uncertainty at the independent episode level, not the number of windows, tokens or repeated calls.

## 6. Experiment record and evidence governance

```yaml
experiment_id: H11-E01
protocol_version: 0.1.0-draft
status: PLANNED
claim: C7
hypothesis: H11
independent_unit: later_learning_episode
arms: [qualified_reuse, registry_reset, direct_rule]
primary_endpoint: new_qualified_method_acquisition_rate
proposed_absolute_margin: 0.05
quality_loss_margin: 0.02
protected_violations_allowed: 0
split_manifest_hash: null
registry_generation: null
evaluator_version: null
resource_budget: null
sample_size: null
analysis_plan_locked: false
results: null
```

Null fields must be resolved before confirmatory execution. Record positive and contrary evidence, scope, artifact hashes, environment, raw outcomes and evaluator decisions. Use Internal RDI to locate failed assumptions or missing methods. A CDE revision creates a new protocol version and a new held-out evaluation; it must not rewrite the previous result. Qualification reviewers must not merely accept the proposer’s own assessment. LLM outputs and human agreement are candidate evidence, not independent proof.

## 7. Minimal executable decision-rule fixture

The following standard-library example tests only the proposed decision semantics, using invented confidence bounds and contract flags. It does not execute H01–H12 or estimate any confidence interval.

```python
from math import isfinite

def decide(lo, hi, margin, quality_upper, quality_margin, violations):
    if not all(isfinite(x) for x in (lo, hi, margin, quality_upper, quality_margin)):
        raise ValueError('nonfinite input')
    if lo > hi or margin < 0 or quality_margin < 0 or violations < 0:
        raise ValueError('invalid input')
    if violations or hi < margin:
        return 'DEFEATED_IN_SCOPE'
    if lo > margin and quality_upper <= quality_margin:
        return 'SUPPORTED_IN_SCOPE'
    return 'INCONCLUSIVE'

assert decide(.07,.12,.05,.01,.02,0) == 'SUPPORTED_IN_SCOPE'
assert decide(.01,.04,.05,.01,.02,0) == 'DEFEATED_IN_SCOPE'
assert decide(.03,.09,.05,.01,.02,0) == 'INCONCLUSIVE'
assert decide(.07,.12,.05,.03,.02,0) == 'INCONCLUSIVE'
assert decide(.07,.12,.05,.01,.02,1) == 'DEFEATED_IN_SCOPE'
print('Five decision-rule fixtures passed.')
```

Quality upper bounds exceeding the margin prevent support; without a lower bound they do not alone establish inferiority. A real analysis must use the registered adjusted confidence intervals and complete quality evidence. The finite-set H07 oracle test is separate.

## 8. Execution sequence and stop rules

1. Freeze identifiers, scopes, evaluation contracts and data manifests.
2. Replay existing examples; retain hashes and negative fixtures.
3. Implement H01–H05 comparative synthetic experiments with independent generators.
4. Implement H06–H09 fault, control and evolution comparisons.
5. Implement H10 trigger admission and independent novelty review.
6. Run H11 independent later-learning experiments, including lifecycle accounting.
7. Run H12 live-model factorial comparisons, then restricted cross-domain replication.

Stop or defer when authority, evidence availability, resource limits or evaluator integrity fails. Do not expand budgets autonomously. Real-market deployment and trading outcomes require separate research protocols. Cross-domain replication is necessary before broad generalization; ASI remains an open research horizon, not an endpoint established by these tests.

## 9. Relay and research principle

The next relay should finalize baseline implementations, domain-specific margins, independent fixture generators, statistical power and cost accounting. The highest-priority unresolved theoretical obligation is H11: whether acquired intelligence improves subsequent independent learning, rather than merely increasing the number of methods or proposals. H12 investigates complementary LLM–SI contributions without presupposing a neural explanation.

**Preserve acquired intelligence, localize new computation, and enable qualified intelligence to generate further intelligence. Let independently reproducible evidence determine whether that further intelligence improves learning itself.**
