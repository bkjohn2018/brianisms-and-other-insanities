# AP workload allocation | Cursor handoff

## Assignment

An accounts payable (AP) manager divides incoming work among specialists. When an invoice arrives, someone needs to identify its owner before creating the transaction.

**What is the simplest way to allocate invoice creation work in proportion to available capacity, even during close?** The answer has to work with what the team can see at receipt.

Run the research and backtest the alternatives. Start with supplier ownership. Test whether distinctions by cost center, project, entity or other business context improve the result enough to justify the extra work at intake. Keep the current approach among the options. A finding that reassignment would accomplish little is useful.

Use the [AP lifecycle handoff](./AP-Lifecycle-Analytics-Cursor-Handoff.md) for shared sources, reconciliation and existing analysis. That investigation measures creation through payment. This one starts upstream, at receipt, and focuses on work required to create an invoice. Reuse verified work without rerunning the entire payment study. A paid-invoice extract alone cannot establish incoming demand or effort.

**Run this in the authorized analysis workspace.** Follow local project instructions. Preserve source files and reports. Keep records, identities, internal mappings and results private and out of version control. Use read-only sources. Leave production assignments, workflows and accounting controls unchanged. Exclude personnel ranking, quotas and individual performance assessments.

## 1. Start with the work

Trace a routine purchase order (PO) invoice, a non-PO invoice and an ambiguous case from receipt through creation where records permit. Identify who receives the document, how ownership is determined, what the specialist looks up, who supplies coding and who resolves exceptions. Locate any assignment register, queue history, intake log, supplier master, agreements, POs, project records, AP queries, accounting hierarchies and capacity calendars. Record coverage, keys, dates, versions and evidence gaps.

Separate two decisions.

| Decision | What the manager or specialist needs | Evidence allowed |
|---|---|---|
| Periodic allocation | Which portfolios should each specialist cover for the next period? | History available by the planning cutoff, documented constraints and known capacity |
| Invoice intake | Which portfolio owns this document before entry? | The effective assignment list, document and accessible upstream records at that moment |

Build a field inventory with source, grain, earliest availability, linkage method, access, coverage, ambiguity rate and lookup effort. Test both what a person can see and what the historical data can reconstruct. A PO number on paper may be usable even if the warehouse only records it after entry. Mark that distinction and validate it on a document sample.

| Candidate evidence | What to verify |
|---|---|
| Invoice image or intake channel | Supplier or site, bill-to entity, PO or agreement reference, service description, project reference, receipt timestamp and legibility |
| Procurement and projects | Which supplier records, agreements, PO distributions, project types and task details were valid, visible and uniquely matchable at intake? |
| AP and accounting history | Which final distributions, coding changes, holds, returns and review events can explain prior effort? Which were created later? |

### First exhibit

Compare supplier alone with supplier plus each promising qualifier. For each option, classify every receipt as a unique usable match, no match, conflicting matches or unknown historical visibility. Reconcile these categories to all receipts. Show counts, shares, extra lookups and an example of a failed match. Distinguish fields required for every document from those needed only for selected suppliers. If receipts are missing, label the narrower population and specify how to sample the gap.

## 2. Establish the population and the work measure

- Start with one intake work item and retain its link to zero, one or multiple invoice IDs. Examine duplicates, resubmissions, rejected documents, credits, cancellations, open items, imports and touchless invoices. Account for real triage effort even when no invoice is created. Separate initial assignment, transfers, creator and reviewer. Verify whether a creator field represents a person, an import or a service account.
- Keep line, distribution, project and workflow detail at native grain. Aggregate each child source independently before joining to the work item. Reconcile distinct receipts, invoice counts and amounts by currency through each join and exclusion. For multiple cost centers, retain the mix but count the intake task once. Reconcile opening queue plus arrivals and reopens less completions and other exits to closing queue. Transfers must net to zero across the team.
- Define the completion milestone for creation. Track subsequent AP rework separately and explain which activities a reassignment could change. Distinguish AP work from accounting review, procurement resolution, approval queues and payment scheduling. Check whether apparent complexity increases AP touches, shifts work to reviewers or simply adds waiting time.
- Prefer observed active handling time or a representative time sample. Otherwise test documented proxies such as manual touches, coding corrections and returned items. Validate against independent observations where possible. Keep uncalibrated measures in their own units and vary plausible weights. Elapsed days, invoice value and line counts alone cannot establish labor hours.
- Document available capacity by period after leave, close duties and other responsibilities. Where capacity is unknown, compare explicit scenarios, including equal availability. Keep eligibility, specialist coverage, backup arrangements and any separation-of-duties restrictions distinct from estimates of effort.

