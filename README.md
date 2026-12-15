# AI SDLC Impact Framework

<details open>
<summary><strong>On this page</strong></summary>

- [1. Documents](#documents)
- [2. What this is](#what-this-is)
- [3. What this is not](#what-this-is-not)
- [4. Sources and licence](#sources-and-licence)

</details>

A practical guide for assessing whether AI-enabled software delivery is creating meaningful value while preserving quality, reliability, security, developer experience, and sound economics.

It is intended for team-, service-, and initiative-level decisions. It helps frame an AI intervention, select comparable measures, interpret outcomes alongside guardrails, and decide whether to scale, adjust, or stop a use case.

<a id="documents"></a>

## 1. Documents

- [Framework overview](ai-sdlc-impact-framework-overview.md) — the evaluation model, minimum metric set, decision rules, and reporting guidance.
- [Metric reference](ai-sdlc-metric-reference.md) — definitions, units, calculation guidance, and collection approaches for the measures used by the framework.
- [Assessment starter kit](templates/ai-sdlc-impact-assessment-starter-kit.md) — the assessment plan and reporting template.
- [Data collector](templates/data-collector/README.md) — a simple CSV format, examples, and guidance for collecting and reviewing measurements.

<a id="what-this-is"></a>

## 2. What this is

This is an opinionated guideline for moving AI impact assessment forward. It brings together learnings from published research sources with the author's own observations from applying and refining the approach in production delivery settings.

Follow one assessment path: define the value hypothesis, select a primary outcome, compare evidence and guardrails, then decide what to do next. DORA's value areas help identify the benefit; quality and operational outcomes remain valid targets. Exposure and flow data explain mechanisms, while reliability, security, governance, developer experience, and economics protect the decision.

Start with the [minimum set per area](ai-sdlc-impact-framework-overview.md#minimum-metric-set): 11 core metrics, with one to three per area selected for distinct decision value. Identify who benefits and how the benefit will be demonstrated. Delivery, developer experience, quality/operational, and customer improvements can have value without financial conversion.

<a id="what-this-is-not"></a>

## 3. What this is not

This is not a claim to a new framework, a definitive research result, or an extensively validated methodology. It should not be treated as a universal benchmark, an individual-developer productivity score, or evidence that AI created an outcome without a credible comparison.

Adapt the measures, definitions, thresholds, and comparison approach to the delivery context. Read the cited research sources directly and make the assumptions and limitations of each assessment explicit.

<a id="sources-and-licence"></a>

## 4. Sources and licence

The framework draws on these sources:

- [DORA — ROI of AI-assisted Software Development (2026)](https://dora.dev/ai/roi/report/), version 2026.1. Informs value realization, verification burden, and customer impact; its illustrative ROI assumptions are not assessment benchmarks.
- [DORA — State of AI-assisted Software Development (2025)](https://dora.dev/research/2025/dora-report/).
- [DORA — Impact of Generative AI in Software Development (2025)](https://dora.dev/ai/gen-ai-report/).
- [DORA — Software delivery performance metrics](https://dora.dev/guides/dora-metrics/).
- [DX — State of AI Impact in Engineering: Q2 Report (2026)](https://getdx.com/report/state-of-ai-impact-in-engineering-q2-report/).
- [DX — State of AI Impact in Engineering: Q3 Report (2026)](https://getdx.com/report/state-of-ai-impact-in-engineering-q3-report/).
- [CAFE(S): Your Agent Is Only As Good As Its Context](https://queue.acm.org/doi/10.1145/3847288).

This repository is available under the [MIT License](LICENSE).
