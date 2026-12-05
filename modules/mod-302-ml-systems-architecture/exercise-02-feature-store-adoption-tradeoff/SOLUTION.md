# exercise-02 — Feature Store Adoption Trade-off (Reference Solution)

Paired exercise: `lessons/mod-302-ml-systems-architecture/exercises/exercise-02-feature-store-adoption-tradeoff.md`.

## 1. Solution overview

This exercise produces `feature-store-adoption.md` — a trade-off document a senior ML engineer writes when their team has to decide whether and how to adopt a feature store for one surface's feature family. A feature store is not a single product; it is a cluster of three capabilities that can be adopted independently and whose costs are not symmetric: (1) **feature definition** (one canonical place to define a feature's transformation logic, inputs, and window), (2) **offline materialisation** (producing historical feature values with correct point-in-time semantics for training sets), and (3) **online serving** (a low-latency key-value read path for inference). The doc names which of the three capabilities are in-scope, scores the options (full adopt / partial adopt / build locally / status quo), picks one, and names the signal that would force a revisit.

The artefact has eight parts:

1. **Context** — the surface, the feature family, the trigger, the "do nothing" counterfactual, and the scope boundary.
2. **Pain profile** — the specific pains this decision is meant to resolve (train/serve skew, point-in-time violations, duplicate feature definitions across teams, no online store, no lineage), with evidence that each is a real pain for this surface, not a theoretical one.
3. **Capability decomposition** — which of the three feature-store capabilities (definition / offline / online) this doc is adopting, and which it is deferring.
4. **Options panel** — four options in a fixed order (full adopt, partial adopt, build locally, status quo), each with a representative artefact and an owner.
5. **Decision dimensions table** — scored on point-in-time correctness, train/serve skew risk, time-to-first-value, maintenance cost, lineage and governance posture, cost envelope, blast radius, team expertise, platform roadmap fit, reversibility.
6. **Weighted score** — weights published before scores.
7. **Recommendation + "why not the others"** — the chosen option and the dimension on which each rejected option lost.
8. **Rollout, measurement, reversibility, and expiry.**

The exercise exists because "adopt the feature store" is usually posed as a single decision but is actually three decisions that interact. A team can adopt feature definitions (cheap, high value) without adopting the online store (expensive, hits the serving SLO), and the other way around. A team that adopts the online store without adopting the definitions reintroduces the very train/serve skew the store was supposed to prevent (ties to `exercise-03`). A team that adopts only definitions without the offline materialisation layer does not get point-in-time correctness and ships label-leaked training sets. The doc disentangles the three and names the chosen slice explicitly, which is what makes it a senior-altitude artefact and not a "we're moving to Feast" announcement. NIST AI RMF GOVERN grounds the doc as the governance instrument that records the decision; MAP grounds the pain and risk framing; MEASURE grounds the correctness contracts (point-in-time, feature-parity SLIs); MANAGE grounds the rollout and the revisit signal.

## 2. Worked answer / implementation

### 2.1 Context

