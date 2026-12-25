# Benchmark reports

Determine what was compared and which outcome matters to this reader. For each decisive result, track its source, version, workload, sample size, unit, statistic, baseline and direction of improvement. Keep these working notes internal.

## Decide what the comparison supports

- Apply stated acceptance thresholds before ranking. If priorities are missing and metrics disagree, state the tradeoff. If results are missing, identify what must be measured. Never present a test plan as results.
- Check comparability of hardware, data, concurrency, configuration, time window and measurement method. If they differ, limit claims to the tested setups. Name any difference that could reverse the choice in the brief.
- Distinguish throughput from single-request latency, median from tail latency, and measured from estimated values. Keep denominators with rates. Report a change from 90% to 93% as 3 percentage points. Calculate relative change against the baseline only when it is nonzero.
- Check repetitions, variability and outliers when available. Avoid claims of statistical significance without supporting analysis. Do not extrapolate totals from a median or infer causality from a comparison alone.
- In the report, give relevant versions, dataset scope, run settings, measurement definitions, reproducible calculations and source locations. Include failed runs and exclusions when material. Explain what missing evidence prevents the reader from verifying.

## Match the conclusion to the decision

Illustrative data only. Both versions processed the same 1,000 requests. Version A missed 4 deadlines and B missed 12. Median processing time fell from 8 to 5 seconds.

With a requirement that missed deadlines must not increase, write in Hebrew:

> כדאי להישאר עם גרסה א׳. מתוך 1,000 בקשות, גרסה ב׳ חרגה מהזמן המותר ב־12 מקרים לעומת 4 בגרסה א׳. זמן העיבוד החציוני ירד מ־8 ל־5 שניות, אבל הצוות קבע שמספר החריגות לא יעלה.

Without that requirement, use a different opening:

> גרסה ב׳ קיצרה את זמן העיבוד החציוני מ־8 ל־5 שניות. באותן 1,000 בקשות מספר החריגות מהזמן המותר עלה מ־4 ל־12. הבחירה תלויה במספר החריגות שהצוות מוכן לקבל.

Use the same reasoning in any language. Never import example numbers or thresholds into a real report.
