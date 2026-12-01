# BC-0A-019 — 19.Customer counts per region with NULLs labeled

- Primary topic: NULL-Handling
- Difficulty: Easy (Archived EASY badge; provider provenance not independently verified)
- Source review: Source inspected
- Historical status: Archived solved badge and both dialect submissions inspected; correctness not independently executed.
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and solution provenance

[19.Customer counts per region with NULLs labeled](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/1.Bosscoder%20Academy%20-%20foundational%20notes%20and%20Assignments/A.%20PNP%20easy/19.Customer%20counts%20per%20region%20with%20NULLs%20labeled.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-13.
- Both dialect submissions and archived reference inspected. CASE and COALESCE produce equivalent region labels; existing literal Unknown values join the same group as NULL values as requested. COUNT(CustomerID) equals reference COUNT(*) provided IDs are non-NULL. SQL Server repeats the grouping expression instead of using its SELECT alias. Full ten-row output, linked image and reference provenance not independently verified. Retain archived EASY badge.
- Static review only; no new learner solve or independent execution credited.
