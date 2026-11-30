# Ordan AI documentation

This is the documentation entry point for engineers and AI agents. Follow the reading path below rather than guessing where a feature is implemented.

## Start here

| If you need to... | Start with |
| --- | --- |
| Understand the project and its current phase | [Roadmap and progress](roadmap.md) |
| Understand the code layout and runtime flow | [Architecture](architecture.md) |
| Set up the repository and follow its engineering rules | [Agent and contributor guide](../AGENTS.md) |
| Understand how quality is measured | [Running evaluations](evals.md) |
| Understand a completed phase | Its implementation write-up in [phases](phases/), then its [retrospective review](improvement-reviews/README.md) |
| Plan a future phase | Its phase folder and the [documentation standard](phases/DOCUMENTATION-STANDARD.md) |

## Repository-wide guides

- [Architecture](architecture.md): module boundaries, request flow, integration points and how to add a feature.
- [Roadmap and progress](roadmap.md): phase status, measured outcomes and outstanding backlog.
- [Running evaluations](evals.md): commands, datasets, metrics and reports.
- [Improvement review register](improvement-reviews/README.md): retrospective findings for completed phases.
- [Phase documentation standard](phases/DOCUMENTATION-STANDARD.md): required structure and maintenance rules for phase documents.

## Phase index

| Phase | Topic | Status | Implementation write-up | Review / next-step plan |
| --- | --- | --- | --- | --- |
| 0 | Foundation | Done | [Write-up](phases/phase-00-foundation.md) | [Review](improvement-reviews/phase-00-foundation.md) |
| 1 | Prompt engineering | Done | [Write-up](phases/phase-01-prompt-engineering.md) | [Review](improvement-reviews/phase-01-prompt-engineering.md) |
| 2 | Evaluation | Done | [Write-up](phases/phase-02-evaluation.md) | [Review](improvement-reviews/phase-02-evaluation.md) |
| 3 | Conversation history | Done | [Write-up](phases/phase-03-conversation-history.md) | [Review](improvement-reviews/phase-03-conversation-history.md) |
| 4 | NLP pipeline | Done | [Write-up](phases/phase-04-nlp-pipeline.md) | [Review](improvement-reviews/phase-04-nlp-pipeline.md) |
| 5 | Basic RAG | Done | [Write-up](phases/phase-05-basic-rag.md) | [Review](improvement-reviews/phase-05-basic-rag.md) |
| 6 | Advanced RAG | Done | [Write-up](phases/phase-06-advanced-rag.md) | [Review](improvement-reviews/phase-06-advanced-rag.md) |
| 7 | Cost and caching | Planned | [Implementation plan](phases/phase-07-cost-and-caching/implementation.md) | [Future improvements](phases/phase-07-cost-and-caching/future-improvements.md) |

## How to navigate a phase

For a completed phase, read in this order:

1. Original implementation write-up — what was intended, built, measured and learned.
2. Original pull request — why the change was made and the exact files changed.
3. Retrospective review — what should be corrected, improved or considered later.
4. Current source and tests — the source of truth for present behavior.

For a planned or active phase, read its implementation plan first, then its future-improvements document. Update both as decisions change and replace planned language with verified implementation facts only after the code is merged.
