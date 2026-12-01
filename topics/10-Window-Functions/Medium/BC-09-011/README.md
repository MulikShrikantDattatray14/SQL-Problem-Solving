# BC-09-011 — 11.Sql Maximum Transaction Each Day

- Primary topic: Window-Functions
- Difficulty: Medium (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[11.Sql Maximum Transaction Each Day](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/11.Sql%20Maximum%20Transaction%20Each%20Day.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-26.
- Both dialects rank amounts within extracted calendar dates, retain all rank-1 ties and sort transaction IDs. SQLite DATE(day) requires supported date text; the displayed sample has non-zero-padded months/days, so literal sample strings may need normalization before SQLite execution. SQL Server uses CAST([day] AS date). Assignment question 6 is archived as question 11.
- Official solution pending user-provided material. Archive UNRATED; Medium reviewer estimate retained. Static review only; no new learner solve or independent execution credited.
