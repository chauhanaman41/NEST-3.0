# Pre-lock access decision | PS-01 · 3.1
**28 December 2026 · Proposed design, conditional on the installed platform and local data rights**

## Recommended route

Reuse a **separate subscription to an existing, supported stream of committed case revisions**, with a corresponding versioned export outside the transactional database. Copy only required fields and document references into an isolated regional read model. Process authorised documents as early as intake. Use the existing clinical review handoff to present the latest comparison. The quality service never participates in save, lock or submission.

This is the first choice because a downstream subscription can reuse data already leaving the platform. Adding a new publisher, a connector that fetches each record or an extra export job changes that cost assessment. An event containing only a case ID solves notification, leaving the cost of obtaining data unresolved.

| Stage | Where work runs | What protects the safety application |
|---|---|---|
| Intake | Approved regional document repository or existing intake delivery | Parse each authorised document version once. No synchronous OCR. Hold unlinked material separately until an authoritative case link exists. |
| Case save | Existing platform integration publishes a committed revision or points to an exported snapshot | Separate subscription, storage quota and retention. No acknowledgement from quality workers required for the safety transaction. |
| Assembly | Regional queue and review store | Join case fields, repeating children, assessments and manifest at one source revision. Retain order and detect missing data. |
| Comparison | Dedicated workers | Reuse unchanged facts, rerun affected checks and avoid downloading unchanged attachments. |
| Review | Independent panel or companion worklist | Read only the regional store. Use an existing workflow revision token if supplied. A panel failure cannot stall safety UI rendering. |
| Lock and audit | Existing lifecycle export and independent audit inventory | Compare the locked revision with what was available before lock. Handle late results under existing procedures. |

**Protect the existing bus too.** A stalled consumer must never hold up required integrations or exhaust shared retention. Use a separate consumer group or fan-out subscription, never a competing consumer on a delivery queue. Bound backlog and storage. At capacity, isolate the subscription, record the last durable position, invoke downtime review and replay from the approved archive. If isolation or recovery cannot be guaranteed, reject that topology.

## Fallback selection

Choose the highest feasible route per site using demonstrated coverage, freshness, source cost and recoverability. Approve each route independently. Never switch to unrestricted production reads during a failure.

| Route | Use when | Key limitation and fallback |
|---|---|---|
| A · Existing complete export and event subscription | An existing publisher exposes every required committed draft revision, child update and attachment change | Best isolation. If only IDs are sent, combine with B or C. A lock-only export is ineligible. |
| B · Existing offloaded copy | A supported mart, reporting replica or downstream change feed already contains unlocked data and reliable checkpoints | Read only offloaded systems. Verify refresh lag, document coverage and revision history. A snapshot that overwrites intermediate edits cannot establish full revision history. |
| C · Vendor notification plus limited API reads | Vendor SaaS exposes eligible changes and permits retrieval of open records and versioned documents | Coalesce by case, request required fields only and bound concurrent reads. Shared rate limits can affect other integrations. Suspend fetches if headroom is lost. |
| D · Scheduled incremental export | The actual commit-to-review window exceeds worst qualified export, processing and review time | Suitable for long workflows or gap checks. If intermediate locks are absent, require a separate lifecycle log. Never rely on final-state comparison alone. |
| E · Intake preparation and manual review | No supported source can expose the current case early enough, or all qualified routes fail | Prepare document facts and a reviewer checklist. A qualified person compares with the live case using the standard workflow. Count as manual only. Escalate to the platform owner for supported access or an earlier handoff. |

For a new integration, prefer a supported vendor-managed asynchronous export over a custom save hook. A newly enabled replication stream also requires source-impact testing. No database triggers, primary polling, UI scraping, new writes to safety tables or silent reads from primary on replica failure.

## Platform evidence and practical choices

### Oracle Argus Safety

