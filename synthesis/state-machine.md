# State Machine

## Candidate States

- `no_task`
- `running`
- `streaming`
- `waiting_for_permission`
- `waiting_for_input`
- `resumable`
- `idle`
- `completed`
- `failed_terminal`

## Transition Notes

- `running -> streaming`: a long-running tool emits incremental output.
- `running -> waiting_for_permission`: runtime requires explicit approval.
- `running -> waiting_for_input`: runtime cannot continue without user input.
- `running -> resumable`: task pauses but should be recoverable.
- `running -> completed`: only after completion guardrails pass.
- `running -> failed_terminal`: runtime or policy classifies the blocker as terminal.

## Open Question

Whether `streaming` should be a state or a mode layered over `running` remains unresolved.