# exercise-01 — Batch vs. Streaming Decision (Reference Solution)

Paired exercise: `lessons/mod-302-ml-systems-architecture/exercises/exercise-01-batch-vs-streaming-decision.md`.

## 1. Solution overview

This exercise produces `batch-vs-streaming.md` — an architecture decision record (ADR) a senior ML engineer writes when their surface team is choosing, for one concrete workload, among four execution modes: pure **batch** (periodic jobs over a fixed time window), pure **streaming** (continuous processing of unbounded event data), **lambda** (a batch layer for correctness + a streaming layer for freshness, reconciled downstream), or **kappa** (a single streaming layer that replays history when it needs to recompute). The document names the workload, names the freshness and correctness requirements the workload is accountable to, scores the four modes against a fixed dimension set, picks one, and writes down the signal that would force a revisit.

The artefact has seven parts:

1. A **context** section pinning the one workload under decision, the trigger, the "do nothing" counterfactual, and the scope boundary.
2. A **workload profile** — the freshness target, the latency budget, the throughput envelope, the correctness contract (exactly-once / at-least-once / at-most-once), and the recovery contract (replay? backfill? neither?).
3. An **options panel** with the four modes, each with a one-sentence shape and the representative artefact it implies.
4. A **decision dimensions table** — one row per option, one column per dimension (time-to-first-value, freshness vs. requirement, correctness vs. requirement, operational complexity, cost envelope, blast radius, skew risk vs. offline training path, governance posture, reversibility).
5. A **weighted score** — explicit weights chosen before the scores, and a tallied recommendation.
6. A **recommendation** — the chosen mode, followed by a short "why not the others" section that walks the three rejected modes and names the honest reason each lost.
7. A **rollout, measurement, and reversibility plan** — rollout steps, the SLIs that signal the choice is working (tied to `mod-307/exercise-01`), the signal that forces a revisit, and the expiry date.

The exercise exists because the batch-vs-streaming choice is the architectural lever that decides, before a single line of model code runs, whether a workload *can* meet its freshness and correctness contracts at all. Streaming is not "batch, but newer"; it is a fundamentally different operational posture with different failure modes, different observability requirements, different team-shaped costs, and a different relationship to the offline training pipeline that will produce the model consuming the features. Choosing the wrong mode locks the team into a two-quarter migration they did not budget for. NIST AI RMF GOVERN grounds the ADR as the governance instrument that makes the sourcing decision auditable; MAP grounds the per-option risk framing; MEASURE grounds the SLI contracts the choice is judged on; MANAGE grounds the rollout and the signal that triggers revisit.

## 2. Worked answer / implementation

### 2.1 Context (six lines)

- **Workload under decision.** One workload, named. "Feature freshness" is not a decision; "compute `user.last_7d_purchase_count` and `user.last_1h_search_count` for the search-ranking model, serve them at inference time with p95 freshness ≤ 60 s, p99 ≤ 5 min" is. If the doc is debating two workloads, split it into two docs.
- **Trigger.** What forced the decision — an incident retrospective (feature was stale during a traffic spike), a new product ask (real-time personalisation), a cost pressure (batch job is blowing its warehouse budget), an audit finding (offline/online features diverged), a platform deprecation. Decisions without a dated trigger tend to be made for the wrong reasons.
- **Decision deadline.** When the doc is signed off. Open-ended decisions default to the loudest voice.
- **"Do nothing" counterfactual.** What happens if no decision is made — usually an unspoken continuation of the status quo. If "do nothing" is viable, it belongs in the options panel as the existing mode, not as a hidden default.
- **Scope boundary.** What is in-scope (the single feature family, the single model, the single surface) and what is explicitly deferred (model quality, serving infrastructure, retention policy). A batch-vs-streaming doc that silently expands to debate the feature store is debating two things at once.
- **Prior art linkage.** The incident, the audit, or the paved-road audit row (ties to `mod-308/exercise-01`) that identified this workload as in need of a decision.

### 2.2 Workload profile

