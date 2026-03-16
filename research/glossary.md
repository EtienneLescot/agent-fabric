# Glossary

## Runtime

The execution layer that manages task progression, tool invocation, failure handling, completion gating, and state transitions.

## Orchestration

The broader coordination of tasks, flows, or agents. In this repo, orchestration may sit above the runtime and is not assumed to define the runtime itself.

## Task

A unit of user-intended work that may span multiple turns, tool calls, retries, and context-management events.

## Turn

A single cycle of model output, runtime interpretation, tool execution, and feedback reinjection.

## Tool Call

An explicit request to execute an external capability such as a shell command, file edit, search, or network operation.

## Tool Result

The structured outcome of a tool call, including success, failure, output, metadata, and any retry-relevant details.

## Completion Attempt

An explicit request by the model or runtime to mark the task as done, subject to runtime validation.

## Recovery Attempt

A follow-up action triggered after a failure, incomplete state, or rejected completion.

## Stop Hook

A policy interception point that can inspect or alter behavior when the runtime is about to stop or accept completion.

## Non-Blocking Ask

A user-facing request or permission checkpoint that does not terminate the broader task lifecycle and may be resumed cleanly.

## Subagent

A bounded agent invocation delegated from a parent task, usually with a narrower tool set, role, or objective.

## Compaction

The process of reducing task context while preserving enough state and evidence to continue execution reliably.

## Checkpoint

A resumable runtime snapshot or equivalent state boundary that enables continuation after pause, failure, or compaction.

## Durable Execution

Execution that persists enough state to survive process restarts or deliberate pauses.

## Policy Layer

A deterministic or hybrid rules layer that evaluates tool use, completion, permissions, or other runtime boundaries.

## Product Shell

The surrounding product UX, commands, settings, and presentation choices built on top of the runtime.