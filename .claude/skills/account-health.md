# Account Health Report

Generate a comprehensive health report for the entire New Relic account — connectivity, all entity types, incidents, audit events, golden signals, agent versions, SLOs, security, and best practices.

## Trigger
When the user says "account health", "account report", "account overview", or runs `/account-health`.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6 for the TL;DR card, severity emoji, prior-period rules, snapshot sidecar, parallelization, and runbook-link formats. This skill inherits all of them.

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_available_new_relic_accounts`, `get_account_details`, `list_apm_applications_rest`, `list_open_incidents`, `list_alert_policies`, `list_synthetic_monitors`, `list_recent_issues`, `convert_time_period_to_epoch_ms` × 2 (current + prior window) | — (fire in one message) |
| **B2** | `analyze_golden_metrics` × top-10-per-domain **with current window**, `analyze_golden_metrics` × top-10-per-domain **with prior window** (shifted −30m), `execute_nrql_query` × account-wide views (all with `COMPARE WITH 30 minutes ago`), `list_change_events` × top APM entities | B1 (needs entity GUIDs + both time windows) |
| **B3** | `list_entity_error_groups` × critical-only, `analyze_entity_logs` × critical-only, `list_garbage_collection_metrics` × critical-only, `search_incident` × critical-only, `execute_nrql_query` on AgentUpdate / ServiceLevelSnapshot / Vulnerability / CsecEntitySupport | B2 (only for entities that crossed DEGRADED / CRITICAL) |
| **B4** | Read prior snapshot `reports/snapshots/account_health_*.json` (latest) for list-based comparison | — (local file read, parallel with B3) |

Never serialize calls across batches unless explicitly blocked by `Depends on`. Current-window and prior-window `analyze_*` calls ship in the SAME batch.

## Phase 1 — Parallel Discovery (run ALL in a single message)

1. `mcp__newrelic__list_available_new_relic_accounts` — accounts + user
2. `mcp__newrelic__get_account_details` — current account
3. `mcp__newrelic__list_apm_applications_rest`
4. `mcp__newrelic__list_open_incidents`
5. `mcp__newrelic__list_alert_policies`
6. `mcp__newrelic__list_synthetic_monitors`
7. `mcp__newrelic__list_recent_issues` — issues in the last 24h
8. `mcp__newrelic__convert_time_period_to_epoch_ms` with `"from 30 minutes ago until now"` — reuse as `{start_time_ms, end_time_ms}` below

## Phase 2 — Golden Signals + Top-of-Account NRQL (run in parallel)

For each of the top entities found in Phase 1 (up to 10 per domain), call `mcp__newrelic__analyze_golden_metrics` with the entity GUID and the 30m window from Phase 1.

In parallel, call `mcp__newrelic__execute_nrql_query` for the aggregate, account-wide views that don't map to a single entity:

```sql
-- APM top 10 (fallback / cross-entity)
SELECT percentage(count(*), WHERE error IS true) AS 'errorRate',
       average(duration)*1000 AS 'avgResponseMs',
       rate(count(*),1 minute) AS 'throughputRpm',
       apdex(duration, t:0.5) AS 'apdex',
       average(databaseDuration)*1000 AS 'dbTimeMs',
       average(externalDuration)*1000 AS 'extTimeMs'
FROM Transaction SINCE 30 minutes ago FACET appName LIMIT 10

-- Browser Web Vitals top 10
SELECT average(largestContentfulPaint) AS 'lcpMs',
       average(firstInputDelay) AS 'fidMs',
       average(cumulativeLayoutShift) AS 'cls',
       average(firstContentfulPaint) AS 'fcpMs',
       average(interactionToNextPaint) AS 'inpMs'
FROM PageViewTiming SINCE 30 minutes ago FACET appName LIMIT 10

SELECT count(*) AS 'jsErrors' FROM JavaScriptError SINCE 30 minutes ago FACET appName LIMIT 10

-- Synthetics roll-up (fallback to list_synthetic_monitors output)
SELECT percentage(count(*), WHERE result = 'SUCCESS') AS 'successRate',
       average(duration) AS 'avgDurationSec', count(*) AS 'totalChecks'
