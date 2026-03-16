# Journal And Telemetry

## Problem

Raw transcripts are a weak basis for control, debugging, and replay. A runtime journal provides a more reusable execution record.

## Candidate Journal Events

- task created,
- turn started,
- tool requested,
- tool completed,
- completion attempted,
- completion rejected,
- compaction performed,
- required action raised,
- task completed.

## Why It Matters

Journaling supports replay, analytics, resumability, and UI synchronization without relying on transcript parsing alone.

## Confidence

`emerging but unstable`