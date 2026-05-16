# Application Deep-Dive Report

Generate a comprehensive observability report for a single application including all golden signals, root cause analysis, percentile latencies, SLO compliance, agent version, related entities, and best practices.

## Trigger
When the user says "app report for <name>", "report for <app>", "deep dive <app>", or runs `/app-report <name>`.

## Inputs
- **application_name** (required): The app to analyze. If omitted, list all reporting apps and ask.
- **lookback** (optional): Time window. Default: `30 minutes ago`.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6 for the TL;DR card, severity emoji, prior-period rules, snapshot sidecar, parallelization, and runbook-link formats. This skill inherits all of them.

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_apm_applications_rest`, `search_entities` (APPLICATION), `convert_time_period_to_epoch_ms` × 2 (current + prior-shifted −30m) | — (fire in one message) |
| **B2** | `get_entity_details`, `list_deployments_rest`, `list_application_hosts`, `list_open_incidents`, `list_change_events`, `list_related_entities`, `analyze_golden_metrics` **current**, `analyze_golden_metrics` **prior**, `analyze_transactions` **current**, `analyze_transactions` **prior**, `analyze_entity_logs`, `list_entity_error_groups`, `list_garbage_collection_metrics`, `list_recent_logs`, `search_incident`, all NRQL fallbacks (with `COMPARE WITH 30 minutes ago`) | B1 (needs entity_guid + application_id + windows) |
| **B3** | `analyze_golden_metrics` on each related Browser / Infra / K8s entity discovered in B2 (current + prior windows) | B2 (needs related-entity GUIDs) |
| **B4** | Read prior snapshot `reports/snapshots/app_<app>_*.json` (latest) for list-based comparison | — (local file read, parallel with B3) |

Current-window and prior-window `analyze_*` calls always ship in the same batch. Never serialize within a batch.

## Phase 1 — Identify the Application (parallel)

1. `mcp__newrelic__list_apm_applications_rest` — find app, get `application_id`
2. `mcp__newrelic__search_entities` — search with `entity_types: ["APPLICATION"]` to get `entity_guid`

## Phase 2 — Gather All Data (parallel after getting IDs, single message)

Call `mcp__newrelic__convert_time_period_to_epoch_ms` once with `"from 30 minutes ago until now"` and reuse the result as `{start_time_ms, end_time_ms}`. Then fire all of these in parallel:

### 2a. Entity + REST data
1. `mcp__newrelic__get_entity_details` with `entity_guid`
2. `mcp__newrelic__list_deployments_rest` with `application_id`
3. `mcp__newrelic__list_application_hosts` with `application_id`
4. `mcp__newrelic__list_open_incidents`
5. `mcp__newrelic__list_change_events` with `entity_guid`, `history_period_hours: 168`
6. `mcp__newrelic__list_related_entities` with `entity_guid` — to discover Browser, Infra, K8s relatives

### 2b. Purpose-built analyses (prefer these over raw NRQL)
7. `mcp__newrelic__analyze_golden_metrics` — entity_guid, 30m window
8. `mcp__newrelic__analyze_transactions` — entity_guid, 30m window, `error_transaction_limit: 10` — returns slowest + error transactions + percentiles
9. `mcp__newrelic__analyze_entity_logs` — entity_guid, 30m window — log error patterns
10. `mcp__newrelic__list_entity_error_groups` — entity_guid, 30m window — grouped errors with counts + messages
11. `mcp__newrelic__list_garbage_collection_metrics` — entity_guid, 30m window — JVM/GC pressure (if language is JVM-based)
12. `mcp__newrelic__list_recent_logs` — entity_guid, 30m window — raw recent log lines
13. `mcp__newrelic__search_incident` — entity_guid, last 7 days — alert history for this app

### 2c. NRQL fallbacks for anything tool-level doesn't cover
Call `mcp__newrelic__execute_nrql_query` for each of these **in parallel**:

```sql
-- Compare current 30m vs prior 30m (APM)
SELECT percentage(count(*), WHERE error IS true) AS 'errorRate',
       average(duration)*1000 AS 'avgResponseMs',
       rate(count(*),1 minute) AS 'throughputRpm',
       apdex(duration, t:0.5) AS 'apdex'
