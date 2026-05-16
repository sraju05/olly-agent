# Observability Audit — App Readiness Checklist

Run a per-app observability readiness audit: check whether APM, Logs, Distributed Tracing, Synthetics, Alerts, SLOs, Browser monitoring, Deployment markers (Harness CI/CD), Infrastructure, Custom Instrumentation, and Dashboards are in place. Produce a PASS / FAIL / WARN checklist with specific remediation steps for anything missing.

## Trigger
When the user says "obs audit", "observability audit", "readiness check", "instrumentation check", "is <app> instrumented", "observability checklist", or runs `/obs-audit <name>`.

## Inputs
- **application_name** (required): The app to audit. If omitted, list all reporting apps and ask.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6 for the TL;DR card, severity emoji, snapshot sidecar, parallelization, and runbook-link formats. This skill inherits all of them. Prior-period comparison compares PASS/FAIL/WARN counts vs the last `reports/snapshots/obs_audit_<app>_*.json` snapshot.

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_apm_applications_rest`, `search_entities` (APPLICATION) | — (fire in one message) |
| **B2** | `get_entity_details`, `list_application_hosts`, `list_deployments_rest`, `list_open_incidents`, `list_alert_policies`, `analyze_golden_metrics` (24h), `analyze_transactions` (24h), `analyze_entity_logs` (24h), `list_entity_error_groups` (24h), `list_change_events` (history_period_hours: 720), `search_incident` (30d), all Phase 2c NRQL fallbacks (with `COMPARE WITH 1 day ago`), `list_dashboards` | B1 (needs entity_guid + application_id) |
| **B3** | Per matching dashboard GUID: `get_dashboard` in parallel | B2 (needs dashboard GUIDs) |
| **B4** | Read prior snapshot `reports/snapshots/obs_audit_<app>_*.json` (latest for THIS app) — compare PASS/FAIL/WARN counts per check vs prior run | — (local file read, parallel with B3) |

---

## Phase 1 — Identify the Application (parallel)

Run both in parallel:

1. `mcp__newrelic__list_apm_applications_rest` — find the app, get `application_id`, `language`, `health_status`, `reporting`
2. `mcp__newrelic__search_entities` — query: "<APP_NAME>", entity_types: ["APPLICATION"] — get `entity_guid`

If the app is NOT found → **FAIL immediately**. Report that no APM agent is detected and provide full instrumentation guidance (see Remediation: APM Not Found).

Extract: `application_id`, `entity_guid`, `language`, `health_status`, `reporting`, `app_server_host_count`

---

## Phase 2 — Parallel Audit Checks (run ALL at once)

### 2a. Entity Details + Hosts + Deployments + Incidents + Alert Policies (parallel REST calls)

1. `mcp__newrelic__get_entity_details` with entity_guid
2. `mcp__newrelic__list_application_hosts` with application_id
3. `mcp__newrelic__list_deployments_rest` with application_id
4. `mcp__newrelic__list_open_incidents`
5. `mcp__newrelic__list_alert_policies`

### 2b. Purpose-Built Tool Calls (parallel)

Fire all of these in a single message alongside the Phase 2a REST calls:

1. `mcp__newrelic__analyze_golden_metrics` — entity_guid, 24h window (for the APM health check)
2. `mcp__newrelic__analyze_transactions` — entity_guid, 24h window (for error-rate + apdex + percentiles)
3. `mcp__newrelic__analyze_entity_logs` — entity_guid, 24h window (for the logs-forwarding check)
4. `mcp__newrelic__list_entity_error_groups` — entity_guid, 24h window
5. `mcp__newrelic__list_change_events` — entity_guid, `history_period_hours: 720` (replaces `ChangeTrackingEvent` NRQL for the deployment-markers check)
6. `mcp__newrelic__search_incident` — entity_guid, last 30 days (for the alert-policy check)

### 2c. NRQL Fallbacks for Audit Coverage

Call `mcp__newrelic__execute_nrql_query` in parallel for the remaining checks that don't map to a single tool:

```sql
-- Logs volume (cross-referencing service_name / entity.name)
SELECT count(*) AS 'logCount' FROM Log
WHERE service_name LIKE '%<APP>%' OR entity.name LIKE '%<APP>%'
SINCE 1 day ago

