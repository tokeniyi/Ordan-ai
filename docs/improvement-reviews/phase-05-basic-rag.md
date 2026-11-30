# Phase 5 review: Basic RAG

**Original implementation:** [PR #5](https://github.com/tokeniyi/Ordan-ai/pull/5)  
**Implementation write-up:** [phase-05-basic-rag.md](../phases/phase-05-basic-rag.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

The Kestrel retrieval adapter, passage construction, grounding prompt, citation parsing/rendering, source metadata, history citation handling and RAG evaluation/judging.

## Findings

### Necessary corrections

- **Treat retrieved text as untrusted input before accepting user-supplied corpora.** The current Kestrel corpus is a fixed sample, but the architecture is intended to grow. Before ingestion of external or user-controlled documents, add prompt-injection defenses, source trust boundaries and tests proving document instructions cannot override system policy. Do not interpret the current static-corpus implementation as a secure arbitrary-document ingestion system.

### Recommended improvements

- **Knowledge-base boundary.** The current adapter and prompt are Kestrel-specific. Move corpus identity, retrieval settings and grounding instructions behind a knowledge-base interface before adding a second corpus; avoid spreading Kestrel-specific assumptions across route and prompt code.
- **Faithfulness judge calibration.** The original run scored faithfulness 5.0 for every case. Add deliberately unsupported-answer fixtures and human-reviewed examples to prove the judge can detect violations.
- **Citation validation.** Expand tests for malformed, duplicate, out-of-range and citation-like text inside code/quoted passages. Preserve the current behavior that invalid source numbers are visibly distinguished.
- **Retrieval failure semantics.** Define whether missing/empty indexes, unavailable embedding models and no relevant passages are distinct outcomes. Expose safe diagnostics in the UI and keep provider details server-side.
- **Access control for future private knowledge.** If corpora become user- or organization-specific, enforce authorization before retrieval and ensure caches/indexes cannot cross tenant boundaries.

### Future feature enhancements

- Document ingestion pipeline with parsing, metadata, chunk lineage and incremental re-indexing.
- Multiple knowledge bases with per-source permissions and collection selection.
- Hybrid and metadata-filtered retrieval, only when corpus-specific evaluations justify them.
- RAG observability: retrieved passages, ranking changes, citation coverage and groundedness traces.

## Suggested acceptance criteria

- A documented trust model exists before arbitrary documents are accepted.
- Tests demonstrate prompt-injection content cannot change system instructions.
- Knowledge-base selection and access checks are centralized.
- Judge calibration includes known unsupported answers and citation edge cases.

## Evidence and caveats

The phase write-up describes a single synthetic Kestrel help centre and records perfect faithfulness scores on its 20-case run. This review does not claim that the current static sample is exposed to hostile uploads.