Numeric, before the options are scored. Scoring the options before pinning the workload is scoring against taste, not against a contract.

- **Freshness target.** How stale is the oldest feature value allowed to be at inference time, at p50 / p95 / p99? Tied to a product-visible outcome: "p95 freshness of 60 s because user search intent decays below actionability past that window" is a target. "As fresh as possible" is not.
- **Latency budget for the inline path.** If the feature is computed inline on the request path, the compute time counts against the serving SLO. Named as a share of the request budget (e.g., ≤ 20 ms of a 200 ms p95 serving budget).
- **Throughput envelope.** Peak events/sec, mean events/sec, burst factor, hot-key skew. A streaming design that handles the mean but not the peak is a streaming design that pages on every Black Friday.
- **Correctness contract.** Exactly-once, at-least-once, or at-most-once? Named at the semantics layer (the business meaning), not the delivery layer. "Each `purchase` event is counted exactly once in `user.last_7d_purchase_count`" is a contract; "exactly-once delivery" is an implementation claim.
- **Recovery contract.** Can the pipeline replay history? For how long? With what resource envelope? If the model's training data was built from a 90-day window, the serving pipeline must be able to reproduce the last 90 days of feature values to support retraining and backfill.
- **Backfill contract.** When the feature logic changes (new window, new transformation, bug fix), how is the historical feature history regenerated? Streaming-only systems that cannot replay or backfill are systems that cannot ship logic changes without a model retrain from a different feature history, which is skew (ties to `exercise-03`).
- **Offline training path.** What produces the training features and labels? Is it the same code as the serving path, a separate implementation, a replay of the serving path, or a wholly offline recomputation? This is the training/serving skew question (ties to `exercise-03`) that the batch-vs-streaming choice inherits.

### 2.3 Options panel (four modes, in a fixed order)

1. **Batch.** Periodic jobs over a fixed time window — hourly / daily / weekly — read from a warehouse or lake, write to an online store or serving cache. Representative artefact: an Airflow / dbt / Spark job and a feature-store materialisation spec. Owner: surface team (for the logic); platform team (for the scheduler, warehouse, online store).
2. **Streaming.** Continuous processing of an unbounded event stream — events land in Kafka / Kinesis / Pub-Sub, a stream processor (Flink / Beam / Spark Structured Streaming) computes features and writes them to the online store continuously. Representative artefact: a stream-processing job and the stateful operator checkpoint policy. Owner: surface team (for the logic); platform team (for the broker, stream engine, state backend).
3. **Lambda.** A batch layer for correctness (reprocesses from truth) plus a streaming layer for freshness (serves the latest value with best-effort correctness), with a reconciliation path that lets the batch result overwrite the streaming result on a cadence. Representative artefact: both the batch job and the streaming job, plus the reconciliation operator. Owner: surface team (for both); platform team (for both layers).
4. **Kappa.** A single streaming layer whose state is treated as the source of truth; recomputation is done by replaying the event log from a retained offset. No separate batch layer; the stream *is* the batch when replayed. Representative artefact: a stream-processing job and an event-log retention / replay runbook. Owner: surface team (for the logic); platform team (for the event log and retention).

Every mode appears in the panel, even an obviously bad one. A doc that silently omits streaming because the team "is a batch team" is a doc that has pre-biased the decision. If one mode is inapplicable (e.g., kappa is inapplicable because the event log retention is 7 days and the feature needs a 90-day window), the panel still lists it with a one-line "inapplicable because" note — that note is often the first signal that a platform gap exists.

### 2.4 Decision dimensions

A fixed set, scored for each option. Teams may add one or two, never drop these.

