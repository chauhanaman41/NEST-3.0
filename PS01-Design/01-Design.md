# NEST 3.0 · PS-01 | Pre-lock ICSR quality review
**Design decision record 3.1 · 28 December 2026 · Proposed for technical and clinical review**

Build a regional, read-only review service beside the safety application. Its central question is **which new evidence still needs someone to check a specific part of this version?** Start analysis at receipt and refresh after every relevant change. Keep lock and reporting entirely inside the existing safety workflow.

This specification replaces the design recommendations in the supplied v2 document for planning purposes. The originals remain intact. No case data, production integration, qualified performance results or local procedures were supplied.

| Use | Companion specification |
|---|---|
| Choose pre-lock access and fallback routes | [Access decision and vendor evidence](06-Pre-lock-access.md) |
| Define interfaces, data and failure handling | [Engineering contracts](02-Contracts.md) |
| Select components and verify evidence | [Research and resources](03-Research.md) |
| Plan qualification and release | [Validation protocol](04-Validation.md) |
| Assign tests and record evidence | [Acceptance register](05-Tests.csv) |

## What the problem actually requires

The detailed brief pp. 2–6 defines the five parts of a finding and 14 problem categories. The scenario deck pp. 2–4 and 15–16 adds every-case coverage, open-case timing, performance, minimal data use, justified differences and governance. Pages 5–14 give invented examples. The approximate 10% sampling rate is explicitly unconfirmed. Measure the local workflow before estimating benefit.

| Requirement | Design obligation | Verification |
|---|---|---|
| Every case while open | Independent inventory of open, reopened and locked versions. Count missing feeds, unsupported formats and rapid locks. | T15–T19, T28 |
| No reduction in speed or availability | Off-path delivery and reviewer panel with independent failure handling. No calls at lock. | T19, T27–T29 |
| Explain uncertainty and avoid penalising valid differences | Compare like entities at like times. Show both sides and the search limits. | T01–T14, T20–T22 |
| Qualified human judgment | Review, defer or dismiss with reason. Human changes source record through normal controls. | T23–T25 |
| Risk, feedback and governance | Separate urgency, potential consequence and evidence quality. Freeze changes between releases. | T26, T30–T34 |
| Data minimisation | Regional access by assignment and purpose, small excerpts, restricted peer details. | T23, T26, T29 |

## Pre-lock access decision

**First choice** is to subscribe downstream of an existing export of committed open-case revisions. Preprocess authorised intake documents early, join them to the exact case revision in a separate regional store and serve the reviewer from that store. Keep save, lock and submission independent of the review service. Test the entire path, including the publisher and shared infrastructure.

If the feed is incomplete, qualify an existing offloaded copy, then a vendor notification with rate-limited API retrieval, or a scheduled export where time permits. If current data cannot arrive in time, route to manual verification. See [the access decision](06-Pre-lock-access.md) and tests T39–T50.

**Feasibility condition.** No asynchronous service can guarantee a result before an immediate lock or an unseen edit. Require an independent lifecycle inventory and enough lead time for human review. When these conditions fail, seek an earlier approved handoff. Count rapid locks, unknown freshness, manual coverage and late replays separately.

## What changes from the draft

| Draft location | Decision and rationale |
|---|---|
| §§1, 4, 8.2 | Keep atomic follow-up comparison. Add a per-fact, per-destination record so updating one field cannot hide stale narrative or assessment text. |
| §§3.1, 5.2 | Remove the Redis lock lookup, soft block and clean certificate. A timeout still adds latency, and zero alerts cannot certify accuracy. Display scope and currency in the review panel. |
| §3.2 | Keep clinical and knowledge times. Store typed relations in a relational database first. Replace six communicating agents with one bounded extraction step, independent checks and templated explanations. Fewer unverifiable transformations make errors easier to isolate. |
| §§3.2, 5.1 | Replace universal assessment-date logic, twofold risk cutoffs and fixed ranking weights with approved, versioned policy tables. A smaller discrepancy can be clinically important. Never assign a regulatory deadline from a model. |
| §§5.3–6 | Retain source anchors and search logs. A complete search can still miss meaning. Distinguish an empty structured field, lack of located support and unreadable evidence. Disable cross-region patient-level retrieval by default. |
| §§7–8 | Remove the four-scenario prototype, assumed licences, global rollout dates, unsupported language promises and illustrative runtime/cost claims. Qualify all intended functions and each deployment population. |

## Review logic for all categories

C numbers follow the detailed PDF. S numbers follow the deck. Each row defines the minimum comparison and the main condition that can change its interpretation. T01–T14 follow C01–C14.

