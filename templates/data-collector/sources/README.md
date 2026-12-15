# Supporting exports

<details open>
<summary><strong>On this page</strong></summary>

- [1. Export naming](#export-naming)
- [2. Evidence links](#evidence-links)

</details>

Optional: retain existing exports needed to reproduce metrics, preserving source values and field names.

<a id="export-naming"></a>

## 1. Export naming

Name files by source, measurement period, and extraction date:

```text
tracker_2026-10-19_2026-10-25_exported-2026-10-26.csv
```

<a id="evidence-links"></a>

## 2. Evidence links

Reference them as `sources/<filename>` in `observations.csv`. Record filters and calculation rules in `assessment.md`. Keep later extractions under new filenames.

Use an existing report link when it already preserves the evidence. No new raw-data format or integration is required.
