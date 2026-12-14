# AI SDLC Impact Framework — Overview

<details open>
<summary><strong>On this page</strong></summary>

- [What this framework is for](#what-this-framework-is-for)
- [Definition of AI SDLC](#definition-of-ai-sdlc)
- [The framework at a glance](#the-framework-at-a-glance)
- [Assessment modes](#assessment-modes)
- [How to apply it](#how-to-apply-it)
  - [Observation and collection plan](#observation-and-collection-plan)
- [Minimum metric set](#minimum-metric-set)
- [Outcome-driven focus areas](#outcome-driven-focus-areas)
  - [Additional metrics: selection and rationale](#additional-metrics-selection-and-rationale)
  - [Recommended guardrails by focus area](#recommended-guardrails-by-focus-area)
- [Decision rules](#decision-rules)
- [Interpretation principles](#interpretation-principles)
- [Reporting template](#reporting-template)
- [Source basis](#source-basis)

</details>

## What this framework is for

This framework evaluates whether an AI-enabled change improves the delivery of valuable software for a **defined team, service, workflow, and task class**. It is designed for team-, service-, or initiative-level decisions—not for ranking individual developers.

Its primary focus begins after the problem or opportunity and solution direction are established. It assesses AI-enabled work from technical solution definition through implementation, delivery, and operation: how software is planned, built, verified, released, and run. It does not assess problem discovery and prioritisation (**why build**) or product/solution ideation and selection (**what to build**). Those earlier stages should establish the intended outcome, task class, and acceptance criteria before an assessment begins.

Product or customer outcomes may still be used as downstream evidence of impact. The framework does not, however, determine whether the underlying problem or chosen solution was the right one.

Its governing rule is:

> Claim a positive AI productivity impact only when a meaningful outcome improves **and** quality, reliability, security, developer experience, and unit economics remain within pre-agreed guardrails.

AI exposure and adoption metrics help confirm rollout reach and actual use, segment cohorts, and explain outcome differences. They become **vanity metrics** when higher active use, AI-authored-code share, token consumption, licence allocation, or raw output is presented as evidence of productivity, value, or ROI without verified outcome improvement and acceptable guardrails. Do not use higher exposure or adoption as a standalone productivity or ROI target.

## Definition of AI SDLC

In this framework, **AI SDLC** means building and delivering software with AI assistance. It includes assistive and agentic capabilities used across software delivery—for example, planning, coding, review, testing, release, and operations—where they affect the delivery of software.

It does not mean the lifecycle for building AI or ML models.

## The framework at a glance

`AI intervention → effective exposure and delivery mechanisms → verified delivery or value outcome → safe, sustainable, economic decision`

| Layer | Question it answers | Evidence to use |
|---|---|---|
| **1. Study frame** | What changed, for whom, and compared with what? | Intervention definition, task class, population, baseline/comparator, observation window, success hypothesis, decision owner. |
| **2. Exposure and mechanisms** | Did the intended AI use occur, and where does work flow or stall? | Effective AI use by task category/mode/autonomy, complexity-adjusted throughput, review capacity (time to first review and time spent in code review), CI queues, batch size, test feedback, developer friction; optional agent first-pass success and unplanned human intervention. |
| **3. Primary outcomes** | Did valuable delivery improve? | Lead time for a defined change class, verified feature velocity, flow efficiency, capacity conversion, product/customer outcome, onboarding, developer effectiveness. |
| **4. Guardrails** | Was the outcome achieved safely and sustainably? | Reliability and recovery, SLOs, code/change health, security/privacy, compliance/provenance, human sustainability, economic safety. |
| **5. Decision** | What should happen next? | Pre-agreed thresholds applied without allowing a speed gain to offset a material safety or human-cost regression. |

## Assessment modes

| Mode | Use it when | What it can support |
|---|---|---|
| **Exploratory assessment** | You need a directional view of what changed after AI use and do not yet have a specific outcome or hypothesis to test. | Identifies signals, bottlenecks, and candidate hypotheses for a later outcome-driven assessment. It does not establish attribution, ROI, or a positive productivity claim on its own. |
| **Outcome-driven assessment** | You need to decide whether a defined AI intervention improved a specified outcome. | Tests a pre-defined hypothesis using a primary outcome, a credible comparison, and pre-agreed guardrails and thresholds. |

Both modes require a defined team, task class, intervention, observation window, exposure measure, and appropriate guardrails. Exploratory assessment may use before/after evidence to guide the next question; it should not alone justify scaling an intervention.

## How to apply it

1. **Choose a mode and define the use case before measuring.** Specify the tool/model or agent, enabled capabilities, task class, context/data access, policy and training changes, rollout date, and accountable decision owners. Outcome-driven assessment also defines the outcome and hypothesis in advance.
2. **Choose a credible comparison.** Prefer a phased rollout or matched teams/workflows. If only before/after data is available, compare similar work in both periods—for example, low-risk API changes of comparable complexity in the same service. Avoid comparing routine maintenance before AI with complex feature development afterward. Record other changes that could explain the result, such as holidays or release freezes, incidents, team size or experience, roadmap priorities, and platform upgrades; adjust for them where possible and explain any remaining attribution limits.
3. **Measure a compact, balanced scorecard.** Start with the 12-metric core below and record applicability. For outcome-driven assessment, select one primary outcome and add only the measures needed for the hypothesis or applicable obligations. For exploratory assessment, use the core to identify candidate outcomes and constraints.
4. **Segment and inspect distributions.** Compare like with like—feature, maintenance, incident, migration, risk, service, and task complexity. For duration, size, and other distribution-based metrics, report at least P50 (median) and P75 (75th percentile), with P85/P90 where additional tail visibility is needed. Report rates and proportions in their appropriate form.
5. **Make an appropriate decision.** In outcome-driven assessment, apply the pre-agreed thresholds at the planned decision checkpoint. In exploratory assessment, turn signals into a focused hypothesis or identify a constraint to address. Do not use a single weighted productivity score. A serious security, privacy, compliance, or reliability regression vetoes a positive productivity claim.

### Observation and collection plan

Agree the windows, collection cadence, and decision checkpoint before collecting intervention results. Record them in the [starter kit](templates/ai-sdlc-impact-assessment-starter-kit.md#3-evidence-plan).

**Observation windows.** Use **4–6 weeks of baseline and 6–8 weeks of intervention observation** as a practical starting point, covering multiple delivery cycles. These are planning defaults proposed by this framework, not validated minimums or a guarantee of confidence. Comparable historical records can provide the baseline. Record rollout/adaptation separately and decide in advance when the main intervention window starts; keep guardrail monitoring active throughout. Extend observation for low task volume, infrequent releases, or delayed defects/customer outcomes. Give comparable cohorts the same follow-up time and record the final follow-up cutoff.

**Collection and review cadence.** Capture operational events continuously where tooling supports it, or import existing records daily. Review weekly summaries of flow, exposure, reliability, and cost. Use a short developer pulse every **2–4 weeks**, including baseline measurement, with consistent questions and recall periods; follow an established instrument's cadence where applicable. Show measurement dates so older survey results are not presented as new weekly observations. Assess impact at pre-agreed checkpoints; act immediately on serious guardrail breaches.

**Simple tracking method.** Use an existing dashboard or a spreadsheet to record the period, metric, value, sample count/denominator, source, and relevant notes. Keep definitions, eligible work classes, and calculations consistent across comparison periods. Retain supporting exports and document missing data, unfinished work, and changes in staffing, workload, or process. Link records only where the selected metric requires it—for example, task-to-production lead time. A dedicated data pipeline is optional. For a file-based option, use the [data collector](templates/data-collector/README.md).

**When evidence is sufficient.** Calendar duration alone cannot establish confidence. For outcome-driven assessments, pre-agree the smallest improvement worth acting on; report sample counts and an appropriate uncertainty interval for the primary outcome. If uncertainty cannot be estimated reliably, state that limitation and keep the conclusion tentative. Sparse samples, wide uncertainty, or incomplete guardrail follow-up warrant an **insufficient-evidence** decision and a planned extension or improved comparison. Zero failures in a small sample do not demonstrate safety, and longer observation cannot repair a weak comparator.

## Minimum metric set

The core contains **12 named metrics: two per area**, for a typical production-delivery assessment. It balances delivery, capacity, human sustainability, quality, security, economics, and evidence of actual AI use. Use the [metric reference](ai-sdlc-metric-reference.md) for definitions and collection rules.

| Area | Core metrics | Why they belong in the core |
|---|---|---|
| **Value and flow** | 1. **Lead time for a defined change class**<br>2. **Deployment frequency** | 1. Measures the full path to production; reveals whether local gains shorten delivery.<br>2. DORA throughput signal: counts deployments reaching production per service and period. |
| **Capacity and people** | 1. **Percentage of time spent on new capabilities (innovation ratio)**<br>2. **Work intensity** | 1. Shows whether engineering time shifts toward new capabilities.<br>2. Checks that gains do not depend on unsustainable workload or verification pressure. |
| **Reliability and change health** | 1. **Change failure rate**<br>2. **Escaped defects** | 1. DORA instability signal: measures the proportion of production deployments requiring immediate intervention.<br>2. Detects verification misses that may not cause an incident or rollback. |
| **Security and governance** | 1. **Security and privacy events**<br>2. **Required approval coverage** | 1. Checks for confirmed harm or policy violations.<br>2. Checks compliance with the workflow's required authorizations. |
| **Economics** | 1. **Incremental AI cost**<br>2. **Cost per verified outcome** | 1. Establishes the additional investment, including usage and infrastructure.<br>2. Relates that investment to accepted work, including spend on unsuccessful attempts. |
| **Exposure and diagnosis** | 1. **AI effective exposure**<br>2. **CI/test feedback time** | 1. Confirms whether eligible work actually used AI; supports comparison, not an impact claim by itself.<br>2. Checks whether the verification loop can keep pace with delivery. |

**DORA alignment:** deployment frequency supplies the core throughput signal; change failure rate supplies the instability signal, following [DORA's software delivery performance definitions](https://dora.dev/guides/dora-metrics/). Assess them together for the same application/service and comparable work; higher deployment frequency alone does not establish more useful delivery. The core's scoped lead time starts at ready-to-start or work commitment, while DORA change lead time starts at a version-control commit; keep these clocks distinct.

Include each applicable core metric in the report at its agreed cadence. **N/A** means the metric is outside the workflow, with a reason recorded in the plan; for example, approval coverage when no approvals are required. Missing data, zero eligible observations, or incomplete follow-up are **unknown or undefined**, not N/A or a pass. Agree any substitutions for a different workflow before examining results.

For outcome-driven assessment, select one primary outcome. If it is in the core, collect it once; otherwise add it. **Planned measures = 12 − N/A core metrics + distinct additions**, including a new primary outcome or agreed substitution. Keep N/A core rows in the report with reasons. Percentiles and cohort breakdowns are summaries of a metric, not additional metrics. Record the total and applicability in the plan.

## Outcome-driven focus areas

Keep the applicable core as the baseline for every focus area. Select one primary outcome for the hypothesis and use the additional-metric rationale below to select supporting measures. Core delivery measures remain required when the primary outcome concerns developer experience or quality.

| Focus area | Possible primary outcome | Additional metrics, when the hypothesis requires them |
|---|---|---|
| **DevEx outcomes** | Developer satisfaction, focus time (deep work), or ease of delivery. | A specific DX driver, such as debugging or documentation friction; valuable-work feedback. |
| **Product delivery outcomes** | Lead time for a defined change class, verified feature/initiative velocity, or percentage of time spent on new capabilities. | Verified task completion rate for committed-work acceptance; onboarding time for onboarding studies. |
| **Product quality outcomes** | Change failure rate, code maintainability, or a specifically defined code-quality measure. | Corrective rework/reopening rate; automated test and blocking-check coverage for verification studies. |

Choose one primary metric from the relevant row; the listed candidates are alternatives, not a requirement to collect them all. Apply these interpretation rules:

- **Developer satisfaction and DXI are distinct.** Satisfaction measures developer sentiment; DXI is an instrument-defined index of developer experience. An existing DXI may be selected as a separate primary metric, using its provider's definition. Do not relabel it as satisfaction.
- **Focus time means time spent in concentrated, uninterrupted work.** Use a consistent survey estimate or sampled diary, define what qualifies as a focus block, and report it as estimated deep-work time. It does not establish time saved by AI or valuable output on its own.
- **Percentage of time spent on new capabilities measures capacity allocation.** A higher share of engineering time spent on new capabilities can support a capacity-conversion hypothesis, but does not establish faster delivery or greater customer value. Retain the baseline delivery and maintenance guardrails.
- **Task completion rate requires verified acceptance.** Use a fixed eligible task cohort and equal follow-up windows; record unfinished, failed, and cancelled tasks explicitly. A tracker status or agent completion claim alone is insufficient.
- **Code quality must name the attribute and measure.** Code maintainability is one quality attribute. A maintainability or quality survey measures perception; a static-analysis measure covers the configured property. Neither establishes overall product quality. Pair it with the baseline defect and reliability evidence.
- **Change failure rate needs enough observed deployments.** Report failed/total deployments and compare similar risk classes over consistent follow-up windows. Zero failures in a small sample does not establish improved quality.

### Additional metrics: selection and rationale

Additional metrics are **required under an explicit obligation** or **selected for a specific assessment question**. Record the trigger, decision supported, and collection source in the plan. Select individual measures from catalogue entries that contain multiple items; report each separately. Use core measurements again when they already answer the question.

**Required when the condition applies:**

| Measure | Condition | Why it is required |
|---|---|---|
| SLO attainment | The affected production service has an applicable SLO. | Checks service health beyond failures attributed to changes. |
| Error-budget consumption | The affected service uses an error budget. | Checks whether improved delivery consumes an unacceptable share of the reliability budget. |
| Incident recovery time / MTTR | Production incidents occur in the assessment scope, or a recovery objective applies. | Checks the duration of disruption and the ability to restore service. |

Existing security, audit, traceability, provenance, and licence/IP obligations also apply. Record the required checks individually; their evidence requirements are not optional diagnostics.

**Select when the assessment question requires it:**

| Additional metric | Collect when… | What it adds beyond the core |
|---|---|---|
| Verified task completion rate | The hypothesis concerns whether committed work reaches independent acceptance. | Measures accepted/eligible tasks and retains failed or unfinished work; deployment frequency measures release volume. |
| Verified feature/initiative velocity | The hypothesis concerns delivering more customer-usable capabilities. | Measures accepted capability volume; task completion rate measures a proportion. |
| Product/customer outcome | The hypothesis concerns customer or business benefit. | Tests whether engineering changes affect the intended downstream result. |
| Ease of delivery | The hypothesis concerns friction across the delivery workflow. | Measures perceived workflow ease separately from workload intensity. |
| Developer satisfaction | The hypothesis concerns developer sentiment. | Measures satisfaction separately from capacity allocation and sustainable workload. |
| Allocation of reclaimed capacity | The assessment claims that saved effort was redirected. | Shows where saved effort went; a higher innovation ratio alone does not establish reclaimed capacity. |
| Human review participation rate | AI or agents take part in code review. | Shows how often humans participate, including PRs also reviewed by AI. |
| Time spent in code review | The hypothesis concerns human review effort. | Measures effort; participation rate records whether a human reviewed at all. |
| Time to first review (pickup time) | Review waiting may explain delivery delays. | Locates the initial reviewer queue within overall lead time. |
| CI queue time | Test feedback is slow and compute scheduling may be the cause. | Separates waiting for execution from the overall verification loop. |
| Mean time to detection (MTTD) | AI affects monitoring or incident identification. | Measures incident start to first human/agent identification, separately from recovery. |
| Customer-impacting incidents | The assessment affects production operations or customer reliability. | Records severity and customer harm beyond change failure rate and defect counts. |
| Change confidence score | The hypothesis concerns confidence in safely changing or releasing software. | Captures developer concerns before failures are observed. |
| Code maintainability | The hypothesis concerns understanding and evolving the code. | Detects maintenance burden that delivery and defect counts may miss. |
| First-pass verified success rate | Agent work is evaluated for acceptance without corrective rework. | Separates initial success from eventual task completion; requires identifiable first attempts. |
| Unplanned human intervention rate | The hypothesis concerns agent dependence on human assistance. | Captures clarification, correction, or takeover; routine review and approvals remain excluded. |

For review assessments, compare similar work/risk, link PRs to deployments/incidents, and interpret participation alongside human effort, quality results, and required approvals. For detection assessments, compare similar service/severity groups and interpret MTTD alongside recovery and customer impact. Reduced participation or faster detection alone does not establish improved productivity or safety.

Other catalogue metrics follow the same rule: add them to test the primary hypothesis, explain a demonstrated constraint, or monitor an applicable risk. For example, complexity-adjusted PR throughput diagnoses code flow, onboarding time tests onboarding, and named test/check coverage measures test verification safeguards. Detailed context, token, and tool-call records remain troubleshooting evidence.

### Recommended guardrails by focus area

Use the core guardrails and any applicable additions to check for costs transferred to another part of delivery. Agree a tolerance and an action for each guardrail before examining intervention results. The recommendations below emphasise particular risks; collect each measure once.

| Focus area | Guardrail metrics to emphasise | What they protect |
|---|---|---|
| **DevEx outcomes** | Core lead time, escaped defects, and work intensity. Add a named corrective-work measure when the hypothesis requires it. | An easier developer experience should not conceal slower delivery, poorer output, or increased workload. |
| **Product delivery outcomes** | Core change failure rate, escaped defects, and work intensity. Add change confidence score when the hypothesis requires it. | Faster delivery or greater allocation to innovation should not create failures, deferred corrective work, or unsustainable verification pressure. |
| **Product quality outcomes** | Core lead time and work intensity. Add ease of delivery when workflow friction is part of the hypothesis. | Quality improvements should not rely on unacceptable delivery delays, friction, or workload. |

**Shared across all focus areas:** applicable core security, approval, and economic measures, plus the conditionally required service-health measures and existing obligations above. Agree economic and service-health tolerances before comparing results.

A metric can be a primary outcome in one assessment and a guardrail in another; collect it once. Use the same task class, denominators, survey wording, and observation rules across comparison periods. Separate escaped defects by severity and use a consistent follow-up window. Missing guardrail evidence is unknown, not a pass.

If an outcome improves while a guardrail exceeds its tolerance, constrain the use case and investigate before scaling. A material security, privacy, compliance, SLO, or reliability breach retains the framework's stop/rollback rule. Use baseline review and CI evidence to diagnose constraints; expand the diagnostics only where the hypothesis or results require it.

## Decision rules

| Evidence pattern | Framework decision |
|---|---|
| Primary delivery/value outcome improves; guardrails are stable or better; unit economics are acceptable | **Scale cautiously**, validate across task types and teams, and keep monitoring lagging risks. |
| Leading indicators improve, but the primary outcome is flat | **Diagnose before scaling.** Gains may be trapped in review, CI/CD, requirements, meetings, or maintenance. |
| Speed or throughput improves while reliability, code health, security, or developer experience worsens | **Do not claim productivity.** Constrain scope/autonomy, improve verification/context/rollback, and retest. |
| AI adoption or AI-authored-code share rises without verified outcome movement | **No impact established.** Treat this as enablement data, not ROI. |
| Evidence is too sparse or uncertain, or required guardrail follow-up is incomplete | **Insufficient evidence.** Extend observation or improve the comparison before scaling. |
| A material security, privacy, compliance, SLO, or reliability breach occurs | **Stop or roll back the affected use case** until safeguards and human review are corrected. |

## Interpretation principles

- **Impact is not activity.** Higher usage, accepted LOC, prompts, tokens, or PR counts can coexist with poorer customer value, reliability, or developer experience.
- **The system is the unit of improvement.** A coding gain is not a delivery gain if it creates a review, CI, testing, operational, or coordination bottleneck downstream.
- **Context is a moderator for agentic work.** Clear, actionable, current, efficient, and secure context can explain outcome differences; it is not a productivity score on its own.
- **Correlation is not attribution.** Observational pre/post evidence should state its limits and never assume that AI alone caused a change.
- **Avoid individual surveillance.** Use aggregate team/service data and protect psychological safety.

## Reporting template

Use the starter kit's [reporting record](templates/ai-sdlc-impact-assessment-starter-kit.md#5-reporting-record) as the single reporting template. Populate it from the [data collector](templates/data-collector/README.md), using the assessment plan's definitions and decision rules. The collector stores observations; the report interprets them and records the decision.

Report each selected metric separately, identify the compared cohorts and dates, and distinguish observed differences from adjusted estimates. The template supports both the same cohort over time and different cohorts during the same period. Show actual guardrail results against agreed tolerances; missing evidence is unknown.

Report confidence limits and caveats: sample size, missing data, work-mix changes, concurrent platform/process changes, and whether the evidence is observational rather than causal. Do not sum unlike measures into a synthetic “AI productivity score.”

For definitions of each metric, why it matters, its category and units, and how to collect it from system or survey data, use the [metric reference](ai-sdlc-metric-reference.md).

## Source basis

The framework draws on these key sources:

- [DORA — Impact of Generative AI in Software Development (2025)](https://dora.dev/ai/gen-ai-report/).
- [DORA — State of AI-assisted Software Development (2025)](https://dora.dev/research/2025/dora-report/).
- [DORA — Software delivery performance metrics](https://dora.dev/guides/dora-metrics/).
- [DX — State of AI Impact in Engineering: Q2 Report (2026)](https://getdx.com/report/state-of-ai-impact-in-engineering-q2-report/).
- [DX — State of AI Impact in Engineering: Q3 Report (2026)](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/).
- [CAFE(S): Your Agent Is Only As Good As Its Context](https://queue.acm.org/doi/10.1145/3847288).

The framework draws on the baseline sources listed above and was informed and iterated through production observations across multiple DevOps cloud-native teams and one team application to assess AI impact.

---

*Created by [@amm-eng](https://github.com/amm-eng). Released under the [MIT License](LICENSE).*
