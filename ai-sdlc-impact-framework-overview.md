# AI SDLC Impact Framework — Overview

<details open>
<summary><strong>On this page</strong></summary>

- [1. What this framework is for](#what-this-framework-is-for)
- [2. Definition of AI SDLC](#definition-of-ai-sdlc)
- [3. The framework at a glance](#the-framework-at-a-glance)
- [4. Assessment modes](#assessment-modes)
  - [4.1 Exploratory assessment](#exploratory-assessment)
  - [4.2 Outcome-driven assessment](#outcome-driven-assessment)
- [5. How to apply it](#how-to-apply-it)
  - [5.1 Observation and collection plan](#observation-and-collection-plan)
    - [5.1.1 Observation windows](#observation-windows)
    - [5.1.2 Collection and review cadence](#collection-and-review-cadence)
    - [5.1.3 Simple tracking method](#simple-tracking-method)
    - [5.1.4 When evidence is sufficient](#when-evidence-is-sufficient)
- [6. Minimum metric set](#minimum-metric-set)
- [7. DORA value areas and evidence](#dora-value-areas-and-evidence)
- [8. Selecting outcomes and supporting measures](#selecting-outcomes-and-supporting-measures)
  - [8.1 Additional metrics: selection and rationale](#additional-metrics-selection-and-rationale)
  - [8.2 Guardrail selection](#guardrail-selection)
- [9. Decision rules](#decision-rules)
- [10. Interpretation principles](#interpretation-principles)
- [11. Reporting template](#reporting-template)
- [12. Source basis](#source-basis)

</details>

<a id="what-this-framework-is-for"></a>

## 1. What this framework is for

This framework evaluates whether an AI-enabled change improves the delivery of valuable software for a **defined team, service, workflow, and task class**. It is designed for team-, service-, or initiative-level decisions—not for ranking individual developers.

Its primary focus begins after the problem or opportunity and solution direction are established. It assesses AI-enabled work from technical solution definition through implementation, delivery, and operation: how software is planned, built, verified, released, and run. It does not assess problem discovery and prioritisation (**why build**) or product/solution ideation and selection (**what to build**). Those earlier stages should establish the intended outcome, task class, and acceptance criteria before an assessment begins.

Product or customer outcomes may still be used as downstream evidence of impact. The framework does not, however, determine whether the underlying problem or chosen solution was the right one.

Its governing rule is:

> Claim a positive AI impact only when a meaningful outcome improves **and** quality, reliability, security, developer experience, and unit economics remain within pre-agreed guardrails.

The intended benefit may be better delivery, developer experience, quality or operations, or a specified customer result. Identify who benefits, the mechanism, and evidence of realization. Financial conversion is optional; a financial ROI claim requires separate evidence.

AI exposure and adoption metrics help confirm rollout reach and actual use, segment cohorts, and explain outcome differences. They become **vanity metrics** when higher active use, AI-authored-code share, token consumption, licence allocation, or raw output is presented as evidence of productivity, value, or ROI without verified outcome improvement and acceptable guardrails. Do not use higher exposure or adoption as a standalone productivity or ROI target.

<a id="definition-of-ai-sdlc"></a>

## 2. Definition of AI SDLC

In this framework, **AI SDLC** means building and delivering software with AI assistance. It includes assistive and agentic capabilities used across software delivery—for example, planning, coding, review, testing, release, and operations—where they affect the delivery of software.

It does not mean the lifecycle for building AI or ML models.

<a id="the-framework-at-a-glance"></a>

## 3. The framework at a glance

The framework uses five layers to connect a defined AI intervention to a reviewable decision. Start with the study frame, examine actual use and delivery mechanisms, then assess outcomes and guardrails together. Exploratory assessment identifies candidate outcomes; outcome-driven assessment tests one agreed primary outcome.

| Layer | Question it answers | Evidence to use |
|---|---|---|
| **1. Study frame** | What changed, for whom, and compared with what? | Intervention definition, task class, population, beneficiary and value hypothesis, baseline/comparator, observation window, decision owner. |
| **2. Exposure and mechanisms** | Did the intended AI use occur, and where does work flow or stall? | Effective AI use by task category/mode/autonomy, complexity-adjusted throughput, review capacity (time to first review and time spent in code review), CI queues, batch size, test feedback, developer friction; optional agent first-pass success and unplanned human intervention. |
| **3. Primary outcomes** | Did the intended outcome improve? | Scoped lead time, verified feature velocity, developer experience, quality or operational outcomes, capacity realization, product/customer outcome, onboarding. |
| **4. Guardrails** | Was the outcome achieved safely and sustainably? | Reliability and recovery, SLOs, code/change health, security/privacy, compliance/provenance, human sustainability, economic safety. |
| **5. Decision** | What should happen next? | Pre-agreed thresholds applied without allowing a speed gain to offset a material safety or human-cost regression. |

<a id="assessment-modes"></a>

## 4. Assessment modes

| Mode | Use it when | What it can support |
|---|---|---|
| **Exploratory assessment** | You need a directional view of what changed after AI use and do not yet have a specific outcome or hypothesis to test. | Identifies signals, bottlenecks, and candidate hypotheses for a later outcome-driven assessment. It does not establish attribution, ROI, or a positive impact claim on its own. |
| **Outcome-driven assessment** | You need to decide whether a defined AI intervention improved a specified outcome. | Tests a pre-defined hypothesis using a primary outcome, a credible comparison, and pre-agreed guardrails and thresholds. |

Both modes require a defined team, task class, intervention, observation window, exposure measure, and appropriate guardrails. Exploratory assessment may use before/after evidence to guide the next question; it should not alone justify scaling an intervention.

<a id="exploratory-assessment"></a>

### 4.1 Exploratory assessment

Use observed changes to identify the next question; this path supports investigation, not a positive impact claim or scaling decision.

```mermaid
flowchart LR
    Q["Define the question<br/>Who might benefit?"] --> E["Compare evidence<br/>Core signals and guardrails"]
    E --> C["Identify constraints<br/>and candidate hypotheses"]
    C --> N["Choose the next step<br/>Investigate or test a focused hypothesis"]
```

<a id="outcome-driven-assessment"></a>

### 4.2 Outcome-driven assessment

Define the benefit and success criteria before comparison, then decide using sufficient evidence and the agreed guardrails.

```mermaid
flowchart LR
    H["Value hypothesis<br/>Who benefits and how?"] --> O["Primary outcome<br/>What will show improvement?"]
    O --> E["Comparable evidence<br/>Core, selected additions, guardrails"]
    E --> D["Decision<br/>Scale, adjust, constrain, stop, or extend"]
```

<a id="how-to-apply-it"></a>

## 5. How to apply it

1. **Choose a mode and define the use case before measuring.** Specify the tool/model or agent, enabled capabilities, task class, context/data access, policy and training changes, rollout date, and accountable decision owners. Outcome-driven assessment defines the beneficiary, expected benefit, mechanism, realization evidence, and any expected lag in advance. Exploratory assessment records the likely beneficiary and question, then forms a focused value hypothesis at the checkpoint.
2. **Choose a credible comparison.** Prefer a phased rollout or matched teams/workflows. If only before/after data is available, compare similar work in both periods—for example, low-risk API changes of comparable complexity in the same service. Avoid comparing routine maintenance before AI with complex feature development afterward. Record other changes that could explain the result, such as holidays or release freezes, incidents, team size or experience, roadmap priorities, and platform upgrades; adjust for them where possible and explain any remaining attribution limits.
3. **Measure a compact, balanced scorecard.** Start with the minimum set per area below and record applicability. For outcome-driven assessment, select one primary outcome matching the claimed benefit using the [DORA value-area mapping](#dora-value-areas-and-evidence); add only the measures needed for the hypothesis or applicable obligations. For exploratory assessment, use the core to identify candidate outcomes and constraints.
4. **Segment and inspect distributions.** Compare like with like—feature, maintenance, incident, migration, risk, service, and task complexity. For duration, size, and other distribution-based metrics, report at least P50 (median) and P75 (75th percentile), with P85/P90 where additional tail visibility is needed. Report rates and proportions in their appropriate form.
5. **Make an appropriate decision.** In outcome-driven assessment, apply the pre-agreed thresholds at the planned decision checkpoint. In exploratory assessment, turn signals into a focused hypothesis or identify a constraint to address. Do not use a single weighted productivity score. A serious security, privacy, compliance, or reliability regression vetoes a positive impact claim.

<a id="observation-and-collection-plan"></a>

### 5.1 Observation and collection plan

Agree the windows, collection cadence, and decision checkpoint before collecting intervention results. Record them in the [starter kit](templates/ai-sdlc-impact-assessment-starter-kit.md#3-evidence-plan).

<a id="observation-windows"></a>

#### 5.1.1 Observation windows

Use **4–6 weeks of baseline and 6–8 weeks of intervention observation** as a practical starting point, covering multiple delivery cycles. These are planning defaults proposed by this framework, not validated minimums or a guarantee of confidence. Comparable historical records can provide the baseline. Record rollout/adaptation separately and decide in advance when the main intervention window starts; keep guardrail monitoring active throughout. Extend observation for low task volume, infrequent releases, or delayed defects/customer outcomes. Give comparable cohorts the same follow-up time and record the final follow-up cutoff.

<a id="collection-and-review-cadence"></a>

#### 5.1.2 Collection and review cadence

Capture operational events continuously where tooling supports it, or import existing records daily. Review weekly summaries of flow, exposure, reliability, and cost. Use a short developer pulse every **2–4 weeks**, including baseline measurement, with consistent questions and recall periods; follow an established instrument's cadence where applicable. Show measurement dates so older survey results are not presented as new weekly observations. Assess impact at pre-agreed checkpoints; act immediately on serious guardrail breaches.

<a id="simple-tracking-method"></a>

#### 5.1.3 Simple tracking method

Use an existing dashboard or a spreadsheet to record the collection date, measurement period, metric, value, sample count/denominator, source, and relevant notes. Keep definitions, eligible work classes, and calculations consistent across comparison periods. Retain supporting exports and document missing data, unfinished work, and changes in staffing, workload, or process. Link records only where the selected metric requires it—for example, task-to-production lead time. A dedicated data pipeline is optional. For a file-based option, use the [data collector](templates/data-collector/README.md).

<a id="when-evidence-is-sufficient"></a>

#### 5.1.4 When evidence is sufficient

Calendar duration alone cannot establish confidence. For outcome-driven assessments, pre-agree the smallest improvement worth acting on; report sample counts and an appropriate uncertainty interval for the primary outcome. If uncertainty cannot be estimated reliably, state that limitation and keep the conclusion tentative. Sparse samples, wide uncertainty, or incomplete guardrail follow-up warrant an **insufficient-evidence** decision and a planned extension or improved comparison. Zero failures in a small sample do not demonstrate safety, and longer observation cannot repair a weak comparator.

<a id="minimum-metric-set"></a>

## 6. Minimum metric set

The core contains **11 named metrics**, selected for distinct decision value in a typical production-delivery assessment. Each area has **one to three metrics**, rather than a fixed allocation. It covers useful delivery, developer experience, quality and customer harm, security, resource efficiency, and actual AI use. Use the [metric reference](ai-sdlc-metric-reference.md) for definitions and collection rules.

| Area | Core metrics | Why this is the minimum |
|---|---|---|
| **Value and flow** | 1. **Lead time for a defined change class**<br>2. **Deployment frequency** | 1. Tests whether local gains shorten the full path to verified production.<br>2. Supplies the DORA throughput signal. Delivery speed and release volume answer different questions; neither alone establishes customer value. |
| **Capacity and people** | 1. **Ease of delivery**<br>2. **Work intensity** | 1. Measures developers' experience of the whole workflow, including downstream friction.<br>2. Checks whether delivery depends on unsustainable workload. Workflow ease and workload pressure can move differently. |
| **Reliability and change health** | 1. **Change failure rate**<br>2. **Escaped defects**<br>3. **Customer-impacting incidents** | 1. Supplies the DORA instability signal for deployments requiring immediate intervention.<br>2. Detects verification misses beyond urgent deployment failures.<br>3. Captures actual customer harm, including non-change incidents. The rate, verification misses, and customer burden are distinct. |
| **Security and governance** | 1. **Security and privacy events**<br>2. **Required approval coverage** | 1. Detects confirmed harm or policy violations.<br>2. Checks required authorization even when no harm has yet been observed. Compliance and observed events are complementary. |
| **Economics** | **Cost per verified outcome** | Relates incremental AI spend, including unsuccessful attempts, to accepted work. Retain total spend as its source component; add a separate spend metric only when a budget decision requires it. |
| **Exposure and diagnosis** | **AI effective exposure** | Establishes whether eligible work actually used AI. Specific bottleneck diagnostics depend on the hypothesis; higher exposure alone is not impact. |

Apply these rules:

- **Select for a decision.** Add measures for the hypothesis or required obligations. Innovation ratio measures allocation; reinvestment needs evidence of use. CI feedback is a diagnostic. Aim for 1–3 measures per area; above three, explain the obligation or distinct decision and why existing measures are insufficient.
- **Keep DORA signals together.** Compare deployment frequency and change failure rate for the same service and comparable work, using [DORA definitions](https://dora.dev/guides/dora-metrics/). More deployments alone do not establish value. Scoped lead time starts at work commitment/ready-to-start; DORA change lead time starts at a version-control commit.
- **Show customer harm.** Include failed/total deployments and incident severity, with actual impact duration/users where available. Stable failure rates can hide rising failure counts; recovery time alone does not establish customer downtime.
- **Keep missing evidence explicit.** N/A requires a workflow reason; retain the row. Missing data, no eligible observations, or incomplete follow-up are unknown/undefined, not a pass. Report applicable core metrics at the agreed cadence; pre-agree substitutions and retain at least one applicable measure per area.
- **Count each metric once.** Reuse a core primary outcome; otherwise add it. Percentiles and severity/cohort breakdowns do not add metrics. Record the total and applicability in the plan.

**Planned measures = 11 − N/A core metrics + distinct additions**, including a new primary outcome or agreed substitution.

<a id="dora-value-areas-and-evidence"></a>

## 7. DORA value areas and evidence

DORA's five value areas describe possible benefits. This framework's six measurement areas organize outcomes, guardrails, and exposure evidence; one measurement can support several value areas. The core covers delivery, developer experience, customer harm, and AI unit cost. Positive user experience and business growth require selected downstream outcomes.

| DORA value area | Existing measures | What the evidence can establish |
|---|---|---|
| **Productivity** | Core scoped lead time and deployment frequency; conditional verified feature/initiative velocity and allocation of reclaimed capacity. | Delivery performance, useful capability delivered, or realized capacity use. More deployments alone do not establish more valuable output or person-hours saved. |
| **User experience** | Core customer-impacting incidents; conditional product/customer outcomes such as task success, latency, or support contacts. | Customer harm or the selected user benefit. Fewer incidents alone do not establish better engagement or task success. |
| **Developer experience** | Core ease of delivery and work intensity; conditional developer satisfaction, focus time, or DXI. | Reported workflow experience and sustainability, or the selected DevEx outcome. These do not establish hours saved by themselves. |
| **Business growth** | Conditional product/customer outcomes such as conversion or revenue. | The specified business result, with appropriate comparison and follow-up. Faster delivery alone does not establish growth. |
| **Cost efficiency** | Core cost per verified outcome; conditional cost-to-serve or an explicitly defined broader cost measure. | Efficiency within the stated cost scope. AI unit spend does not establish total delivery or infrastructure savings; broader claims need the relevant cost components. |

**Match the claim to the outcome.** For outcome-driven assessment, choose one primary outcome that directly measures the intended benefit. Reuse a core metric when it fits; otherwise select an appropriate conditional measure. Record unmeasured benefits as unverified, and keep estimates or projections explicit. Apply the existing comparison and guardrail rules. AI exposure establishes use, not value.

Use these areas as prompts for the value hypothesis, not a required classification. There is no requirement to measure all five in every assessment. Quality and operational improvements are also valid primary outcomes; name the benefit and its measure explicitly. This mapping adds no mandatory metrics to the core.

<a id="selecting-outcomes-and-supporting-measures"></a>

## 8. Selecting outcomes and supporting measures

Choose one primary outcome that tests the value hypothesis, using the mapping above and the [metric reference](ai-sdlc-metric-reference.md). For example, use ease of delivery for workflow friction, verified feature/initiative velocity for accepted capability delivery, or a named quality, MTTD, or recovery measure for that specific benefit. Keep the applicable core, including delivery measures, regardless of the primary outcome. Add supporting measures only for a decision, risk, or obligation.

Apply these interpretation rules:

- **Developer satisfaction and DXI are distinct.** Satisfaction measures developer sentiment; DXI is an instrument-defined index of developer experience. An existing DXI may be selected as a separate primary metric, using its provider's definition. Do not relabel it as satisfaction.
- **Focus time means time spent in concentrated, uninterrupted work.** Use a consistent survey estimate or sampled diary, define what qualifies as a focus block, and report it as estimated deep-work time. It does not establish time saved by AI or valuable output on its own.
- **Percentage of time spent on new capabilities measures capacity allocation.** A higher share can support an allocation hypothesis, but does not establish time saved, faster delivery, or greater customer value. Maintenance, security, and reduced workload can also be valuable uses of capacity. Use allocation of reclaimed capacity when claiming reinvestment, with the baseline delivery and maintenance guardrails.
- **Task completion rate requires verified acceptance.** Use a fixed eligible task cohort and equal follow-up windows; record unfinished, failed, and cancelled tasks explicitly. A tracker status or agent completion claim alone is insufficient.
- **Code quality must name the attribute and measure.** Code maintainability is one quality attribute. A maintainability or quality survey measures perception; a static-analysis measure covers the configured property. Neither establishes overall product quality. Pair it with the baseline defect and reliability evidence.
- **Change failure rate needs enough observed deployments.** Report failed/total deployments and compare similar risk classes over consistent follow-up windows. Zero failures in a small sample does not establish improved quality.

<a id="additional-metrics-selection-and-rationale"></a>

### 8.1 Additional metrics: selection and rationale

Additional metrics are **required under an explicit obligation** or **selected for a specific assessment question**. Record the trigger, decision supported, and collection source in the plan; justify any area exceeding three measures. Select individual measures from catalogue entries that contain multiple items; report each separately. Use core measurements again when they already answer the question.

| Additional metric | Selection | Collect when… | What it adds beyond the core |
|---|---|---|---|
| SLO attainment | Required if applicable | The affected production service has an applicable SLO. | Checks service health beyond failures attributed to changes. |
| Error-budget consumption | Required if applicable | The affected service uses an error budget. | Checks whether improved delivery consumes an unacceptable share of the reliability budget. |
| Incident recovery time / MTTR | Required if applicable | Production incidents occur in the assessment scope, or a recovery objective applies. | Checks the duration of disruption and the ability to restore service. |
| Verified task completion rate | Question-driven | The hypothesis concerns whether committed work reaches independent acceptance. | Measures accepted/eligible tasks and retains failed or unfinished work; deployment frequency measures release volume. |
| Verified feature/initiative velocity | Question-driven | The hypothesis concerns delivering more customer-usable capabilities. | Measures accepted capability volume; task completion rate measures a proportion. |
| Product/customer outcome | Question-driven | The hypothesis concerns customer or business benefit. | Tests whether engineering changes affect the intended downstream result. |
| Developer satisfaction | Question-driven | The hypothesis concerns developer sentiment. | Measures satisfaction separately from capacity allocation and sustainable workload. |
| Percentage of time spent on new capabilities (innovation ratio) | Question-driven | The hypothesis concerns engineering time allocation. | Measures the share assigned to new capabilities; does not establish saved effort or customer benefit. |
| Allocation of reclaimed capacity | Question-driven | The assessment claims that saved effort was redirected. | Shows where saved effort went; a higher innovation ratio alone does not establish reclaimed capacity. |
| Incremental AI cost | Question-driven | A total-spend budget or affordability decision applies beyond unit cost. | Makes overall spend explicit; reuse the spend already collected for cost per verified outcome. |
| Human review participation rate | Question-driven | AI or agents take part in code review. | Shows how often humans participate, including PRs also reviewed by AI. |
| Time spent in code review | Question-driven | The hypothesis concerns human review effort. | Measures effort; participation rate records whether a human reviewed at all. |
| Time to first review (pickup time) | Question-driven | Review waiting may explain delivery delays. | Locates the initial reviewer queue within overall lead time. |
| CI/test feedback time | Question-driven | AI changes coding/testing or the verification loop may constrain delivery. | Measures trigger-to-trustworthy-result time, including queues and retries. |
| CI queue time | Question-driven | Test feedback is slow and compute scheduling may be the cause. | Separates waiting for execution from the overall verification loop. |
| Mean time to detection (MTTD) | Question-driven | AI affects monitoring or incident identification. | Measures incident start to first human/agent identification, separately from recovery. |
| Change confidence score | Question-driven | The hypothesis concerns confidence in safely changing or releasing software. | Captures developer concerns before failures are observed. |
| Code maintainability | Question-driven | The hypothesis concerns understanding and evolving the code. | Detects maintenance burden that delivery and defect counts may miss. |
| First-pass verified success rate | Question-driven | Agent work is evaluated for acceptance without corrective rework. | Separates initial success from eventual task completion; requires identifiable first attempts. |
| Unplanned human intervention rate | Question-driven | The hypothesis concerns agent dependence on human assistance. | Captures clarification, correction, or takeover; routine review and approvals remain excluded. |

Existing security, audit, traceability, provenance, and licence/IP obligations also apply. Record the required checks individually; their evidence requirements are not optional diagnostics.

For review assessments, compare similar work/risk, link PRs to deployments/incidents, and interpret participation alongside human effort, quality results, and required approvals. For detection assessments, compare similar service/severity groups and interpret MTTD alongside recovery and customer impact. Reduced participation or faster detection alone does not establish improved productivity or safety.

Other catalogue metrics follow the same rule: add them to test the primary hypothesis, explain a demonstrated constraint, or monitor an applicable risk. For example, complexity-adjusted PR throughput diagnoses code flow, onboarding time tests onboarding, and named test/check coverage measures test verification safeguards. Detailed context, token, and tool-call records remain troubleshooting evidence.

<a id="guardrail-selection"></a>

### 8.2 Guardrail selection

For every primary outcome, use the applicable core quality, reliability, security, approval, human, and economic measures, plus the conditionally required service-health measures and obligations above. Select further diagnostics for risks in the affected workflow; for example, active review effort or corrective rework when authoring gains may transfer work to others. Agree a tolerance, action, and owner for each guardrail before examining results.

Check for transferred costs: faster delivery should not conceal customer harm or verification pressure; an easier workflow should not conceal slower delivery or deferred defects; better quality or operations should not rely on unacceptable delays or workload. Apply the agreed tolerances across outcomes.

A metric can be a primary outcome in one assessment and a guardrail in another; collect it once. Use the same task class, denominators, survey wording, and observation rules across comparison periods. Separate escaped defects by severity and use a consistent follow-up window. Missing guardrail evidence is unknown, not a pass.

If an outcome improves while a guardrail exceeds its tolerance, constrain the use case and investigate before scaling. A material security, privacy, compliance, SLO, or reliability breach retains the framework's stop/rollback rule. Use baseline review and CI evidence to diagnose constraints; expand the diagnostics only where the hypothesis or results require it.

<a id="decision-rules"></a>

## 9. Decision rules

| Evidence pattern | Framework decision |
|---|---|
| Evidence is sufficient; the primary outcome improves meaningfully; required guardrails are within agreed tolerances | **Scale cautiously**, validate across task types and teams, and keep monitoring lagging risks. |
| Leading indicators improve, but the primary outcome is flat | **Diagnose before scaling.** Gains may be trapped in review, CI/CD, requirements, meetings, or maintenance. |
| Speed or throughput improves while reliability, code health, security, or developer experience breaches tolerance | **Do not claim positive impact.** Constrain scope/autonomy, improve verification/context/rollback, and retest. |
| AI adoption or AI-authored-code share rises without verified outcome movement | **No impact established.** Treat this as enablement data, not ROI. |
| Evidence is too sparse or uncertain, or required guardrail follow-up is incomplete | **Insufficient evidence.** Extend observation or improve the comparison before scaling. |
| A material security, privacy, compliance, SLO, or reliability breach occurs | **Stop or roll back the affected use case** until safeguards and human review are corrected. |

<a id="interpretation-principles"></a>

## 10. Interpretation principles

- **Impact is not activity.** Higher usage, accepted LOC, prompts, tokens, or PR counts can coexist with poorer customer value, reliability, or developer experience.
- **The system is the unit of improvement.** A coding gain is not a delivery gain if it creates a review, CI, testing, operational, or coordination bottleneck downstream.
- **Name the benefit demonstrated.** A delivery, developer-experience, quality, or customer outcome can be valuable without financial conversion. Identify the beneficiary and mechanism; do not infer customer impact from release volume or treat cost per verified outcome as proof of value or ROI.
- **Capacity must be realized.** Estimated effort savings are potential capacity. Claim reinvestment or workload relief through supporting evidence, including verification and corrective burden; do not count the same saved effort repeatedly.
- **Evidence and expectations are different.** Label measured results, estimated benefits, and projections. Survey scores measure reported experience; inferred time savings remain estimates. Measured changes alone do not establish AI causation, and projections cannot satisfy observed-outcome success criteria.
- **Context is a moderator for agentic work.** Clear, actionable, current, efficient, and secure context can explain outcome differences; it is not a productivity score on its own.
- **Correlation is not attribution.** Observational pre/post evidence should state its limits and never assume that AI alone caused a change.
- **Avoid individual surveillance.** Use aggregate team/service data and protect psychological safety.

<a id="reporting-template"></a>

## 11. Reporting template

Use the starter kit's [reporting record](templates/ai-sdlc-impact-assessment-starter-kit.md#5-reporting-record) as the single reporting template. Populate it from the [data collector](templates/data-collector/README.md), using the assessment plan's definitions and decision rules. The collector stores observations; the report interprets them and records the decision.

Report each selected metric separately, identify the compared cohorts and dates, and distinguish measured results, estimated benefits, and projections in the interpretation. State the method for adjusted differences. The template supports both the same cohort over time and different cohorts during the same period. Show actual guardrail results against agreed tolerances; missing evidence is unknown.

Summarize the value demonstrated: beneficiary, improvement, realization evidence, any unverified links, and the decision or next action. Delivery gains do not automatically establish customer impact or financial return.

Report confidence limits and caveats: sample size, missing data, work-mix changes, concurrent platform/process changes, and whether the evidence is observational rather than causal. Do not sum unlike measures into a synthetic “AI productivity score.”

For definitions of each metric, why it matters, its category and units, and how to collect it from system or survey data, use the [metric reference](ai-sdlc-metric-reference.md).

<a id="source-basis"></a>

## 12. Source basis

The framework draws on these key sources:

- [DORA — Impact of Generative AI in Software Development (2025)](https://dora.dev/ai/gen-ai-report/).
- [DORA — State of AI-assisted Software Development (2025)](https://dora.dev/research/2025/dora-report/).
- [DORA — Software delivery performance metrics](https://dora.dev/guides/dora-metrics/).
- [DORA — ROI of AI-assisted Software Development (2026)](https://dora.dev/ai/roi/report/), version 2026.1. Informs value realization, verification burden, and absolute customer harm; its illustrative ROI assumptions are not assessment benchmarks.
- [DX — State of AI Impact in Engineering: Q2 Report (2026)](https://getdx.com/report/state-of-ai-impact-in-engineering-q2-report/).
- [DX — State of AI Impact in Engineering: Q3 Report (2026)](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/).
- [CAFE(S): Your Agent Is Only As Good As Its Context](https://queue.acm.org/doi/10.1145/3847288).

The framework draws on the baseline sources listed above and was informed and iterated through production observations across multiple DevOps cloud-native teams and one team application to assess AI impact.

---

*Created by [@amm-eng](https://github.com/amm-eng). Released under the [MIT License](LICENSE).*
