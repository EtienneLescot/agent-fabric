# System Review Template

## Summary

- What the system is.
- Who it is for.
- Open-source status.
- Why it matters for runtime analysis.

## Runtime Loop

- Main execution cycle.
- Phase model, if any.
- How tool results re-enter the loop.

## Completion Semantics

- How completion is triggered.
- What blocks completion.
- Whether completion can be resumed or challenged.

## Failure Handling

- Tool failure model.
- Model or stream failure model.
- Retry behavior.

## State Model

- Explicit states.
- User-required actions.
- Distinction between pause, wait, running, and completed.

## Context Handling

- Summarization or compaction behavior.
- Retry path for context-window failure.
- Persistence or resume behavior.

## Subagents

- Delegation model.
- Tool bounds.
- Progress and aggregation semantics.

## Policies And Hooks

- Pre-tool hooks.
- Post-tool hooks.
- Stop or completion hooks.

## UI Coupling

- How runtime state appears in the UI.
- Streaming behavior.
- Telemetry and journaling.

## Extensibility

- Tools.
- Skills.
- Commands.
- Plugins.
- Policies.

## Extracted Reusable Patterns

- Only list patterns that appear generic.

## Non-Transferable Product Specifics

- List product artifacts that should not be elevated into the generic runtime.

## Final Take

- What to copy.
- What to avoid.
- Confidence level.
- Open questions.