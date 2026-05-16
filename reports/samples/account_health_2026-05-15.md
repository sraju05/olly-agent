# Account Health Report — ExampleCorp Production

**Account:** ExampleCorp Prod (1000001) · **Generated:** 2026-05-15 09:30 local · **Window:** last 30m vs prior 30m

> Sanitized sample — see [README](README.md). All identifiers are fictional.

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Value</th></tr>
<tr><td>Overall Status</td><td><b>🟠 DEGRADED</b></td></tr>
<tr><td>Composite Score</td><td><b>72 / 100</b> ⬇️ −8 vs prior run</td></tr>
<tr><td>Top Risk</td><td>checkout-service error rate <b>6.4%</b> (threshold 5%) — newly introduced after v1.18.2 deploy 22m ago</td></tr>
<tr><td>Biggest Regression vs Prior</td><td>checkout-service P99 <b>820ms → 1,640ms</b> (+100%) ⬆️</td></tr>
<tr><td>Most Urgent Action</td><td>Roll back v1.18.2 on checkout-service or investigate the new SQL pattern → Next: <code>@observability-agent deployment analysis for checkout-service</code></td></tr>
</table>

### 5-Bullet Summary
- 14 APM apps reporting; 1 critical (cart-service stale data > 5m), 2 degraded (checkout-service, recommendation-service), 11 healthy.
- Checkout deploy `v1.18.2` 22m ago coincides with P99 doubling and a new error class `OptimisticLockException`.
- Browser app `web-frontend` LCP regressed 2.1s → 3.4s (degraded threshold) on the same deploy.
- 4 of 12 K8s deployments below desired pod count; biggest gap on `recommendation-service` (3/5).
- 41% of services have no SLO defined; 28% missing alert policies → coverage debt.

<br>

## 1. Account Overview

<table>
<tr><th align="left">Field</th><th align="left">Value</th></tr>
<tr><td>Account name</td><td>ExampleCorp Prod</td></tr>
<tr><td>Account ID</td><td>1000001</td></tr>
<tr><td>Linked sub-accounts</td><td>ExampleCorp Staging (1000002), ExampleCorp Sales (1000003)</td></tr>
<tr><td>Region</td><td>us-east-1 (data-center: New Relic US datacenter)</td></tr>
<tr><td>Primary owner</td><td>Acme Platform Team</td></tr>
</table>

## 2. Entity Inventory

<table>
<tr><th align="left">Domain</th><th align="right">Reporting</th><th align="right">Critical</th><th align="right">Degraded</th><th align="right">Healthy</th><th align="right">No data</th></tr>
<tr><td>APM (APPLICATION)</td><td align="right">14</td><td align="right">1</td><td align="right">2</td><td align="right">11</td><td align="right">0</td></tr>
<tr><td>Browser (BROWSER)</td><td align="right">3</td><td align="right">0</td><td align="right">1</td><td align="right">2</td><td align="right">0</td></tr>
<tr><td>Synthetics (SYNTHETIC)</td><td align="right">7</td><td align="right">0</td><td align="right">0</td><td align="right">7</td><td align="right">0</td></tr>
<tr><td>Infrastructure (HOST)</td><td align="right">42</td><td align="right">0</td><td align="right">3</td><td align="right">39</td><td align="right">0</td></tr>
<tr><td>Kubernetes (K8S_*)</td><td align="right">12 deployments / 38 pods</td><td align="right">0</td><td align="right">2</td><td align="right">10</td><td align="right">0</td></tr>
<tr><td>Mobile (MOBILE)</td><td align="right">2</td><td align="right">0</td><td align="right">0</td><td align="right">2</td><td align="right">0</td></tr>
</table>

## 3. APM Golden Signals — Critical & Degraded

<table>
<tr><th align="left">App</th><th align="right">Error Rate</th><th align="right">Avg Resp</th><th align="right">P99</th><th align="right">Apdex</th><th align="right">Δ Error vs Prior</th><th align="center">Status</th></tr>
<tr><td>checkout-service</td><td align="right"><b>6.4%</b></td><td align="right">512 ms</td><td align="right">1,640 ms</td><td align="right">0.78</td><td align="right">+5.1 pp ⬆️</td><td align="center">🟠 DEGRADED</td></tr>
<tr><td>recommendation-service</td><td align="right">2.1%</td><td align="right">740 ms</td><td align="right">2,100 ms</td><td align="right">0.81</td><td align="right">+0.6 pp ➡️</td><td align="center">🟠 DEGRADED</td></tr>
<tr><td>cart-service</td><td align="right">— (no data &gt; 5m)</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="center">🔴 CRITICAL (stale)</td></tr>
</table>

<details>
<summary>11 healthy APM apps (collapsed)</summary>

