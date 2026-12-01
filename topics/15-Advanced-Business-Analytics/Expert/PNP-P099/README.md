# PNP-P099 — Flag unusual weeks in order volume

- Primary topic: Advanced-Business-Analytics
- Difficulty: Expert (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Flag unusual weeks in order volume](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/15.%20Analytics%20and%20Performance/P099.%20Flag%20unusual%20weeks%20in%20order%20volume.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve complete Monday–Sunday ISO weekly series, zero-fill missing weeks, previous eight weeks excluding current, sample standard deviation, absolute z-score threshold inclusive at 3, NULL score before eight prior weeks or zero spread and NULL anomaly flag when score unavailable. Output flagged weeks first then newest. Sample illustrates only final week, not full requested output; it reports mean 10.125 and sample spread about 0.3536, but its stated z-score 27.93 is consistent with full-precision calculation rounded to two decimals. Boundary treatment of first incomplete week and intermediate rounding not explicitly detailed; preserve source sample without changing it. Retain separately from A098 weekly counts and P075 rolling customer activity.
- Expert is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
