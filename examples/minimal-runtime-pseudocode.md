# Minimal Runtime Pseudocode

```ts
while (!task.isTerminal()) {
  const turn = await runtime.nextTurn(task);

  if (turn.type === 'tool_call') {
    const result = await tools.execute(turn.call);
    task = runtime.applyToolResult(task, result);
    continue;
  }

  if (turn.type === 'completion_attempt') {
    const decision = runtime.validateCompletion(task, turn.attempt);
    if (decision.accepted) break;
    task = runtime.rejectCompletion(task, decision);
    continue;
  }

  if (turn.type === 'required_action') {
    task = runtime.pause(task, turn.requiredAction);
    break;
  }
}
```