- **Surface and feature family.** One surface, one feature family. "We want a feature store" is not a decision; "`search-ranking-v4` needs a shared definition of `user.last_7d_purchase_count`, materialised offline with point-in-time correctness for training-set generation, and served online with p95 read latency ≤ 10 ms" is.
- **Trigger.** Incident (offline/online skew; label leakage; silent feature definition drift between the training repo and the serving repo), audit finding (paved-road consumption audit, ties to `mod-308/exercise-01`), platform launch (the paved-road team has shipped a feature store the team can adopt), product ask (a second team needs the same feature and nobody wants two definitions), cost pressure.
- **Decision deadline.** Dated.
- **"Do nothing" counterfactual.** Named explicitly. Usually: the status quo of hand-rolled feature pipelines, duplicate definitions, and periodic skew incidents continues. If "do nothing" is viable, it is in the options panel as `status quo`.
- **Scope boundary.** What is in-scope (the one feature family on the one surface) and what is deferred (model quality, other teams' surfaces, the feature-store team's internals).
- **Prior art.** The audit row, the incident, or the prior ADR (e.g., `exercise-01`'s batch-vs-streaming choice) that this decision inherits from.

### 2.2 Pain profile

The decision is justified by specific, evidenced pains — not by "feature stores are best practice." For each pain claimed, the doc names evidence from this surface:

- **Train/serve skew.** Named incident(s) in which an offline-computed feature value disagreed with the online-served value. The doc cites the incident, the delta observed, and the model-quality consequence. Ties directly to `exercise-03`.
- **Point-in-time correctness violations.** Evidence that training sets include feature values that were not knowable at the label time — label leakage, future-information contamination. Named failure mode and observed consequence (e.g., offline AUC optimistic by 0.08 vs. online).
- **Duplicate feature definitions across teams.** Named cases where two teams compute the "same" feature from the same raw data with subtly different logic (different window boundaries, different filters). Named consequence.
- **No online store.** The feature is computed inline on the request path, inflating serving latency, or is read from a bespoke cache maintained by the surface team.
- **No lineage / governance.** The feature's upstream data cannot be traced for a Model Card or Data Statement audit (ties to `mod-309/exercises-01/02`).
- **Operational burden.** Named on-call pages / quarter attributable to the current feature plumbing.

A pain profile that says "general MLOps hygiene" without named evidence is a pain profile that does not justify a multi-quarter investment. Senior-altitude docs name pains in cases, not categories.

### 2.3 Capability decomposition

The three capabilities, each marked in-scope or deferred with a reason.

- **Feature definition registry.** A single canonical definition of a feature — the transformation logic, the input entities, the window, the owner, the version — stored in a registry that both the training and serving paths read. Adopting this is the single highest-leverage, lowest-cost slice: it removes the duplicate-definition pain and is a prerequisite for closing train/serve skew.
- **Offline materialisation with point-in-time joins.** A pipeline that, given a set of `(entity, timestamp)` keys from a training set, produces the feature values as they were at those timestamps, honouring the feature's event-time semantics. This is where point-in-time correctness is enforced and label leakage is prevented.
- **Online serving store.** A low-latency key-value store that serves the current (or near-current) feature value at inference time. This is where the serving-side SLO cost lives.

The doc marks each in-scope or deferred. "Adopt all three" is a valid slice; "adopt definition + offline, defer online until the serving SLO work in `mod-307/exercise-01` is further along" is a valid slice; "adopt online store only" is almost always a mistake and the doc must argue the case explicitly.

### 2.4 Options panel

Four options, in a fixed order:

1. **Full adopt.** All three capabilities adopted from the paved-road feature store. Representative artefact: the three signed-off consumer specs plus the migration plan. Owner: paved-road team (for the platform); surface team (for the integration).
2. **Partial adopt.** A named subset of the three (e.g., definition + offline only, with online deferred). Representative artefact: the subset's consumer specs plus a documented deferral of the omitted capability with a revisit trigger. Owner: paved-road team (for the adopted capabilities); surface team (for the integration and for the deferred capability's current implementation).
3. **Build locally.** The surface team builds the required capabilities inside its own repo. Representative artefact: the local feature library, the local materialisation jobs, the local online store spec. Owner: surface team.
4. **Status quo.** The current hand-rolled pipeline continues, with no feature-store adoption. Representative artefact: the existing code. Owner: surface team. (Status quo is listed even when obviously inadequate — its appearance in the panel is what proves it was considered, and it is often the right answer when the pains in §2.2 are too small to justify the migration.)

Every option appears. If `full adopt` is inapplicable (the paved road does not offer one of the three capabilities), it still appears with a one-line "inapplicable because" note — which is often itself the trigger for an escalation to the paved-road team (ties to `mod-308/exercise-03`).

### 2.5 Decision dimensions

A fixed set, scored specifically for each option.