- **Time-to-first-value.** When the feature is live in production and producing value — not when the PR is merged. Measured in weeks, with named capacity assumptions.
- **Freshness vs. requirement.** The gap between what the mode delivers and what §2.2 demands. "Batch delivers 24 h p95 freshness; requirement is 60 s p95; gap = unmet" is specific.
- **Correctness vs. requirement.** The gap between the mode's native correctness and the §2.2 contract. Streaming's native semantics are at-least-once; getting exactly-once requires either an idempotent sink or transactional writes, both of which are named costs.
- **Operational complexity.** The on-call surface. A batch pipeline that fails once a day at 03:00 is a different operational artefact than a streaming pipeline that can fail at any moment. Named in on-call pages per month, mean time-to-detect, mean time-to-recover.
- **Cost envelope.** Named in $/month at the expected throughput, including compute, storage (event log retention for kappa), and the amortised cost of operator time.
- **Blast radius.** When the pipeline fails, what breaks? If streaming goes down, is the online store serving stale values (acceptable) or empty values (not acceptable)? Does the serving layer fail-open to a default, fail-open to batch-populated values, or fail-closed?
- **Skew risk vs. offline training path.** If the offline path recomputes features from the warehouse and the online path computes them from the stream, the two will diverge whenever either changes. A kappa mode (shared stream for training and serving) has structurally lower skew than lambda or "batch-for-training / streaming-for-serving." Ties directly to `exercise-03`.
- **Governance posture.** What does the mode imply for lineage (ties to `mod-309/exercise-02`), Model Card documentation of feature freshness (ties to `mod-309/exercise-01`), and auditability of a specific prediction? Streaming systems where state is in operator memory and not replayable have weaker auditability than systems whose state is reconstructable from the event log.
- **Reversibility / lock-in.** How hard is it to switch modes in a year? Named in engineer-months of migration if the mode is reversed. Kappa locks the team into event-log retention; lambda locks the team into maintaining two pipelines; batch locks the team into the freshness ceiling; streaming locks the team into the correctness patterns that make it work.

### 2.5 Weighted score

Weights chosen *before* the scores, published in the doc. A weighting fit after the scores is a weighting fit to the preferred outcome. Typical starting weights:

| Dimension | Default weight |
|---|---|
| Freshness vs. requirement | 20 |
| Correctness vs. requirement | 20 |
| Skew risk vs. offline training path | 15 |
| Operational complexity | 10 |
| Cost envelope | 10 |
| Blast radius | 8 |
| Time-to-first-value | 7 |
| Governance posture | 5 |
| Reversibility | 5 |

Teams may re-weight for workload-specific reasons (a regulated surface may raise governance to 15, a cost-sensitive surface may raise cost to 20) — the re-weight is justified in one line in the doc.

### 2.6 Illustrative worked example (not a real system)

> **Illustrative workload** — a search-ranking feature family for an internal e-commerce surface, where the ranking model consumes `user.last_7d_purchase_count` and `user.last_1h_search_count` at inference time. This example is a composite for calibration; do not treat it as a real system.

