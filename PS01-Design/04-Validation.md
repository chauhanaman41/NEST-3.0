# Post-build validation and release protocol

**Status · planned, no system tests executed.** The following numerical gates are proposals for PV, QA and statistics approval before data are unblinded. They are not regulatory thresholds. Execute against a signed release candidate with all intended categories enabled.

## 1 · Establish truth independently

1. Freeze intended users, sites, workflows, languages, formats, reference policies, priority rules and primary endpoints. Record the existing process, actual sampling fraction, cases/day, review minutes, defects, time from last edit to lock, submission timeliness, platform latency and case reopening reasons.
2. Build three separate sets. Use invented examples and controlled single-change variants for regression. Enrich historical cases with rare independently confirmed critical defects for sensitivity. Draw consecutive or probability-sampled cases with natural prevalence for precision, workload and missed-defect estimates. Include cases with no alert. Never quote enriched-set precision as operational precision.
3. Group patient and case families, follow-ups, duplicates and near-identical documents before splitting. Reserve later months and unseen sites for final validation. Freeze the peer index as of each decision. Exclude future corrections, later labels, same-family peers and post-lock conclusions from model inputs. Preserve a separate later-outcome analysis.
4. Two qualified reviewers independently inspect the entire available packet blind to model output. Record fact, entity, evidence, category, consequence, appropriate review question, acceptable alternatives, scope and uncertainty. A third specialist resolves disagreement. Report raw agreement and category-specific agreement, including unresolved items. Preserve indeterminate examples for abstention tests and publish their counts.
5. Predefine one-to-one matching by case revision, entity, discrepancy type and evidence. One broad alert cannot earn multiple hits without distinct supported child findings. Duplicate prompts count toward burden. Wrong-patient evidence fails even when the suggested field is correct.

## 2 · Execution order

| Stage | Procedure | Required evidence |
|---|---|---|
| Installation qualification | Restore signed images, models, dictionaries, policy and reference archive into isolated production-like infrastructure. Verify credentials, clock sync, access, backup and audit storage. | Inventory, configuration comparisons, restore report and approvals |
| Operational qualification | Run every register row with positive and control variants. Exercise all input types, event reordering, missing dependencies, concurrency and outages. Repeat identical inputs across workers. | Raw results, source highlights, timestamps, audit IDs and incident records |
| Component studies | Measure critical digit/unit/date errors, span and relation precision/recall, assertion and entity accuracy, label selection, destination coverage, duplicate blocking recall and top-k retrieval. | Error counts by field, site, language, scan quality and document type |
| End-to-end comparison | Replay identical as-of snapshots through existing checks, rules + terminology, rules + trained extraction, and optional constrained model. Compare paired errors, evidence validity, time and cost. | Per-case paired differences and family-cluster confidence intervals |
| Silent prospective qualification | Reconcile every incoming version against the source inventory. Keep reviewers blinded. Audit a random sample including no-alert and partial cases, plus all suspected serious misses. | Coverage waterfall, independent review, incidence and delay distributions |
| Human factors | Randomise comparable cases across existing and assisted workflows with balanced reviewer experience. Avoid the same reader seeing the same family twice. Include deliberately wrong suggestions in simulation only. | Correct decisions, unjustified edits, missed issues, review minutes, overrides and feedback |
| Release review | Rehearse rollback, resolve deviations and lock the analysis. Require medical safety, system owner, QA, privacy and operations sign-off. | Signed traceability matrix, validation report, training evidence and residual risk acceptance |

## 3 · Proposed decision rules

**Coverage.** Reconcile all source case families and all lock events including rapid locks, reopenings and unsupported documents. Report separately enrolled/opened, snapshot obtained, fully analysed, displayed before lock, adjudicated before lock and manually covered. For the primary pre-lock measure divide lock events with complete current-version results available before lock by all in-scope lock events. Also report unique cases and time still open. Require 100% accounting and 100% timely complete results for an every-case automated claim. Late, unknown order, degraded and manual-only results fail that claim. Investigate every gap.

**Critical recall.** Define five review families before sampling, for example wrong product, consequential exposure, seriousness/outcome, reference choice and missed material follow-up. For each, timely supported detections divided by adjudicated positives must have a one-sided 95% lower confidence bound ≥95%. A generic manual referral, abstention or late hit counts as a miss for detection. Report manual rescue separately. Use one prespecified positive per independent family per endpoint. Account for clustering if independence fails.

| Independent positives | Maximum misses for this gate | Lower bound at that count |
|---:|---:|---:|
| 59 | 0 | 95.05% |
| 260 | 7 | 95.00% rounded |
| 400 | 12 | 95.18% |

