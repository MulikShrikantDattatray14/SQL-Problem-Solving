# Duplicate and variant audit

Title-level candidates only unless marked source reviewed. Do not merge until requirements, schema, constraints, output and solution restrictions match.

| Source A | Source B | Decision |
|---|---|---|
| BC-02-006 | BC-05-004 | Confirmed duplicate: same schema, prompt requirements, sample and expected output. Canonical BC-02-006; retain BC-05-004 as source alias. |
| BC-04-004 | BC-05-005 | Confirmed duplicate: identical schema, constraints, first-order immediate percentage, sample and output. Canonical BC-04-004; BC-05-005 retained as alias. |
| BC-05-001 | BC-08-004 | Source reviewed: retain related variants; same schema, metrics and example, but BC-05-001 requires query_name ordering while BC-08-004 permits any order. Archived alternate approaches retained. |
| BC-08-003 | BC-08-008 | Confirmed duplicate: same Activities schema, distinct products, lexicographic concatenation, date ordering, example and archived learner query. Canonical BC-08-003 retains class-provided reference; BC-08-008 retained as alias. |
| BC-08-006 | BC-08-007 | Source reviewed: retain related variants. Same February 2020 threshold and schema, but BC-08-007 requires unit DESC and product name DESC; BC-08-006 allows any order. |
| BC-08-001 | BC-08-009 | Reviewed: retain variants; same schema and condition matching, but 009 requires ascending patient_id order while 001 permits any order. |
| BC-01-007 | BC-08-010 | Confirmed duplicate: same CITY schema, JPN filter, all attributes, sample and no specified ordering. Canonical BC-01-007; BC-08-010 retained as source alias. |
| BC-05-011 | BC-10-003 | Confirmed duplicate: identical quiet-student definition, exam sample, output and ordering. Canonical BC-10-003 retains later archived learner solution; earlier unsolved status preserved at alias BC-05-011. |
| BC-05-012 | BC-10-004 | Confirmed duplicate: identical daily-state interval requirements, 2019 date bounds, example and ordered output. Canonical BC-10-004 retains later archived learner solution; BC-05-012 preserved as source alias. |
| PNP-A030 | PNP-P032 | Reviewed: retain related variants. A030 covers all categories; P032 restricts to Beverages 5009 and requires category average output and explicit sorting. |
| PNP-A004 | BC-01-013 | Reviewed: retain related variants; different schemas and output requirements |

| PNP-A007 | PNP-P033 | Retain variants: explicit set operator and ID-only output versus commerce catalogue columns and sorting. |
| PNP-A014 | PNP-A035 | Retain variants: find employees managing nobody versus explicit NOT IN NULL debugging task. |
| PNP-A038 | BC-03-005 | Retain variants: Audio-only purchases across orders and items versus all products in direct customer-product table. |
| PNP-A031 | PNP-P031 | Retain variants: commerce version requires customer name, average benchmark, percentage above average and sorting. |

| PNP-A031 | PNP-A040 | Retain method-specific variants: A040 explicitly requires a CTE defined once; its archive uses an illustrative lifetime-spend example. |

Excluded resource: BC-00-001 (SQL Logical Query Processing Order), not an exercise. The 26 PNP Easy archive entries remain candidates pending overlap review.

| PNP-A012 | BC-07-005 | Reviewed: retain variants, different direct-report threshold, schema and output. |

Working canonical practice count: 326 after six confirmed duplicate aliases; see full-inventory screening below.

| BC-08-012 | BC-08-013 | Reviewed: retain variants; OR versus AND for non-vowel endpoints, different sample and output. |

## Full-inventory screening and targeted source comparison

All 332 index titles screened for likely overlap; prior six source-reviewed aliases retained. Additional archived prompts reopened for the following comparisons. No additional merge supported by these comparisons.

