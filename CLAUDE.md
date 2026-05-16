# Observability Agent — Project Guide

## Overview
An **Observability Agent** for Claude Code that auto-executes New Relic queries via MCP and generates comprehensive reports covering **all entity types** with golden signals, root cause analysis, agent version tracking, SLO compliance, security assessment, and best practices.

## Agent
- **[observability-agent](.claude/agents/observability-agent.md)** — Auto-executes NR queries and generates reports. Covers APM, Browser, Synthetics, Infrastructure, Kubernetes, and Mobile.

## Quick Start

### Prerequisites
- Official New Relic MCP server configured with a valid user API key (`NEW_RELIC_API_KEY`)
- Key must be able to query NRDB, list entities, and read alerts / SLOs / change-tracking via the MCP tools at `docs.newrelic.com/docs/agentic-ai/mcp/tool-reference/`

### Commands

#### 1. Account Health Report
Full account overview — entity inventory, golden signals from all domains, audit events, agent versions, SLOs, security, best practices.
```
@observability-agent account health
```
Output: `reports/account_health_<date>.md`

#### 2. Deployment Analysis
Pre/post metric comparison, root cause analysis, percentile latencies, SLO impact, agent version context, rollback assessment.
```
@observability-agent deployment analysis
@observability-agent deployment analysis for Checkout Service
```
Output: `reports/deployment_analysis_<date>.md`

#### 3. App Deep-Dive Report
Single app with golden signals, root cause analysis, percentiles, SLOs, agent version, DB/external deps, K8s container health, best practices.
```
@observability-agent app report Frontend
@observability-agent app report Ad Service
```
Output: `reports/app_<name>_<date>.md`

#### 4. Golden Signals — All Entity Types
Top 10 entities per domain with enhanced analysis: agent versions, root cause, percentiles, SLOs, alert history, security, best practices.
```
@observability-agent golden signals
```
Output: `reports/golden_signals_<date>.md`

#### 5. Gap Analysis
Identify uninstrumented services, missing logs/tracing/browser/synthetics/alerts/SLOs, infrastructure hosts and K8s containers without APM, and observability coverage gaps.
```
@observability-agent gap analysis
```
Output: `reports/gap_analysis_<date>.md`

#### 6. Observability Audit (App Readiness Checklist)
Per-app readiness check: verifies APM, Logs, Tracing, Synthetics, Alerts, SLOs, Browser, Deployment Markers (Harness CI/CD), and Infrastructure are in place. Produces a PASS/FAIL/WARN checklist with specific remediation steps.
```
@observability-agent obs audit Frontend
@observability-agent obs audit Ad Service
```
Output: `reports/obs_audit_<app>_<date>.md`

#### 7. Entity Tags (List & Suggest Required Tags)
Lists every tag currently attached to an entity (any domain), classifies them into Required / Recommended / Domain-Specific / Custom / NR-managed, and produces a gap checklist with copy-pasteable remediation (agent labels, NerdGraph, Terraform, env vars). Detects placeholder values like `tbd` / `unknown`.
```
@observability-agent entity tags Frontend
@observability-agent entity tags Ad Service
@observability-agent list tags for Checkout Service
```
Output: `reports/entity_tags_<app>_<date>.md`

#### 8. Diff Mode (Run-over-Run Comparison)
Compares the two most recent snapshots of any report type and renders only the deltas. No MCP calls — pure local file comparison. Useful for tracking drift, validating remediations, and detecting regressions between runs.
```
@observability-agent diff account health
@observability-agent diff app report Ad Service
@observability-agent diff deployment analysis
@observability-agent diff gap analysis
@observability-agent diff golden signals
@observability-agent diff obs audit Frontend
@observability-agent diff entity tags Frontend
```
Output: `reports/diff_<report_type>_<date>.md`

## Skills

| Skill | File | Purpose |
|-------|------|---------|
| `account-health` | [.claude/skills/account-health.md](.claude/skills/account-health.md) | Account overview, entity inventory, golden signals, agent versions, SLOs, audit events, security, best practices |
| `deployment-analysis` | [.claude/skills/deployment-analysis.md](.claude/skills/deployment-analysis.md) | Pre/post comparison, root cause, percentiles, SLO impact, agent context, rollback assessment |
| `app-report` | [.claude/skills/app-report.md](.claude/skills/app-report.md) | Single app deep-dive: golden signals, root cause, percentiles, SLOs, DB/external deps, K8s, best practices |
| `golden-signals` | [.claude/skills/golden-signals.md](.claude/skills/golden-signals.md) | Top 10 per domain with agent versions, root cause, percentiles, SLOs, alert history, security |
| `gap-analysis` | [.claude/skills/gap-analysis.md](.claude/skills/gap-analysis.md) | Uninstrumented services, missing logs/tracing/browser/synthetics/alerts/SLOs, infra & K8s gaps, coverage score |
| `observability-audit` | [.claude/skills/observability-audit.md](.claude/skills/observability-audit.md) | Per-app readiness checklist: APM, Logs, Tracing, Synthetics, Alerts, SLOs, Browser, Deployment Markers (Harness), Infra |
| `entity-tags` | [.claude/skills/entity-tags.md](.claude/skills/entity-tags.md) | List tags on an entity; classify Required / Recommended / Domain-Specific / Custom / NR-managed; suggest missing tags with remediation |
| `diff-report` | [.claude/skills/diff-report.md](.claude/skills/diff-report.md) | Compare two snapshot JSONs of any report type; render only deltas with TL;DR, regressions, improvements, recommendation diff |

