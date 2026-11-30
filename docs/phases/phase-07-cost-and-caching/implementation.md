# Phase 7: Cost and caching — implementation plan

**Status:** Planned  
**Phase owner:** Ordan AI maintainers  
**Depends on:** Phases 2, 3, 5 and 6

> This is the implementation plan, not a record of completed behavior. Update the implementation sections with actual code paths, measured results and merged PR links when Phase 7 ships. Do not mark a design decision as implemented until the code and tests prove it.

## 1. Goal

Make the cost and latency of an Ordan AI request observable and reduce avoidable model work without changing answer quality. Phase 6 introduced a synchronous query-planning call before RAG retrieval, making per-step usage and latency more important.

## 2. First-version scope

Build a small, measurable foundation before introducing a complex caching system.

### In scope

1. **Request-level usage record**
   - Capture model/provider identity, prompt ID and version, knowledge selection, history strategy, timestamps, input/output/reasoning tokens when available, and estimated cost.
   - Keep unknown usage or pricing explicitly unknown; do not report missing provider usage as zero-cost.
2. **Step-level timing**
   - Measure planning, history summarization, retrieval, answer generation and follow-up suggestion generation separately.
   - Distinguish model time from local CPU work and total request wall-clock time.
3. **Central pricing configuration**
   - Add a versioned price table keyed by exact model ID and token category (input, output, reasoning, cached input where provider reports it).
   - Record the pricing-table version with each cost estimate.
4. **Cache only deterministic, safe model work initially**
   - Start with query-planning results or other clearly repeatable preprocessing calls.
   - Cache keys must include every behavior-affecting input: model ID, system prompt/version, normalized request, relevant conversation turns, settings and cache schema version.
   - Add TTL, bounded storage, hit/miss metrics and a bypass switch.
5. **Evaluation**
   - Compare cache-off and cache-on runs using answer quality, retrieval quality, tokens, latency, cache hit rate and estimated cost.
   - Prove cache invalidation when any key input changes.

### Explicitly out of scope for the first version

- Semantic answer caching.
- Cross-user/shared cache entries.
- Caching full streamed answers.
- Distributed cache infrastructure.
- Automatic model routing based on cost.
- Persisting sensitive conversation text in a shared cache.

## 3. Recommended implementation sequence

1. Trace every model call and identify where usage/latency metadata is available.
2. Define typed request and step telemetry contracts before changing route behavior.
3. Add a no-op/recording instrumentation layer at the provider boundary and feature call sites.
4. Add pricing metadata with tests for unknown models and missing usage fields.
5. Add a bounded exact-match cache for the query planner only, with a clear namespace/version and TTL.
6. Add cache controls and expose aggregate request/step data in the existing context/trace UI.
7. Extend evaluation reports to compare cost and latency with cache disabled/enabled.
8. Document privacy, retention and cache invalidation rules before any cache can contain user-derived text.

## 4. Architecture boundaries

- Provider-specific usage normalization belongs in `lib/ai/provider.ts` or a narrowly scoped provider-adapter module.
- Feature-level instrumentation belongs at the call sites that know the semantic step (planner, summarizer, answer, suggestions).
- Cache mechanics belong in a reusable `features/cache/` or `lib/cache/` module only after the first use case proves the interface.
- The chat route should orchestrate steps, not implement pricing, cache serialization or telemetry storage itself.
- Evaluation code should reuse the same cost and cache contracts as runtime where practical, while keeping test fakes deterministic.

## 5. First-version acceptance criteria

- Each request can report total wall time and per-step durations without blocking token streaming unnecessarily.
- Token counts and estimated costs distinguish measured, estimated and unavailable values.
- Pricing is versioned and unknown model prices are not silently treated as zero.
- Planner cache hit/miss, TTL expiry, bypass and key invalidation have unit tests.
- Cache-off and cache-on evaluation shows no regression beyond an agreed tolerance on held-out cases.
- Cache entries are bounded and have a documented retention policy.
- No cross-user cache sharing is introduced in V1.

## 6. Validation commands

Run the standard checks from the repository root:

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm build
pnpm test:e2e
```

Run the relevant model-backed evaluation only with the required key and within provider rate limits. Record exact command, model IDs, dataset version, run IDs and any unavailable measurements in the completed phase write-up.

## 7. Implementation record — complete when shipped

- PR:
- Merge commit:
- Runtime files:
- Tests added:
- Evaluation run IDs:
- Before/after quality:
- Before/after latency:
- Before/after token usage and estimated cost:
- Cache hit rate:
- Known limitations:
