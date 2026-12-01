# PNP-P092 — How duplicate accounts distort the repeat-customer rate

- Primary topic: Data-Quality-and-Deduplication
- Difficulty: Expert (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[How duplicate accounts distort the repeat-customer rate](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/14.%20Data%20Quality%20and%20Deduplication/P092.%20How%20duplicate%20accounts%20distort%20the%20repeat-customer%20rate.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve two methods Raw CustomerID and Merged by email, normalized email via LOWER(TRIM(Email)), only ordering customers in denominator, repeat threshold at least two orders, two-decimal repeat rate, and equal total attributed orders as control. Sample shows normalized matching across two accounts, three orders in both methods. NULL/blank email identity policy, unmatched customer references and zero denominator unspecified; do not silently import P071 rules. Retain separately from P071 survivor mapping and P030 repeat/one-time classification; no actual account merge performed.
- Expert is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
