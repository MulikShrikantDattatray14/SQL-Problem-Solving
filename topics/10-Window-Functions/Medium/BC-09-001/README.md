# BC-09-001 — 1.Sql Last Person To Fit In The Bus

- Primary topic: Window-Functions
- Difficulty: Medium (Archive UNRATED; retained reviewer estimate)
- Source review: Source inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[1.Sql Last Person To Fit In The Bus](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/9.%20Windowing%20Functions/1.Sql%20Last%20Person%20To%20Fit%20In%20The%20Bus.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-23.
- Both dialects use a running SUM ordered by unique turn, filter cumulative weight at or below 1000 kg and select latest qualifying turn via LIMIT 1 or TOP (1). Exact capacity boundary and hypothetical later totals preserved. Positive weights underpin monotonic accumulation. Official solution pending in archive. Archive UNRATED; Medium reviewer estimate retained.
- Static review only; no new learner solution or solve credited; no independent execution.
