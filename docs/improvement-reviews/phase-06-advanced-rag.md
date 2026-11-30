# Phase 6 review: Advanced RAG

**Original implementation:** [PR #6](https://github.com/tokeniyi/Ordan-ai/pull/6)  
**Implementation write-up:** [phase-06-advanced-rag.md](../phases/phase-06-advanced-rag.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

The query planner and parser, configurable retrieval pipeline, semantic/hybrid search, reciprocal-rank fusion, cross-encoder reranking, model-loading path, chat integration, retrieval UI and pipeline evaluation records.

## Findings

### Necessary corrections

- **Keep tuning and final evaluation data separate.** The phase write-up explicitly says the planner prompt was changed after inspecting its behavior on the 48-question retrieval set. The reported results are useful development evidence, but they are not an unbiased final estimate. Before using these gains as a release-quality claim, create a held-out retrieval set that was not used to tune planner examples/settings and evaluate it separately.

### Recommended improvements

- **Bound and validate planner output.** The parser accepts a readable SEARCH/QUERY response but does not impose an explicit maximum query length or a strict schema. Add limits and tests for malformed, adversarial, empty and oversized output. Preserve the safe fallback to the original message when the plan cannot be parsed.
- **Measure planner overhead by model.** The planner adds a synchronous model call before retrieval; the recorded median was about 2.9 seconds on the tested free model. Measure p50/p95 latency, token usage and failure rate across supported chat models, then define when a planner call is worth its cost.
- **Reranker contract.** Validate that the scorer returns one finite score per candidate. The current reranker substitutes zero for missing score positions; this can hide a provider/model contract mismatch.
- **Model-load retry behavior.** The cross-encoder uses a memoized initialization promise. Ensure a rejected model load can be retried, consistent with the embedding-model improvement identified in phase 4.
- **Benchmark robustness.** Repeat important comparisons, include more corpus types and test multi-evidence questions. Report category-level regressions, not only aggregate MRR/recall.
- **Candidate count and truncation.** Measure reranker input truncation and candidate count against latency and recall; the cross-encoder only sees the candidate text it receives.
- **Operational fallback.** Add explicit behavior and telemetry when planning or reranking is unavailable, distinguishing a deliberate no-search decision from a fallback to the original query.

### Future feature enhancements

- Adaptive planner policy (skip planning for clearly standalone questions when supported by evidence).
- Corpus-specific hybrid weighting and metadata-aware retrieval.
- Larger or specialized rerankers, selected by measured quality/latency trade-offs.
- Contextual retrieval and multi-stage retrieval only if held-out evaluations show value.
- Per-step retrieval traces linked to the request-level cost and latency view in phase 7.

## Suggested acceptance criteria

- A held-out dataset is evaluated without prompt tuning against it.
- Planner query length and schema are bounded and covered by tests.
- Reranker output is validated and model-load failures recover.
- Per-model planner overhead and retrieval regressions are reported.

## Evidence and caveats

The phase write-up records prompt tuning on the retrieval set, planner latency, reranker regressions and the measured decision to leave HyDE, multi-query and hybrid out of the active chat configuration. This review does not recommend enabling techniques that performed worse on the current corpus.
