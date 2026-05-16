# Entity Tags — List & Suggest

List all tags currently attached to a New Relic entity (APM, Browser, Infra, K8s, Synthetic, Mobile, Dashboard, Workload) and produce a gap checklist of **required** and **recommended** tags that are missing, with the exact commands / UI paths to add them.

## Trigger
When the user says "entity tags", "list tags", "tags for <entity>", "what tags does <entity> have", "tag audit", "suggest tags", "missing tags", or runs `/entity-tags <name>`.

## Inputs
- **entity_name** or **entity_guid** (one required). If both are omitted, fall back to `mcp__newrelic__search_entities` and ask the user to disambiguate. If an `entity_guid` is supplied, skip name resolution.
- **entity_type** (optional) — `APPLICATION | HOST | BROWSER_APPLICATION | SYNTHETIC_MONITOR | MOBILE_APPLICATION | DASHBOARD | WORKLOAD | K8S_CLUSTER | …`. Narrows the search when a name collides across domains.

## Auto-Execution Directive
**IMMEDIATELY execute all MCP tool calls below. Do NOT describe steps — run them. Use parallel calls wherever possible. Do not ask the user to confirm before running queries.**

**Universal Report Enhancements apply** — see `observability-agent.md` §1–6 for the TL;DR card, severity emoji, snapshot sidecar, parallelization, and runbook-link formats. This skill inherits all of them. Prior-period comparison compares the present tag set vs the last `reports/snapshots/entity_tags_<entity>_*.json` snapshot (tags rarely churn within a 30-minute window, so NRQL `COMPARE WITH` is not used — snapshot-diffing is authoritative).

## Parallelization Map

| Batch | Tool calls | Depends on |
|-------|-----------|------------|
| **B1** | `list_available_new_relic_accounts`, `get_entity` (by `entity_guid` OR `name_pattern`), `search_entities` (fallback if name is ambiguous) | — (fire in one message) |
| **B2** | `get_entity_details` (full tag payload), `list_related_entities`, `list_change_events` (history_period_hours: 720), `search_entity_with_tag` × key checks (`environment`, `team`, `service_tier`) to confirm tag-value cardinality | B1 (needs `entity_guid`) |
| **B3** | Read prior snapshot `reports/snapshots/entity_tags_<entity>_*.json` (latest for THIS entity) — compute per-tag deltas (added / removed / changed) vs prior run | — (local file read, parallel with B2) |

---

## Phase 1 — Resolve the Entity (parallel)

Fire in a single message:

1. `mcp__newrelic__list_available_new_relic_accounts` — confirm account context
2. `mcp__newrelic__get_entity` — use `entity_guid` if supplied; otherwise `name_pattern: "<entity_name>"` with optional `types` filter
3. `mcp__newrelic__search_entities` — fallback only if `get_entity` returns zero or multiple matches

Extract: `entity_guid`, `name`, `domain`, `type`, `accountId`, `language` (APM), `reporting`.

If no entity is found → **FAIL immediately**, list the closest name matches from `search_entities`, and stop (do not fabricate tags).

---

## Phase 2 — Fetch Tags & Context (parallel)

Fire all of these in a single message:

1. `mcp__newrelic__get_entity_details` — `entity_guid`; returns the full `tags[]` array with `key` + `values[]`
2. `mcp__newrelic__list_related_entities` — identifies upstream/downstream entities for cross-entity tag consistency checks
3. `mcp__newrelic__list_change_events` — `entity_guid`, `history_period_hours: 720`; shows recent tag-changing events (if present in Change Tracking)
4. `mcp__newrelic__search_entity_with_tag` — for each **required** key the entity is missing, probe the account to see if the key is in use elsewhere (so remediation can suggest a value from the existing cardinality). Fire one call per key in parallel: `environment`, `team`, `service_tier`, `owner`, `region`, `tier`, `criticality`.

> Note: tags returned here include both user-set tags and NR-managed tags (prefixed with `account`, `accountId`, `trustedAccountId`, `guid`, `language`, `instrumentation.*`). The skill MUST separate these two groups in the report.

---

## Phase 3 — Classify Tags

Split every tag into one of four buckets:

