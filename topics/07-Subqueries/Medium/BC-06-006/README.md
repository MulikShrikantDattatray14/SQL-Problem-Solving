# BC-06-006 — 6.Sql Investments In 2016

- Primary topic: Subqueries
- Difficulty: Medium (reviewer estimate)
- Source review: archived question inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question

[Original question, schema, example and solution provenance](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/6.%20SubQueries/6.Sql%20Investments%20In%202016.md>)

## Official solution

Not supplied in the inspected practice-set record. No official answer invented.

## My solution and attempts

Archived SQLite and SQL Server SQL are preserved through the source link; independent correctness and authorship verification pending. No new learner solve credited.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-20.
- Both eligibility checks use the full Insurance table: repeated tiv_2015 and unique (lat, lon) pairs. SQL Server correlated EXISTS adapts SQLite row-value IN under stated non-NULL coordinate guarantees. COUNT(pid) counts policies under primary-key assumption. If tiv_2015 is NULL, membership does not treat NULL as an equal value; floating-point equality and rounding depend on stored values/types. SUM returns NULL if no qualifying non-NULL investments; prompt does not specify that edge case. No official solution supplied. Archive UNRATED; Medium reviewer estimate retained.
- Static review only; no new learner solve or independent execution credited.
