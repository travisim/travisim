<div align="center">

# Travis Sim

**Building tools for agent memory and self-improving systems.**

[MemoryAudit](https://github.com/travisim/awesome-self-improving-agents) ·
[Latest release](https://github.com/travisim/awesome-self-improving-agents/releases/latest) ·
[Methodology](https://github.com/travisim/awesome-self-improving-agents/blob/main/docs/methodology.md) ·
[First audits](https://github.com/travisim/awesome-self-improving-agents/discussions/14)

</div>

### Currently: MemoryAudit

A local, vendor-neutral audit for AI agent memory. Run the same **COF / NIMS /
CSST** scenarios against an agent you supply and get a reproducible JSON report
plus an SVG badge.

- **23 scored cases**, 28 validated scenarios.
- Command agents, Mem0/Zep/Letta adapters, deterministic NIMS filler.
- Every report records dataset SHA-256 hashes, the agent spec, and a timestamp.
- **Not** a model ranking and **not** a leaderboard of uncomputed numbers.

```bash
uvx --from git+https://github.com/travisim/awesome-self-improving-agents memoryaudit selftest
```

[Repository](https://github.com/travisim/awesome-self-improving-agents) ·
[v0.2.1 release](https://github.com/travisim/awesome-self-improving-agents/releases/tag/v0.2.1) ·
[Why vendor benchmarks are hard to compare](https://github.com/travisim/awesome-self-improving-agents/blob/main/docs/methodology.md)

### Also

**[Awesome Self-Improving Agents](https://github.com/travisim/awesome-self-improving-agents)** —
taxonomy, framework registry, and research index for agents that change their
policy from experience: memory, reflection, skill synthesis, self-verification,
and parameter-level learning.

### What I care about

Reproducibility over leaderboards. A score should come with its config, dataset
hashes, and logs — or it is an anecdote.
