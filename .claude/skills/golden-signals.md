# Golden Signals Report — All Entity Types

Generate a comprehensive golden signals report covering top 10 entities from every type (APM, Browser, Synthetics, Infrastructure, Kubernetes, Mobile) with root cause analysis, agent versions, SLOs, alert history, and best practices.

## Trigger
When the user says "golden signals", "all signals", "full signals report", "entity health", or runs `/golden-signals`.

## Inputs
- **lookback** (optional): Time window. Default: `30 minutes ago`.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6 for the TL;DR card, severity emoji, prior-period rules, snapshot sidecar, parallelization, and runbook-link formats. This skill inherits all of them.

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_available_new_relic_accounts`, `list_apm_applications_rest`, `list_synthetic_monitors`, `list_open_incidents`, `list_recent_issues`, `convert_time_period_to_epoch_ms` × 2 (current + prior-shifted −30m), `search_entity_with_tag` / `get_entity` for BROWSER, INFRA, MOBILE | — (fire in one message) |
| **B2** | For top 10 per domain (APM/Browser/Synth/Infra/K8s/Mobile), `analyze_golden_metrics` **current**, `analyze_golden_metrics` **prior**, plus all cross-entity `execute_nrql_query` calls (with `COMPARE WITH 30 minutes ago`) | B1 (needs entity GUIDs + windows) |
| **B3** | Per critical / degraded entity: `analyze_transactions`, `list_entity_error_groups`, `analyze_entity_logs`, `list_garbage_collection_metrics`, `search_incident`, account-wide enhanced NRQL (percentiles, apdex trend, AgentUpdate, ServiceLevelSnapshot, Vulnerability, Span-based DB/external, CsecEntitySupport) | B2 (only for entities that crossed DEGRADED / CRITICAL) |
| **B4** | Read prior snapshot `reports/snapshots/golden_signals_*.json` (latest) for list-based comparisons | — (local file read, parallel with B3) |

## Phase 1 — Account + Top-Entity Discovery (parallel, single message)

1. `mcp__newrelic__list_available_new_relic_accounts` — primary account
2. `mcp__newrelic__list_apm_applications_rest` — top APM apps
3. `mcp__newrelic__list_synthetic_monitors`
4. `mcp__newrelic__list_open_incidents`
5. `mcp__newrelic__list_recent_issues`
6. `mcp__newrelic__convert_time_period_to_epoch_ms` — `"from 30 minutes ago until now"`
7. `mcp__newrelic__search_entity_with_tag` (or `mcp__newrelic__get_entity`) as needed to find top entities per domain — e.g. `domains: ["BROWSER"]`, `domains: ["INFRA"]`, `domains: ["MOBILE"]`.

## Phase 2 — Golden Signals per Top Entity (parallel)

For each of up to 10 top entities per domain (APM, Browser, Synthetic, Infra/Host, K8s, Mobile), fire `mcp__newrelic__analyze_golden_metrics` in parallel in a **single message**. Pass `entity_guid`, `start_time_ms`, `end_time_ms` from Phase 1.

Where cross-entity account-wide views are needed (per-app facets, etc.), fire `mcp__newrelic__execute_nrql_query` in parallel:

```sql
-- APM top 10
SELECT percentage(count(*), WHERE error IS true) AS 'errorRate',
       average(duration)*1000 AS 'avgResponseMs',
       rate(count(*),1 minute) AS 'throughputRpm',
       apdex(duration, t:0.5) AS 'apdex',
       average(databaseDuration)*1000 AS 'dbTimeMs',
       average(externalDuration)*1000 AS 'extTimeMs'
FROM Transaction SINCE 30 minutes ago FACET appName LIMIT 10

-- Browser
SELECT average(largestContentfulPaint) AS 'lcpMs', average(firstInputDelay) AS 'fidMs',
       average(cumulativeLayoutShift) AS 'cls', average(firstContentfulPaint) AS 'fcpMs',
       average(interactionToNextPaint) AS 'inpMs'
FROM PageViewTiming SINCE 30 minutes ago FACET appName LIMIT 10

SELECT average(duration) AS 'pageLoadSec', count(*) AS 'pageViews'
FROM PageView SINCE 30 minutes ago FACET appName LIMIT 10

SELECT count(*) AS 'jsErrors' FROM JavaScriptError SINCE 30 minutes ago FACET appName LIMIT 10

SELECT average(timeToSettle) AS 'ajaxResponseMs', count(*) AS 'ajaxCalls'
FROM AjaxRequest SINCE 30 minutes ago FACET appName LIMIT 10

-- Synthetics
SELECT percentage(count(*), WHERE result = 'SUCCESS') AS 'successRate',
       average(duration) AS 'avgDurationSec', count(*) AS 'totalChecks'
