# BC-07-003 — 3.Sql Customer Who Visited But Did Not Make Any Transactions

- Primary topic: JOINs
- Difficulty: Easy (reviewer estimate; archived record UNRATED)
- Source review: Source inspected
- Historical status (from master index; not newly verified): Historical solved badge; archived learner SQL reported; correctness not independently tested
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[3.Sql Customer Who Visited But Did Not Make Any Transactions](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/7.%20Extra%20Problems/3.Sql%20Customer%20Who%20Visited%20But%20Did%20Not%20Make%20Any%20Transactions.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Archived source blob: `2a665c1e0b273fff6537e0794437778ae08ecb38`.
- Recorded solved badge 2026-10-20; SQLite and SQL Server learner SQL present. No official solution supplied.
- Static review: LEFT JOIN followed by transaction_id IS NULL counts unmatched visits per customer, not customers with no transactions across their entire history. Assumes matched transaction IDs are non-NULL; any output order allowed.
- Archive UNRATED; reviewer difficulty estimate retained. Source link, topic and difficulty checked against master index and inventory. No independent execution or new learner solve credited.
