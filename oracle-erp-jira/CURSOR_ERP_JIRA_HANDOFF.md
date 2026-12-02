# Cursor handoff | Oracle ERP Jira triage dashboard

Build a local dashboard for the newly appointed Head of Oracle ERP. When she opens it, she should be able to identify which issue needs intervention, see why it surfaced, and find the person or group that can move it forward. Put the action queue directly below the KPI cards.

Use the configured Atlassian tool for read-only Jira discovery and extraction. Build and verify the files in the current workspace. The operating model is a manual refresh through Cursor and direct `file://` use in the browser.

| Deliverable | Purpose |
| --- | --- |
| `oracle_erp_dashboard.html` | Single HTML file with embedded data, styles, and JavaScript. Opens offline by double-click and accepts a replacement snapshot through a file picker. |
| `jira_erp_snapshot.json` | Normalized dataset with one record per Jira issue ID and enough metadata to reproduce the extract. |
| `DASHBOARD_NOTES.md` | Actual scope, queries, mappings, coverage, verification results, and a copy-ready refresh prompt for the next operator. |

## 1. Establish which work belongs to the team

Start with the ERP team's existing board, service queue, or saved filter. Inspect its underlying JQL where available. Distinguish ownership criteria from display filters such as active sprint or open status. Apply the same ownership criteria to current and historical work, including the relevant portions of shared projects. If several plausible scopes remain, show the candidates and the practical difference, then ask Brian one focused question before a bulk export.

Inspect representative issues and fields in each relevant workflow. Map open and terminal statuses, resolution behavior, intake stages, impediments, work type, priority, incident and production indicators, severity, due date, assignee, business impact, and waiting party. Candidate modules include GL, AP, AR, FA, Projects, Procurement/SCM, HCM, Integrations/OIC, Reporting/BIP, and Security. Include the modules supported by the ownership criteria. Check for status history or a reliable status-entry timestamp. Follow the source queue's treatment of epics and subtasks and document what counts as one work item.

## 2. Extract a reproducible snapshot

Set one reporting timezone and one cutoff (`as_of`). Use the same rolling 60-day interval throughout, with the start included and the cutoff excluded. Fetch every page for these three populations, then combine them by stable Jira issue **ID**. Retain the issue key for display and links.

| Population | Selection within the agreed scope |
| --- | --- |
| Open inventory | Issues created before the cutoff that meet the team's open-status rule at extraction. Flag conflicts between status and resolution for review. |
| Created in 60 days | Creation timestamp falls in the interval, across all current statuses. |
| Resolved in 60 days | Recorded resolution timestamp falls in the interval, across all current statuses. |

An issue created and resolved in the window belongs to both period counts and appears once in the snapshot. Treat these as distinct-issue counts. A reopened issue can lose its earlier resolution timestamp. A claim about backlog growth requires comparable opening and closing balances or a reconciliation of all movements, including reopenings and scope transfers.

If a workflow closes issues with an empty resolution date, show the coverage gap on the resolved card. A verified transition into a terminal status can support a separately labeled "Moved to Done" count for that workflow. If the connector cannot return the issue population, report the specific access or pagination limit.

Store the schema version, extraction timestamp, cutoff, window bounds, timezone, source filter or board, project keys, exact JQL used, field mappings, distinct counts for each population, and total unique IDs. Record any limits on visibility or history. Export only the Jira fields needed for the dashboard. The HTML and JSON both contain the exported issue data and have the same internal audience.

## 3. Define the triage rules

Use the following rules for cards, filters, and row-level reasons. Each count opens its matching issues. Several reasons can apply to one row. Calculate dates against the snapshot cutoff so the same file gives the same answers when opened later.

| Measure | Rule |
| --- | --- |
| **Severe open production incidents** | Require an open issue, an incident affecting production, and a mapped severe level such as Sev 1 or 2. A field, issue type, or dedicated queue can establish those facts if its meaning is documented. Show the count and oldest open age. When only priority is supported, use **High-priority open work** and state the available coverage. |
| **Blocked** | Count open issues carrying an agreed impediment flag or mapped blocked status. Include On Hold only when its local meaning qualifies. Show the flag or status that triggered the row. |
| **Unassigned / aged intake** | Show two separately clickable counts. Unassigned means any open issue with no assignee. Aged intake means more than five business days since the latest entry into the intake group. Moving between two intake statuses continues the same wait. Use the team calendar if available, otherwise use Monday through Friday and disclose that assumption. Exclude the entry date when counting elapsed business days. |
| **Overdue / due soon** | Show separate counts for open items due before the local cutoff date and items due today through seven calendar days ahead, inclusive. Show due-date coverage alongside them, such as "23 of 100 open issues have a due date." Reserve SLA labels for an actual configured SLA clock available from Jira. |
| **Created vs. resolved, 60 days** | Show both period counts with independent drill-downs, including completed work. A ticket that qualifies for both is visible in either drill-down. |

