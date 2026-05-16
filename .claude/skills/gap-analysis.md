# Gap Analysis Report

Identify uninstrumented entities, missing observability coverage, and services where New Relic can be added — external services without APM, missing logs, missing distributed tracing, missing browser/synthetics/alerts/SLOs, and infrastructure without instrumentation.

## Trigger
When the user says "gap analysis", "instrumentation gaps", "coverage gaps", "what's not monitored", "uninstrumented", or runs `/gap-analysis`.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6 for the TL;DR card, severity emoji, snapshot sidecar, parallelization, and runbook-link formats. This skill inherits all of them. Prior-period comparison for coverage % uses the snapshot JSON from the most recent prior `reports/snapshots/gap_analysis_*.json` run (coverage rarely changes within a 30-minute window, so NRQL `COMPARE WITH` is unnecessary).

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_available_new_relic_accounts`, `list_apm_applications_rest`, `list_synthetic_monitors`, `list_alert_policies`, `search_entities` × APPLICATION, `search_entities` × HOST, `list_entity_types` | — (fire in one message) |
| **B2** | All `execute_nrql_query` gap-detection queries (Phase 2 + Phase 3 blocks below) in parallel | B1 |
| **B3** | Per APM entity: `list_related_entities`, `list_change_events` (history_period_hours: 720), `search_incident` | B1 (parallel with B2) |
| **B4** | Read prior snapshot `reports/snapshots/gap_analysis_*.json` (latest) — compute coverage % deltas vs prior run | — (local file read, parallel with B2/B3) |

## Phase 1 — Parallel Discovery (run ALL in a single message)

1. `mcp__newrelic__list_available_new_relic_accounts` — accounts + user
2. `mcp__newrelic__list_apm_applications_rest`
3. `mcp__newrelic__list_synthetic_monitors`
4. `mcp__newrelic__list_alert_policies`
5. `mcp__newrelic__search_entities` — `entity_types: ["APPLICATION"]`
6. `mcp__newrelic__search_entities` — `entity_types: ["HOST"]`
7. `mcp__newrelic__list_entity_types` — catalog of valid domain/type pairs (cached reference)

## Phase 2 — Gap Detection (parallel `execute_nrql_query` calls)

Fire each of these as a separate `mcp__newrelic__execute_nrql_query` call **in a single message**:

```sql
-- External services observed but possibly uninstrumented
SELECT uniqueCount(id) AS 'calls', average(duration)*1000 AS 'avgMs'
FROM Span WHERE category = 'http' OR span.kind = 'client'
SINCE 1 day ago FACET peer.address LIMIT 50

-- Instrumented APM apps
SELECT uniqueCount(host) AS 'hosts', count(*) AS 'txns'
FROM Transaction SINCE 1 day ago FACET appName LIMIT 50

-- Apps with logs
SELECT count(*) FROM Log SINCE 1 day ago FACET service_name LIMIT 50

-- Apps with spans (distributed tracing)
SELECT count(*) FROM Span SINCE 1 day ago FACET service.name LIMIT 50

-- Browser-instrumented apps
SELECT count(*) FROM PageView SINCE 1 day ago FACET appName LIMIT 50

-- Synthetics coverage
SELECT count(*) FROM SyntheticCheck SINCE 1 day ago FACET monitorName LIMIT 50

-- SLO coverage
SELECT latest(sliCompliance) FROM ServiceLevelSnapshot SINCE 1 day ago FACET entity.name LIMIT 50
```

Optional: for each APM entity found in Phase 1, call `mcp__newrelic__list_related_entities` (parallel) to surface direct dependencies — this supports cross-service gap detection (service A calls service B, but B has no APM).

## Phase 3 — Infrastructure + K8s Gap Detection (parallel)

Fire each of these as a separate `mcp__newrelic__execute_nrql_query` call **in a single message**:

```sql
-- Infra hosts
SELECT latest(cpuPercent) AS 'cpu', latest(memoryUsedPercent) AS 'mem'
FROM SystemSample SINCE 1 day ago FACET hostname LIMIT 50

-- Hosts with APM apps running on them
SELECT uniqueCount(appName) AS 'apmApps'
FROM Transaction SINCE 1 day ago FACET host LIMIT 50

-- K8s containers
SELECT latest(status), latest(podName), latest(namespaceName)
FROM K8sContainerSample SINCE 1 day ago FACET containerName LIMIT 50

-- Hosts with logs
SELECT count(*) AS 'logCount' FROM Log SINCE 1 day ago FACET hostname LIMIT 50

-- Processes per host
SELECT latest(commandLine), latest(cpuPercent)
FROM ProcessSample SINCE 1 day ago FACET hostname, processDisplayName LIMIT 50

