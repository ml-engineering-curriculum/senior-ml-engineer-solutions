# exercise-04 — Retraining Cadence and Data Flywheel (Reference Solution)

Paired exercise: `lessons/mod-302-ml-systems-architecture/exercises/exercise-04-retraining-cadence-and-data-flywheel.md`.

## 1. Solution overview

This exercise produces `retraining-and-flywheel.md` — a plan a senior ML engineer writes to answer two coupled questions for one surface: (1) **when do we retrain this model?** and (2) **where does the next training set come from, and how do we keep getting more of the right data over time?** The two questions are coupled because a retraining cadence is only as good as the data that fuels it: scheduled retraining on a stale label stream is scheduled regression; event-triggered retraining with no data flywheel is a one-shot rescue. The plan commits the surface team to a *policy* (when retraining fires), a *mechanism* (how the training data arrives), and a *measurement* (how we tell whether the retrain was worth doing).

The artefact has eight parts:

1. **Context** — the surface, the model, the trigger for writing the plan, the "do nothing" counterfactual.
2. **Retraining-trigger panel** — four triggers in a fixed order: (a) **scheduled** (cadence-based), (b) **drift-triggered** (data distribution shift), (c) **performance-triggered** (model-quality SLI breach), (d) **event-triggered** (named external events — new product launch, regulatory change, corpus refresh). Every plan commits to a *combination*; pure-scheduled and pure-drift-triggered plans are usually anti-patterns.
3. **Data flywheel design** — how new labeled data arrives. Four canonical shapes: (i) **passive logging** (serving logs + outcome joins), (ii) **active labeling** (annotation queue), (iii) **feedback-loop labels** (user action is the label), (iv) **synthetic / model-generated** (teacher-student, LLM-as-labeler). The plan names which shapes feed the retrain and how feedback-loop bias is controlled.
4. **Retrain budget** — the engineer-time, compute, and annotation budget per retrain cycle. Retrains have costs; plans that do not name them over-promise cadence.
5. **Decision test** — how we tell whether a given retrain shipped an improvement: the pre-retrain offline eval, the post-retrain offline eval, the live A/B (ties to `mod-306/exercise-01`), and the "did we save ourselves vs. the previous model" decision rule.
6. **Guardrails and rollback** — SLOs that must stay green through retrain (fairness slices, safety probes, guardrail metrics), and the rollback path if the retrain regresses.
7. **Governance posture** — Model Card re-issue (ties to `mod-309/exercise-01`), lineage update (`mod-309/exercise-02`), fairness-slice refresh (`mod-309/exercise-03`), red-team / threat model refresh cadence (`mod-309/exercise-04`).
8. **Review cadence and revisit signals** — when the retraining *plan itself* is re-reviewed; what signals force a plan revision.

The exercise exists because the retraining cadence is the single architectural decision that most determines whether a model is a one-off launch or a *running system*. A model that is never retrained decays silently against distribution shift; a model that is retrained every night on an unexamined label stream is a model that embeds its own feedback loops into every subsequent version. A data flywheel without a cadence is a data warehouse; a cadence without a flywheel is wishful thinking. NIST AI RMF GOVERN grounds the plan as the governance instrument that binds the surface team to a retraining policy; MAP grounds the trigger and flywheel-risk framing; MEASURE grounds the decision test; MANAGE grounds the rollout, rollback, and revisit cadence.

## 2. Worked answer / implementation

### 2.1 Context

- **Surface and model.** One surface, one model. A plan debating two models is two plans badly made.
- **Trigger for writing the plan.** A launch, an incident (last retrain was 6 months ago and quality regressed), an audit finding (no retrain cadence documented; `mod-308/exercise-01`), a product change, a regulatory requirement (`mod-309`).
- **"Do nothing" counterfactual.** Usually: the current cadence (often implicit or absent) continues. A plan that cannot say what "do nothing" looks like has not grounded its investment.
- **Scope boundary.** What is in-scope (the one model) and what is out-of-scope (shared components, upstream model vendors, downstream surfaces).
- **Prior art.** Compute mode (`exercise-01`), feature store (`exercise-02`), skew-fix status (`exercise-03`), eval harness (`mod-305/exercise-01`), SLI document (`mod-307/exercise-01`).

### 2.2 Retraining-trigger panel

Four triggers, every plan addresses each as *in-combination*, *explicitly deferred*, or *not applicable with reason*. The best plans combine two triggers; pure single-trigger plans are usually too brittle.