product-catalog · payment-service · email-service · shipping-service · auth-service · search-service · ad-service · inventory-service · loyalty-service · notification-service · pricing-service
</details>

## 4. Browser Golden Signals (Core Web Vitals)

<table>
<tr><th align="left">App</th><th align="right">LCP</th><th align="right">FID</th><th align="right">CLS</th><th align="right">INP</th><th align="right">JS Errors / 30m</th><th align="center">Status</th></tr>
<tr><td>web-frontend</td><td align="right"><b>3,420 ms</b></td><td align="right">85 ms</td><td align="right">0.08</td><td align="right">240 ms</td><td align="right">147</td><td align="center">🟠 DEGRADED (LCP, INP)</td></tr>
<tr><td>admin-portal</td><td align="right">1,920 ms</td><td align="right">42 ms</td><td align="right">0.04</td><td align="right">110 ms</td><td align="right">3</td><td align="center">🟢 HEALTHY</td></tr>
<tr><td>customer-portal</td><td align="right">2,180 ms</td><td align="right">68 ms</td><td align="right">0.09</td><td align="right">170 ms</td><td align="right">12</td><td align="center">🟢 HEALTHY</td></tr>
</table>

## 5. Synthetics

7 monitors, 100% success rate over the last 30m (avg duration 1.8s). No failing locations. ✅

## 6. Infrastructure (top 5 hosts by CPU)

<table>
<tr><th align="left">Host</th><th align="right">CPU</th><th align="right">Memory</th><th align="right">Disk</th><th align="center">Status</th></tr>
<tr><td>host-prod-04.example.local</td><td align="right">88%</td><td align="right">76%</td><td align="right">62%</td><td align="center">🟠 DEGRADED (CPU)</td></tr>
<tr><td>host-prod-11.example.local</td><td align="right">81%</td><td align="right">71%</td><td align="right">58%</td><td align="center">🟠 DEGRADED (CPU)</td></tr>
<tr><td>host-prod-09.example.local</td><td align="right">74%</td><td align="right">65%</td><td align="right">81%</td><td align="center">🟠 DEGRADED (Disk)</td></tr>
<tr><td>host-prod-02.example.local</td><td align="right">62%</td><td align="right">58%</td><td align="right">44%</td><td align="center">🟢 HEALTHY</td></tr>
<tr><td>host-prod-07.example.local</td><td align="right">59%</td><td align="right">68%</td><td align="right">52%</td><td align="center">🟢 HEALTHY</td></tr>
</table>

## 7. Kubernetes

<table>
<tr><th align="left">Deployment</th><th align="right">Available / Desired</th><th align="right">Pod Restarts (30m)</th><th align="center">Status</th></tr>
<tr><td>recommendation-service</td><td align="right">3 / 5</td><td align="right">2</td><td align="center">🟠 DEGRADED</td></tr>
<tr><td>checkout-service</td><td align="right">4 / 4</td><td align="right">3</td><td align="center">🟠 DEGRADED (restarts)</td></tr>
<tr><td>web-frontend</td><td align="right">8 / 8</td><td align="right">0</td><td align="center">🟢 HEALTHY</td></tr>
<tr><td>… 9 more</td><td align="right">at desired</td><td align="right">0</td><td align="center">🟢 HEALTHY</td></tr>
</table>

## 8. Recent Deployments (Change Tracking)

<table>
<tr><th align="left">Service</th><th align="left">Version</th><th align="left">Time</th><th align="left">Source</th><th align="left">Description</th></tr>
<tr><td>checkout-service</td><td>v1.18.2</td><td>09:08</td><td>Harness</td><td>Switch order-locking strategy to optimistic concurrency</td></tr>
<tr><td>web-frontend</td><td>v3.4.1</td><td>09:08</td><td>Harness</td><td>Bundle update — adds new checkout summary widget</td></tr>
<tr><td>auth-service</td><td>v2.7.0</td><td>07:45</td><td>Harness</td><td>JWT key rotation</td></tr>
</table>

## 9. Audit Events (last 24h)

<table>
<tr><th align="left">Action</th><th align="right">Count</th><th align="left">Top Actor</th></tr>
<tr><td>apm_deployments.create</td><td align="right">11</td><td>harness-ci-bot@example.com</td></tr>
<tr><td>dashboard.create</td><td align="right">3</td><td>jdoe@example.com</td></tr>
<tr><td>workload.update</td><td align="right">2</td><td>kfoster@example.com</td></tr>
<tr><td>user.update</td><td align="right">1</td><td>system</td></tr>
</table>

## 10. Agent Version Currency

