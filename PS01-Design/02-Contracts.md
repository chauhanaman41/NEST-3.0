# Engineering contracts | PS-01
**Proposed interfaces for implementation.** Names below are internal. Map them to the installed vendor version in a controlled mapping register. Never infer source paths from the examples.

## 1 · Boundary and transport

```text
Safety platform → qualified access route A–D → regional durable inbox
Independent inventory export ───────────────────→ reconciliation ledger
Documents → isolated parser → evidence store ──→ versioned facts
Approved references → signed local snapshots ──→ comparison workers
Comparison workers → evidence checks → regional review API → reviewer
Reviewer → existing safety UI → new version → qualified access route
```

Use the organisation’s existing durable queue with at-least-once delivery, partitioned by tenant and case. Publish references only. Prefer pushed snapshots or a supported replica over live reads. Where only a vendor API exists, impose approved concurrency and quota limits, back off on throttling and test shared tenant impacts. No writes, triggers, log mining or new polling on the primary database. Keep reviewer actions in a separate service.

Apply the [access decision](06-Pre-lock-access.md) before normalisation. Store each raw notification durably, even if only a case ID is present. Emit the complete internal envelope only when its source revision and versioned references are resolved. Store unresolved items in the reconciliation ledger. Route E is manual and cannot generate an automated completion.

**Access metadata** · Link each envelope to route, source instance, partition, native checkpoint, data-through time, receipt time, snapshot token, manifest token, freshness status and any recovery incident. Retain original identifiers across retries. Track separately the last durably received position and last fully reconciled position. Missing source proof remains unknown. Never invent a source revision from arrival order.

**Change envelope v1** · UTF-8 JSON, required keys below. Use opaque references. The example is synthetic.

```json
{
  "schema": 1, "tenant": "demo", "region": "R1", "source": "safety",
  "eventId": "e92", "caseRef": "c10", "version": "v2", "revision": 18,
  "kind": "ATTACHMENT_CHANGED", "committedAt": "2026-02-20T10:00:00Z",
  "snapshotRef": "snap18", "manifestRef": "docs18"
}
```

Kinds include OPENED, SAVED, ATTACHMENT_CHANGED, REOPENED, LOCKED, VOIDED. Version is a business identifier. Revision must be source-ordered per case including attachment changes. If absent, use a source-consistent snapshot token and reread the authoritative manifest before publication. If neither exists, currentness is unknown. Preserve the original time zone and precision of clinical data independently.

1. Authenticate tenant and source. Allow only internal object identifiers resolved by the adapter. Reject unsupported schemas to a monitored quarantine with inventory reconciliation. Acknowledge after durable insert. Unique key (tenant, source, eventId). Same key with different bytes is an integrity incident.
2. Resolve the matching snapshot and manifest from the qualified route. Check version, object versions, byte digests and page counts. Bound retries by source quotas and available time. Route failures immediately if time is short. Reconcile against a separate inventory within the review window where available and again at daily close. Slower reconciliation supports retrospective audit only.
3. Persist immutable inputs and a run row. Key each run by tenant, case, revision, canonical field digest, ordered attachment manifest digest, policy, dictionary, label snapshot and software/model bundle. Include null reasons, narratives, assessments and attachment removals. Use canonical JSON and SHA-256 via maintained libraries. Keep raw bytes separately.
4. Compare old and new dependencies. Reuse unchanged document parses only within the same authorised boundary and parser release. Re-evaluate dependent checks after edits or reference changes. A changed model invalidates its outputs. Run full comparison if dependency tracking is uncertain.
5. Commit findings, coverage and audit atomically. Advance the current pointer only if the expected revision and bundle still match. Older jobs remain historical. Deliver notifications via a transactional outbox in the review database. On lock, freeze what was visible at lock and record late evidence separately.

## 2 · Storage and mapping

Every record carries tenant and region. Enforce these in foreign keys and access policies. The following keys are scoped to that boundary.