**(a) Scheduled retraining** fires on a cadence — weekly, monthly, quarterly. Simple, predictable, easy to operationalise; blind to whether a retrain is *needed*. Over-cadence wastes compute and annotation budget; under-cadence lets the model drift.

- **When scheduled works alone.** Stable distributions, cheap retrains, cheap misses. Example: a regression on a slowly-evolving corpus with a weekly 20-minute retrain.
- **When scheduled fails alone.** Any surface where the distribution can shift faster than the cadence; any surface where retrain cost is non-trivial.

**(b) Drift-triggered retraining** fires when a drift SLI (feature PSI, label PSI, prediction distribution shift) breaches a threshold. Fires when the model's inputs have changed, before quality necessarily has.

- **When drift-triggered works.** The model's quality is sensitive to feature distribution and the feature distribution is observable with low false-alarm rate.
- **When drift-triggered fails.** Drift SLIs are noisy; false positives trigger unnecessary retrains; false negatives miss the regressions. The response to drift is sometimes not retrain — it may be investigate (why did the distribution shift? is it a skew bug, ties to `exercise-03`?).

**(c) Performance-triggered retraining** fires when a quality SLI (NDCG, AUC, pass-rate) breaches a threshold or burns its error budget (ties to `mod-307/exercise-01`). Fires when the *outcome* has already regressed.

- **When performance-triggered works.** Quality SLIs have low measurement noise and sufficient traffic to detect regression within the acceptable response time.
- **When performance-triggered fails.** Low-traffic surfaces (too little signal for fast detection), low-latency label arrival (labels may take days; by the time the SLI trips, the regression has been live for a week).

**(d) Event-triggered retraining** fires on named external events — new product launch that materially changes traffic composition, a regulatory change requiring a re-training on a new corpus, a corpus refresh from the data provider, a sister-team shipping a feature whose semantics changed.

- **When event-triggered works.** Events are named in advance; the plan documents the trigger-event list and assigns an owner.
- **When event-triggered fails.** Events are not predicted; plans with an open-ended event list are a plan that will not fire.

**Recommended combinations.** The most common well-designed plans combine *scheduled baseline + drift floor + performance ceiling + named events*: a cadence that fires monthly to keep the model fresh, a drift floor that accelerates the next retrain if PSI breaches 0.3, a performance ceiling that fires an emergency retrain if the primary SLI breaches its SLO, and a named event list for product launches / regulatory changes. Every retrain, no matter the trigger, passes the same decision test (§2.5) before shipping.

### 2.3 Data flywheel design

Four canonical shapes. Most surfaces use a mix, with one primary.

**(i) Passive logging.** Serving logs (feature values + predictions) are joined with outcome data (clicks, purchases, resolutions, downstream metrics) to produce training examples. Cheap per-example; prone to selection bias (we only see outcomes for predictions we served, which were filtered by our policy). The flywheel compounds — a model trained on its own serving log converges toward the policy it already had.

- **Bias controls.** Explicit exploration arm (random or ε-greedy serving on a slice); importance-sampling weights (inverse-propensity scoring); counterfactual eval (ties to `mod-305/exercise-01`); periodic sanity audit vs. an unbiased comparator set.

**(ii) Active labeling.** An annotation queue filled from production samples (by stratified sampling, hard-case mining, disagreement sampling, uncertainty sampling). Expensive per-example; the only shape that gets out-of-distribution labels.

- **Queue design.** Named sampling strategy (not "we pick what looks interesting"); named stratification (languages, geographies, item categories, user cohorts); named label guidelines and annotator training; named inter-annotator agreement target (e.g., κ ≥ 0.75); rotation to catch annotator drift.
- **Budget realism.** Named annotator-hours/quarter; the budget does not expand to fit desire.

**(iii) Feedback-loop labels.** User action is the label — a click is a positive, a reject is a negative. Cheap, dense, timely; feedback-loop bias is the dominant risk. The model shapes the user experience, which shapes the labels, which shape the next model.

- **Bias controls.** Diverse exposure (not only top-K); position-debiased labels (click-through rate conditional on position, propensity-weighted); periodic comparison with (ii) active labels; stratified eval slices that measure performance *outside* the model's current exposure (ties to `mod-305/exercise-01`).

**(iv) Synthetic / model-generated labels.** Teacher-student (a larger model labels data for a smaller one), LLM-as-labeler (an off-the-shelf LLM produces labels that would otherwise be annotator work). Cheap; prone to *teacher bias* and to inheriting the teacher's errors systematically.

