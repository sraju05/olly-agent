# Golden Signals — All Entity Types

**Account:** ExampleCorp Prod (1000001) · **Generated:** 2026-05-15 09:38 local · **Window:** last 30m vs prior 30m

> Sanitized sample — see [README](README.md). All identifiers are fictional.

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Value</th></tr>
<tr><td>Overall Status</td><td><b>🟠 DEGRADED</b></td></tr>
<tr><td>Composite Score</td><td><b>74 / 100</b> ⬇️ −6 vs prior run</td></tr>
<tr><td>Top Risk</td><td>checkout-service — error rate <b>6.42%</b>, deploy-correlated</td></tr>
<tr><td>Biggest Regression vs Prior</td><td>web-frontend LCP <b>2,100 → 3,420ms</b> (+63%) ⬆️</td></tr>
<tr><td>Most Urgent Action</td><td>→ Next: <code>@observability-agent deployment analysis for checkout-service</code></td></tr>
</table>

### 5-Bullet Summary
- 1 critical APM (cart-service: stale data); 2 degraded (checkout-service, recommendation-service); 11 healthy.
- 1 degraded Browser app (web-frontend LCP / INP).
- All 7 synthetics passing; success rate 100%.
- 3 hosts above 80% CPU/Disk (host-prod-04, -09, -11).
- recommendation-service deployment is short 2 pods (3/5).

<br>

## 1. APM (top 10 by throughput)

<table>
<tr><th align="left">App</th><th align="right">Throughput</th><th align="right">Error Rate</th><th align="right">Avg Resp</th><th align="right">P99</th><th align="right">Apdex</th><th align="right">Δ Error vs Prior</th><th align="center">Status</th></tr>
<tr><td>web-api-gateway</td><td align="right">14,200 rpm</td><td align="right">0.18%</td><td align="right">85 ms</td><td align="right">240 ms</td><td align="right">0.99</td><td align="right">+0.02 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>product-catalog</td><td align="right">3,840 rpm</td><td align="right">0.42%</td><td align="right">110 ms</td><td align="right">320 ms</td><td align="right">0.97</td><td align="right">−0.10 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>search-service</td><td align="right">2,950 rpm</td><td align="right">0.35%</td><td align="right">140 ms</td><td align="right">410 ms</td><td align="right">0.95</td><td align="right">+0.04 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>auth-service</td><td align="right">2,180 rpm</td><td align="right">0.06%</td><td align="right">42 ms</td><td align="right">90 ms</td><td align="right">1.00</td><td align="right">−0.01 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>recommendation-service</td><td align="right">1,720 rpm</td><td align="right"><b>2.10%</b></td><td align="right">740 ms</td><td align="right">2,100 ms</td><td align="right">0.81</td><td align="right">+0.6 pp ➡️</td><td align="center">🟠 DEGRADED</td></tr>
<tr><td><b>checkout-service</b></td><td align="right">1,420 rpm</td><td align="right"><b>6.42%</b></td><td align="right">512 ms</td><td align="right">1,640 ms</td><td align="right">0.78</td><td align="right">+5.1 pp ⬆️</td><td align="center">🔴 CRITICAL</td></tr>
<tr><td>payment-service</td><td align="right">980 rpm</td><td align="right">0.62%</td><td align="right">180 ms</td><td align="right">450 ms</td><td align="right">0.94</td><td align="right">+0.05 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>inventory-service</td><td align="right">820 rpm</td><td align="right">0.04%</td><td align="right">95 ms</td><td align="right">220 ms</td><td align="right">0.98</td><td align="right">±0 ➡️</td><td align="center">🟢</td></tr>
<tr><td>shipping-service</td><td align="right">540 rpm</td><td align="right">0.32%</td><td align="right">160 ms</td><td align="right">380 ms</td><td align="right">0.96</td><td align="right">+0.02 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td><b>cart-service</b></td><td align="right">— (no data &gt; 5m)</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="right">—</td><td align="center">🔴 CRITICAL (stale)</td></tr>
</table>

