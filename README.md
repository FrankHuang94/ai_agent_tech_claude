# AI Agent Core Technologies — Structured Technical Reference

A structured technical and competitive reference on the core technologies behind
autonomous AI agents: the architecture layers, the engineering challenges at each
layer, the roadmap direction, and the competitive/standards landscape as of
**early December 2026** (updated from the original July 2026 snapshot, with November and December 2026 refreshes).

This is an **internal technical reference**, not a product roadmap or a single
company's strategy document. It is organized as one Markdown file per technical
category, backed by generated charts (matplotlib) and native GitHub-rendered
Mermaid diagrams. Every competitive claim is tagged with a confidence level and a
delivery-maturity label (see [methodology](sections/17-appendix-glossary-methodology.md)).

> **Generation date:** 2026-07-22 (original snapshot) · **Last updated:** 2026-12-03 (previous update 2026-11-04)
> **Scope:** 15 technical categories + executive summary + master database + appendix (17 files)
> **Total length:** ~150,000 words across all section files
> **Master database:** 196 deduplicated companies/entities across 15 categories ([CSV](assets/data/master_competitive_database.csv))
> **Visuals:** 34 generated charts + native Mermaid diagrams in every section
> **中文版 (Chinese):** a Simplified Chinese reference translation is in [`zh-CN/`](zh-CN/README.md) — 仅供参考，以英文原文为准

---

## December 2026 update

A one-month refresh (November 4 – December 3, 2026). Each of §02–§15 gained a
**"What changed since November 2026 (December 2026 update)"** log above the November log and a
**"Sources (December 2026 update)"** list; several November claims were corrected (and the corrections
flagged), affected charts were regenerated, and the master database grew from 178 to 196 entities
(18 added, 55 revised). Headlines (details and confidence tags in §01):

- The hyperscalers turned the agent control plane into an identity-and-cost layer: Microsoft Ignite
  (Agent 365 shadow-agent discovery and per-agent cost management, an MCP Firewall preview, Entra Agent
  ID) and AWS AgentCore (identity, per-fleet cost visibility, Strands-based runtime).
- Point releases (Claude Fable 5.2, GPT-6.2, Gemini 4 Neon, Qwen4-Max) competed on cost per long-running
  task; scores on harder benchmarks increasingly depend on the harness (e.g., Terminal-Bench 4.1 led by a
  multi-model router).
- Corrections: OSWorld full-task completion is ~44%, not ~21%; Arize was acquired by Dynatrace; Fin
  (formerly Intercom) is now part of Salesforce.
- MCP turned two (5B+ SDK downloads, a fixed six-month spec cycle, next spec 2027-03-30); the first
  mainstream agent checkouts arrived (ChatGPT Wallet, Gemini via AP2) with a human approving each purchase.

## November 2026 update

Every section was refreshed with developments from late July to early November 2026. Each of
§02–§15 now opens with a dated, source-linked **"What changed since July 2026"** log and closes with a
**"Sources (November 2026 update)"** list; outdated claims were revised in place, competitive tables
and roadmaps were updated, affected charts were regenerated, and the master database grew from 149 to
178 entities. Headlines (details and confidence tags in §01):

- A new frontier-model generation (Claude 5.x, GPT-6, Gemini 4) made reasoning always-on; SWE-bench
  Verified saturated (~95–97%) and is giving way to harder suites such as Terminal-Bench 4.0.
- MCP's `2026-07-28` spec made the protocol stateless, and A2A joined MCP in the Linux Foundation's
  Agentic AI Foundation (August 2026). Correction: IBM's ACP had already merged into A2A in 2025.
- Consolidation hit the scaffolding layers: SpaceX bought Cursor ($60B), Microsoft archived AutoGen,
  and eval/observability, agent-security and non-human-identity startups were acquired by data,
  security and identity incumbents and by model labs.
- Prompt injection, evaluation and long-horizon planning remain the top three places agents break.

---

## How to read this

Every section distinguishes three delivery states for every technology claim:

- **shipped-reliable** — generally available, documented, used in production by third parties.
- **demoed-brittle** — shown publicly or in preview; works in curated conditions, known reliability gaps.
- **research-only** — paper, prototype, or internal demo; not a supported product.