FROM SyntheticCheck SINCE 30 minutes ago FACET monitorName LIMIT 10

-- Infrastructure
SELECT average(cpuPercent) AS 'cpuPct', max(cpuPercent) AS 'cpuPeak',
       average(memoryUsedPercent) AS 'memPct'
FROM SystemSample SINCE 30 minutes ago FACET hostname LIMIT 10

SELECT average(diskUsedPercent) AS 'diskPct'
FROM StorageSample SINCE 30 minutes ago FACET hostname LIMIT 10

SELECT average(receiveBytesPerSecond)/1024 AS 'rxKBs',
       average(transmitBytesPerSecond)/1024 AS 'txKBs'
FROM NetworkSample SINCE 30 minutes ago FACET hostname LIMIT 10

-- Kubernetes
SELECT latest(status) AS 'status', sum(restartCount) AS 'restarts', latest(isReady) AS 'ready'
FROM K8sPodSample SINCE 30 minutes ago FACET podName LIMIT 10

SELECT average(cpuUsedCores) AS 'cpuCores', average(cpuLimitCores) AS 'cpuLimit',
       average(memoryUsedBytes)/1024/1024 AS 'memMB'
FROM K8sContainerSample SINCE 30 minutes ago FACET containerName LIMIT 10

SELECT latest(podsAvailable) AS 'available', latest(podsDesired) AS 'desired',
       latest(podsUnavailable) AS 'unavailable'
FROM K8sDeploymentSample SINCE 30 minutes ago FACET deploymentName LIMIT 10

SELECT average(allocatableCpuCoresUtilization) AS 'cpuPct',
       average(allocatableMemoryUtilization) AS 'memPct'
FROM K8sNodeSample SINCE 30 minutes ago FACET nodeName LIMIT 10

-- Mobile
SELECT average(responseTime) AS 'responseTimeSec',
       percentage(count(*), WHERE statusCode >= 400) AS 'errorRate', count(*)
FROM MobileRequest SINCE 30 minutes ago FACET appName LIMIT 10

SELECT count(*) AS 'crashes' FROM MobileCrash SINCE 30 minutes ago FACET appName LIMIT 10
```

## Phase 3 — Enhanced Analysis (parallel)

Per critical / degraded entity (GUID from Phase 2), fire in one message:

- `mcp__newrelic__analyze_transactions` — slow + error transactions + percentiles
- `mcp__newrelic__list_entity_error_groups` — grouped errors with messages
- `mcp__newrelic__analyze_entity_logs` — log error patterns
- `mcp__newrelic__list_garbage_collection_metrics` — GC/memory metrics
- `mcp__newrelic__search_incident` — 7-day alert history per entity

Account-wide (via `mcp__newrelic__execute_nrql_query`, in parallel):

```sql
SELECT percentile(duration, 50, 90, 95, 99) FROM Transaction SINCE 30 minutes ago FACET appName LIMIT 10
SELECT apdex(duration, t:0.5) FROM Transaction SINCE 1 hour ago FACET appName LIMIT 10
SELECT apdex(duration, t:0.5) FROM Transaction SINCE 1 day ago FACET appName LIMIT 10
SELECT * FROM AgentUpdate SINCE 7 days ago LIMIT 20
SELECT * FROM ServiceLevelSnapshot SINCE 1 day ago LIMIT 20
SELECT count(*) FROM Vulnerability SINCE 1 day ago FACET issueType, severity LIMIT 20
SELECT average(duration)*1000 AS 'avgMs', max(duration)*1000 AS 'maxMs', count(*)
FROM Span WHERE category = 'datastore' SINCE 30 minutes ago FACET db.statement LIMIT 10
SELECT average(duration)*1000 AS 'avgMs', count(*) FROM Span
WHERE category = 'http' OR span.kind = 'client'
SINCE 30 minutes ago FACET service.name, peer.address LIMIT 20
SELECT count(*) AS 'spans', average(duration)*1000 AS 'avgMs'
FROM Span SINCE 30 minutes ago FACET service.name LIMIT 10
SELECT count(*) FROM CsecEntitySupport SINCE 1 day ago FACET entity.name, agentVersion LIMIT 10
```

## Phase 4 — Compile Report

Save to `reports/golden_signals_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/golden_signals_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Sections (HTML-formatted, centered headings, collapsible healthy sections):

**0. TL;DR Card** (MANDATORY — first section):
   - **Overall Status**: 🔴/🟠/🟢 — worst across all domains
   - **Composite Score**: 100 − (15 × Σ critical-entity-count across domains) − (5 × Σ degraded-entity-count)
   - **Top Risk**: worst entity across all domains (e.g. worst APM error rate, worst K8s restart count)
   - **Biggest Regression vs Prior**: entity + metric with largest Δ vs prior window
   - **Most Urgent Action**: `→ Next: @observability-agent app report <worst-entity>`
   - **5-Bullet Summary**: one per domain — e.g. "APM: 2 critical, 3 degraded, 12 healthy"

