# DevBrain

Local-first AI knowledge base with deep Claude Code integration —
and a measurement layer for non-deterministic LLM outputs.

## Problem

Working with LLMs daily, I needed three things at once:

1. A way to version prompts, snippets, and technical context as they
   evolve — Markdown / Git-friendly, not locked into a SaaS.
2. Tooling that lives *inside* my IDE workflow, not in a browser tab.
3. A way to tell whether my prompts actually got better, not just
   "feel better."

Existing tools cover (1) or (2) in isolation. None did (3). I built
DevBrain to do all three.

## What it does

**Storage.** Markdown + YAML frontmatter — plain-text, version-control
friendly, future-proof. Entries split into 4 types: prompts,
technologies, snippets, and reusable blocks (role / context /
instructions / constraints / output / examples / tone).

**Retrieval.** ChromaDB embeddings (Ollama-backed) for semantic
search, MiniSearch as a full-text fallback. Works offline.

**Claude Code integration via MCP.** A 39-tool MCP server exposes
the knowledge base to Claude Code. Tools include batch read, smart
search, batch edit, and validate-changes (typecheck + lint + test
in a single call) — designed to compress multi-turn agent loops
into single round-trips.

**Prompt-improvement pipeline (the part most relevant to performance work):**

- *Composition analyzer.* Structural analysis of a prompt's blocks —
  flags missing roles, redundant constraints, inconsistent tone,
  and incompatible input/output formats between chained prompts.
- *A/B testing with real variables.* Runs N variants against a
  held-out test set, scores outputs against an evaluation prompt,
  reports quality before / after with measurable deltas.
- *Multi-provider model comparison.* Same evaluation can run across
  Anthropic, OpenAI, Google, Ollama, OpenRouter — enabling like-for-like
  model comparison on identical task definitions.

## Tech stack

TypeScript 5 (strict, ES2022) · Electron 33 · React 19 · Tailwind v4 ·
shadcn/ui · Zustand 5 · Vite 6 · ChromaDB · Ollama ·
SQLite (better-sqlite3) · tsyringe (DI) · Zod · pnpm workspaces ·
Turborepo · Vitest 3 · @modelcontextprotocol/sdk

## Architecture notes

- **Monorepo, 5 packages.** `shared` (Zod schemas + a typed IPC
  contract spanning ~149 channels), `core` (28 domain modules behind
  a kernel boundary), `electron` (DI composition root), `renderer`
  (24 pages, 43 Zustand stores), `mcp-server` (21 tools).
- **Strict module boundaries.** Domain modules in `core/` can import
  only from `kernel/`, `di/`, `utils/`, `telemetry/`, the logger, or
  `@devbrain/shared`. Cross-domain imports raise an ESLint error.
  Keeps the dependency graph acyclic at scale; makes the codebase
  refactor-friendly without circular-import surprises.
- **Headless runtime.** `@devbrain/runtime-core` is extracted as a
  standalone bundle so external agents (see [bimAgent](./bimagent.md))
  can run pipelines without Electron.
- **Auto-logging LLM layer.** All LLM providers are auto-wrapped by a
  `LoggingLLMProviderDecorator` at registration time. Every tool_use,
  bash invocation, and file-change is captured into JSONL logs in
  `data/.devbrain-logs/` with structured metadata (phase, traceId).
- **SQLite usage metrics.** Every AI feature call emits to a SQLite
  store with WAL mode and daily aggregations. Telemetry without a
  cloud dependency.

## Why this matters for performance engineering of AI systems

To do load testing or capacity planning of LLM-backed services you
need three primitives that this project already builds:

- **Quality measurement for non-deterministic outputs.** A/B scoring
  with reference variables; quality-before / quality-after deltas.
- **Multi-provider abstraction.** Single call site, multiple backends
  — the foundation of model-comparison and cost / quality tradeoff
  benchmarks.
- **Structured telemetry for AI features.** Per-call logs with phase
  and traceId — exactly what you need to attribute latency and cost
  across an agent's lifecycle.

These are the same primitives a perf-engineer needs to answer
"how many concurrent users can this AI feature support, at what
quality, at what cost." I'm building them as a working tool, not
as a paper benchmark.

---

*Source code is private. Demos, screenshots, and implementation
deep-dives — on request.*