| Category | Trigger and evidence | Protect legitimate differences |
|---|---|---|
| C01 Source entry · S1 | Compare strength per unit with the same formulation and episode. Present 50 mg versus 5 mg and derived exposure separately. | Check decimal, unit, tablet count, supersession and source image. Narrative copied from a field adds no independent evidence. |
| C02 Labelling · S8 | Resolve approved reference by purpose, market, presentation and policy date. Compare cited version and section, then compare event scope within that version. | Wrong version and questionable interpretation are separate findings. Never infer absence from an unmatched term. |
| C03 Causality · S7 | Compare available evidence, assessor type, method, competing risks and rationale as known then. | Different opinions alone produce no quality alert. Show a missing consideration only with a local evidence gap. |
| C04 Product corrections · S6 | Follow explicit replacement edges to current suspect, narrative, event–product assessments, regimen and label. | Preserve historical quotations and concurrent exposures. Require clear referent before treating G as superseded. |
| C05 Coding · S2 | Compare asserted patient symptoms to coded concepts and recorded coding rationale using the applicable dictionary release. | Consider combination terms, diagnosis rules, negation and family history. Ask whether itching is represented. |
| C06 Seriousness and outcome · S3 | Compare criterion and outcome per event and observation date. Separate inpatient evidence from recovery evidence. | Check reason for admission, planned care, emergency observation and later follow-up. Severity alone does not establish seriousness. |
| C07 Timeline · S4 | Compare onset intervals and derived elapsed days for the same event. Show onset, diagnosis, receipt and treatment dates separately. | Partial overlap means uncertainty. Keep heel pain distinct from confirmed rupture. |
| C08 Patient and reporter | Compare age at the same index date, reported sex and reporter role across linked versions. | Allow birthdays, corrections, multiple reporters and mother–child pairs. Route identity uncertainty before propagating facts. |
| C09 Administration · S5, S9 | Compare prescribed and reported use, route, frequency, indication and conditional dose limits in distinct checks. | Separate intended from taken dose, loading from maintenance, and off-label use from transcription errors. |
| C10 History and concomitants · S7, S10 | Compare patient conditions and co-exposure intervals with history, products and rationale. | Distinguish past use, family history, denied conditions and overlapping courses. No interaction claim from co-occurrence. |
| C11 Withdrawal and restart · S7 | Link stop/restart, response, timing and simultaneous interventions to each drug–event pair. | Show change after stopping as chronology. Never assign positive dechallenge, rechallenge or causality automatically. |
| C12 Related reports | Generate candidate pairs across multiple blocking keys. Display agreements, contradictions and missing identifiers. | Distinguish follow-up, duplicate, related patient and similar independent report. No merge or suppression. |
| C13 Version history · S10 | Reconcile each new, changed or retracted assertion with each applicable destination and reviewer rationale. | Copied text and superseded statements retain lineage. Unknown applicability goes to review. |
| C14 Traceability | Search both directions between material assertions and available evidence. | Silence cannot support a negative statement. Label an inaccessible page explicitly. |

## Worked review · S10

The follow-up dated 20 February mentions normal INR on 03 February, a reduction by half of Product L and Product M on 22–28 January. The deck treats the date as an expected review item. Preserve that item while separating the observation from its possible clinical interpretation.

| Evidence or proposed interpretation | Current version | Review output |
|---|---|---|
| INR normal on 03 Feb | Outcome recovered, narrative still unknown | Show inconsistency. Check whether recovery refers to this event and whether the narrative is current. |
| Possible event end on 03 Feb | Stop date empty | Date is attached to a lab result. Ask if the event end is established under procedure. |
| Product L dose halved | No change entered | Check dose history. Exact doses and change date remain unknown. |
| Product M course | No matching concomitant entry | Verify identity, dates and relevance to assessment. |

Group these in one review card with four independently tracked decisions. Do not score a fraction of facts applied until applicability is adjudicated. Preserve partial dates unless context and approved rules establish the year.

## Delivery sequence and ownership

1. **PV operations and platform owner** sign the intended-use population, case lifecycle, source mappings, event ordering guarantees, review window, attachments and independent reconciliation export. Demonstrate an edit between two saves and an attachment-only update. Failure blocks the every-case claim.
2. **Medical safety, coding and regulatory leads** approve policy rows, label history, risk examples, expected destinations, language coverage and escalation owners. Privacy and QA approve data flow, retention, access, validation plan and supplier evidence.
3. **Engineering** deliver isolated intake, immutable snapshots, evidence viewer, audit and manual routing first. Then implement all category checks, reference lookups and comparison services against frozen contracts. Require end-to-end tracing before enabling model output.
4. **Independent validation** execute the full protocol, then silent prospective observation and controlled reviewer evaluation. Keep existing QC unchanged. Approve each region, language and workflow separately.
5. **Operations** release only signed configurations with rollback rehearsed. Review missed cases daily and report coverage by site. A failed regional qualification leaves that workflow under existing manual controls.

No calendar estimate is defensible until feed access, adjudication capacity and document mix are known. Record accountable people, delivery dates and unresolved decisions at the first review.
