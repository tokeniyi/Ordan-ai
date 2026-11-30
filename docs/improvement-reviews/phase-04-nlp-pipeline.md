# Phase 4 review: NLP pipeline

**Original implementation:** [PR #4](https://github.com/tokeniyi/Ordan-ai/pull/4)  
**Implementation write-up:** [phase-04-nlp-pipeline.md](../phases/phase-04-nlp-pipeline.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

Corpus/chunking strategies, embedding and token-counting provider functions, committed index generation/loading, semantic and BM25 search, retrieval metrics and the documented 24-question benchmark.

## Findings

### Necessary corrections

- **Index/corpus compatibility must be checked at runtime or build time.** The repository has corpus tests that help detect stale generated indexes during development, but `loadIndex` currently parses the JSON and returns it as a `SearchIndex` without runtime schema or model/dimension validation. A stale, malformed or incompatible index can fail later during search. Add explicit index metadata validation and a clear rebuild error before expanding the corpus or changing embedding models.

### Recommended improvements

- **Model-load failure recovery.** The provider memoizes lazy model-loading promises. If a model download/load rejects, the rejected promise can remain cached for the process lifetime. Reset failed initialization promises so a later request can retry, and test this behavior.
- **Embedding truncation visibility.** The embedding model has a 256-token input limit. Measure and report how often chunk text is truncated, and ensure the indexed representation and query path use compatible tokenization.
- **Keyword search normalization.** The roadmap already identifies stemming as a gap. Add stemming and normalization tests for inflections, punctuation, accents and product identifiers before relying on BM25 for broader corpora.
- **Benchmark breadth.** The original set has 24 questions over a small synthetic corpus. Keep it as a regression fixture, but add held-out and multi-evidence questions before making broad claims about retrieval quality.
- **Index build reproducibility.** Record the chunker version, embedding model identifier, dimensions and corpus fingerprint in index metadata. Make index generation deterministic and fail clearly when committed artifacts are stale.

### Future feature enhancements

- Approximate nearest-neighbor/vector database for larger corpora.
- Incremental indexing and document-level re-embedding.
- Multiple embedding models and a measured migration strategy.
- Multi-document and multi-hop retrieval cases.

## Suggested acceptance criteria

- Index load validates schema, strategy, embedding model, dimensions and corpus/index compatibility.
- A failed model initialization can be retried without restarting the application.
- Retrieval reports include corpus/index identity and disclose truncation.
- A held-out retrieval set includes multi-passage questions.

## Evidence and caveats

The current `loadIndex` implementation directly parses JSON; the provider caches initialization promises; the phase write-up and roadmap document the corpus and benchmark limits. The proposed validation should be implemented before changing the persisted index format.
