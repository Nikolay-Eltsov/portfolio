# bimAgent

Headless CI agent that triages failed test runs with LLM-driven analysis.

## Problem

CI pipelines for medium-sized .NET / web projects produce .trx test
reports with hundreds of failures per nightly run. Manual triage is
slow, inconsistent across engineers, and most of the time spent is on
deciding *which* failures to look at first — not on actually fixing them.

I wanted an agent that does first-pass analysis: groups related
failures, identifies likely root causes, prioritizes what humans
should look at first.

## What it does

- Consumes .trx test reports (standard MSTest output format) and
  Selenium-style failure artifacts.
- Runs them through a configurable LLM pipeline expressed as a DAG.
- Outputs structured JSON: failure groups, severity, suggested next
  actions, links to relevant logs.
- Fully headless — designed to run as a CI step, not as an
  interactive tool.

## Tech stack

TypeScript · Node 20 (ESM) · `@devbrain/runtime-core/headless` ·
multi-provider LLM (Ollama, Claude Code subscription, Anthropic API,
OpenAI, Google, OpenRouter)

## Design decisions worth noting

**Multi-provider with local-first default.** Production baseline runs
on local Ollama with Qwen 2.5 Coder 32B — zero per-call cost, no
rate limits, works air-gapped. Escalation to Claude or Anthropic API
happens only on high-priority failure classes or where the local
model underperforms on a held-out benchmark. This pattern matters
for capacity planning of AI systems: quality / cost tradeoff is set
per request class, not per agent.

**Resolution priority chain for the LLM provider.** Explicit instance
> provider name + key/endpoint > default. Means tests can inject
mock providers cheaply; production can swap providers without
touching call sites; a single agent binary can run across cloud
and air-gapped environments.

**Custom Node Kinds.** The pipeline DAG accepts arbitrary node types
(e.g. `TRX_PARSE`, `FAILURE_GROUP`) supplied by the host. Lets the
agent be domain-specific without forking the runtime — domain logic
lives outside the engine.

**Bundle-size discipline.** Headless runtime currently ~1.5 MB; target
< 500 KB once kernel boundary work in DevBrain lands. Standalone
agents should ship light enough to drop into a CI image without
inflating container size.

**Defence-in-depth for subprocess MCP.** The agent embeds a stripped-down
MCP subprocess (filesystem-only tools) when running in agent mode.
Recursion is blocked by an environment-variable guard at process
startup, ensuring the agent never spawns the full domain MCP server
inside itself.

## Why this matters for performance engineering of AI systems

The cost / quality / latency tradeoff for LLM-backed services is
exactly the question performance engineering for AI needs to answer:

- which model handles which request class,
- when to escalate from local to cloud,
- how to budget tokens / wall-clock time per request,
- how to detect quality regression across model upgrades without
  baking the answer to "is the new model better" into folklore.

bimAgent forces those decisions into code, in a real working agent
that runs against real CI artifacts — not a synthetic benchmark.

---

*Source code is private. Demos, screenshots, and implementation
deep-dives — on request.*