-- Orphaned logs (no service attribution)
SELECT count(*) FROM Log WHERE service_name IS NULL
SINCE 1 day ago FACET hostname LIMIT 20
```

For per-entity change-tracking coverage, prefer `mcp__newrelic__list_change_events` (entity_guid, history_period_hours: 720). For alert coverage per entity, prefer `mcp__newrelic__search_incident` (entity_guid). Fall back to NRQL only for cross-account views:

```sql
SELECT count(*) FROM NrAiIncident SINCE 30 days ago FACET entity.name LIMIT 50
SELECT count(*) FROM ChangeTrackingEvent SINCE 30 days ago FACET entity.name LIMIT 50
```

## Phase 4 — Cross-Reference & Compile Report

### Gap Identification Logic

Compare query results to find gaps:

1. **Uninstrumented External Services** — `externalServices` `peer.address` values NOT matching any `instrumentedApps` `appName`. These are downstream dependencies called via HTTP/gRPC but not running a New Relic agent. Exclude known infrastructure endpoints (databases, caches, message queues) from the "add APM" recommendation — instead recommend integration monitoring for those.

2. **APM Apps Without Logs** — `instrumentedApps` `appName` entries NOT found in `appsWithLogs` `service_name`. Note: log service names may use different casing or naming conventions (e.g., "Frontend" vs "frontendservice"). Apply fuzzy matching: lowercase both, strip spaces/hyphens, check if one contains the other.

3. **APM Apps Without Distributed Tracing** — `instrumentedApps` `appName` NOT in `appsWithSpans` `service.name`. Same fuzzy matching as above.

4. **Missing Browser Monitoring** — `instrumentedApps` apps NOT in `browserApps`. Only flag services that are likely web-facing (Go/Node.js/Python/Ruby/PHP frontend services, NOT background workers or gRPC-only services).

5. **Missing Synthetic Monitoring** — Web-facing APM apps (especially Frontend-type services) NOT covered by any synthetic monitor. Cross-reference app names against `syntheticsMonitors` monitor names.

6. **Services Without SLOs** — `instrumentedApps` `appName` NOT in `serviceLevels` `entity.name`. Every production service should have at least latency and success SLOs.

7. **Services Without Alert Coverage** — `instrumentedApps` `appName` NOT in `alertConditions` `entity.name`. Every production service should have at least error rate and latency alerts.

8. **Infrastructure Hosts Without APM** — `infraHosts` `hostname` NOT in `hostsWithAPM` `host`. These are hosts running workloads visible to infra agent but no application is instrumented.

9. **K8s Containers Without APM** — `k8sContainers` `containerName` NOT matching any instrumented app name. Exclude system containers (kube-system namespace, newrelic agents, coredns, load balancers, etc.).

10. **Hosts Without Log Forwarding** — `infraHosts` `hostname` NOT in `hostsWithLogs` `hostname`.

11. **Services Without Deployment Tracking** — `instrumentedApps` NOT in `changeTracking` `entity.name`.

12. **Orphaned Logs** — `logsWithoutService` entries: logs arriving without `service_name` attribution, grouped by hostname.

### Coverage Score Calculation

```
Overall Coverage Score = average of all domain coverage percentages:
- APM Coverage: (instrumented apps / total known services) * 100
- Log Coverage: (apps with logs / total instrumented apps) * 100
- Tracing Coverage: (apps with spans / total instrumented apps) * 100
- Browser Coverage: (apps with browser / web-facing apps) * 100
- Synthetics Coverage: (monitored URLs / web-facing apps) * 100
- Alert Coverage: (apps with alerts / total instrumented apps) * 100
- SLO Coverage: (apps with SLOs / total instrumented apps) * 100
- Infra Coverage: (hosts with APM / total hosts) * 100
- Log Forwarding: (hosts with logs / total hosts) * 100
```

Save to `reports/gap_analysis_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/gap_analysis_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Sections (use HTML tables, centered headings):

**0. TL;DR Card** (MANDATORY — first section):
   - **Overall Status**: 🔴 POOR (<70% overall coverage) / 🟠 NEEDS IMPROVEMENT (70–90%) / 🟢 GOOD (>90%)
   - **Composite Score**: round(overall_coverage_score) from the formula in this skill
   - **Top Risk**: worst-covered domain + its % (e.g. "SLO coverage 32% — 18 services without SLOs")
   - **Biggest Regression vs Prior**: largest drop in any coverage % vs prior `reports/snapshots/gap_analysis_*.json` snapshot
   - **Most Urgent Action**: `→ Next: @observability-agent obs audit <most-critical-uninstrumented-service>`
   - **5-Bullet Summary**: # uninstrumented services, # missing logs, # missing alerts, # missing SLOs, # hosts without APM

0. **Account Overview** — name, ID, user
1. **Executive Summary** — overall instrumentation coverage score, domain coverage matrix table

```
| Domain | Total Entities | Covered | Gaps | Coverage % | Status |
```

Status: > 90% = GOOD, 70-90% = NEEDS IMPROVEMENT, < 70% = POOR

3. **Uninstrumented External Services** — table of peer addresses seen in distributed traces but missing their own APM agent, with call volume and avg latency

