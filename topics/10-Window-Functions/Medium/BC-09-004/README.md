# BC-09-004 — 4.Sql Second Highest Salary

- Primary topic: Window-Functions
- Difficulty: Medium (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[4.Sql Second Highest Salary](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/4.Sql%20Second%20Highest%20Salary.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-24.
- Both dialects preserve two DENSE_RANK approaches: MAX over rank 2 and DISTINCT scalar subquery. Both return one NULL row when a second distinct salary is absent. NULL salary treatment is not explicitly specified; archived examples use non-NULL salaries. Retain separately from PNP-A002, which forbids LIMIT and window functions.
- Official solution pending in archive. Archive UNRATED; Medium reviewer estimate retained. Static review only; no new learner solve or independent execution credited.