-- Distributed tracing coverage
SELECT count(*) AS 'spanCount', uniqueCount(trace.id) AS 'traceCount'
FROM Span WHERE service.name LIKE '%<APP>%' SINCE 1 day ago

-- Synthetics monitors by name match
SELECT count(*) AS 'checkCount',
       percentage(count(*), WHERE result = 'SUCCESS') AS 'successRate'
FROM SyntheticCheck WHERE monitorName LIKE '%<APP>%'
SINCE 1 day ago FACET monitorName LIMIT 10

-- SLO snapshot
SELECT latest(sliCompliance) AS 'compliance', latest(sloTarget) AS 'target'
FROM ServiceLevelSnapshot WHERE entity.name LIKE '%<APP>%'
SINCE 1 day ago FACET entity.name LIMIT 10

-- Browser coverage
SELECT count(*) AS 'pageViews', average(largestContentfulPaint) AS 'lcpMs'
FROM PageViewTiming WHERE appName LIKE '%<APP>%' SINCE 1 day ago

-- Infra for app hosts
SELECT average(cpuPercent) AS 'cpu', average(memoryUsedPercent) AS 'mem'
FROM SystemSample
WHERE hostname IN (SELECT uniques(host) FROM Transaction WHERE appName = '<APP>' SINCE 1 day ago)
SINCE 1 day ago FACET hostname LIMIT 10