| Relation and key | Required content |
|---|---|
| case_revision(case, revision) | Business version, source token, received/committed times, state, snapshot and manifest digests, lock time |
| document(doc, revision) | Original object reference, digest, language by page, expected pages, extraction status, parser release, parent document and access class |
| anchor(id) | Document version + page + normalised bounding box and page rotation, or exact text version + half-open Unicode code point offsets, or field path + repeat ID. Store excerpt digest and original-to-normalised mapping. |
| fact(id) | Subject, product episode, event, reporter, predicate, original value/unit, normalised value/unit, assertion, certainty, valid interval, known-from/to, anchor, extraction method, lineage |
| relation(id) | From/to fact, supports, contradicts, supersedes, derived-from or possible-match, rule and justification |
| obligation(fact, destination, policy) | Required, optional, excluded or uncertain, destination entity/path, matching fact, status and reviewer reason |
| reference(id, revision) | Product/presentation, use, market, scope, effective interval, available interval, source section, approval, digest |
| run(id), check_result(run, check, entity) | Input key, timestamps, expected checks, outcome, missing dependencies, search manifest, published time |
| finding(id, revision) | Run, check, entity, evidence IDs, risk, five display fields, uncertainty reasons, lifecycle and predecessor |
| decision(id) | Finding revision, actor, role, action, reason, timestamp, expected version, follow-up owner and due time when deferred |

For E2B(R3), start mapping C.1 identification and receipt, C.2 reporters, D patient/history, E.i reactions and outcomes, F.r tests, G.k product and dosing including product–event assessments, H narratives. Preserve repeating group identifiers, original language, nullFlavor, masked, unknown, absent and explicit negative separately. Use vendor data for draft workflow, audit sequence, label selection, document versions and links unavailable in the message. Register per field the XPath or vendor path, cardinality, transformation, units, null handling, owner and fixture ID. Validate XML against pinned local schemas and regional rules with external resolution disabled.

## 3 · Comparison procedure

- Extract digital text with page coordinates. Compare rendered text regions to embedded text where suspect. Parse tables with headers and units. Use OCR for image regions and a second extraction path for consequential ambiguous digits, dates, negations and product names. Mark disagreement for manual image inspection. Never average away a low-confidence digit. Calibrate by language, field and document type.
- Assemble candidate facts from structured data, terminology, contextual rules and a trained span extractor. Require subject, assertion (affirmed, negated, hypothetical or unknown), temporal role and evidence. Preserve reported versus prescribed versus administered. Ambiguous entity links remain unresolved. Only explicit corrections with matching scope supersede earlier facts.
- Optional model input consists of selected numbered spans and entity IDs. Output only allowed predicate, span IDs, offsets, entity IDs and assertion enum. No network, tools, retrieved instructions or free-form conclusions. Reject novel IDs, nonmatching text, unsupported qualifiers or invalid schema. Run independent deterministic checks even when extraction fails. A reviewer can see the original context.
- Compare exact decimal amounts using dimension-compatible conversions and approved unit mappings. Daily amount = sum of strength per unit × units per administration × administrations in a day for simultaneous scheduled segments. Do not add alternative schedules. Require concentration for volume conversion and weight plus time basis for weight-based rates. Keep PRN ranges, taper segments and uncertain units unresolved. Never round before comparison.
- Represent partial dates by earliest and latest possible date. Elapsed days range from earliest onset minus latest start to latest onset minus earliest start. Compare like endpoints, preserve uncertainty, apply approved inclusive counting only where specified. Conflicting intervals require disjoint evidence. Missing dates are a separate check.
- For each assertion, derive targets from the approved destination table. Example product correction → suspect field, current narrative, each affected event assessment and label basis. Assign each target MATCHED, CONFLICT, EMPTY, NOT_LOCATED, EXCLUDED or INDETERMINATE. Explicit null reasons remain visible. Require a reason for exclusions. Traverse current material assertions back to sources as a separate pass.
- Record expected and processed document revisions, failed pages, language, sections, field paths, search method and release. An empty field is directly observable. A text search only supports “no support located in the searched material”. Partial search returns INDETERMINATE. A top-k retrieval miss never establishes absence.
- For unusual patterns beyond pairwise conflicts, stratify by formulation, route, indication, population and time. Compare log-positive normalised dose or onset distributions against approved historical cohorts. Require adequate peer count, stable units and a locally calibrated review threshold. Show cohort size, median, range and confounders. Disable sparse or drifting cohorts. Outlier alone stays contextual.
- For duplicates, union reference matches with independent blocks such as substance + event + overlapping dates and reporter token + product + age band. Rank by agreement, disagreement and missingness using adjudicated pairs. Preserve unmatched cases. For clinical comparisons exclude same-family records, require comparable context, cut off at assessment knowledge time and display only permitted features. Never copy a prior conclusion.

