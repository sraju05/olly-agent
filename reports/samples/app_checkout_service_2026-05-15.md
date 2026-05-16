# App Deep-Dive Report — Checkout Service

**Account:** ExampleCorp Prod (1000001) · **Generated:** 2026-05-15 09:32 local · **Window:** last 30m vs prior 30m
**Entity GUID:** `MTAwMDAwMXxBUE18QVBQTElDQVRJT058MTExMTExMTE` · **Language:** Java · **Agent:** 9.2.0 · **Runtime:** Kubernetes (`example-prod-cluster` / `webstore-prod` / `checkout-service-deploy`) · **Team:** Acme Platform Team

> Sanitized sample — see [README](README.md). All identifiers are fictional.

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Value</th></tr>
<tr><td>Overall Status</td><td><b>🟠 DEGRADED</b></td></tr>
<tr><td>Composite Score</td><td><b>68 / 100</b> ⬇️ −22 vs prior run</td></tr>
<tr><td>Top Risk</td><td>Error rate <b>6.4%</b> driven by <code>OptimisticLockException</code> — appeared 22m ago, exactly aligned with v1.18.2 deploy</td></tr>
<tr><td>Biggest Regression vs Prior</td><td>P99 <b>820ms → 1,640ms</b> (+100%) ⬆️</td></tr>
<tr><td>Most Urgent Action</td><td>Roll back v1.18.2 OR add retry-with-jitter on OptimisticLockException → Next: <code>@observability-agent deployment analysis for checkout-service</code></td></tr>
</table>

### 5-Bullet Summary
- New error class `OptimisticLockException` accounts for **812 / 920 errors** (88%) in the 30m window — none seen in the prior 30m.
- P99 latency doubled and the P99/P50 ratio jumped from 4× to 8× — clear bimodal distribution forming.
- Deploy `v1.18.2` from Harness landed at 09:08, switching order locking from pessimistic → optimistic concurrency.
- Success SLO compliance dropped from 99.6% → 96.2%; **76% of error budget consumed in 22 minutes**.
- K8s pods report 3 restarts in last 30m (was 0 prior); container CPU within limits — restarts are likely from readiness probe failures, not OOM.

<br>

## 1. Application Overview

<table>
<tr><th align="left">Field</th><th align="left">Value</th></tr>
<tr><td>Name</td><td>checkout-service</td></tr>
<tr><td>Language / Agent</td><td>Java · newrelic-java-agent <b>9.2.0</b></td></tr>
<tr><td>Runtime</td><td>Kubernetes — cluster <code>example-prod-cluster</code>, namespace <code>webstore-prod</code></td></tr>
<tr><td>Health (NR)</td><td>🟠 alert_severity = WARNING</td></tr>
<tr><td>Throughput</td><td>~1,420 rpm</td></tr>
<tr><td>Reporting hosts</td><td>4 pods: <code>checkout-service-deploy-7c4f8b-9hk2x</code>, <code>...-tkv6w</code>, <code>...-mp9rt</code>, <code>...-b8nfc</code></td></tr>
<tr><td>Inbound callers</td><td>web-frontend (APM), customer-portal (APM)</td></tr>
<tr><td>Outbound dependencies</td><td>payment-service, inventory-service, <code>example-mysql.svc.cluster.local</code></td></tr>
<tr><td>SLIs configured</td><td>Yes — Latency P95 + Success</td></tr>
</table>

## 2. APM Golden Signals

