# Sample Reports

These are **sanitized example outputs** demonstrating the four primary report types produced by the observability agent. All identifiers (account IDs, entity GUIDs, cluster / pod / host names, service names, team names) are fictional — they belong to a placeholder company called **"ExampleCorp"** running a synthetic e-commerce demo workload.

> ⚠️ Do **not** treat numbers in these reports as benchmarks. They are illustrative only.

| Sample | Report Type | What it Shows |
|--------|-------------|---------------|
| [`account_health_2026-05-15.md`](account_health_2026-05-15.md) | `account-health` | Account-wide overview across APM / Browser / Synthetics / Infra / K8s |
| [`app_checkout_service_2026-05-15.md`](app_checkout_service_2026-05-15.md) | `app-report` | Deep-dive on a single APM application |
| [`deployment_analysis_2026-05-15.md`](deployment_analysis_2026-05-15.md) | `deployment-analysis` | Pre/post deployment metric comparison + change tracking |
| [`golden_signals_2026-05-15.md`](golden_signals_2026-05-15.md) | `golden-signals` | Top-10 entities per domain with golden signals |

Each markdown report has a JSON snapshot sidecar in [`snapshots/`](snapshots/) — those feed the `diff` skill's run-over-run comparison.

## Sanitization Conventions

| Field | Real-world Source | Sample Value |
|-------|-------------------|--------------|
| Account IDs | New Relic account ID | `1000001`, `1000002`, `1000003` |
| Entity GUID prefix | First base64 segment | `MTAwMDAwMXw...` (decodes to `1000001\|...`) |
| Company / org | Internal org name | `ExampleCorp` / `Acme Platform Team` |
| Cluster | K8s cluster name | `example-prod-cluster` |
| Namespace | K8s namespace | `webstore-prod` |
| Hostnames | EC2/VM hostnames | `host-prod-01.example.local` |
| Pod names | K8s pod names | `<service>-deploy-abc123-xyz45` |
| Service names | APM app names | `checkout-service`, `cart-service`, etc. |
| Database | DB hostname | `example-mysql.svc.cluster.local` |

## Generating a Real Report

Replace any sample command in this folder with the real agent invocation:

```
@observability-agent account health
@observability-agent app report <your-service>
@observability-agent deployment analysis
@observability-agent golden signals
```

Real outputs land in `reports/` (one level up) with timestamped filenames.
