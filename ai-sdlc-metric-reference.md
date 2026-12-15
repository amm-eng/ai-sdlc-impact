# AI SDLC Impact Framework — Metric Reference

<details open>
<summary><strong>On this page</strong></summary>

- [1. How to read the categories](#how-to-read-the-categories)
  - [1.1 Collection labels](#collection-labels)
  - [1.2 Units and reporting](#units-and-reporting)
  - [1.3 Names and aliases](#names-and-aliases)
- [2. Minimum set and use-case selection](#minimum-set-and-use-case-selection)
- [3. AI exposure and task allocation](#ai-exposure-and-task-allocation)
- [4. Delivery flow and review](#delivery-flow-and-review)
- [5. Value, capacity, and developer experience](#value-capacity-and-developer-experience)
- [6. Reliability and change health](#reliability-and-change-health)
- [7. Security, governance, and economics](#security-governance-and-economics)
- [8. Agent context and execution diagnostics](#agent-context-and-execution-diagnostics)
  - [8.1 Context troubleshooting](#context-troubleshooting)
- [9. Activity signals that are not impact measures](#activity-signals-that-are-not-impact-measures)
- [10. Collection record for each selected metric](#collection-record-for-each-selected-metric)

</details>

This reference explains the metrics used by the [framework overview](ai-sdlc-impact-framework-overview.md): what each measures, why it matters, its role, units, and how to collect it. Use the overview for study design and decision rules, and this document to implement the measurements.

The unit of analysis is a team, service, initiative, or comparable class of tasks. Metric definitions, denominators, survey questions, and collection rules must stay consistent between the baseline and intervention periods.

<a id="how-to-read-the-categories"></a>

## 1. How to read the categories

| Category | Role in the framework |
|---|---|
| Exposure | Establishes whether, where, and how AI was used. Supports comparison and segmentation. |
| Leading indicator / diagnostic | Shows an early change or explains a mechanism, such as review queues, batch size, or test feedback. |
| Delivery / value outcome | Establishes whether useful delivery, capacity allocation, customer results, or developer effectiveness improved. |
| Guardrail | Checks that improvement stays within agreed quality, reliability, security, human, and economic tolerances. |

A metric can serve more than one role. PR size, for example, diagnoses review pressure and acts as a change-health guardrail. Exposure and leading indicators support an impact claim when joined to outcomes and guardrails.

Name the level of benefit demonstrated: delivery, developer experience, quality/operations, or customer impact. Useful delivery and capacity allocation do not automatically establish customer benefit. Financial conversion is optional; economic guardrails do not replace evidence of value.

<a id="collection-labels"></a>

### 1.1 Collection labels

**System** means automated telemetry or structured records from engineering/business systems. **Survey** means repeated developer feedback. **Hybrid** joins both, or supplements system records with explicit tagging, validation, or a sampled time diary. The collection method is stated per metric below; a system estimate should not be reported as directly observed human effort.

<a id="units-and-reporting"></a>

### 1.2 Units and reporting

Report at least P50 (median) and P75 for durations, sizes, and other distributions; add P85/P90 for tail visibility where needed. P75 is the value at or below which 75% of observations fall. Report rates as numerator/denominator and percentage, and report changes in percentage points separately from relative percentage changes. Specify calendar versus business time, timezone, exclusions, observation window, sample size, and missing data. For unfinished tasks and PRs, report their count and age so that completed-work statistics do not hide a growing backlog.

<a id="names-and-aliases"></a>

### 1.3 Names and aliases

Use the metric names below consistently in assessments. Aliases apply only with matching definitions: pickup time starts at ready-for-review; innovation ratio measures time allocated to new capabilities. Source labels such as cycle time, task completion rate, code rework rate, and test coverage may use different clocks or denominators; keep the framework's scoped lead time, verified acceptance, corrective rework, and change-level test/check coverage distinct.

<a id="minimum-set-and-use-case-selection"></a>

## 2. Minimum set and use-case selection

Use the [overview's minimum set per area](ai-sdlc-impact-framework-overview.md#minimum-metric-set) as the baseline: **11 named metrics**, with one to three per area selected for distinct decision value. Record applicability; N/A needs a workflow reason, while missing data or incomplete follow-up remains unknown. Preserve at least one applicable measure per area through pre-agreed workflow-specific substitutions where necessary.

For outcome-driven assessment, retain the applicable core and use the [outcome-selection guidance](ai-sdlc-impact-framework-overview.md#selecting-outcomes-and-supporting-measures) and [additional-metric rationale](ai-sdlc-impact-framework-overview.md#additional-metrics-selection-and-rationale) to select the primary outcome, guardrails, and additions. DORA's value areas are prompts for the value hypothesis; quality and operational benefits also remain valid primary outcomes. Distinguish required obligations from optional diagnostics; collect each metric once.

Ease of delivery measures workflow experience alongside work intensity; customer-impacting incidents add actual harm beyond change failure rate and escaped defects. Innovation ratio, incremental AI cost, and CI/test feedback time are conditional measures. Retain incremental spend as the source component for core cost per verified outcome. Justify any area exceeding three selected measures with an obligation or distinct decision that existing measures cannot address.

Deployment frequency and change failure rate follow [DORA's throughput and instability definitions](https://dora.dev/guides/dora-metrics/). The framework's scoped lead time uses a broader starting event than DORA's commit-to-production change lead time; keep their clocks distinct.

Select additional measures for the use case: verified task completion rate for committed-work acceptance, onboarding time for onboarding studies, detailed DXI drivers to investigate friction, and agent diagnostics when agents are used. This catalogue lists available measures; it does not require every submetric in every study. Service-health measures apply to production-impacting work, and governance measures follow the approvals and obligations of the workflow.

<a id="ai-exposure-and-task-allocation"></a>

## 3. AI exposure and task allocation

**Vanity-metric risk:** AI exposure and adoption can rise while delivery, quality, or economics worsen. Use these measures to confirm rollout reach and actual use, segment comparisons, and explain results. Claim impact through verified outcomes and agreed guardrails; higher uptake alone does not establish productivity, value, or ROI.

| Metric | Category | What it is / calculation | Why it matters | Units | How to collect |
|---|---|---|---|---|---|
| AI effective exposure | Exposure | Eligible tasks or changes with actual AI use ÷ all eligible tasks or changes. Define eligibility and use before comparison; retain eligible unfinished work. For a PR-only cohort, this can be labelled AI-assisted PR rate using eligible PRs as the denominator. | Confirms the intended intervention occurred and distinguishes availability from use. | % of eligible work; task/change counts | **Hybrid:** join AI telemetry to task/PR identifiers or explicit workflow tags. Report unknown usage; missing logs do not establish zero AI use. Use a short survey where telemetry is incomplete and identify the estimate as self-reported. |
| AI usage by task category | Exposure / diagnostic | Count AI sessions or AI-assisted tasks in each category and divide by the same total unit. Also report exposure within each category where eligible-task totals are available. | Shows whether AI is applied to features, upkeep, review, or another activity; helps explain capacity conversion. | Sessions/tasks by category; % share; category exposure % | **Hybrid:** classify sessions/tasks from telemetry and tracker labels; validate a sample. Use a consistent taxonomy such as features, maintenance, fixes, review/verification, and documentation. Give mixed work a defined primary-category rule and retain unknowns. Session share measures activity mix, not hours or capacity allocation. |
| AI mode and autonomy | Exposure / diagnostic | Distribution of use across chat, completion, and agent modes, and across predefined levels of human approval or independent execution. | Different modes can produce different review, cost, and risk effects. | Counts and % by mode/autonomy level | **System/Hybrid:** tool and agent configuration, traces, approval events, and workflow tags. Record changes in mode/autonomy during a study. |
| Tool availability and active-use rate | Exposure | Available seats/capabilities and active users ÷ eligible users over a defined period. | Identifies rollout reach and incomplete treatment uptake. | Seats; users; % active users | **System:** licence inventory and usage logs. Define daily/weekly activity and deduplicate users across tools; report at aggregate level. |

<a id="delivery-flow-and-review"></a>

## 4. Delivery flow and review

| Metric | Category | What it is / calculation | Why it matters | Units | How to collect |
|---|---|---|---|---|---|
| Complexity-adjusted PR throughput | Leading flow indicator | Sum of complexity-weighted merged PRs/MRs per team capacity and period. Use a documented, consistent weighting method, such as the configured DX TrueThroughput measure. | Indicates reviewed code movement while accounting for changing task/PR structure. | Weighted throughput units per team/week or FTE/week | **System:** source control and engineering-intelligence exports. Record model/version, weighting, bot exclusions, capacity denominator, and task class. It is not a count of verified features. |
| First-pass verified task completion time | Leading indicator; outcome for bounded tasks | Task start to independently verified acceptance on the first attempt, including human validation. | Tests whether AI shortens useful work rather than only generating an initial draft. | Minutes/hours/days; P50/P75 | **Hybrid:** tracker state changes, tests, acceptance/review events. Define first-pass eligibility; report first-pass success rate and time/rework for unsuccessful attempts separately so the successful subset does not hide failures. |
| Verified task completion rate | Supporting delivery outcome | Tasks independently accepted within a pre-defined follow-up window ÷ eligible tasks committed to a defined cohort. Completion may include rework; this is distinct from first-pass success. | Shows whether comparable committed work reaches acceptance, rather than merely being started or marked complete. | Accepted/eligible task counts; % per cohort | **System/Hybrid:** tracker commitments and acceptance evidence. Keep task boundaries, cohort eligibility, acceptance criteria, and follow-up windows consistent. Retain unfinished and failed tasks in the denominator; report cancellations separately and apply only pre-agreed exclusion rules. Report unfinished-work age. |
| Lead time for a defined change class | Delivery outcome | Ready-to-start or committed work to verified operation in production, using one consistently defined starting event. | Measures the full path to delivered software. | Hours/days; P50/P75 plus P85/P90 | **System/Hybrid:** join tracker, PR, build, and deployment records using stable identifiers. Stratify by work class/risk. Specify the start event; do not mix task lead time with commit-to-production lead time. |
| Time to first review (pickup time) | Leading indicator / review capacity | Ready-for-review to the first qualifying human review action. Exclude draft time and automated comments unless separately reported. | Reveals waiting for reviewer attention. | Minutes/hours; P50/P75 | **System:** PR ready-for-review and review/comment events. Define which actions qualify and how repeated draft transitions are handled; report unreviewed PRs and their age. |
| Time spent in code review | Leading indicator / review capacity | Active human time spent examining and reviewing a change, summed across reviewers and review rounds; excludes queue time and author rework. | Measures the human review effort required to absorb output. | Person-minutes/person-hours per PR; P50/P75 | **Hybrid:** instrument review sessions where available, or sample reviewer time diaries/effort surveys and join them to PRs. First-review-to-approval timestamps include waiting and rework; label that interval as elapsed review-cycle time if used as a proxy. It is not a direct measurement of time spent in code review as defined here. |
| Human review participation rate | Review / autonomy diagnostic | Eligible PRs merged in the measurement period with at least one non-author human code-review action (submitted review, code-review comment, or approval) before merge ÷ all eligible PRs merged in that period. | Tracks human participation, including PRs also reviewed by AI; a lower rate alone does not establish less effort or acceptable quality. | %; human-reviewed/eligible merged PR counts | **System/Hybrid:** source-control review/comment/approval events with human/agent attribution. Exclude author and automated actions from human counts; count each PR once. Classify review mode as human only, AI only, both, or no recorded review; use unknown for incomplete records or uncertain attribution. |
| Approval/merge elapsed time | Supporting flow diagnostic | Ready-for-review to approval and/or merge; retain separate endpoints. | Shows delays beyond first reviewer pickup, including revision and final approval queues. | Minutes/hours; P50/P75 | **System:** PR state and approval/merge timestamps. Interpret alongside time to first review and time spent in code review; these intervals are not interchangeable. |
| PR/change batch size | Leading indicator / change-health guardrail | Lines added/deleted, files touched, complexity per change, and changes per release. | Detects growth in review scope and potential verification burden. | LOC/files/complexity units per PR; changes/release; P50/P75 | **System:** diff and release metadata. Define exclusions for generated/vendor code, formatting, and lockfiles; compare the same change classes. |
| Deployment frequency | Delivery throughput outcome | Deployments reaching production per application/service and period. | DORA throughput signal; assess alongside change failure rate and verified delivery/value outcomes. | Deployments/service/day or week | **System:** deployment platform/CD events. Use a consistent deployment unit, deduplicate retries, and exclude nonproduction. Count deployments that reach production even if they subsequently require remediation. |
| Flow efficiency | Delivery outcome | Active work time ÷ total elapsed time for the same task/workflow. | Identifies whether saved coding effort actually reduces waiting and handoffs. | %; supporting active/elapsed hours | **Hybrid:** tracker states supplemented by time diaries or activity instrumentation. An “in progress” state alone does not prove continuous active effort; state the estimation method. |
| CI queue time | Leading diagnostic | Job ready/enqueued to execution start. | Shows whether compute capacity or scheduling absorbs delivery gains. | Minutes; P50/P75 | **System:** CI scheduler/job events. Report by pipeline/job class and distinguish queueing from execution. |
| CI/test feedback time | Leading diagnostic | Commit or pipeline trigger to a trustworthy test/build result available to the developer. | Measures the speed of the verification loop. | Minutes; P50/P75 | **System:** commit, pipeline, and result timestamps. Include queues/retries in end-to-end time; identify flaky or inconclusive results. |
| Automated test and blocking-check coverage | Leading diagnostic / verification guardrail | Changes with applicable automated tests/checks ÷ eligible changes; required failed checks that block progression ÷ required failed checks. | Tests whether verification can absorb increased change volume. | % with checks; % enforced blocking; counts | **System:** CI configurations, branch protections, and check results. Record applicable check types. Change coverage is distinct from line/branch test coverage; state which is measured. |
| Test/build reliability and confidence | Leading diagnostic | Flaky-result rate, time to restore a successful build, and developer confidence that checks detect meaningful failures. | Distinguishes fast feedback from reliable feedback. | Flaky-result %; recovery minutes; survey score/% favorable | **Hybrid:** CI failure/rerun records and repeated confidence survey. Define flakiness and separate developer sentiment from observed test results. |

<a id="value-capacity-and-developer-experience"></a>

## 5. Value, capacity, and developer experience

| Metric | Category | What it is / calculation | Why it matters | Units | How to collect |
|---|---|---|---|---|---|
| Verified feature/initiative velocity | Primary delivery/value outcome | Predefined, customer-usable, acceptance-verified features or initiatives delivered per team capacity and period. | Tests whether code movement becomes useful capability; customer benefit needs separate evidence. | Verified units/team/period or FTE/period | **Hybrid:** tracker acceptance criteria linked to production releases and product-owner verification. Keep unit boundaries stable; do not count PRs or deployments as features. |
| Percentage of time spent on new capabilities (innovation ratio) | Capacity-allocation outcome | Engineering time allocated to new capabilities ÷ total engineering work time, using agreed categories. | Shows allocation to new product work; does not establish saved effort or customer value. Maintenance, security, and workload relief can also be valuable. | % of engineering work time | **Survey/Hybrid:** repeated time-allocation survey or sampled diaries, supported by classified work records. Session counts or issue counts alone do not measure time allocation. |
| Allocation of reclaimed capacity | Capacity outcome | Observed use of reclaimed effort across new capability, maintenance, review, coordination, or reduced workload. | Establishes what happened to reported savings; new features are not the only valuable use. | Hours/week by allocation; % share | **Hybrid:** diaries, allocation survey, and tracker evidence. Support the reclaimed-effort estimate and its actual use or workload relief; separate management plans from observed allocation. Avoid counting the same saved hours more than once. |
| AI time savings | Leading capacity indicator | Estimated effort saved on comparable tasks across affected human roles, including validation and rework, triangulated with task evidence. | Shows potential capacity gains that still need conversion into useful work or reduced load. | Hours/team/week; optionally aggregate hours/FTE/week | **Hybrid:** repeated savings survey/diary and matched task evidence. Include reviewer and corrective effort when relevant. Elapsed-cycle reduction and person-hours saved are different quantities; label savings as estimates and state the method. |
| Product/customer outcome | Primary value outcome | A selected result linked to the initiative: task success, adoption, conversion, latency, support contacts, cost-to-serve, revenue, or risk reduction. | Connects engineering changes to customer/business benefit. | Metric-specific: %, ms, contacts/customer, currency, etc. | **System/Hybrid:** product analytics, service telemetry, CRM, support, finance, or verified customer research. Predefine the population, denominator, lag, and connection to the intervention. |
| Onboarding time to productive contribution | Use-case delivery outcome | New engineer start to an agreed quality-verified contribution milestone, such as the tenth merged PR plus acceptance checks. | Measures a bounded onboarding benefit. | Days/weeks; P50/P75 | **Hybrid:** start-date/onboarding records joined to verified contributions. Control for role, experience, task access, and onboarding changes; PR count alone does not establish productive contribution. |
| Developer Experience Index (DXI) and individual drivers | Experience outcome / diagnostic | The configured Developer Experience Index and its separate driver scores, such as local iteration, documentation, collaboration, or debugging. | Shows effectiveness and identifies sources of friction that delivery telemetry misses. | Instrument-defined index/driver scores; % favorable where applicable | **Survey:** consistent DX instrument and scoring. Preserve question wording, scales, response rate, and cohort; use the provider's definitions rather than inventing a composite score. |
| Developer satisfaction | Experience outcome / human guardrail | A repeated survey item or established satisfaction scale about the developer's experience of work. It is distinct from an overall DXI. | Tests whether the AI-enabled workflow improves developer sentiment without treating it as delivery throughput or financial ROI. | Instrument-defined score or % favorable | **Survey:** use the same question, scale, recall period, and scoring before and after. Report respondent count, response rate, and team aggregates. If already included in the developer-effectiveness pulse, reuse that item rather than collect it twice. |
| Focus time (deep work) | Experience outcome | Estimated time spent in concentrated, uninterrupted work during a defined period. Define the activities and minimum uninterrupted block that qualify before collection. | Tests whether the workflow creates more opportunity for focused work; hours alone do not establish valuable output or AI-attributable time savings. | Estimated hours/respondent/week; P50/P75 | **Survey/Hybrid:** a repeated time-estimate question or sampled diary with a consistent recall period and focus-block definition. Report response count/rate and team aggregates. Calendar availability, editor activity, and tracker states alone do not prove deep work. |
| Ease of release | Experience diagnostic | The specific survey item/driver about the experience of releasing software, using its existing definition. | Identifies release-specific friction. | Instrument-defined score or % favorable | **Survey:** retain the existing ease-of-release question and scale. Report separately from the overall DXI and from ease of delivery. |
| Ease of delivery | Experience outcome | Separate survey item assessing how easy it is to deliver software through the overall workflow. | Captures end-to-end delivery experience. | Instrument-defined score or % favorable | **Survey:** repeat the same item and scale; report response count/rate. Preserve the distinction from ease of release and DXI. |
| Developer effectiveness, valuable work, and satisfaction | Experience outcome / human guardrail | Separate repeated survey items or a validated scale on effectiveness, flow, valuable work, and satisfaction. | Checks whether delivery gains also improve the experience and usefulness of work. | Scores or % favorable by item/validated factor | **Survey:** short repeated pulse or established instrument. Keep each construct identifiable and report aggregate results alongside operational evidence. |
| Work intensity | Human sustainability guardrail | A separate repeated developer survey item on workload pressure and pace, including review/verification demands. | Checks whether gains depend on unsustainable human effort. | Instrument-defined score or % favorable | **Survey:** keep the question, scale, recall period, and scoring consistent. Report participation and valid response counts; protect anonymity and report team aggregates. |
| Friction and burnout | Human sustainability guardrail | Separate repeated feedback on delivery obstacles and exhaustion. | Detects hidden human cost alongside the work-intensity measure. | Scores/% responses by item; optional sampled effort hours | **Survey/Hybrid:** consistent pulse, sampled diaries, and structured retrospective themes. Protect anonymity and report team aggregates. |

<a id="reliability-and-change-health"></a>

## 6. Reliability and change health

| Metric | Category | What it is / calculation | Why it matters | Units | How to collect |
|---|---|---|---|---|---|
| Change failure rate | Quality outcome / reliability guardrail | Production deployments requiring immediate intervention because of a failure (e.g., rollback, hotfix, or urgent remediation) ÷ all production deployments. | DORA instability signal; checks whether increased delivery produces more deployments requiring urgent correction. | %; failed/total deployment counts | **System/Hybrid:** join deployments to incidents/remediation records and validate cause links. Count each failed deployment once; keep the deployment unit consistent with deployment frequency and define the follow-up window and immediate-intervention criteria. |
| Mean time to detection (MTTD) | Operational outcome / detection diagnostic | Mean elapsed time from actual incident start to first identification of that incident by an AI agent or human, across eligible incidents. | Tests whether AI-assisted detection reduces the delay before incidents are identified. | Minutes/hours; mean, P50/P75 | **System/Hybrid:** join telemetry-derived incident onset to identification events in agent traces or human incident records. Record detector type and distinguish identification from later acknowledgement. Use ticket creation only when it represents first identification; report incidents with missing timestamps separately. |
| Failed deployment recovery time | Recoverability guardrail | Production deployment failure start to verified restoration, for failures caused by a deployment. | Measures recovery duration for failed changes. | Minutes/hours; P50/P75 | **System/Hybrid:** failure and restoration events linked to deployments. Use one documented failure-start event consistently; label any detection-time proxy. Keep clock endpoints fixed and distinguish this deployment-related population from broader incident MTTR. |
| Incident recovery time / MTTR | Supporting recoverability guardrail | Defined incident start to service restoration for the selected incident population. | Shows operational recovery beyond deployment-caused failures. | Minutes/hours; mean if labeled MTTR, plus P50/P75 | **System/Hybrid:** incident platform and telemetry. State which incident types are included and keep the cohort consistent. |
| Rollback frequency and success | Recoverability guardrail | Rollbacks per change/period and successful restorations ÷ attempted rollbacks. | Tests whether changes can be reversed safely and promptly. | Counts; % of changes; success % | **System/Hybrid:** release/rollback events confirmed against service health. A completed rollback job does not alone prove restoration. |
| SLO attainment | Service-health guardrail | Observed service-level indicator compared with its objective for the affected service and defined window. | Checks customer-facing reliability, including failures absent from deployment records. | SLI % or its defined unit, against the SLO | **System:** observability/SLO platform. Use the service's existing indicator, objective, denominator, and window. Do not mix indicator performance with the percentage of objectives met. |
| Error-budget consumption | Service-health guardrail | Bad events or bad time used against the allowed budget for the same SLO and window. | Checks whether delivery consumes an unacceptable share of the service's reliability budget. | Budget consumed/remaining % | **System:** observability/SLO platform. Retain used/allowed budget components and the existing calculation; keep the service, indicator, and window consistent. |
| Customer-impacting incidents | Service-health outcome / guardrail | Incidents affecting customers, grouped by severity and affected service, with actual customer-impact duration and affected users where available. | Detects aggregate customer harm, including non-change incidents, even when per-change failure rates are stable. | Incidents/period by severity; impact duration/users where available | **System/Hybrid:** incident system and telemetry with validated severity/customer-impact tags. Define customer impact and follow-up; report missing impact data and changes in classification. Recovery time is not a substitute for customer-impact duration. |
| Rework, reopened tasks, and reverts | Change-health guardrail | Accepted work requiring corrective effort; reopened tasks ÷ accepted tasks; reverted changes ÷ merged/deployed changes. | Detects apparent completion that creates downstream work. | Hours/% reworked; reopen %; revert % | **Hybrid:** tracker, PR, and incident links with cause tags. Define the follow-up window; distinguish corrective work from planned evolution. |
| Escaped defects | Change-health guardrail | Defects discovered after acceptance/release, linked to the studied work where possible. | Measures verification misses. | Counts by severity; defects/verified task or release | **Hybrid:** defect tracker, support, and incident records joined to changes. Define “escaped,” attribution window, and denominator. |
| Review revision rounds | Leading diagnostic / change-health guardrail | Review-and-author-revision cycles required before acceptance. | Shows iteration burden and possible specification/quality gaps. | Rounds/PR; P50/P75 | **System/Hybrid:** review and revision events with a fixed round definition. Comment count is not equivalent to revision rounds. |
| Change confidence score | Change-health / human guardrail | Developers' confidence that changing or releasing software will not cause production failures. Report the survey score or favorable responses ÷ valid responses. | Detects concerns about safely making changes. | Instrument-defined score or % favorable | **Survey:** repeat the same change-confidence question and scale. Compare with change failures and review evidence. |
| Developer perceived software quality | Change-health / human guardrail | Developers' assessment of the software's current quality, using a fixed question and specified quality attributes. Report the survey score or favorable responses ÷ valid responses. | Flags perceived quality deterioration alongside defect and reliability evidence. | Instrument-defined score or % favorable | **Survey:** repeat a separate quality question and scale. Compare with defects and reliability; report independently of change confidence. |
| Code maintainability | Quality outcome / diagnostic / guardrail | Perceived ease of understanding and evolving code; optional documented static-analysis measures alongside it. | Checks whether output volume creates maintenance burden. | Survey score/% favorable; tool-defined complexity measures | **Survey/Hybrid:** stable maintainability item plus configured analysis exports if used. Keep perceived maintainability, static complexity, and change confidence score separate. |
| Code quality (specified measure) | Quality outcome / diagnostic / guardrail | A pre-defined measure of a named code-quality attribute, such as perceived correctness or readability, or a configured static-analysis finding rate. Specify the attribute, scope, and scoring; there is no universal code-quality score. | Tests the quality hypothesis without treating sentiment or a tool score as proof of overall product quality. | Survey score/% favorable or tool-defined rate/unit | **Survey/Hybrid:** reuse an existing quality question or analysis export where it matches the hypothesis. Keep wording, tool/version, severity rules, exclusions, and denominator consistent. Label survey results as perceived quality and retain baseline defect/reliability evidence. |

<a id="security-governance-and-economics"></a>

## 7. Security, governance, and economics

| Metric | Category | What it is / calculation | Why it matters | Units | How to collect |
|---|---|---|---|---|---|
| Security and privacy events | Security/privacy guardrail | New confirmed critical/high vulnerabilities, data exposures, permission violations, or other security/privacy policy events. | Checks whether AI use introduces unacceptable risk. | Counts by type/severity | **System/Hybrid:** security scans and incident records, validated by security review. For agents, include context-access and injection/exfiltration evidence from IAM/DLP and agent/tool logs. Report correctly blocked requests separately from confirmed violations. |
| Required approval coverage | Governance guardrail | Changes with all required approvals ÷ changes requiring approval. Applies only where the workflow requires approvals. | Checks that faster delivery preserves required review and authorization. | Coverage %; missing-approval count | **System:** source-control or change-management approval records. For example, 19 approved changes out of 20 requiring approval = 95%. |
| Incremental AI cost | Economic guardrail / ROI input | Additional AI licences, usage, context services, and infrastructure cost compared with baseline. | Establishes the investment needed to achieve the result. | Currency/team/period | **System/Hybrid:** vendor bills, usage logs, and finance records; allocate shared costs consistently. |
| Cost per verified outcome | Resource-efficiency guardrail | Allocated incremental AI cost ÷ verified accepted tasks, releases, or customer outcomes. | Relates AI spend to accepted work; does not establish customer value or financial ROI. | Currency/verified outcome | **Hybrid:** join spend to accepted work; retain the spend and accepted-unit components. Keep outcome units and cost allocation consistent. Include spend on failed attempts and retries. With zero accepted units, the ratio is undefined; report spend and failed/unfinished work. Broader delivery-cost estimates must include relevant human review/rework and be labelled separately from AI-only unit cost. |
| Rework and incident cost | Economic guardrail | Corrective effort and other costs attributable to the studied changes. | Reveals costs transferred downstream. | Hours and currency/period | **Hybrid:** rework/incident records and sampled effort, using agreed cost assumptions. |

Traceability, audit evidence, and licence/IP checks are conditional on workflow obligations; when an obligation applies, its evidence is required. Required approval coverage is a practical framework check, not a named metric prescribed by DORA or DX.

<a id="agent-context-and-execution-diagnostics"></a>

## 8. Agent context and execution diagnostics

When agents are used, select these optional metrics only when they help explain outcomes or human effort. Reuse task-acceptance evidence already collected for delivery metrics.

| Metric | Category | What it is / calculation | Why it matters | Units | How to collect |
|---|---|---|---|---|---|
| First-pass verified success rate | Agent diagnostic / change-health guardrail | Agent tasks independently accepted on the first attempt without corrective rework ÷ attempted agent tasks in a fixed cohort and follow-up window. | Shows whether agent work succeeds without correction. | %; accepted-first-pass/attempted task counts | **Hybrid:** join task/attempt IDs to independent acceptance checks. Define attempt boundaries; retain failed and unfinished tasks in the denominator. Collect only when first attempts are identifiable. |
| Unplanned human intervention rate | Agent diagnostic | Attempted agent tasks requiring unplanned human clarification, correction, or takeover ÷ attempted agent tasks. | Reveals dependence on human assistance. | %; intervened/attempted task counts | **Hybrid:** use a task-level intervention tag and count each task once. Exclude routine review and required approvals; report missing tags. This rate does not measure hours of human effort. |

Reuse **cost per verified outcome** and **security and privacy events** from [security, governance, and economics](#security-governance-and-economics). Detailed token, tool-call, latency, and retry logs are optional troubleshooting evidence when execution cost or performance needs investigation.

<a id="context-troubleshooting"></a>

### 8.1 Context troubleshooting

Inspect affected tasks when outcomes or interventions warrant it. Record concrete causes such as stale or unowned guidance, missing acceptance criteria, conflicting instructions, or incorrect sources, with links to the task and supporting evidence. Use diagnostic notes rather than routine context-coverage scores. Investigate suspected false completion through claimed-completion, acceptance, rejection, and reopening records; reopening alone does not establish a false claim.

<a id="activity-signals-that-are-not-impact-measures"></a>

## 9. Activity signals that are not impact measures

AI-authored-code share, suggestion acceptance, accepted LOC, prompt count, raw PR count, and raw agent-task count may help explain usage or workload. Collect them from the relevant tool/SCM logs as counts or percentages, with explicit denominators. They do not establish useful delivery, quality, or ROI. Licence allocation and raw token/tool counts have the same limitation when used alone.

<a id="collection-record-for-each-selected-metric"></a>

## 10. Collection record for each selected metric

Before comparing results, record the metric owner, operational definition/formula, category, unit, collection source, eligible population, time window, clock conventions, exclusions, missing-data treatment, and baseline/intervention values. For surveys, also record the exact question, scale/scoring, respondent count, response rate, and cohort. For guardrails, agree the tolerance and decision owner before examining results.

Use the [data collector](templates/data-collector/README.md#observation-format) to record measurements in CSV, including collection dates, measurement periods, cohorts, sample counts, survey participation counts/response rates, and sources. Keep metric definitions, exact survey questions, scales/scoring, and decision rules in the [assessment starter kit](templates/ai-sdlc-impact-assessment-starter-kit.md).

Keep definitions versioned. If tooling, classification, or scoring changes, document the break and reprocess comparable periods where possible. Use the starter kit's [reporting record](templates/ai-sdlc-impact-assessment-starter-kit.md#5-reporting-record) to combine metric results with the comparison and guardrail decision.

In the report's interpretation, distinguish measured results, estimated benefits, and projections. Measured survey results describe reported experience; inferred time savings are estimates. State methods and assumptions, and do not treat a measured difference as automatic AI attribution or a projection as an observed success.

---

*Created by [@amm-eng](https://github.com/amm-eng). Released under the [MIT License](LICENSE).*
