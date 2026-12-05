# exercise-03 — Training/Serving Skew: The Architectural Fix (Reference Solution)

Paired exercise: `lessons/mod-302-ml-systems-architecture/exercises/exercise-03-training-serving-skew-architectural-fix.md`.

## 1. Solution overview

This exercise produces `skew-fix.md` — a diagnosis-plus-fix document a senior ML engineer writes when their surface has observed (or has reason to expect) *training/serving skew*: the condition where the feature values a model saw during training differ from the feature values the model sees at serving time for the same logical input. Skew is the single most common silent killer of ML systems in production. Offline evaluation is clean, the launch looks normal, and the model quietly regresses on the live surface because the thing the model is scoring is not quite the thing the model was trained on. The architectural fix is almost never "add more tests"; it is one of a small set of structural changes that removes the opportunity for divergence.

The artefact has eight parts:

1. **Context** — the surface, the feature family, the observed symptom or the forward-looking exposure, the trigger date.
2. **Skew taxonomy** — a classification of the skew into one or more of four named categories: (a) **feature-logic skew** (the transformation code differs between train and serve), (b) **data-distribution skew** (the inputs the model sees online differ from training distribution), (c) **time-semantics skew** (point-in-time and freshness semantics differ between train and serve), (d) **label-leakage skew** (training-time features encode information not knowable at serving time).
3. **Diagnosis** — the measurements that identified the skew: paired offline/online value diffs, feature-store parity tests, PSI / KS tests, offline-vs-online quality metric gap, label-time-leakage audit.
4. **Root cause** — named, specific. Not "we had skew"; "the online path computes `last_1h_search_count` by reading the current hour's bucket from Redis, which rolls over on the hour; the offline path computes the same feature as a rolling 60-min window ending at the label timestamp. At 59 min past the hour, the two paths disagree by up to 59 min of events on the heaviest users."
5. **Architectural fix options** — a fixed panel of five options in order of preference: (i) **shared transformation code** (one implementation, called by both paths), (ii) **feature store with shared definition** (one definition, both paths materialise from it; ties to `exercise-02`), (iii) **log-and-replay** (serving-time feature values are logged and become training-time inputs; nothing is recomputed from raw data), (iv) **contract and parity tests** (both paths kept, with CI-level guarantees of parity; a *control*, not a fix), (v) **do nothing** (measure, accept, document — valid when the skew is below a threshold of model-quality impact).
6. **Chosen fix with "why not the others"** — the chosen option and the dimension on which each rejected option lost. The expected path is (i) or (ii); (iii) is viable for feature families where the raw inputs are not reproducible; (iv) is a stopgap; (v) is reserved for skew that is below the quality-impact threshold.
7. **Rollout, measurement, and parity gates** — the gates that catch regression before launch, and the SLIs (`mod-307`) that catch regression after launch.
8. **Governance and incident posture** — the Model Card update (`mod-309/exercise-01`), the lineage update (`mod-309/exercise-02`), and the incident-registry entry if the skew produced a quality or fairness incident.

The exercise exists because skew is the integration bug that offline evaluation cannot catch. A model is trained on data from pipeline A, evaluated on held-out data from pipeline A, deployed to serve requests from pipeline B, and whatever difference exists between A and B silently degrades the live surface until a drift alarm (`mod-307`) or a user complaint surfaces it. The senior-altitude move is not "add more monitoring"; it is "make A and B the same pipeline." NIST AI RMF MAP grounds the taxonomy (what skew is, where it comes from); MEASURE grounds the diagnosis and the parity SLIs; MANAGE grounds the fix rollout and the Model-Card update. OWASP ML Top 10's ML02 (data-poisoning) is relevant where the serving-side pipeline is the one being exploited to produce the skew; MITRE ATLAS's data-manipulation tactics apply to generative surfaces.

## 2. Worked answer / implementation

### 2.1 Context