```markdown
# ADR: compute mode for `user.last_*` features, search-ranking v4

## §1. Context
- Workload: `user.last_7d_purchase_count` and `user.last_1h_search_count`,
  served at inference time to `search-ranking-v4`, p95 freshness ≤ 60 s.
- Trigger: offline/online skew incident `inc-2026-11-14`; `user.last_1h_search_count`
  was computed hourly in the current batch pipeline, so an online value could be
  up to 59 min stale during peak traffic, explaining a 12% recall gap at
  the top of each hour on the live surface.
- Decision deadline: 2026-12-15 (sign-off), rollout targets 2027-Q1.
- Do-nothing counterfactual: hourly batch continues; the `user.last_1h_search_count`
  accuracy stays wrong by construction and the recall gap persists.
- Scope: feature compute path only. Model class is fixed in-scope; serving
  infra and retention policy are out-of-scope.
- Prior art: paved-road audit row `pr-audit-2026/row-11` flagged
  `feature-platform` streaming support as `partial`.

## §2. Workload profile
- Freshness: p50 ≤ 20 s, p95 ≤ 60 s, p99 ≤ 5 min.
- Inline latency budget: 0 ms (features are read from online store, not
  computed inline).
- Throughput: 12 k events/s mean, 60 k events/s peak (Black-Friday-class),
  hot-key skew factor ≈ 50× on top-100 users.
- Correctness: `last_1h_search_count` must be exactly-once at business
  level (one event, one increment); replay-on-recovery must not double-count.
- Recovery: pipeline must reproduce any 90-day window for retrain support.
- Backfill: logic changes to the feature must be applicable to the
  historical feature store with ≤ 24 h turnaround.
- Offline training path: historical features reconstructed by replaying
  the event log (kappa posture) — this is the shared-logic path that
  prevents skew (ties to `mod-302/exercise-03`).

## §3. Options panel
1. Batch — hourly dbt job over warehouse; writes to online store.
2. Streaming — Flink job over Kafka; writes to online store.
3. Lambda — hourly batch for correctness + Flink for freshness, reconciled.
4. Kappa — single Flink job with 90-day event-log retention; replay for
   training; replay for logic changes.

## §4. Decision dimensions (abridged)
| Dim | Batch | Stream | Lambda | Kappa |
|---|---|---|---|---|
| Freshness vs. req (p95 60 s) | miss by 59 min | meet | meet (stream side) | meet |
| Correctness vs. req | meet | at-least-once, needs idempotent sink | meet | exactly-once via idempotent sink + offset-commit |
| Skew vs. offline path | high (separate warehouse logic) | high (separate warehouse logic) | medium (two paths, reconciled daily) | low (shared stream code; replay for training) |
| Op complexity | low | medium-high | high (two pipelines) | medium |
| Cost ($/mo est) | ~$1.8k | ~$3.4k | ~$5.0k | ~$3.8k |
| Blast radius | stale 1 h | stale minutes, or empty on broker fail | double-write, partial reconciliation state | 1 pipeline failure → stale minutes; replay viable |
| Gov posture (`mod-309`) | easy lineage | needs stream lineage work | duplicated lineage | one lineage path via event log |
| Reversibility | low lock-in | moderate | high (two to maintain) | high (event-log retention) |
| TTFV | 3 wk | 7 wk | 12 wk | 8 wk |

## §5. Weighted score (weights fixed before scoring; see §2.5 defaults)
Kappa 76 / 100 (wins freshness, correctness, skew).
Streaming 62 / 100 (loses skew vs. offline).
Lambda 54 / 100 (ops and cost overhead for marginal gain over kappa).
Batch 38 / 100 (misses freshness contract outright).

## §6. Recommendation
Choose **kappa**.
- Why not batch: misses the §2 freshness target by 60× and is the root cause of `inc-2026-11-14`. Kills on dimension 1.
- Why not streaming: delivers freshness and correctness, but the offline training path reconstructs features from the warehouse, which reintroduces the exact skew pattern from `inc-2026-11-14`. Kappa shares code between train and serve.
- Why not lambda: delivers freshness and correctness, but requires maintaining two pipelines and a reconciliation operator. Operational complexity and skew risk (two paths must be kept consistent) exceed kappa's for no feature benefit on this workload.

## §7. Rollout, measurement, reversibility
- Rollout: shadow-mode Flink job in week 1-2 (compute but do not serve);
  dark launch to 10% of surfaces in week 3 (serve kappa values but keep
  batch online-store values as fallback); progressive ramp to 100% in weeks
  4-6 gated on freshness and correctness SLIs.
- SLIs (tie to `mod-307/exercise-01`): feature-freshness p95, feature-value
  correctness (daily-replay diff), pipeline-up (streaming 99.9% availability),
  event-log retention (≥ 90 d uninterrupted).
- Revisit signal: (a) event-log retention is cut below 90 d by platform
  team; (b) throughput envelope exceeds 100 k events/s and operator state
  size forces repartitioning; (c) a new correctness contract requires
  windowed joins that the current engine cannot support cheaply.
- Rollback: feature-flag back to batch online-store values; batch pipeline
  is kept warm for the first two quarters as the fallback.
- Expiry: unconditional revisit 2028-Q1.
```

