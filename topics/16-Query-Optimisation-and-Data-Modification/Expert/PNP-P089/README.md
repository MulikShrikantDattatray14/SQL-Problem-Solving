# PNP-P089 — Incremental load with a watermark and lookback

- Primary topic: Query-Optimisation-and-Data-Modification
- Difficulty: Expert (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Incremental load with a watermark and lookback](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/14.%20Data%20Quality%20and%20Deduplication/P089.%20Incremental%20load%20with%20a%20watermark%20and%20lookback.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve nightly incremental load from Orders into TEMP orders_target with identical source columns and primary key plus etl_updated_at, seeded as previous run. Watermark is target MAX(OrderDate), inclusive 21-day lookback, plus all source rows with NULL OrderDate. Insert missing keys, update changed values, leave identical and out-of-batch rows untouched; preserve rerun safety and action counts with all three rows inserted, updated, unchanged in that order, including zero counts. Sample confirms one row per action and older order 4 untouched. Empty or all-NULL target watermark, NULL-safe change comparisons, timestamp conventions and transaction/failure recovery implementation are not explicitly specified; document as unresolved rather than inventing source requirements. Retain separately from A086/A090 (deduplication and record selection, not incremental target loading).
- Expert is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No SQL executed, no data modified, no answer generated or revealed; no new learner solve credited.