- **Bias controls.** Named cross-check with a human-labeled set (what is the agreement rate on a held-out slice?); explicit tolerance (e.g., "teacher labels accepted where agreement ≥ 0.9 against human-labeled subset; else routed to human"); fairness re-evaluation specifically for cohorts underrepresented in the teacher's training (ties to `mod-309/exercise-03`); value-chain documentation per NIST AI 600-1 (the teacher model becomes part of the lineage).

### 2.4 Retrain budget

Named numbers, not categories.

- **Engineer-time per retrain cycle.** Preparing data, launching the job, reading the decision-test outputs, shipping or not shipping. "~2 engineer-days/retrain, 0.5 engineer-days/retrain for shipping, 0.5 engineer-days/retrain for not shipping, and one recurring 0.2 FTE for flywheel operation."
- **Compute per retrain cycle.** Named GPU hours / budget envelope. A "retrain monthly" plan with no compute budget hits the quota wall in month three.
- **Annotation budget per cycle.** For flywheel shapes (ii) and (iv-human-cross-check). Named annotator-hours / quarter.
- **Decision-test budget.** The eval harness run (`mod-305/exercise-01`), the live A/B (`mod-306/exercise-01`). Running a two-week A/B at every retrain is a budget choice; retrains that skip the A/B are retrains whose shipping decision is offline-only.
- **Total cadence math.** Sum of per-cycle cost × cadence ≤ quarterly budget. If the math does not work, the cadence is too aggressive.

### 2.5 Decision test (did the retrain improve the model?)

A retrain is *not* automatically shipped. The decision test gates every retrain, no matter the trigger.