### 2.7 Lightweight ADR linter (static checks)

A small CI script that reads `batch-vs-streaming.md` and enforces the mechanical discipline below.

```python
# batch_vs_streaming_lint.py
"""Lint a batch-vs-streaming ADR for structural completeness.

Enforces: required sections, workload profile numerics, four options present,
weighted score explicit, revisit signal named.
"""

import re
import sys


REQUIRED_SECTIONS = [
    "Context", "Workload profile", "Options panel",
    "Decision dimensions", "Weighted score", "Recommendation",
    "Rollout", "Reversibility",
]

REQUIRED_OPTIONS = ["batch", "stream", "lambda", "kappa"]


def lint(text: str) -> list[str]:
    errors: list[str] = []
    lowered = text.lower()
    for s in REQUIRED_SECTIONS:
        if s.lower() not in lowered:
            errors.append(f"missing section: {s}")
    for opt in REQUIRED_OPTIONS:
        if opt not in lowered:
            errors.append(f"option missing from panel: {opt}")
    if not re.search(r"p95|p99", lowered):
        errors.append("no freshness or latency percentile named")
    if not re.search(r"exactly.once|at.least.once|at.most.once", lowered):
        errors.append("no correctness contract named")
    if not re.search(r"replay|backfill", lowered):
        errors.append("no recovery / backfill contract named")
    if not re.search(r"revisit|expir|trigger", lowered):
        errors.append("no revisit signal named")
    if not re.search(r"skew", lowered):
        errors.append("no train/serve skew framing (see mod-302/exercise-03)")
    if not re.search(r"nist ai rmf|govern|map|measure|manage", lowered):
        errors.append("NIST AI RMF not cited (GOVERN / MAP / MEASURE / MANAGE)")
    return errors


if __name__ == "__main__":
    text = open(sys.argv[1]).read()
    errs = lint(text)
    for e in errs:
        print(f"adr-lint error: {e}")
    sys.exit(1 if errs else 0)
```

## 3. Validation steps

1. **§1 names the one workload under decision**, pinned to a feature family, model, and surface. A doc debating two workloads is two decisions badly made.
2. **§1 names a dated trigger** — incident, audit row, product ask, platform launch, or cost pressure.
3. **§2 names freshness at p50 / p95 / p99**, tied to a product-visible outcome ("user search intent decays past 60 s"), not to a feeling ("as fresh as possible").
4. **§2 names a correctness contract** at the semantics layer (exactly-once at business meaning), not only at delivery.
5. **§2 names the offline training path** and whether it shares code with the serving path. The train/serve skew question (ties to `exercise-03`) is answered in the workload profile, not in dimension scoring.
6. **§2 names a replay and backfill contract.** A pipeline that cannot replay 90 days cannot support retraining from a shared feature history.
7. **§3 includes all four modes**, even the obviously bad one. If a mode is inapplicable, it still appears with a one-line "inapplicable because" note.
8. **§4 dimension cells are specific**, not adjectives. "~$3.4k/mo at 12 k events/s mean throughput" is specific; "moderate cost" is not.
9. **§5 weights are published before the scores.** A weighting fit after the scores is a weighting fit to the preferred outcome.
10. **§6 includes a "why not the others" paragraph.** Every rejected option has one honest sentence naming the dimension on which it lost.
11. **§7 names rollout stages, SLIs, a revisit signal, and an expiry date.** A doc without a revisit signal decays silently.
12. **NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) is cited** against the sections it grounds.
13. **Static checks pass:** `batch_vs_streaming_lint.py` returns exit 0.

```bash
grep -ciE "p95|p99|freshness"                              batch-vs-streaming.md
grep -ciE "exactly.once|at.least.once|at.most.once"        batch-vs-streaming.md
grep -ciE "replay|backfill"                                batch-vs-streaming.md
grep -ciE "batch|streaming|lambda|kappa"                   batch-vs-streaming.md
grep -ciE "revisit|expir|trigger"                          batch-vs-streaming.md
grep -ciE "skew"                                           batch-vs-streaming.md
grep -ciE "nist ai rmf|govern|map|measure|manage"          batch-vs-streaming.md
```

