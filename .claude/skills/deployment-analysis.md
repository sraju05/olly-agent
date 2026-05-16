# Deployment Analysis Report

Analyze recent deployments with before/after metric comparison, change tracking, root cause analysis, agent version impact, SLO compliance, percentile latencies, and rollback assessment.

## Trigger
When the user says "deployment analysis", "analyze deployment", "deployment report", "what deployed", or runs `/deployment-analysis`.

## Inputs
- **application_name** (optional): Focus on a specific app. If omitted, analyze ALL recent deployments.
- **lookback** (optional): Time window. Default: `1 day ago`.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6. This skill inherits the TL;DR card, severity emoji, snapshot sidecar, parallelization rules, and runbook links. Note: prior-period comparison is **natively** the core purpose of this skill (pre vs post deploy), so `analyze_deployment_impact` covers §3 without shifted-window calls — but the snapshot sidecar still reflects pre/prior state.

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_apm_applications_rest`, `list_open_incidents`, `list_recent_issues`, `convert_time_period_to_epoch_ms` (deploy window), `execute_nrql_query` on `NrAuditEvent` (account-wide `apm_deployments.create` audit) | — (fire in one message) |
| **B2** | Per reporting app in parallel: `list_change_events` (history_period_hours: 24), `list_deployments_rest` | B1 (needs entity_guid / application_id) |
| **B3** | Per deployed entity (parallel): `analyze_deployment_impact`, `analyze_transactions`, `analyze_entity_logs`, `list_entity_error_groups`, `search_incident`, `list_garbage_collection_metrics` | B2 (needs deployment timestamp) |
| **B4** | Account-wide `execute_nrql_query` on `AgentUpdate`, `ServiceLevelSnapshot`, `Vulnerability` | B1 (parallel with B3) |
| **B5** | Read prior snapshot `reports/snapshots/deployment_analysis_*.json` for run-over-run context | — (local file read, parallel with B3/B4) |

## Phase 1 — Discover Deployments (parallel, single message)

1. `mcp__newrelic__list_apm_applications_rest` — get every reporting APM app (with `application_id`, `entity_guid`)
2. `mcp__newrelic__list_open_incidents`
3. `mcp__newrelic__list_recent_issues` — recent alert issues in the account
4. For every reporting app (parallel):
   - `mcp__newrelic__list_change_events` with `entity_guid`, `history_period_hours: 24` — primary source for deployments + change markers (replaces `ChangeTrackingEvent` NRQL)
   - `mcp__newrelic__list_deployments_rest` with `application_id` — REST v2 deployments fallback
5. For an account-wide audit of deploy events, call `mcp__newrelic__execute_nrql_query`:
```sql
SELECT description, actorEmail, targetType, targetId, timestamp FROM NrAuditEvent
WHERE actionIdentifier = 'apm_deployments.create' SINCE 1 day ago LIMIT 20
```

## Phase 2 — Pre/Post Comparison (one `analyze_deployment_impact` per deployed entity)

For each deployment found in Phase 1, call **in parallel**:

1. `mcp__newrelic__analyze_deployment_impact`
   - `entity_guid`: target APM entity
   - `deployment_timestamp_ms`: deployment time (convert with `mcp__newrelic__convert_time_period_to_epoch_ms` if you only have a human-readable timestamp)
   - `account_id`: from Phase 1
   — this single call returns the full pre/post metric comparison, regression report, and recommendations; no manual NRQL comparison needed.

2. In the same message, fire the complementary analyses:
   - `mcp__newrelic__analyze_transactions` (entity_guid, window = from deploy → now) for slow/error transactions + percentiles
   - `mcp__newrelic__analyze_entity_logs` (entity_guid, window = from deploy → now) for post-deploy log errors
   - `mcp__newrelic__list_entity_error_groups` (entity_guid, window = from deploy → now) for grouped errors

Use `mcp__newrelic__convert_time_period_to_epoch_ms` once to derive `{start_time_ms, end_time_ms}` and reuse.

## Phase 3 — Enhanced Context (parallel)

Per deployed entity:
- `mcp__newrelic__search_incident` (entity_guid, `start_time_ms` = deploy time) — alerts that fired during/after the deployment window
- `mcp__newrelic__list_garbage_collection_metrics` (entity_guid, same window) — GC/memory pressure post-deploy

Account-wide (run in parallel via `mcp__newrelic__execute_nrql_query`):

```sql
SELECT * FROM AgentUpdate SINCE 7 days ago LIMIT 20
SELECT * FROM ServiceLevelSnapshot SINCE 1 day ago LIMIT 20
SELECT count(*) FROM Vulnerability SINCE 1 day ago FACET issueType, severity LIMIT 10
```

## Phase 4 — Compile Report

Save to `reports/deployment_analysis_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/deployment_analysis_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Sections (use HTML tables, centered headings):

