# PNP-P006 — Most expensive products that are never discounted

- Primary topic: NULL-Handling
- Difficulty: Easy (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Verified reattempt (existing master-index status); archived solved badge and both dialect submissions inspected.
- Reconciled classification: Verified reattempt (metadata; no new execution credited)

## Original question and solution provenance

[Most expensive products that are never discounted](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/11.%20NULL%20Logic/P006.%20Most%20expensive%20products%20that%20are%20never%20discounted.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-27.
- Direct zero-difference predicate excludes unknown prices through NULL arithmetic and selects full-price products; SQLite LIMIT and SQL Server TOP preserve requested ordering and limit. Archived PostgreSQL reference explicitly constructs nullable discount with NULLIF and excludes missing prices. Same final rows under ordinary numeric price semantics; learner query does not explicitly materialize nullable discount as requested. Floating-point equality depends on stored types.
- Original PDF and answer-key files not separately reopened. Static review only; no new learner solve or independent execution credited.
