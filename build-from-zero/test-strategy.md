# Test Strategy

## Unit Tests

- State transitions.
- Completion validation rules.
- Failure normalization.
- Hook invocation ordering.

## Integration Tests

- Tool-result loop with success path.
- Tool-result loop with recoverable failure.
- Rejected completion followed by recovery.
- Permission pause and resume.
- Subagent aggregation.

## Scenario Tests

- Long-running shell command with streaming output.
- Context compaction under token pressure.
- Resume from persisted journal.

## Non-Goals For Early Testing

- UI snapshot testing.
- Vendor benchmarking.
- Broad prompt-eval suites before semantics are stable.