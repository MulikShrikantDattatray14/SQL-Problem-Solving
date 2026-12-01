# BC-09-007 — SQL Find the Start and End Number of Continuous Ranges

- Primary topic: Gaps-and-Islands
- Difficulty: Hard (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Historical solved badge confirmed; recorded 2026-10-24; both dialect submissions present; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[7.Sql Find The Start And End Number Of Continuous Ranges](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/7.Sql%20Find%20The%20Start%20And%20End%20Number%20Of%20Continuous%20Ranges.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived prompt, schema and sample inspected. Both dialects use ROW_NUMBER ordered by unique log_id and constant log_id minus row number grouping, MIN/MAX bounds and ascending start_id. Static review matches sample including singleton range; archived notes report SQLite sample and singleton execution, not rerun here. Official solution and image not supplied. Retain separately from A084 (different schema/output) and A080 (missing ranges rather than present ranges). Archive UNRATED; Hard retained reviewer estimate. Heading normalized.
- Static review only; no independent SQL execution. No new learner solve credited.