<table>
<tr><th align="left">Metric</th><th align="right">Current 30m</th><th align="right">Prior 30m</th><th align="right">Δ</th><th align="center">Status</th><th align="center">Trend</th></tr>
<tr><td>Error Rate</td><td align="right"><b>6.42%</b></td><td align="right">1.31%</td><td align="right">+5.11 pp</td><td align="center">🔴 CRITICAL</td><td align="center">⬆️ worsening</td></tr>
<tr><td>Avg Response</td><td align="right">512 ms</td><td align="right">340 ms</td><td align="right">+172 ms</td><td align="center">🟠 DEGRADED</td><td align="center">⬆️ worsening</td></tr>
<tr><td>Throughput</td><td align="right">1,420 rpm</td><td align="right">1,395 rpm</td><td align="right">+25 rpm</td><td align="center">🟢 HEALTHY</td><td align="center">➡️ stable</td></tr>
<tr><td>Apdex (T=0.5s)</td><td align="right">0.78</td><td align="right">0.92</td><td align="right">−0.14</td><td align="center">🟠 DEGRADED</td><td align="center">⬇️ worsening</td></tr>
<tr><td>CPU Utilization</td><td align="right">42%</td><td align="right">38%</td><td align="right">+4 pp</td><td align="center">🟢 HEALTHY</td><td align="center">➡️ stable</td></tr>
<tr><td>Heap Memory</td><td align="right">68%</td><td align="right">62%</td><td align="right">+6 pp</td><td align="center">🟢 HEALTHY</td><td align="center">⬆️ slight</td></tr>
</table>

## 3. Top Errors (Errors Inbox)

<table>
<tr><th align="left">Error Class</th><th align="left">Message</th><th align="right">Count (30m)</th><th align="right">Prior 30m</th><th align="left">First Seen</th><th align="left">State</th></tr>
<tr><td><code>org.hibernate.OptimisticLockException</code></td><td>Row was updated or deleted by another transaction</td><td align="right"><b>812</b></td><td align="right">0</td><td>2026-05-15 09:08 (NEW)</td><td>UNRESOLVED</td></tr>
<tr><td><code>java.net.SocketTimeoutException</code></td><td>Read timed out (payment-service)</td><td align="right">76</td><td align="right">52</td><td>2025-11-04</td><td>UNRESOLVED</td></tr>
<tr><td><code>com.example.checkout.PriceMismatchException</code></td><td>Cart total ≠ submitted total</td><td align="right">32</td><td align="right">28</td><td>2024-08-19</td><td>UNRESOLVED</td></tr>
</table>

The OptimisticLockException is **brand new**, started exactly at the v1.18.2 deploy time, and dominates the error volume.

## 4. Slowest Transactions

<table>
<tr><th align="left">Transaction</th><th align="right">Avg Duration</th><th align="right">Count</th><th align="right">Δ vs Prior</th></tr>
<tr><td>WebTransaction/POST /api/checkout/submit</td><td align="right">1,210 ms</td><td align="right">8,420</td><td align="right">+540 ms ⬆️</td></tr>
<tr><td>WebTransaction/POST /api/checkout/finalize</td><td align="right">820 ms</td><td align="right">8,180</td><td align="right">+310 ms ⬆️</td></tr>
<tr><td>WebTransaction/GET /api/checkout/summary</td><td align="right">110 ms</td><td align="right">14,200</td><td align="right">+8 ms ➡️</td></tr>
</table>

## 5. Root Cause Analysis

<table>
<tr><th align="left">Layer</th><th align="left">Evidence</th><th align="left">Verdict</th></tr>
<tr><td>App / JVM</td><td>CPU 42%, heap 68%, GC stable (G1 young pauses ≤30ms)</td><td>🟢 Not the bottleneck</td></tr>
<tr><td>K8s pod</td><td>4/4 ready but 3 restarts in 30m; readiness probe timeouts on /actuator/health</td><td>🟠 Symptom of upstream slowness, not cause</td></tr>
<tr><td>Application code</td><td>v1.18.2 switched <code>@Lock(LockModeType.PESSIMISTIC_WRITE)</code> → <code>@Version</code> optimistic locking on Order entity</td><td>🔴 <b>Root cause</b> — optimistic locking + concurrent cart updates without retry logic</td></tr>
<tr><td>Database</td><td>MySQL CPU 38%, no slow queries logged, connection pool 18/50</td><td>🟢 Not the bottleneck</td></tr>
<tr><td>Downstream</td><td>payment-service P99 stable (180ms); inventory-service stable</td><td>🟢 Not the bottleneck</td></tr>
<tr><td>Recent deploys</td><td>1 event 22m ago: v1.18.2 (Harness, commit <code>3a9f1d2</code>)</td><td>🔴 Tightly correlated</td></tr>
</table>