If the available extract begins at creation, run the historical profiling it supports. State which intake and demand claims remain untested. Prepare the smallest additional read-only query or sample request needed for each material gap. Continue independent work.

## 3. Test what explains workload

**The unit of analysis can differ from the unit of allocation.** Learn from distributions and invoice histories, profile suppliers and supplier-context combinations over time, and evaluate the resulting portfolios by specialist and period. For example, a supplier's history of complex entries may justify a smaller portfolio for its owner even if every invoice from that supplier follows the same route. A specialist should never have to finish coding an invoice to determine its owner.

Record hypotheses before exploring. The first is that the same supplier generates materially different work in different cost centers. Test it against supplier alone, cost center alone and simpler explanations such as PO status, automation or volume. Compare within suppliers that span contexts. Report how much of the population supports that comparison.

| Feature family | Candidate tests |
|---|---|
| Demand and mix | Compare arrival frequency, peaks, variability, month-end concentration, non-PO share and manual processing share. Separate volume from effort per item. |
| Project accounting | Compare cost center with project and task evidence. Test how reliably cost center distinguishes capital from operating expenditure (CAPEX/OPEX) using locally verified project types and coding. Preserve mixed, non-project and unresolved cases. |
| Accounting dimensions | Resolve `CODE_COMBINATION_ID` through the applicable chart of accounts. Verify segment meanings locally. Explore entity, natural account, regulatory account (including FERC where applicable), cost center and intercompany classification where present. |
| Hierarchies and interactions | Compare leaf values, effective-dated parent groups and selected interactions. Treat supplier and cost center as crossed where both span multiple counterparts. Test whether parent groups help with sparse histories. |
| Diversity and oversight | At similar line counts, compare distinct distributions, entities, accounts, projects and coding splits. Check whether review or correction events support the proposed mechanism. Separate automated splits from manual decisions. |

Use identifiers as keys or categories. Numeric distance between account codes has no business interpretation. Resolve historical hierarchies as of the applicable date and flag unavailable versions. Avoid giving a characteristic extra weight by including all its ancestors. Compare each added feature family against the same simpler baseline on later periods. Retain negative results.

**Try agglomerative hierarchical clustering as a discovery method** if profiles have adequate history. Compare supplier profiles with supplier-by-context profiles. Document scaling, distance, linkage and treatment of mixed data and rare combinations. Check stability across periods and whether groups differ on independent effort measures. Inspect a dendrogram and compare interpretable cuts. Team size does not determine the number of clusters. Test whether a simple grouping works as well. Test distributing work from the same cluster across several portfolios.

## 4. Backtest the allocation decision

Build a small set of competing policies. Use the same eligible arrivals, planning dates, capacity and constraints for each. Keep assignments fixed within a test period except for predetermined backup rules. Select cutoffs, thresholds and trade-offs using earlier periods and documented management priorities. Where tolerances are unknown, show the trade-off curve.

| Policy | How to construct it |
|---|---|
| Current practice | Reconstruct effective assignments and exceptions. Separate documented policy from actual transfers. If history is missing, label any replay of today's register as a scenario. |
| Alphabetical | Define supplier-name normalization, contiguous ranges and boundary rules up front. Treat this as a comparator unless its historical use is verified. |
| Supplier by volume | Allocate whole suppliers by expected invoice counts relative to capacity. This tests the value of even a simple historical baseline. |
| Supplier by effort | Estimate demand from expected arrivals and effort per arrival by supplier and period. Allocate whole suppliers to balance demand relative to capacity. |
| Selective splits | Split only where a reliable intake field distinguishes materially different workloads or reduces concentration. Compare the gain against additional lookups, ownership changes and fragmented supplier relationships. |

Start with an auditable heuristic. For example, place the largest expected workloads first with eligible specialists whose projected load relative to capacity would be lowest. Compare alternatives if ordering, eligibility or continuity materially affects the result. Use constrained optimization only when it improves a decision. A model that explains historical effort still needs a feasible way to route today's document.