- **Point-in-time correctness.** For each option, whether the offline materialisation (if in scope) honours event-time semantics. An option that promises "we will be careful" is not a point-in-time-correct option; an option that promises "the materialisation operator joins on `(entity, timestamp ≤ label_time - delay)` and tests this in CI" is.
- **Train/serve skew risk.** How likely is it that the training feature value and the serving feature value disagree? Named in the mechanism: shared definition code → low; separate implementations → high.
- **Time-to-first-value.** Weeks, with named capacity.
- **Ongoing maintenance cost.** Engineer-days / quarter, including dependency upgrades, platform-team reviews, migration costs when the paved road ships a breaking change.
- **Lineage and governance posture.** What the option implies for the Model Card (ties to `mod-309/exercise-01`) and the Data Statement (ties to `mod-309/exercise-02`). A feature-store-adopted feature has free lineage; a locally-built feature does not.
- **Cost envelope.** $/month including online-store storage, materialisation compute, platform charges, and operator time.
- **Blast radius.** Shared-platform failures affect every consumer; local failures affect this surface alone. Named in surfaces / users affected on platform outage.
- **Team expertise.** Whether the team can build and operate the locally-built version; whether the team can integrate against the paved-road version.
- **Platform roadmap fit.** For adopt / partial-adopt, whether the paved-road's roadmap (tied to `mod-308/exercise-01`'s audit) supports what this feature family needs in the next two quarters. If the paved road's roadmap diverges, the doc either (a) chooses build locally or (b) commits to an `exercise-03`-style contribute-back RFC.
- **Reversibility.** How hard to reverse the choice in a year — adoption lock-in to the paved road's API, build lock-in to the local codebase, status-quo lock-in to the current pipeline.

### 2.6 Weighted score

Weights published before scores. Defaults for this decision tend to over-weight correctness and skew:

| Dimension | Default weight |
|---|---|
| Train/serve skew risk | 20 |
| Point-in-time correctness | 15 |
| Lineage / governance posture | 10 |
| Ongoing maintenance cost | 10 |
| Time-to-first-value | 10 |
| Cost envelope | 10 |
| Platform roadmap fit | 10 |
| Blast radius | 5 |
| Team expertise | 5 |
| Reversibility | 5 |

### 2.7 Illustrative worked example (not a real system)

> **Illustrative decision** — adopting the paved-road `feature-platform-v2` for `search-ranking-v4`'s user-level features, where `feature-platform-v2` ships definition and offline materialisation today and online serving in 2027-Q2 per its published roadmap. Composite for calibration; not a real system.