FROM Transaction WHERE appName = '<APP>'
SINCE 30 minutes ago COMPARE WITH 30 minutes ago

-- Browser per-app signals (entity golden metrics won't include this if Browser is a separate entity; use list_related_entities to discover the Browser guid and re-call analyze_golden_metrics on it)
SELECT average(largestContentfulPaint) AS 'lcpMs', average(firstInputDelay) AS 'fidMs',
       average(cumulativeLayoutShift) AS 'cls', average(firstContentfulPaint) AS 'fcpMs',
       average(interactionToNextPaint) AS 'inpMs', count(*) AS 'pageViews'
FROM PageViewTiming WHERE appName = '<APP>' SINCE 30 minutes ago

SELECT count(*) FROM JavaScriptError WHERE appName = '<APP>' SINCE 30 minutes ago FACET errorMessage LIMIT 10

-- Synthetic monitors associated with the app
SELECT percentage(count(*), WHERE result = 'SUCCESS') AS 'successRate', average(duration) AS 'avgDurationSec'
FROM SyntheticCheck WHERE monitorName LIKE '%<APP>%' SINCE 30 minutes ago FACET monitorName LIMIT 10

-- Infra for the app's hosts
SELECT average(cpuPercent) AS 'cpuPct', max(cpuPercent) AS 'cpuPeak',
       average(memoryUsedPercent) AS 'memPct', average(diskUsedPercent) AS 'diskPct'
FROM SystemSample SINCE 30 minutes ago FACET hostname LIMIT 10

-- Apdex trend (30m / 1h / 24h — three separate execute_nrql_query calls)
SELECT apdex(duration, t:0.5) FROM Transaction WHERE appName = '<APP>' SINCE 30 minutes ago
SELECT apdex(duration, t:0.5) FROM Transaction WHERE appName = '<APP>' SINCE 1 hour ago
SELECT apdex(duration, t:0.5) FROM Transaction WHERE appName = '<APP>' SINCE 1 day ago

-- Agent updates + SLOs + Vulnerabilities + K8s container
SELECT * FROM AgentUpdate WHERE clusterAgentId = '<APP_ID>' SINCE 7 days ago LIMIT 5
SELECT * FROM ServiceLevelSnapshot WHERE entity.name LIKE '%<APP>%' SINCE 1 day ago LIMIT 10
SELECT count(*) FROM Vulnerability SINCE 1 day ago FACET issueType, severity LIMIT 10
SELECT average(cpuUsedCores) AS 'cpuCores', average(cpuLimitCores) AS 'cpuLimit',
       average(memoryUsedBytes)/1024/1024 AS 'memMB'
FROM K8sContainerSample WHERE containerName LIKE '%<APP_LOWER>%' SINCE 30 minutes ago

-- Datastore + external dependency detail (Span-level)
SELECT average(duration)*1000 AS 'avgMs', max(duration)*1000 AS 'maxMs', count(*)
FROM Span WHERE category = 'datastore' AND service.name LIKE '%<APP>%'
SINCE 30 minutes ago FACET db.statement LIMIT 5

SELECT average(duration)*1000 AS 'avgMs', count(*) FROM Span
WHERE (category = 'http' OR span.kind = 'client') AND service.name LIKE '%<APP>%'
SINCE 30 minutes ago FACET peer.address LIMIT 10
```

## Phase 3 — Compile Report

Save to `reports/app_<app_name_snake_case>_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/app_<app_name_snake_case>_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Sections (use HTML tables, centered headings, collapsible healthy sections):

**0. TL;DR Card** (MANDATORY — first section) — populated with:
   - **Overall Status**: 🔴/🟠/🟢 — worst of {error_rate, avg_response, apdex} vs agent thresholds
   - **Composite Score**: 100 − (15 × critical-metric count) − (5 × degraded-metric count) − (2 × open alerts) − (2 × high-severity vulns)
   - **Top Risk**: worst metric + its value + root-cause one-liner (e.g. "Error rate 19% — MySQL connection exhaustion")
   - **Biggest Regression vs Prior**: current vs prior 30m with the largest Δ (error rate, P99, apdex, etc.)
   - **Most Urgent Action**: one line → Next: e.g. `→ Next: @observability-agent deployment analysis for <app>` if deploy correlation, else `→ Next: @observability-agent obs audit <app>`
   - **5-Bullet Summary**: headline APM number + top error class + P99/P50 ratio + SLO status + recent-deploy flag

**Core:**
1. **Application Overview** — name, language, health, reporting, hosts, instances
2. **APM Golden Signals** — current vs prior 30m with Δ, 🔴/🟠/🟢 Status, ⬆️/⬇️/➡️ Trend
3. **Top Errors** — error classes with counts and actual messages
4. **Slowest Transactions** — avg duration and call count

**Enhanced (NEW):**
5. **Root Cause Analysis** — for each error class: actual error message, correlated log patterns, database/external dependency involved, specific fix recommendations
6. **Response Time Percentiles** — P50/P90/P95/P99 with P99/P50 ratio, flag bimodal distributions and tail latency
7. **Database & External Dependencies** — slow queries from Span events (db.statement), external call latency by peer.address
8. **Apdex Trend (30m / 1h / 24h)** — detect if issue is recent or persistent
9. **Agent Version Analysis** — current vs recommended from AgentUpdate, security update flags
10. **Service Level Objectives** — SLO compliance %, error budget remaining from ServiceLevelSnapshot
11. **Alert History (7 days)** — recurring alert conditions for this app from NrAiIncident
12. **Kubernetes Container Health** — CPU/memory usage vs limits for the app's container
13. **Security Assessment** — vulnerabilities from Vulnerability events

**Related Entities:**
14. **Browser Golden Signals** — Core Web Vitals with threshold evaluation
15. **Synthetics** — related monitor success rates
16. **Infrastructure** — host-level CPU, memory, disk

**Verdict:**
17. **Deployments** — recent change tracking events
18. **Overall Verdict** — 🔴 CRITICAL / 🟠 DEGRADED / 🟢 HEALTHY (mirror TL;DR composite score)
19. **Recommendations** — prioritized Critical / High / Medium. **Every line ends with `→ Next:`.** Suggested routing:
    - Deploy correlates with regression → `→ Next: @observability-agent deployment analysis for <app>`
    - Missing SLOs / tracing / alerts → `→ Next: @observability-agent obs audit <app>`
    - Upstream dependency at fault → `→ Next: @observability-agent app report <dependency>`
    - Trend vs last run → `→ Next: @observability-agent diff app_<app>`
20. **Best Practices** — app-specific improvements (each with `→ Next:` runbook link)
21. **NR Feature Recommendations** — features that would help (Errors Inbox, Session Replay, Database Monitoring, etc.)

### Metric Table Contract

Every metric table MUST use columns: `Metric | Current | Prior 30m | Δ | Status | Trend`, with 🔴/🟠/🟢 emoji and ⬆️/⬇️/➡️ trend.

### Snapshot Sidecar — required contents

Write `reports/snapshots/app_<app>_<stem>.json` with:
- `report_type: "app_report"`, `generated_at`, `account`, `window`, `entity: { name, guid, language }`
- `summary.status`, `summary.score`, `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]`
- `sections[]` — APM Golden Signals, Errors, Percentiles, Apdex Trend, SLOs, Agent, K8s, Browser, Synthetics, Infra, Vulnerabilities. Each metric: `{ entity, metric, value, unit, status, prior_value, delta, trend }`.
- `recommendations[]` — `{ priority, text, next_command }`.

## Thresholds

| Domain | Metric | Healthy | Degraded | Critical |
|--------|--------|---------|----------|----------|
| APM | Error Rate | < 1% | 1-5% | > 5% |
| APM | Avg Response | < 500ms | 500ms-2s | > 2s |
| APM | Apdex | > 0.85 | 0.7-0.85 | < 0.7 |
| APM | P99/P50 Ratio | < 5x | 5-20x | > 20x |
| Browser | LCP | < 2.5s | 2.5-4s | > 4s |
| Browser | CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| Infra | CPU | < 70% | 70-90% | > 90% |
| Infra | Memory | < 80% | 80-95% | > 95% |
| K8s | CPU Utilization | < 60% limit | 60-80% | > 80% |
