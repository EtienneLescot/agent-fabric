# Runtime State Machine

## Problem

Transcript text alone is not a reliable control plane. The runtime and the UI need explicit state.

## Candidate States

- `idle`
- `running`
- `streaming`
- `waiting_for_permission`
- `waiting_for_input`
- `compacting`
- `resumable`
- `completed`
- `failed_terminal`

## Why It Matters

- Makes UI state reliable.
- Improves pause and resume behavior.
- Supports policy evaluation and telemetry.

## Confidence

`medium-confidence convergence`