-- Custom instrumentation
SELECT keyset() FROM Transaction WHERE appName = '<APP>' SINCE 1 day ago
SELECT count(*) AS 'eventCount' FROM NrCustomEvent
WHERE appName LIKE '%<APP>%' OR service LIKE '%<APP>%' SINCE 1 day ago
SELECT keyset() FROM Log WHERE service_name LIKE '%<APP>%' SINCE 1 day ago
```

### 2d. Dashboard Search

Use the dedicated dashboard tools (parallel):

1. `mcp__newrelic__list_dashboards` — returns every dashboard for the account (filter by name client-side for `%<APP>%`)
2. For each matching dashboard GUID, call `mcp__newrelic__get_dashboard` in parallel to fetch pages + widgets + reporting state

Alternatively, `mcp__newrelic__get_entity` with `name_pattern: "<APP>"`, `domains: ["VIZ"]`, `types: ["DASHBOARD"]` returns matching dashboard entities directly.

---

## Phase 3 — Evaluate & Compile Checklist

### Check Evaluation Rules

| # | Check | Pass | Warn | Fail |
|---|-------|------|------|------|
| 1 | **APM Instrumented** | App found, reporting=true, health=green | reporting=true, health=orange | App not found or not reporting |
| 2 | **Error Rate Healthy** | < 1% | 1–5% | > 5% |
| 3 | **Logs Forwarding** | logCount > 0 | — | logCount = 0 |
| 4 | **Distributed Tracing** | spanCount > 0 AND traceCount > 0 | spanCount > 0 but traceCount = 0 | spanCount = 0 |
| 5 | **Synthetics Monitor** | ≥ 1 monitor with successRate > 95% | ≥ 1 monitor with successRate ≤ 95% | No monitors |
| 6 | **Alert Policy** | ≥ 1 alert condition covering app | Conditions exist but none with CRITICAL priority | No conditions |
| 7 | **SLO Defined** | ≥ 1 SLO with compliance data | SLO exists but compliance < target | No SLOs |
| 8 | **Browser Monitoring** | pageViews > 0 (web-facing apps) | — | pageViews = 0 for web-facing app; N/A for non-web |
| 9 | **Deployment Markers** | ≥ 1 deployment in last 30 days (ChangeTracking OR REST deployments) | Deployments exist but > 30 days old | No deployment records at all |
| 10 | **Infrastructure Agent** | ≥ 1 host reporting SystemSample | Hosts report but CPU > 90% or Mem > 95% | No infra data for app hosts |
| 11 | **Custom Instrumentation** | Custom attributes beyond defaults present (e.g., userId, environment, region, requestId) AND/OR custom events exist | Some custom labels (e.g., `tags.team`) but no business attributes | Only default agent-collected attributes, 0 custom events |
| 12 | **Dashboard** | ≥ 1 dashboard with app name, actively reporting | Dashboards exist but stale (not reporting) | No dashboards found for this app |

### Custom Instrumentation Evaluation
Default agent attributes (do NOT count as custom): `appName`, `host`, `duration`, `error`, `httpResponseCode`, `request.uri`, `request.method`, `response.status`, `transactionType`, `name`, `guid`, `traceId`, `parentId`, `parentSpanId`, `entityGuid`, `entity.guid`, `realAgentId`, `appId`, `port`, `priority`, `sampled`, `timestamp`, `totalTime`, `apdexPerfZone`, `transactionSubType`, `databaseCallCount`, `databaseDuration`, `http.statusCode`, `http.statusText`, `response.statusMessage`, `request.headers.userAgent`, `parent.*`, `tags.account`, `tags.accountId`, `tags.trustedAccountId`

Custom attributes to look for: `userId`, `tenantId`, `environment`, `version`, `region`, `requestId`, `team`, `service_tier`, any business-specific attributes (e.g., `orderId`, `campaignId`, `customerId`)

**Mandatory Custom Attributes** — suggest these if missing:

| # | Attribute | Type | Purpose | Priority |
|---|-----------|------|---------|----------|
| 1 | `environment` | Label/Env Var | Filter prod vs staging | **Required** |
| 2 | `version` | Custom API | Deployment correlation | **Required** |
| 3 | `region` | Custom API | Geo-based analysis | **Required** |
| 4 | `userId` / `tenantId` | Custom API | User impact analysis | **Required** |
| 5 | `requestId` | Custom API | Cross-service correlation | **Required** |
| 6 | `team` | Label | Ownership attribution | **Required** |
| 7 | `service_tier` | Label | Priority classification | **Required** |
| 8 | Business-specific attrs | Custom API | Domain context (e.g., orderId, campaignId) | **Recommended** |
| 9 | `featureFlag.*` | Custom API | Release correlation (Harness FF) | **Recommended** |
| 10 | Custom Events | Insights API | Business KPIs not derivable from Transaction | **Recommended** |

Provide language-specific code examples for adding custom attributes (Java `NewRelic.addCustomParameter()`, Node.js `newrelic.addCustomAttributes()`, Python `newrelic.agent.add_custom_parameter()`, etc.) and `newrelic.yml` / environment variable alternatives.

### Dashboard Evaluation
Search for dashboards matching the app name. Report:
- Dashboard name, page count, account, creator
- Whether it's actively reporting
- Recommend additional dashboard pages if custom instrumentation is added (Business KPIs, Customer Impact, Deployment Tracking, Feature Flag Impact)

### Web-Facing Detection
Consider an app web-facing if:
- Language is Node.js, Ruby, Python, PHP, Go, .NET with "frontend", "web", "ui", "portal", "gateway", "api" in the name
- OR it has Browser PageView data
- Background workers, queue consumers, and gRPC-only services are NOT web-facing

---

## Phase 4 — Generate Report

Save to `reports/obs_audit_<app_name_snake_case>_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/obs_audit_<app_name_snake_case>_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Structure