## 4 · Controlled policy tables

| Key | Output and failure behaviour |
|---|---|
| Workflow, report type, market, assessment purpose, effective procedure | Reference family and date basis. Separate company listedness, local expectedness, trial reference safety information and approved-use comparisons. Unmapped → specialist. |
| Product, form, route, strength, market, family, anchor date | Require one approved reference with start ≤ anchor < end, open end allowed. For historical reconstruction also filter by availability at the time. Show later retroactive corrections separately. Gap or overlap → unresolved. |
| Reference, section, indication, age, organ function, route, treatment stage | Conditional dosing rule, unit and exceptions. Missing condition → no categorical maximum-dose claim. |
| Category, clinical context, possible consequence, urgency | Approved review priority and owner. Unknown material consequence → urgent human triage. Never downgrade for weak OCR. |
| Source task, reporting obligation, due timestamp, owner | Mirror authoritative deadlines and revisions. Earliest deadline first within urgency. Missing or conflicting clock → operations escalation. No clock reset on rescan. |

For S8 only, assessment date is the supplied basis. On 24 June 2025, v3 effective 1 July is premature. Show the applicable v2 and ask for reassessment. Do not silently alter listedness. For S9 separately present indication conflict, possible use beyond indication and 3,500 versus 3,000 mg/day under the fictional label.

## 5 · Reviewer contract

GET /v1/cases/{case}/review?revision=18 returns current source token, observed-at time, coverage, check statuses, unresolved work and cards. GET /v1/anchors/{id} reauthorises access and opens the exact source image or field. POST /v1/findings/{id}/decisions requires an idempotency key and If-Match revision. Return 409 on stale state, 403 on unauthorised action and 422 for invalid reason or missing owner. No safety-record mutation endpoint.

```json
{
  "id": "f1", "revision": 18, "run": "r18", "category": "C01",
  "priority": "urgent-review", "evidenceState": "conflicting",
  "what": "Product A strength is recorded as 50 mg.",
  "why": "The letter reports 5 mg per tablet for the linked course.",
  "where": ["field-product-a-strength", "sd01-p2-strength", "narrative-a"],
  "uncertainty": "Check the image, formulation and any later correction.",
  "question": "Which strength applies and does the daily dose need review?"
}
```

Render only verified anchors. If verification fails, suppress the unsupported statement and surface a manual task. Track coverage (pending, complete, partial, failed, stale) independently of open findings. Show “no discrepancy detected in completed checks” with scope, never “safe”. When the source revision cannot be verified display last observed time and unknown freshness. A panel outage leaves the standard workflow intact and triggers downtime reconciliation.

Open → reviewed → confirmed awaiting source edit, dismissed with reason, or deferred with owner and due time. Opening evidence is logged separately from adjudication. Confirmed issues close only after matching rerun and required human sign-off. Reopen on changed supporting facts, policy or scope. Preserve prior decisions. Deduplicate cards by root cause and linked entity while keeping every child obligation visible.

## 6 · Operations

Use regional encryption and managed keys, assignment-based access, isolated document conversion with resource limits, egress denial and minimal telemetry. Keep raw text, prompts and peer identities out of ordinary logs. Retain protected evidence and append-only decision history under approved schedules, holds and deletion controls. Reconcile audit writes before accepting decisions. If audit storage fails, switch to the approved manual record and reconcile on recovery.

Size each worker pool from peak arrivals per second × measured mean service seconds per item ÷ target utilisation, rounded up. For example, 3 scanned pages/s × 2 s/page ÷ 0.6 requires 10 concurrent slots before redundancy. Test burst and long-document tails. Track changed pages, model tokens, storage retention, licences, validation and reviewer minutes separately. Publish costs per reviewed version only after measurement.