## 4. Rubric / review checklist

- [ ] §1 pins one workload (feature family, model, surface) under decision.
- [ ] §1 names a dated trigger traceable to an incident, audit row, product ask, or platform launch.
- [ ] §2 names freshness at p50 / p95 / p99 tied to a product-visible outcome.
- [ ] §2 names a correctness contract at the business semantics layer.
- [ ] §2 names a recovery (replay) and backfill contract with a retention window.
- [ ] §2 names the offline training path and whether it shares code with serving.
- [ ] §3 lists all four modes (batch, streaming, lambda, kappa) with representative artefact and owner; inapplicable modes carry a one-line reason.
- [ ] §4 dimension cells are specific numbers or named failure modes, not adjectives.
- [ ] §4 includes the required dimensions (freshness, correctness, skew risk, op complexity, cost, blast radius, TTFV, governance, reversibility).
- [ ] §5 publishes weights before the scores; any re-weighting from the default is justified in one line.
- [ ] §6 names the chosen mode and gives a "why not the others" paragraph with one dimension-pinned reason per rejected mode.
- [ ] §7 names rollout stages, SLIs (`mod-307`), a revisit signal, a rollback, and an expiry date.
- [ ] NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) is cited against the relevant sections.
- [ ] Cross-module references are present where applicable: `mod-302/exercise-02` (feature store), `mod-302/exercise-03` (skew), `mod-307/exercise-01` (SLIs), `mod-308/exercise-01` (paved-road audit), `mod-309/exercises-01/02` (Model Card, lineage).

Review-weighted points for grading:

- §1 context clarity and trigger specificity: 10%
- §2 workload profile rigour (freshness percentiles, correctness contract, replay / backfill, offline-path shared logic): 25%
- §3 options panel completeness: 10%
- §4 dimension specificity (numbers, not adjectives): 20%
- §5 weight-before-score discipline: 5%
- §6 recommendation and "why not the others" honesty: 10%
- §7 rollout, SLI, and revisit discipline: 15%
- Standards and cross-module references (NIST AI RMF; `mod-302/03`, `mod-307/01`, `mod-308/01`, `mod-309/01-02`): 5%

## 5. Common mistakes

- **Freshness as adjective.** "Features should be fresh" is not a target. A target is `p95 ≤ 60 s because user search intent decays past that window`.
- **Correctness at the delivery layer, not the semantics layer.** "Exactly-once delivery" is an implementation claim; the contract that matters is "one event increments the counter exactly once in the business sense," which may be achievable with at-least-once delivery + an idempotent sink, and may be unachievable with exactly-once delivery if the sink is not idempotent. The doc must name the semantics-layer contract.
- **Missing replay / backfill contract.** A streaming-only system that cannot replay history cannot support retraining from a shared feature history and cannot re-materialise a corrected feature value after a logic bug. The team will discover this during the first incident and will not have a path out.
- **Silently omitting an option.** Docs that compare only batch and streaming have already pre-biased against lambda and kappa; docs that compare only lambda and kappa have pre-biased against the simple options. All four appear, even if one is marked inapplicable.
- **Dimensions as adjectives.** "Low cost," "moderate complexity," "high blast radius" are not cells. `~$1.8k/month`, `3 operator pages/month`, `stale values on broker fail, SLO breaches within 60 s` are cells.
- **Weighting fit after scoring.** Picking the weights after seeing the scores is picking the weights to produce the desired outcome. Weights are published in §5 before the §4 table is tallied.
- **"Why not the others" missing.** A doc that only argues for the chosen option and not against the rejected ones has not done the work. Six months later, a reviewer cannot tell whether the rejected options were considered on their merits or dismissed by default.
- **No revisit signal.** An ADR without a signal is a decision the team will stop remembering is a decision. The event-log retention shrinks, the throughput envelope changes, the paved-road ships a new feature — these are the signals that force a revisit, and they belong in §7.
- **Treating streaming as "batch, but newer."** Streaming has different failure modes (stateful operators, checkpoint stalls, broker lag), different observability (lag metrics, state size, backpressure), different cost dynamics (steady-state 24/7 compute instead of amortised batch windows), and different team-shape (streaming is harder to on-call than batch for teams without the muscle). The doc must name operational complexity honestly; "we'll pick it up" is not a plan.
- **Ignoring the offline training path.** The batch-vs-streaming choice *is* a skew choice (ties to `exercise-03`). A doc that scores the modes only on serving-side dimensions and does not score skew risk against the offline path is a doc that will hand the next incident to its author.
- **Cost framed as instance-hour, not team-hour.** The dominant cost of streaming at small scale is operator time, not compute. A doc that costs streaming at $400/month in compute and misses the $4k/month of operator attention is a doc that will overcommit the team.
- **No expiry.** A batch-vs-streaming ADR that never expires is an ADR that will drift into "it says batch but we actually added a stream on the side." The §7 expiry forces an honest redo.