**Primary cause:** The v1.18.2 deploy replaced row-level pessimistic locks with `@Version` optimistic concurrency to reduce DB lock contention. But the new code path doesn't retry on conflict — every concurrent cart update on the same order throws OptimisticLockException directly back to the client.

**Specific fix actions:**
1. **Roll back v1.18.2** to v1.18.1 — fastest mitigation.
2. **Or hotfix v1.18.3:** wrap the optimistic-lock entry point in a Spring `@Retryable(value = OptimisticLockException.class, maxAttempts = 3, backoff = @Backoff(delay = 50, multiplier = 2))`.
3. Add a unit test that simulates two concurrent updates to the same Order to prevent this regression.

## 6. Response Time Percentiles

<table>
<tr><th align="left">Percentile</th><th align="right">Current 30m</th><th align="right">Prior 30m</th><th align="right">Δ</th><th align="center">Status</th></tr>
<tr><td>P50</td><td align="right">205 ms</td><td align="right">195 ms</td><td align="right">+10 ms</td><td align="center">🟢</td></tr>
<tr><td>P90</td><td align="right">680 ms</td><td align="right">540 ms</td><td align="right">+140 ms</td><td align="center">🟠</td></tr>
<tr><td>P95</td><td align="right">1,020 ms</td><td align="right">680 ms</td><td align="right">+340 ms</td><td align="center">🔴</td></tr>
<tr><td>P99</td><td align="right">1,640 ms</td><td align="right">820 ms</td><td align="right">+820 ms</td><td align="center">🔴</td></tr>
<tr><td>P99/P50 ratio</td><td align="right">8.0×</td><td align="right">4.2×</td><td align="right">+3.8×</td><td align="center">🟠 bimodal</td></tr>
</table>

The widening tail confirms a bimodal distribution — successful requests still finish quickly; failed-then-retried-by-clients add seconds to the tail.

## 7. Database & External Dependencies

<table>
<tr><th align="left">Dependency</th><th align="right">Avg Latency</th><th align="right">Calls</th><th align="left">Notes</th></tr>
<tr><td>example-mysql (orders table)</td><td align="right">42 ms</td><td align="right">22,140</td><td>Stable; lock waits dropped 80% (expected from optimistic locking change)</td></tr>
<tr><td>payment-service (HTTP)</td><td align="right">180 ms</td><td align="right">8,420</td><td>P99 220ms — healthy</td></tr>
<tr><td>inventory-service (HTTP)</td><td align="right">95 ms</td><td align="right">8,420</td><td>Healthy</td></tr>
</table>

## 8. Apdex Trend (Persistence)

| Window | Apdex | Note |
|--------|------:|------|
| Last 30m | 0.78 | Post-deploy degradation |
| Last 1h | 0.85 | Pre-deploy + post-deploy mix |
| Last 24h | 0.91 | Mostly pre-deploy |

Trend confirms: regression is recent, not chronic.

## 9. Service Level Objectives

<table>
<tr><th align="left">SLO</th><th align="right">Compliance</th><th align="right">Error Budget Remaining</th><th align="center">Status</th></tr>
<tr><td>checkout-service — Success</td><td align="right">96.2%</td><td align="right">24%</td><td align="center">🟠 burning fast</td></tr>
<tr><td>checkout-service — Latency P95 &lt; 750ms</td><td align="right">94.1%</td><td align="right">8%</td><td align="center">🔴 near breach</td></tr>
</table>

Burn rate at current pace: Success budget exhausts in **~14 hours** if not mitigated.

## 10. Alert History (last 7 days)

| Condition | Incidents | Priority |
|-----------|----------:|----------|
| checkout-service - High Error Rate | 12 | critical |
| checkout-service - P95 Latency | 3 | warning |

