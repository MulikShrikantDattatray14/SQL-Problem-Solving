# BC-06-002 — 2.Sql Employees Who Manager Has Left The Company

- Primary topic: Subqueries
- Difficulty: Easy (reviewer estimate)
- Source review: archived question inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question

[Original question, schema, example and solution provenance](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/6.%20SubQueries/2.Sql%20Employees%20Who%20Manager%20Has%20Left%20The%20Company.md>)

## Official solution

Not supplied in the inspected practice-set record. No official answer invented.

## My solution and attempts

Archived SQLite and SQL Server SQL are preserved through the source link; independent correctness and authorship verification pending. No new learner solve credited.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-19.
- Both dialects use NOT IN against all employee primary keys, strict salary < 30000 and ascending employee ID ordering. A NULL manager ID is excluded by the predicate for the nonempty employee table. No official solution supplied.
- Static review only; no new learner solve or independent execution credited.
