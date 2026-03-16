# Guarded Completion

## Problem

Natural-language claims of success are not enough. The runtime needs a separate mechanism for deciding whether the task may actually stop.

## Evidence

- Strong candidate evidence from Cline-style completion tools.
- Strong candidate evidence from Roo Code style completion boundaries.
- Partial evidence from Claude Code stop and task-complete semantics.

## Generic Form

Completion should be accepted only after checking:

1. unresolved tool failures,
2. missing required verification,
3. open todo-like work items,
4. pending user approvals or required actions.

## Tradeoffs

- Increases runtime complexity.
- Reduces false success and premature stopping.

## Confidence

`medium-confidence convergence`