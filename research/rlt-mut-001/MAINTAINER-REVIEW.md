# RLT-MUT-001A — Maintainer review summary

**Date:** 2026-12-21  
**Status:** developer baseline evidence sealed; independent acceptance outstanding  
**Reviewed baseline:** `ab8b9757f95ead2408241aa3621aa8163408e561` (Mütalai v0.3.0)  
**Research programme:** [RLT-MUT-001 roadmap](ROADMAP.md)  
**Authors invited to review:** Volkan and Murat

## Results

An isolated technical review registered 77 targeted controls before execution. The developer reported:

| Verdict | Count |
|---|---:|
| PASS | 45 |
| FAIL | 31 |
| BLOCKED | 1 |

These are deliberately targeted controls, not a representative product failure rate. Of the 31 FAIL outcomes, 13 were classified as divergences from documentation, three as divergences from coded intent, and 15 as divergences from reviewer-defined expectations. The last category requires clarification before it can be characterised as a product defect. The review does not assess Turkish-law conclusions or provide legal advice.

The same-machine fresh-checkout replay reportedly reproduced 70 local SQL, API and ingestion controls byte for byte. All 28 upstream tests passed against the local stand-in; their browser mocks do not establish retrieval or generated-answer correctness. Independent VPS replay remains BLOCKED pending 001C.

## Source reconciliation

| Quantity | Reported upstream | Reproduced by developer |
|---|---:|---:|
| Acts | 1,013 | 1,013 |
| Article chunks (NOTICE) | 36,954 | 36,954 |
| Raw audit findings | 1,174 | 1,174 |
| Stored chunks | 37,002 | 36,954 reproduced; 48 additional records not traceable to the reviewed inputs |
| Stored audit flags | 1,171 | 1,160 after deduplication; 11 additional records not traceable to the reviewed inputs |

The ingester's two exports were reportedly byte-identical. The production database was not examined; the unexplained records are reconciliation questions, not evidence of fabricated data.

## Correspondence questions for maintainers

A source identifier, source content integrity, temporal admissibility, retrieval relevance, and the support of a generated claim by its cited text are distinct relationships. The deterministic answer path reproduced stored text faithfully in the developer's fixtures. General correctness of generated legal claims was not established.

The following questions will define the scope of candidate changes and distinguish intended behaviour from defects. Control identifiers refer to the sealed 001A registry (specific negative-control inputs and detailed evidence are not included in this public summary).

| Control(s) | Requested author clarification |
|---|---|
| R01-06, R01-07, R01-08, R01-11 | What is the intended source/update policy, including historical versions and unknown effective dates? Can the precise corpus pin, 48 additional chunk records and 11 additional audit flags be identified? |
| R02-01–09, R04-07 | What is the intended meaning of the as-of date, including date boundaries and deferrals? Is the citation-verification contract also temporal, or is temporal validity specific to retrieval? |
| R03-11–13, R03-15, R03-18, R03-21 | Which exact-reference exceptions, Turkish citation forms, locale and ranking stability are in scope? Which behaviour is contractual rather than heuristic? |
| R04-04, R04-05 | What does `ok` mean in the verification response: a successful request, a nonempty verified reference set, or broader validation? |
| R04-06, R05-13 | What is the intended content-integrity guarantee: ingestion-time hashing, verification-time consistency, or authenticated source provenance? |
| R05-03–10, R05-15 | What do `verified_response` and `verified_citations` promise about a written answer? Should the status be understood as retrieval evidence, citation membership, claim–source support, or some combination? |
| R06-03 | Can we confirm the intended deployment dependency versions and configuration for a reproducible non-production replay? |

## Limits and next stage

The review exercised actual PostgreSQL functions, database, Edge Function code and its client library with synthetic fixtures. A local adapter stood in for PostgREST; an official PostgREST replay remains necessary. Production behaviour, configuration and model error frequency were not measured. The Lean theorem inventory and theorem-to-implementation correspondence were not replayed in this stage. The reviewer's synthetic claim-support oracle is not a general legal entailment checker.

The sealed developer evidence branch has not been published. The report and incremental Git bundle have been retained for review; the bundle requires the original baseline Git objects. Their receipt and bundle header have been checked, but the complete evidence seal and runtime results have not yet been independently verified by the operator.

We propose a bounded 001B candidate addressing the agreed citation and source-integrity contract and retrieval/abstention behaviour, then 001C independent acceptance. Changes to legal semantics and general claim support require distinct specifications; they should not be inferred from an identifier or checksum check.

We welcome maintainer responses against the control IDs above. This is a request for clarification and technical review, not for approval of the independent findings. Any potentially security-sensitive observations and practical reproduction details will be discussed privately through the upstream SECURITY.md contact or an agreed private GitHub channel. No live-service stress testing was conducted.
