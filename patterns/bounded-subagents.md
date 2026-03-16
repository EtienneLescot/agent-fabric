# Bounded Subagents

## Problem

Delegation is useful, but unconstrained delegation makes state, permissions, and failure handling harder to reason about.

## Generic Form

A subagent run should declare:

- objective,
- tool subset,
- success condition,
- reporting format,
- failure propagation behavior.

## Why It Matters

Bounded delegation preserves observability and keeps the parent runtime in control of completion semantics.

## Confidence

`medium-confidence convergence`