# RLT-MUT-001 — Independent Mütalai correspondence verification

**Status:** proposed / baseline pinned; no independent runtime verdicts yet.
**Registered:** 2026-12-21
**Upstream:** [pCwOrM/mutalai](https://github.com/pCwOrM/mutalai), Mütalai v0.3.0
**Review fork:** thinkthoughts/mutalai
**Baseline commit:** `ab8b9757f95ead2408241aa3621aa8163408e561`
**Baseline tree:** `ae8911880791af34fd606f7be3ba9fdd957842de`

## Purpose

Independently assess the correspondence between legal source records, retrieval and abstention decisions, and the citations and claims returned by Mütalai. Build on the prior Lean-TR-Law axiom-report work without conflating a kernel-checked theorem, database integrity, retrieval relevance, or a legally valid conclusion.

The upstream-reported baseline is 37,002 indexed chunks across 1,013 acts and 1,171 audit flags; these counts are targets for independent reconciliation, not independently reproduced results. The Lean-TR-Law proof inventory is a separate upstream claim requiring a separate pinned replay.

## Requirements registry

| ID | Relationship to check | Evidence required |
| --- | --- | --- |
| MUT-R01 | Source records → stored chunks | Pinned corpus inputs, deterministic ingestion, unique IDs, independently recomputed hashes, metadata/date provenance, reconciled counts. |
| MUT-R02 | Temporal metadata → admissible retrieval | Synthetic boundary fixtures for effective dates, decision dates, repeal/amendment/deferral windows and unknown dates; distinguish database filtering from legal interpretation. |
| MUT-R03 | Query → retrieval/abstention | Actual PostgreSQL Turkish FTS replay, threshold boundaries, documented exact-reference exceptions, no-match cases, deterministic ranking and limits. |
| MUT-R04 | Citation → existing source record | Positive, negative and mixed reference controls, integrity and availability checks; distinguish identifier membership from relevance and source fidelity. |
| MUT-R05 | Written response → supporting sources | Locally stubbed generation for supported, unsupported, missing and mismatched citations; independently check claim-to-source correspondence and abstention; distinguish deterministic and model-generated paths. |
| MUT-R06 | Evidence → independent replay | Reproducible environment, pinned code and fixtures, raw logs, per-control verdicts, independent VPS replay and sealed evidence manifest. |

## Evidence boundaries

* Source existence, hash agreement, source provenance, temporal validity, retrieval relevance, and a claim being supported by its citation are distinct checks.
* A valid hash alone does not establish that legal metadata or a legal interpretation is correct.
* Lexeme overlap alone does not establish entailment. Norm rank and OpenTexture annotations do not automatically resolve a legal dispute.
* A Lean theorem must be linked to the exact SQL/API behavior through an explicit correspondence statement and check; the theorem count does not establish implementation correctness.
* This is a technical research review, not legal advice or certification. Turkish-law semantic fixtures requiring expert interpretation must be marked as such and referred to the authors or qualified legal reviewers.

## Stages

### 001A — Baseline and correspondence diagnostics (next)

1. Register exact repository commit/tree, dependencies, toolchain versions, corpus input pins and licenses; record unavailable inputs rather than substituting them.
2. Inventory source ingestion, schema/migrations, Edge Function, UI contracts and existing tests. Relevant baseline files:
   * `scripts/ingest_turkish_law.py`
   * `supabase/migrations/20261221_mutalai_core_schema.sql`
   * `supabase/migrations/20261221_turkish_fts_rpc.sql`
   * `supabase/functions/mutalai-api/index.ts`
   * `tests/test_mutalai_e2e.py`, `tests/test_subpages_e2e.py`
3. Reproduce upstream local tests and distinguish browser contract mocks from actual service execution. Do not run tests that target production without explicit authorization.
4. Use a throwaway local database with the actual migrations and synthetic legal records; use isolated local API dependencies and synthetic model outputs, without production secrets or personal data.
5. Register expected behavior and controls before execution. Exercise all documented boundaries and each distinct relationship in R01–R05; include positive controls and deliberate negative controls. Don't alter baseline source to make a test pass.
6. Freeze a baseline report with raw observations, exact reproduction commands, per-control results, assumptions, and outstanding questions. Distinguish observed defects, specification ambiguities, and coverage gaps. Share potentially sensitive findings privately with maintainers in accordance with SECURITY.md.

**Exit gate:** each registered control has a reproducible result or explicit blocker; baseline remains unchanged; report includes commands, pins, environment and coverage. No unresolved result may be silently counted as passed.

### 001B — Candidate corrections and formal correspondence

Only after 001A evidence is frozen and scope is agreed: propose minimal corrections and independently test pre/post behavior. Specify separately any Lean correspondence lemmas, their assumptions, negative controls, and application-level checks. Pin the relevant Lean-TR-Law and RLT versions before formal work. Do not merge into main or open an upstream PR without review.

### 001C — Independent acceptance and reconciliation

Replay the exact candidate on a fresh non-production environment (e.g. the VPS). Record resource use, machine and dependency identities, outputs and exit codes. Seal evidence with SHA-256 manifests; reconcile developer and independent runs using explicit comparison rules. Distinguish artifact-integrity checks from behavioral verification. Publish a bounded technical report only after review and coordinated disclosure.

## Verdicts

* **PASS** — the registered expectation was executed and matched.
* **FAIL** — the executed observation contradicts the registered expectation.
* **BLOCKED** — required inputs, environment, scope confirmation, or expert interpretation are missing.
* **UNSUPPORTED** — the selected backend cannot perform the specified check.
* **TIMEOUT** — the registered execution limit was reached.

No skipped test, matching digest, or mocked API alone constitutes a successful implementation replay. For each control record ID, expectation, actual observation, command, exit code, evidence file, and verdict; for each stage record coverage and unresolved items.

## Working agreement

Start with read-only inspection and isolated reproduction on branch `rlt-mut-001a`. Put research artifacts under `research/rlt-mut-001/`. Preserve upstream licenses, keep the fork's main unchanged, and do not use the live corpus/API to stress-test production. No production deployment, external model charges, or transmission of personal records is in scope. Ask the authors to clarify intended policy where documentation and behavior diverge before treating ambiguity as a defect.

## Immediate handoff

Implement the 001A evidence harness, not a product patch. First produce a registered test matrix, pinned environment plan, and baseline inventory; then run safe local tests against the unmodified implementation. Report blockers early, including any missing corpus snapshot or required services. Stop at a sealed baseline report for independent review and next-stage approval.