**0. TL;DR Card** (MANDATORY — first section):
   - **Overall Status**: 🔴 CRITICAL if any deploy caused >5% error-rate spike or >50% latency increase; 🟠 DEGRADED on 1–5% / 10–50%; 🟢 HEALTHY if all deploys neutral/positive
   - **Composite Score**: 100 − (25 × critical-deploys) − (10 × degraded-deploys)
   - **Top Risk**: worst-regressing deployment with app + version + metric delta
   - **Biggest Regression vs Prior**: largest pre→post Δ from `analyze_deployment_impact` across all deployed apps
   - **Most Urgent Action**: `→ Next:` either a rollback recommendation or `@observability-agent app report <regressed-app>`
   - **5-Bullet Summary**: total deploys (24h), # POSITIVE/NEUTRAL/NEGATIVE/CRITICAL, top regressed app, new SLO breaches post-deploy, new vulnerabilities introduced

**Core:**
1. **Deployment Summary** — table: app, version, type (Rolling/Canary/Basic), user, timestamp, commit, description
2. **Deployment Timeline** — ASCII timeline showing deploy sequence and reverts
3. **Pre vs Post Comparison** — metric delta table with 🔴/🟠/🟢 Status + ⬆️/⬇️/➡️ Trend per deployed app
4. **New Errors Post-Deploy** — error classes with actual messages and counts
5. **Slowest Transactions Post-Deploy** — top 10 by avg duration

**Enhanced (NEW):**
6. **Root Cause Analysis** — for each degraded app: error deep-dive with log correlation, identify primary cause (DB connection exhaustion, timeout, downstream failure, etc.), provide specific fix actions
7. **Response Time Percentiles** — P50/P90/P95/P99 post-deploy, P99/P50 ratio to detect tail latency, flag bimodal distributions
8. **Agent Version Context** — was an agent updated? Current vs recommended from AgentUpdate, security flags
9. **SLO Impact** — which SLOs affected, error budget burn post-deploy from ServiceLevelSnapshot
10. **Alert Correlation** — NrAiIncident events that fired during/after deployment window, recurring patterns
11. **Security Impact** — new vulnerabilities introduced post-deploy from Vulnerability events
12. **Rollback Assessment** — based on metric deltas, explicit YES/NO rollback recommendation with reasoning

**Verdict:**
13. **Best Practices** — deployment hygiene: canary strategy %, automated rollback, observability gaps (each with `→ Next:` runbook link)
14. **Overall Impact** — 🟢 POSITIVE / ⚪ NEUTRAL / 🟠 NEGATIVE / 🔴 CRITICAL (mirror TL;DR composite score)
15. **Recommendations** — prioritized Critical / High / Medium. **Every line ends with `→ Next:`.** Suggested routing:
    - Confirmed regression → `→ Next: @observability-agent app report <app>` (or an explicit rollback note)
    - Deploy caused SLO breach → `→ Next: @observability-agent obs audit <app>`
    - Multiple apps degraded post-deploy → `→ Next: @observability-agent account health`
    - Trend vs last deploy → `→ Next: @observability-agent diff deployment_analysis`

### Metric Table Contract

Every metric table (Pre/Post Comparison, Percentiles, etc.) uses columns: `App | Metric | Pre | Post | Δ | Status | Trend`, with 🔴/🟠/🟢 and ⬆️/⬇️/➡️ emoji.

### Snapshot Sidecar — required contents

Write `reports/snapshots/deployment_analysis_<stem>.json` with:
- `report_type: "deployment"`, `generated_at`, `account`, `window`
- `summary.status`, `summary.score`, `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]` (largest pre→post absolute Δ per deployed app)
- `sections[]` — Deployments, Pre/Post Metrics, New Errors, Percentiles, Agent Updates, SLO Impact, Alert Correlation, Vulnerabilities. Each metric `{ entity, metric, value, unit, status, prior_value, delta, trend }` where `prior_value` is the pre-deploy value.
- `recommendations[]` — `{ priority, text, next_command }`.

## Impact Thresholds

| Metric Change | Positive | Neutral | Negative | Critical |
|--------------|----------|---------|----------|----------|
| Error Rate | Decreased | < 0.5% change | +0.5-5% | +5%+ |
| Avg Response | Faster 10%+ | < 10% change | +10-50% slower | +50%+ slower |
| Apdex | Improved | < 0.05 change | -0.05 to -0.15 | -0.15+ |
| Throughput | +10%+ | < 10% change | -10-30% | -30%+ |
| P99 Latency | Decreased | < 20% change | +20-100% | +100%+ |
