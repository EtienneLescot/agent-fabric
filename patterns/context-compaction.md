# Context Compaction

## Problem

Long-running coding tasks exceed prompt budgets. Compaction needs to be part of the runtime model rather than a hidden prompt trick.

## Generic Form

1. Detect context pressure.
2. Preserve essential task state, journal, and unresolved blockers.
3. Rebuild the execution context with a smaller representation.
4. Continue execution without losing task intent.

## Open Design Question

Should compaction be represented as a runtime event, a dedicated tool, or both?

## Confidence

`medium-confidence convergence`