For **days in current status**, use the latest transition into the exact current status or a verified equivalent field. Look back before the 60-day window when necessary. Use creation time for an initial status only when the available history establishes continuous residence. Use the same evidence standard for intake age. Show `Unknown` for unsupported durations, exclude them from age statistics, and display how many durations are known. Display whole local calendar days for open and status ages. Use N/A for open-only ages on completed rows. Keep last updated as its own field.

## 4. Build the dashboard

1. **Header and KPI cards.** Display the team scope, snapshot cutoff, and timezone. Place the triage measures above the queue. Distinguish a measured zero from unavailable data.
2. **Action queue.** Default to all open issues, with severe production incidents first and other flagged items next. Show all applicable reasons in `Why flagged`. Include linked Jira key, summary, module/component, issue type, priority, status, assignee, age in days, days in status, and last updated. Show `Waiting on` and `Business impact` when a source field or documented status supports them. Include the relevant due, created, or resolved date in the matching drill-down. Support text search, column sorting, filters for module, priority, status, assignee, aging bucket and blocked items, plus a visible reset. A period-card click switches the table to that whole population.
3. **Module and work type.** Stack open counts by reporting module and work type. Prefer an explicit module field, then mapped components, then validated labels or categories. Preserve all source components for drill-down. Use `Cross-module` when multiple mapped modules apply without a primary and `Unmapped` when none can be established. Count each issue in one chart segment. Map work types to production support/bug, enhancement/feature, patching/release/compliance, or other/unmapped.
4. **Workflow and aging.** For each current status show open count, median days in status, and oldest known wait. Keep business/UAT, Oracle/vendor, and internal delivery waits visible when the workflow distinguishes them. For open-issue age, use local calendar dates since creation and mutually exclusive buckets of `0-7`, `8-14`, `15-30`, `31-60`, and `61+` days.
5. **Assignment concentration.** Show open and high-priority counts by assignee, including Unassigned. Flag modules with one current assignee and show assigned and unassigned counts together. Describe the observed distribution. Capacity and backup coverage require separate staffing evidence.

Use inline CSS, JavaScript, and simple native bars or tables. Opening, filtering, or sorting the HTML must work with the network disabled. Embed the JSON in a safely serialized `<script type="application/json">` block, render Jira text as text, and construct issue links from the known Jira site and key. The file picker validates the schema and updates the timestamp, cards, charts, and queue for the current session. A refresh replaces the embedded data that opens by default.

## 5. Verify and hand over

- **Reconcile.** Compare distinct open IDs with the source Jira query under the same access. Check the two period populations independently. Explain discrepancies, including changes during extraction. Each card count must match the number of distinct issues in its drill-down. Module segments and aging buckets must each sum to the open total.
- **Check representative cases.** A high-priority enhancement contributes zero to the production incident count. A comment on a 12-day vendor wait preserves the 12 days, while leaving and re-entering that status restarts its clock. An undated issue contributes to the coverage denominator. Day 60 falls in `31-60`. Use isolated test records for cases absent from Jira. Keep the delivered dataset sourced from Jira.
- **Exercise both load paths.** Open the HTML offline and exercise the filters. Load a different valid snapshot through the picker and verify its timestamp and counts. A malformed file must leave the current view usable.
- **Test a refresh.** Stage the new JSON and HTML together. Verify that the parsed embedded payload matches the standalone JSON, then publish the matched pair. Preserve the last complete pair if pagination, validation, or either write fails. Missing optional fields or history can be reported as limited metric coverage.
- **Document the handoff.** In `DASHBOARD_NOTES.md`, record coverage by applicable work type with numerators and denominators. Identify the decisions affected by missing fields. Include reusable JQL templates and the exact queries executed, field IDs and mapping rules, checks actually performed, and any limitations. Identify the ERP lead or delegate for queue decisions and the person who will run refreshes if known. Leave the operator walkthrough pending until that person refreshes with their own access and verifies a known issue.

Include this prompt in the notes for the refresh operator.

> Refresh the Oracle ERP Jira dashboard using the scope, JQL templates, timezone, and field mappings in DASHBOARD_NOTES.md. Advance the 60-day window to this run's cutoff, retrieve every page, and reconcile the open, created, and resolved populations. Rebuild jira_erp_snapshot.json and the embedded copy in oracle_erp_dashboard.html from the same validated dataset. Verify the new timestamp and counts by reopening the HTML offline. Report the cutoff, counts, and any changes in field coverage. Preserve the last complete files if the refresh fails.

Return the three file paths, the actual Jira scope and cutoff, the three population counts, and any metric the available data could only partially support.
