# Supporting exports

<details open>
<summary><strong>On this page</strong></summary>

- [Export naming](#export-naming)
- [Evidence links](#evidence-links)

</details>

Optional: retain existing exports needed to reproduce metrics, preserving source values and field names.

## Export naming

Name files by source, measurement period, and extraction date:

```text
tracker_2026-10-19_2026-10-25_exported-2026-10-26.csv
```

## Evidence links

Reference them as `sources/<filename>` in `observations.csv`. Record filters and calculation rules in `assessment.md`. Keep later extractions under new filenames.

Use an existing report link when it already preserves the evidence. No new raw-data format or integration is required.
