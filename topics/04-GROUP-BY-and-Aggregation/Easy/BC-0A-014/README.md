# BC-0A-014 — 14.Freight cost summary by shipping country

- Primary topic: GROUP-BY-and-Aggregation
- Difficulty: Easy (Archived EASY badge; provider provenance unverified)
- Source review: Source inspected
- Historical status (from master index; not newly verified): Historical solved badge 2026-10-13; archived learner SQL and labeled reference SQL present; no new execution
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[14.Freight cost summary by shipping country](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/A.%20PNP%20easy/14.Freight%20cost%20summary%20by%20shipping%20country.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived source blob: `e18bd6e015d9d0c9fcfe5d8e87a95d62b5456422`.
- Recorded solved badge 2026-10-13; SQLite and SQL Server learner SQL and labeled reference SQL present. Original provider provenance unverified.
- Static review: SUM(Freight)/COUNT(OrderID) differs from AVG(Freight) when freight is NULL; decimal division also depends on numeric type. Preserve both.
- Source link, topic and difficulty checked against master index and canonical inventory. No independent execution or new learner solve credited.