Roadmap and capability claims additionally carry a **confidence level**:
`official` (vendor announcement/docs), `inferred` (papers/job posts/talks), or
`speculative`. The full methodology is in Section 17.

---

## Table of contents

| # | Section | Focus |
|---|---|---|
| 01 | [Executive Summary](sections/01-exec-summary.md) | Cross-category challenge map; which layers are solved, bottlenecked, or contested |
| 02 | [Agent Orchestration Frameworks](sections/02-orchestration-frameworks.md) | LangGraph, CrewAI, AutoGen, LlamaIndex; graph vs. linear execution; state management |
| 03 | [Memory Systems](sections/03-memory-systems.md) | Short-term context, long-term/episodic memory, vector/graph/hybrid stores |
| 04 | [Tool Use and Function Calling](sections/04-tool-use-function-calling.md) | Schema standards, tool-selection reliability, structured output, error recovery |
| 05 | [Planning and Reasoning](sections/05-planning-reasoning.md) | ReAct, tree search, reflection, long-horizon decomposition |
| 06 | [Multi-Agent Coordination](sections/06-multi-agent-coordination.md) | MCP, A2A, delegation and role specialization, coordination failure modes |
| 07 | [Retrieval and Knowledge Grounding](sections/07-retrieval-knowledge-grounding.md) | Agentic RAG, knowledge freshness, hybrid retrieval |
| 08 | [Computer-Use and Browser Agents](sections/08-computer-use-browser-agents.md) | Screen understanding, action reliability, sandboxing |
| 09 | [Coding Agents](sections/09-coding-agents.md) | Autonomous dev agents, execution safety, human-in-the-loop review |
| 10 | [Voice and Multimodal Agents](sections/10-voice-multimodal-agents.md) | Real-time voice architecture, multimodal I/O, latency |
| 11 | [Evaluation and Observability](sections/11-evaluation-observability.md) | Benchmarks and their limits, tracing, production monitoring, regression detection |
| 12 | [Guardrails, Safety, and Security](sections/12-guardrails-safety-security.md) | Prompt injection, exfiltration, permissioning, sandboxing |
| 13 | [Agent Identity and Authentication](sections/13-agent-identity-authentication.md) | OAuth-for-agents, delegated credentials, agentic payments |
| 14 | [Enterprise Agent Platforms](sections/14-enterprise-agent-platforms.md) | Agentforce, Copilot Studio, ServiceNow, vertical platforms |
| 15 | [Standards and Interoperability](sections/15-standards-interoperability.md) | MCP/A2A status, consolidation path, historical analogues |
| 16 | [Master Competitive Database](sections/16-master-competitive-database.md) | Consolidated 196-entity table; CSV export; summary charts |
| 17 | [Appendix: Glossary and Methodology](sections/17-appendix-glossary-methodology.md) | Terms; confidence-level methodology |

---

## Repository structure

```
.
├── README.md                     # this file
├── sections/                     # one markdown file per section (01–17)
├── zh-CN/                        # Simplified Chinese reference translation (README + sections/)
├── assets/
│   ├── charts/                   # generated chart images (PNG) referenced by sections
│   └── data/                     # CSV/JSON backing each chart + master database
│       ├── master_competitive_database.csv
│       └── SCHEMA.md
└── scripts/                      # Python chart generators + shared chart style
    └── chartstyle.py
```

## Regenerating charts

All charts are generated from data in `assets/data/`. Each section's charts have a
corresponding script in `scripts/`. To regenerate:

```bash
pip install matplotlib pandas numpy
python3 scripts/<section>_charts.py
```

## Caveats

This is a fast-moving field; competitive data is an **early December 2026 snapshot** (refreshing the
original July 2026 snapshot via November and December 2026 updates) and will age. Funding stages, adopter lists, and standards status change monthly. Where a
claim could not be verified to an official source, it is tagged `inferred` or
`speculative` and should be treated accordingly. During the November and December 2026 updates many
primary sites could not be fetched directly, so a larger share of new claims rest on secondary reporting
and carry the `inferred` tag. AWS re:Invent 2026 was still under way at the December cut-off; its full
launch list will be picked up in the next refresh.

The Simplified Chinese translation in `zh-CN/` is provided for reference only; where it differs from
the English text, the English text is authoritative. Charts are not translated.
