# PNP-A096 — Orders from the last 30 days, written so the index still gets used

- Primary topic: Date-and-Time
- Difficulty: Medium (Archived practice estimate; source unrated)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original MySQL answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Orders from the last 30 days, written so the index still gets used](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/12.%20Dates%20and%20Time/A096.%20Orders%20from%20the%20last%2030%20days%2C%20written%20so%20the%20index%20still%20gets%20used.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived prompt, schema and illustrative sample inspected. Preserve index-friendly rewrite requirement and supplied DATEDIFF(CURDATE(), order_date) <= 30 expression as question material, not learner SQL. Illustrative fixed reference date 2026-02-01 includes 2026-01-02 and reference day. The supplied predicate also admits future dates; natural-language last-30-days wording may imply an upper bound, but sample does not resolve that ambiguity. Actual index use depends on schema and optimizer; no execution plan verified. Medium is practice estimate; shared advanced schema has no matching dataset. Original PDF and answer not separately reopened.
- No recorded solved date or learner submission in either dialect. No answer generated or revealed. No new learner solve credited.
