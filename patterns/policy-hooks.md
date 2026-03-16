# Policy Hooks

## Problem

Product-specific rules should not all live inside the generic runtime core.

## Generic Form

Useful interception points include:

- pre-tool,
- post-tool,
- pre-completion,
- subagent-start,
- subagent-finish,
- compaction-trigger.

## Design Principle

The runtime should define when hooks run and what they can inspect. The product shell should define many of the policies themselves.

## Confidence

`medium-confidence convergence`