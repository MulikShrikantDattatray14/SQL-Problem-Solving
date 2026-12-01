# PNP-P071 — Deduplicate customer accounts by email

- Primary topic: Data-Quality-and-Deduplication
- Difficulty: Hard (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Deduplicate customer accounts by email](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/14.%20Data%20Quality%20and%20Deduplication/P071.%20Deduplicate%20customer%20accounts%20by%20email.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve normalized email matching by LOWER(TRIM(Email)), exclusion of NULL/blank emails, earliest DateEntered survivor and lower CustomerID tie-breaker for same-day registration, one mapping row per non-survivor with both registration dates. Sample confirms case/space normalization and tie-breaker. NULL registration dates and final ordering unspecified. This is a review mapping, not an actual account merge; retain separately from P004 email-quality checks.
- Hard is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
