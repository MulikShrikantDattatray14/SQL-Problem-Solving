# PNP-P058 — Each customer's latest order

- Primary topic: Window-Functions
- Difficulty: Medium (Archived source-assigned label)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original PDF/ZIP answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Each customer's latest order](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/9.%20Windowing%20Functions/P058.%20Each%20customer%27s%20latest%20order.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, schema and illustrative sample inspected. Preserve exactly one latest order per CustomerID in Orders, higher OrderID for same-day ties, customer name or Unknown customer for unmatched customer records, latest order amount and descending date then CustomerID sorting. Illustrative sample demonstrates higher-ID tie-break but no unmatched customer. Retain separately from A079 and A029 because dataset, projection, explicit tie-break and unknown-customer handling differ.
- Medium is source-assigned in the archived record.
- Original PDF/ZIP and answer not separately reopened. No answer generated or revealed; no new learner solve credited.
