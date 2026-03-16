# Layering

## Proposed Boundary

The coding-agent runtime contract should sit:

- above low-level SDKs such as Vercel AI SDK, OpenAI Responses, Anthropic tool-use surfaces, or equivalent model transports,
- below graph runtimes, workflow engines, planner layers, or domain-specific shells,
- beside policy engines and hook systems that extend behavior at runtime boundaries.

## Reasoning

- Low-level SDKs do not fully define completion, recovery, or state semantics.
- Heavy orchestration systems solve a broader class of problems than a coding-agent runtime needs by default.
- Coding agents repeatedly need a narrower contract that can later be embedded into larger systems.