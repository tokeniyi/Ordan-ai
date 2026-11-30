# Phase 0 review: Foundation

**Original implementation:** [PR #1](https://github.com/tokeniyi/Ordan-ai/pull/1)  
**Implementation write-up:** [phase-00-foundation.md](../phases/phase-00-foundation.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

The initial chat scaffold, `app/api/chat/route.ts`, the Kilo provider in `lib/ai/provider.ts`, model allow-listing, streaming UI and the original manual verification notes.

## Findings

### Necessary corrections

- **Public-exposure guardrails — conditional release blocker.** The chat endpoint explicitly documents that it has no authentication or rate limit and spends gateway credits per request. Keep the app private or behind appropriate access controls until authentication, abuse controls and request quotas are implemented. Apply the same review to every model-spending endpoint, not only chat. This is already recorded in the roadmap backlog.
- **Automated baseline coverage.** The phase write-up says there were no automated tests at foundation. Later phases added broad test infrastructure, but the foundation's request-validation and stream-error behavior should have explicit regression coverage before substantial route refactoring.

### Recommended improvements

- **Request limits and validation.** Add explicit limits for message count, message size and total request payload, plus tests for malformed and oversized requests. Schema validation alone does not prevent expensive but valid oversized inputs.
- **Provider failure behavior.** Define and test consistent handling for gateway timeouts, provider errors, client cancellation and unavailable models. Keep internal diagnostics server-side and return stable client-safe errors.
- **Model capability metadata.** As model options grow, record supported capabilities (structured output, reasoning, context limit, tool support) alongside the allow-list instead of assuming every model behaves identically.

### Future feature enhancements

- Request-level tracing across prompt construction, provider call, streaming and post-response work.
- Authentication-backed user and conversation ownership.
- Provider abstraction and configurable fallback providers, while preserving the single provider boundary.

## Suggested acceptance criteria

- No public model-spending endpoint is exposed without authentication or a deliberate abuse-control policy.
- Tests cover request validation, oversized input, cancellation and provider failure.
- Client-visible errors are stable and do not expose secrets or provider internals.

## Evidence and caveats

The endpoint's public/no-rate-limit warning is present in the current chat route and the original phase write-up. This review does not claim a production security assessment has been completed.