## Golden Signals Coverage

| Domain | Entity Type | Signals Tracked |
|--------|-------------|-----------------|
| **APM** | APPLICATION | Error rate, response time, throughput, apdex, DB time, external time |
| **Browser** | BROWSER | Page load, LCP, FID, CLS, FCP, INP, JS errors, Ajax response |
| **Synthetics** | SYNTHETIC | Success rate, duration, failing locations |
| **Infrastructure** | HOST | CPU %, memory %, disk %, disk I/O, network I/O |
| **Kubernetes** | K8S_* | Pod restarts, container CPU/mem, node utilization, deployment health |
| **Mobile** | MOBILE | HTTP response time, error rate, crashes, sessions |

## Thresholds (Defaults)

### APM
| Metric | Healthy | Degraded | Critical |
|--------|---------|----------|----------|
| Error Rate | < 1% | 1-5% | > 5% |
| Avg Response | < 500ms | 500ms-2s | > 2s |
| Apdex | > 0.85 | 0.7-0.85 | < 0.7 |

### Browser (Core Web Vitals)
| Metric | Healthy | Degraded | Critical |
|--------|---------|----------|----------|
| LCP | < 2.5s | 2.5-4s | > 4s |
| FID | < 100ms | 100-300ms | > 300ms |
| CLS | < 0.1 | 0.1-0.25 | > 0.25 |
| INP | < 200ms | 200-500ms | > 500ms |

### Infrastructure
| Metric | Healthy | Degraded | Critical |
|--------|---------|----------|----------|
| CPU | < 70% | 70-90% | > 90% |
| Memory | < 80% | 80-95% | > 95% |
| Disk | < 80% | 80-95% | > 95% |

### Synthetics
| Metric | Healthy | Degraded | Critical |
|--------|---------|----------|----------|
| Success Rate | > 99% | 95-99% | < 95% |

### Kubernetes
| Metric | Healthy | Degraded | Critical |
|--------|---------|----------|----------|
| Pod Restarts (30m) | 0 | 1-5 | > 5 |
| Pods Unavailable | 0 | 1-2 | > 2 |

### Mobile
| Metric | Healthy | Degraded | Critical |
|--------|---------|----------|----------|
| Error Rate | < 1% | 1-5% | > 5% |
| Crash Rate | < 0.5% | 0.5-2% | > 2% |

## Enhanced Sections (included in ALL report types)

Every report includes these sections beyond golden signals:

| Section | Data Source | What It Provides |
|---------|-----------|------------------|
| **Agent Version Analysis** | `AgentUpdate`, `CsecEntitySupport` | Current vs recommended versions, security update flags |
| **Root Cause Analysis** | `TransactionError`, `Log`, `Span` | Error messages, log correlation, DB/external root cause, fix actions |
| **Response Time Percentiles** | `percentile()` on `Transaction` | P50/P90/P95/P99, tail latency ratio, bimodal detection |
| **Service Level Objectives** | `ServiceLevelSnapshot` | SLO compliance %, error budget remaining, breach status |
| **Apdex Trend** | `apdex()` at 30m/1h/24h | Detect if issue is new regression or persistent |
| **Alert History (7 days)** | `NrAiIncident` | Recurring patterns, chronic conditions, incident counts |
| **Database & Slow Queries** | `Span` (category=datastore) | Query performance, connection pool assessment |
| **Security Assessment** | `Vulnerability` | Library vulnerabilities by severity |
| **NR Feature Adoption** | Account analysis | Active features vs recommended additions |
| **Best Practices** | Cross-domain analysis | What's done well, areas for improvement |

## Reports
Markdown reports are saved to `reports/` with timestamped filenames. Each markdown report is paired with a JSON **snapshot sidecar** at `reports/snapshots/` under the same stem — the sidecar feeds prior-period comparison on the next run and is the input to the `diff` skill.

```
reports/account_health_2026-04-09_20-57.md        reports/snapshots/account_health_2026-04-09_20-57.json
reports/deployment_analysis_2026-04-09_20-57.md   reports/snapshots/deployment_analysis_2026-04-09_20-57.json
reports/app_frontend_2026-04-09_20-57.md          reports/snapshots/app_frontend_2026-04-09_20-57.json
reports/golden_signals_2026-04-09_20-57.md        reports/snapshots/golden_signals_2026-04-09_20-57.json
reports/diff_account_health_2026-04-10_09-00.md   (diffs have no sidecar)
```

## Universal Report Enhancements

Every report type includes, by default:
- **TL;DR card** at the top — overall status, composite score (0–100), top risk, biggest regression vs prior, most urgent action with `→ Next:` command
- **Prior-period comparison** on every metric — `Current | Prior | Δ | Status | Trend` columns, using NRQL `COMPARE WITH` or shifted-window `analyze_*` calls
- **Severity emoji** in every table — 🔴 Critical · 🟠 Degraded · 🟢 Healthy · ⚪ No data; trend ⬆️/⬇️/➡️
- **Snapshot sidecar** (`.json`) in `reports/snapshots/` with the same stem as the `.md` — structured data consumed by `diff` mode and the next run
- **Parallelization Map** per skill — explicit batches of tool calls so the agent fires every independent call in a single message
- **Runbook links** on every recommendation — each ends with `→ Next:` and a concrete follow-up command (often another skill)

See [.claude/agents/observability-agent.md](.claude/agents/observability-agent.md) §1–6 for the exact conventions.