FROM SyntheticCheck SINCE 30 minutes ago FACET monitorName LIMIT 10

-- Infrastructure
SELECT average(cpuPercent) AS 'cpuPct', max(cpuPercent) AS 'cpuPeak',
       average(memoryUsedPercent) AS 'memPct'
FROM SystemSample SINCE 30 minutes ago FACET hostname LIMIT 10

SELECT average(diskUsedPercent) AS 'diskPct' FROM StorageSample SINCE 30 minutes ago FACET hostname LIMIT 10

-- Kubernetes
SELECT average(cpuUsedCores) AS 'cpuCores', average(cpuLimitCores) AS 'cpuLimit',
       average(memoryUsedBytes)/1024/1024 AS 'memMB'
FROM K8sContainerSample SINCE 30 minutes ago FACET containerName LIMIT 10

SELECT latest(podsAvailable) AS 'available', latest(podsDesired) AS 'desired',
       latest(podsUnavailable) AS 'unavailable'
FROM K8sDeploymentSample SINCE 30 minutes ago FACET deploymentName LIMIT 10

-- Mobile
SELECT average(responseTime) AS 'responseTimeSec',
       percentage(count(*), WHERE statusCode >= 400) AS 'errorRate'
FROM MobileRequest SINCE 30 minutes ago FACET appName LIMIT 10

-- Audit summary (24h)
SELECT count(*) FROM NrAuditEvent SINCE 1 day ago FACET actionIdentifier, actorEmail LIMIT 30

SELECT count(*) FROM NrAuditEvent WHERE actionIdentifier = 'entity.create'
SINCE 1 day ago COMPARE WITH 1 day ago

SELECT description, actorEmail, targetType, timestamp FROM NrAuditEvent
WHERE actionIdentifier IN ('apm_deployments.create','dashboard.create','dashboard.delete',
'workload.create','workload.update','user.change_type','user.update',
'secrets_service_api.secret.update','entity_created')
SINCE 1 day ago LIMIT 30
```

For change-tracking per entity, call `mcp__newrelic__list_change_events` with `history_period_hours: 24` for each top APM entity (run these calls in parallel in one message).

## Phase 3 — Enhanced Analysis (parallel)

For each critical / degraded entity found in Phase 2, in a single message fire all of:

- `mcp__newrelic__list_entity_error_groups` (entity_guid, Phase 1 time window)
- `mcp__newrelic__analyze_entity_logs` (entity_guid, Phase 1 time window)
- `mcp__newrelic__list_garbage_collection_metrics` (entity_guid, Phase 1 time window)
- `mcp__newrelic__search_incident` (entity_guid) — 7-day alert history

Account-wide enhanced NRQL (via `execute_nrql_query`, run in parallel):

```sql
SELECT * FROM AgentUpdate SINCE 7 days ago LIMIT 20
SELECT * FROM ServiceLevelSnapshot SINCE 1 day ago LIMIT 20
SELECT count(*) FROM Vulnerability SINCE 1 day ago FACET issueType, severity LIMIT 20
SELECT apdex(duration, t:0.5) FROM Transaction SINCE 1 day ago FACET appName LIMIT 10
SELECT count(*), latest(error.message) AS 'lastMessage' FROM TransactionError SINCE 30 minutes ago FACET appName, error.class LIMIT 20
SELECT count(*) FROM CsecEntitySupport SINCE 1 day ago FACET entity.name, agentVersion LIMIT 10
```

## Phase 4 — Compile Report

Save to `reports/account_health_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/account_health_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Sections (use HTML tables, centered headings, collapsible healthy sections):

0. **TL;DR Card** (MANDATORY — first section) — populated with:
   - **Overall Status**: 🔴/🟠/🟢 based on composite score (agent §1 rubric)
   - **Composite Score**: 100 − (15 × critical entities) − (5 × degraded entities) − (1 × unresolved alerts >24h)
   - **Top Risk**: highest-priority finding (lowest apdex + highest error-rate app, or breaching SLO)
   - **Biggest Regression vs Prior**: metric with largest absolute Δ from B2 / B4 snapshot comparison
   - **Most Urgent Action**: one line ending with `→ Next: @observability-agent app report <worst-app>`
   - **5-Bullet Summary**: domain totals (APM/Browser/Synth/Infra/K8s/Mobile healthy-vs-degraded), most impactful alert, agent-version flags, SLO breaches, feature-adoption gap