```markdown
<div align="center">

# Observability Audit: <App Name>
**Generated:** <timestamp> | **Account:** <account_name> (<account_id>)

</div>

---

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Value</th></tr>
<tr><td>Overall Status</td><td><b>{🔴/🟠/🟢} CRITICAL / DEGRADED / HEALTHY</b></td></tr>
<tr><td>Composite Score</td><td><b>{pass_count × 100 / total_checks}% / 100</b> {⬆️/⬇️/➡️} vs prior audit</td></tr>
<tr><td>Top Risk</td><td>{worst FAIL finding — e.g. "No SLO defined — production service without error-budget tracking"}</td></tr>
<tr><td>Biggest Regression vs Prior</td><td>{check that flipped PASS → FAIL / WARN vs prior snapshot, or "first run"}</td></tr>
<tr><td>Most Urgent Action</td><td>{one line} → Next: <code>@observability-agent gap analysis</code> or a per-check remediation command</td></tr>
</table>

### 5-Bullet Summary
- {# PASS / # WARN / # FAIL across 12 checks}
- {language + agent version — flag if stale}
- {deployment tracking status}
- {alert + SLO coverage state}
- {dashboard + custom-instrumentation state}

---

## Application Info

| Property | Value |
|----------|-------|
| Name | <app_name> |
| Language | <language> |
| Health Status | <health_status> |
| Reporting | <yes/no> |
| Hosts | <count> |
| Entity GUID | <guid> |

---

## Audit Checklist

<table>
<tr><th>#</th><th>Check</th><th>Status</th><th>Prior Status</th><th>Trend</th><th>Details</th><th>Next</th></tr>
<tr><td>1</td><td>APM Instrumented</td><td>🟢 PASS / 🔴 FAIL / 🟠 WARN</td><td>(from prior snapshot)</td><td>⬆️/⬇️/➡️/❓</td><td>...</td><td><code>→ Next: ...</code></td></tr>
<tr><td>2</td><td>Error Rate Healthy</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>3</td><td>Logs Forwarding</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>4</td><td>Distributed Tracing</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>5</td><td>Synthetics Monitor</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>6</td><td>Alert Policy</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>7</td><td>SLO Defined</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>8</td><td>Browser Monitoring</td><td>🟢/🟠/🔴/⚪</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>9</td><td>Deployment Markers</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>10</td><td>Infrastructure Agent</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>11</td><td>Custom Instrumentation</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
<tr><td>12</td><td>Dashboard</td><td>🟢/🟠/🔴</td><td>...</td><td>...</td><td>...</td><td>...</td></tr>
</table>

**Overall: X/12 🟢 PASS | Y 🔴 FAIL | Z 🟠 WARN**

**Readiness Score: XX%** (vs prior audit: ⬆️/⬇️/➡️ ±N pp)

Readiness = (PASS count / applicable checks) * 100
- ≥ 90% = 🟢 PRODUCTION READY
- 70–89% = 🟠 NEEDS ATTENTION
- < 70% = 🔴 NOT READY

---

## Open Incidents
(list any open incidents for this app, or "None")

---

## Remediation Steps
(one section per FAIL / WARN, ordered by severity)
```

### Remediation Templates

For each failing check, include the following detailed remediation:

---

#### FAIL: APM Not Found
**What's missing:** No APM agent detected for this application.
**How to fix:**
1. Install the New Relic APM agent for your language:
   - **Java:** Add `newrelic-agent.jar` as a `-javaagent` JVM flag. Download from https://download.newrelic.com/newrelic/java-agent/newrelic-agent/current/
   - **Node.js:** `npm install newrelic` and add `require('newrelic')` as the first line of your app entry point
   - **Python:** `pip install newrelic` and run with `newrelic-admin run-program`
   - **.NET:** Install the NuGet package `NewRelic.Agent` or MSI installer
   - **Go:** Import `github.com/newrelic/go-agent/v3/newrelic` and initialize in main()
   - **Ruby:** Add `gem 'newrelic_rpm'` to Gemfile
   - **PHP:** Install the `newrelic-php5` package
2. Set environment variables:
   ```
   NEW_RELIC_LICENSE_KEY=<your_license_key>
   NEW_RELIC_APP_NAME=<your_app_name>
   ```
