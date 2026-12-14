# AI SDLC Impact Assessment Starter Kit

<details open>
<summary><strong>On this page</strong></summary>

- [1. Assessment frame](#1-assessment-frame)
- [2. Comparison](#2-comparison)
- [3. Evidence plan](#3-evidence-plan)
- [4. Guardrails and decision rules](#4-guardrails-and-decision-rules)
- [5. Reporting record](#5-reporting-record)

</details>

Use one copy of this template for one defined AI-enabled use case. Complete it before the assessment begins; keep unknown fields explicit rather than filling them with estimates.

| Mode | Use it when | Output |
|---|---|---|
| **Exploratory assessment** | You need a directional view of what changed after AI use and do not yet have a specific outcome or hypothesis. | Candidate hypotheses and constraints to investigate. It does not prove AI impact or justify scaling by itself. |
| **Outcome-driven assessment** | You need to validate a defined outcome or hypothesis. | Evidence for a decision to scale, adjust, constrain, or stop. |

## 1. Assessment frame

| Field | Record |
|---|---|
| Assessment name |  |
| Assessment mode | Exploratory or outcome-driven. |
| Outcome focus area | Outcome-driven: DevEx, product delivery, or product quality. |
| Primary outcome metric | Outcome-driven: choose one metric from the focus-area guidance and specify its instrument, unit, and definition. Distinguish satisfaction from Developer Experience Index (DXI), estimated focus time from time saved, and a named code-quality attribute from overall quality. |
| Decision to support | Exploratory: what should be investigated next? Outcome-driven: scale, adjust, constrain, stop, or another defined decision. |
| Decision owner |  |
| Team, service, and workflow |  |
| AI intervention | Tool/model, enabled capabilities, autonomy level, context/data access, policy or training changes, and rollout date. |
| Eligible task class | Include:  \\ Exclude:  |
| Assessment window | Baseline start/end:  \\ Intervention start/end:  |
| Window rationale | Starting point: 4–6 weeks of baseline and 6–8 weeks of intervention observation across multiple delivery cycles. Explain adjustments for task volume, release cadence, or delayed outcomes; these defaults do not guarantee confidence. |
| Rollout/adaptation period | Dates, main intervention window start rule, and how adaptation results will be reported separately. Monitor guardrails throughout. |
| Outcome follow-up | Follow-up duration per comparable task/change cohort and final cutoff for defects, rework, or delayed outcomes. |
| Exploratory question | Exploratory mode: What changed after AI use, and what needs further investigation? |
| Outcome to assess | Outcome-driven mode: What should be better if this use case succeeds? Example: Low-risk API changes reach verified production sooner without a higher change-failure rate. |
| Hypothesis to test | Outcome-driven mode: We expect ___ used for ___ tasks to improve ___ because ___. Example: We expect AI assistance for tests on low-risk API changes to reduce lead time because it speeds up test creation. |
| Concurrent changes or known confounders | Staffing, roadmap, process, platform, incident, or release changes. |

## 2. Comparison

| Field | Record |
|---|---|
| Comparison method | Phased rollout, matched team/workflow, or before/after. |
| Comparator or baseline population |  |
| How work will be made comparable | Task class, complexity, risk, service, and other matching rules. |
| Attribution limits | What this design cannot establish. |

## 3. Evidence plan

Use the overview's [12-metric core](../ai-sdlc-impact-framework-overview.md#minimum-metric-set), with two named metrics per area, as the baseline. For outcome-driven assessment, select one primary outcome; reuse a core metric when it fits. Use the [additional-metric rationale](../ai-sdlc-impact-framework-overview.md#additional-metrics-selection-and-rationale) to distinguish required obligations from optional diagnostics. For exploratory assessment, identify candidate outcomes and constraints from the core.

**Distinct metrics planned:** ___ = 12 − N/A core metrics + distinct additions; **core metrics marked N/A:** ___, with workflow reasons. Count each metric once; percentiles and cohort breakdowns do not add metrics. Missing data is unknown, not N/A. Agree any substitutions before comparing results.

Use the overview's [observation and collection plan](../ai-sdlc-impact-framework-overview.md#observation-and-collection-plan). Capture operational events continuously or import existing records daily; review summaries weekly. Collect a short developer pulse every 2–4 weeks, including baseline measurement, or follow the established instrument's cadence. Keep questions and recall periods consistent.

Complete the core rows and add one row per selected addition. Fill selection/applicability as core, conditionally required, or optional; record N/A with its reason where appropriate. Distinguish collection frequency from review frequency.

| Area | Metric and operational definition | Selection / applicability | Source | Owner | Collection cadence | Review cadence |
|---|---|---|---|---|---|---|
| Value and flow | Lead time for a defined change class | Core |  |  |  |  |
| Value and flow | Deployment frequency | Core |  |  |  |  |
| Capacity and people | Percentage of time spent on new capabilities (innovation ratio) | Core |  |  |  |  |
| Capacity and people | Work intensity | Core |  |  |  |  |
| Reliability and change health | Change failure rate | Core |  |  |  |  |
| Reliability and change health | Escaped defects | Core |  |  |  |  |
| Security and governance | Security and privacy events | Core |  |  |  |  |
| Security and governance | Required approval coverage | Core |  |  |  |  |
| Economics | Incremental AI cost | Core |  |  |  |  |
| Economics | Cost per verified outcome | Core |  |  |  |  |
| Exposure and diagnosis | AI effective exposure | Core |  |  |  |  |
| Exposure and diagnosis | CI/test feedback time | Core |  |  |  |  |

For each selected metric, record its operational definition, unit, numerator and denominator where relevant, time convention, exclusions, treatment of unfinished work, and known missing data. For additions, state the trigger and decision it supports. Use the [metric reference](../ai-sdlc-metric-reference.md) for collection guidance.

**Survey definitions:** Complete one row per selected survey metric, using the same metric name as the collection log. Keep wording and scoring consistent; record any definition changes before comparing periods.

| Metric | Exact question | Response scale | Scoring and missing-response rules | Recall period |
|---|---|---|---|---|
|  |  |  |  |  |

For each survey round and cohort, record respondent count, invited count, and response rate using the collector's [survey fields](data-collector/README.md#survey-records). Keep these separate from the valid item responses used for scoring.

**Tracking location and owner:** Existing dashboard or spreadsheet: ___; owner: ___. Keep definitions, eligible work classes, and calculations consistent. Retain supporting exports; link records where the selected metric requires it. A dedicated data pipeline is optional.

For a file-based option, use the [data collector template](data-collector/README.md): this assessment plan, one observations CSV, and optional supporting exports.

Use the following log, or equivalent fields in an existing dashboard. Review it weekly; retain measurement dates for metrics collected less frequently.

| Period / measurement dates | Metric | Value | Sample count / denominator | Source or export | Missing data, unfinished work, or concurrent changes |
|---|---|---|---|---|---|
|  |  |  |  |  |  |

## 4. Guardrails and decision rules

Agree these before examining intervention results.

**Planned decision checkpoint(s):** ___; record any extension and its reason.

**Outcome-driven evidence criteria:** Smallest primary-outcome improvement worth acting on: ___. Planned uncertainty estimate: ___. Consider sample volume, baseline variability, comparison quality, and completed follow-up; elapsed weeks alone are insufficient. If uncertainty cannot be estimated reliably, state the limitation and keep conclusions tentative. Zero failures in a small sample do not demonstrate safety.

Use the [recommended guardrails by focus area](../ai-sdlc-impact-framework-overview.md#recommended-guardrails-by-focus-area) together with the shared guardrails. Record each metric's tolerance, action, and owner; missing evidence is unknown, not a pass.

| Condition | Threshold | Resulting action | Decision owner |
|---|---|---|---|
| Outcome-driven: Primary outcome improves and guardrails remain acceptable |  | Scale cautiously |  |
| Exploratory: Directional signals change and guardrails remain acceptable |  | Form a focused hypothesis or outcome-driven assessment; do not scale on this evidence alone |  |
| Outcome-driven: Leading or flow evidence improves but primary outcome does not |  | Diagnose the constraint before scaling |  |
| Evidence is too sparse or uncertain, or required guardrail follow-up is incomplete |  | Insufficient evidence: extend observation or improve the comparison before scaling |  |
| A guardrail regresses beyond tolerance |  | Constrain the use case and retest |  |
| Material security, privacy, compliance, SLO, or reliability breach |  | Stop or roll back the affected use case |  |

## 5. Reporting record

Populate this report from `observations.csv` using the [data collector's aggregation guidance](data-collector/README.md#collect-and-review) and this plan's definitions and decision rules. Complete the 12 core rows, showing N/A reasons or unknown results where needed, and add the selected additional metrics.

| Comparison side | Cohort | Phase | Measurement dates |
|---|---|---|---|
| Reference |  |  |  |
| Assessed |  |  |  |

- **Over time:** reference = baseline; assessed = intervention, for the same cohort.
- **Concurrent:** reference = comparison cohort; assessed = intervention cohort, with matching periods and the shared study phase.

Record any metric-specific measurement window that differs from the dates above alongside its value.

Add rows within the relevant area for each selected addition. Report each metric once; identify its primary-outcome or candidate-signal role in the interpretation.

| Area | Metric (unit) | Reference value | Assessed value | Difference (method) | Guardrail result | Interpretation |
|---|---|---:|---:|---:|---|---|
| Value and flow | Lead time for a defined change class (hours/days) |  |  |  |  |  |
| Value and flow | Deployment frequency (deployments/service/period) |  |  |  |  |  |
| Capacity and people | Percentage of time spent on new capabilities (innovation ratio) (%) |  |  |  |  |  |
| Capacity and people | Work intensity (survey score/% favorable) |  |  |  |  |  |
| Reliability and change health | Change failure rate (%) |  |  |  |  |  |
| Reliability and change health | Escaped defects (count/rate; severity) |  |  |  |  |  |
| Security and governance | Security and privacy events (count; type/severity) |  |  |  |  |  |
| Security and governance | Required approval coverage (%) |  |  |  |  |  |
| Economics | Incremental AI cost (currency/period) |  |  |  |  |  |
| Economics | Cost per verified outcome (currency/outcome) |  |  |  |  |  |
| Exposure and diagnosis | AI effective exposure (%) |  |  |  |  |  |
| Exposure and diagnosis | CI/test feedback time (minutes) |  |  |  |  |  |

**Difference:** label the observed difference as assessed − reference, with units; report rate differences in percentage points. For adjusted estimates, state the method and link supporting values. Leave unavailable or undefined differences blank and explain.

**Guardrail result:** within tolerance, breached, or unknown against section 4's thresholds; use N/A for metrics without a guardrail role. Missing data or incomplete required follow-up is unknown.

**Decision:**
**Confidence and limitations:** Observation/follow-up dates, sample counts/denominators, primary-outcome uncertainty interval where reliable, missing data, unfinished work, work-mix differences, concurrent changes, and attribution limits.
**Next review date:**

---

*Created by [@amm-eng](https://github.com/amm-eng). Released under the [MIT License](../LICENSE).*
