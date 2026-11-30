# Phase 2 review: Evaluation framework

**Original implementation:** [PR #2](https://github.com/tokeniyi/Ordan-ai/pull/2)  
**Implementation write-up:** [phase-02-evaluation.md](../phases/phase-02-evaluation.md)  
**Operating guide:** [evals.md](../evals.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

The evaluation datasets, deterministic checks, judge rubric/schema, runner, result cache, reports, CLI and the limitations recorded in the phase write-up.

## Findings

### Necessary corrections

- **Do not treat judge scores as ground truth.** The phase itself records that the judge is uncalibrated against human ratings and has shown leniency. Any release or architecture decision must combine deterministic evidence, retrieval/faithfulness metrics where relevant, and human review for high-impact changes. A high judge score alone is not a correctness guarantee.

### Recommended improvements

- **Judge calibration set.** Create a small, versioned set of answers with known human ratings, including intentionally incorrect, incomplete and unsupported answers. Track judge/human agreement and disagreements.
- **Repeated runs and uncertainty.** The current phase reports single-run comparisons and explicitly notes that small differences may be noise. Add configurable repetitions and report dispersion or confidence intervals for stochastic model behavior.
- **Dataset governance.** Version datasets and document why each case exists, what regression it protects against and whether it is part of tuning or held-out evaluation. Avoid repeatedly tuning prompts against the same final test set.
- **Cache identity and invalidation.** Document the exact inputs included in each cache key and test invalidation when the model, prompt version, judge rubric, dataset or relevant execution settings change. Keep cached artifacts distinguishable from fresh provider results.
- **Cost accounting.** In `features/evals/run.ts`, `costOf` returns `0` when `usage.raw.cost` is absent or not numeric. That makes unavailable cost indistinguishable from a genuine zero-cost call. Represent missing cost as unknown, and distinguish free-tier observed cost from estimated production cost.
- **Failure reporting.** Keep rate limits, provider errors, malformed judge output and skipped cases separately visible in summaries so a partial run cannot be mistaken for a complete passing run.

### Future feature enhancements

- A/B evaluation dashboard with trend lines across phase releases.
- Human annotation workflow and adjudication of judge disagreements.
- Evaluation of multi-turn sessions and end-to-end request cost, not only isolated answer calls.
- Additional metrics for latency percentiles, cache hit rate, retrieval quality and groundedness.

## Suggested acceptance criteria

- The report states whether a run is complete, partial or failed.
- Model, prompt, judge, dataset and rubric versions are part of reproducible run metadata.
- At least one judge calibration report exists before scores are used as a release gate.
- Repeated-run summaries make small/noisy differences visible.

## Evidence and caveats

The phase write-up documents one answer model, one judge model, 20 core cases, single-run limitations and the need for human calibration. Recommendations above are future validation work, not claims that the current runner is incorrect.