3. For **Kubernetes/Harness deployments**, add these as environment variables in your Harness Service manifest or values.yaml
4. Restart the application and verify data appears in New Relic APM within 5 minutes

---

#### FAIL: Logs Forwarding
**What's missing:** No logs found with service attribution for this application.
**How to fix:**
1. **APM Log Forwarding (recommended):** Enable automatic log forwarding in the APM agent config:
   - Java: `newrelic.yml` → `application_logging.forwarding.enabled: true`
   - Node.js: `newrelic.js` → `application_logging: { forwarding: { enabled: true } }`
   - Python: `newrelic.ini` → `application_logging.forwarding.enabled = true`
2. **Infrastructure Agent:** If using the infra agent, configure log forwarding in `/etc/newrelic-infra/logging.d/`
3. **Fluent Bit / Fluentd:** Forward logs to New Relic Log API endpoint with `service_name` attribute
4. Ensure logs include `service_name` attribute matching your APM app name for correlation

---

#### FAIL: Distributed Tracing
**What's missing:** No span data found for this application.
**How to fix:**
1. Enable distributed tracing in the APM agent config:
   - Java: `newrelic.yml` → `distributed_tracing.enabled: true`
   - Node.js: `newrelic.js` → `distributed_tracing: { enabled: true }`
   - Python: `newrelic.ini` → `distributed_tracing.enabled = true`
2. For cross-service tracing, ensure **all** services in the call chain have distributed tracing enabled
3. For services behind a proxy/gateway, ensure trace context headers (`traceparent`, `tracestate`, `newrelic`) are propagated

---

#### FAIL: Synthetics Monitor
**What's missing:** No Synthetic monitors found targeting this application.
**How to fix:**
1. Create a **Simple Browser Monitor** in New Relic Synthetics:
   - Navigate to Synthetics → Create Monitor → Simple Browser
   - URL: Your application's health check or home page endpoint
   - Frequency: **5 minutes** (recommended for production)
   - Locations: At least 2 regions (e.g., `US_EAST_1`, `EU_WEST_1`)
2. Create a **Scripted API Monitor** for critical API endpoints:
   - Test authentication flows, key transactions, or API health endpoints
3. Set up **alert conditions** on monitor failures (see Alert Policy section)
4. **Naming convention:** Include the app name in the monitor name for easy correlation (e.g., "Frontend - Health Check")

---

#### FAIL: Alert Policy
**What's missing:** No alert conditions covering this application.
**How to fix:**
1. Create an **Alert Policy** in New Relic:
   - Navigate to Alerts → Alert Policies → New Alert Policy
   - Name: `<App Name> - Production Alerts`
2. Add **recommended alert conditions**:
   - **Error Rate:** `SELECT percentage(count(*), WHERE error IS true) FROM Transaction WHERE appName = '<APP>' > 5%` for at least 5 minutes
   - **Response Time:** `SELECT average(duration) FROM Transaction WHERE appName = '<APP>' > 2` seconds for at least 5 minutes
   - **Throughput Drop:** `SELECT rate(count(*), 1 minute) FROM Transaction WHERE appName = '<APP>' < <baseline_rpm * 0.5>` for at least 10 minutes
   - **Apdex:** `SELECT apdex(duration, t: 0.5) FROM Transaction WHERE appName = '<APP>' < 0.7` for at least 5 minutes
3. Configure **notification channels** (email, Slack, PagerDuty, or Harness webhook)
4. In **Harness**, configure a New Relic verification step in your deployment pipeline to automatically validate post-deployment health

---

#### FAIL: SLO Defined
**What's missing:** No Service Level Objectives configured for this application.
**How to fix:**
1. Navigate to **Service Levels** in New Relic → Create SLI/SLO
2. **Recommended SLOs:**
   - **Availability SLO:** `SELECT percentage(count(*), WHERE error IS false) FROM Transaction WHERE appName = '<APP>'` — Target: **99.9%** (7 day rolling)
   - **Latency SLO:** `SELECT percentage(count(*), WHERE duration < 1.0) FROM Transaction WHERE appName = '<APP>'` — Target: **95%** (7 day rolling)
