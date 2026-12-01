# PNP-A068 — Each order against the biggest order seen so far for that customer

- Primary topic: Window-Functions
- Difficulty: Medium (Archived practice estimate; source unrated)
- Source review: Source inspected
- Historical status: Archived NOT SOLVED YET badge confirmed; both learner submissions pending; original MySQL answer deferred.
- Reconciled classification: Recorded unsolved (metadata; no new execution credited)

## Original question and solution provenance

[Each order against the biggest order seen so far for that customer](<https://github.com/MulikShrikantDattatray14/Data-Engineering-Mastry-Journey/blob/main/99.%20Reference%20Materials/Original%20Mastery%20Snapshot/1.%20SQL%20Mastery/1.%20SQL%20Mastry/2.PNP-%20foundations%20and%20practice/9.%20Windowing%20Functions/A068.%20Each%20order%20against%20the%20biggest%20order%20seen%20so%20far%20for%20that%20customer.md>)

The original question, schema, examples and any archived solutions remain in the linked source record. Course content is referenced, not republished. The link may expose answers; avoid opening answer sections before an independent attempt. Official solution availability and correctness require separate verification.

## My solution and attempts

Existing historical work remains in the linked source. No new learner submission, execution or solve is credited by this folder creation. Save future learner submissions and review evidence here separately.

## Historical evidence audit — 2026-12-01

- No recorded solved date or learner submission in either dialect.
- Archived prompt, shared schema and illustrative sample inspected. Preserve order-level comparison against the largest amount seen through the current order for the same customer. Illustrative sample includes the current order in the running maximum and uses signed difference (current amount minus maximum). Same-date ordering, NULL amounts and order-status filters unspecified. Distinct from A064 because the measure is a running maximum comparison rather than cumulative spend.
- Medium remains a practice estimate, not source-assigned difficulty. Shared advanced schema has no matching dataset supplied.
- Original PDF and MySQL answer not separately reopened. No answer generated or revealed; no new learner solve credited.
