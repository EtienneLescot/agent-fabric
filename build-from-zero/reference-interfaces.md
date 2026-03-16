# Reference Interfaces

```ts
export interface Task {
  id: string;
  goal: string;
  state: AgentState;
  journal: JournalEvent[];
  requiredActions: RequiredAction[];
}

export interface ToolCall {
  id: string;
  name: string;
  input: unknown;
}

export interface ToolResult {
  callId: string;
  status: 'success' | 'failure';
  payload?: unknown;
  errorType?: string;
  retryable?: boolean;
}

export interface CompletionAttempt {
  summary: string;
  verification: string[];
}

export interface RuntimePolicyHook {
  beforeTool?(call: ToolCall, task: Task): Promise<void>;
  afterTool?(result: ToolResult, task: Task): Promise<void>;
  beforeComplete?(attempt: CompletionAttempt, task: Task): Promise<void>;
}
```