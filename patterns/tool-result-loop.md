# Tool-Result Loop

## Problem

Coding agents need a repeatable mechanism for converting model intent into tool execution, reintegrating the result, and continuing until the task is actually complete.

## Evidence

- Strongly suggested by Cline.
- Strongly suggested by Roo Code.
- Present in Claude Code style task execution even when wrapped in broader policy surfaces.

## Generic Form

1. Accept user task context.
2. Produce model output.
3. Interpret tool calls or explicit completion attempts.
4. Execute tools.
5. Return structured results to the next turn.
6. Continue until completion is accepted or a required action blocks progress.

## Tradeoffs

- Simpler than full graph orchestration for many coding tasks.
- Requires strong completion and failure semantics to avoid aimless looping.

## Confidence

`high-confidence convergence`