# AP Lifecycle Analytics | Cursor handoff
A reusable workflow for analyzing accounts payable (AP) cycle times.

## Assignment

Measure elapsed time from invoice creation to payment. Identify the decision the analysis should inform. If that decision is unknown, state the plausible alternatives and how each would change the investigation. Use any existing analysis as a baseline.

**What explains payment timing, what could the organization change, and what would that change be worth?** A conclusion that no intervention is warranted is valid.

Work autonomously through the evidence available. Choose methods suited to the data and pursue unexpected findings. Run the analysis, test it and leave reproducible work. Preserve all source files and existing reports unchanged. Keep new work separate and internal. Do not publish, send, refresh production data or move AP records outside the approved workspace.

## 1. Recover the baseline

Read project instructions, then locate available queries, parameters, extracts and reports. Record paths, versions, cutoff, refresh dates, filters, row grain and lineage. Identify which artifacts share the same extract. Use the local skill versions where available.

| Work | Cursor skills |
|---|---|
| Frame decision hypotheses and identify missing context | `question-driven-data-projects` |
| Verify data fitness and reconcile sources to outputs | `data-profiling`, `reconciliation-analytics` |
| Explore distributions, segments, shifts and relationships | `descriptive-pattern-analysis` |
| Test competing explanations and look for disconfirming evidence | `root-cause-hypothesis-testing` |
| Develop a statistical model only when it changes a decision | `predictive-model-development` |
| Translate the strongest evidence for decision-makers | `analytics-storytelling` |

If a skill is missing, document the gap and continue with its underlying method. If source access is limited, run all feasible checks, prepare the smallest additional read-only query needed and identify exactly what remains untested. Never fill a gap with assumed results.

### Reproduce before extending

- Trace the start and end fields to their source expressions. Determine what creation means and whether paid means first payment, final settlement, payment issue, clearing or another event. Check date truncation, time zone, same-day treatment and calendar versus business days. Reproduce the original calculation exactly.
- Establish keys and cardinality across invoices, installments, applications, payments, lines and holds. Count rows and unique keys before and after joins. Aggregate independently before combining one-to-many sources. Trace representative exceptions to source rows in the secure workspace.
- Reconcile the population from source through each exclusion to the final extract. Include unpaid, partially paid, cancelled, reversed, voided/reissued, credit, zero-value, missing-date and negative-duration cases where present. Distinguish overlapping flags from mutually exclusive exclusion counts. Do not silently delete anomalies.
- Tie invoice counts, amounts by currency, and reported cycle statistics to any existing reports under identical filters. Show expected, observed, delta and explanation. Identify which figures can only be checked for internal consistency. A shared extract cannot independently establish source completeness.
- Flag any discrepancy that could change a reported conclusion immediately. Identify affected pages or visuals and propose a correction separately. Continue unaffected work. Withhold conclusions that depend on unresolved discrepancies.

## 2. Find the explanation

Run three lines of inquiry. Record the initial hypotheses before exploring. Label discoveries made after seeing the data and validate them on another period or population when feasible.

### A. Test the most useful competing explanations

For each installment with a reliable due date and final payment date, calculate these intervals in calendar days.

    creation to payment = (due date - creation date) + (payment date - due date)

The first term measures time remaining at entry. It can be negative. The second measures timing relative to due date. Neither term alone establishes AP effort, fault or avoidable delay. Verify the due date applicable at the time, including revisions, discounts and terms basis. Where only current due dates exist, state the limitation. Never pair an invoice's final payment with an arbitrary installment due date.

**First exhibit to try:** Group obligations by days remaining at entry, separating those already overdue. For late settlements, split days late into days already overdue at entry and additional days overdue after entry. Report counts, dollars by currency and days late. Investigate impossible or unexpected combinations. Show open overdue balances separately as of cutoff. If schedule data is unavailable, explain what the extract alone establishes.

