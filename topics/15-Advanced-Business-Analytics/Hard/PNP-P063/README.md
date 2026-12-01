# PNP-P063 — RFM segmentation

- Primary topic: Advanced-Business-Analytics
- Difficulty: Hard (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[RFM segmentation](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/15.%20Analytics%20and%20Performance/P063.%20RFM%20segmentation.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve registered customers with at least one order, recency in days anchored to MAX(OrderDate), frequency and monetary totals, three 1–5 quintile scores with 5 best (lower recency is better), identical metric values receiving identical scores, and first-match precedence: Champions R>=4 F>=4 M>=4; Loyal R>=3 F>=4; New or promising R>=4 F<=2; At risk R<=2 F>=3; Hibernating R<=2 F<=2; Needs attention otherwise. Sample gives all identical frequencies score 1 and distinct recency/monetary scores 1–5; exact tie-preserving quintile algorithm beyond sample, NULL amounts/dates and final ordering unspecified. Retain separately from A069 spend quartiles and P085 win-back events.
- Hard is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
