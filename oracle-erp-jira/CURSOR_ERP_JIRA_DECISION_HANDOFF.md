# Who needs to know what, and by when?

**Cursor build brief for the Head of Oracle ERP**  
An original application of Donella Meadows' work on feedback and Cole Nussbaumer Knaflic's work on communicating with data.

Build a local Jira dashboard that helps the ERP lead protect a business commitment today and recognize a handoff the team could improve. Give her a way to answer two questions.

- Which decision needs my authority now?
- What could reach someone closer to the work in time for them to act next time?

An escalation can release today's change. If every approval comes to depend on the lead chasing it, she has become another step in the workflow. Make it possible to see whether the team is learning to act earlier.

## Start with this design test

Imagine that 12 changes are in **Awaiting business sign-off** on Friday. The following Friday, the count is 12 again. Are they the same 12?

Use the following illustrative case to test the design. Exact counts and workflow names in the delivered dashboard come from Jira.

| Of the 12 at the second review | Evidence from two snapshots and verified status history | Question for the review |
| --- | --- | --- |
| 6 | Remained in the sign-off group throughout the interval | When did the authorized reviewers receive the evidence they needed? |
| 3 | Left the group and returned | Was a second review planned, or did something need correction? |
| 3 | Appeared in the group only at the second review | Which decision dates are approaching? |

Three other changes appeared in the group only at the first review. Their outcomes require separate evidence.

Selecting the six should produce a headline such as **Six changes spent the full week awaiting business sign-off** and a list of those six. If all you have is two snapshots, the supported headline is **Nine of today's 12 changes appeared at both reviews**. With one snapshot, report **12 changes await business sign-off** and show known ages. Let the available evidence determine the wording.

## Design one page for two uses

### Daily triage

Show scope, cutoff, and timezone. Put a compact strip of clickable counts above the open queue. Give confirmed severe production incidents first position, then other flagged work. Keep all open work accessible.

Make the first columns answer the lead's immediate questions. Show the linked key and summary, **Why flagged**, business commitment or impact, relevant date, **Waiting on**, and current assignee. A developer may own the Jira record while a business approver owns the next decision. Show a named decision owner only when supported by the source. Make missing information visible when it prevents routing.

Include module, issue type, priority, status, open age, days in status, and last updated in the table or row details. Support search, sorting, module, priority, status, assignee, aging and blocked filters, and a clear reset. A count and its drill-down use the same selection rules. Period counts can open completed records.

### Review of a recurring wait

Let the lead select one meaningful waiting stage, such as business sign-off or Oracle support, from the team's actual workflow. For the latest inventory, use a small horizontal bar chart or table with counts labeled directly. Highlight the selected group with one accent and a text label. Put both review dates, the population size, and history coverage beside the finding. Clicking the highlighted count reveals the underlying issues.

Use a question as the heading while the lead explores. When she selects a group, give it one factual sentence that changes with the selection. Leave causal explanations and proposed actions to the review. Allow an ordinary week to produce an ordinary monitoring view.

Place module and work-type breakdowns, aging, and assignment concentration below the queue. Keep the counts visible without giving every measure equal visual emphasis.

## Compare reviews accurately

Use the last complete local snapshot as the starting point for a manual refresh. Compare only when the Jira site, ownership criteria, issue hierarchy, reporting timezone, visibility, and waiting-stage definitions are comparable. Start a new baseline when a material change breaks comparability.

1. Match stable issue IDs in the selected waiting stage at both cutoffs. Distinguish IDs observed at both reviews, only at the earlier review, and only at the later review.
2. For IDs observed at both, use transitions between reviews to distinguish a continuous stay, a verified exit and return, and unknown continuity. A move between statuses within the same stage continues the stay. A continuous stay requires evidence covering the whole interval.
3. The latest total equals the count observed at both reviews plus the later-only count. Both-review IDs split into continuous, returned, and unknown. With snapshots alone, display the both-review total and describe continuity as unknown.
4. An earlier-only ID may have moved, closed, or fallen outside the visible scope. A later-only ID may have visited the stage before. Issues passing through entirely between reviews are outside this comparison. Describe endpoint membership precisely.

Compute comparisons before replacing the prior snapshot. Carry the prior cutoff, stage totals, and comparison facts for current IDs into the new JSON so the HTML opens independently. Keep ticket details limited to the current export. A first run delivers full daily triage with a baseline for the next review.

## Close the loop with one small test

Reserve a short, human-edited section in `DASHBOARD_NOTES.md` for a decision worth revisiting. Preserve it on refresh. Use these prompts.

| Record | Ask |
| --- | --- |
| Observation | Which issues, which dates, and which business commitment? |
| Competing explanations | What else could produce this pattern? What evidence would distinguish the explanations? |
| Decision | Who can act? What information do they need, and when? |
| Test | What small change will we try, who owns it, and after which review or release cycle should an effect be visible? |
| Follow-up | Did the business outcome improve? How could the dashboard look better while the work got worse? |

