# BC-06-003 — 3.Sql Exchange Seats

- Primary topic: Subqueries
- Difficulty: Medium (reviewer estimate)
- Source review: archived question inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question

[Original question, schema, example and solution provenance](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/6.%20SubQueries/3.Sql%20Exchange%20Seats.md>)

## Official solution

Not supplied in the inspected practice-set record. No official answer invented.

## My solution and attempts

Archived SQLite and SQL Server SQL are preserved through the source link; independent correctness and authorship verification pending. No new learner solve credited.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-20.
- Both dialects use parity and scalar MAX(id) to exchange adjacent seats while preserving the final odd seat. Correct under stated contiguous positive IDs starting at 1; gaps would invalidate that assumption. ORDER BY uses calculated output ID. No official SQL supplied.
- Archive UNRATED; Medium reviewer estimate retained. Static review only; no new learner solve or independent execution credited.