1. **Account Overview** — name, ID, user, sub-accounts
2. **Executive Summary** — cross-domain health matrix (domain, entities, healthy/degraded/critical)
3. **Entity Inventory** — counts by domain
4. **Open Incidents** — by priority
5. **APM Golden Signals** — grouped by Critical/Degraded/Healthy
6. **Browser Golden Signals** — Core Web Vitals with threshold evaluation
7. **Synthetics Golden Signals** — success rates and durations
8. **Infrastructure Golden Signals** — CPU, memory, disk, network
9. **Kubernetes Golden Signals** — containers, deployments, nodes
10. **Mobile Golden Signals** — response time, errors, crashes
11. **Agent Version Analysis** — current vs recommended, update reasons, security flags from AgentUpdate events
12. **Root Cause Analysis** — for each critical/degraded service: error class breakdown with actual messages, correlated log patterns, fix actions
13. **Service Level Objectives** — compliance %, error budget remaining, breach status from ServiceLevelSnapshot
14. **Apdex Trend** — 30m vs 24h per service to detect if issues are new or persistent
15. **Alert History (7 days)** — recurring patterns from NrAiIncident
16. **Security & Vulnerability Assessment** — counts by severity from Vulnerability events
17. **Audit Events (24h)** — summary + notable changes + entity creation delta
18. **NR Feature Adoption** — active features vs recommended additions
19. **Best Practices Assessment** — what's done well, areas for improvement
20. **Overall Verdict** — 🔴 CRITICAL / 🟠 DEGRADED / 🟢 HEALTHY (mirror composite score in TL;DR)
21. **Recommendations** — prioritized as Critical / High / Medium. **Every line MUST end with `→ Next:` + a concrete follow-up command.** Suggested runbook routing:
    - Critical APM error rate / apdex → `→ Next: @observability-agent app report <app>`
    - Recent deployment correlating with regression → `→ Next: @observability-agent deployment analysis for <app>`
    - Missing logs / tracing / synthetics / alerts / SLOs → `→ Next: @observability-agent gap analysis`
    - Individual app readiness → `→ Next: @observability-agent obs audit <app>`
    - Inter-run trend → `→ Next: @observability-agent diff account health`

### Metric Table Contract

Every metric table in this report MUST use these columns: `Entity | Current | Prior 30m | Δ | Status | Trend`, with emoji per `observability-agent.md` §2.

### Snapshot Sidecar — required contents

Write `reports/snapshots/account_health_<stem>.json` with:
- `report_type: "account_health"`, `generated_at`, `account`, `window`
- `summary.status`, `summary.score`, `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]` (largest 5 absolute Δ from B2)
- `sections[]` — one per domain (APM, Browser, Synthetics, Infra, K8s, Mobile, SLOs, Vulnerabilities, Agent Versions, Alerts). Each section lists `metrics[]` with `{ entity, metric, value, unit, status, prior_value, delta, trend }`.
- `recommendations[]` — each `{ priority, text, next_command }`.

The next `account-health` run will read the most recent matching JSON to provide prior-period deltas for list-based tools (open-incident counts, synthetic-monitor count, etc.) that don't support NRQL `COMPARE WITH`.

## Thresholds

| Domain | Metric | Healthy | Degraded | Critical |
|--------|--------|---------|----------|----------|
| APM | Error Rate | < 1% | 1-5% | > 5% |
| APM | Avg Response | < 500ms | 500ms-2s | > 2s |
| APM | Apdex | > 0.85 | 0.7-0.85 | < 0.7 |
| Browser | LCP | < 2.5s | 2.5-4s | > 4s |
| Browser | FID | < 100ms | 100-300ms | > 300ms |
| Browser | CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| Infra | CPU | < 70% | 70-90% | > 90% |
| Infra | Memory | < 80% | 80-95% | > 95% |
| Infra | Disk | < 80% | 80-95% | > 95% |
| Synthetics | Success | > 99% | 95-99% | < 95% |
| K8s | Pod Restarts | 0 | 1-5 | > 5 |
