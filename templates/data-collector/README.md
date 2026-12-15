# AI SDLC assessment data collector

<details open>
<summary><strong>On this page</strong></summary>

- [1. Set up](#set-up)
- [2. Comparison designs](#comparison-designs)
- [3. Cohort and phase](#cohort-and-phase)
  - [3.1 Cohort: which group?](#cohort-which-group)
  - [3.2 Phase: which assessment stage?](#phase-which-assessment-stage)
- [4. Observation format](#observation-format)
- [5. Survey records](#survey-records)
- [6. Collect and review](#collect-and-review)
  - [6.1 Collection workflow](#collection-workflow)
  - [6.2 Updating records](#updating-records)
  - [6.3 Assessment-wide results](#assessment-wide-results)

</details>

Collect metrics manually from existing dashboards, exports, and surveys. Update the CSV in a spreadsheet or text editor.

<a id="set-up"></a>

## 1. Set up

Use one folder per assessment:

```text
<assessment-name>/
  assessment.md       # Completed starter kit and final report
  observations.csv    # Measurements across all periods
  sources/            # Optional supporting exports
```

1. Complete the [starter kit](../ai-sdlc-impact-assessment-starter-kit.md) as `assessment.md`. Define the beneficiary and value hypothesis, use case, metrics, groups, windows, owners, cadence, guardrails, and checkpoint. Start with the [minimum set per area](../../ai-sdlc-impact-framework-overview.md#minimum-metric-set); justify additions taking an area above three measures.
2. Copy the [blank CSV](observations.csv) into the folder. The [fictional examples](observations-example.csv) illustrate the format, not a complete assessment; keep them separate from real data.
3. Use existing report links or retain dated exports in `sources/`; see [export naming](sources/README.md).

Keep completed assessments in the team's working location; this repository holds templates. When copying the starter kit outside the repository, replace its relative framework links with published links.

<a id="comparison-designs"></a>

## 2. Comparison designs

Record the chosen design in `assessment.md`.

| Design | When to use | How to record |
|---|---|---|
| **Concurrent comparison**: different teams/workflows, same period | A comparison group with similar work, complexity, risk, and team conditions is available. AI interventions or exposure differ between groups. | Distinct `cohort` names, matching period dates, and the same study `phase`. |
| **Comparison over time**: same team/workflow, different periods | Track a team's evolution or assess an AI-enabled change against its earlier workflow. Keep definitions and eligible work consistent; record other changes affecting results. | Same `cohort` name across periods. Use `baseline` and `intervention` for before/after assessment. |

A **phased rollout combines both**: track each team's evolution and compare teams receiving the intervention with teams awaiting it during matching periods. Keep cohort names stable and record each team's rollout dates and actual AI exposure.

Either design supports exploratory or outcome-driven assessment. Differences or trends alone do not establish AI causation; use the framework's comparison and evidence rules.

<a id="cohort-and-phase"></a>

## 3. Cohort and phase

<a id="cohort-which-group"></a>

### 3.1 Cohort: which group?

Use on every row, even with one group. Define membership in `assessment.md` by team/service and work class/risk. For example, `api-low-risk` means Team A's low-risk API changes. Keep names and eligibility rules stable. Record intended AI use in the plan and actual exposure as a metric.

<a id="phase-which-assessment-stage"></a>

### 3.2 Phase: which assessment stage?

Use on every row:

| Phase | When to use |
|---|---|
| `baseline` | Agreed pre-change window; the existing workflow may already use AI. |
| `adaptation` | Optional rollout/learning window. Report separately and monitor guardrails. |
| `intervention` | Planned assessment window after any adaptation. |

Set phase dates in the plan. Assign phase from the measurement period; later collection does not change it. Split periods crossing a phase boundary.

Phase labels the shared study window, including for a comparison group that has not received the intervention:

| Cohort | Phase | Period | Workflow |
|---|---|---|---|
| `api-low-risk` | `intervention` | 2026-10-19 to 2026-10-25 | Team A, assessed AI assistance |
| `api-low-risk-comparison` | `intervention` | 2026-10-19 to 2026-10-25 | Team B, existing workflow |

<a id="observation-format"></a>

## 4. Observation format

Keep all periods in one CSV. **One row = one metric/statistic × period × phase × cohort.** Statistics such as P50 and P75 use separate rows but count as one metric in the plan.

| Column | What to enter |
|---|---|
| `collected_on` | Required collection/calculation date, or attempted collection date if unavailable. |
| `period_start`, `period_end` | Measurement window, inclusive. Normally Monday–Sunday for weekly data; retain actual survey/follow-up windows. |
| `phase` | `baseline`, `adaptation`, or `intervention`. |
| `cohort` | Group name defined in the plan. |
| `metric` | Use a stable identifier mapped in `assessment.md` to the reference's metric name and statistic, e.g. `lead_time_p50` or `time_spent_in_code_review_p50` for active review effort. |
| `value` | Numeric result. Blank = unavailable/undefined; explain in `notes`. Measured zero = `0`. |
| `unit` | Consistent unit per metric, e.g. `hours`, `count`, `percent`, `EUR`. |
| `sample_count` | Observations used: measured tasks, valid survey-item responses, or eligible denominator for a count-based proportion. Blank if unknown/inapplicable. |
| `numerator` | Qualifying count for a count-based proportion; otherwise blank. |
| `survey_respondent_count` | Unique people who responded to the survey in this cohort and round. Blank for non-survey metrics or unknown counts. |
| `survey_invited_count` | Eligible people invited to that survey in this cohort and round. Blank for non-survey metrics or unknown counts. |
| `survey_response_rate` | Percentage of invited people who responded. Blank for non-survey metrics or when undefined/unknown. See [survey records](#survey-records). |
| `source` | Export path relative to the assessment folder, or report/dashboard link. Keep filters and calculation rules in the plan. |
| `notes` | Missing data, unfinished work/age, follow-up completeness/cutoff, concurrent changes, or corrections. |

Use `YYYY-MM-DD` dates in the agreed assessment timezone. `collected_on` is separate from the period measured. Use UTF-8 CSV with one header, decimal points, and quoted fields containing commas, quotes, or line breaks. Store `5` with unit `percent` for 5%; omit currency symbols from values. The CSV stores values, with no automatic calculations.

For count-based proportions, `value = 100 × numerator / sample_count` when the denominator is positive. For ratios based on hours, capacity, or cost, retain source components and define the calculation in the plan; `sample_count` remains an observation count.

<a id="survey-records"></a>

## 5. Survey records

For each survey metric, complete the starter kit's **Survey definitions** table in `assessment.md`: exact question, response scale, scoring/missing-response rules, and recall period. Use the same metric identifier in the CSV and map it to the reference name in the plan; `cohort` and the measurement dates identify the group and round.

Fill the three survey fields on each survey observation. `survey_response_rate = 100 × survey_respondent_count / survey_invited_count` when both counts are known and invited count is positive. Use one decimal place. Unknown counts or no invitations leave the rate blank with a reason in `notes`. A verified zero respondents with positive invitations gives a 0% response rate.

`sample_count` counts valid responses used to score the item. It may be lower than survey respondent count when people skip an item. A favorable-response percentage and the survey response rate are different measures.

The fictional CSV survey row uses this definition:

- **Metric:** `ease_of_delivery_favorable`.
- **Question:** “During the past two weeks, how easy was it to deliver software through the overall workflow?”
- **Scale:** 1 = very difficult; 2 = difficult; 3 = neither easy nor difficult; 4 = easy; 5 = very easy.
- **Scoring:** responses 4–5 are favorable; exclude missing/invalid item responses. Recall period: two weeks.

Its result is **80% favorable** (8/10 valid responses), with **83.3% survey response rate** (10/12 invited). Copy the definition into the assessment plan when using the example.

<a id="collect-and-review"></a>

## 6. Collect and review

<a id="collection-workflow"></a>

### 6.1 Collection workflow

1. **Collect at the agreed cadence.** Operational events continuously or imports daily; developer pulses typically every 2–4 weeks.
2. **Record each measurement.** Fill `collected_on`, source, and relevant notes. Record a source extraction date if it differs from collection. Add surveys only for their actual window; show the dated result in later reports without duplicating observations.
3. **Review weekly.** Check coverage, unfinished work, work-mix changes, and guardrails. Act immediately on serious breaches.
4. **Decide at the planned checkpoint.** Populate the starter kit's [reporting record](../ai-sdlc-impact-assessment-starter-kit.md#5-reporting-record) from the CSV: what improved, who benefited, realization evidence, guardrails, uncertainty, and the decision/next action. Label measured results, estimated benefits, and projections. Save the log used for that decision.

<a id="updating-records"></a>

### 6.2 Updating records

Keep one current row per metric/period/phase/cohort. Recollection or recalculation updates `collected_on`; note the previous date and reason, and retain supporting exports. Clerical corrections keep the original collection date and add a correction date/reason in `notes`.

<a id="assessment-wide-results"></a>

### 6.3 Assessment-wide results

Aggregate each comparison side separately:

- Calculate percentiles from underlying observations; do not average weekly percentiles. For means, pool observations or weight period means by valid sample counts over compatible, non-overlapping periods.
- Combine count-based proportions using total numerators/denominators only for compatible, non-overlapping periods or cohorts.
- Recalculate unit cost from total allocated spend and compatible accepted units; do not average weekly unit costs. Keep repeated survey rounds separate; repeated respondents are not additional independent people.
- Apply the metric's rules for unfinished/failed tasks. Report unfinished work alongside completed-task durations; incomplete follow-up leaves guardrails unknown.
- Retain failed/total deployment counts and actual customer-impact evidence for incident records, including severity and duration/users where available. Use notes or supporting exports; recovery time alone does not establish customer downtime.
- Retain spend and accepted-unit components for cost per verified outcome. Record estimates/proxies and their methods in notes. Keep future projections in `assessment.md`, separate from measured observations; they cannot establish observed success.

Claims of reclaimed capacity require supporting evidence of useful allocation or workload relief, including relevant review/rework effort. Use the existing plan, notes, and sources; no additional collector columns are needed.

Use the [framework overview](../../ai-sdlc-impact-framework-overview.md#observation-and-collection-plan) for timing and decisions, and the [metric reference](../../ai-sdlc-metric-reference.md) for definitions.