- Oracle documents [Argus Mart current-data queries](https://docs.oracle.com/en/industries/life-sciences/argus-safety/2026.1.01/aiagx/use-advanced-conditions-create-point-time-queries-argus-mart.html) covering locked and unlocked revisions. Check the actual [ETL status](https://docs.oracle.com/en/industries/life-sciences/argus-safety/2026.1.01/aeoaf/etl-status-enterprise-products.html), high-water mark and source coverage. If already isolated and sufficiently fresh, use B. Otherwise use it for reconciliation. Verify supported machine access, child rows, deleted links and document bytes separately. Do not shorten the production ETL cycle without retesting source load.
- For a permitted customer-managed Oracle deployment, an existing [read-only standby with apply-lag monitoring](https://docs.oracle.com/en/database/oracle/oracle-database/26/sbydb/managing-oracle-data-guard-physical-standby-databases.html) or [GoldenGate downstream capture](https://docs.oracle.com/en/middleware/goldengate/core/19.1/oracle-db/choosing-different-apply-modes.html) can supply B. Confirm product support, database versions, licences and disaster-recovery headroom. Downstream mining still needs redo shipping. Assess supplemental logging, storage and network changes. Never query a standby promoted to primary. Do not weaken recovery guarantees to obtain data.
- The [Argus Cloud administration guide, chapter 5](https://docs.oracle.com/en/industries/life-sciences/safety-one-argus/2026.1.01/acadm/oracle-argus-cloud-service-administration-guide.pdf) describes case-save extensions. This does not establish an isolated, reliable post-commit feed. Avoid placing extraction, outbound calls or inference there. Request a supported delivery contract for the installed release.

### Veeva Vault Safety

- If A is absent, investigate C using [Spark outbound queues](https://general.veevavault.dev/safety/vault-sdk/sdk-integrations/spark-messaging/vault-setup/) and the [document version download API](https://general.veevavault.dev/safety/vault-api/api-reference/26.2/documents/retrieve-documents/download-document-version-file). Verify eligible Safety objects, lifecycle actions, imports, attachment-only changes, rollback behaviour and entitlement. Queue support alone proves none of those event mappings. Test the cost of any new [trigger logic](https://general.veevavault.dev/safety/vault-sdk/entry-points/triggers/execution-flow/) on save.
- Observe [Vault API limits and delays](https://general.veevavault.dev/safety/vault-api/references/api-rate-limits/). Treat response-delay headers as throttling even on successful requests. Reserve headroom for clinical traffic and other integrations. Include authentication, document requests and retries in the budget.
- [Direct Data incremental files](https://general.veevavault.dev/safety/direct-data-api/references/file-structure/) cover 15-minute intervals and publish 15 minutes after interval close. A commit at 02:01 can appear at 02:30. That is 29 minutes before download and analysis even begin. Use D for reconciliation or long windows only. [Commit time can differ from modified time](https://general.veevavault.dev/safety/direct-data-api/references/incremental-file-exceptions). Follow contiguous file windows and verify extract coverage. File availability does not prove access to original document content.

### LifeSphere or another managed platform

[ArisGlobal’s platform overview](https://www.arisglobal.com/lifesphere/safety/) does not establish a tenant-specific draft feed. Obtain the installed interface guide and sample payloads. Demonstrate a manual edit, import, reopened version, deleted attachment and lock event. Use A–D only after evidence. A submitted E2B file can support retrospective reconciliation but cannot reveal earlier draft discrepancies on its own.

## Operational rules

**Time budget.** Capture commit, export available, received, complete snapshot, result available, review started, decision and lock times on synchronised clocks. Record timestamp resolution and clock uncertainty. Evaluate the final material change for each lock. Compute:

```text
available window = lock time − last relevant commit time
delivery and analysis = result available time − last relevant commit time
remaining review time = available window − delivery and analysis
```

For planning, reserve a measured human review allowance by workflow and severity. For example, a 6-minute window with a 2-minute allowance leaves 4 minutes for delivery and analysis. A 15–30 minute export fails that example. Measure actual paired times per case and short-window failures, including nights and urgent cases. A percentile alone cannot establish universal coverage. For live scheduling use an existing planned handoff or authoritative due time where available. Never assume the future lock time is known.

**Freshness.** Track the last contiguous source position per partition and the data-through time certified by the publisher. A heartbeat from a worker proves only worker availability. An event arriving ahead of the replica invalidates the prior review immediately. Wait for the replica position to cover that event and require the intended revision. Never label a later snapshot as an earlier one. For unversioned APIs, bracket the fetch with a source token covering all children and attachments. Without a consistent token or guaranteed snapshot, mark partial. An unchanged parent timestamp alone is insufficient.

**Handling fast edits.** Record every received revision. Cancel superseded computation only after preserving its history and identifying any intervening lock. Prioritise the newest open version and workflow handoffs. A later edit invalidates earlier findings even when the business version is unchanged. If the review UI cannot compare with a trusted current revision, display “last observed” with time and manual verification required. Do not equate silence with currency.

**Load controls.** Set limits per tenant from measured spare capacity. In each quota window allow the smaller of the approved review cap and remaining capacity after reserving projected essential traffic and a safety margin, floored at zero. Enforce concurrency, bytes and calls separately. Under delay, quota pressure, elevated save latency or replica lag, stop new discretionary reads, retain notifications, alert operations and switch to E if needed. Resume with a limited probe after recovery. Drain recent deadlines first within the same cap.

**Switching routes.** Keep the last durable checkpoint, mark affected reviews stale, and verify tenant, authority, revision mapping and document identity before consuming an alternate route. Compare overlapping snapshots. If keys or values disagree, quarantine the discrepancy. Reconcile by a separate authoritative inventory including locks and reopens. Never compare positions from unrelated streams numerically. Rebuild from a known snapshot plus contiguous changes if retention has expired. Record route, affected cases and time interval. Restore normal operation only after reconciliation and an approved recovery check.

## Approval record

Before enabling automated pre-lock review, record the installed platform and release, route and fallback, source team, data rights, document source, event coverage, freshness evidence, independent inventory, performance budget, manual owner, failover rehearsal and signatories. Run [T39–T50](05-Tests.csv) under the [validation protocol](04-Validation.md). A route with unproven source impact or incomplete coverage remains unqualified for an every-case claim.
