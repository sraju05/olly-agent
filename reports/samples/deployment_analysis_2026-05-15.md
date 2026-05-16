# Deployment Analysis — checkout-service v1.18.2

**Account:** ExampleCorp Prod (1000001) · **Generated:** 2026-05-15 09:35 local
**Subject deploy:** `checkout-service` v1.18.2 (Harness, commit `3a9f1d2`) at 09:08 — **22 minutes before this report**
**Compare windows:** Pre = 30m before deploy (08:38 → 09:08) · Post = 22m since deploy (09:08 → 09:30)

> Sanitized sample — see [README](README.md). All identifiers are fictional.

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Value</th></tr>
<tr><td>Verdict</td><td><b>🔴 ROLL BACK RECOMMENDED</b></td></tr>
<tr><td>Composite Score</td><td><b>32 / 100</b> (rollback-recommended threshold &lt; 60)</td></tr>
<tr><td>Top Regression</td><td>Error rate <b>1.31% → 6.42%</b> (+5.1 pp), driven entirely by a new <code>OptimisticLockException</code> error class</td></tr>
<tr><td>Worst-affected SLO</td><td>checkout-service — Latency P95 burning at <b>~7%/hour</b>; budget exhausts in &lt;14h</td></tr>
<tr><td>Most Urgent Action</td><td>Roll back via Harness pipeline <code>checkout-service-prod</code> → Next: <code>@observability-agent app report checkout-service</code> 30m after rollback to confirm</td></tr>
</table>

### 5-Bullet Summary
- Single deploy in window: checkout-service v1.18.2 at 09:08. Diff is 17 lines — switches Order entity locking from `PESSIMISTIC_WRITE` to `@Version`.
- Pre-deploy 30m: 1.31% errors / P99 820ms / Apdex 0.92. Post-deploy 22m: 6.42% errors / P99 1,640ms / Apdex 0.78.
- New error group `org.hibernate.OptimisticLockException` — **0 events pre, 812 events post**. No retry logic on the new path.
- Two downstream SLOs are burning (Success: budget 24%; Latency: budget 8%, near breach).
- No other simultaneous deploys; no infra change events; cross-service blast radius limited to web-frontend (LCP regression downstream).

<br>

## 1. Deployment Catalog (last 24h)

<table>
<tr><th align="left">Service</th><th align="left">Version</th><th align="left">Time</th><th align="left">Source</th><th align="left">Description</th><th align="left">Commit</th></tr>
<tr><td><b>checkout-service</b></td><td>v1.18.2</td><td>09:08</td><td>Harness</td><td>Switch order-locking strategy to optimistic concurrency</td><td><code>3a9f1d2</code></td></tr>
<tr><td>web-frontend</td><td>v3.4.1</td><td>09:08</td><td>Harness</td><td>Bundle update — adds new checkout summary widget</td><td><code>aa10b32</code></td></tr>
<tr><td>auth-service</td><td>v2.7.0</td><td>07:45</td><td>Harness</td><td>JWT key rotation</td><td><code>71e2f04</code></td></tr>
<tr><td>recommendation-service</td><td>v0.9.4</td><td>2026-05-14 22:11</td><td>Harness</td><td>Add embedding cache</td><td><code>5b9d44a</code></td></tr>
</table>

> The web-frontend deploy went out at the **same minute** as checkout. We treat checkout as the primary suspect because the new error class is server-side; the LCP regression on web-frontend is most likely a downstream symptom (slower checkout API → slower checkout summary widget render).

## 2. Pre/Post Comparison — checkout-service