| Bucket | Definition | Examples |
|---|---|---|
| **NR-managed** | Set automatically by the platform / agent; cannot be removed | `account`, `accountId`, `guid`, `language`, `instrumentation.provider`, `nr.entityType` |
| **Required (present)** | A key from the Required table below is set with a non-empty value | `environment=production`, `team=payments` |
| **Recommended (present)** | A key from the Recommended table below is set | `runbook=https://…`, `repo=…` |
| **Custom / other** | Any other user-set key | `costCenter=1234`, `feature=checkout-v2` |

### Required Tags (MUST be present on every entity)

| # | Key | Purpose | Example Values |
|---|-----|---------|----------------|
| 1 | `environment` | Filter prod vs staging vs dev in every query, dashboard, and alert condition | `production`, `staging`, `dev`, `qa` |
| 2 | `team` | Route alerts + incidents to the owning team | `payments`, `checkout`, `platform-infra` |
| 3 | `owner` | Escalation contact (email / Slack handle / PagerDuty schedule) | `payments-oncall@example.com` |
| 4 | `service_tier` | Priority classification driving SLO target + alert noise thresholds | `tier-0`, `tier-1`, `tier-2`, `tier-3` |
| 5 | `criticality` | Runbook severity for incident response | `critical`, `high`, `medium`, `low` |
| 6 | `region` | Geo isolation (multi-region deploys, compliance, latency SLOs) | `us-east-1`, `eu-west-1`, `ap-south-1` |
| 7 | `version` | Correlate with deployment markers + Harness artifact tag | `1.42.0`, `git-sha:abc123` |

### Recommended Tags (SHOULD be present)

| # | Key | Purpose | Example Values |
|---|-----|---------|----------------|
| 8 | `repo` | Link to source (enables "jump to code" from incidents) | `github.com/acme/payments-service` |
| 9 | `runbook` | URL of the incident-response runbook | `https://wiki/runbooks/payments` |
| 10 | `cost_center` | Finance attribution + showback | `cc-1234`, `team-payments` |
| 11 | `compliance` | Regulatory scope — drives masking + retention | `pci`, `hipaa`, `sox`, `none` |
| 12 | `lifecycle` | Signals deprecated / sunsetting services | `active`, `deprecated`, `sunset-2026Q4` |
| 13 | `dataClassification` | Sensitivity — controls who can query logs | `public`, `internal`, `confidential`, `restricted` |
| 14 | `slo_target` | Headline SLO target, matches `ServiceLevelSnapshot` entry | `99.9%`, `99.95%` |
| 15 | `featureFlag.*` | Release correlation (Harness FF / LaunchDarkly) | `featureFlag.newCheckout=true` |

### Domain-Specific Required Tags

| Domain | Additional Required | Reason |
|---|---|---|
| **APM** | `language`, `instrumentation.provider` | Agent selection + upgrade paths (NR-managed — should already be present) |
| **HOST / K8s** | `cluster`, `namespace` (K8s), `cloud.provider`, `cloud.region`, `instance_type` | Capacity planning + spend attribution |
| **BROWSER** | `domain`, `app_version` | Distinguish multiple front-ends on the same host |
| **SYNTHETIC_MONITOR** | `monitor_type`, `target_env`, `frequency` | Route SLO-impacting monitor failures separately from smoke tests |
| **MOBILE** | `platform` (ios/android), `app_version`, `release_channel` | Segment crashes + ANRs by build train |
| **DASHBOARD** | `audience`, `ownership_team`, `status` (active/stale) | Prevent dashboard sprawl |

### Evaluation Rules

| Status | Condition |
|---|---|
| 🟢 PASS | All 7 Required + all domain-specific Required tags are set with a non-empty value |
| 🟠 WARN | All 7 Required are set but ≥ 3 Recommended or ≥ 1 domain-specific Required is missing |
| 🔴 FAIL | ≥ 1 Required tag is missing, empty, or contains a placeholder (`todo`, `tbd`, `unknown`, `null`, `<placeholder>`) |

**Placeholder detection** — flag any value matching case-insensitive: `todo`, `tbd`, `unknown`, `n/a`, `none`, `null`, `<placeholder>`, `fixme`, `xxx`.

---

## Phase 4 — Generate Report

Save to `reports/entity_tags_<entity_name_snake_case>_<YYYY-MM-DD_HH-MM>.md` **AND** `reports/snapshots/entity_tags_<entity_name_snake_case>_<YYYY-MM-DD_HH-MM>.json` (same stem, JSON in `snapshots/` subdir — see `observability-agent.md` §4).