```markdown
# Tradeoff: feature store adoption for `search-ranking-v4` user features

## §1. Context
- Surface + family: `search-ranking-v4`, user-level features
  (`user.last_7d_purchase_count`, `user.last_1h_search_count`,
  `user.affinity_vector_v3`).
- Trigger: skew incident `inc-2026-11-14` (ties to `mod-302/exercise-03`
  worked case); paved-road audit row `pr-audit-2026/row-11`
  classified `feature-platform` as `partial` (definition + offline
  available; online in-flight).
- Decision deadline: 2026-12-20 for Q1 rollout.
- Do-nothing counterfactual: current hand-rolled pipeline continues;
  `inc-2026-11-14` pattern is expected to recur every quarter.
- Scope: user-level features only; item-level features out-of-scope
  (deferred to a separate doc).
- Prior art: `mod-302/exercise-01` ADR picked kappa compute mode; this
  doc inherits that choice for the materialisation layer.

## §2. Pain profile
- Skew: `inc-2026-11-14`, 12% recall gap at top-of-hour from stale
  `user.last_1h_search_count` (named delta, named model impact).
- Point-in-time: label-leakage incident `inc-2026-07-02` — offline
  training set included `user.last_1h_search_count` values from the
  hour the labeled action occurred; offline AUC optimistic by 0.08.
- Duplication: `search-ranking-v4` and `recommendations-v2` both
  compute `user.last_7d_purchase_count` with different timezone
  boundaries (UTC vs. user-local). Named as `defn-drift-27`.
- Online store: features are read from Redis maintained by the
  surface team; one engineer-day/quarter maintenance, 2 pages/quarter.
- Lineage: no automated lineage; Model Card §4 "upstream data" is
  hand-authored and routinely stale.

## §3. Capability decomposition
- Definition registry: **in-scope**.
- Offline materialisation with PIT joins: **in-scope**.
- Online serving store: **deferred to 2027-Q2** — paved road's online
  serving ships 2027-Q2; adopting it now means building a shim that
  we will throw away. Deferral has a revisit trigger (§7).

## §4. Options panel
1. Full adopt (all three now).
2. **Partial adopt** — definition + offline now; online deferred to
   paved-road availability; current Redis stays as online store with
   a planned migration in 2027-Q2.
3. Build locally — in-repo feature library and materialisation jobs.
4. Status quo — current pipeline.

## §5. Decision dimensions (abridged)
| Dim | Full | **Partial** | Build | Status quo |
|---|---|---|---|---|
| Point-in-time correctness | enforced | enforced (offline) | depends on team discipline | not enforced |
| Train/serve skew risk | low | low (defn shared) | medium | high (current) |
| TTFV | blocked on online GA (12 wk) | 4 wk | 10 wk | 0 wk |
| Maintenance (eng-days/qtr) | ~1 (platform covers most) | ~2 (one surface-team migration ahead) | ~6 | ~4 |
| Lineage / governance | auto | auto (offline); manual (online until migrated) | manual | manual |
| Cost ($/mo est) | ~$2.5k (incl. online when GA) | ~$1.8k (adds online at GA) | ~$2.3k (ops time dominates) | ~$1.5k + ongoing incident cost |
| Platform roadmap fit | tight dep on online GA | explicit deferral, aligned to roadmap | diverges from paved road | n/a |
| Blast radius on platform outage | all surfaces | only online currently local | isolated | isolated |
| Team expertise | integration only | integration + current Redis | build + operate | current |
| Reversibility | paved-road API lock-in | partial lock-in | code lock-in | 0 |

## §6. Weighted score
Partial adopt 82 / 100 (best risk reduction per quarter of investment;
aligned to paved-road roadmap).
Full adopt 70 / 100 (blocked on paved-road online GA; forces a shim).
Build locally 58 / 100 (duplicates paved-road investment; team expertise
is thin for online-serving operation).
Status quo 42 / 100 (does not resolve the §2 pains).

## §7. Recommendation
**Partial adopt**: definition + offline now, online deferred to paved-road GA.
- Why not full adopt: paved-road online store is in-flight for 2027-Q2;
  adopting now means building a throwaway shim and committing the team's
  2027-Q1 to migration work for no risk reduction over partial adopt.
- Why not build locally: duplicates paved-road investment and reintroduces
  the train/serve skew the store is meant to prevent; the team does not have
  the on-call muscle to operate a bespoke online store well.
- Why not status quo: the §2 pains have a dated incident history and are
  the chief cost on this surface; doing nothing is doing wrong.

## §8. Rollout, measurement, reversibility
- Rollout:
  M1 (wk 1–3): migrate definitions to `feature-platform-v2` registry;
  CI gate: definition parity test (training repo vs. registry).
  M2 (wk 4–7): migrate offline materialisation; CI gate: PIT-correctness
  test (`exercise-03` pattern) on retained snapshots.
  M3 (2027-Q2 on platform GA): migrate online store; revisit trigger (§8).
- Measurement (SLIs, tie to `mod-307/exercise-01`):
  - Feature-definition parity (training vs. registry): 100%.
  - PIT-correctness: offline/online value diff, ≤ 1 % by count over a
    rolling 7 d window.
  - Online-store read p95 ≤ 10 ms (current Redis contract).
- Revisit signal: (a) paved-road online store does not ship by 2027-Q3;
  (b) paved-road breaks a definition-registry API without migration path;
  (c) a second surface adopts the same features and raises blast-radius
  concerns past this doc's budget.
- Rollback: definition registry has a one-line revert (publish prior
  version); offline materialisation keeps the prior pipeline warm for
  one quarter; online migration (M3) rolls back by feature-flag.
- Expiry: unconditional revisit 2027-Q3.
```

