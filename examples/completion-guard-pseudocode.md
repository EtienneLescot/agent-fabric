# Completion Guard Pseudocode

```ts
function validateCompletion(task: Task, attempt: CompletionAttempt): CompletionDecision {
  const reasons: string[] = [];

  if (taskHasUnresolvedFailures(task)) reasons.push('unresolved_tool_failures');
  if (taskHasOpenRequirements(task)) reasons.push('open_required_actions');
  if (!attemptIncludesVerification(attempt)) reasons.push('missing_verification');

  return {
    accepted: reasons.length === 0,
    reasons,
  };
}
```