Most of the 12 critical incidents fired in the last 22 minutes — chronic baseline ~1/day, today's spike is the deploy.

## 11. Kubernetes Container Health

<table>
<tr><th align="left">Metric</th><th align="right">Value</th><th align="right">Limit</th><th align="right">Utilization</th><th align="center">Status</th></tr>
<tr><td>CPU</td><td align="right">0.42 cores</td><td align="right">1.0 cores</td><td align="right">42%</td><td align="center">🟢</td></tr>
<tr><td>Memory</td><td align="right">1,400 MB</td><td align="right">2,048 MB</td><td align="right">68%</td><td align="center">🟢</td></tr>
<tr><td>Restarts (30m)</td><td align="right">3</td><td align="right">—</td><td align="right">—</td><td align="center">🟠 readiness probe failures</td></tr>
</table>

## 12. Security Assessment

`Vulnerability` query returned 0 critical / 1 high (jackson-databind 2.13 flagged in dependency tree). No new CVEs introduced by v1.18.2.

## 13. Deployments / Change Events

<table>
<tr><th align="left">Time</th><th align="left">Version</th><th align="left">Source</th><th align="left">Description</th><th align="left">Commit</th></tr>
<tr><td>2026-05-15 09:08</td><td>v1.18.2</td><td>Harness</td><td>Switch order-locking strategy to optimistic concurrency</td><td><code>3a9f1d2</code></td></tr>
<tr><td>2026-05-13 14:22</td><td>v1.18.1</td><td>Harness</td><td>Bump payment-service client to 4.2.0</td><td><code>8b1c074</code></td></tr>
<tr><td>2026-05-10 11:00</td><td>v1.18.0</td><td>Harness</td><td>Add idempotency-key support</td><td><code>22e9a1f</code></td></tr>
</table>

## 14. Overall Verdict

🟠 **DEGRADED → trending CRITICAL** — A single deploy 22m ago is responsible for nearly every degradation in this report. App and infrastructure are otherwise healthy. **Highest-confidence call:** roll back v1.18.2; ship v1.18.3 with retry logic when ready.

## 15. Recommendations

| # | Priority | Action | Next |
|---|----------|--------|------|
| 1 | 🔴 Critical | Roll back checkout-service to v1.18.1 (Harness pipeline `checkout-service-prod`). | → Next: trigger Harness rollback |
| 2 | 🔴 Critical | Hotfix v1.18.3 — wrap optimistic-lock entry point in `@Retryable` with 3 attempts + 50ms exponential backoff. | → Next: review code in `OrderService.submit` |
| 3 | 🟠 High | Add a concurrent-update test case to the Order entity test suite. | → Next: add to CI |
| 4 | 🟠 High | Tune K8s readiness probe — current 5s timeout fails when downstream is slow; raise to 10s. | → Next: edit Helm chart |
| 5 | 🟡 Medium | Compare next run after rollback to confirm fix. | → Next: `@observability-agent diff app_report checkout-service` |

## 16. Best Practices

- ✅ Distributed tracing enabled (helped pinpoint that downstream services are not the cause)
- ✅ Logs in context — error stacks linked to `trace.id`
- ✅ SLOs defined for both success and latency
- ⚠️ No retry policy on optimistic locking — should be the default in any concurrency model
- ⚠️ Readiness probe timeout too aggressive

## 17. NR Feature Recommendations

| Feature | Status | Why |
|---------|--------|-----|
| Errors Inbox | ✅ In use | New error group already auto-categorized |
| Logs in Context | ✅ In use | — |
| SLM (SLOs) | ✅ Both Success + Latency | Working as designed |
| Distributed Tracing | ✅ Standard | — |
| Database Monitoring (DBM) | ⚠️ Partial | Slow query plan would have shown lock-wait drop and helped confirm the locking change worked at DB level |
| Change Tracking | ✅ Wired | Harness deploy events visible — kept this report short |

---

**Snapshot sidecar:** [`snapshots/app_checkout_service_2026-05-15.json`](snapshots/app_checkout_service_2026-05-15.json)