<table>
<tr><th align="left">Language</th><th align="left">Versions in Use</th><th align="left">Recommended</th><th align="center">Status</th></tr>
<tr><td>Java</td><td>9.2.0 (4 apps), 8.16.0 (2 apps)</td><td>9.x</td><td align="center">🟠 8.16.0 needs upgrade</td></tr>
<tr><td>Node.js</td><td>11.18.0 (3 apps)</td><td>11.x</td><td align="center">🟢</td></tr>
<tr><td>Python</td><td>10.3.0 (2 apps)</td><td>10.x</td><td align="center">🟢</td></tr>
<tr><td>Go</td><td>3.30.0 (1 app)</td><td>3.x</td><td align="center">🟢</td></tr>
<tr><td>Browser</td><td>spa-1.260.x (3 apps)</td><td>1.260.x+</td><td align="center">🟢</td></tr>
</table>

## 11. Service Level Objectives

<table>
<tr><th align="left">SLI</th><th align="right">Compliance</th><th align="right">Error Budget Remaining</th><th align="center">Status</th></tr>
<tr><td>checkout-service — Success</td><td align="right">96.2%</td><td align="right">24%</td><td align="center">🟠 burning</td></tr>
<tr><td>checkout-service — Latency P95</td><td align="right">94.1%</td><td align="right">8%</td><td align="center">🔴 near breach</td></tr>
<tr><td>web-frontend — LCP</td><td align="right">88.7%</td><td align="right">0%</td><td align="center">🔴 BREACHED</td></tr>
<tr><td>auth-service — Success</td><td align="right">99.94%</td><td align="right">94%</td><td align="center">🟢</td></tr>
</table>

**Coverage gap:** 9 of 14 APM apps have NO SLOs configured (64%).

## 12. Alert Activity (7 days)

| Condition | Incidents | Priority |
|-----------|----------:|----------|
| checkout-service - High Error Rate | 12 | critical |
| recommendation-service - Slow Response | 7 | warning |
| web-frontend - LCP Regression | 5 | critical |
| host-prod-04 - CPU Saturation | 4 | warning |

## 13. Security & Vulnerabilities

<table>
<tr><th align="left">Severity</th><th align="right">Count</th><th align="left">Notable</th></tr>
<tr><td>CRITICAL</td><td align="right">2</td><td>log4j-core 2.14 in 1 app (auth-service); jackson-databind 2.13 in 1 app</td></tr>
<tr><td>HIGH</td><td align="right">7</td><td>5 apps affected</td></tr>
<tr><td>MEDIUM</td><td align="right">14</td><td>—</td></tr>
</table>

## 14. NR Feature Adoption

| Feature | Adopted? |
|---------|----------|
| APM | ✅ 14 apps |
| Logs in Context | ✅ 12 / 14 apps |
| Distributed Tracing | ✅ standard (12 apps) |
| Browser | ✅ 3 apps |
| Synthetics | ✅ 7 monitors |
| Infrastructure | ✅ 42 hosts |
| Kubernetes | ✅ via NR Pixie |
| SLM (SLOs) | ⚠️ 5 / 14 apps (36%) |
| Errors Inbox | ✅ in use |
| Change Tracking | ⚠️ wired for 8 / 14 apps |
| Database Monitoring | ❌ MySQL OHI missing |
| AI Monitoring | — N/A |

## 15. Best Practices

- ✅ Distributed tracing breadth is good (~85% APM coverage)
- ⚠️ Change tracking missing on ~40% of services
- ⚠️ SLO coverage 36% — well below the recommended ≥80%
- 🔴 2 critical CVEs unpatched in production agents
- 🔴 LCP SLO on web-frontend has burned its error budget

## 16. Recommendations

| # | Priority | Action | Next |
|---|----------|--------|------|
| 1 | 🔴 Critical | Investigate / roll back checkout-service v1.18.2 — error rate +5.1pp, P99 doubled | → Next: `@observability-agent deployment analysis for checkout-service` |
| 2 | 🔴 Critical | Restore web-frontend LCP SLO compliance (currently 88.7%, budget exhausted) | → Next: `@observability-agent app report web-frontend` |
| 3 | 🔴 Critical | Patch log4j-core 2.14 (auth-service) and jackson-databind 2.13 | → Next: review Vulnerability events |
| 4 | 🟠 High | Resolve cart-service no-data — likely pod CrashLoopBackOff or APM agent disabled | → Next: `@observability-agent app report cart-service` |
| 5 | 🟠 High | Add SLOs to the 9 APM apps that don't have any | → Next: `@observability-agent obs audit <app>` per service |
| 6 | 🟠 High | Upgrade 2 Java apps from agent 8.16.0 → 9.x | → Next: rolling deploy via Harness |
| 7 | 🟡 Medium | Add MySQL OHI / Database Monitoring | → Next: `@observability-agent gap analysis` |
| 8 | 🟡 Medium | Wire change tracking to remaining 6 services | → Next: configure deploy markers in Harness |

---

**Snapshot sidecar:** [`snapshots/account_health_2026-05-15.json`](snapshots/account_health_2026-05-15.json)