```
| External Endpoint | Calls (24h) | Avg Latency | Called By | Recommendation |
```

Recommendation: "Install APM agent" for app services, "Enable integration" for databases/caches/queues

4. **APM Services Without Log Forwarding** — services sending transactions but no logs

```
| Service | Language | Throughput | Hosts | Log Gap Action |
```

5. **APM Services Without Distributed Tracing** — services not contributing span data

```
| Service | Language | Throughput | Tracing Gap Action |
```

6. **Missing Browser Monitoring** — web-facing apps without browser agent

```
| Service | Language | Throughput | Web-Facing? | Browser Gap Action |
```

7. **Missing Synthetic Monitoring** — services without synthetic checks

```
| Service | Type | Existing Monitors | Gap Action |
```

8. **Services Without Alert Coverage** — no alert conditions configured

```
| Service | Error Rate | Throughput | Alert Gap Action |
```

9. **Services Without SLOs** — no Service Level Objectives defined

```
| Service | Current Apdex | Throughput | SLO Gap Action |
```

10. **Infrastructure Hosts Without APM** — hosts with infra agent but no APM

```
| Hostname | CPU % | Memory % | Processes Running | APM Gap Action |
```

11. **K8s Containers Without APM** — containers in clusters without instrumentation

```
| Container | Namespace | Pod | Status | APM Gap Action |
```

Exclude system containers from recommendations (kube-system, newrelic-*, coredns, aws-*)

12. **Hosts Without Log Forwarding** — infrastructure hosts not sending logs

```
| Hostname | CPU % | Memory % | Log Forwarding Action |
```

13. **Services Without Deployment Tracking** — no ChangeTrackingEvent markers

```
| Service | Last Deploy Known? | Deployment Tracking Action |
```

14. **Orphaned Logs** — logs arriving without service_name attribution

```
| Hostname | Orphaned Log Count (24h) | Action |
```

15. **Instrumentation Coverage Matrix** — visual summary

```
| Service | APM | Logs | Tracing | Browser | Synthetics | Alerts | SLOs | Deploy Tracking |
```

Use checkmarks and X marks: installed = present, gap = **MISSING**

16. **Recommendations** — prioritized as Critical / High / Medium. **Every line ends with `→ Next:`.**

- **Critical:** Uninstrumented services handling production traffic, hosts without any monitoring
  - `→ Next: @observability-agent obs audit <service>` to generate per-service remediation steps
- **High:** Missing logs on APM services, missing alerts on critical services, missing SLOs
  - `→ Next: @observability-agent app report <service>` to prioritize which services to fix first
- **Medium:** Missing browser monitoring, missing synthetics, missing deployment tracking, orphaned logs
  - `→ Next: @observability-agent obs audit <service>` per service
- **Track coverage drift across runs:** `→ Next: @observability-agent diff gap_analysis`

### Coverage Table Contract

The Instrumentation Coverage Matrix MUST include a `Status` column (🔴/🟠/🟢) per service and a `Δ vs Prior` column showing domains that gained or lost coverage vs the last snapshot.

### Snapshot Sidecar — required contents

Write `reports/snapshots/gap_analysis_<stem>.json` with:
- `report_type: "gap"`, `generated_at`, `account`
- `summary.status`, `summary.score` (overall coverage %), `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]` (coverage % change per domain)
- `sections[]` — one per domain (APM, Logs, Tracing, Browser, Synthetics, Alerts, SLOs, Infra, Log Forwarding, Change Tracking). Each section carries `coverage_percent`, `covered_count`, `total_count`, `prior_coverage_percent`, `delta`, `trend`, and `gaps[]` (the uninstrumented entities).
- `recommendations[]` — `{ priority, text, next_command }`.

## Thresholds

| Coverage Domain | Good | Needs Improvement | Poor |
|----------------|------|-------------------|------|
| APM Coverage | > 90% | 70-90% | < 70% |
| Log Coverage | > 80% | 50-80% | < 50% |
| Tracing Coverage | > 80% | 50-80% | < 50% |
| Browser Coverage | > 70% | 40-70% | < 40% |
| Synthetics Coverage | > 60% | 30-60% | < 30% |
| Alert Coverage | > 90% | 70-90% | < 70% |
| SLO Coverage | > 80% | 50-80% | < 50% |
| Infra Host Coverage | > 80% | 50-80% | < 50% |
| Log Forwarding | > 80% | 50-80% | < 50% |

## Report Formatting Rules

- Use HTML `<table>` with `align="right"` for numbers, `align="center"` for status
- Use `<div align="center">` for section headings
- Group gaps by severity: Critical > High > Medium
- Use `<details>/<summary>` for collapsible sections where coverage is > 90%
- Use `<b>` bold for **MISSING** gaps
- Use checkmarks for present coverage, bold **MISSING** for gaps in the matrix
- Include a numbered priority table in the recommendations section
- Use `<br>` for spacing between sections