### Report Structure

```markdown
<div align="center">

# Entity Tags: <Entity Name>
**Generated:** <timestamp> | **Account:** <account_name> (<account_id>) | **Entity GUID:** `<guid>`

</div>

---

## TL;DR

<table>
<tr><th align="left">Dimension</th><th align="left">Value</th></tr>
<tr><td>Overall Status</td><td><b>{🔴/🟠/🟢} FAIL / WARN / PASS</b></td></tr>
<tr><td>Composite Score</td><td><b>{present_required + present_recommended*0.5}/{max_possible} × 100 = NN%</b> {⬆️/⬇️/➡️} vs prior run</td></tr>
<tr><td>Tags Present</td><td>{N total} ({R required} / {C recommended} / {U custom} / {M NR-managed})</td></tr>
<tr><td>Required Missing</td><td>{comma-separated list or "none"}</td></tr>
<tr><td>Biggest Drift vs Prior</td><td>{tag added/removed/changed since last snapshot, or "first run"}</td></tr>
<tr><td>Most Urgent Action</td><td>{one line} → Next: <code>@observability-agent entity tags <entity></code> after remediation</td></tr>
</table>

### 5-Bullet Summary
- {# Required present / 7}, {# Recommended present / 8}
- {domain-specific gaps if any}
- {placeholder values detected, if any}
- {drift vs prior: N added, M removed, K changed}
- {highest-priority missing tag and its downstream impact}

---

## Entity Info

| Property | Value |
|---|---|
| Name | <entity_name> |
| Domain / Type | <domain> / <type> |
| Language | <language (APM only)> |
| Reporting | <yes/no> |
| Entity GUID | `<guid>` |
| Account | <name> (<id>) |

---

## Current Tags

### Required Tags

<table>
<tr><th>Key</th><th>Value</th><th>Status</th><th>Prior Value</th><th>Trend</th><th>Next</th></tr>
<tr><td><code>environment</code></td><td>production</td><td>🟢 PRESENT</td><td>production</td><td>➡️</td><td>—</td></tr>
<tr><td><code>team</code></td><td>—</td><td>🔴 MISSING</td><td>—</td><td>❓</td><td><code>→ Next: add tag `team` (see remediation)</code></td></tr>
<!-- one row per required key -->
</table>

### Recommended Tags

<table>
<tr><th>Key</th><th>Value</th><th>Status</th><th>Prior Value</th><th>Trend</th><th>Next</th></tr>
<!-- one row per recommended key -->
</table>

### Domain-Specific Required Tags

<table>
<tr><th>Key</th><th>Value</th><th>Status</th><th>Prior Value</th><th>Trend</th><th>Next</th></tr>
<!-- only rows for this domain -->
</table>

### Custom / Other User-Set Tags

<table>
<tr><th>Key</th><th>Value(s)</th><th>Prior</th><th>Trend</th></tr>
<!-- one row per custom key -->
</table>

### NR-Managed Tags (read-only)

<details><summary>Show {N} platform-managed tags</summary>

| Key | Value |
|---|---|
| `account` | <value> |
| `accountId` | <value> |
| `guid` | <value> |
| `language` | <value> |
| `instrumentation.provider` | <value> |
| … | … |

</details>

---

## Drift vs Prior Snapshot

| Change | Key | Old | New |
|---|---|---|---|
| ➕ Added | … | — | … |
| ➖ Removed | … | … | — |
| 🔁 Changed | … | … | … |

If first run: **No prior snapshot — this is the baseline.**

---

## Missing Tag Remediation

One section per missing Required / Recommended / domain-specific tag, grouped by severity:

### 🔴 Required — `team` (MISSING)
**What's missing:** The `team` tag identifies the owning team for routing alerts, incidents, and ownership.
**Suggested values (from account cardinality):** `payments`, `checkout`, `platform-infra`, `growth`
**How to add:**

1. **UI:** New Relic → Entity → Manage tags → Add tag → Key: `team`, Value: `<your team>`
2. **NerdGraph (bulk):**
   ```graphql
   mutation {
     taggingAddTagsToEntity(
       guid: "<ENTITY_GUID>"
       tags: [{ key: "team", values: ["payments"] }]
     ) { errors { message } }
   }
   ```
3. **APM agent config** (preferred — re-applied on every deploy):
   - **Java** (`newrelic.yml`): `labels: "team:payments;environment:production"`
   - **Node.js** (`newrelic.js`): `labels: { team: 'payments', environment: 'production' }`
   - **Python** (`newrelic.ini`): `labels = team:payments;environment:production`
   - **.NET** (`newrelic.config`): `<labels>team:payments;environment:production</labels>`
   - **Go**: `newrelic.ConfigLabels(map[string]string{"team":"payments"})`
   - **Ruby**: `labels: { team: 'payments' }` in `newrelic.yml`
4. **Env var (containers / Harness):** `NEW_RELIC_LABELS="team:payments;environment:production;service_tier:tier-1"`
5. **Infra agent:** `/etc/newrelic-infra.yml` → `custom_attributes: { team: payments }`
6. **Kubernetes (nri-bundle Helm):** set under `global.customAttributes.team: payments`
7. **Terraform (`newrelic_entity_tags`):**
   ```hcl
   resource "newrelic_entity_tags" "this" {
     guid = "<ENTITY_GUID>"
     tag { key = "team" values = ["payments"] }
   }
   ```

→ Next: `@observability-agent entity tags <entity>` after remediation to confirm the tag landed.

<!-- repeat the block for each missing required / recommended / domain tag; shorten the boilerplate for recommended tags -->

---

## Recommendations

(One numbered line per finding, ordered Critical → High → Medium. Every line ends with `→ Next:`.)

1. 🔴 Add `team` tag — without it, alerts cannot be routed to an owner. → Next: `@observability-agent entity tags <entity>` after remediation
2. 🔴 Add `environment` tag — required by every dashboard filter. → Next: re-run this skill to verify
3. 🟠 Add `runbook` tag — speeds up incident response. → Next: `@observability-agent obs audit <entity>`
4. 🟠 Replace placeholder `owner=tbd` — placeholder values fail ownership audits. → Next: re-run this skill
5. Track tag drift → `→ Next: @observability-agent diff entity tags <entity>`
```

