# Recoverable Tool Errors

## Problem

If tool errors terminate the whole run by default, coding agents become brittle. Robust systems need failures to remain in-band so the next turn can recover.

## Evidence

- Strongly suggested by Cline.
- Strongly suggested by Roo Code.
- Strongly suggested by Claude Code style task loops.

## Generic Form

Tool failures should produce structured results containing at least:

- tool identity,
- failure class,
- stderr or equivalent evidence,
- retryability hint,
- optional policy decision.

## Tradeoffs

- Requires typed failure handling or at least useful normalization.
- Enables model-driven recovery without hiding operational reality.

## Confidence

`high-confidence convergence`