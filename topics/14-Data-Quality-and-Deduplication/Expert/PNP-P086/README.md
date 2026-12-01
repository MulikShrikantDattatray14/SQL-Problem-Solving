# PNP-P086 — Reconcile order headers with order lines

- Primary topic: Data-Quality-and-Deduplication
- Difficulty: Expert (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Reconcile order headers with order lines](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/14.%20Data%20Quality%20and%20Deduplication/P086.%20Reconcile%20order%20headers%20with%20order%20lines.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve first-match precedence and all eleven statuses in prescribed order, including zero-count statuses: Lines with NULL OrderID, Lines without header, Header without lines, Header zero or NULL (including negative), Exact match, Discount 5%, Discount 10%, Discount 12%, Discount 15%, Other shortfall, Header above lines. Preserve per-order cent comparisons, order-key counts (zero for NULL-key status), header and line-list sums, sum of per-order absolute differences with missing side treated as zero, and distinct payment types. Sample exercises only exact match and zero-status rows; absent product prices, rounding convention and payment-type string formatting unspecified. Retain separately from P087 referential integrity and P095 category debugging.
- Expert is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