| Business question | Test | What would weaken the explanation? |
|---|---|---|
| Are we getting slower? | Compare creation cohorts with equal observation windows. Separate changes in supplier, terms and invoice mix from changes within comparable groups. | The trend disappears at equal maturity or after standardizing the mix. |
| Is AP the bottleneck? | Trace receipt, entry, validation, holds, approval, eligibility and payment events where available. Compare similar invoices with and without the suspected delay. | Obligations arrived overdue, or most time elapsed after readiness while waiting for a scheduled payment. |
| Is this isolated or widespread? | Rank segments by excess late days, overdue dollars and late rate. Show denominators, share of volume and persistence. | The apparent driver reflects volume alone or one exceptional supplier or period. |
| Would staffing help? | Compare arrivals, completions, queue age and backlog changes alongside available capacity and case complexity. | Queue growth coincides with external approvals, blocked items or payment runs. Invoice counts alone cannot establish a staffing need. |
| Are we paying too early? | Compare actual timing with documented discount windows, terms, policy and payment calendars. | Early payments capture discounts, meet constraints or reflect an intentional policy. |

Use observed event histories only. Resolve overlapping holds and repeated approvals before attributing elapsed time. Show unobserved intervals. Never equate invoice date with receipt or elapsed time with labor hours.

### B. Explore beyond the initial questions

Inspect distributions and tails, including median, P75, P90 and P95 with sample sizes. Compare invoice-weighted and amount-weighted results where relevant. Look for payment-run patterns, cutoff effects, breakpoints, interactions and unusual cohorts. Follow credible leads across source, PO status, business unit, supplier site, project type, terms, amount and holds as fields permit. Avoid personnel rankings based on assignment fields.

Pursue at least one explanation outside the initial list if evidence supports it. Explain what surprised you and whether it survives a second test. If no unexpected pattern holds up, say so.

### C. Try to overturn the strongest finding

- Recalculate using plausible alternative definitions such as first versus final valid payment, creation versus payment cohorts, and with versus without extreme cases. Retain the original baseline alongside each result.
- Compare paid-only results with all eligible creation cohorts. Recent cohorts systematically omit slower unpaid items from paid-only summaries. Use equal follow-up horizons or time-to-payment analysis with open invoices censored at cutoff. Address cancellations separately. If only paid records exist, state that open exposure cannot be inferred.
- Check whether the conclusion reverses within terms or supplier groups, disappears without a dominant supplier, or fails in a later period. Quantify uncertainty and practical size. Guard against small groups and multiple comparisons.
- For each leading claim, record the strongest rival explanation, evidence for and against it, and the observation that would change your mind. Distinguish observed facts, associations, plausible mechanisms and demonstrated effects.

## 3. Decide what to do about it

Rank findings by decision relevance, magnitude, confidence and controllability. For each credible opportunity, identify the likely process owner, a specific intervention, the population it reaches, downside risk and a way to test effectiveness. If ownership is inferred, label it.

For example, if approval delay persists within comparable groups, test a targeted reminder before the due date. Compare with a similar untreated group or a phased rollout. Measure late-payment rate and overdue days, with duplicate payments, lost discounts and control exceptions as guardrails. Define success and the review window before launch.

For cash timing, show eligible amount times feasible days shifted in dollar-days. Divide by days in the observation period for estimated average cash retained. Apply a documented annual rate and day-count basis only to estimate financing value. Keep cash timing, financing value, discounts, penalties and labor savings separate. Show ranges and assumptions. Avoid counting the same benefit twice.

Only build a predictive model if there is a decision point, an actionable lead time and a plausible intervention. For late-payment risk at entry, use only information known at entry. Compare against a simple rule on a later time period and assess how many actionable cases fit actual review capacity. Skip modeling if it adds little and explain why.

## 4. Return a private briefing and evidence

Use the project's existing output conventions or create a separate `analysis/payment-timing/` directory. Keep raw records and sensitive details out of briefing files and version control.

1. **Decision brief** (`briefing.md`, one page). Lead with the most consequential finding, the most credible challenge to it and the recommended response. Include up to three findings. Highlight anything that changes prior conclusions.
2. **Follow-up questions** (`questions.md`). Rank likely questions by consequence. Give a 20-second answer, supporting number and denominator, caveat, evidence pointer and next test. Include the hardest question the data cannot answer and the smallest additional request that would resolve it.
3. **Evidence and reproduction** (`evidence.md` plus runnable scripts, checks and compact supporting tables). Include the reconciliation, metric definitions, hypotheses, negative results, sensitivities and run instructions. Link every briefing claim to a reproducible result. Label unexecuted work clearly.

Use this answer structure when helpful:

> We observed [result] among [population] during [period]. After accounting for [alternative explanation], [what remained]. We can support [conclusion]. To decide [action], we still need [specific evidence].

Finish by summarizing which findings held up, which changed, which claims remain unsupported and what to ask the decision-maker first.
