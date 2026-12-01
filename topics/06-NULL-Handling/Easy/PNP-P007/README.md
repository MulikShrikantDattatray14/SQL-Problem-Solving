# PNP-P007 — Discount amount and percentage per product

- Primary topic: NULL-Handling
- Difficulty: Easy (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Previously solved baseline (existing master-index status); archived solved badge and both dialect submissions inspected.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[Discount amount and percentage per product](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/1.%20Intro%20to%20SQL%20and%20Advanced%20Select/P007.%20Discount%20amount%20and%20percentage%20per%20product.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-27.
- CTE returns NULL amount for zero or missing market price. SQLite division by zero yields NULL; SQL Server adaptation protects divisor with NULLIF. Archived PostgreSQL reference uses NULLIF for amount and divisor, explicit NULLS LAST and ProductID tie-breaker. Learner descending sort places NULL last in both saved dialects but omits reference tie-breaker; prompt does not explicitly require it. Numeric rounding is not fixed-width text formatting.
- Original PDF and answer-key files not separately reopened. Static review only; no new learner solve or independent execution credited.