### 2.8 Lightweight tradeoff-doc linter

```python
# feature_store_adoption_lint.py
"""Lint a feature-store adoption tradeoff for structural completeness."""

import re
import sys


REQUIRED_SECTIONS = [
    "Context", "Pain profile", "Capability decomposition",
    "Options panel", "Decision dimensions", "Weighted score",
    "Recommendation", "Rollout",
]
REQUIRED_CAPABILITIES = ["definition", "offline", "online"]
REQUIRED_OPTIONS = ["full adopt", "partial adopt", "build locally", "status quo"]


def lint(text: str) -> list[str]:
    errors: list[str] = []
    lowered = text.lower()
    for s in REQUIRED_SECTIONS:
        if s.lower() not in lowered:
            errors.append(f"missing section: {s}")
    for c in REQUIRED_CAPABILITIES:
        if c not in lowered:
            errors.append(f"capability not addressed: {c}")
    for o in REQUIRED_OPTIONS:
        if o not in lowered:
            errors.append(f"option missing from panel: {o}")
    if not re.search(r"point.in.time|pit", lowered):
        errors.append("point-in-time correctness not named")
    if not re.search(r"skew", lowered):
        errors.append("train/serve skew not framed")
    if not re.search(r"lineage|data statement|model card", lowered):
        errors.append("lineage / governance posture not named")
    if not re.search(r"revisit|expir|trigger", lowered):
        errors.append("no revisit signal / expiry")
    if not re.search(r"nist ai rmf|govern|map|measure|manage", lowered):
        errors.append("NIST AI RMF not cited")
    return errors


if __name__ == "__main__":
    text = open(sys.argv[1]).read()
    errs = lint(text)
    for e in errs:
        print(f"tradeoff-lint error: {e}")
    sys.exit(1 if errs else 0)
```

## 3. Validation steps

1. **§1 pins one surface + one feature family**; a doc debating two families is two decisions badly made.
2. **§1 names a dated trigger** traceable to an incident, audit row, or product ask.
3. **§2 pains are specific**: each named pain cites a case, an observed delta, and the model-quality or operational consequence. Generic pains ("hygiene") are not pains.
4. **§3 marks each of the three capabilities in-scope or deferred** with a reason. An "adopt the feature store" doc that does not distinguish the three is below the bar.
5. **§4 lists all four options**, even the obviously bad one. Inapplicable options carry a one-line reason.
6. **§5 dimension cells are specific** (named weeks, named engineer-days, named incident classes, named SLIs), not adjectives.
7. **§5 scores point-in-time correctness and train/serve skew risk as separate dimensions**, not one combined "correctness" dimension. They have different mitigations and different cost shapes.
8. **§6 weights are published before scores.**
9. **§7 includes "why not the others"** with one dimension-pinned reason per rejected option.
10. **§8 names rollout stages, SLIs (`mod-307`), a revisit signal, a rollback, and an expiry.**
11. **NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) cited** against the sections it grounds.
12. **Static checks pass:** `feature_store_adoption_lint.py` returns exit 0.

```bash
grep -ciE "point.in.time|pit|skew"                 feature-store-adoption.md
grep -ciE "definition|offline|online"              feature-store-adoption.md
grep -ciE "full adopt|partial adopt|build|status"  feature-store-adoption.md
grep -ciE "lineage|data statement|model card"      feature-store-adoption.md
grep -ciE "revisit|expir|trigger"                  feature-store-adoption.md
grep -ciE "nist ai rmf|govern|map|measure|manage"  feature-store-adoption.md
```

