# PNP-A085 — Find every duplicated (order_id, paid_at) combination in payments

- Primary topic: Data-Quality-and-Deduplication
- Difficulty: Easy (Archived practice estimate; source unrated)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original MySQL answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Find every duplicated (order_id, paid_at) combination in payments](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/14.%20Data%20Quality%20and%20Deduplication/A085.%20Find%20every%20duplicated%20%28order_id%2C%20paid_at%29%20combination%20in%20payments.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, shared schema and illustrative sample inspected. Preserve duplicate detection on composite (order_id, paid_at), one row per duplicated combination with row_count as illustrated. Different payment IDs do not prevent a duplicate key; amount is not part of the specified key. NULL key semantics and final ordering unspecified. Retain separately from A086 (earliest payment selection) and A088 (deletion and MySQL troubleshooting).
- Easy remains a practice estimate, not source-assigned difficulty. Shared advanced schema has no matching dataset supplied.
- Original PDF and MySQL answer not separately reopened. No answer generated or revealed; no new learner solve credited.
