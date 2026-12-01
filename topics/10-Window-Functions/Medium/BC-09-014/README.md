# BC-09-014 — 14.Sql Shortest Distance In A Line

- Primary topic: Window-Functions
- Difficulty: Medium (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[14.Sql Shortest Distance In A Line](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/14.Sql%20Shortest%20Distance%20In%20A%20Line.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-26.
- Both dialects use LEAD(x) in ascending coordinate order, subtract adjacent coordinates and take MIN, excluding the final NULL successor. Unique x primary key retained. Fewer than two points would return NULL; that case is not specified in the archived prompt. Assignment question 9 is archived as question 14. Official solution pending user-provided material. Archive UNRATED; Medium reviewer estimate retained.
- Static review only; no new learner solution generated or solve credited; no independent execution.