<table>
<tr><th align="left">Metric</th><th align="right">Pre (08:38–09:08)</th><th align="right">Post (09:08–09:30)</th><th align="right">Δ</th><th align="center">Status</th><th align="center">Trend</th></tr>
<tr><td>Error Rate</td><td align="right">1.31%</td><td align="right"><b>6.42%</b></td><td align="right">+5.11 pp</td><td align="center">🔴 CRITICAL</td><td align="center">⬆️</td></tr>
<tr><td>Avg Response</td><td align="right">340 ms</td><td align="right">512 ms</td><td align="right">+172 ms</td><td align="center">🟠 DEGRADED</td><td align="center">⬆️</td></tr>
<tr><td>P50</td><td align="right">195 ms</td><td align="right">205 ms</td><td align="right">+10 ms</td><td align="center">🟢</td><td align="center">➡️</td></tr>
<tr><td>P95</td><td align="right">680 ms</td><td align="right">1,020 ms</td><td align="right">+340 ms</td><td align="center">🔴</td><td align="center">⬆️</td></tr>
<tr><td>P99</td><td align="right">820 ms</td><td align="right">1,640 ms</td><td align="right">+820 ms</td><td align="center">🔴</td><td align="center">⬆️</td></tr>
<tr><td>Throughput</td><td align="right">1,395 rpm</td><td align="right">1,420 rpm</td><td align="right">+25 rpm</td><td align="center">🟢</td><td align="center">➡️</td></tr>
<tr><td>Apdex</td><td align="right">0.92</td><td align="right">0.78</td><td align="right">−0.14</td><td align="center">🟠</td><td align="center">⬇️</td></tr>
<tr><td>K8s pod restarts</td><td align="right">0</td><td align="right">3</td><td align="right">+3</td><td align="center">🟠</td><td align="center">⬆️</td></tr>
<tr><td>Heap usage</td><td align="right">62%</td><td align="right">68%</td><td align="right">+6 pp</td><td align="center">🟢</td><td align="center">➡️</td></tr>
</table>

## 3. Error Class Diff

<table>
<tr><th align="left">Error</th><th align="right">Pre Count</th><th align="right">Post Count</th><th align="left">Status</th></tr>
<tr><td><code>org.hibernate.OptimisticLockException</code></td><td align="right">0</td><td align="right"><b>812</b></td><td>🔴 NEW (introduced by deploy)</td></tr>
<tr><td><code>java.net.SocketTimeoutException</code> (payment-service)</td><td align="right">52</td><td align="right">76</td><td>🟠 elevated (likely downstream pressure)</td></tr>
<tr><td><code>com.example.checkout.PriceMismatchException</code></td><td align="right">28</td><td align="right">32</td><td>🟢 baseline</td></tr>
</table>

The OptimisticLockException is **directly attributable** to the deploy: zero events in the prior week, exactly aligned with the 09:08 cutover.

## 4. Cross-Service Blast Radius

<table>
<tr><th align="left">Entity</th><th align="left">Domain</th><th align="left">Pre State</th><th align="left">Post State</th><th align="left">Likely Cause</th></tr>
<tr><td>web-frontend</td><td>BROWSER</td><td>LCP 2,100 ms</td><td>LCP 3,420 ms</td><td>Slower checkout API in summary widget; possibly bundle-update side-effect — investigate after rollback</td></tr>
<tr><td>customer-portal</td><td>BROWSER</td><td>LCP 2,180 ms</td><td>LCP 2,210 ms</td><td>No meaningful regression</td></tr>
<tr><td>payment-service</td><td>APM</td><td>P99 220 ms</td><td>P99 240 ms</td><td>Slight elevation from retry pressure; not critical</td></tr>
<tr><td>example-mysql</td><td>DB</td><td>Lock waits 240/min</td><td>Lock waits 48/min</td><td>The locking change DID achieve its DB goal — issue is the missing client retry, not the DB</td></tr>
</table>

## 5. Root Cause

The Hibernate `@Version` mechanism throws `OptimisticLockException` whenever a row's version column changed between read and write. The pre-deploy code held a row-level pessimistic lock; the post-deploy code reads optimistically and **expects callers to retry on conflict**. The PR did not add any retry handler — `OrderService.submit()` lets the exception propagate to gRPC, which surfaces it as a 500.

Confirmation:
1. MySQL lock-wait counter dropped 80% (240/min → 48/min) — the locking change took effect.
2. Throughput unchanged at 1,420 rpm — failures are returning quickly, not stalling.
3. P99 doubled because clients retry whole transactions (not just the optimistic write).

## 6. SLO Impact