## 6. References

Official standards cited in the module's source policy:

- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. GOVERN function grounds the ADR as the governance instrument that makes the sourcing decision auditable (§1 / §6 / §7). MAP function grounds the per-option risk framing in §4 (skew risk, blast radius, governance posture). MEASURE function grounds the §2 workload profile (freshness percentiles, correctness contract) and the §7 SLI contracts the choice is judged on. MANAGE function grounds the §7 rollout, rollback, revisit signal, and expiry — the risk-management of the decision itself.
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. Cited only where the mode choice changes ML-specific threat exposure (e.g., a streaming feature pipeline with weak input validation widens the ML02 data-poisoning surface relative to a batch pipeline with a pre-ingest validation stage). The §4 security-posture cell references this taxonomy when applicable.
- MITRE ATLAS — <https://atlas.mitre.org/>. Referenced for generative surfaces where the mode choice changes the adversarial surface (e.g., streaming retrieval pipelines materially change the exposure to prompt-injection via freshly-ingested documents).

Local context (authoritative for the artefact shape and cross-references):

- Paired lesson: `lessons/mod-302-ml-systems-architecture/exercises/exercise-01-batch-vs-streaming-decision.md`.
- Module README: `modules/mod-302-ml-systems-architecture/README.md`.
- Sibling exercise (feature-store adoption whose conclusion names the compute path the store depends on): `modules/mod-302-ml-systems-architecture/exercise-02-feature-store-adoption-tradeoff/SOLUTION.md`.
- Sibling exercise (training/serving skew architectural fix whose shared-logic recommendation hinges on the mode chosen here): `modules/mod-302-ml-systems-architecture/exercise-03-training-serving-skew-architectural-fix/SOLUTION.md`.
- Sibling exercise (retraining cadence whose feature-replay dependency this ADR must satisfy): `modules/mod-302-ml-systems-architecture/exercise-04-retraining-cadence-and-data-flywheel/SOLUTION.md`.
- Related exercise (SLI document whose SLIs the §7 measurement and revisit signals reference): `modules/mod-307-ml-reliability-slos/exercise-01-ml-slis-and-slos/SOLUTION.md`.
- Related exercise (paved-road audit that may be the §1 trigger): `modules/mod-308-platform-collaboration/exercise-01-paved-road-consumption-audit/SOLUTION.md`.
- Related exercise (build-vs-adopt doc whose decision pattern this ADR mirrors at a different altitude): `modules/mod-308-platform-collaboration/exercise-02-build-vs-adopt-tradeoff-doc/SOLUTION.md`.
- Related exercises (governance artefacts whose lineage and Model Card obligations §4 governance-posture references): `modules/mod-309-responsible-ai-governance/exercise-01-model-card-production-ready/SOLUTION.md`, `modules/mod-309-responsible-ai-governance/exercise-02-data-statement-and-lineage/SOLUTION.md`.
