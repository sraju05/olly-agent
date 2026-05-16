# Diff Report — Compare Two Snapshots

Compare two snapshot JSONs produced by any of the observability-agent skills and render a markdown report of ONLY what changed. No MCP calls — pure local file read + comparison.

## Trigger
When the user says "diff report", "diff <report-type>", "compare runs", "what changed", "diff account health" / "diff app report <name>" / "diff deployment_analysis" / "diff gap_analysis" / "diff golden_signals" / "diff obs_audit <app>", or runs `/diff <report-type>`.

## Inputs

- **report_type** (required, one of): `account_health`, `app_report`, `deployment_analysis`, `gap_analysis`, `golden_signals`, `obs_audit`
- **application_name** (required for `app_report` / `obs_audit`, optional otherwise): filters snapshots by app
- **path_a / path_b** (optional): explicit snapshot JSON paths; if provided, override the auto-pick of latest-two

## Auto-Execution Directive
**IMMEDIATELY execute the steps below. Do NOT describe — run them.**

## Phase 1 — Locate Snapshots

If `path_a` and `path_b` are provided, use them. Otherwise:
1. List `reports/snapshots/` and select all JSON files matching the stem for the requested report type:
   - `reports/snapshots/account_health_*.json`
   - `reports/snapshots/app_<app>_*.json` (needs `application_name`)
   - `reports/snapshots/deployment_analysis_*.json`
   - `reports/snapshots/gap_analysis_*.json`
   - `reports/snapshots/golden_signals_*.json`
   - `reports/snapshots/obs_audit_<app>_*.json` (needs `application_name`)
2. Sort by filename (timestamp is in the stem). Pick the **two most recent**.
3. If fewer than two exist, stop and tell the user: "Need at least two `<report_type>` runs to diff — only found {count}. Run `@observability-agent {report_type}` again in a few minutes."

## Phase 2 — Parse + Diff

Parse both JSONs against the schema defined in `observability-agent.md` §4. Compute:

### Summary-level diff
- `status` change: e.g. `🟢 HEALTHY → 🟠 DEGRADED`
- `score` delta: `{prior_score} → {current_score}` with `⬆️/⬇️/➡️`
- `top_risks[]` added vs removed vs unchanged (set diff)
- `most_urgent_action` change

### Section-level diff (per `sections[]` entry)
For each metric present in BOTH sides, compute `delta = current.value − prior.value`:
- Flag a **regression** if:
  - `status` worsened: healthy → degraded, healthy → critical, degraded → critical
  - OR absolute change > **5%** for continuous metrics (error_rate, latency, cpu, mem, coverage %)
  - OR pass→fail flip for audit checks
- Flag an **improvement** if:
  - `status` improved in the opposite direction
  - OR absolute change > 5% in the favorable direction
- Flag **stable** otherwise — do NOT render stable rows (diff mode shows only changes)

For metrics in one snapshot but not the other: flag as **added** or **removed**.

### Recommendation diff
Compare `recommendations[]` by `text` (case-insensitive trim). Mark each as **new**, **resolved** (was in prior, gone now), or **persistent**.

## Phase 3 — Compile Report

Save to `reports/diff_<report_type>_<YYYY-MM-DD_HH-MM>.md` (NO JSON sidecar — diffs aren't re-diffed).

### Report Structure

```markdown
<div align="center">

# Diff: {report_type} — {app if applicable}
**Prior run:** {prior.generated_at}
**Current run:** {current.generated_at}
**Time elapsed:** {human-readable}

</div>

---

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Change</th></tr>
<tr><td>Overall Status</td><td>{prior.status} → <b>{current.status}</b> {trend emoji}</td></tr>
<tr><td>Composite Score</td><td>{prior.score} → <b>{current.score}</b> ({Δ with sign}) {⬆️/⬇️/➡️}</td></tr>
<tr><td>Regressions</td><td>{count of worsened metrics / checks}</td></tr>
<tr><td>Improvements</td><td>{count of improved metrics / checks}</td></tr>
<tr><td>New Recommendations</td><td>{count}</td></tr>
<tr><td>Resolved Recommendations</td><td>{count}</td></tr>
</table>

### Headline
{One sentence — the most important change. E.g. "Error rate on Ad Service jumped from 19% to 24% (🔴 CRITICAL → 🔴 CRITICAL, ⬆️ +5pp) — Apdex also dropped 0.12. Likely tied to the 14:22 deploy."}

---

## Regressions ({count})

<table>
<tr><th align="left">Section</th><th align="left">Entity / Check</th><th align="left">Metric</th><th align="right">Prior</th><th align="right">Current</th><th align="right">Δ</th><th align="center">Status</th><th align="left">Next</th></tr>
<!-- only rows whose status worsened or changed > 5% -->
</table>

## Improvements ({count})

<details><summary>Show improvements</summary>
<table>
<tr><th align="left">Section</th><th align="left">Entity / Check</th><th align="left">Metric</th><th align="right">Prior</th><th align="right">Current</th><th align="right">Δ</th><th align="center">Status</th></tr>
</table>
</details>

## Added Entities / Metrics

<!-- Metrics or entities present only in current -->

## Removed Entities / Metrics

<!-- Metrics or entities present only in prior -->

## Recommendation Diff

### 🆕 New Recommendations
- {text} → Next: `{next_command}`

### ✅ Resolved Recommendations
- {text} (was in prior run, no longer flagged)

### ⏳ Persistent Recommendations
- {text} → Next: `{next_command}`

---

## Verdict

{Short paragraph: "Getting worse" / "Getting better" / "Largely stable with some drift" — based on regression vs improvement count and overall status transition.}

### Next Steps
- {top recommendation from `summary.most_urgent_action`} → Next: `{command}`
- To run again: `→ Next: @observability-agent diff {report_type}` after the next run
```

## Diff Thresholds

| Metric class | Change threshold |
|--------------|------------------|
| Error rate | > 1pp absolute |
| Latency (avg/P50/P95/P99) | > 10% relative |
| Apdex | > 0.05 absolute |
| CPU / Memory % | > 5pp absolute |
| Coverage % (gap analysis) | > 2pp absolute |
| Readiness % (audit) | any PASS↔WARN↔FAIL flip |
| Counts (alerts, incidents, deploys) | > 10% relative OR ≥ 2 absolute |

Anything below threshold is considered **stable** and suppressed.

## Rules

1. **No MCP tool calls** — this skill is pure local file comparison.
2. **Never fabricate values** — if a metric is missing from one snapshot, mark it as added/removed rather than inferring.
3. **Show Regressions table first**, then Improvements (collapsible), then recommendation diff.
4. **Severity emoji** (🔴 🟠 🟢 ⚪) per `observability-agent.md` §2 must appear in every Status cell.
5. **Every regression row ends with a `→ Next:` command** carried forward from the current snapshot's `next_command` for that metric (or a sensible default per report type).
6. **If the current snapshot's status = 🔴 CRITICAL and prior was 🟢 HEALTHY**, lead the report with a strong warning at the top of the TL;DR.
7. **Brief summary to user** — after saving, surface: status transition, score delta, regression count, top 3 regressions with `→ Next:`.
