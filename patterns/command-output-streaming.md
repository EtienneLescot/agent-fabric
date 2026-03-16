# Command Output Streaming

## Problem

Coding agents frequently run commands that produce incremental output. The runtime must represent that state without confusing it with completion or hard blocking.

## Generic Form

- Start command execution.
- Stream partial output.
- Allow user inspection or intervention.
- Decide whether the runtime remains actively running, passively waiting, or requires a follow-up turn.

## Confidence

`high-confidence convergence`