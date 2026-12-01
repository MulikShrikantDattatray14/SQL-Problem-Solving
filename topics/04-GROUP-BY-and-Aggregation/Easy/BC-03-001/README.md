# BC-03-001

- Topic: GROUP BY and Aggregation
- Difficulty: Easy (reviewer estimate; archive UNRATED)
- [Original archived exercise and solutions](https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/3.%20Sorting%20and%20Grouping/1.Sql%20Number%20Of%20Unique%20Subjects%20Taught%20By%20Each%20Teacher.md)
- Source blob: `a750e3a3329afce2255360da02de3c37e3c5c5e8`
- Historical status: archived solved badge dated 2026-10-18; SQLite and SQL Server learner sections present. Archived lecture reference labeled Official solution; original provider provenance not independently authenticated.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)
- Review note: Distinct subject count per teacher; department must not split the group.
- Verification: archived manual walkthrough only; no independent execution or new learner completion credited.

## Historical evidence audit — 2026-12-01

- Archived source blob: `a750e3a3329afce2255360da02de3c37e3c5c5e8`.
- Recorded solved badge 2026-10-18; SQLite and SQL Server learner SQL present. Lecture-labeled reference SQL present; original provider material not independently authenticated.
- Static review: COUNT(DISTINCT subject_id) per teacher avoids counting repeated subjects across departments. Learner adds deterministic teacher ID ordering; source accepts any order.
- Source link, topic and difficulty checked against master index and canonical inventory. No independent execution or new learner solve credited.
