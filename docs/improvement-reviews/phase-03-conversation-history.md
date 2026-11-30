# Phase 3 review: Conversation history

**Original implementation:** [PR #3](https://github.com/tokeniyi/Ordan-ai/pull/3)  
**Implementation write-up:** [phase-03-conversation-history.md](../phases/phase-03-conversation-history.md)  
**Review status:** Reviewed; findings are proposals, not implemented fixes.

## What was reviewed

The history planner and preparation flow, rolling-summary call, browser persistence, chat index, context metadata and the phase's multi-turn evaluation.

## Findings

### Necessary corrections

- **Summary failure must be an explicit product behavior.** In `features/history/prepare.ts`, a non-abort summary error is caught and the request continues with the retained messages and previous summary. The newly evicted turns are therefore absent from the model context for that answer. The code records `summaryFailed`, but the UI/UX and recovery contract should make this loss visible or use a safer fallback when feasible. This matters for correctness in long conversations.

### Recommended improvements

- **Persistence consistency.** `saveChat` writes the per-chat record and the chat-list index as separate localStorage operations. A quota or storage failure between writes can leave an orphaned chat or a stale list entry. Add recovery/reconciliation tests and make partial-write behavior explicit.
- **Stored-data validation and migration.** Reads currently parse JSON and check only a limited shape (for example, that messages is an array). Validate persisted records and introduce a versioned migration path before the message schema evolves further.
- **Storage quota visibility.** The storage layer returns false when a write fails, but the application should surface a clear, recoverable warning rather than silently losing the latest save.
- **Token-estimation accuracy.** Keep the estimator conservative and compare it against provider usage across supported models. The current fixed budget and approximate estimates are not model-specific.
- **Summary quality regression tests.** Add cases for conflicting facts, user preferences, corrections, dates, entities and instructions that must survive multiple summarization cycles.

### Future feature enhancements

- Server-side conversation storage and cross-device synchronization, with account ownership and retention controls.
- Search, rename, export and import for saved conversations.
- Model-generated titles with a deterministic fallback.
- Undo/confirmation for checkpoint restoration.

## Suggested acceptance criteria

- A failed summary is visible and does not silently create a misleading impression that all relevant history was retained.
- Persistence tests cover partial writes, quota errors, malformed records and schema migrations.
- Multi-turn tests verify that key facts survive repeated summary compaction.

## Evidence and caveats

The summary failure path and two-step localStorage writes were inspected in current source. Server-side storage and cross-device behavior are future product features, not current capabilities.
