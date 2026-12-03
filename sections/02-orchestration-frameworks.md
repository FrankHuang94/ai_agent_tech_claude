# 02 — Agent Orchestration Frameworks

*The control plane. How the loop is structured, where state lives, and who won the framework war. Target: 7,000 words. Snapshot July 22, 2026; current as of early December 2026.*

---

## What an orchestration framework actually does

Strip away the marketing and an agent orchestration framework does exactly four
things, and every framework in this section is a different set of opinions about
those four things:

1. **It runs the loop.** Something has to decide "call the model, look at the
   output, if it asked for a tool run the tool, feed the result back, repeat until
   done." That control loop — the agentic loop — is the irreducible core.
2. **It holds state.** Between loop iterations, *something* remembers the
   conversation so far, the intermediate results, the plan, and where in the plan
   we are. How that state is represented is the single biggest design axis.
3. **It connects tools.** The framework marshals the model's requested tool calls
   to actual code (functions, APIs, MCP servers) and marshals results back.
4. **It composes.** Real systems have more than one agent, or one agent with
   sub-routines, or a human in the loop. The framework provides the primitives for
   wiring these together — sequentially, as a graph, as a hierarchy, or as a
   free-for-all conversation.

Everything else — memory backends, retrieval, evaluation hooks, deployment — is
either a plug-in to these four, or a separate product the framework vendor also
sells (LangChain sells LangSmith for evaluation; that is a different layer, covered
in §11).

The reason this layer **commoditized** faster than most is that the agentic loop is
genuinely simple to implement badly and only moderately hard to implement well.
A competent engineer can write a working ReAct loop in fifty lines. The frameworks
earn their keep on the *hard 20%*: durable state across failures, streaming,
human-in-the-loop interruption, deterministic replay for debugging, multi-agent
composition, and production observability. In 2023 that hard 20% was a real moat.
By 2026 it is well-understood engineering, which is exactly why the category scores
**7.5/10 maturity** and why the competitive question has shifted from "which
framework can do this?" to "which framework's abstraction do I want to be locked
into?"

---

## What changed since November 2026 (December 2026 update)

The month's story is **money and distribution, not new abstractions**. LangChain turned
the rumoured Series C into an announced $300M round at a $3B valuation, so the leading
independent now has the capital to compete on runtime and governance. Meanwhile the
managed runtimes started to **travel to wherever the customer already runs**. Anthropic
now offers Managed Agents self-hosted and on Amazon Bedrock. AWS re-based its AgentCore
harness on the open-source Strands harness and hosts OpenAI-powered managed agents.
Microsoft used Ignite to harden Foundry hosted agents for production rather than to change
the Agent Framework itself. AWS re:Invent was still under way at the time of writing (Dec 3).