**Illustrative intake test.** One supplier serves both operating and capital projects. A PO identifies a single project on some invoices. Others have multiple POs, span both categories or lack a reference. Test whole-supplier ownership against a split limited to unambiguous cases. Give remaining cases a defined supplier default or a staffed exception queue. Include lookup, exception and transfer work in the comparison. Count each arrival exactly once, including new suppliers and absent-owner cases.

### Replay and challenge the result

1. Use successive historical planning cutoffs. Fit profiles, transformations, clusters, weights and assignments using only information available by each cutoff. Freeze the portfolio, then replay later arrivals in order with intake-visible fields. Retain an untouched final period when feasible.
2. Score the replay with independent observed effort where possible. If estimates are the only evidence, report simulated balance and test alternative effort assumptions. Using the same weights to allocate and score cannot independently validate labor savings. Historical outcomes may reflect the original assignment.
3. For each period compare each portfolio's share of total work with its share of available capacity. Report the largest absolute gap in percentage points, the direction of each gap and the worst weeks. For example, 40% of work against 30% of capacity is a 10-point excess. Charge fallback effort to the team covering it. Report unresolved demand separately and withhold a balance claim if omitted work could reverse the result. Report total demand versus capacity when units permit. Equal shares can coexist with an overloaded team.
4. Show intake coverage, exceptions, extra lookups, handoffs, supplier splits, assignment churn and continuity alongside balance. Check peak weeks, close, concentrated suppliers, new business and absences. Evaluate queue age or service outcomes only with evidence or an explicit queue simulation. A different owner alone cannot establish faster payment.
5. Try to overturn the leading result. Remove the largest supplier, vary capacity and effort weights, change the analysis window and compare ordinary weeks with close. Quantify how often the preferred policy changes. If the added complexity buys little, recommend the simpler approach. If the issue is insufficient total capacity or downstream waiting, say what reallocation can realistically address.

### Decision rule

Reject routes that depend on unavailable fields or violate documented controls. Compare feasible options first with current practice where known, then with the strongest simple alternative. Prefer splitting a supplier only if the benefit persists in later periods after allowing for routing effort and disruption. If history cannot distinguish the options, identify the smallest observation that would change the decision.

## Return a private recommendation

Use existing project conventions or a separate `analysis/workload-allocation/` directory. Deliver the following in the authorized workspace.

- **Decision brief** (`briefing.md`). Lead with what to change, what to keep or which evidence is missing. Show the strongest comparator, expected benefit, operating cost, uncertainty and what would change the recommendation. Describe how a routine invoice and an exception would reach an owner.
- **Policy comparison** (`backtest.md` plus supporting tables). Include the intake coverage exhibit, comparable period results, constraints, sensitivity and failure cases. Where supported, include a pseudonymous proposed portfolio register with effective period, intake key, primary, backup and fallback. Label it as a simulation.
- **Reproducible evidence** (`evidence.md` plus runnable queries, scripts and tests). Record provenance, reconciled counts, availability assumptions, definitions, hypotheses, rejected alternatives and rerun steps. Test join multiplication, cutoff leakage, conflicting routes, missing owners and conservation of work. Label all unexecuted tests and unsupported claims.

Finish with the smallest reversible way to validate the recommendation alongside existing assignments. Specify what to measure and what would stop a pilot. Do not launch it.

## Maturity roadmap

Stages 1 through 4 define this research assignment. Include validation in the current analysis. Keep later capabilities on the roadmap.

| Stage | Capability | Question |
|---|---|---|
| 1 | Lifecycle visibility | Where does work enter, wait and leave? |
| 2 | Workload characterization | What effort does invoice creation require? |
| 3 | Diagnosis | Which characteristics explain meaningful differences? |
| 4 | Allocation strategy | Which feasible distribution holds up over time? |
| 5 | Decision enablement | How can people learn to recognize exceptions and exercise consistent judgment? |
| 6 | Adaptation | When should management revisit ownership and recalibrate? |
| 7 | Ongoing optimization | Could forecasts and dynamic allocation improve on stable portfolios? |

A one-page decision matrix, desktop instructions and training are possible **Stage 5** deliverables. Preserve examples of difficult judgment calls for that future work. Leave training materials, recurring monitoring systems and automated routing outside this assignment.
