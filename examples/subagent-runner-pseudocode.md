# Subagent Runner Pseudocode

```ts
async function runSubagent(parent: Task, spec: SubagentSpec): Promise<SubagentResult> {
  const child = createChildTask(parent, spec);

  while (!child.isTerminal()) {
    const next = await runtime.nextTurn(child, { tools: spec.allowedTools });
    child.apply(next);
  }

  return summarizeChildResult(child);
}
```