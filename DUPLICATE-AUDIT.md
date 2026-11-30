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

Known maximum unique candidate count: 326 after six confirmed duplicates; final count pending.

| BC-08-012 | BC-08-013 | Reviewed: retain variants; OR versus AND for non-vowel endpoints, different sample and output. |
