# PNP-P018 — Customers with no order in the last 90 days

- Primary topic: JOINs
- Difficulty: Easy (source-stated in commerce volume)
- Source review: inspected archived question record in preceding batch
- Historical status: Previously solved baseline
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and official solution

[Original source record, schema, sample and answer provenance](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/2.%20Joins/P018.%20Customers%20with%20no%20order%20in%20the%20last%2090%20days.md>)

Original paid-course material is referenced, not republished. Source-attributed official SQL present in archived record.

## My solution and attempts

Historical evidence remains in the linked record. New learner submissions, corrections and test evidence will be stored here separately after practice. No new solve credited.

## Historical evidence audit — 2026-12-01

- Archived source blob: `99aa9cae179fa3fd8f37db42ca89599438207c0d`.
- Recorded solved badge 2026-10-27; SQLite and SQL Server learner SQL and source-labeled reference SQL present. Original provider material not independently authenticated in this pass.
- Static review: Date predicate inside LEFT JOIN retains customers without recent orders; inclusive 90-day data-anchored window. Learner concatenation can return NULL for missing name parts unlike reference CONCAT_WS.
- Source link, primary topic and difficulty checked against master index and canonical inventory. No independent execution or new learner solve credited.
