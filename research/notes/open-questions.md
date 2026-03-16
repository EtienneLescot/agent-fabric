# Open Questions

1. Which parts of completion validation belong in runtime core versus policy hooks?
2. Is compaction best modeled as a tool, a runtime event, or both?
3. What is the narrowest useful contract for subagent progress and failure aggregation?
4. Does the generic runtime need durable checkpoints, or only a resumability interface?
5. Where should permission decisions be represented: in state, in journal events, or both?