- **Offline eval against the fixed harness** (`mod-305/exercise-01`). Point estimate + 95% CI on the primary SLI and the fairness-slice table. New model must beat the current model on the primary SLI by at least `delta_offline` (a named threshold reflecting measurement noise), and must not regress any fairness slice by more than `delta_slice` (a named threshold, typically = the harness's slice MDE).
- **Guardrail sweep.** Safety probes (`mod-309/exercise-04`), schema-validity on structured outputs, refusal rate, no new unsafe exemplars triggered. Below SLO → retrain is rejected.
- **Shadow mode.** The retrained model runs in shadow (observes production inputs, logs predictions) for a named window (typically 24–72 h, longer for low-traffic surfaces). Shadow SLIs — latency, error rate, feature parity — must be green.
- **Live A/B** (`mod-306/exercise-01`). Powered at design time for the minimum detectable effect. Decision rule published up-front: ship if the A/B hits the MDE on the primary SLI and no guardrail metric regresses beyond its tolerance. The rule is published *before* the test runs, not after.
- **Decision rule.** The ship/no-ship decision is a function of the offline + guardrail + shadow + A/B outputs. Published up front; not relitigated when the numbers come in. If the retrain fails the decision test, it is *not* shipped, and the failure is logged for the next flywheel review (perhaps the flywheel needs more exploration, better labels, fewer teacher calls, etc.).

### 2.6 Guardrails and rollback

- **Fairness guardrail** (`mod-309/exercise-03`). The fairness-slice table is re-run as part of §2.5; a retrain that widens any slice gap beyond `delta_slice` is not shipped.
- **Safety guardrail** (`mod-309/exercise-04`). Red-team / adversarial probe-pack run against the retrained model; regression against the previous model on safety probes is a block. For generative surfaces, OWASP ML Top 10 and MITRE ATLAS tactics applicable to the surface are rerun (prompt-injection, data-poisoning, model-inversion).
- **Operational guardrail** (`mod-307/exercise-01`). Latency p95, error rate, feature parity rate (ties to `exercise-03`); regression blocks ramp.
- **Rollback.** Feature-flag the model version; progressive ramp with canary burn-rate alarms; one-liner rollback to the previous version on breach. Retain the previous version warm for at least one retrain cycle, so a rollback does not require a cold start.

### 2.7 Governance posture

- **Model Card** (ties to `mod-309/exercise-01`). Every retrain that ships triggers a Model Card re-issue: updated §§ "Training data", "Intended use", "Monitoring", "Fairness evaluation", "Known limitations", and the version bump. Model Card expiry is set so that the *next* retrain's cadence is the next re-review date — the cadence and the card expiry are aligned, not out of phase.
- **Data Statement / lineage** (ties to `mod-309/exercise-02`). The training-data manifest for the new model is signed; the data flywheel's shapes and sources are enumerated in the Data Statement; teacher-model dependencies (shape iv) are recorded in value-chain lineage per NIST AI 600-1.
- **Fairness slice refresh** (ties to `mod-309/exercise-03`). The fairness slice table is re-computed and the gap-vs-waiver decisions refreshed.
- **Threat model refresh** (ties to `mod-309/exercise-04`). The red-team probe pack is reviewed for whether the new model requires new probes (new capability, new modality) or whether existing probes remain representative.
- **Incident registry.** If the retrain was triggered by an incident, the fix is linked; if the retrain itself produced regression (caught in §2.5, blocked from shipping), the near-miss is registered.

### 2.8 Review cadence and revisit signals

The plan itself is reviewed at a cadence. Revisit signals that force an off-cycle plan update:

- A trigger fires but the decision test blocks every attempted retrain — the flywheel is not producing a viable training set.
- A guardrail threshold (`delta_slice`, `delta_offline`) is re-litigated more than once per quarter — the thresholds are mis-set and need re-grounding.
- The annotation budget is exceeded in two consecutive quarters — the active-labeling queue is not well-sized.
- A new data shape is introduced (e.g., the surface starts accepting a new modality) — the flywheel must be re-designed, not patched.
- A regulatory or governance change (`mod-309`) requires a corpus audit that the current flywheel cannot produce.

Expiry: the plan is unconditionally re-reviewed at a named date (typically one year, matching the Model Card expiry cadence).

### 2.9 Illustrative worked example (not a real system)

> **Illustrative plan** — retraining cadence and data flywheel for `search-ranking-v4`, following the skew fix in `exercise-03` and the partial feature-store adoption in `exercise-02`. Composite for calibration.

```markdown
# Retraining plan: `search-ranking-v4`

## §1. Context
- Surface + model: `search-ranking-v4`, user-ranking for internal search.
- Trigger: `exercise-03` skew-fix landed 2026-12-15; retrained model to
  consume new feature definitions. No documented retrain cadence prior.
- Do-nothing: model is static; drift against traffic composition
  resumes; next regression is predicted around 2027-Q2.
- Scope: this model only; shared embedding model out-of-scope.
- Prior art: `mod-302/exercise-01` kappa compute mode;
  `mod-302/exercise-02` partial adopt; `mod-302/exercise-03` skew-fix.

## §2. Triggers
- (a) Scheduled: monthly baseline retrain (first Tuesday).
- (b) Drift-triggered: feature PSI > 0.3 on any top-10 feature over a
  rolling 7-day window, or prediction PSI > 0.3 → accelerate next retrain
  to within 2 weeks of alert.
- (c) Performance-triggered: NDCG@10 burn > 50% of monthly SLO budget
  → emergency retrain path, deadline 1 week.
- (d) Event-triggered: new queue launch in search product, new languages
  added to the surface, corpus refresh by `team-data-platform`.
- Default retrain is scheduled (a); (b)/(c) accelerate; (d) adds an
  off-cycle retrain.

## §3. Data flywheel
- Primary: (iii) feedback-loop labels — click-through on ranked results,
  propensity-weighted by position (position debias per
  `mod-305/exercise-01`).
- Secondary: (ii) active labeling — 400 annotator-hours/quarter for
  stratified sampling across (language × queue × user-cohort) slices,
  with disagreement sampling to catch hard cases.
- Audit set: (ii) active-labeled gold set, 2 k examples, refreshed
  quarterly, used for the §5 decision test's offline eval.
- Bias controls:
  - 5% random exploration arm (uniform ranking) on 1% of traffic for 1 h/week.
  - Inverse-propensity weights on feedback-loop labels; max weight cap at 10.
  - Fairness-slice eval on every retrain run against the active-labeled gold
    set (independent of serving selection).

## §4. Retrain budget
- Engineer-time: 0.4 FTE recurring for flywheel ops; ~2 engineer-days per
  retrain for shipping path, 0.5 engineer-days for non-shipping path.
- Compute: 40 GPU-h/retrain × 12 scheduled retrains/year + ~6
  drift/performance accelerations = ~720 GPU-h/year.
- Annotation: 400 annotator-hours/quarter (= 1 600/year).
- A/B: 2-week A/B per shipped retrain; ~4 A/B slots/quarter capacity
  reserved on `mod-306/exercise-02` platform.

## §5. Decision test
- Offline: harness run on the fixed slice table.
  `delta_offline`: NDCG@10 improvement ≥ 0.005 (95% CI half-width 0.003).
  `delta_slice`: no fairness slice gap widening > 0.02 absolute.
- Guardrails: safety probe pack (`mod-309/exercise-04`) regression ≤ 0;
  schema-validity ≥ 99%; latency p95 unchanged.
- Shadow: 48 h shadow at 100% traffic; feature parity (`mod-302/exercise-03`
  SLI) ≥ 99.9%.
- Live A/B: 2 weeks, powered for NDCG@10 MDE of 0.5%. Ship if
  (a) NDCG@10 meets or exceeds offline estimate within CI, AND
  (b) no guardrail regresses beyond tolerance.
- Rule published before A/B start: do not relitigate rule post-hoc.

## §6. Guardrails and rollback
- Fairness: slice gap ≤ 0.02 absolute on fairness table, else block ship.
- Safety: `mod-309/exercise-04` probe pack must pass at ≥ previous model.
- Op: latency p95 within 5% of prior; feature parity ≥ 99.9%.
- Rollback: feature-flag to prior version; prior kept warm 1 retrain cycle.

## §7. Governance
- Model Card re-issue on every shipped retrain; expiry aligned to
  next scheduled retrain + 30-day grace.
- Data Statement updated with feedback-loop labels + active-labeled
  queue stats + exploration arm design.
- Fairness slice table refreshed; waivers reviewed.
- Threat model refresh: quarterly; red-team probe set re-reviewed if
  surface capability changes.
- Incident registry: close `inc-2026-11-14` with first scheduled retrain
  landing the new feature definitions.

## §8. Review cadence
- Plan review: quarterly.
- Revisit signals: decision test blocks ≥ 2 consecutive retrains;
  `delta_offline` / `delta_slice` relitigated > 1x/quarter; annotation
  budget overrun 2 quarters; new modality added; `mod-309` change
  requires a corpus audit.
- Expiry: unconditional revisit 2027-12-15 (1 year).
```

### 2.10 Lightweight retraining-plan linter

```python
# retraining_plan_lint.py
"""Lint a retraining + data-flywheel plan for structural completeness."""

import re
import sys


REQUIRED_SECTIONS = [
    "Context", "Triggers", "Data flywheel", "Retrain budget",
    "Decision test", "Guardrails", "Governance", "Review cadence",
]
REQUIRED_TRIGGERS = ["schedul", "drift", "performance", "event"]
REQUIRED_FLYWHEEL_SHAPES = [
    "passive logging", "active labeling",
    "feedback.loop", "synthetic",
]
REQUIRED_GOVERNANCE = ["model card", "lineage|data statement", "fairness", "threat model|red.?team"]
REQUIRED_DECISION_TEST = ["offline", "shadow", "a/b|live"]


def lint(text: str) -> list[str]:
    errors: list[str] = []
    lowered = text.lower()
    for s in REQUIRED_SECTIONS:
        if s.lower() not in lowered:
            errors.append(f"missing section: {s}")
    for t in REQUIRED_TRIGGERS:
        if not re.search(t, lowered):
            errors.append(f"trigger not addressed: {t}")
    for f in REQUIRED_FLYWHEEL_SHAPES:
        if not re.search(f, lowered):
            errors.append(f"flywheel shape not addressed: {f}")
    for g in REQUIRED_GOVERNANCE:
        if not re.search(g, lowered):
            errors.append(f"governance artefact not named: {g}")
    for d in REQUIRED_DECISION_TEST:
        if not re.search(d, lowered):
            errors.append(f"decision-test stage missing: {d}")
    if not re.search(r"delta_offline|delta_slice|mde|threshold", lowered):
        errors.append("ship-decision thresholds not named")
    if not re.search(r"rollback|feature.flag", lowered):
        errors.append("rollback mechanism not named")
    if not re.search(r"budget", lowered):
        errors.append("retrain budget not quantified")
    if not re.search(r"revisit|expir", lowered):
        errors.append("no revisit signal / expiry")
    if not re.search(r"nist ai rmf|govern|map|measure|manage", lowered):
        errors.append("NIST AI RMF not cited")
    return errors


if __name__ == "__main__":
    text = open(sys.argv[1]).read()
    errs = lint(text)
    for e in errs:
        print(f"retraining-lint error: {e}")
    sys.exit(1 if errs else 0)
```

## 3. Validation steps

1. **§1 pins one surface + one model**; cross-surface plans are two plans badly made.
2. **§1 names a dated trigger and a "do nothing" counterfactual.**
3. **§2 addresses all four triggers** (scheduled, drift, performance, event) — each in-combination, explicitly deferred, or marked not-applicable with a reason. Pure single-trigger plans are flagged.
4. **§2 names drift thresholds (PSI) and performance thresholds (SLO burn-rate)** as *numbers*, not as adjectives.
5. **§3 names a primary flywheel shape and the bias controls** for that shape. Feedback-loop plans must name exploration, propensity weights, and an unbiased audit comparator.
6. **§3 names an annotation budget** if shapes (ii) or (iv) are in play.
7. **§3 names teacher-model dependencies** if shape (iv) is in play, including the value-chain lineage entry.
8. **§4 names engineer-time, compute, and annotation budgets** in concrete numbers; total cadence math does not exceed quarterly budget.
9. **§5 decision test includes offline eval, guardrail sweep, shadow mode, and live A/B** with named MDE and `delta_offline` / `delta_slice` thresholds *published before* the A/B runs.
10. **§5 decision rule is a function of the outputs**, published up front — the plan commits to not relitigating the rule post-hoc.
11. **§6 names fairness, safety, operational guardrails** with numeric thresholds; rollback mechanism and warm-prior-version retention named.
12. **§7 names Model Card re-issue cadence aligned with retrain cadence** (card expiry = next retrain + grace).
13. **§7 names lineage / Data Statement update obligations**, including teacher-model value-chain lineage (shape iv).
14. **§7 names fairness-slice refresh and threat-model refresh** on retrain cycle.
15. **§8 names review cadence, revisit signals, and an expiry date.**
16. **NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) cited** against the sections it grounds.
17. **Static checks pass:** `retraining_plan_lint.py` returns exit 0.

