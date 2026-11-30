# Phase 1 review: Prompt engineering

**Original implementation:** [PR #2](https://github.com/tokeniyi/Ordan-ai/pull/2)  
**Implementation write-up:** [phase-01-prompt-engineering.md](../phases/phase-01-prompt-engineering.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

The prompt library and builder, prompt selection in chat/compare, structured follow-up generation and the phase's manual comparison results. PR #2 introduced both phases 1 and 2.

## Findings

### Necessary corrections

- **No immediate phase-specific blocker identified in the reviewed scope.** The route rejects unknown prompt IDs, and template variables with no supplied value throw instead of silently reaching the model. Existing limitations are documented.

### Recommended improvements

- **Explicit default prompt identity.** The prompt library documentation says the first entry is the default. The code exports `DEFAULT_PROMPT_ID`, but derives it from `PROMPTS[0].id`. Decouple the selected default from registry ordering and test that the intended prompt remains the default after reordering.
- **Template validation.** Add tests for malformed/unresolved placeholders, repeated placeholders and unused variables. The current builder replaces recognized `{{name}}` placeholders and throws when a recognized variable has no value, but does not establish a complete validation contract for malformed template syntax.
- **Suggestion model and cost policy.** `features/suggestions/generate.ts` uses `DEFAULT_MODEL` rather than the model selected for the main answer. Document this as intentional or pass an explicit model policy; add latency, failure and cost measurements for this extra call.
- **Prompt-version traceability.** Ensure evaluation result records and any future persisted conversations retain the exact prompt ID and version used, not just a display label.
- **Structured output edge cases.** Test provider refusals, empty arrays, duplicate suggestions, excessively long strings and schema failures. The schema constrains the output shape, while the post-processing currently trims, filters empty strings and caps the list at three.

### Future feature enhancements

- A prompt editor with draft/publish states and immutable prompt versions.
- Prompt experiments with repeat runs, per-category comparisons and promotion/rollback of a default.
- Reusable prompt components or parameter schemas when multiple features need shared instructions.

## Suggested acceptance criteria

- Registry order cannot change the default prompt.
- Prompt templates have a documented validation contract and unit tests.
- Model selection for suggestions is explicit and observable.
- Every evaluated answer can be traced to an immutable prompt version.

## Evidence and caveats

The current `features/prompts/index.ts` exports `DEFAULT_PROMPT_ID = PROMPTS[0].id`; the prompt builder and suggestion generator were inspected in the current source. This review does not claim a prompt editor or runtime prompt management exists.