3. Set compliance periods (7-day or 28-day rolling windows)
4. Create alert conditions on **error budget burn rate** to get notified before SLO breach

---

#### FAIL: Browser Monitoring (web-facing apps only)
**What's missing:** No browser/RUM data found for this web-facing application.
**How to fix:**
1. **Auto-injection (recommended):** Enable browser auto-injection in your APM agent:
   - Java: `newrelic.yml` → `browser_monitoring.auto_instrument: true`
   - Node.js: Use `newrelic.getBrowserTimingHeader()` in your HTML template
   - Ruby/Python/.NET: Auto-injection is typically enabled by default
2. **Manual injection:** Copy the Browser JavaScript snippet from New Relic → Browser → Add app → Copy/Paste method, and insert it into your HTML `<head>` tag
3. This enables Core Web Vitals tracking (LCP, FID, CLS, INP), JavaScript error collection, and Session Replay

---

#### FAIL: Deployment Markers (Harness CI/CD Integration)
**What's missing:** No deployment events recorded in the last 30 days.
**How to fix (Harness Pipeline):**

**Option 1 — Harness Shell Script Step (Change Tracking API):**
Add a **Shell Script** step in your Harness **Deploy** stage, after deployment. Use the official Change Tracking REST endpoint (no NerdGraph query authoring required):

```bash
#!/bin/bash
curl -s -X POST "https://api.newrelic.com/v1/entity/<ENTITY_GUID>/change-tracking/deployment" \
  -H "Content-Type: application/json" \
  -H "API-Key: <+secrets.getValue('newrelic_api_key')>" \
  -d '{
    "version": "<+artifact.tag>",
    "description": "Deployed via Harness pipeline: <+pipeline.name>",
    "user": "<+pipeline.triggeredBy.email>",
    "commit": "<+codebase.commitSha>",
    "changelog": "Pipeline: <+pipeline.name>, Stage: <+stage.name>"
  }'
```

After deployment, the agent verifies the marker via `mcp__newrelic__list_change_events` (entity_guid, `history_period_hours: 24`).

**Option 2 — REST API v2 Deployment Marker:**
```bash
curl -X POST "https://api.newrelic.com/v2/applications/<APPLICATION_ID>/deployments.json" \
  -H "Api-Key: <+secrets.getValue('newrelic_api_key')>" \
  -H "Content-Type: application/json" \
  -d '{
    "deployment": {
      "revision": "<+artifact.tag>",
      "description": "Harness deployment: <+pipeline.name>",
      "user": "<+pipeline.triggeredBy.email>",
      "changelog": "Build: <+pipeline.sequenceId>"
    }
  }'
```

**Option 3 — Harness Continuous Verification:**
1. Add a **Verify** step in your Harness Deploy stage
2. Select **New Relic** as the health source
3. Configure application name and metrics to monitor
4. Set verification type to **Rolling** or **Canary**
5. This gives automated rollback on deployment regression

---

#### FAIL: Infrastructure Agent
**What's missing:** No infrastructure metrics found for hosts running this application.
**How to fix:**
1. Install the **New Relic Infrastructure agent** on each host:
   - Linux: `curl -Ls https://download.newrelic.com/install/newrelic-cli/scripts/install.sh | bash && sudo NEW_RELIC_API_KEY=<key> NEW_RELIC_ACCOUNT_ID=<id> /usr/local/bin/newrelic install`
   - Docker: Add `newrelic/infrastructure:latest` as a sidecar container
   - Kubernetes: Deploy via Helm chart `nri-bundle`
2. For **Harness K8s deployments**, include the NR infrastructure agent in your Helm values or Kustomize overlays
3. Verify hosts appear in New Relic Infrastructure within 5 minutes