```bash
grep -ciE "schedul|drift|performance|event"                 retraining-and-flywheel.md
grep -ciE "passive logging|active labeling|feedback|synthetic" retraining-and-flywheel.md
grep -ciE "offline|shadow|a/b|live"                         retraining-and-flywheel.md
grep -ciE "delta_offline|delta_slice|mde|threshold"         retraining-and-flywheel.md
grep -ciE "rollback|feature.flag"                           retraining-and-flywheel.md
grep -ciE "revisit|expir"                                   retraining-and-flywheel.md
grep -ciE "model card|data statement|fairness|threat model|red.?team" retraining-and-flywheel.md
grep -ciE "nist ai rmf|govern|map|measure|manage"           retraining-and-flywheel.md
```

## 4. Rubric / review checklist

- [ ] §1 pins one surface + one model.
- [ ] §1 names a dated trigger and the "do nothing" counterfactual.
- [ ] §2 addresses all four triggers (scheduled, drift, performance, event); pure single-trigger plans are justified or re-worked.
- [ ] §2 names drift and performance thresholds as numbers.
- [ ] §3 names a primary flywheel shape and at least one secondary.
- [ ] §3 names feedback-loop bias controls (exploration arm, propensity weights, unbiased audit comparator) if shape (iii) is primary.
- [ ] §3 names annotation budget if shapes (ii) or (iv-cross-check) are in play.
- [ ] §3 names teacher-model dependencies and value-chain lineage if shape (iv) is in play.
- [ ] §4 budgets are concrete numbers (FTE, GPU-h, annotator-hours, A/B slots); total ≤ quarterly budget.
- [ ] §5 decision test includes offline eval, guardrail sweep, shadow mode, live A/B; `delta_offline`, `delta_slice`, MDE published before A/B start.
- [ ] §5 decision rule is a published function of the outputs, not relitigated post-hoc.
- [ ] §6 fairness, safety, operational guardrails have numeric thresholds.
- [ ] §6 rollback mechanism is named; previous version is kept warm for ≥ 1 retrain cycle.
- [ ] §7 Model Card re-issue cadence aligned with retrain cadence.
- [ ] §7 lineage / Data Statement update (incl. teacher-model value-chain entry if applicable) and fairness slice refresh scheduled.
- [ ] §7 threat-model refresh cadence scheduled (OWASP ML Top 10 / MITRE ATLAS applicable).
- [ ] §8 review cadence, revisit signals, and an expiry are named.
- [ ] NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) cited against relevant sections; NIST AI 600-1 referenced for generative-model value-chain lineage.
- [ ] OWASP ML Top 10 (ML02 Data Poisoning for flywheel-injection exposure; ML05 Model Theft for teacher-model exposure) cited where applicable.
- [ ] MITRE ATLAS (AML.T0019 Poison Training Data) cited for generative / retrieval surfaces where flywheel ingestion is adversarially addressable.
- [ ] Cross-module references: `mod-302/exercise-01-03`, `mod-305/exercise-01`, `mod-306/exercises-01-02`, `mod-307/exercise-01`, `mod-309/exercises-01-04`.

