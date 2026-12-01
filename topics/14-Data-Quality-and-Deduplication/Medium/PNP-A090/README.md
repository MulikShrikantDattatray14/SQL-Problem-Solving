# PNP-A090 — Keep only the newest record per natural key when the table has a version column

- Primary topic: Data-Quality-and-Deduplication
- Difficulty: Medium (Archived practice estimate; source unrated)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original MySQL answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Keep only the newest record per natural key when the table has a v](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/14.%20Data%20Quality%20and%20Deduplication/A090.%20Keep%20only%20the%20newest%20record%20per%20natural%20key%20when%20the%20table%20has%20a%20v.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve one newest full row per natural key; archived illustration uses cust_id, latest updated_at first and greatest version only as timestamp tie-breaker. Version alone does not determine recency. customer_snapshots is absent from shared seven-table schema; no matching dataset supplied. Equal timestamps and versions, NULLs and final ordering unspecified. Retain separately from A075 (latest payment) and A086 (earliest payment). Medium is a practice estimate.
- Full source heading restored; original source link preserved. Original course materials and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