### Report Formatting Rules

- Use HTML `<table>` with `align="center"` for Status/Trend columns and `align="left"` for Key/Value columns
- Severity emoji: 🟢 PRESENT / 🔴 MISSING / 🟠 PLACEHOLDER / ⚪ N/A (domain-specific tag that doesn't apply)
- Trend column: ⬆️ added since prior run · ⬇️ removed since prior run · 🔁 value changed · ➡️ unchanged · ❓ first run
- Use `<details>/<summary>` for the NR-managed tag list (always long, rarely interesting)
- Bold **MISSING** and **PLACEHOLDER** cells
- Put the Tag Count Card + Required table above the fold; move Recommended + Custom + NR-managed below

---

## Snapshot Sidecar — required contents

Write `reports/snapshots/entity_tags_<entity>_<stem>.json` with:

- `report_type: "entity_tags"`, `generated_at`, `account: { id, name }`, `window: { label: "point-in-time" }`
- `entity: { name, guid, domain, type, language }`
- `summary.status` (pass/warn/fail), `summary.score` (0–100), `summary.top_risks[]`, `summary.most_urgent_action`, `summary.deltas_vs_prior[]` (tags added/removed/changed since the last snapshot — each `{ change, key, old, new }`)
- `sections[]` — one per bucket (Required, Recommended, Domain-Specific, Custom, NR-Managed). Each section carries `{ key, value, bucket, status, prior_value, trend }` per tag.
- `recommendations[]` — `{ priority, key, text, next_command }`, one per missing Required/Recommended tag or detected placeholder.

---

## Behavioral Notes

1. **Do NOT mutate tags** — this skill is read-only. Remediation is presented as copy-pasteable commands only.
2. **Never fabricate values.** If `get_entity_details` returns an empty tag list, report "no tags present" rather than inventing defaults.
3. **De-dupe case-insensitively.** `Team` and `team` should be treated as the same key; flag as 🟠 WARN with guidance to normalize.
4. **Respect multi-value tags.** Show `region=[us-east-1, eu-west-1]` as an array — do not collapse to the first value.
5. **Placeholder detection is mandatory** (see Phase 3). A present-but-placeholder value is NOT a pass.