Review-weighted points for grading:

- §1 context + trigger + counterfactual clarity: 5%
- §2 trigger-panel completeness + numeric thresholds: 15%
- §3 flywheel shape + bias-control rigour + annotation / teacher-model lineage: 20%
- §4 budget realism: 10%
- §5 decision test rigour (all four stages; thresholds published up front; rule not relitigated): 20%
- §6 guardrail numeric thresholds + rollback + warm-prior retention: 10%
- §7 governance cadence alignment + lineage / fairness / threat-model refresh: 10%
- §8 revisit signals + expiry: 5%
- Standards and cross-module references: 5%

## 5. Common mistakes

- **Pure scheduled retraining on an unexamined label stream.** Monthly retrains on a feedback-loop label stream *compound* the model's own biases every month. The retrain feels productive; the surface slowly tilts. Scheduled retraining without a drift floor and without flywheel-bias controls is anti-pattern.
- **Pure drift-triggered retraining.** Drift is a lagging signal of *input distribution change* that may or may not matter to the model. A drift alarm without a decision test behind it fires unnecessary retrains and gaslights the team into retraining on noise. Drift accelerates the next retrain; it does not replace the decision test.
- **Flywheel "design" that is actually "log everything, we'll figure it out."** A flywheel is a design, not a volume. The named shapes, the named sampling strategy, the named bias controls are the design.
- **Feedback-loop labels without exploration.** Without an exploration arm (random or ε-greedy on a slice), the training set converges to "what we already served, which users clicked" — a strictly narrower policy than the current model. Each retrain tightens the exposure further. Exploration is a budget cost, not an afterthought.
- **Position-biased click labels.** Unweighted click labels treat position-1 click-through-rate as the label for position-1 and never compensate for the fact that position 1 gets clicks because it is position 1. Propensity-weighted click labels are table stakes; unweighted labels are a bug.
- **Active-labeling queue without a stratification plan.** Annotators labeling "interesting" examples label the examples the annotator finds interesting, which correlates with the annotator's cohort. Stratified sampling (`language × geography × cohort × model-uncertainty`) is the design; "interesting" is not.
- **LLM-as-labeler with no cross-check.** A teacher LLM producing labels inherits the teacher's biases into every subsequent student. A cross-check against a human-labeled gold set, with a published agreement threshold, is required. Value-chain lineage per NIST AI 600-1 names the teacher model as part of the student's lineage.
- **Decision test with post-hoc rule.** A ship rule chosen after the A/B result is a rule that justifies shipping. The rule is published up front, with the thresholds, and is not relitigated when the numbers come in.
- **Offline eval only, no live A/B.** Offline/online quality gaps are systematic (ties to `exercise-03`); offline-only decisions ship regressions. Low-traffic surfaces may substitute a longer shadow + a smaller A/B, but the structure is retained.
- **Shadow mode skipped.** A retrained model that passes offline but fails shadow (feature parity regression, latency regression) is a model that would have shipped an outage. Shadow is cheap; skipping it is not.
- **Guardrail thresholds with no numbers.** "Fairness must not regress" is not a threshold; `delta_slice ≤ 0.02 absolute on any fairness-table row` is. Thresholds that cannot be computed in CI are thresholds that will be re-litigated at decision time.
- **No rollback muscle.** Retrains ship, retrains regress, retrains need to roll back. A plan that does not name the feature-flag mechanism and the warm-version retention is a plan that will discover the rollback muscle during the first regression.
- **Model Card expiry out of phase with retrain cadence.** A Model Card that expires 6 months into a monthly retrain cadence is a Model Card that has been re-issued five times without re-review; each re-issue extends the expiry without the triggering re-review. Align the card expiry with the retrain cadence + a short grace period.
- **Teacher-model lineage missing.** Shape-(iv) flywheels inherit the teacher's lineage. The Data Statement and NIST AI 600-1 value-chain documentation must name the teacher; auditors downstream will ask.
- **No adversarial exposure on the flywheel.** On surfaces that ingest user-controlled content, the flywheel is an attack surface (OWASP ML02 Data Poisoning; MITRE ATLAS AML.T0019). The plan names the ingestion gates, the sampling bias controls, and the threat-model refresh cadence.
- **Open-ended event list.** "Event-triggered retraining" without a named event list and a named owner is a trigger that will not fire. Named events, named owners, named approval route.
- **No revisit signal on the *plan*.** The plan itself is a decision document; it decays. §8's revisit signals keep the plan honest; without them the next engineer will assume the cadence is the cadence it has always been.