- **Surface and feature family.** One surface, one feature family. Skew is diagnosed and fixed one family at a time; a document that debates four families at once is debating four fixes.
- **Symptom or exposure.** Either (a) a *symptom*: a named offline-vs-online quality gap, a parity test failure, a drift alarm, or a user-reported regression; or (b) a *forward-looking exposure*: a change to the pipeline that is expected to introduce skew (new compute mode, new feature store, new vendor model) and must be hardened before launch. Senior-altitude docs include forward-looking exposure, not just post-mortem.
- **Trigger.** Dated. Incident, audit, launch, or roadmap item.
- **Scope boundary.** What is in-scope and what is deferred.
- **Prior art.** The incident number (if any), the compute-mode ADR (`exercise-01`), the feature-store adoption doc (`exercise-02`).

### 2.2 Skew taxonomy (four categories)

For every suspected or observed skew, the doc places it in one or more of these categories with evidence:

- **(a) Feature-logic skew.** The transformation code is not the same code between the training path and the serving path. Even "equivalent" implementations in different languages or libraries diverge on edge cases (timezone handling, null handling, window boundaries, numerical precision). The fix is structural: *one* implementation, called by both paths.
- **(b) Data-distribution skew.** The distribution of inputs the model sees online differs from the training distribution. Sub-categories: *sample selection bias* (training set is not representative of production traffic), *temporal shift* (the world has changed since the training set was built), *feedback-loop shift* (the model's own deployment has shifted the distribution it sees).
- **(c) Time-semantics skew.** Time is handled differently between train and serve. Point-in-time violations (training feature value includes information from after the label time), freshness mismatches (training feature was computed with a 10-min lag; serving feature is computed with a 60-min lag, so the model that was trained to handle 10-min-stale data now sees 60-min-stale data).
- **(d) Label-leakage skew.** Training-time features encode information that is not knowable at serving time. Examples: a training feature `user.will_churn_in_30d` leaked into the input; a training feature was computed with knowledge of the post-label event stream; a training feature's computation referenced the label itself (a very common pattern in hand-rolled offline pipelines).

Every real skew is some mixture of these. A doc that puts the skew in one category without checking the others misses the second-order failure modes.

### 2.3 Diagnosis measurements

Six diagnoses, chosen for the suspected categories:

- **Paired value diff.** For a sample of `(entity, request_time)` pairs, compute the feature value by both the training pipeline (with `request_time` fixed, replaying from history) and the serving pipeline (in shadow). Report the distribution of `|offline_value - online_value|`. If the distribution is not degenerate at zero (or at a tight epsilon for numerical features), the skew is (a) or (c). A parity test on the top-0.1% of events by frequency catches the long-tail bugs that a mean-only report hides.
- **Feature-store definition parity test.** When using a shared registry (ties to `exercise-02`), a CI test that the training-path and serving-path both resolve to the same definition version. Trivial to automate; still forgotten by half of adopting teams.
- **PSI / KS over input features.** Population Stability Index or Kolmogorov-Smirnov statistic on the per-feature distribution of training vs. the first week of serving. A statistically significant shift on a feature with training support > 1 k samples is (b). (A shift on a feature with little training support is a *gap*, not a shift; call it out separately.)
- **Offline-vs-online quality gap.** The model's held-out eval metric at offline-eval time vs. the metric measured on the live surface in the measurement window of the launch A/B (ties to `mod-306/exercise-01`). A gap larger than the confidence interval of the offline estimate is evidence of skew somewhere.
- **Label-time causality audit.** For each training feature, name the computation path and verify every input was knowable at the label timestamp. A feature whose causality audit fails is (d).
- **Freshness-at-training vs. freshness-at-serving.** For each feature, record the lag (event-time to materialisation-time) in the training set and in the serving store. A systematic lag mismatch is (c).

The diagnosis section reports *which* diagnosis found *which* skew. Vague phrasing ("we see skew") is below the bar; the doc names the measurement, the sample size, and the observed statistic.

### 2.4 Root cause

Specific, not abstract. One paragraph per cause; multiple causes allowed if the diagnosis found more than one. Each root cause is written as a factual sentence a reader can verify against the code: `online path reads bucket` X, `offline path computes rolling window` Y, `the two disagree under condition` Z, `by magnitude` W.

A `needs-research:` HTML comment (opened with the standard `<!--` sequence) is inserted where a claim cannot be verified from code or incident history; this blocks auto-merge.

### 2.5 Architectural fix options (five, in order of preference)

The five options are ranked by how much they remove the opportunity for skew. The lower-numbered options remove the opportunity structurally; the higher-numbered options add tests around a divergence that still exists.

**(i) Shared transformation code.** One module that implements the feature's transformation. Both the training pipeline and the serving pipeline import and call this module. The module is versioned; the model record binds to the module version. No "equivalent" implementations; no "it's the same logic in SQL and Python." This is the strongest fix for (a) feature-logic skew. Costs: refactor of the two existing pipelines to share code; a packaging path (library, container) that lets both the batch training environment and the online serving environment run the same transformation.

```python
# feature_transforms/user_last_1h_search_count.py
"""Single implementation; imported by training job and serving path."""

from dataclasses import dataclass
from datetime import datetime, timedelta

VERSION = "user.last_1h_search_count/v3"
WINDOW = timedelta(hours=1)


@dataclass(frozen=True)
class SearchEvent:
    user_id: str
    event_time: datetime  # event-time semantics (not ingestion time)


def compute(
    events: list[SearchEvent],
    user_id: str,
    as_of: datetime,
) -> int:
    """Count user's search events in the hour ending at `as_of`.

    Called by the training pipeline with `as_of = label_time` and the
    serving pipeline with `as_of = request_time`. The semantics are
    event-time; ingestion time is intentionally not referenced.
    """
    cutoff = as_of - WINDOW
    return sum(
        1 for e in events
        if e.user_id == user_id and cutoff < e.event_time <= as_of
    )
```

```python
# tests/test_feature_parity.py
"""Parity tests exercised by CI on every PR that changes `compute`."""

from datetime import datetime, timedelta, timezone
from feature_transforms.user_last_1h_search_count import compute, SearchEvent


UTC = timezone.utc


def _events(times):
    return [SearchEvent("u1", t) for t in times]


def test_exclusive_lower_inclusive_upper():
    # Window is (cutoff, as_of]; event at the cutoff instant is excluded.
    as_of = datetime(2027, 1, 1, 12, 0, 0, tzinfo=UTC)
    cutoff = as_of - timedelta(hours=1)
    assert compute([SearchEvent("u1", cutoff)], "u1", as_of) == 0
    assert compute([SearchEvent("u1", cutoff + timedelta(seconds=1))], "u1", as_of) == 1
    assert compute([SearchEvent("u1", as_of)], "u1", as_of) == 1


def test_event_time_not_wall_clock():
    # Events ingested late must count at their event_time, not ingestion time.
    as_of = datetime(2027, 1, 1, 12, 0, 0, tzinfo=UTC)
    event_time = datetime(2027, 1, 1, 11, 30, 0, tzinfo=UTC)
    assert compute([SearchEvent("u1", event_time)], "u1", as_of) == 1


def test_other_users_excluded():
    as_of = datetime(2027, 1, 1, 12, 0, 0, tzinfo=UTC)
    events = [SearchEvent("u2", as_of - timedelta(minutes=30))]
    assert compute(events, "u1", as_of) == 0
```

A follow-up CI test — the **shadow parity test** — runs the serving path's computed value against a replayed-training-path computed value over a daily window of real traffic and diffs them. Any non-zero diff blocks deploy.

**(ii) Feature store with shared definition.** The feature definition is stored in a registry (ties to `exercise-02`); both the training path and the serving path materialise from it. If the paved road's feature store supports this, this option is lower-ops than (i) because the shared-code library becomes the paved road's responsibility. If the paved road is weak or does not exist, (i) is lower-ops.

**(iii) Log-and-replay.** The serving pipeline logs the feature values it computed at request time (`feature_name, value, entity, request_time, label_hook`), and those logged values become the training set. Nothing is recomputed from raw data for training. This removes (a) and (c) by construction — the training features *are* the serving features, by log retention — but introduces a new constraint: *the feature logs must be reliably retained for the full training window*. If logs are dropped for an hour, that hour is missing from retrain. Log-and-replay is the right answer for feature families where the raw inputs cannot be reproduced (e.g., a vendor API's response at a point in time).

**(iv) Contract + parity tests.** Keep two implementations, add a continuous parity test that asserts their outputs agree on a sample stream. This is a *control*, not a fix; divergence is detected but not prevented. Accept this only if (i), (ii), and (iii) are infeasible — a legacy pipeline on a deprecation runway, for instance — and only with a dated migration plan.

**(v) Do nothing.** Measure the skew, accept it, document in the Model Card. Appropriate when the quality impact is below a stated threshold (typically < 1% relative on the primary SLI, and no fairness-slice impact exceeds the threshold). Threshold is named in the doc, not inferred.

### 2.6 Chosen fix and "why not the others"

The chosen fix is one of (i)–(v). The "why not the others" paragraph names, for each rejected option, the dimension on which it lost: "not (ii) because the paved-road feature store ships point-in-time joins in 2027-Q2, after this fix is due"; "not (iii) because the raw input events are reproducible and log retention would be a new 90-day commitment we would not otherwise make"; "not (iv) because the skew is a correctness issue, not a monitoring issue; detection without prevention leaves the surface vulnerable between detections"; "not (v) because the measured impact is 12% relative on top-of-hour recall, above the 1% threshold."

### 2.7 Rollout, measurement, and parity gates

- **Pre-launch gates.**
  - Unit tests on the shared transformation (as above): required green.
  - Shadow parity test: offline vs. online value diff distribution has 100% mass at zero (exact) or ≤ epsilon (numerical) across a 24-hour shadow run.
  - Point-in-time causality audit: every feature's inputs are knowable at `label_time`. A feature failing causality blocks the release.
  - Freshness-at-training vs. freshness-at-serving: measured and reported; if the gap is outside a documented tolerance, the training set is regenerated with a matching lag.

- **Rollout.** Progressive ramp with a *per-slice parity SLI* (not only aggregate): the parity rate on top-1% of events by frequency must stay within tolerance. Many skews are long-tail; aggregate parity hides them.

- **Post-launch SLIs** (tie to `mod-307/exercise-01`):
  - `feature_parity_rate`: the rate at which a logged online feature value matches the replayed offline computation within tolerance, over a rolling 24 h window. SLO: 99.9%.
  - `offline_online_quality_gap`: the model's offline metric minus the live-A/B metric for the same slice. SLO: within the 95% CI of the offline estimate.
  - `point_in_time_violation_count`: the number of training records in the most recent build whose causality audit failed. SLO: 0.
  - `feature_distribution_drift_psi`: PSI between the training feature distribution and a rolling 7-day serving window. SLO: PSI < 0.2, page on PSI > 0.3.

- **Alerting posture.** Burn-rate alerts on `feature_parity_rate` (SLO budget per week); drift alerts on `feature_distribution_drift_psi`. The two alarms have different response playbooks: parity failures mean "the code diverged — stop shipping"; drift alarms mean "the world moved — plan a retrain" (ties to `exercise-04`).

### 2.8 Governance and incident posture

- **Model Card** (ties to `mod-309/exercise-01`). Update §§ "Intended use", "Limitations", and "Monitoring" to note the fix, the parity SLI, and the tolerance. If skew produced a fairness-slice gap, add a row to the fairness table with the remediation.
- **Data Statement / lineage** (ties to `mod-309/exercise-02`). Update the lineage entry for the feature to point at the shared transformation code or the feature-store definition, replacing the prior hand-authored description.
- **Incident registry.** If the skew produced a user-visible or governance-reportable incident, register the fix as the closing action and link the pre/post SLI improvements.

### 2.9 Illustrative worked example (not a real system)

> **Illustrative skew** — `search-ranking-v4`'s `user.last_1h_search_count` feature, top-of-hour recall gap of 12% observed on 2026-11-14. Composite for calibration.

```markdown
# Skew fix: `user.last_1h_search_count` (search-ranking-v4)

## §1. Context
Surface: `search-ranking-v4`, user-ranking surface.
Feature: `user.last_1h_search_count`.
Symptom: 12% relative top-of-hour recall gap vs. rest-of-hour, observed
from 2026-10-15 onward, root-caused during `inc-2026-11-14`.
Scope: this feature on this surface. Other `user.*` features out-of-scope.
Prior art: `mod-302/exercise-01` ADR picked kappa compute mode;
`mod-302/exercise-02` partial-adopt picked shared definition + offline
materialisation.

## §2. Skew taxonomy
- (a) Feature-logic skew: YES. Online reads the current wall-clock
  hour's bucket from Redis; offline computes a rolling 60-min window
  ending at label time.
- (c) Time-semantics skew: YES. Online bucket rolls at the hour boundary
  (wall-clock); offline rolls at the label-time boundary (event-time,
  continuous).
- (b) Data-distribution skew: NO (PSI 0.06, within tolerance).
- (d) Label-leakage: NO (causality audit clean).

## §3. Diagnosis
- Paired value diff (24-h shadow, 10 k samples): mean |diff| = 0.8 events;
  p95 = 6 events; p99 = 23 events, concentrated at 55–59 min past the
  hour on top-1% heaviest users. Diff is zero at the hour tick.
- PSI (training vs. 7-d serving) = 0.06 — no distribution skew.
- Point-in-time audit: clean.
- Freshness-at-training vs. freshness-at-serving: training uses event-time
  cutoff at `label_time`; serving uses wall-clock hour bucket. Systematic
  mismatch.
- Offline-vs-online quality gap: offline NDCG@10 = 0.71; live A/B measured
  NDCG@10 = 0.69 on hour-aggregated windows; drops to 0.63 at 55–59 min
  past the hour. Gap outside the offline 95% CI (± 0.005).

## §4. Root cause
The online path reads the current hour's bucket from Redis, which rolls
over on the hour boundary. The offline path (training) computes a rolling
60-min window ending at the label event-time. At 59 min past the hour, the
online bucket covers only 59 min of the preceding hour; the offline
rolling window covers the full preceding hour. For the heaviest-search
users (top 1%), this is a 20–50 event deficit in the online path, which
the model has not been trained to handle at serving time. The model
over-weights `last_1h_search_count` because its training distribution had
a clean 60-min window; at serving, the feature is under-populated by up
to one hour.

## §5. Fix options
(i) Shared transformation: share `compute()` in `feature_transforms/`,
    imported by both training and serving.
(ii) Feature-store shared def: write the definition in `feature-platform-v2`
    registry; both paths materialise. (Partial-adopt per `exercise-02`
    already picked.)
(iii) Log-and-replay: log online computed values, use as training.
(iv) Contract + parity test: keep both, add CI parity.
(v) Do nothing: skew is above 1% threshold; invalid.

## §6. Recommendation
**(i) + (ii) combined.** Write the shared `compute()` function (one
implementation, event-time rolling window). Register that function's
output as `user.last_1h_search_count/v3` in `feature-platform-v2`. Both
training and serving materialise from the registry, which in turn calls
the shared function.
- Why not (iii): raw search events are reproducible from the event log
  (kappa mode, `exercise-01`); log-and-replay would commit us to a
  retention regime we would otherwise not need.
- Why not (iv) alone: parity tests detect but do not prevent the
  divergence; this is a correctness bug, not a monitoring gap.
- Why not (v): 12% relative recall gap > 1% threshold; the quality
  impact is not acceptable.

## §7. Rollout
Pre-launch gates: unit tests + 24-h shadow parity (p99 diff = 0 required);
PIT causality audit clean; freshness-match report.
Rollout: 10% → 50% → 100% over 3 weeks; parity SLI on top-1% users
tracked separately at each ramp.
Post-launch SLIs (mod-307):
  feature_parity_rate ≥ 99.9%;
  offline_online_quality_gap within ± 0.005 NDCG;
  point_in_time_violation_count = 0;
  feature_distribution_drift_psi < 0.2.
Rollback: feature-flag back to the current bucketed value; training
pipeline uses prior offline values for a 2-week hold.

## §8. Governance
Model Card v4.2: update "Limitations" (note the prior bucketed behaviour
and the fix), "Monitoring" (list the four SLIs), and the fairness-slice
table (re-run; expected gap narrowing on top-1% heavy-search slices).
Data Statement / lineage: `user.last_1h_search_count` entry points to
`feature_transforms/user_last_1h_search_count.py:VERSION` and to the
registry entry `user.last_1h_search_count/v3`.
Incident registry: close `inc-2026-11-14` with this fix as the remediation;
link pre- and post-fix SLI snapshots.
```

### 2.10 Lightweight skew-fix linter

```python
# skew_fix_lint.py
"""Lint a skew-fix doc for structural completeness."""

import re
import sys


REQUIRED_SECTIONS = [
    "Context", "Skew taxonomy", "Diagnosis",
    "Root cause", "Fix options", "Recommendation",
    "Rollout", "Governance",
]
REQUIRED_CATEGORIES = [
    "feature.logic", "data.distribution",
    "time.semantics", "label.leakage",
]
REQUIRED_OPTIONS_PRESENT = [
    "shared transformation", "feature store",
    "log.and.replay", "contract", "do nothing",
]
REQUIRED_SLIS = [
    "parity", "point.in.time", "drift", "psi",
]


def lint(text: str) -> list[str]:
    errors: list[str] = []
    lowered = text.lower()
    for s in REQUIRED_SECTIONS:
        if s.lower() not in lowered:
            errors.append(f"missing section: {s}")
    for c in REQUIRED_CATEGORIES:
        if not re.search(c, lowered):
            errors.append(f"skew category not addressed: {c}")
    for o in REQUIRED_OPTIONS_PRESENT:
        if not re.search(o, lowered):
            errors.append(f"fix option not addressed: {o}")
    for sli in REQUIRED_SLIS:
        if not re.search(sli, lowered):
            errors.append(f"SLI not named: {sli}")
    if not re.search(r"model card|data statement|lineage", lowered):
        errors.append("governance artefact (Model Card / Data Statement) not referenced")
    if not re.search(r"nist ai rmf|govern|map|measure|manage", lowered):
        errors.append("NIST AI RMF not cited")
    if "needs-research" in lowered:
        # Not an error, but a block signal for auto-merge.
        errors.append("open `needs-research` marker — not auto-mergeable")
    return errors


if __name__ == "__main__":
    text = open(sys.argv[1]).read()
    errs = lint(text)
    for e in errs:
        print(f"skew-lint error: {e}")
    sys.exit(1 if errs else 0)
```

## 3. Validation steps

1. **§1 names one surface + one feature family.** Multi-family docs debate multi-fixes badly.
2. **§1 names a symptom (with evidence) or a forward-looking exposure (with trigger).** Senior-altitude docs include forward-looking exposure.
3. **§2 classifies the skew into one or more of the four categories** with evidence per category.
4. **§3 reports measurements with sample sizes and observed statistics**, not adjectives.
5. **§3 includes paired value diff, PSI / KS, label-time causality audit, and freshness comparison.** Missing any is a diagnostic gap.
6. **§4 names the root cause in factual sentences a reader can verify against code**; unverifiable claims carry `needs-research` markers.
7. **§5 lists all five fix options** in preference order, with the preference logic (lower-numbered options remove the opportunity structurally).
8. **§6 picks one fix (or a combination)** and gives a "why not the others" paragraph with a dimension-pinned reason per rejected option.
9. **§7 names pre-launch gates, a progressive rollout, per-slice (not only aggregate) parity SLIs, and a rollback.**
10. **§7 SLIs include at least parity rate, offline-vs-online quality gap, point-in-time violation count, and feature distribution PSI.**
11. **§8 names a Model Card update, a lineage / Data Statement update, and an incident-registry entry if applicable.**
12. **NIST AI RMF (MAP / MEASURE / MANAGE) cited** against the sections it grounds.
13. **No open `needs-research` markers** (auto-merge gate).

```bash
grep -ciE "feature.logic|data.distribution|time.semantics|label.leakage" skew-fix.md
grep -ciE "paired value diff|psi|ks|parity|causality"                      skew-fix.md
grep -ciE "shared transformation|feature store|log.and.replay"             skew-fix.md
grep -ciE "model card|data statement|lineage"                              skew-fix.md
grep -ciE "nist ai rmf|map|measure|manage"                                 skew-fix.md
grep -c  "needs-research"                                                  skew-fix.md  # expect 0
```

## 4. Rubric / review checklist

- [ ] §1 pins one surface and one feature family.
- [ ] §1 names a symptom with evidence OR a forward-looking exposure with trigger.
- [ ] §2 classifies the skew into one or more of {feature-logic, data-distribution, time-semantics, label-leakage} with per-category evidence.
- [ ] §3 reports at least five diagnostic measurements (paired value diff, definition parity, PSI / KS, offline-vs-online gap, label-time causality, freshness match).
- [ ] §3 diagnostic values are specific statistics with sample sizes.
- [ ] §4 names the root cause as factual code-verifiable sentences; unverifiable claims use `needs-research`.
- [ ] §5 lists all five fix options and the preference ordering logic.
- [ ] §6 names the chosen fix and gives dimension-pinned reasons for rejecting the others.
- [ ] §7 pre-launch gates include shared-code unit tests + shadow parity test + PIT causality audit + freshness report.
- [ ] §7 rollout is progressive with per-slice parity SLIs (not only aggregate).
- [ ] §7 post-launch SLIs include parity rate, offline-vs-online gap, PIT violation count, and feature PSI; SLOs are numeric.
- [ ] §7 rollback is specific (feature-flag, hold window on training data).
- [ ] §8 updates Model Card (`mod-309/exercise-01`) and lineage / Data Statement (`mod-309/exercise-02`); incident-registry entry if applicable.
- [ ] NIST AI RMF (MAP, MEASURE, MANAGE) is cited against relevant sections.
- [ ] OWASP ML Top 10 ML02 / MITRE ATLAS referenced where the skew's cause is adversarial manipulation.
- [ ] Cross-module references: `mod-302/exercise-01` (compute mode), `mod-302/exercise-02` (feature store), `mod-302/exercise-04` (retraining triggered by drift), `mod-305/exercise-01` (eval harness that caught the quality gap), `mod-306/exercise-01` (A/B that measured the live gap), `mod-307/exercise-01` (SLI definitions), `mod-309/exercises-01/02` (Model Card, lineage).
- [ ] No open `needs-research` markers.

Review-weighted points for grading:

- §1 context + §2 classification rigour: 10%
- §3 diagnostic specificity (named statistics, sample sizes, per-category evidence): 25%
- §4 root cause specificity (code-verifiable, not abstract): 10%
- §5 fix options completeness + ordering logic: 10%
- §6 recommendation + "why not the others" honesty: 10%
- §7 gates + SLI + rollback discipline: 20%
- §8 governance artefacts + incident registry: 10%
- Standards and cross-module references: 5%

## 5. Common mistakes

- **Diagnosing on aggregates only.** Mean parity ≈ 100% hides a p99 that is catastrophic. Skew is almost always long-tail: heaviest users, hottest items, specific locales. The diagnosis reports distributions, not means — specifically p95 and p99, and a slice on the top 1% of events by frequency.
- **"Monitoring" as the fix.** A parity test that detects divergence but does not prevent it leaves the surface vulnerable between detections. Monitoring is a *control*, not a fix. The fix structurally removes the opportunity.
- **Shared code via copy-paste.** "The SQL and the Python both compute a 1-hour rolling window" is not shared code; it is two implementations that must be kept in sync by discipline. Discipline fails. One implementation, one import path.
- **Equivalent libraries in different environments.** `pandas` and `polars` disagree on null handling and timezone semantics at edge cases. Using "equivalent" libraries across train and serve is category-(a) skew waiting to happen.
- **Wall-clock time in a feature.** Any feature that references wall-clock time is a time-semantics skew generator. All features reference event-time + a knowable `as_of`. The training path's `as_of` is the label time; the serving path's `as_of` is the request time; the code is the same.
- **Label-leakage via "safe" joins.** A training set built by joining on `user_id` alone (no time predicate) typically includes feature values from after the label time. The fix is a `(user_id, time ≤ label_time - delay)` join, enforced in the point-in-time materialisation layer (ties to `exercise-02`).
- **No freshness match between train and serve.** Training on 10-min-stale features and serving with 60-min-stale features is a model that was trained to expect data that is too fresh. Freshness lag is measured, reported, and matched (or the training set is regenerated).
- **Fix without a Model Card update.** Model Card §§ "Monitoring" and "Limitations" are the governance record of the fix. A fix that does not land in the Model Card is a fix the next owner of the model will not know about.
- **PSI threshold cargo-culted.** `PSI > 0.2` is a common starting threshold, but the right threshold depends on the feature's importance to the model and the surface's tolerance for drift. The doc sets the threshold explicitly with a reason.
- **"Do nothing" without a threshold.** `(v)` is a valid choice only against a stated impact threshold. A doc that chooses (v) without naming "we will tolerate ≤ 1% relative impact and no fairness-slice gap > X" has not made a decision.
- **Forward-looking skew not considered.** Skew analyses are often post-mortem only. A senior-altitude doc also catches skew *before* it ships: a new compute mode (`exercise-01`), a new feature store (`exercise-02`), a new vendor model are all skew-exposure events that justify a prospective skew-fix doc.
- **Ignoring adversarial data manipulation.** On surfaces where the input stream includes user-generated content (search queries, prompts, uploaded documents), category (b) data-distribution skew can be *induced* by adversarial action — OWASP ML02 data poisoning or MITRE ATLAS data-manipulation tactics. The doc names this where applicable and ties to the surface's threat model (`mod-309/exercise-04`).

## 6. References

Official standards cited in the module's source policy:

- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. MAP function grounds the skew taxonomy (§2) and the per-category risk framing (§5 option ordering). MEASURE function grounds the diagnosis (§3), the point-in-time correctness contract, and the post-launch parity SLIs (§7). MANAGE function grounds the fix rollout, the pre-launch gates, the per-slice SLIs, the rollback, and the Model Card update (§7, §8). GOVERN function grounds the Model Card and lineage updates (§8) as the governance record of the decision.
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. ML02 Data Poisoning Attack is the taxonomy entry the §2 category-(b) framing references when the data-distribution skew is induced by adversarial action on the ingestion path. ML01 Input Manipulation Attack is referenced on surfaces where the serving path processes user-controlled content.
- MITRE ATLAS — <https://atlas.mitre.org/>. AML.T0019 Poison Training Data and AML.T0020 Publish Poisoned Datasets are the adversarial tactics the §2 category-(b) framing cites for the inducement path on generative or retrieval-augmented surfaces. AML.T0043 Craft Adversarial Data is cited for adversarial category-(b) shift at inference time.

Local context (authoritative for the artefact shape and cross-references):

- Paired lesson: `lessons/mod-302-ml-systems-architecture/exercises/exercise-03-training-serving-skew-architectural-fix.md`.
- Module README: `modules/mod-302-ml-systems-architecture/README.md`.
- Sibling exercise (compute-mode choice that sets the structural ceiling on skew): `modules/mod-302-ml-systems-architecture/exercise-01-batch-vs-streaming-decision/SOLUTION.md`.
- Sibling exercise (feature-store adoption whose shared-definition slice is the preferred fix): `modules/mod-302-ml-systems-architecture/exercise-02-feature-store-adoption-tradeoff/SOLUTION.md`.
- Sibling exercise (retraining cadence whose drift triggers reference the same PSI SLIs this doc defines): `modules/mod-302-ml-systems-architecture/exercise-04-retraining-cadence-and-data-flywheel/SOLUTION.md`.
- Related exercise (offline eval harness whose offline-vs-online gap is the §3 measurement): `modules/mod-305-advanced-evaluation/exercise-01-offline-harness-with-slices-and-guardrails/SOLUTION.md`.
- Related exercise (A/B experiment design whose measurement window produced the live-metric read): `modules/mod-306-experimentation-at-scale/exercise-01-power-mde-and-ramp-plan/SOLUTION.md`.
- Related exercise (SLIs for feature parity / drift that §7 defines): `modules/mod-307-ml-reliability-slos/exercise-01-ml-slis-and-slos/SOLUTION.md`.
- Related exercise (Model Card update §8 references): `modules/mod-309-responsible-ai-governance/exercise-01-model-card-production-ready/SOLUTION.md`.
- Related exercise (Data Statement / lineage §8 references): `modules/mod-309-responsible-ai-governance/exercise-02-data-statement-and-lineage/SOLUTION.md`.
- Related exercise (threat model whose category-(b) adversarial framing §2 and §5 reference): `modules/mod-309-responsible-ai-governance/exercise-04-ai-threat-model-and-red-team-pack/SOLUTION.md`.