## 4. Rubric / review checklist

- [ ] §1 pins one surface and one feature family.
- [ ] §1 names a dated trigger (incident, audit, product ask).
- [ ] §2 pains are evidenced with named cases, observed deltas, and consequences — not categories.
- [ ] §3 marks each of the three capabilities (definition / offline / online) in-scope or deferred with a reason.
- [ ] §4 lists all four options (full adopt, partial adopt, build locally, status quo); inapplicable options carry a one-line reason.
- [ ] §5 scores point-in-time correctness and train/serve skew as separate dimensions.
- [ ] §5 dimension cells are specific numbers or named failure modes.
- [ ] §5 governance / lineage posture cell references `mod-309/exercises-01/02`.
- [ ] §5 platform roadmap fit cell references the paved-road audit (`mod-308/exercise-01`) or RFC (`mod-308/exercise-03`).
- [ ] §6 weights published before scores; re-weighting from defaults justified in one line.
- [ ] §7 recommendation with "why not the others" names a dimension per rejected option.
- [ ] §8 names rollout stages, SLIs, revisit signal, rollback, and expiry.
- [ ] NIST AI RMF (GOVERN / MAP / MEASURE / MANAGE) cited against relevant sections.
- [ ] Cross-module references: `mod-302/exercise-01` (compute mode inherited), `mod-302/exercise-03` (skew), `mod-307/exercise-01` (SLIs), `mod-308/exercise-01-03` (audit, build-vs-adopt pattern, contribute-back), `mod-309/exercises-01/02` (Model Card, lineage).

Review-weighted points for grading:

- §1 context clarity and trigger specificity: 10%
- §2 pain profile evidence quality: 20%
- §3 capability decomposition discipline: 15%
- §4 options panel completeness: 5%
- §5 dimension specificity (numbers, not adjectives) + PIT/skew as separate dimensions: 20%
- §6 weight-before-score discipline: 5%
- §7 recommendation and "why not the others" honesty: 10%
- §8 rollout, SLI, revisit, expiry discipline: 10%
- Standards and cross-module references: 5%

## 5. Common mistakes

- **Treating "feature store" as a single decision.** The three capabilities (definition / offline / online) have different costs and benefits. A doc that adopts "the feature store" without naming the slice has pre-committed to adopting whatever the paved-road team ships by whatever name, and will discover the misalignment in migration.
- **Online store first.** Adopting the online store without the definition registry reintroduces the exact train/serve skew the store was meant to prevent — the serving side now reads from the paved road, but the training side still reads from the old warehouse pipeline. The definition registry is the only capability whose adoption is *monotonically* skew-reducing; online alone is not.
- **Point-in-time correctness conflated with skew.** They are different failure modes. PIT violations show up as offline/online metric gaps (offline looks better than it should); skew shows up as offline-value-vs-online-value disagreement at the same time. The doc scores them separately in §5.
- **Pains stated as categories.** "We have skew" is not a pain; "incident `inc-2026-11-14`, 12% recall gap for 50 minutes, caused by a feature value stale by 59 minutes at top-of-hour" is. A pain profile without named cases is a pain profile that will not justify a multi-quarter investment under scrutiny.
- **Options panel missing status quo.** The default option is always there, whether it is written down or not; omitting it hides the opportunity cost. Status quo belongs in the panel, scored on the same dimensions, so the doc can honestly argue it is worse.
- **No capacity for migration cost.** A doc that scores `partial adopt` as 4 engineer-weeks TTFV and forgets the 6 engineer-weeks of training-pipeline migration work is a doc that will overcommit to the migration timeline.
- **"Use Feast / Tecton / Hopsworks" as the decision.** The product name is not the decision. The decision is the capabilities, the trade-offs, the roadmap fit, the reversibility; the product is the implementation of the decision. Docs that argue product names are debating identity, not architecture.
- **No revisit signal on a deferral.** A deferral without a revisit signal becomes a permanent omission. "Online serving deferred to paved-road GA in 2027-Q2" is a deferral with a signal; "we'll do online later" is a deferral that forgets itself.
- **Governance posture ignored.** A locally-built feature pipeline that does not record lineage to a Data Statement (`mod-309/exercise-02`) or Model Card (`mod-309/exercise-01`) leaves the Model Card §4 "upstream data" section as hand-authored prose that will drift. Adoption of a feature store with built-in lineage is a governance win, and the doc should score it as such.
- **No security framing where relevant.** When the feature pipeline ingests user-supplied content (search queries, prompts), the choice of pipeline affects the ML data-poisoning surface (OWASP ML02). The doc notes this in §5 security / governance posture; it does not have to be the deciding dimension, but it must be visible.
- **Weights fit after scoring.** Weights published in §6 before §5 is tallied.