For x hits in n trials use Beta quantile at 0.05 with parameters x and n−x+1, zero when x=0. At 252/260 the bound is 94.52%. With 400 positives and true recall 98%, the probability of passing is about 93.8% per endpoint. Prefer the 400 design when feasible. Fix sample sizes in advance. Do not keep adding observations until passing. These are individual intervals. For simultaneous confidence claims use adjusted intervals and resize. For multiple required gates specify the joint decision and power with a statistician.

**Evidence.** Require every published anchor to resolve correctly. Independently audit whether the excerpt supports the exact question, including subject, time and negation. Proposed semantic lower bound ≥98% requires 149/149 or at least 299/300 independent audited cards. Sample across categories. A fabricated source, wrong patient, unauthorised disclosure, automatic clinical action or silent stale clearance triggers immediate suspension and investigation irrespective of the aggregate score.

**Precision and burden.** A true positive is an adjudicated warranted question, even when a reviewer ultimately confirms the original entry. Track confirmed errors separately. Proposed lower bounds for precision are 90% for deterministic conflicts and 80% for contextual alerts. At 200 independent alerts per stratum, 188 and 171 hits respectively suffice. For duplicate suggestions report precision at the displayed rank limit, known-pair recall and missed candidates outside the blocks. Fix queue capacity from staffed minutes divided by observed minutes per task. Require peak demand within capacity, no priority tasks overdue due to the service and no increase in unjustified edits. Insufficient evidence leaves the affected use unqualified.

**Human benefit.** Primary comparison is correctly resolved material issues per eligible case before lock. Require a positive lower 95% confidence limit for assisted minus usual care and no worsening of critical misses. Use reviewer and case-family clustering. Plan sample size from baseline rate, smallest clinically valuable effect, clustering and power before recruitment. Measure post-lock quality corrections per 1,000 locks over an equal follow-up period, excluding genuine new information. Keep audit intensity the same in both arms.

## 4 · Performance and recovery experiment

- Replay the same de-identified traffic mix on matched environments with the service disconnected and connected. Randomise order, warm caches consistently and use repeated paired windows across normal, peak, twice-peak, attachment bursts and a 24-hour soak. Include UI render, save, search, lock, export, API throttling, database CPU/I/O, availability, error rates and queue age.
- Compare p50/p95/p99 and paired differences with time-block confidence intervals. Distinguish reviewer time from platform latency. Verify zero synchronous requests from the lock path. Require no observed degradation and upper confidence bounds within preapproved measurement tolerances. If results are noisy or tolerances unsigned, extend the planned experiment under a revised protocol. A finite test cannot prove zero impact under every load.
- Stop OCR, queue, data store, reference service and reviewer API separately. Reorder events, change a source during inference, revoke access and restore backups. Verify ordinary safety work continues, outages are visible, tasks have owners, and replay creates neither lost nor duplicate decisions. Compare recovered inventory and hashes against source. Approve recovery time and loss limits before testing.
- Roll back by hiding the panel, stopping consumers, retaining input offsets and audit records, restoring the previous signed bundle and replaying impacted versions. Reconcile all locks during the incident and route late results through the approved follow-up process.

### Access route qualification · T39–T50

Qualify the [selected route and each fallback](06-Pre-lock-access.md) separately. Compare three matched configurations where feasible. First measure existing operations alone. Then enable any new publisher, replication or export configuration without the review consumer. Finally attach the consumer under normal load, backlog and complete outage. This separates the cost of producing changes from the cost of reading them. Include the inventory export and document traffic. Keep unrelated workloads constant.

Record save and lock latency, errors, export delay, broker retention, essential integration throughput, quota headroom, replication lag, redo volume and recovery objectives where applicable. For managed services obtain vendor telemetry or a witnessed impact assessment alongside client measurements. Record inaccessible metrics as unknown. Do not claim database isolation from client timings alone.

For each lock compare the exact source revision and document manifest with the version displayed. Report the fraction available in time for the approved review allowance separately from actual adjudication. Require no silent gaps, no wrong-version completions, no primary failback reads, no blocked safety operations and no loss of required integrations. Apply the paired performance criteria above. Document inapplicable vendor tests with justification and QA approval. If a route fails, qualify a safer route or retain manual review.

## 5 · After release

Daily reconcile inventory, unresolved manual tasks and elapsed review windows. Weekly inspect missed issues, false positives, dismissal reasons and coverage by language/site. Monthly audit random no-alert cases and drift in input and reviewer outcomes. On critical harm potential, disable the affected function, notify the accountable safety lead through the existing incident procedure, assess affected versions and document corrective action. Revalidate before restart.

Version every feedback label. Never train directly on dismissals. Re-adjudicate samples, compare against the frozen release and a fresh holdout, repeat affected tests plus critical regression, and retain signed evidence. For each failed test record deviation ID, impact, root cause, fix, retest evidence and approver. A blank result is never a pass.