## 2. Browser (Core Web Vitals)

<table>
<tr><th align="left">App</th><th align="right">LCP</th><th align="right">FID</th><th align="right">CLS</th><th align="right">INP</th><th align="right">JS Errors / 30m</th><th align="right">Δ LCP vs Prior</th><th align="center">Status</th></tr>
<tr><td>web-frontend</td><td align="right"><b>3,420 ms</b></td><td align="right">85 ms</td><td align="right">0.08</td><td align="right">240 ms</td><td align="right">147</td><td align="right">+1,320 ms ⬆️</td><td align="center">🟠 DEGRADED</td></tr>
<tr><td>customer-portal</td><td align="right">2,180 ms</td><td align="right">68 ms</td><td align="right">0.09</td><td align="right">170 ms</td><td align="right">12</td><td align="right">+30 ms ➡️</td><td align="center">🟢</td></tr>
<tr><td>admin-portal</td><td align="right">1,920 ms</td><td align="right">42 ms</td><td align="right">0.04</td><td align="right">110 ms</td><td align="right">3</td><td align="right">−40 ms ➡️</td><td align="center">🟢</td></tr>
</table>

## 3. Synthetics (top 10 monitors)

<table>
<tr><th align="left">Monitor</th><th align="right">Success Rate</th><th align="right">Avg Duration</th><th align="right">Total Checks</th><th align="left">Failing Locations</th><th align="center">Status</th></tr>
<tr><td>homepage-availability</td><td align="right">100%</td><td align="right">1.4 s</td><td align="right">60</td><td>—</td><td align="center">🟢</td></tr>
<tr><td>checkout-flow</td><td align="right">100%</td><td align="right">3.8 s</td><td align="right">30</td><td>—</td><td align="center">🟢 (note: synthetic doesn't hit the optimistic-lock path)</td></tr>
<tr><td>login-flow</td><td align="right">100%</td><td align="right">1.1 s</td><td align="right">60</td><td>—</td><td align="center">🟢</td></tr>
<tr><td>product-search</td><td align="right">100%</td><td align="right">1.6 s</td><td align="right">60</td><td>—</td><td align="center">🟢</td></tr>
<tr><td>product-detail</td><td align="right">100%</td><td align="right">1.2 s</td><td align="right">60</td><td>—</td><td align="center">🟢</td></tr>
<tr><td>add-to-cart</td><td align="right">100%</td><td align="right">2.1 s</td><td align="right">60</td><td>—</td><td align="center">🟢</td></tr>
<tr><td>account-settings</td><td align="right">100%</td><td align="right">1.7 s</td><td align="right">30</td><td>—</td><td align="center">🟢</td></tr>
</table>

> ⚠️ The checkout-flow synthetic still passes because it tests sequential single-cart submits, never two concurrent updates to the same Order. **Synthetic ≠ realistic load.**

## 4. Infrastructure (top 10 hosts by CPU)

<table>
<tr><th align="left">Host</th><th align="right">CPU</th><th align="right">Memory</th><th align="right">Disk</th><th align="right">Δ CPU vs Prior</th><th align="center">Status</th></tr>
<tr><td>host-prod-04.example.local</td><td align="right">88%</td><td align="right">76%</td><td align="right">62%</td><td align="right">+12 pp ⬆️</td><td align="center">🟠 DEGRADED (CPU)</td></tr>
<tr><td>host-prod-11.example.local</td><td align="right">81%</td><td align="right">71%</td><td align="right">58%</td><td align="right">+8 pp ⬆️</td><td align="center">🟠 DEGRADED (CPU)</td></tr>
<tr><td>host-prod-09.example.local</td><td align="right">74%</td><td align="right">65%</td><td align="right">81%</td><td align="right">+2 pp ➡️</td><td align="center">🟠 DEGRADED (Disk)</td></tr>
<tr><td>host-prod-02.example.local</td><td align="right">62%</td><td align="right">58%</td><td align="right">44%</td><td align="right">+1 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>host-prod-07.example.local</td><td align="right">59%</td><td align="right">68%</td><td align="right">52%</td><td align="right">+3 pp ➡️</td><td align="center">🟢</td></tr>
<tr><td>host-prod-01.example.local</td><td align="right">52%</td><td align="right">61%</td><td align="right">38%</td><td align="right">±0 ➡️</td><td align="center">🟢</td></tr>
<tr><td>host-prod-05.example.local</td><td align="right">48%</td><td align="right">55%</td><td align="right">42%</td><td align="right">−2 pp ➡️</td><td align="center">🟢</td></tr>
</table>

## 5. Kubernetes (top 10 deployments)

<table>
<tr><th align="left">Deployment</th><th align="right">Available / Desired</th><th align="right">Pod Restarts (30m)</th><th align="right">Container CPU (avg)</th><th align="right">Container Mem</th><th align="center">Status</th></tr>
<tr><td>recommendation-service</td><td align="right">3 / 5</td><td align="right">2</td><td align="right">62%</td><td align="right">71%</td><td align="center">🟠 DEGRADED (pod count)</td></tr>
<tr><td>checkout-service</td><td align="right">4 / 4</td><td align="right">3</td><td align="right">42%</td><td align="right">68%</td><td align="center">🟠 DEGRADED (restarts)</td></tr>
<tr><td>web-frontend</td><td align="right">8 / 8</td><td align="right">0</td><td align="right">38%</td><td align="right">54%</td><td align="center">🟢</td></tr>
<tr><td>product-catalog</td><td align="right">6 / 6</td><td align="right">0</td><td align="right">31%</td><td align="right">52%</td><td align="center">🟢</td></tr>
<tr><td>auth-service</td><td align="right">4 / 4</td><td align="right">0</td><td align="right">22%</td><td align="right">41%</td><td align="center">🟢</td></tr>
<tr><td>payment-service</td><td align="right">3 / 3</td><td align="right">0</td><td align="right">28%</td><td align="right">48%</td><td align="center">🟢</td></tr>
<tr><td>shipping-service</td><td align="right">2 / 2</td><td align="right">0</td><td align="right">19%</td><td align="right">36%</td><td align="center">🟢</td></tr>
<tr><td>inventory-service</td><td align="right">3 / 3</td><td align="right">0</td><td align="right">24%</td><td align="right">42%</td><td align="center">🟢</td></tr>
<tr><td>search-service</td><td align="right">4 / 4</td><td align="right">0</td><td align="right">35%</td><td align="right">58%</td><td align="center">🟢</td></tr>
<tr><td>email-service</td><td align="right">2 / 2</td><td align="right">0</td><td align="right">12%</td><td align="right">28%</td><td align="center">🟢</td></tr>
</table>

## 6. Mobile (top 10 apps)

<table>
<tr><th align="left">App</th><th align="right">Sessions</th><th align="right">HTTP Avg Resp</th><th align="right">HTTP Error Rate</th><th align="right">Crashes</th><th align="right">Crash Rate</th><th align="center">Status</th></tr>
<tr><td>ExampleCorp iOS</td><td align="right">11,420</td><td align="right">220 ms</td><td align="right">0.42%</td><td align="right">5</td><td align="right">0.04%</td><td align="center">🟢</td></tr>
<tr><td>ExampleCorp Android</td><td align="right">14,180</td><td align="right">280 ms</td><td align="right">0.61%</td><td align="right">8</td><td align="right">0.06%</td><td align="center">🟢</td></tr>
</table>

## 7. Agent Version Currency (across all APM apps)

<table>
<tr><th align="left">Language</th><th align="left">Versions in Use</th><th align="left">Recommended</th><th align="center">Status</th></tr>
<tr><td>Java</td><td>9.2.0 (4 apps), 8.16.0 (2 apps)</td><td>9.x</td><td align="center">🟠 8.16.0 needs upgrade</td></tr>
<tr><td>Node.js</td><td>11.18.0 (3 apps)</td><td>11.x</td><td align="center">🟢</td></tr>
<tr><td>Python</td><td>10.3.0 (2 apps)</td><td>10.x</td><td align="center">🟢</td></tr>
<tr><td>Go</td><td>3.30.0 (1 app)</td><td>3.x</td><td align="center">🟢</td></tr>
<tr><td>Browser SPA</td><td>1.260.x (3 apps)</td><td>1.260.x+</td><td align="center">🟢</td></tr>
</table>

## 8. SLO Compliance (across services)

<table>
<tr><th align="left">SLI</th><th align="right">Compliance</th><th align="right">Error Budget Remaining</th><th align="center">Status</th></tr>
<tr><td>checkout-service — Latency P95</td><td align="right">94.1%</td><td align="right">8%</td><td align="center">🔴 near breach</td></tr>
<tr><td>web-frontend — LCP</td><td align="right">88.7%</td><td align="right">0%</td><td align="center">🔴 BREACHED</td></tr>
<tr><td>checkout-service — Success</td><td align="right">96.2%</td><td align="right">24%</td><td align="center">🟠 burning</td></tr>
<tr><td>auth-service — Success</td><td align="right">99.94%</td><td align="right">94%</td><td align="center">🟢</td></tr>
<tr><td>web-api-gateway — Latency P99</td><td align="right">99.2%</td><td align="right">76%</td><td align="center">🟢</td></tr>
</table>

**Coverage gap:** 9 of 14 APM apps have NO SLO defined.

## 9. Alert History (7 days, top conditions)

| Condition | Incidents | Priority |
|-----------|----------:|----------|
| checkout-service - High Error Rate | 12 | critical |
| recommendation-service - Slow Response | 7 | warning |
| web-frontend - LCP Regression | 5 | critical |
| host-prod-04 - CPU Saturation | 4 | warning |
| auth-service - Failed Logins Spike | 2 | warning |

## 10. Security Vulnerabilities (account-wide)

| Severity | Count | Notable |
|----------|------:|---------|
| CRITICAL | 2 | log4j-core 2.14 (auth-service); jackson-databind 2.13 (search-service) |
| HIGH | 7 | spring-web 5.3.x in 3 apps |
| MEDIUM | 14 | — |

## 11. Recommendations

| # | Priority | Action | Next |
|---|----------|--------|------|
| 1 | 🔴 Critical | Investigate / roll back checkout-service v1.18.2 | → Next: `@observability-agent deployment analysis for checkout-service` |
| 2 | 🔴 Critical | Address web-frontend LCP regression (linked to same deploy) | → Next: `@observability-agent app report web-frontend` |
| 3 | 🔴 Critical | Restore cart-service reporting (no data > 5m) | → Next: `@observability-agent app report cart-service` |
| 4 | 🔴 Critical | Patch 2 critical CVEs (log4j-core, jackson-databind) | → Next: dependency upgrade PRs |
| 5 | 🟠 High | Investigate host-prod-04 CPU saturation (88%) | → Next: `@observability-agent app report` per app on that host |
| 6 | 🟠 High | Restore recommendation-service to 5/5 pods | → Next: check HPA / cluster-autoscaler |
| 7 | 🟠 High | Add SLOs to the 9 APM apps that don't have any | → Next: `@observability-agent obs audit <app>` |
| 8 | 🟡 Medium | Upgrade 2 Java apps from agent 8.16.0 → 9.x | → Next: rolling deploy via Harness |

---

**Snapshot sidecar:** [`snapshots/golden_signals_2026-05-15.json`](snapshots/golden_signals_2026-05-15.json)