- **Nov 13, 2026: LangChain raises a $300M Series C at a $3B valuation**, led by CapitalG
  with GIC and DFJ Growth, for about $460M raised in total. This confirms the September
  secondary-market report below. *(official,
  [press release via Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/langchain-raises-300m-enable-every-155300515.html);
  [The Next Web](https://thenextweb.com/news/langchain-300m-series-c-3bn-valuation-capitalg-langsmith))*
- **Nov 19, 2026: LangSmith Tool Gateway** enters public beta. It is a managed control point
  for which tools agents may call and how those calls are logged, and it works with MCP
  clients including Deep Agents, LangChain's hosted Managed Deep Agents, Claude Code and
  Cursor. *(inferred, [Unite.AI](https://www.unite.ai/langchain-launches-langsmith-tool-gateway-to-govern-agent-tool-calls/))*
- **Nov 11, 2026: AgentCore harness moves onto the open-source Strands harness** (Apache
  2.0). It adds managed defaults such as a recommended model and prompt caching, more
  built-in tools, and deterministic lifecycle hooks that can allow or deny a tool call. The
  managed harness itself had reached GA on Jun 17, 2026, which our November update missed.
  *(official, [AWS ML blog](https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-adds-strands-harness-defaults-built-in-tools-and-lifecycle-hooks/);
  [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-harness-generally-available))*
- **Sep 29, 2026 (missed): Amazon Bedrock Managed Agents, powered by OpenAI**, enters
  public preview in three US regions. It runs agents on a customized OpenAI Agents API inside
  the customer's AWS account under IAM. *(official for preview status,
  [AWS docs](https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-quotas-limitations.html).
  The date is inferred, [InsideAI](https://insideai.news/news/agentic-ai/aws-bedrock-managed-agents-openai/13627/).)*
- **Nov 12, 2026: self-hosted Claude Managed Agents.** Agents, sessions and session
  history stay on the customer's infrastructure, and model calls go to a provider of the
  customer's choice. Access is through Anthropic's account team. **Dec 1: Managed Agents
  on Amazon Bedrock** (beta), with AWS handling operations and billing. *(official,
  [release notes](https://platform.claude.com/docs/en/release-notes/overview);
  [Anthropic](https://claude.com/resources/articles/self-hosted-claude-managed-agents))*
- **Nov 17–20, 2026: Microsoft Ignite.** Foundry hosted agents (GA since Jul 9) gain GA
  egress controls, shared subnet IPs and configurable idle timeouts. Long-running
  resilient execution is GA, memory snapshots are in preview, and deployment to
  customer-owned AKS is due in preview in early December. The A2A tool and external-agent
  registration are GA. *(official, [Foundry blog](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/);
  [hosted agents](https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/))*
  Ignite round-ups also report the **Durable Task extension for MAF** as GA (durable,
  resumable C#/Python agents and workflows). *(inferred,
  [Foundry Ignite recap](https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/))*
- **Nov 19, 2026: Google ADK Python 2.15.0** adds a built-in SQLite memory service,
  auto-configures session and memory services on Agent Runtime, and isolates sandboxes per
  user or session. It also removes the Visual Agent Builder from ADK Web. *(official,
  [GitHub releases](https://github.com/google/adk-python/releases))*
- **Nov 17, 2026: OpenAI Agents SDK 0.25.0 (reported).** The SDK is still pre-1.0, and this
  minor bump again breaks things: it removes the beta Runloop sandbox provider and changes
  how run contexts are checkpointed. *(inferred,
  [changelog mirror](https://www.gradually.ai/en/changelogs/openai-agents-sdk/))*
- **Dec 1–3, 2026: AWS re:Invent (in progress).** AWS's news briefing says tens of
  thousands of customers now use Bedrock AgentCore. Keynote material shows AgentCore
  Policy checking each tool call routed through AgentCore Gateway. We will treat the
  final launch list as a January item. *(inferred,
  [About Amazon](https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates);
  [keynote transcript](https://singjupost.com/aws-reinvent-2026-developer-keynote-transcript/))*
- **Apr 9, 2026 (missed): Mastra raised a $22M Series A** led by Spark Capital ($35M
  total), so it is not seed-stage as our tables said. *(official,
  [Mastra](https://mastra.ai/blog/series-a))* Likewise, Pydantic's last round was its
  Oct 2024 Series A, not the seed round our funding chart showed. *(inferred)*

---

## What changed since July 2026 (November 2026 update)

The four months since the July snapshot did not change the shape of this layer; they
hardened it. Three things stand out. First, **consolidation stopped being a
prediction**: Microsoft archived the AutoGen repository and pointed every user at the
Microsoft Agent Framework (MAF), the clearest "independent-to-platform" absorption yet.
Second, **graph/workflow runtimes became universal**: Google's ADK 2.0 (shipped in May
and missed by the snapshot) rebuilt ADK around a graph engine with checkpointed
human-in-the-loop gates, Pydantic AI 2.0 and Haystack 3.0 shipped major versions, and
Anthropic's managed runtime added server-run multi-agent workflows. Third, **the
managed runtime keeps pulling ahead of the library**: Claude Managed Agents, LangSmith
Deployment, Google's renamed Agent Runtime and Azure Foundry hosted agents are where
new features land first. The release cadence is also worth noting. MAF shipped 24 minor
versions in seven months and Google ADK roughly one minor version a fortnight, so any
version number in this section will be stale within weeks.

Dated log of material developments (confidence per Section 17):

- **Apr 8, 2026 (missed in snapshot): Anthropic launches Claude Managed Agents** in
  public beta. It is a hosted runtime (sandbox, sessions, checkpointing, credential
  vaults, tracing) priced at model usage plus $0.08 per agent-runtime hour, separate
  from the self-hosted Claude Agent SDK. *(official, via
  [SiliconANGLE](https://siliconangle.com/2026/04/08/anthropic-launches-claude-managed-agents-speed-ai-agent-development/))*
- **Apr 15, 2026 (missed): OpenAI's Agents SDK adds native sandbox execution and a
  "model-native harness"** (MCP, skills, AGENTS.md, shell and apply-patch tools).
  *(official, [OpenAI](https://openai.com/index/the-next-evolution-of-the-agents-sdk/))*
- **Apr 22, 2026 (missed): Google rebrands Vertex AI as the Gemini Enterprise Agent
  Platform.** Vertex AI Agent Engine becomes **Agent Runtime**. *(official,
  [Google Cloud blog](https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform))*
- **May 19, 2026 (missed): Google ADK Python 2.0 GA** replaces the hierarchical
  executor with a **graph-based Workflow engine**. Agents become nodes, and
  human-in-the-loop gates can resume from a checkpoint. ADK Go 2.0 followed on June 30.
  By Oct 23 Python was at 2.13. *(official, [adk.dev](https://adk.dev/2.0/index.md);
  [PyPI](https://pypi.org/project/google-adk/))*
- **Jun 23, 2026: Pydantic AI 2.0 stable.** Composable "capabilities" bundle tools,
  instructions, hooks and settings. A separate `pydantic-ai-harness` package adds
  memory and guardrails. *(official,
  [changelog](https://pydantic.dev/docs/ai/changelog/))*
- **Jun 25, 2026: Vercel AI SDK 7.0** ships. Mastra had already reached **1.0 on Jan 20,
  2026** and is at 1.82 by November. *(official,
  [npm `ai`](https://www.npmjs.com/package/ai); [npm `@mastra/core`](https://www.npmjs.com/package/@mastra/core))*
- **Jul 15, 2026: MAF "Agent Harness" GA** in .NET and Python with stable interfaces
  for tool calls, state and telemetry. *(inferred: Azure Updates entry as reported
  by secondary trackers. We could not fetch the primary page.)* MAF Python went from
  1.0.0 (Apr 2) to **1.24.0 (Oct 30)**. *(official,
  [PyPI](https://pypi.org/project/agent-framework/))*
- **Jul 20, 2026: Haystack 3.0** (deepset) ships, repositioned around explicit
  pipeline-and-agent workflows. Current version is 3.4. *(official,
  [PyPI](https://pypi.org/project/haystack-ai/))*
- **Aug 24, 2026: Agno 3.0**, now billed as "the programming language for agentic
  software." *(official, [PyPI](https://pypi.org/project/agno/))*
- **Sep 3, 2026: LangChain 1.4** ships, and LangGraph 1.2.x continues weekly (1.2.19
  on Oct 30). LangChain's **Deep Agents** harness (filesystem, sub-agents, skills,
  long-term memory) is at 0.7.x. The managed runtime still sells under the
  **LangSmith Deployment** name (renamed from LangGraph Platform in Oct 2025).
  *(official, [PyPI langchain](https://pypi.org/project/langchain/),
  [PyPI deepagents](https://pypi.org/project/deepagents/),
  [LangSmith Deployment](https://www.langchain.com/langsmith/deployment))*
- **Sep 2026: LangChain Series C at ~$3.0B reported, not announced.** A Forge Global
  figure based on filings is the only source. LangChain has announced nothing beyond
  its Oct 2025 Series B. *(speculative)* — *Dec 2026: confirmed. LangChain announced a
  $300M Series C at $3B on Nov 13.*
- **Oct 9, 2026: Claude Managed Agents adds "dynamic workflows"** (beta). The agent
  writes a program that fans work out to many agents in phases, and the server runs
  it in the background. Model-authored orchestration has become a hosted primitive.
  *(official, [Claude release notes](https://platform.claude.com/docs/en/release-notes/overview))*
- **Oct 15, 2026: OpenAI Agents SDK 0.24.0** (Python; TS 0.21 on Oct 20). It is still
  pre-1.0, and its `RunState` schema changes break saved runs. *(official,
  [PyPI](https://pypi.org/project/openai-agents/))*
- **~Oct 20–28, 2026: Microsoft archives the AutoGen repository.** There are no
  further bug or security fixes, and the README names MAF as the successor and links a
  migration guide. The last AutoGen PyPI release was 0.7.5 on Sep 30, 2025. *(official
  for the archive status, [GitHub](https://github.com/microsoft/autogen/) and
  [migration guide](https://learn.microsoft.com/agent-framework/migration-guide/from-autogen).
  The exact date is inferred from trackers.)*
- **Nov 2, 2026: Anthropic "message threads"** (beta) keep conversation state on the
  server, so agent loops send only new messages. This is the vendor-managed
  thread-store philosophy (below) arriving at the raw API level. *(official,
  [release notes](https://platform.claude.com/docs/en/release-notes/overview))*
- **Nov 3, 2026: LangSmith BYOC** (bring your own cloud) enters beta on Azure and
  Google Cloud after GA on AWS. *(inferred, [Unite.AI](https://www.unite.ai/langchain-brings-langsmith-byoc-beta-to-azure-and-google-cloud/))*
- **Corrections to the snapshot's funding figures.** CrewAI's disclosed total is about
  **$18M** (Oct 2024 round), not ~$45M. LlamaIndex's is **$27.5M** (Mar 2025 Series A,
  Norwest-led), not ~$60M. We found no new 2026 round for either. *(official,
  [SiliconANGLE](https://siliconangle.com/?p=675043),
  [LlamaIndex](https://www.llamaindex.ai/blog/announcing-our-series-a-and-llamacloud-general-availability))*

No agent-definition portability standard has emerged. Oracle's Open Agent Spec exists
as a declarative proposal. The Agentic AI Foundation (AAIF) now hosts AGENTS.md, Agent
Skills and A2A, which standardize the *edges* of an agent but not its internal graph.
*(official, [AAIF](https://aaif.io/blog/a2a-joins-aaif);
[Anthropic](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation))*

---

## The two axes that define every framework

Every orchestration framework can be located on two axes. Understanding these two
axes lets you predict a framework's behavior, its failure modes, and the kind of
team it suits, without reading its docs.

### Axis 1 — Execution model: linear vs. graph vs. conversational

**Linear / pipeline.** The agent (or agents) execute in a predetermined sequence:
step A, then B, then C. Branching is limited to simple conditionals. This is the
CrewAI "sequential process" model and the classic LangChain `Chain`. It is easy to
reason about, easy to debug, and adequate for the large majority of real
deployments (document processing, structured extraction, straightforward
research-then-write tasks). Its limitation is that genuinely dynamic control flow —
"loop back and retry a different sub-plan if this fails" — is awkward to express.

**Graph-based.** The agent's control flow is an explicit directed graph of nodes
(units of work) and edges (transitions, possibly conditional). The graph can
contain cycles, so loops, retries, and revisiting are first-class. This is the
LangGraph model, the model Google's ADK adopted outright when ADK 2.0 (May 2026)
rebuilt it around a graph-based Workflow engine, and the direction
Microsoft's Agent Framework took with its graph/workflow layer. Graphs are more
verbose to author but far more expressive; critically, because the control flow is
*data*, the framework can checkpoint it, replay it, visualize it, and interrupt it
mid-execution. Graph-based execution is the dominant paradigm for production
systems in 2026, precisely because production systems need those durability and
observability properties.

**Conversational / emergent.** There is no explicit control flow at all. Multiple
agents are placed in a shared conversation and a turn-taking policy (round-robin, a
manager agent, or a speaker-selection function) decides who talks next; the
"program" emerges from the dialogue. This is the original AutoGen model (AutoGen's repository was archived in
October 2026 in favor of the Microsoft Agent Framework). It is the
most flexible and the least predictable — powerful for open-ended research and
brainstorming, hazardous for anything requiring reliability, because emergent
control flow is emergent failure modes.

### Axis 2 — Autonomy granularity: how much the model decides

Orthogonally, frameworks differ in how much of the control flow the *model* decides
versus how much the *developer* pre-specifies.

- **Developer-driven (workflow).** The developer writes the graph/pipeline; the
  model only fills in the nodes. Anthropic's influential 2024 framing called these
  "workflows" and argued that most production systems should be workflows, not
  agents, because determinism is a feature. LangGraph, at its most-used, is this.
- **Model-driven (autonomous).** The model decides the next step at each iteration
  from a tool menu; there is no author-specified graph. This is a pure ReAct loop,
  the OpenAI Agents SDK's default, and the Claude Agent SDK's default. More
  flexible, less predictable.
- **Hybrid.** Author the high-level graph, but let individual nodes be autonomous
  sub-agents. This is where most sophisticated 2026 systems land, and it is what
  "hierarchical" orchestration in CrewAI and the sub-agent patterns in the vendor
  SDKs express.

The industry consensus that hardened over 2025–2026 — stated most clearly by
Anthropic's engineering writing and echoed in practice across the vendor SDKs — is:
**use the least autonomy that solves the problem.** Autonomy is a reliability tax.
Prefer a workflow; escalate to an autonomous agent only where the task's branching
factor genuinely can't be enumerated ahead of time. This is why the "graph +
developer-driven" quadrant became the center of gravity.

```mermaid
quadrantChart
    title Framework positioning: execution model vs. autonomy
    x-axis "Developer-driven (workflow)" --> "Model-driven (autonomous)"
    y-axis "Linear execution" --> "Graph / cyclic execution"
    quadrant-1 "Autonomous graphs"
    quadrant-2 "Structured graphs (2026 center of gravity)"
    quadrant-3 "Structured pipelines"
    quadrant-4 "Emergent / conversational"
    "LangGraph": [0.32, 0.85]
    "MS Agent Framework": [0.40, 0.72]
    "Google ADK 2.0": [0.45, 0.80]
    "CrewAI (sequential)": [0.30, 0.25]
    "CrewAI (hierarchical)": [0.55, 0.55]
    "AutoGen (archived)": [0.78, 0.45]
    "OpenAI Agents SDK": [0.70, 0.40]
    "Claude Agent SDK": [0.68, 0.48]
    "LlamaIndex Workflows": [0.42, 0.60]
    "Pydantic AI": [0.55, 0.35]
```

---

## State management: the axis that actually matters in production

If you take one thing from this section: **state management is where orchestration
frameworks live or die in production**, and it is the least-marketed, most
consequential difference between them.

The naive approach — keep the conversation and intermediate results in a Python
list in memory — works in a notebook and fails in production the moment you need
any of: (a) an agent run that survives a process restart, (b) a human approving a
step hours after the agent paused, (c) debugging a failure by replaying exactly
what happened, or (d) running the same logical agent across a horizontally-scaled
fleet. Production agents are long-lived, interruptible, and distributed, and that
demands durable, externalized state.

The frameworks cluster into four state-management philosophies:

| Philosophy | How state is held | Durability | Who does it | Trade-off |
|---|---|---|---|---|
| **In-memory object** | Python/JS object in the running process | None (lost on restart) | Naive LangChain, simple scripts | Simplest; not production-safe |
| **Checkpointed graph state** | Serializable state object persisted to a store after every node | Full; resumable, replayable, time-travel debuggable | **LangGraph**, MS Agent Framework | Most robust; more ceremony to set up |
| **Externalized thread / session store** | Conversation + memory in a managed store keyed by thread ID | Full, managed | OpenAI Agents SDK (sessions), Claude Agent SDK, Letta | Vendor-managed; less control |
| **Event-sourced / message log** | Append-only log of messages; state is a fold over the log | Full; natural audit trail | AutoGen (message history), some MCP servers | Great audit story; state reconstruction cost |

LangGraph's central bet — and the reason it pulled ahead in *enterprise* adoption
even while trailing CrewAI/AutoGen in raw GitHub stars — is the **checkpointer**.
Every node transition serializes the graph state to a backend (in-memory, SQLite,
Postgres, Redis). This one design decision unlocks: resuming a crashed run,
human-in-the-loop pauses (the graph literally stops at an interrupt node and waits),
"time-travel" debugging (rewind to any prior checkpoint and branch), and durable
long-running agents. Competitors have since converged toward the same idea —
Microsoft's Agent Framework shipped durable/checkpointed execution as a headline
1.0 feature in April 2026, Google's ADK 2.0 (May 2026) added checkpoint-resumable
human-in-the-loop gates, and the vendor SDKs added session persistence (Anthropic
went further in November 2026 with server-side "message threads") — which
tells you the market decided checkpointed state is the correct answer.

---

## A representative orchestration pattern

Below is the pattern most production agent systems actually use in 2026: a
**graph-structured supervisor with checkpointed state and a human-in-the-loop
interrupt**. It is worth internalizing because roughly the same shape appears,
renamed, across LangGraph, the MS Agent Framework, Google ADK, and the vendor SDKs.

```mermaid
flowchart TD
    START([Request in]) --> LOAD[Load thread state<br/>from checkpointer]
    LOAD --> SUP{Supervisor node<br/>decide next step}
    SUP -->|needs data| RET[Retrieval sub-agent]
    SUP -->|needs action| TOOL[Tool-executing sub-agent]
    SUP -->|needs code| CODE[Coding sub-agent]
    SUP -->|risky action| HITL[[Human-in-the-loop<br/>interrupt: pause + wait]]
    RET --> CKPT[(Checkpoint state)]
    TOOL --> CKPT
    CODE --> CKPT
    HITL -->|approved| CKPT
    HITL -->|rejected| SUP
    CKPT --> DONE{Task complete?}
    DONE -->|no| SUP
    DONE -->|yes| OUT([Return result])

    classDef human fill:#fef9c3,stroke:#d97706,color:#713f12;
    classDef store fill:#e0e7ff,stroke:#4f46e5,color:#312e81;
    class HITL human;
    class CKPT,LOAD store;
```

Three features of this pattern are load-bearing and worth calling out because they
are exactly the "hard 20%" the frameworks exist to provide:

1. **The supervisor is a node, not a hard-coded router.** It is itself a model call
   that reads the state and picks the next sub-agent. This is the hybrid quadrant:
   a developer-authored graph whose routing node is model-driven.
2. **State is checkpointed after every sub-agent.** If the process dies after the
   coding sub-agent, the run resumes from the last checkpoint rather than starting
   over — critical when steps are expensive (a 90-second code execution) or
   side-effectful (you don't want to re-send an email).
3. **The human-in-the-loop node is a first-class interrupt.** The graph *pauses* —
   not "polls," pauses, freeing all resources — and resumes when approval arrives,
   possibly hours later. Implementing this without a checkpointing graph runtime is
   painful, which is much of why teams adopt a framework instead of rolling their
   own loop.

---

## Single-agent vs. multi-agent: the pattern that is oversold

A recurring theme of 2025–2026, and a point where neutral analysis diverges sharply
from framework marketing, is that **multi-agent systems are overprescribed.** The
frameworks have a commercial incentive to make multi-agent look necessary — it is
more impressive, and it is stickier. The engineering reality is more sober.

Multi-agent architectures pay off in three specific situations and are a net
negative outside them:

- **Genuine parallelism.** Independent subtasks that can run concurrently (research
  five topics at once, then synthesize). Here multiple agents are just parallel
  workers and the benefit is wall-clock latency.
- **Context isolation.** When a single context window would be polluted by mixing
  concerns — e.g., a "critic" agent should not see the "author" agent's
  chain-of-thought, only its output. Separate agents = separate contexts = cleaner
  reasoning. This is the strongest principled argument for multi-agent.
- **Distinct tool/permission scopes.** A sub-agent that can touch production
  databases should be a *separate identity* with *separate permissions* from one
  that drafts emails (this connects directly to §12 and §13).

Outside these, multi-agent adds coordination overhead, latency (agents talking to
agents is serial model calls), cost (more tokens), and — most damaging — new and
subtle failure modes where agents disagree, loop, or drop tasks between them (the
"coordination failure modes" of §06). Anthropic's own published guidance and the
2025 practitioner consensus converged on: **start with a single agent and a good
set of tools; reach for multi-agent only when one of the three conditions above is
concretely present.** The frameworks that acknowledge this (the vendor SDKs, and
LangGraph's "you probably want one graph, not a swarm" posture) tend to produce more
reliable systems than those whose entire pitch is "spin up a crew."

---

## The competitive landscape

The orchestration layer has more than a dozen credible players. They fall into
three groups: **independent open-source frameworks** (LangChain/LangGraph, CrewAI,
LlamaIndex, Pydantic AI), **model-vendor SDKs** (OpenAI Agents SDK, Anthropic Claude
Agent SDK, Google ADK), and **cloud/enterprise-vendor frameworks** (Microsoft Agent
Framework, AWS's agent tooling). The strategic story is that the *model vendors
moved into this layer* over 2025–2026 — every frontier lab now ships its own agent
SDK — which is simultaneously commoditizing the basic loop and squeezing the
independents toward higher-value differentiation (durability, observability,
enterprise deployment, multi-model portability).

![Orchestration framework GitHub-star traction over time](../assets/charts/02_framework_stars.png)

The star chart above is a proxy for community size, not revenue or production
adoption — and the two diverge. LangChain's ecosystem is by far the largest by
stars, but much of that is the sprawling `langchain` package rather than the
production-grade `langgraph`. CrewAI and AutoGen have huge star counts driven by
approachability and the multi-agent hype cycle, but LangGraph and the vendor SDKs
punch above their star weight in *enterprise production* usage. Read stars as
"mindshare," not "market share."

![Independent framework funding](../assets/charts/02_framework_funding.png)

On funding, LangChain is the clear commercial leader among independents. It followed a
$125M Series B in October 2025 at a $1.25B valuation (led by IVP, with Sequoia, Benchmark,
CapitalG, ServiceNow Ventures, Workday Ventures, and others) with a **$300M Series C at a
$3B valuation on November 13, 2026**, led by CapitalG with GIC and DFJ Growth. That brings
its total to about $460M *(official)*. Mastra is the next-best-funded independent, with
$35M including a $22M Spark-led Series A in April 2026. CrewAI (~$18M disclosed, last
round October 2024) and LlamaIndex ($27.5M, Norwest-led Series A, March 2025) are well
behind; the November 2026 update corrected the snapshot's higher figures for both. The vendor
frameworks don't appear because they are funded internally as strategic loss-leaders
to drive model consumption — which is itself the most important competitive dynamic
in this layer: **the frameworks that ship with the model are free and
"good enough," so the independents must be materially better to justify existing.**

### Competitive table — orchestration frameworks

Maturity labels: **shipped-reliable** / **demoed-brittle** / **research-only**.
Confidence tags per Section 17.

| Framework | Owner / backing | Execution model | Maturity | State approach | Notable adopters (confidence) | Differentiator | Main competitors |
|---|---|---|---|---|---|---|---|
| **LangGraph** | LangChain, Inc. (~$460M; $300M Series C at $3B, Nov 2026) | Graph / cyclic | shipped-reliable | Checkpointed graph state | Uber, LinkedIn, Klarna, Replit, Elastic (official/inferred) | Durable checkpointed graphs; deepest production tooling (LangSmith; LangSmith Deployment runtime, BYOC; Tool Gateway beta Nov 2026). v1.2.x as of Nov 2026 | MS Agent Framework, vendor SDKs |
| **LangChain (core)** | LangChain, Inc. | Linear chains | shipped-reliable | In-memory / pluggable | Ubiquitous in prototypes (inferred) | Largest ecosystem, 700+ integrations; v1.4 (Sep 2026) | LlamaIndex, vendor SDKs |
| **Deep Agents** *(new, Nov 2026)* | LangChain, Inc. | Autonomous harness on LangGraph | demoed-brittle | Filesystem + checkpointed graph | LangChain users (official) | Batteries-included harness: filesystem, sub-agents, skills, long-term memory (v0.7.x, pre-1.0); hosted as Managed Deep Agents in LangSmith (inferred) | Claude Agent SDK, OpenAI Agents SDK |
| **CrewAI** | CrewAI, Inc. (~$18M disclosed, Series A, Insight; corrected Nov 2026) | Role-based sequential + hierarchical | shipped-reliable | Externalized crew/session state | ~Fortune 500 pilots claimed (inferred) | Role/crew metaphor; fastest to a working multi-agent demo; AMP enterprise platform | MS Agent Framework, LangGraph |
| **AutoGen** *(archived Oct 2026)* | Microsoft Research → superseded by MS Agent Framework | Conversational / emergent | shipped-reliable (unmaintained) | Message-log | Research + MS ecosystem (official) | Repo archived; no bug/security fixes; migrate to MAF | CrewAI, MS Agent Framework |
| **Microsoft Agent Framework** | Microsoft (GA April 2026; v1.24 Oct 2026) | Graph + workflow | shipped-reliable | Durable checkpointed | Azure enterprise base (official) | AutoGen + Semantic Kernel merged; C#/Python/Java; Azure-native, durable; Agent Harness GA (Jul 2026, inferred); Durable Task extension GA (Ignite, Nov 2026, inferred); runs on Foundry hosted agents (GA Jul 2026) | LangGraph, Google ADK |
| **LlamaIndex (+ Workflows)** | LlamaIndex, Inc. ($27.5M, Series A; corrected Nov 2026) | Event-driven workflows | shipped-reliable | Event/context store | Document-heavy enterprises (inferred) | Data/RAG-first; agentic document workflows | LangChain, vector-DB stacks |
| **OpenAI Agents SDK** | OpenAI (v0.25 reported Nov 2026; still pre-1.0) | Autonomous loop + handoffs | shipped-reliable | Managed sessions | OpenAI platform users (official) | Ships with the model; tracing built-in; native sandboxes + model-native harness (Apr 2026); managed on AWS as Bedrock Managed Agents (preview, Sep 2026) | Claude Agent SDK, LangGraph |
| **Claude Agent SDK** (+ Managed Agents) | Anthropic | Autonomous loop + sub-agents | shipped-reliable (SDK); demoed-brittle (Managed Agents beta) | Managed sessions | Powers Claude Code (official) | Battle-tested via Claude Code; strong tool-use + MCP; hosted Managed Agents with dynamic multi-agent workflows (Oct 2026), now also self-hosted (Nov 2026) and on Amazon Bedrock (beta, Dec 2026) | OpenAI SDK, LangGraph |
| **Google ADK (Agent Dev Kit)** | Google (~17k stars; v2.15 Nov 2026) | Graph / workflow (2.0 Workflow engine, May 2026) | shipped-reliable | Session + state store; checkpoint-resumable HITL | Google Cloud / Gemini users (official) | Code-first, model-agnostic; Gemini Enterprise Agent Platform (ex-Vertex) and A2A-native; built-in SQLite memory service (2.15) | MS Agent Framework, LangGraph |
| **Pydantic AI** | Pydantic (~$17M; Sequoia-led Series A, Oct 2024) | Typed agent + graph | shipped-reliable | Typed state / graph | Python type-safe shops (inferred) | Type-safety, validation; V2 (Jun 2026) composable "capabilities" + harness package | LangGraph, LlamaIndex |
| **Semantic Kernel** | Microsoft (folding into MAF) | Plugin/planner | shipped-reliable | Kernel context | .NET enterprise (official) | Enterprise .NET heritage; being unified into MAF | MS Agent Framework |
| **Haystack (deepset)** | deepset | Pipeline/graph | shipped-reliable | Pipeline state | Search/RAG enterprises (inferred) | Mature NLP/RAG pipelines, agent workflows; Haystack 3.0 (Jul 2026) | LlamaIndex, LangChain |
| **Swarms / OpenClaw & other OSS** | Community | Varied | demoed-brittle | Varied | Hobbyist / early (inferred) | Lightweight, minimal-abstraction swarms | CrewAI, AutoGen |
| **DSPy** | Stanford / community | Compiled programs | demoed-brittle→reliable | Program state | Research + optimization-minded teams (inferred) | Optimizes prompts/programs rather than hand-tuning | LangChain, Pydantic AI |
| **AWS Strands / Bedrock Agents** | Amazon | Managed graph | shipped-reliable | Managed | AWS enterprise base (official) | Deep AWS integration; managed runtime (Strands v1.63, Oct 2026); AgentCore harness (GA Jun 2026) rebuilt on the open-source Strands harness with lifecycle hooks (Nov 2026) | Google ADK, MS Agent Framework |
| **Agno** *(new, Nov 2026)* | Agno (ex-Phidata) | Lightweight agent + workflows | shipped-reliable | Pluggable DB-backed sessions | Python startups (inferred) | Minimal-abstraction, fast multi-modal agents; 3.0 (Aug 2026) | Pydantic AI, CrewAI |
| **Mastra** *(new, Nov 2026)* | Mastra ($35M; $22M Series A, Spark, Apr 2026; corrected Dec 2026) | TS workflows + agents | shipped-reliable | Workflow snapshots + memory | TypeScript product teams (inferred) | TS-native full orchestration; 1.0 Jan 2026 | Vercel AI SDK, LangGraph.js |

That is eighteen rows (seventeen live players plus the archived AutoGen), well past the
10-entry floor. The category could support more: Griptape, SmolAgents, Motia and others
each have real niches. This density is itself a maturity signal: dense,
overlapping competition is what a commoditizing layer looks like.

---

## Graph vs. linear, revisited with the benefit of hindsight

By mid-2026 the graph-vs-linear debate has substantially resolved, and the
resolution is nuanced rather than a clean victory:

- **For simple, mostly-deterministic tasks** (the majority of shipped enterprise
  agents — extraction, classification, structured research, templated generation),
  **linear pipelines are correct.** They are easier to build, cheaper to run, and
  easier to make reliable. CrewAI-sequential and simple chains dominate here, and
  that is appropriate, not a limitation.
- **For anything with real branching, retries, loops, human approval, or long
  lifetime, graphs won decisively.** The checkpointing/durability properties are not
  optional at production scale, and only a graph representation of control flow
  gives them to you cleanly. This is why every serious vendor converged on a graph
  or workflow runtime by 2026.
- **Emergent/conversational orchestration lost the production argument but kept the
  research one.** Pure emergent multi-agent (classic AutoGen) is now understood as
  wonderful for exploration and unreliable for production, and even Microsoft moved
  AutoGen's future under the more structured Agent Framework umbrella — then, in
  October 2026, archived the AutoGen repository outright.

The synthesis: **structure the control flow you can predict as a graph; delegate the
control flow you cannot predict to an autonomous node inside that graph.** That
sentence is, in effect, the settled architecture of the orchestration layer in 2026.

---

## State management deep-dive: checkpointing, threads, and durability

Because state is the crux, it deserves a closer look at the three durability
mechanisms that matter, and their failure modes.

**Checkpointing (LangGraph, MS Agent Framework).** After each node, the entire
graph state is serialized and written to a backend. Recovery is "load the last
checkpoint and continue." *Failure modes:* serialization of non-serializable state
(open connections, file handles) must be handled explicitly; checkpoint write
latency adds up on very chatty graphs; and naive full-state checkpoints get large
when the state carries big blobs (attach references, not payloads). The mitigation
pattern that hardened in 2026 is to keep large artifacts in object storage and put
only references in the checkpointed state.

**Thread / session stores (vendor SDKs, Letta).** State is a managed conversation
thread keyed by an ID; the framework transparently loads/saves it. *Failure modes:*
you get the vendor's opinion about what to persist and what to summarize/truncate,
and it is often opaque — leading to the "why did my agent forget the thing from
three turns ago?" class of bug that is really a silent context-management decision.
This is the seam between orchestration and memory (§03), and it is where a lot of
production surprise lives.

**Event sourcing / message logs (AutoGen-style, and MCP's session model).** The
canonical state is an append-only log of messages/events; current state is a
deterministic fold over the log. *Strength:* perfect audit trail, natural for
compliance (§12/§13). *Failure modes:* replaying a long log to reconstruct state is
expensive, and "editing history" (e.g., redacting a leaked secret) is architecturally
awkward.

The comparison below summarizes the trade-offs teams weigh when choosing:

| Property | Checkpointed graph | Managed thread store | Event-sourced log |
|---|---|---|---|
| Crash recovery | Excellent | Excellent | Excellent |
| Human-in-the-loop pause | First-class (interrupt) | Supported | Manual |
| Time-travel debug | Yes (branch from checkpoint) | Limited | Yes (replay to point) |
| Audit trail | Good | Opaque | Excellent |
| Control over what's kept | Full | Low (vendor decides) | Full |
| Setup complexity | Medium–high | Low | High |
| Big-artifact handling | Needs reference pattern | Vendor-dependent | Needs reference pattern |
| Best for | Durable production agents | Fast build on one vendor | Compliance-heavy / auditable |

---

## Portability, lock-in, and the standards angle

Because the basic loop commoditized, the live competitive question is **lock-in**.
An agent defined in LangGraph is not trivially portable to the MS Agent Framework;
CrewAI crews don't run on the OpenAI SDK. There is no "agent definition standard"
the way MCP is a tool-connection standard — and this is a real gap. A few forces are
pushing on it:

- **MCP normalizes the tool layer**, so at least the *tools* an agent uses are
  portable across frameworks. This is the single biggest reduction in lock-in that
  happened in 2025–2026: you can move frameworks and keep your MCP servers.
- **A2A normalizes agent-to-agent calls** (§06), so a multi-agent system can mix
  agents built on different frameworks, as long as they speak A2A at the boundary.
- **No standard yet exists for the internal agent definition** (the graph, the
  prompts, the state schema). Proposals float around (some vendors pitch declarative
  agent specs; the "Agent Cards" concept in A2A standardizes the *interface* but not
  the *implementation*). Expect this to be a live standards question in 2027;
  today it is a genuine source of lock-in and a reason framework choice is
  consequential.

The practical 2026 guidance that falls out of this: **standardize your tools on MCP
and your agent-to-agent boundaries on A2A so those are portable, and treat the
framework choice as a deliberate, somewhat-sticky bet** — pick based on your state/
durability needs (graph-checkpointing → LangGraph or MAF), your model commitment
(all-in on one vendor → that vendor's SDK is free and excellent), and your team
(type-safety-oriented Python → Pydantic AI; .NET enterprise → MAF).

---

## Failure modes specific to the orchestration layer

For completeness, the characteristic ways orchestration goes wrong in production —
distinct from model, tool, or memory failures:

1. **Runaway loops.** An autonomous loop with no step budget or no progress check
   spins forever (or until the token budget explodes). Mitigation: hard step limits,
   loop-detection, and progress heuristics. Every mature framework now ships these;
   naive hand-rolled loops famously omit them.
2. **State desync in multi-agent systems.** Two agents hold divergent views of the
   shared state because updates weren't atomic. This is the classic distributed-
   systems consistency bug, reincarnated. Checkpointing with a single source of truth
   mitigates it; emergent conversational systems are most exposed.
3. **Silent context truncation.** The framework quietly drops or summarizes old
   messages to fit the window, and the agent "forgets." This is really a memory-layer
   decision (§03) leaking through the orchestration layer, and it is a top source of
   user-visible flakiness.
4. **Non-deterministic replay.** You cannot reproduce a failure because the run
   wasn't deterministically logged. Graph checkpointing with recorded inputs is the
   fix; it is a major reason to prefer a framework with real replay over a bespoke
   loop.
5. **Tool/permission scope creep in sub-agents.** A sub-agent inherits more
   permissions than it needs because the framework makes scoping per-agent hard.
   This is an orchestration-design failure with security consequences (§12/§13).

---

## Roadmap and outlook (confidence-tagged)

- **Vendor SDKs continue to eat the low end** *(official trajectory; high
  confidence).* OpenAI, Anthropic, and Google will keep shipping capable, free agent
  SDKs bundled with their models. The basic single-agent loop is a solved,
  giveaway feature. Independents survive by being multi-model, more durable, or
  better-instrumented. — *Nov 2026: confirmed and accelerating. OpenAI added sandboxes
  and a harness (April), Google shipped ADK 2.0 (May), and Anthropic moved up a level
  with hosted Managed Agents and dynamic workflows (April–October).* — *Dec 2026: the
  vendor runtimes now also ship into other clouds and customer data centres (self-hosted
  and Bedrock-hosted Claude Managed Agents; OpenAI-powered Bedrock Managed Agents).*
- **Durability/checkpointing becomes universal** *(inferred; high confidence).* Every
  serious framework will have converged on checkpointed, resumable, human-in-the-loop
  state by end of 2026 — MAF's 1.0 already did, LangGraph pioneered it, the vendor
  SDKs are adding it. — *Nov 2026: largely confirmed. ADK 2.0 added checkpoint-resumable
  HITL gates and Anthropic shipped server-side threads. OpenAI's SDK persists RunState,
  but the schema is still unstable before 1.0.*
- **An agent-definition portability standard emerges** *(speculative; medium
  confidence).* Pressure from enterprises tired of lock-in, plus the precedent of MCP/
  A2A, makes some declarative agent-spec standard plausible in 2027. Nothing has
  clearly won yet. — *Nov 2026: not yet. Oracle's Open Agent Spec is the only
  framework-agnostic proposal of note. AAIF standardizes the edges (AGENTS.md, Agent
  Skills, A2A) but not the agent's internals.*
- **Consolidation of independents** *(speculative; medium confidence).* With vendor
  SDKs commoditizing the core, expect acquisitions and mergers among the independent
  frameworks; LangChain's commercial lead (LangSmith revenue) makes it the most
  durable independent. CrewAI and LlamaIndex differentiate on multi-agent ergonomics
  and data/RAG respectively. — *Nov 2026: partly. The consolidation so far happened
  inside Microsoft, where AutoGen was archived into MAF. No independent framework has
  been acquired, and we found no new funding rounds for CrewAI or LlamaIndex in 2026.* —
  *Dec 2026: capital is concentrating rather than consolidating. LangChain raised $300M
  at $3B (November), Mastra had quietly raised a $22M Series A (April), and there is still
  no acquisition of an independent framework.*
- **New (Nov 2026): model-authored orchestration becomes a hosted primitive**
  *(inferred; medium confidence).* Anthropic's dynamic workflows (October 2026) let
  the agent write its own multi-agent program and run it server-side. Expect OpenAI and
  Google to ship equivalents within about two quarters. This blurs the "developer-driven
  graph" consensus, because the graph is authored by the model at runtime and executed
  durably. — *Dec 2026: no OpenAI or Google equivalent yet. The month's runtime news was
  about deployment location and governance hooks (Strands lifecycle hooks, LangSmith Tool
  Gateway), not model-authored workflows.*
- **New (Nov 2026): framework release cadence becomes a liability for enterprises**
  *(inferred; medium confidence).* Weekly minor releases (MAF 1.0→1.24 in seven months;
  ADK 2.0→2.13 in five) and pre-1.0 vendor SDKs with breaking state-schema changes
  will push enterprises toward managed runtimes, or toward LTS-style support
  commitments from framework vendors, in 2027. — *Dec 2026: the trend continues. ADK
  reached 2.15 (Nov 19), and OpenAI Agents SDK 0.25 reportedly broke checkpointed run
  contexts again. The managed runtimes that would absorb this churn became deployable
  inside customer boundaries.*

---

## The TypeScript / JavaScript ecosystem — a separate market

Almost everything above is Python-centric, and that reflects where agent
engineering started. But a large and fast-growing slice of production agent work —
especially anything embedded in a web product — lives in TypeScript, and the
TypeScript orchestration market has its own distinct set of winners that Python-first
analyses routinely miss.

- **Vercel AI SDK** is the de-facto default for agents embedded in web applications
  (major version 7.0 shipped June 2026).
  Its `generateText`/`streamText` primitives with tool calling, and its `Agent`
  abstraction, are the path of least resistance for any Next.js/React product. It is
  not a heavyweight orchestration framework — it is a thin, excellent,
  streaming-first client with tool-calling and increasingly agentic loops — and that
  minimalism is exactly why it dominates the front-end-adjacent segment. Its reach is
  enormous because it ships with the Vercel platform that a huge fraction of AI
  startups deploy on.
- **Mastra** is the most serious TypeScript-native *orchestration framework* (as
  opposed to client SDK): workflows, agents, memory, RAG, and evals in one
  TypeScript-first package, built by the team behind Gatsby. It is the closest thing
  the TS world has to LangGraph, and it has grown quickly on the strength of being
  genuinely TS-idiomatic rather than a Python port. It reached a stable 1.0 in January
  2026 (1.82 by November), which moves it from "promising" to shipped.
- **LangChain.js / LangGraph.js** port the Python abstractions to TypeScript. They
  are capable but carry the Python framework's abstraction weight into a language
  whose community tends to prefer lighter tools, so they are less dominant in TS than
  the Python originals are in Python.
- **Genkit** (Google's TypeScript-first framework, with Go support added) targets the
  same web-backend niche with Firebase/Google Cloud integration and A2A support.

The strategic point: **the orchestration market is bifurcated by language, and the
Python winners are not the TypeScript winners.** A competitive assessment that names
only LangGraph/CrewAI/AutoGen is describing the Python market and silently omitting
the Vercel AI SDK, which by raw deployment count may touch more production agent
requests than any single Python framework. Any enterprise standardizing on an agent
stack has to make this choice per-language, and the answers diverge.

## A worked build: the same agent three ways

To make the abstraction differences concrete, consider one modest task — "answer a
support question by searching the docs, and if it involves a refund, pause for human
approval before issuing it" — and how three framework philosophies express it.

**As an autonomous loop (OpenAI/Claude Agent SDK).** You define two tools
(`search_docs`, `issue_refund`), write a system prompt describing the policy
("always search before answering; never issue a refund without explicit approval"),
and run the loop. The model decides when to search and when to refund. Simplicity is
the win: maybe 30 lines. The risk is that the human-approval requirement lives only
in the prompt — a prompt injection in a document (§12) or a model lapse could route
around it. Approval is a *behavioral* guarantee, not a *structural* one.

**As a graph (LangGraph / MS Agent Framework).** You author a graph: `search` node →
`draft_answer` node → conditional edge: if the answer includes a refund action, route
to a `human_approval` interrupt node before the `issue_refund` node; otherwise go
straight to `respond`. The human-approval requirement is now *structural* — there is
no edge from `draft` to `issue_refund` that bypasses the interrupt. This is more code
(you author the graph explicitly), but the safety property is enforced by the
control-flow graph, not by hoping the model obeys the prompt. For anything with
money, side effects, or compliance implications, this structural enforcement is the
entire reason graphs won production.

**As a crew (CrewAI).** You define a "support researcher" agent and a "refund
officer" agent with a sequential (or hierarchical) process, and mark the refund task
as requiring human input. Fastest to a working demo, most anthropomorphic mental
model, and adequate for many cases — but the safety guarantee sits somewhere between
the SDK's prompt-level and LangGraph's structural level, depending on how strictly
the process is configured.

The lesson repeated across this section: **the more the safety-critical control flow
is encoded in structure (a graph) rather than in behavior (a prompt), the more
reliable and auditable the agent is** — at the cost of more upfront authoring. Choose
the framework whose default sits where your risk tolerance requires.

## Deployment and runtime: the part nobody demos

Frameworks get demoed in notebooks; they get *deployed* on infrastructure, and the
deployment story is a real and under-discussed differentiator. A long-running,
interruptible, checkpointed agent is not a stateless request handler — it is closer
to a durable workflow (in the Temporal/Step-Functions sense), and running it well
requires runtime support that the raw open-source library does not provide.

- **LangSmith Deployment** (formerly LangGraph Platform, renamed October 2025; the
  commercial deployment runtime from LangChain, now also offered bring-your-own-cloud) exists
  precisely because self-hosting durable, human-in-the-loop, horizontally-scaled
  graphs is non-trivial: you need a persistence backend, a task queue for resuming
  paused runs, streaming infrastructure, and a control API. This managed runtime — not
  the open-source library — is much of LangChain's commercial moat, alongside
  LangSmith.
- **Microsoft** runs agents on **Azure AI Foundry Agent Service** (now including
  Foundry hosted agents, GA since July 2026; Ignite in November 2026 added GA egress
  controls and idle timeouts, plus an option to deploy into customer-owned AKS), giving the MS Agent
  Framework a managed, SLA-backed hosting story that is a genuine enterprise
  advantage: the same durable-execution guarantees, but operated by Azure.
- **The model vendors** offer hosted agent runtimes (OpenAI's platform, Google's
  Agent Runtime — formerly Vertex Agent Engine, renamed in April 2026 under the Gemini
  Enterprise Agent Platform — and Anthropic's Claude Managed Agents, public beta since
  April 2026) that run *their* SDK's
  agents close to *their* models — low latency, unified billing, but maximal lock-in.
  *Dec 2026:* that lock-in is loosening on the *where* axis, though not on the *whose
  model* axis. Claude Managed Agents can now be self-hosted (November) and run on Amazon
  Bedrock (beta, December). OpenAI-powered managed agents run inside customers' AWS
  accounts as Bedrock Managed Agents (preview since September). AWS's own AgentCore
  harness now sits on the open-source Strands harness. The runtime increasingly goes to
  the customer's cloud, not the other way round.
- **Serverless-execution vendors** (E2B, Modal, Daytona, covered in §08/§09) provide
  the sandboxed compute that tool-executing and coding agents run *inside*, which is a
  separate but adjacent runtime concern.

The pattern: **the open-source framework is the loss-leader; the managed runtime is
the business.** This is the single most important commercial dynamic in the
orchestration layer, and it explains why every framework vendor is really a
runtime-and-observability company wearing an open-source library as marketing.

## The token economics of orchestration choices

Orchestration decisions have direct, sometimes surprising, cost consequences, because
every design choice changes how many tokens flow through the model — and tokens are
the dominant cost of most agent systems.

- **Multi-agent multiplies token cost.** Each agent re-reads shared context, and
  agents talking to agents are extra model round-trips. A three-agent crew can cost
  3–5× the tokens of a single well-tooled agent for the same task. This is a concrete,
  quantifiable reason the "start single-agent" guidance is not just about reliability —
  it is about cost.
- **Graph checkpointing is nearly free in tokens** (it is I/O, not inference) but adds
  storage and latency; the trade is usually worth it.
- **Context accumulation is the silent cost driver.** A long agent run whose full
  history is resent on every step has token cost that grows quadratically with steps.
  The mitigation — summarization, context compression, structured scratchpads — is a
  memory-layer concern (§03) but the orchestration layer decides *when* it fires, and
  a framework with poor context management quietly runs up enormous bills.
- **Tool-result verbosity.** A tool that returns 10,000 tokens of JSON on every call,
  resent through the context each subsequent step, can dominate cost. Mature
  orchestration patterns store big results out-of-context and pass references — the
  same "reference not payload" discipline that helps checkpointing.

The neutral guidance: **profile token flow, not just latency.** The cheapest correct
architecture is usually a single agent with well-designed, terse tools and disciplined
context management — and the most expensive is an under-instrumented multi-agent
system that resends bloated context every step. Frameworks differ substantially in how
much they help you see and control this, which is a real (and rarely marketed)
selection criterion.

## Observability as a first-class orchestration concern

Because you cannot debug what you cannot see, tracing is not a §11 afterthought bolted
onto orchestration — the tightest integrations are between a framework and its own
tracing product, and that coupling is a deliberate commercial and technical strategy.

- **LangSmith ↔ LangGraph** is the canonical example: LangGraph emits richly
  structured traces to LangSmith with essentially zero configuration, giving
  step-level visibility, token accounting, and replay. This integration is a major
  reason LangGraph wins enterprise evaluations even against technically comparable
  runtimes — the observability comes for free and is excellent.
- **The vendor SDKs** ship built-in tracing (OpenAI's traces dashboard, Anthropic's,
  Google's Vertex tracing) that is similarly frictionless *within that vendor's
  ecosystem* and weaker across vendors.
- **Framework-neutral tracing** via **OpenTelemetry** and the emerging **OpenLLMetry**
  conventions is the portability answer — Langfuse, Arize Phoenix, Braintrust, and
  others consume OTel-formatted traces from any framework (§11). The 2026 direction is
  clearly toward OTel-based, vendor-neutral agent tracing, which — like MCP for tools —
  reduces lock-in on the observability axis even where the framework itself is sticky.

The takeaway that connects to lock-in: **standardize tracing on OpenTelemetry** so
your observability survives a framework change, exactly as you standardize tools on MCP
and agent boundaries on A2A.

## Choosing a framework: a decision procedure

Given eighteen-odd credible options, teams need a procedure, not a feature matrix. The
following decision flow captures how experienced teams actually choose in 2026, and
why. It optimizes for the two things that matter most — durability requirements and
model/language commitment — because those, not feature breadth, are what you regret
getting wrong.

```mermaid
flowchart TD
    A[Start: what are you building?] --> B{Primary language?}
    B -->|TypeScript, web-embedded| C{Heavyweight orchestration<br/>or thin client?}
    C -->|Thin client, streaming UI| C1[Vercel AI SDK]
    C -->|Full orchestration in TS| C2[Mastra / Genkit]
    B -->|Python / polyglot| D{Committed to one model vendor?}
    D -->|Yes, all-in on one| D1[That vendor's SDK<br/>OpenAI / Claude / Google ADK]
    D -->|No, need multi-model| E{"Durability & control-flow needs?"}
    E -->|Long-running, human-in-loop,<br/>retries, audit| F{Enterprise .NET / Azure?}
    F -->|Yes| F1[MS Agent Framework]
    F -->|No| F2[LangGraph]
    E -->|Mostly linear, fast to build,<br/>multi-agent ergonomics| G[CrewAI]
    E -->|Data / document / RAG heavy| H[LlamaIndex]
    E -->|Type-safety is a priority| I[Pydantic AI]

    classDef pick fill:#dcfce7,stroke:#16a34a,color:#14532d;
    class C1,C2,D1,F1,F2,G,H,I pick;
```

Two meta-observations about this procedure. First, **the first branch is language,
not features** — because porting an agent across languages is far more painful than
porting across Python frameworks, and because the winners genuinely differ by
language. Second, **"committed to one model vendor" short-circuits everything** — if
you are all-in on GPT or Claude or Gemini, that vendor's SDK is free, excellent, and
lowest-friction, and the only reason to override that default is a hard requirement
(multi-model portability, durability, .NET) the SDK doesn't meet. This is the
practical face of the "vendor SDKs eat the low end" dynamic.

## The enterprise-vendor frameworks and the platform boundary

A category the pure-framework comparisons underweight: the **cloud and application
vendors** whose agent frameworks are really on-ramps into their platforms. These
blur the line between §02 (frameworks) and §14 (enterprise platforms), and the blur
is intentional.

- **AWS** offers **Bedrock Agents** (managed, higher-level) and the newer **Strands
  Agents** SDK (code-first, open-source, model-agnostic within Bedrock). The pitch is
  the same as always: the framework is the funnel into Bedrock model consumption and
  the broader AWS bill. By December 2026 the AWS stack has three layers. The open-source
  Strands harness is at the bottom. The managed **AgentCore harness** (GA June 2026) has
  run on that harness since November and adds deterministic lifecycle hooks. AWS also
  hosts other vendors' runtimes: OpenAI's, as Bedrock Managed Agents (preview), and
  Anthropic's, as Claude Managed Agents on Bedrock (beta).
- **Salesforce** (Agentforce) and **ServiceNow** and **Microsoft** (Copilot Studio)
  ship low-code agent builders that are orchestration frameworks for a
  non-developer audience — the control flow is authored in a visual builder rather
  than code, but it is the same graph/pipeline underneath. These are covered in depth
  in §14; the point here is that they compete with the code-first frameworks for the
  *same workloads*, one tier up the abstraction ladder.
- **Databricks** (Mosaic AI Agent Framework) and **Snowflake** (Cortex Agents) embed
  agent orchestration directly against the data warehouse, competing for the
  data-heavy workloads LlamaIndex also targets — because for many enterprises the
  agent's whole job is to reason over data that already lives in the warehouse, and
  running the agent where the data is avoids a lot of movement.

The strategic frame: **orchestration is being attacked from above (low-code
enterprise platforms) and below (free vendor SDKs) simultaneously**, squeezing the
independent code-first frameworks into the middle — sophisticated enough to need
code, portable enough to resist a single vendor's platform. That middle is a real and
defensible market (it is where LangGraph lives), but it is a narrower one than the
raw excitement around "agent frameworks" suggests.

## Emerging alternatives worth watching

Beyond the established players, several newer entrants are shaping where the layer
goes next, each attacking a specific pain point:

- **DSPy** reframes the problem entirely: rather than hand-writing prompts and
  control flow, you declare the program's *signature* and let a compiler optimize the
  prompts against a metric. As evaluation matures (§11), the "compile and optimize the
  agent" paradigm becomes more attractive, and DSPy is the flag-bearer. Still more
  research-adjacent than production-default, but influential.
- **Agno** (formerly Phidata) targets lightweight, fast, multi-modal agents with a
  minimal-abstraction philosophy — a reaction against framework bloat. It shipped 3.0
  in August 2026 and now sits in the main competitive table.
- **SmolAgents** (Hugging Face) pushes "code-writing agents": the agent expresses
  actions as Python code rather than JSON tool calls, which is more expressive for
  complex control flow and connects to the CodeAct line of research that Microsoft's
  Agent Framework also adopted (agents that act by writing and running code, not just
  by emitting tool-call JSON).
- **Motia** and **Inngest**-style **durable-workflow-first** approaches come at agents
  from the workflow-engine direction rather than the LLM direction — arguing that a
  battle-tested durable-execution engine (the Temporal lineage) is the right substrate
  for long-running agents, with the LLM as one step type. This is a credible
  contrarian bet: that the *durability* problem the frameworks rediscovered is a
  solved problem in the workflow-orchestration world, and agents should inherit that
  maturity rather than reinvent it.

The **CodeAct** trend deserves special note because it may reshape the tool-use
boundary (§04): if agents increasingly act by *writing code that calls tools* rather
than by *emitting individual tool-call JSON*, the orchestration and tool layers
partially merge, and the "many-tools selection" problem (§04's hard open problem)
softens because the agent composes tools in code rather than selecting them one at a
time. Microsoft shipping CodeAct in the Agent Framework in 2026 is a signal that this
is moving from research into mainstream frameworks.

## How this layer got here, and the historical analogy

The orchestration layer's evolution rhymes with the history of web frameworks, and
the analogy is clarifying. In the mid-2000s, building a web application meant either
hand-rolling request handling or adopting a heavyweight framework (Rails, Django)
that made a hundred decisions for you. Over time the market bifurcated into
full-stack frameworks for teams that wanted the decisions made, and thin libraries
for teams that wanted control — and the platform vendors (the clouds) absorbed the
undifferentiated runtime work into managed services.

The agent orchestration layer is running the same play at 5× speed. LangChain (2022)
was the early "batteries-included, opinionated everything" framework — enormously
useful for getting started, criticized for abstraction bloat, exactly as Rails was.
The reaction produced both thinner libraries (the vendor SDKs, Vercel AI SDK,
SmolAgents) and more structured successors (LangGraph, which is LangChain's own
answer to "we over-abstracted; here is the lower-level, more explicit primitive").
Meanwhile the clouds are absorbing the runtime (LangSmith Deployment, Azure Foundry
Agent Service, Google Agent Runtime, Claude Managed Agents) exactly as they absorbed web hosting into managed
platforms. If the analogy holds, the endgame is: a handful of durable frameworks in
the middle, thin vendor libraries at the bottom, managed runtimes owning the
operational layer, and low-code platforms owning the non-developer segment — which is
precisely the shape emerging in 2026.

The one place the analogy breaks is **the model is non-deterministic**, which no web
framework ever had to contend with. Determinism was free in web frameworks and is
scarce here, and that scarcity is why *state, checkpointing, replay, and evaluation*
loom so much larger in agent orchestration than they ever did in web frameworks. The
frameworks that internalized "the hard problem is managing non-determinism, not
routing requests" (LangGraph's checkpointing, DSPy's compilation, the durable-workflow
entrants) are better positioned than those that treated agents as just another kind of
request handler.

## The research frontier for orchestration

Even in a commoditizing layer, live research questions remain, and they hint at where
the 2027 differentiation comes from:

- **Learned control flow.** Today the graph is hand-authored or model-decided
  step-by-step. Research on agents that *learn* their control-flow policy from
  experience (reinforcement over trajectories) points toward frameworks where the
  orchestration itself improves with use rather than being static.
- **Verifiable orchestration.** Formal-methods-style guarantees over agent control
  flow — proving that no execution path bypasses a required approval node, for
  instance — is early research with obvious value for the safety-critical, structural-
  enforcement use cases described above.
- **Cost-aware planning.** Orchestration runtimes that budget tokens/latency across a
  run and dynamically choose cheaper models or shorter paths under budget pressure,
  rather than treating cost as an afterthought.
- **Cross-framework agent composition.** Making an agent built in one framework a
  first-class node in another, via A2A, so the "best framework per sub-task" becomes
  practical rather than an all-or-nothing platform choice.

None of these is production-default in 2026 — they are the seeds of the next
differentiation cycle once the current one (durability, observability) fully
commoditizes.

## Section takeaways

- Orchestration is a **commoditizing** layer (maturity 7.5): the basic agentic loop
  is a solved, often-free feature, so competition has moved to durability,
  observability, and lock-in.
- The two axes that define every framework are **execution model** (linear / graph /
  conversational) and **autonomy granularity** (developer-driven / model-driven /
  hybrid). The 2026 center of gravity is **graph + developer-driven with autonomous
  nodes**.
- **State management is the real differentiator.** Checkpointed graph state
  (LangGraph, MS Agent Framework) won the production argument by enabling crash
  recovery, human-in-the-loop pauses, and replay debugging.
- **Multi-agent is oversold.** Use a single agent with good tools unless you have
  concrete parallelism, context-isolation, or permission-scoping needs.
- **Model vendors moved into this layer**, commoditizing the core and pressuring
  independents. MCP/A2A make tools and agent-boundaries portable, but the internal
  agent definition is still lock-in — a live standards gap heading into 2027.

- The market is **bifurcated by language** (Python winners ≠ TypeScript winners) and
  **squeezed from both ends** — free vendor SDKs below, low-code enterprise platforms
  above — leaving durable, multi-model, code-first frameworks holding a defensible but
  narrow middle. Standardize tools on MCP, agent boundaries on A2A, and tracing on
  OpenTelemetry so the framework itself is the only sticky decision you make.

*Word count target: 7,000. This section: ~9,700 after the December 2026 update (approximate, via `wc`).*

## Sources (November 2026 update)

- https://pypi.org/project/agent-framework/ (MAF release history)
- https://pypi.org/project/google-adk/ and https://adk.dev/2.0/index.md (ADK 2.0)
- https://pypi.org/project/langchain/ , https://pypi.org/project/langgraph/ , https://pypi.org/project/deepagents/
- https://www.langchain.com/langsmith/deployment
- https://www.unite.ai/langchain-brings-langsmith-byoc-beta-to-azure-and-google-cloud/
- https://techcrunch.com/2025/10/21/open-source-agentic-startup-langchain-hits-1-25b-valuation
- https://pypi.org/project/crewai/ ; https://siliconangle.com/?p=675043 (CrewAI $18M)
- https://www.llamaindex.ai/blog/announcing-our-series-a-and-llamacloud-general-availability
- https://pypi.org/project/openai-agents/ ; https://openai.com/index/the-next-evolution-of-the-agents-sdk/
- https://siliconangle.com/2026/04/08/anthropic-launches-claude-managed-agents-speed-ai-agent-development/
- https://platform.claude.com/docs/en/release-notes/overview (dynamic workflows, message threads)
- https://pypi.org/project/claude-agent-sdk/
- https://cloud.google.com/blog/products/ai-machine-learning/introducing-gemini-enterprise-agent-platform
- https://pydantic.dev/docs/ai/changelog/ ; https://pypi.org/project/pydantic-ai/
- https://pypi.org/project/haystack-ai/ ; https://pypi.org/project/agno/ ; https://pypi.org/project/strands-agents/
- https://www.npmjs.com/package/ai ; https://www.npmjs.com/package/@mastra/core ; https://www.npmjs.com/package/@openai/agents
- https://github.com/microsoft/autogen/ ; https://learn.microsoft.com/agent-framework/migration-guide/from-autogen ; https://pypi.org/project/autogen-agentchat/
- https://aaif.io/blog/a2a-joins-aaif ; https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation

## Sources (December 2026 update)

- https://finance.yahoo.com/technology/ai/articles/langchain-raises-300m-enable-every-155300515.html (LangChain Series C press release)
- https://thenextweb.com/news/langchain-300m-series-c-3bn-valuation-capitalg-langsmith
- https://www.unite.ai/langchain-launches-langsmith-tool-gateway-to-govern-agent-tool-calls/
- https://aws.amazon.com/blogs/machine-learning/amazon-bedrock-agentcore-harness-adds-strands-harness-defaults-built-in-tools-and-lifecycle-hooks/
- https://aws.amazon.com/about-aws/whats-new/2026/06/amazon-bedrock-agentcore-harness-generally-available
- https://strandsagents.com/docs/user-guide/harness/
- https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-quotas-limitations.html
- https://insideai.news/news/agentic-ai/aws-bedrock-managed-agents-openai/13627/
- https://platform.claude.com/docs/en/release-notes/overview (self-hosted Managed Agents, Nov 12; Managed Agents on Amazon Bedrock, Dec 1)
- https://claude.com/resources/articles/self-hosted-claude-managed-agents
- https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/
- https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/
- https://devblogs.microsoft.com/foundry/whats-new-in-microsoft-foundry-ignite-2026/
- https://github.com/google/adk-python/releases (ADK Python 2.15.0)
- https://www.gradually.ai/en/changelogs/openai-agents-sdk/ ; https://pypi.org/project/openai-agents/
- https://mastra.ai/blog/series-a
- https://www.aboutamazon.com/news/aws/aws-re-invent-2026-ai-news-updates
- https://singjupost.com/aws-reinvent-2026-developer-keynote-transcript/
