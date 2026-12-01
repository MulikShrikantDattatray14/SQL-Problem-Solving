# BC-06-001 — 1.Sql Students With Invalid Departments

- Primary topic: Subqueries
- Difficulty: Easy (reviewer estimate)
- Source review: archived question inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question

[Original question, schema, example and solution provenance](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/6.%20SubQueries/1.Sql%20Students%20With%20Invalid%20Departments.md>)

## Official solution

Not supplied in the inspected practice-set record. No official answer invented.

## My solution and attempts

Archived SQLite and SQL Server SQL are preserved through the source link; independent correctness and authorship verification pending. No new learner solve credited.

Source inconsistency: sample ordering differs from explicit ascending ID requirement.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-19.
- Both dialects use NOT IN against Departments.id (primary key) and ascending student ID ordering. The supplied sample lists IDs in a different order; saved query follows explicit ordering requirement. NULL student department IDs ordinarily fail NOT IN when the department list is nonempty; empty-list behavior deserves separate testing if NULL departments are allowed. No official solution supplied.
- Static review only; no new learner solve or independent execution credited.