| Candidates | Decision and distinguishing requirement |
|---|---|
| PNP-A002 / BC-09-004 | Retain: A002 forbids LIMIT and windows; BC explicitly requires NULL if second distinct salary absent and named output. |
| PNP-A078 / BC-09-003 | Retain: A078 forbids windows; BC requires all qualifying salary ties, named department/employee and ordering. |
| PNP-A084 / BC-09-007 | Retain schema/output variant: seat_bookings.id and range_start/range_end versus Logs.log_id and start_id/end_id, ordered output. Same illustrative numeric ranges; can reuse technique. |
| PNP-A029 / A079 / P058 | Retain: ties allowed versus full row with no CTE versus exactly one row, higher ID tie-break and unknown-customer label. |
| PNP-A017 / P026 / BC-0A-012 | Retain: order-line price versus commerce list price with missing-reference buckets versus Northwind discount-adjusted line revenue. |
| PNP-A051 / P042 | Retain: salary ranking demonstration versus aggregated customer order counts. |
| PNP-A059 / P045 / P066 | Retain: per-order gaps versus per-customer average/max for three or more orders versus first-purchase cohort later-day repeat percentiles. |
| PNP-A058 / P044 | Retain: percentage growth exercise versus absolute and percentage change with explicit missing previous calendar month behavior. |
| PNP-A047 / BC-10-001 | Retain: manager 5 at any depth with levels versus head 1 at maximum three links and ordered IDs. |
| PNP-A087 / A088 / BC-02-005 | Retain: payment deletion versus MySQL target-table restriction debugging versus Person email deletion. |

## Canonical practice manifest

332 archived exercise records; six confirmed aliases; **326 canonical practice candidates** under the conservative exact-requirement policy. This is the working practice count, not a proof of semantic uniqueness of all 54,946 possible pairs. Full inventory title screening and targeted source comparisons completed; original PDFs/images and exhaustive semantic comparison not performed. Keep all 332 source records and do not duplicate practice for confirmed aliases. Other similar techniques may be practiced together without deleting requirements. Conceptual BC-00-001 excluded.

| Alias | Canonical |
|---|---|
| BC-05-004 | BC-02-006 |
| BC-05-005 | BC-04-004 |
| BC-05-011 | BC-10-003 |
| BC-05-012 | BC-10-004 |
| BC-08-008 | BC-08-003 |
| BC-08-010 | BC-01-007 |

## Repository-wide reconciliation — 2026-12-01

Re-screened all 332 registered exercise titles (excluding BC-00-001), comparing all 54,946 unordered title pairs using lowercase normalization, removal of leading assignment numbering/SQL prefix and punctuation, and token-set Jaccard similarity >= 0.65. Nine normalized exact-title pairs and four additional high-overlap pairs were found. All 26 archived easy-exercise titles were included; none reached this threshold against another exercise. This is title screening, not semantic proof.

Reopened all 26 distinct archived records underlying the 13 candidate pairs, checking question contracts and available schemas/examples. The six existing aliases remain supported by matching requirements; the other seven pairs are distinct variants. No additional merge or deletion is justified.

| Candidate pair | Reconciliation decision |
|---|---|
| BC-01-007 / BC-08-010 | Alias retained: all Japanese CITY attributes, JPN, no order requirement; spelling discrepancy already documented. |
| BC-02-006 / BC-05-004 | Alias retained: every student-subject combination including zero attendance, repeated exam rows and identical ordering. |
| BC-04-004 / BC-05-005 | Alias retained: unique earliest order per customer, immediate percentage rounded to two decimals. |
| BC-05-011 / BC-10-003 | Alias retained: quiet student definition, exclude never-tested students, order by student_id. Earlier unsolved and later solved records both preserved. |
| BC-05-012 / BC-10-004 | Alias retained: contiguous same-state daily intervals in 2019, order by start_date. Earlier unsolved and later solved records both preserved. |
| BC-08-003 / BC-08-008 | Alias retained: distinct products per date, lexicographic names and chronological output. |
| BC-05-001 / BC-08-004 | Retain: query_name ordering versus any order. |
| PNP-A030 / PNP-P032 | Retain: general category comparison versus Beverages 5009, explicit average and sorting. |
| BC-08-006 / BC-08-007 | Retain: any order versus units DESC and product name DESC. |
| PNP-P055 / PNP-P073 | Retain: category value growth percentage versus category mix-share change in percentage points. |
| BC-04-005 / BC-04-007 | Retain: next-day login retention fraction versus first login date per player. |
| BC-08-001 / BC-08-009 | Retain: any order versus ascending patient_id. |
| BC-02-005 / BC-03-008 | Retain: DELETE duplicate rows keeping minimum id versus SELECT duplicate email values, with non-NULL guarantee in latter. |

Existing targeted variant decisions above retained; not every previously reviewed pair was independently reopened in this pass. Conservative working count remains 332 source exercises minus six aliases = 326 canonical practice candidates. Low title similarity cannot rule out semantic duplication; original PDFs/images and exhaustive prompt-pair comparison remain outside this pass. No source files, folder mappings or learner statuses changed; no SQL executed and no new solves credited.
