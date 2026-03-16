# Agent Fabric

Patterns, contracts, and architecture for coding-agent runtimes.

Agent Fabric studies whether modern coding agents are converging on a shared runtime behavior contract even though they do not share one standard implementation. The working thesis is that the convergence is real, but it lives at the level of execution semantics such as tool-result loops, guarded completion, recoverable failures, state machines, context compaction, bounded subagents, and policy insertion points.

## Current View

If this repository had to make one opinionated claim today, it would be this:

Modern coding agents are converging on a runtime pattern built around a tool-result loop with explicit completion, recoverable failures, inspectable runtime state, and policy interception at tool and stop boundaries.

The current best candidate for the emerging standard shape is:

1. a `Task` persists across many turns,
2. each `Turn` produces tool calls, recovery actions, or a completion attempt,
3. tool failures stay in-band as structured inputs to the next turn,
4. completion is a privileged runtime action, not just assistant text,
5. runtime state is exposed separately from the transcript,
6. compaction and resumability are runtime responsibilities,
7. subagents are bounded, observable, and optional,
8. hooks and policy layers sit around the core loop rather than inside every product-specific rule.

The most standardizable parts today appear to be the tool-result loop, explicit completion, recoverable tool failures, and command-output streaming. The runtime contract proposed by this repo is an attempt to formalize those recurring behaviors without overfitting to any one product shell.

```mermaid
flowchart TD
	A[User creates or resumes task]
	B[Runtime owns task state]
	C[Model produces next turn]
	D{Tool call?}
	E[Execute tool]
	F[Structured tool result]
	G{Completion attempt?}
	H[Run completion guardrails]
	I{Accepted?}
	J[Task completed]
	K[Reject completion and reinject feedback]
	L{Context pressure or pause?}
	M[Compact or checkpoint]
	N[Resume with preserved task state]
	O[Policy and hooks can intercept tool use or stopping]

	A --> B --> C
	C --> D
	D -->|yes| E --> F --> O --> G
	D -->|no| G
	G -->|yes| H --> I
	I -->|yes| J
	I -->|no| K --> L
	G -->|no| L
	L -->|yes| M --> N --> C
	L -->|no| C
```

For the shortest path through the repo:

1. start with [synthesis/executive-summary.md](synthesis/executive-summary.md),
2. then read [patterns/README.md](patterns/README.md),
3. then read [synthesis/standardization-view.md](synthesis/standardization-view.md).

## What This Repo Is

- A research and design repository about coding-agent runtime behavior.
- A comparative survey of open-source and adjacent agent systems.
- A pattern catalog that extracts reusable runtime primitives from multiple implementations.
- A synthesis effort aimed at defining a generic runtime layer above model and tool SDKs and below heavier orchestration frameworks.

## What This Repo Is Not

- Not a generic AI framework for every domain.
- Not a benchmark-only repository.
- Not a clone of any commercial agent.
- Not an implementation-first codebase.
- Not a domain-specific workflow repo.

## Core Questions

1. What runtime behaviors recur across modern coding agents?
2. Which of those behaviors are generic rather than product-specific?
3. What is the minimal runtime state machine that still supports robust agent execution?
4. How should completion, recovery, compaction, permissions, and delegation be modeled?
5. Can those behaviors be expressed as a reusable contract independent of any single SDK or orchestration framework?

## Current Findings Snapshot

- Explicit completion attempts appear to be a high-confidence convergence pattern.
- Recoverable tool failure handling appears more reusable than fatal-error handling.
- Runtime state often needs to be modeled separately from the raw transcript.
- Context compaction is increasingly a runtime concern rather than an ad hoc patch.
- Subagents are useful when bounded by role, tool surface, and reporting obligations.
- Policies and hooks appear to be a better home for product-specific rules than the runtime core.

## Corpus Under Review

Tier 1 core references:

- Roo Code
- Cline
- Claude Code

Tier 2 comparators:

- GitHub Copilot
- Cursor
- Kilo Code
- OpenCode
- Continue
- Aider
- OpenHands

Tier 3 runtime neighbors:

- Vercel AI SDK
- LangGraph
- Mastra
- OpenAI Responses and Agents patterns
- Anthropic SDK and Claude Code SDK patterns

## Repository Map

- [research/corpus.md](research/corpus.md): systems in scope, review depth, and current status.
- [research/methodology.md](research/methodology.md): evidence rules and interpretation criteria.
- [patterns/README.md](patterns/README.md): pattern catalog and comparative matrix.
- [synthesis/executive-summary.md](synthesis/executive-summary.md): the fastest overview of the current thesis and standardization view.
- [synthesis/standardization-view.md](synthesis/standardization-view.md): the current opinionated summary of the convergent pattern.
- [synthesis/runtime-contract.md](synthesis/runtime-contract.md): proposed generic runtime contract.
- [synthesis/reference-architecture.md](synthesis/reference-architecture.md): layering and control-flow proposal.
- [build-from-zero/repo-spec.md](build-from-zero/repo-spec.md): implementation-oriented spec for a future runtime repo.

## Confidence Model

Patterns are tagged using these labels:

- `high-confidence convergence`
- `medium-confidence convergence`
- `emerging but unstable`
- `speculative proposal`

## Immediate Priorities

1. Finish Tier 1 reviews with concrete source notes.
2. Build the first comparison matrix from verified implementation evidence.
3. Tighten the boundary between runtime core, policy layers, and product shell.
4. Produce a minimally complete runtime contract draft that another agent can implement.

## Future Direction

If the evidence supports it, this research should converge on a narrow and credible statement: there is no single standard implementation for coding-agent orchestration today, but there is a converging runtime behavior pattern that can be formalized as a reusable contract.