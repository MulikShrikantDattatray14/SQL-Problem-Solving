# BC-10-004 — SQL Report Contiguous Dates

- Primary topic: Gaps-and-Islands
- Difficulty: Hard (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Historical solved badge confirmed; recorded 2026-10-26; both dialect submissions present; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[4.Sql Report Contiguous Dates](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/10.%20Recursive%20CTE/4.Sql%20Report%20Contiguous%20Dates.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived prompt, schema and sample inspected. Both dialects preserve nonrecursive LAG/running SUM and recursive row-number walk variants, half-open 2019 date bounds, UNION ALL of daily states, new group on state change or calendar gap, MIN/MAX interval bounds and start_date ordering. SQL Server recursive variant uses MAXRECURSION 0 with finite increasing row number. Assumes one state per day as stated; conflicting same-date states not addressed. Confirmed alias BC-05-012 retained as earlier source record per DUPLICATE-AUDIT.md; no extra canonical folder created. No official solution or image supplied. Archive UNRATED; Hard retained reviewer estimate. Heading normalized.
- Static review only; no independent SQL execution. No new learner solve credited.
