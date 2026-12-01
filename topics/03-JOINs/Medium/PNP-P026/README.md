# PNP-P026 — List-price value by category

- Primary topic: JOINs
- Difficulty: Medium (source-stated in commerce volume)
- Source review: inspected archived question record in preceding batch
- Historical status: Previously solved baseline
- Reconciled classification: Historical solved — evidence inspected (metadata; no new execution credited)

## Original question and official solution

[Original source record, schema, sample and answer provenance](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/2.%20Joins/P026.%20List-price%20value%20by%20category.md>)

Original paid-course material is referenced, not republished. Source-attributed official SQL present in archived record.

## My solution and attempts

Historical evidence remains in the linked record. New learner submissions, corrections and test evidence will be stored here separately after practice. No new solve credited.

## Historical evidence audit — 2026-12-01

- Archived source blob: `52e88f44276743481672cb887dae0c37b1403f2a`.
- Recorded solved badge 2026-10-28; SQLite and SQL Server learner SQL present. Source-attributed PostgreSQL answer present; original provider material not independently authenticated.
- Static review: Learner FULL OUTER JOIN retains empty categories and unmatched order lines, whereas supplied reference starts from order details and cannot retain empty categories. Learner groups by category ID and label; reference groups by label alone. SQLite FULL OUTER JOIN requires version 3.39 or newer. Preserve both approaches.
- Source link, topic and difficulty checked against master index and canonical inventory. No independent execution or new learner solve credited.