For example, ask the business reviewers when they first received the test results. If they learned that a change was ready only at the weekly meeting, trial a direct handoff of the evidence and decision date to the authorized reviewer. If they already had both and were waiting for a scheduled release window, investigate the timing of that window instead.

After two release cycles, review time from readiness to decision alongside the ages of changes still waiting and any documented returns for correction. Check whether commitments were met and whether the lead had to intervene. Use an operator observation where Jira lacks that evidence. A faster status change alone leaves the business outcome open.

## Jira and calculation rules

Use the configured Atlassian tool read-only. Inspect the team's existing board, service queue, or saved filter and representative issues. Reuse its ownership criteria across all populations, including shared projects. Identify display-only filters, epic and subtask treatment, field IDs, and status mappings. If candidate scopes imply materially different queues, explain the difference to Brian before bulk export and ask which scope to use.

Fetch every page of the current open inventory and of issues created or resolved in the rolling 60 days. Use one cutoff and reporting timezone, with the period start included and cutoff excluded. Deduplicate by Jira issue ID. Document the open-status rule and flag status/resolution conflicts. A ticket can contribute once to each period count. Reopenings and scope changes affect backlog reconciliation.

| Measure | Counting and display rule |
| --- | --- |
| Production risk | Require a production incident and a mapped severe level. Show count and oldest age. If only priority is supported, label the count **High-priority open work**. |
| Blocked, unassigned, aged intake | Give each its own filter. Use mapped impediments, a known empty assignee, and more than five business days since latest entry into the intake group, respectively. Use the team calendar or disclose a Monday-Friday fallback. |
| Deadlines | Separate overdue from due today through seven days ahead, inclusive. Display dated items over applicable open items. SLA measures require the configured SLA clock. |
| Time | Use whole local calendar days to the cutoff. Open age starts at creation. Status age starts at the latest verified entry into the exact status, even before the 60-day window. A comment leaves that clock alone. Use `Unknown` for missing history and report the known denominator for median and oldest waits. |
| Module, work type, aging | Use documented fields, components, then validated labels. Assign one reporting module, `Cross-module`, or `Unmapped` per issue. Retain source components. Use age buckets of `0-7`, `8-14`, `15-30`, `31-60`, and `61+` days. |
| Assignment concentration | Show open and high-priority counts by assignee. For modules with one current assignee, include unassigned counts. Staffing and backup decisions require evidence about availability and skills. |
| Created and resolved | Show separate clickable counts by creation and recorded resolution date. Identify workflows with incomplete resolution dates. A backlog change requires comparable opening and closing balances or a full reconciliation of movements. |

## Deliver and verify

- **`oracle_erp_dashboard.html`** opens via `file://` with embedded JSON, inline CSS and JavaScript, and native charts or tables. Render issue text safely and construct links using the known Jira site. A schema-validated file picker changes the active view for the session.
- **`jira_erp_snapshot.json`** contains just the required issue fields, comparison facts, schema version, scope, project keys, mappings, JQL, extraction time, cutoff, window bounds, timezone, counts, and coverage. Both data-bearing files are for the same authorized audience.
- **`DASHBOARD_NOTES.md`** contains the exact queries and reusable templates, definitions, field coverage by applicable work type, refresh owner if known, review notes, and checks actually performed.

Reconcile the three populations to Jira under the same access. Verify that each clickable count opens the correct distinct IDs and that the module and age totals tie to open inventory. Exercise the 12-item example with full, partial, and absent history, plus a first run and a scope change. Keep illustrative data in isolated tests. Confirm offline use, file-picker validation, and recovery from an incomplete refresh.

Include this operator prompt in the notes.

> Refresh the ERP dashboard using the recorded Jira scope and mappings. Use the last complete snapshot for any comparable waiting stages. Retrieve every page, reconcile the populations, and stage the new JSON and HTML together. Verify the embedded copy matches the JSON and reopens offline at the new cutoff. Preserve the review notes and the last complete pair on failure. Report coverage changes and any comparisons that need a new baseline.

For the walkthrough, have the refresh owner run one refresh with their own access. Ask the lead to open a flagged item, identify who can act, and name the observation that would change her decision. Record any outstanding walkthrough as pending.

## Sources for the design

- Donella Meadows on observing behavior over time and changing where feedback reaches a decision. [Dancing With Systems](https://donellameadows.org/archives/dancing-with-systems/) and [Leverage Points](https://donellameadows.org/archives/leverage-points-places-to-intervene-in-a-system/)
- Cole Nussbaumer Knaflic on when to let an audience explore and when to explain a specific finding. [You don't always need to tell a story with data](https://www.storytellingwithdata.com/blog/you-dont-always-need-to-tell-a-story-with-data) and [Tell your audience what you want them to know](https://www.storytellingwithdata.com/blog/2015/05/tell-your-audience-what-you-want-them)