## 6. References

Official standards cited in the module's source policy:

- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. GOVERN function grounds the plan as the governance instrument that binds the surface team to a retraining policy (§1, §2, §7, §8). MAP function grounds the flywheel-risk framing (§3 bias controls, teacher-model lineage, exploration budget) and the trigger-risk framing (§2). MEASURE function grounds the decision test (§5 offline, shadow, A/B) and the guardrail thresholds (§6). MANAGE function grounds the retrain rollout, rollback, warm-version retention, and the plan-review cadence (§6, §8).
- NIST AI 600-1 (Generative AI Profile) — <https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf>. For surfaces where the data flywheel includes teacher-model labels (shape iv), §7 value-chain lineage documents the teacher model under the generative-AI value-chain risk category; the flywheel plan names the teacher as part of lineage and refreshes it on retrain.
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. ML02 Data Poisoning Attack is the taxonomy the §3 passive-logging and feedback-loop shapes reference when the ingestion path is user-controllable — the flywheel is a poisoning surface and the bias controls are also controls against poisoning. ML05 Model Theft is referenced where shape-(iv) teacher-model labels expose the student to inherited vulnerabilities from the teacher's exposure.
- MITRE ATLAS — <https://atlas.mitre.org/>. AML.T0019 Poison Training Data and AML.T0020 Publish Poisoned Datasets are the adversarial tactics the §3 bias-control section references for user-ingestion flywheels on generative / retrieval surfaces; the threat-model refresh in §7 ties to `mod-309/exercise-04`.

