# BC-10-003 — SQL Find The Quiet Students In All Exams

- Primary topic: Window-Functions
- Difficulty: Hard (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Historical solved badge confirmed; recorded 2026-10-26; SQLite and SQL Server learner submissions present; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[3.Sql Find The Quiet Students In All Exams](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/10.%20Recursive%20CTE/3.Sql%20Find%20The%20Quiet%20Students%20In%20All%20Exams.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived prompt, schema and sample inspected. Both dialects contain nonrecursive and recursive CTE variants. Static review confirms per-exam MIN/MAX, exclusion of any student with an extreme score, including tied extremes and single-participant exams, exclusion of nonparticipants and ascending student ID. Recursive variant carries a cumulative flag across numbered attempts; SQL Server uses MAXRECURSION 0 with increasing row number. Inner join assumes matching student records; NULL scores unspecified. Archive UNRATED; Hard retained reviewer estimate. Heading normalized. No official solution or question image supplied. Retain Window Functions primary topic despite recursive CTE source section; recursive variant preserved. No independent execution.
- No new learner solve credited.