<table>
<tr><th align="left">SLO</th><th align="right">Pre Compliance</th><th align="right">Post Compliance</th><th align="right">Δ</th><th align="right">Budget Burn (last 22m)</th></tr>
<tr><td>checkout-service — Success</td><td align="right">99.6%</td><td align="right">96.2%</td><td align="right">−3.4 pp</td><td align="right">76% of monthly budget consumed</td></tr>
<tr><td>checkout-service — Latency P95 &lt; 750ms</td><td align="right">98.2%</td><td align="right">94.1%</td><td align="right">−4.1 pp</td><td align="right">92% of monthly budget consumed</td></tr>
</table>

Latency budget is 8% remaining. **At current burn rate, breach in <14 hours.**

## 7. Agent / Library Version Context

<table>
<tr><th align="left">Component</th><th align="left">Pre</th><th align="left">Post</th><th align="left">Note</th></tr>
<tr><td>newrelic-java-agent</td><td>9.2.0</td><td>9.2.0</td><td>No change</td></tr>
<tr><td>Spring Boot</td><td>3.2.4</td><td>3.2.4</td><td>No change</td></tr>
<tr><td>Hibernate ORM</td><td>6.4.1</td><td>6.4.1</td><td>No change — only annotation change in app code</td></tr>
</table>

No library upgrades — defect is in application code only.

## 8. Open Incidents Triggered Since Deploy

| Time | Condition | Priority | Status |
|------|-----------|----------|--------|
| 09:11 | checkout-service - High Error Rate | critical | open |
| 09:14 | checkout-service - P95 Latency | warning | open |
| 09:18 | web-frontend - LCP Regression | critical | open |
| 09:22 | checkout-service - Pod Restart Storm | warning | open |

## 9. Rollback Assessment

<table>
<tr><th align="left">Criterion</th><th align="left">Verdict</th></tr>
<tr><td>Defect contained to one service?</td><td>Yes — checkout-service (web-frontend regression is downstream)</td></tr>
<tr><td>Rollback artifact available?</td><td>Yes — v1.18.1 image still in registry, last deployed 2026-05-13</td></tr>
<tr><td>Database migrations to undo?</td><td>None — v1.18.2 added no schema changes</td></tr>
<tr><td>Feature flags?</td><td>No flag wraps the locking change — it's a code-level switch</td></tr>
<tr><td>Time since deploy</td><td>22m — well under typical "no-rollback" threshold</td></tr>
<tr><td>Risk of rollback</td><td>Low — restores known-good state; only loses lock-wait improvement (240/min lock waits, but no user-facing impact pre-deploy)</td></tr>
</table>

✅ **Rollback is safe and recommended.**

## 10. Recommendations

| # | Priority | Action | Next |
|---|----------|--------|------|
| 1 | 🔴 Critical | Roll back checkout-service to v1.18.1 immediately via Harness `checkout-service-prod` pipeline | → Next: confirm with `@observability-agent app report checkout-service` 30m post-rollback |
| 2 | 🔴 Critical | Pause the deploy pipeline for checkout-service until v1.18.3 (with retry logic) is built and tested | → Next: open hotfix branch from `main` |
| 3 | 🟠 High | Add `@Retryable(value=OptimisticLockException.class, maxAttempts=3, backoff=@Backoff(delay=50, multiplier=2))` to `OrderService.submit` and `OrderService.finalize` | → Next: code change in `checkout-service/order-service` module |
| 4 | 🟠 High | Add concurrent-update integration test (two threads update same Order) | → Next: add to `OrderServiceConcurrencyTest` |
| 5 | 🟡 Medium | Investigate web-frontend LCP regression independently after rollback | → Next: `@observability-agent app report web-frontend` |
| 6 | 🟡 Medium | Add Database Monitoring on example-mysql to track lock-wait counts as a deploy gate going forward | → Next: install MySQL OHI |

## 11. Best Practices

- ✅ Change tracking wired to Harness — pinpointed the deploy in seconds
- ✅ Errors Inbox auto-categorized the new error class
- ✅ SLOs in place — gave us a concrete burn rate
- ⚠️ The PR adding optimistic locking should have included retry logic; recommend adding "concurrency-control changes require retry handler" to PR template
- ⚠️ Two services deploying at the same minute (checkout + web-frontend) made attribution slower; consider deploy windowing or canary

---

**Snapshot sidecar:** [`snapshots/deployment_analysis_2026-05-15.json`](snapshots/deployment_analysis_2026-05-15.json)