Local context (authoritative for the artefact shape and cross-references):

- Paired lesson: `lessons/mod-302-ml-systems-architecture/exercises/exercise-04-retraining-cadence-and-data-flywheel.md`.
- Module README: `modules/mod-302-ml-systems-architecture/README.md`.
- Sibling exercise (compute mode whose replay capability underwrites the §3 flywheel): `modules/mod-302-ml-systems-architecture/exercise-01-batch-vs-streaming-decision/SOLUTION.md`.
- Sibling exercise (feature store whose offline materialisation produces §5 offline-eval inputs): `modules/mod-302-ml-systems-architecture/exercise-02-feature-store-adoption-tradeoff/SOLUTION.md`.
- Sibling exercise (skew-fix whose parity SLI the §6 operational-guardrail references): `modules/mod-302-ml-systems-architecture/exercise-03-training-serving-skew-architectural-fix/SOLUTION.md`.
- Related exercise (eval harness that §5 offline-eval uses): `modules/mod-305-advanced-evaluation/exercise-01-offline-harness-with-slices-and-guardrails/SOLUTION.md`.
- Related exercise (A/B experiment design for §5 live A/B): `modules/mod-306-experimentation-at-scale/exercise-01-power-mde-and-ramp-plan/SOLUTION.md`.
- Related exercise (experiment platform whose slot budget §4 reserves): `modules/mod-306-experimentation-at-scale/exercise-02-experiment-platform-primitives/SOLUTION.md`.
- Related exercise (SLI document whose drift and performance SLIs §2 triggers reference): `modules/mod-307-ml-reliability-slos/exercise-01-ml-slis-and-slos/SOLUTION.md`.
- Related exercise (Model Card re-issue in §7): `modules/mod-309-responsible-ai-governance/exercise-01-model-card-production-ready/SOLUTION.md`.
- Related exercise (Data Statement / lineage, including teacher-model value-chain entry): `modules/mod-309-responsible-ai-governance/exercise-02-data-statement-and-lineage/SOLUTION.md`.
- Related exercise (fairness slice refresh in §7): `modules/mod-309-responsible-ai-governance/exercise-03-fairness-slice-analysis/SOLUTION.md`.
- Related exercise (threat model refresh in §7; OWASP ML / ATLAS applicability): `modules/mod-309-responsible-ai-governance/exercise-04-ai-threat-model-and-red-team-pack/SOLUTION.md`.