**Executive:**
1. **Executive Summary** — cross-domain health matrix (🔴 🟠 🟢 counts per domain)
2. **Top Issues Table** — numbered priority list of all critical/degraded findings (each row ends with `→ Next:` link)

**Golden Signals (per domain):**
3. **APM** — grouped: Critical Services, Degraded, Healthy (collapsible)
4. **Browser** — Core Web Vitals with threshold evaluation
5. **Synthetics** — success rates, durations, failing monitors highlighted
6. **Infrastructure** — Compute (CPU/mem), Storage (disk), Network I/O
7. **Kubernetes** — Pods, Containers, Deployments, Nodes
8. **Mobile** — or "No data" if empty

**Enhanced Sections (NEW):**
9. **Agent Version Analysis** — current vs recommended from AgentUpdate, CSEC versions, security update flags
10. **Root Cause Analysis** — for each critical/degraded service: error class + actual message, correlated log patterns, DB/external dependency root cause, specific fix actions
11. **Response Time Percentiles** — P50/P90/P95/P99 per app, P99/P50 ratio, bimodal detection
12. **Service Level Objectives** — compliance %, error budget remaining, breached SLOs from ServiceLevelSnapshot
13. **Apdex Trend (30m / 1h / 24h)** — new issue vs persistent
14. **Alert History (7 days)** — recurring patterns from NrAiIncident, chronic conditions
15. **Database & Slow Queries** — query performance from Span, connection pool assessment
16. **Distributed Tracing** — span counts per service, external service dependency map
17. **Security & Vulnerability Assessment** — counts by severity
18. **NR Feature Adoption** — active vs recommended features (Errors Inbox, Session Replay, DB Monitoring, AIOps, etc.)
19. **Best Practices Assessment** — what's done well vs areas for improvement

**Verdict:**
20. **Overall Verdict** — 🔴 CRITICAL / 🟠 DEGRADED / 🟢 HEALTHY (mirror TL;DR composite score)
21. **Recommendations** — prioritized Critical / High / Medium. **Every line ends with `→ Next:`.** Suggested routing:
    - Critical APM / Browser / K8s entity → `→ Next: @observability-agent app report <entity>`
    - Recent deploy correlates with regression → `→ Next: @observability-agent deployment analysis for <entity>`
    - Coverage gap suspected (missing logs / alerts / SLOs) → `→ Next: @observability-agent gap analysis`
    - Run-over-run trend → `→ Next: @observability-agent diff golden_signals`

### Metric Table Contract

Every metric table (per domain) uses columns: `Entity | Current | Prior 30m | Δ | Status | Trend`, with 🔴/🟠/🟢 + ⬆️/⬇️/➡️.

### Snapshot Sidecar — required contents

Write `reports/snapshots/golden_signals_<stem>.json` with:
- `report_type: "golden_signals"`, `generated_at`, `account`, `window`
- `summary.status`, `summary.score`, `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]` (largest 10 absolute Δ)
- `sections[]` — one per domain (APM, Browser, Synthetics, Infra, K8s, Mobile, Percentiles, SLOs, Agent Versions, Alerts, Vulnerabilities, Span-based DB/External). Each metric `{ entity, metric, value, unit, status, prior_value, delta, trend }`.
- `recommendations[]` — `{ priority, text, next_command }`.

## Thresholds

| Domain | Metric | Healthy | Degraded | Critical |
|--------|--------|---------|----------|----------|
| APM | Error Rate | < 1% | 1-5% | > 5% |
| APM | Avg Response | < 500ms | 500ms-2s | > 2s |
| APM | Apdex | > 0.85 | 0.7-0.85 | < 0.7 |
| Browser | LCP | < 2500ms | 2500-4000ms | > 4000ms |
| Browser | FID | < 100ms | 100-300ms | > 300ms |
| Browser | CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| Browser | FCP | < 1800ms | 1800-3000ms | > 3000ms |
| Browser | INP | < 200ms | 200-500ms | > 500ms |
| Synthetics | Success | > 99% | 95-99% | < 95% |
| Infra | CPU | < 70% | 70-90% | > 90% |
| Infra | Memory | < 80% | 80-95% | > 95% |
| Infra | Disk | < 80% | 80-95% | > 95% |
| K8s | Restarts (30m) | 0 | 1-5 | > 5 |
| K8s | Pods Unavail | 0 | 1-2 | > 2 |
| Mobile | Error Rate | < 1% | 1-5% | > 5% |
| Mobile | Crash Rate | < 0.5% | 0.5-2% | > 2% |
