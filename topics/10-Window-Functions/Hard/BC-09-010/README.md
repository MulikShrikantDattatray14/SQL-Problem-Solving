# BC-09-010 — SQL Consecutive Available Seats

- Primary topic: Window-Functions
- Difficulty: Hard (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Historical solved badge confirmed; recorded 2026-10-26; SQLite and SQL Server learner submissions present; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[10.Sql Consecutive Available Seats](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/10.Sql%20Consecutive%20Available%20Seats.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived prompt, schema and sample inspected. Both archived dialect submissions use LAG/LEAD for availability and seat IDs, require the current seat to be free and at least one free neighbor with consecutive ID, and sort ascending. Static review matches the sample and excludes isolated seats, occupied seats and gaps in IDs. No official solution or question image supplied. Archive UNRATED; Hard retained as reviewer estimate. Heading normalized to archived title without the assignment number.
- Static review only; no independent SQL execution. No new learner solve credited.
