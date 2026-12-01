# PNP-P004 — Customer emails that cannot be delivered

- Primary topic: String-Functions-and-Pattern-Matching
- Difficulty: Easy (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Verified reattempt (existing master-index status); archived solved badge and both dialect submissions inspected.
- Reconciled classification: Verified reattempt (metadata; no new execution credited)

## Original question and solution provenance

[Customer emails that cannot be delivered](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/8.%20Advance%20string%20functions%2C%20regex%20and%20clause/P004.%20Customer%20emails%20that%20cannot%20be%20delivered.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- Recorded solved date: 2026-10-27.
- Repeated CASE and CTE alternatives preserve issue priority (Missing, Contains a space, Not in name@domain.tld form), original Email value and CustomerID ordering. Archived answer-key query uses equivalent OR filters and CASE labels. The LIKE pattern checks only the requested simplified shape, not actual deliverability or full email validity; multiple @ characters can pass, and TRIM/space matching does not cover all whitespace. SQL Server TRIM requires 2017 or later; trailing-space LIKE behavior depends on dialect/type. Original PDF and answer-key file not separately reopened.
- Static review only; no new learner solve or independent execution credited.
