# Phase documentation standard

This standard applies to every new Ordan AI phase. It is written for both software engineers and AI coding agents.

## Required documents

Every phase has two documents in `docs/phases/phase-NN-short-name/`:

1. `implementation.md` — implementation plan before coding; completed implementation record after shipping.
2. `future-improvements.md` — a prioritized, evidence-based roadmap for extending that feature after its first version.

A phase may retain its historical flat write-up for continuity. Do not delete or rewrite a useful historical record simply to fit the new structure. Link it from the phase folder and index.

## Implementation document

Before coding, record status, owner/maintainer, dependencies, problem statement, goals, non-goals, user-visible behavior, existing architecture, exact integration points, proposed V1 architecture, data flow, module responsibilities, data contracts, configuration, external dependencies, failure modes, security/privacy boundaries, fallback behavior, test plan, measurable acceptance criteria, rollout and rollback approach.

After implementation, update the same document with actual files/modules, decisions and deviations with reasons, commands run and exact test outcomes, evaluation run IDs and before/after metrics, known limitations, operational notes and merged PR/commit links.

## Future-improvements document

For every proposal, record the problem/opportunity, evidence or clearly labeled hypothesis, expected benefit and trade-offs, dependencies and affected modules, risks/questions, suggested priority and measurable acceptance criteria. Group by stage or theme. Separate corrections from optional enhancements. Do not describe speculation as committed work.

## Finding classifications

- **Necessary correction:** required for correctness, security, safety or reliability in a stated operating context. State whether it is a release blocker or conditional.
- **Recommended improvement:** improves maintainability, reliability, performance, test quality or operability without blocking the documented scope.
- **Future feature enhancement:** adds capability or materially expands scope.

Classification and priority are separate. Use P0/P1/P2 only when evidence supports urgency.

## Evidence rules

- Link the original PR and exact source paths, tests, evaluation reports or observations.
- Distinguish observed facts from assumptions and proposals.
- Record the commit/branch context reviewed when practical.
- Never invent test results, performance figures or API behavior.
- State what validation remains when a claim has not been tested.
- Keep current source code as the source of truth.

## Navigation and maintenance

- Add phases to `docs/README.md` and `docs/roadmap.md`.
- Update `docs/architecture.md` when module boundaries or request flow change.
- Update `AGENTS.md` when workflow rules, commands or agent pitfalls change.
- Link retrospective reviews from the phase index.
- Keep filenames stable, use relative links and prefer one authoritative explanation per subject.

## Completion checklist

- [ ] Implementation document distinguishes plan from shipped behavior.
- [ ] Future-improvements document contains classified, justified next steps.
- [ ] Tests and evaluations are recorded with exact outcomes.
- [ ] PR and relevant source paths are linked.
- [ ] Roadmap and documentation index are updated.
- [ ] Architecture and agent instructions are updated if affected.
- [ ] A new engineer or agent can identify where to start, what not to change and how to verify the work.
