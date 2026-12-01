# BC-09-009 — 9.Sql Apples And Oranges

- Primary topic: Window-Functions
- Difficulty: Medium (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[9.Sql Apples And Oranges](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/9.Sql%20Apples%20And%20Oranges.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-24.
- Both dialects aggregate by date and fruit, then use LEAD ordered by fruit to subtract oranges from apples. Approach assumes both fruit rows exist for each date, apples sort before oranges, and next total is non-NULL. Archived schema only explicitly states composite key; missing fruit rows would be excluded, so limitation recorded rather than silently correcting the saved query.
- Official solution pending user-provided material. Archive UNRATED; Medium reviewer estimate retained. Static review only; no new learner solve or independent execution credited.