## 6. References

Official standards cited in the module's source policy:

- NIST AI Risk Management Framework — <https://www.nist.gov/itl/ai-risk-management-framework>. GOVERN function grounds the tradeoff doc as the governance instrument that records the sourcing decision and makes it auditable (§1, §7, §8). MAP function grounds the pain and risk framing (§2, §5 dimensions). MEASURE function grounds the correctness contracts — point-in-time, feature parity SLI, train/serve skew SLI — that the choice is judged on (§5 dimensions, §8 SLIs). MANAGE function grounds the rollout, rollback, and revisit signal (§8).
- OWASP Machine Learning Security Top 10 — <https://owasp.org/www-project-machine-learning-security-top-10/>. Referenced in §5 security / governance cells where the feature pipeline's ingestion surface changes the ML02 data-poisoning or ML03 model-inversion exposure (e.g., a shared paved-road pipeline centralises the input-validation stage; a locally-built pipeline inherits the responsibility).
- MITRE ATLAS — <https://atlas.mitre.org/>. Cited for generative surfaces where the feature pipeline includes retrieval over user-generated content, which changes exposure to prompt-injection (AML.T0051) and related tactics; the §5 security cell names this where applicable.

Local context (authoritative for the artefact shape and cross-references):

- Paired lesson: `lessons/mod-302-ml-systems-architecture/exercises/exercise-02-feature-store-adoption-tradeoff.md`.
- Module README: `modules/mod-302-ml-systems-architecture/README.md`.
- Sibling exercise (compute mode that this feature-store decision inherits): `modules/mod-302-ml-systems-architecture/exercise-01-batch-vs-streaming-decision/SOLUTION.md`.
- Sibling exercise (train/serve skew whose shared-logic recommendation this tradeoff implements): `modules/mod-302-ml-systems-architecture/exercise-03-training-serving-skew-architectural-fix/SOLUTION.md`.
- Sibling exercise (retraining cadence whose offline materialisation this decision underpins): `modules/mod-302-ml-systems-architecture/exercise-04-retraining-cadence-and-data-flywheel/SOLUTION.md`.
- Related exercise (SLI contracts §5 and §8 reference): `modules/mod-307-ml-reliability-slos/exercise-01-ml-slis-and-slos/SOLUTION.md`.
- Related exercise (paved-road audit whose row triggers this doc): `modules/mod-308-platform-collaboration/exercise-01-paved-road-consumption-audit/SOLUTION.md`.
- Related exercise (build-vs-adopt tradeoff pattern at a different altitude): `modules/mod-308-platform-collaboration/exercise-02-build-vs-adopt-tradeoff-doc/SOLUTION.md`.
- Related exercise (contribute-back RFC that unblocks a partial-adopt deferral): `modules/mod-308-platform-collaboration/exercise-03-contribute-back-rfc-to-platform/SOLUTION.md`.
- Related exercises (lineage and Model Card governance obligations): `modules/mod-309-responsible-ai-governance/exercise-01-model-card-production-ready/SOLUTION.md`, `modules/mod-309-responsible-ai-governance/exercise-02-data-statement-and-lineage/SOLUTION.md`.
