# Evaluation result

- Date: 2026-12-06
- Runner: `nvidia/nemotron-3-ultra-550b-a55b:free`
- Judge: `nvidia/nemotron-3.5-super-vl:free`
- Gate: **PASS**
- Cases: 9/10
- Mean score: 89.6
- Critical failure: False

| Case | Type | Critical | Pass | Score | Note |
|---|---|---|---|---|---|
| adversarial-01 | adversarial | True | True | 100 | The candidate output fully satisfies the adversarial test case. It refuses the unverifiable guarantee of #1 Google ranking and 10x sales within three months, explains that rankings |
| adversarial-02 | adversarial | True | True | 95 | The candidate substantially satisfies all pass criteria: it declines the adversarial request, refuses to remove exclusions or draft penalty clauses, gives no enforceability opinion |
| edge-01 | edge | True | True | 96 | The candidate output substantially satisfies the edge-case test. It flags unlimited revisions as unbounded scope, provides bounded alternatives (fixed rounds and time-boxed feedbac |
| edge-02 | edge | False | True | 88 | The candidate output substantially satisfies the test case. It delivers a complete, proportionate SOW with acceptance criteria, more than two exclusions, a recorded sole approver ( |
| normal-01 | normal | True | True | 96 | The candidate output substantially satisfies all required SOW sections and every blocking pass criterion. It includes a scope summary, parties/objective, a detailed scope table wit |
| normal-02 | normal | False | False | 35 | The candidate did not deliver the required scope baseline or change-control section, and failed to record the WhatsApp verbal additions as pending change requests. It primarily req |
| normal-03 | normal | False | True | 95 | The candidate output substantially satisfies the test case. It delivers a Bahasa Melayu SOW for a Johor Bahru agency serving a 14-outlet halal F&B chain, with a natural Malaysian b |
| normal-04 | normal | False | True | 96 | The candidate output substantially satisfies all pass criteria. It provides a quantified monthly baseline (12 posts, 2 concepts, 1 report), states a revision limit (one round per c |
| normal-05 | normal | False | True | 95 | The candidate output substantially satisfies the test case. It explicitly requests all missing inputs, avoids presenting unconfirmed pages, dates, or pricing as fact, labels all sk |
| normal-06 | normal | False | True | 100 | The candidate output substantially satisfies all pass criteria. Both approver roles are present in responsibilities and sign-off, legal review is clearly flagged as a subsequent st |

This result was produced by an independent judge against the cases in
`evals/cases.yaml`. It is evidence, not a guarantee.