---

#### FAIL: Custom Instrumentation
**What's missing:** No custom attributes or custom events found — only default agent-collected fields.
**Why this matters:** Cannot filter/facet by business dimensions, track business KPIs, or perform meaningful root cause analysis.
**How to fix:**
1. Add mandatory custom attributes via the New Relic API:
   - **Java:** `NewRelic.addCustomParameter("attr", value)`
   - **Node.js:** `newrelic.addCustomAttributes({ attr: value })`
   - **Python:** `newrelic.agent.add_custom_parameter("attr", value)`
   - **.NET:** `NewRelic.Api.Agent.NewRelic.AddCustomParameter("attr", value)`
   - **Go:** `txn.AddAttribute("attr", value)`
   - **Ruby:** `NewRelic::Agent.add_custom_attributes(attr: value)`
2. **Required attributes:** `environment`, `version`, `region`, `userId`/`tenantId`, `requestId`, `team`, `service_tier`
3. **Recommended:** Domain-specific IDs (orderId, campaignId), feature flag states
4. **Via env vars (K8s/Harness):** `NEW_RELIC_LABELS="environment:production;team:<name>;service_tier:critical"`
5. **Custom Events** for business metrics: Java `NewRelic.getAgent().getInsights().recordCustomEvent(...)`, Node.js `newrelic.recordCustomEvent(...)`

---

#### FAIL: Dashboard
**What's missing:** No dashboards found for this application.
**How to fix:**
1. Create a dashboard: New Relic → Dashboards → Create
2. **Recommended pages:** Golden Signals Overview, Errors & Logs, Infrastructure, Business KPIs, Deployment Tracking
3. **Naming convention:** Include app name (e.g., "`<App Name>` - Operations Dashboard")
4. Set permissions to **PUBLIC_READ_WRITE** for team visibility

---

## Report Formatting Rules

- Use HTML `<table>` with `align="center"` for status columns
- Status indicators use severity emoji: 🟢 PASS / 🔴 FAIL / 🟠 WARN / ⚪ N/A (agent §2)
- Trend column shows ⬆️ improving / ⬇️ regressing / ➡️ unchanged / ❓ first run vs prior audit snapshot
- Use `<details><summary>` for collapsible remediation sections
- Bold **FAIL** items in the checklist
- Include readiness score percentage as a prominent header
- Group remediation by severity: Critical (APM, Alerts) → High (Logs, Tracing, Synthetics, Custom Instrumentation) → Medium (SLOs, Browser, Deployments, Dashboards)
- Use `<br>` for spacing between sections

## Recommendations

Every failed/warned check MUST produce a recommendation line ending with `→ Next:`. Suggested runbook routing:
- `🔴 APM Instrumented = FAIL` → `→ Next: @observability-agent gap analysis`
- `🔴 Alert Policy = FAIL` / `🔴 SLO Defined = FAIL` → `→ Next: @observability-agent obs audit <app>` after remediation to re-verify
- `🔴 Distributed Tracing = FAIL` → `→ Next: @observability-agent app report <app>` to confirm tracing after fix
- `🔴 Deployment Markers = FAIL` → `→ Next: @observability-agent deployment analysis for <app>` to validate markers
- Track audit drift → `→ Next: @observability-agent diff obs_audit_<app>`

## Snapshot Sidecar — required contents

Write `reports/snapshots/obs_audit_<app>_<stem>.json` with:
- `report_type: "audit"`, `generated_at`, `account`, `entity: { name, guid, language }`
- `summary.status`, `summary.score` (readiness %), `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]` (checks that flipped status since last audit)
- `sections[]` — one per check (APM, Error Rate, Logs, Tracing, Synthetics, Alerts, SLOs, Browser, Deployments, Infra, Custom Instrumentation, Dashboard). Each section carries `{ check, status, prior_status, trend, details, next_command }`.
- `recommendations[]` — `{ priority, text, next_command }`, one per FAIL/WARN.
