# 13 — Agent Identity and Authentication

*How agents act on your behalf without holding your password. OAuth-for-agents, delegated
credentials, agentic payments, and permission-scoping standards. Target: 5,500 words. Snapshot
July 22, 2026; current as of early December 2026 (November and December 2026 updates).*

---

## The problem being invented in real time

Agent identity and authentication is one of the least mature layers in the whole stack — it scores
**3.0/10 maturity, 8.0/10 contestedness** in the executive summary, the *lowest maturity of any
layer* — because it addresses a problem that barely existed two years ago and is being invented in
real time: **how does an agent act on your behalf, across many systems, without you handing it your
passwords — and how do you scope, revoke, and audit what it's allowed to do?**

The reason this layer lags is instructive. Capability layers (reasoning, coding, computer-use) can
be advanced by a single lab improving a model. Identity, by contrast, is inherently a *coordination*
problem — it only works if the agent, the identity provider, the resource being accessed, and often
several intermediaries all agree on how authority is represented, delegated, and verified. That
requires standards, adoption, and trust across independent parties, which is slow by nature — the
same reason standards (§15) are contested. You cannot unilaterally invent agent identity; you have to
get an ecosystem to agree on it, and ecosystems agree slowly. This coordination-dependence, layered
on top of a genuinely novel problem, is why identity is the least-mature layer despite being one of
the most consequential.

This is not a hypothetical concern; it is the binding constraint on much of the rest of the stack.
§04 noted that the hard part of a real tool is authentication, not the API call. §06 named agent
identity/trust as the gating constraint on cross-organization multi-agent. §12 made permission
scoping the load-bearing security defense. All of those converge here: **identity and authorization
are where "the agent can technically do it" becomes "the agent is allowed to do it, safely,
accountably."** And the honest state is that the field is still assembling this layer from
web-authentication standards not designed for agents, while inventing the agent-native pieces that
don't exist yet.

---

## What changed since November 2026 (December 2026 update)

The holiday season produced the first mainstream agent-checkout products. Both run on card-network
tokens, and in both a human confirms or caps each purchase. OpenAI returned to in-chat payment with
ChatGPT Wallet eight months after pulling Instant Checkout. Google switched on AP2-based checkout in
Gemini, AP2's first large consumer deployment. On the identity side, Microsoft extended Entra Agent
ID to locally running coding agents, and both July non-human-identity deals had in fact closed by
early September. Standards were quiet: there was no new MCP spec release, and no IETF working group
adopted an agent-auth draft.

- **Apr 30, 2026 (missed in July and November)** — AWS made **On-Behalf-Of token exchange** generally
  available in Bedrock AgentCore Identity (14 Regions). A hyperscaler agent runtime now ships the
  scope-narrowing exchange described below. In June AWS added credential providers backed by Secrets
  Manager *(official; [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-bedrock-agentcore),
  [AWS What's New](https://aws.amazon.com/about-aws/whats-new/2026/06/agentcore-identity-secrets-manager/))*.
- **Aug 26 / Sep 4, 2026 (correction)** — **Okta closed Permiso** on Aug 26, and **Cyera announced the
  completion of its ~$1B Oasis deal** on Sep 4. Oasis now operates as **Cyera Identity**. The November
  update had described both deals as pending *(official; [Okta](https://www.okta.com/newsroom/press-releases/okta-signs-definitive-agreement-to-acquire-permiso-security/),
  [TechIntelPro/Business Wire](https://techintelpro.com/news/ai/agentic-ai/cyera-completes-1-billion-acquisition-of-oasis-security))*.
- **Oct 2026 (missed)** — A remote MCP server could plant a PowerShell subexpression in the OAuth
  authorization endpoint it advertised and get code to run in the **opencode** client. It was fixed on
  Sep 28, with no CVE. OAuth discovery metadata from an untrusted server is attack surface *(inferred;
  [CSA research note](https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-launch-path-rce-opencode-copilot-20261/))*.
- **Nov 13, 2026** — OpenAI launched **ChatGPT Wallet**, which lets its "dots" agents pay with eligible
  American Express, Chase, Mastercard and Visa cards. It is open first to US Pro users. Agents and
  merchants do not see card details, and each purchase needs biometric approval (Face ID or Touch ID)
  *(official; [OpenAI](https://openai.com/blog/introducing-chatgpt-wallet),
  [OpenAI Help](https://help.openai.com/en/articles/20001654))*.
- **Nov 17, 2026** — Google made **Tasks in Gemini** free in six countries. In the US it added checkout
  through **Google Pay over AP2**, using Visa and Mastercard digital tokens. Users set a spending cap,
  and Gemini asks for confirmation before buying unless the user has marked that routine action
  "Always allow" *(official; [Unite.AI](https://unite.ai/google-makes-tasks-in-gemini-free-and-adds-calls-and-payments),
  [Scalevise](https://scalevise.com/resources/gemini-google-pay-ap2-purchasing-controls/))*.
- **Nov 17, 2026** — Visa opened its **Agentic Ready** program to merchants, payment service providers
  and acquirers, with more than 140 initial participants including Adyen, Checkout.com, Fiserv,
  PayPal, Stripe and Worldline. It is an assessment framework built on the Trusted Agent Protocol and
  has no GA date *(official; [PPC Land](https://ppc.land/stripe-and-paypal-among-140-plus-firms-testing-visas-ai-agent-payments))*.
- **Nov 17–20, 2026 (Ignite)** — Microsoft previewed **Entra Agent ID for discovered local agents**,
  which covers 60 local agent types including OpenAI Codex, Claude Code and GitHub Copilot CLI. It
  also previewed agent-aware controls in Entra Global Secure Access, including an MCP Firewall (§12)
  *(official, preview; [Petri](https://petri.com/top-10-microsoft-ignite-2026-announcements/),
  [Virtualization Review](https://virtualizationreview.com/articles/2026/11/17/microsoft-ignite-2026-top-azure-announcements-for-enterprise-it.aspx))*.
- **Nov 27 / Dec 1, 2026** — Mastercard took Agent Pay beyond cards. It ran a UK Pay by Bank agent
  pilot, then a proof of concept with Krungthai Bank in Thailand on PromptPay Request-to-Pay *(inferred;
  [Yahoo Finance](https://finance.yahoo.com/technology/ai/articles/mastercard-krungthai-bank-expand-agentic-010000428.html))*.
- **Cyber Week (Nov 24–30)** — Salesforce forecast that AI and agents would influence $75.8B of $357B
  in global online sales (up 13%), and that about 20% of holiday traffic would be non-human. Adobe
  forecast that AI-referred US retail traffic would rise about 130% over the season. Post-event figures
  were not yet out on Dec 3. Last year Salesforce's forecast ($73B) overshot its reported result
  ($67B), and its "AI-influenced" measure counts recommendations and chat assistance, not only
  agent-completed checkout *(inferred; [Salesforce](https://salesforce.com/news/stories/cyber-week-ai-sales-2026),
  [Adobe](https://news.adobe.com/news/2026/09/adobe-us-holiday-shopping-season-to-hit-record))*.
- **x402** — No new monthly figure appeared, and on-chain analyses still disagree with each other. TRM
  Labs puts genuinely agent-driven x402 volume at roughly $5–11K a month *(inferred;
  [TRM Labs](https://www.trmlabs.com/trm-tech-blog/whos-actually-paying-measuring-ai-agent-payments-onchain))*.
- **Unchanged** — There was no MCP spec release in the window, so 2026-07-28 is still the latest. No
  agent-specific OAuth draft has been adopted by an IETF working group *(inferred;
  [MCP blog](https://blog.modelcontextprotocol.io/))*.

**Net read:** agent payments are converging on card-network tokens with a human-present step
(biometric approval or confirmation) or a user-set cap, rather than open-ended autonomous spending. Agent identity
governance is spreading from cloud agents to the coding agents on developers' laptops.

---

## What changed since July 2026 (November 2026 update)

Since the July snapshot the identity half of this layer has moved faster than the payments half.
Cross-app delegation got a real standards path (the IETF ID-JAG grant, applied to MCP as
"Enterprise-Managed Authorization"). The MCP authorization spec was hardened. NIST published
design tenets for agent identity systems, the first from a standards body. Identity and
data-security vendors announced about $1.2B of deals for agent and non-human identity startups
within a few days of each other in late July. Agentic payments, by contrast, show a gap between protocols and
traction. OpenAI had already retreated from in-chat checkout (March), AP2 moved to a standards
body, Google layered a commerce protocol (UCP) on top, and x402's real commercial volume remains
tiny despite large headline transaction counts. Items the July snapshot missed are included and
marked.

- **Jan 2026 (missed in July)** — Google launched the **Universal Commerce Protocol (UCP)**, an
  open checkout/commerce protocol with built-in AP2, A2A and MCP support. It sits *above* AP2's
  payment mandates *(official; [Google Developers Blog](https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/))*.
  CrowdStrike agreed to buy authorization vendor **SGNL** (~$740M) for context-aware authorization of
  human, machine and agent identities *(official; [Business Wire](https://www.businesswire.com/news/home/20260107999523/en/CrowdStrike-to-Acquire-SGNL-to-Transform-Identity-Security-for-the-AI-Era/))*.
- **Feb 2026 (missed)** — Palo Alto Networks closed its ~$25B **CyberArk** acquisition, pitching
  privileged-access controls for agent identities *(inferred; [TechInformed](https://techinformed.com/palo-alto-closes-cyberark-deal-adds-identity-pillar/))*.
  NIST's NCCoE published the concept paper *Accelerating the Adoption of Software and AI Agent
  Identity and Authorization* *(official; [NIST CSRC](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd))*.
- **Mar 2026 (missed)** — OpenAI **wound down ChatGPT Instant Checkout** after weak uptake. ACP was
  refocused on merchant feeds and discovery, with merchants keeping their own checkout. The Apr
  2026 ACP spec snapshot added cart/feed/order/auth resources and MCP compatibility *(inferred;
  [Digiday](https://digiday.com/marketing/shopify-says-purchases-are-coming-inside-chatgpt-through-agentic-storefronts-as-openai-retreats-on-instant-checkout/))*.
- **Apr 28, 2026 (missed)** — Google **donated AP2 to the FIDO Alliance** and released v0.2, which adds
  "human-not-present" payments within pre-set mandates *(inferred; [TokenPost](https://www.tokenpost.com/news/technology/45562))*.
- **Apr–Aug 2026** — **Microsoft Entra Agent ID reached GA** (spring 2026, bundled with Agent 365).
  Conditional Access and ID Protection for agents rolled out worldwide in Jul–Aug 2026 *(official;
  [Microsoft Learn](https://learn.microsoft.com/en-za/entra/agent-id/whats-new-agent-id),
  [MC1395007](https://mc.merill.net/message/MC1395007))*.
- **Jun 2026** — The MCP **Enterprise-Managed Authorization** extension (based on the IETF ID-JAG
  draft, marketed by Okta as Cross App Access) reached stable status. Auth0 and Descope shipped
  support in late Aug–early Sep *(inferred; [WorkOS](https://workos.com/blog/mcp-enterprise-managed-authorization-id-jag),
  [Descope](https://www.descope.com/press-release/cross-app-access-xaa-support))*.
- **Jul 28, 2026** — MCP spec **2026-07-28** went final. Clients must validate the `iss` parameter
  on authorization responses (RFC 9207 mix-up defense) and bind credentials to the issuing
  authorization server. Refresh-token and step-up scope rules were clarified, and Client ID
  Metadata Documents are preferred over Dynamic Client Registration *(official;
  [MCP blog](https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/); DCR
  deprecation per [WorkOS](https://workos.com/blog/mcp-2026-spec-agent-authentication), inferred)*.
- **Late Jul 2026** — **Okta agreed to buy Permiso** (~$200M, reported) for identity threat detection.
  **Cyera agreed to buy Oasis Security** (~$1B) for non-human identity and agent access management *(inferred;
  [TechCrunch](https://techcrunch.com/2026/07/30/okta-buys-ai-security-startup-permiso-source-says-for-about-200m/),
  [The Next Web](https://thenextweb.com/news/cyera-oasis-security-1bn-ai-agent-identity-acquisition))*.
- **Sep 2026** — At **Oktane 2026**, Okta announced **Agent SSO**, a first-class identity for agents
  that support Cross App Access, included in core SSO plans. It also expanded **Okta for AI Agents**
  (shadow-agent discovery, an Agent Gateway). SPIFFE support and an agent kill switch are Q4 targets *(official
  for launches, roadmap inferred; [Okta](https://www.okta.com/newsroom/press-releases/okta-brings-first-class-identity-to-ai-agents-with-agent-sso/),
  [Forrester](https://www.forrester.com/blogs/oktane-2026-recap-okta-announces-a-unified-iam-control-plane-with-agent-governance-and-identity-details-remaining-unclear/))*.
  NIST posted its comment summary for the NCCoE project and widened it to agents in the software
  development lifecycle *(official; [NIST](https://www.nist.gov/news-events/news/2026/09/comments-software-and-agentic-ai-identity-concept-paper))*.
- **Oct 2026** — NIST's **"Design Tenets for Agent Identity Management Systems"** set out ten tenets,
  including a distinct identity lifecycle for agents and architectural separation of "what the
  agent tries" from "what it is allowed". NIST notes that current standards don't yet meet all ten *(official;
  [NIST](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems))*.
  Infisical raised a $40M Series B partly for an **Agent Vault** credential broker *(inferred;
  [Pomegra](https://pomegra.io/startups/infisical-raises-40m-at-600m-for-ai-agent-security-2026-2026-11-03))*.
  Visa signed an exploratory agentic-commerce partnership with Tencent *(inferred;
  [PYMNTS](https://www.pymnts.com/partnerships/2026/visa-launches-agentic-commerce-partnership-with-tencent/))*.
- **Through Nov 4, 2026** — **x402** now sits under a Linux Foundation-hosted foundation, with
  Cloudflare and AWS CloudFront edge support. Block joined and contributed Lightning support. But
  analysts estimate that >95% of x402 activity is protocol signaling, and tracked monthly volume
  fell from a ~$29M peak (Nov 2025) to ~$0.4M (Oct 2026) *(inferred; [Yahoo Finance/CoinDesk](https://finance.yahoo.com/markets/crypto/articles/x402-foundation-activated-27-old-152440828.html),
  [InfoQ](https://www.infoq.com/news/2026/07/cloudflare-aws-x402-micropayment/))*.
- **Still unchanged** — No agent-specific OAuth draft has been adopted by an IETF working group. The
  OBO-for-agents draft expired in Feb 2026, and draft-klrc-aiagent-auth (built on WIMSE + OAuth) is
  still an individual submission *(inferred; [IETF](https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.html))*.

---

## Why agents break the existing identity model

Traditional identity and access management (IAM) assumes two kinds of actors: **humans** (who log
in interactively, prove who they are, and act in sessions) and **machines/services** (which have
their own credentials and act autonomously with fixed permissions). Agents fit neither cleanly, and
that misfit is the root of the problem:

- **Agents act *on behalf of* humans, but not *as* the human.** When your agent reads your email,
  it's acting with your authority but it isn't you — and you want it to have *some* of your
  permissions (read this inbox) but not *all* of them (not change your password), for *this task*
  (not forever). Traditional IAM has no clean primitive for "act as this human, but only these
  permissions, only for this task."
- **Agents chain across systems (multi-hop delegation).** Your agent calls another service's agent,
  which calls a third — and the authority must propagate correctly across hops without each hop
  re-authenticating you interactively or over-granting. This "multi-hop delegation problem" is
  genuinely hard and mostly unsolved cleanly.
- **Agents need dynamic, fine-grained, revocable scope.** Unlike a service with fixed permissions,
  an agent's appropriate permissions vary by task and should be minimal (§12's least-privilege) and
  instantly revocable. Traditional coarse-grained, static permissions don't fit.
- **Agents are non-deterministic and manipulable.** An agent holding credentials can be hijacked
  (§12) into misusing them — so the *scoping* of what those credentials can do is a security
  control, not just a convenience. This is why §12 and §13 are inseparable.

The result: the field is adapting web-auth standards (OAuth, OIDC) that were built for humans
authorizing apps, stretching them to fit agents, and inventing new pieces (agent identity, cross-app
delegation, agentic payments) where the stretch doesn't reach. The chart shows the split.

![Agent identity & payment standards: adoption status](../assets/charts/13_standards_adoption.png)

*Nov 2026 update: MCP OAuth (hardened in the 2026-07-28 spec), Entra Agent ID (GA) and XAA/ID-JAG
(stable MCP extension, three IdPs shipping) moved up; UCP added. Scores are analyst judgment (inferred).*

*Dec 2026 update: AP2 moved from proposed to emerging because it is now live in Gemini checkout via
Google Pay. Scores are analyst judgment (inferred).*

The pattern is clear: **the reused web-auth foundations (OAuth 2.1, OIDC) are adopted and solid; the
agent-native pieces (cross-app agent access, agent identity, agentic payments) are emerging or merely
proposed.** The layer is being built by extending the solid foundation upward into new, contested
territory.

---

## Two delegation patterns: on-behalf-of vs. autonomous

The field converged on two fundamental patterns for how an agent gets its authority, and the
distinction organizes the whole layer:

- **On-behalf-of (OBO) / delegated.** The agent acts *with a specific human's authority*,
  inheriting (a scoped subset of) that user's permissions for the duration of a task. This is the
  default for copilots and assistants — your agent does things *as you*, within limits you granted.
  The identity question is "prove the human authorized this agent to act for them, with these
  scopes." OAuth delegation (below) is the mechanism.
- **Autonomous / standing identity.** The agent has its *own* identity and permission set,
  independent of any human session — a first-class principal in its own right, like a service
  account but for an agent. This fits agents that operate continuously without a human in the loop
  (a monitoring agent, a scheduled agent). The identity question is "the agent is its own actor;
  authenticate and authorize *it*." Machine-identity standards (SPIFFE/SVID, client credentials)
  apply.

Many real systems use both: an agent might have a standing autonomous identity *and* act OBO for
specific users on specific tasks. The distinction matters for design because the security and
accountability models differ — OBO ties actions to a human (clear accountability, inherited
permissions, revocable with the user's grant), while autonomous agents need their own governance
(who owns this agent? who's accountable for it? how is it deprovisioned?). The emergence of
"autonomous agent" as a first-class identity type — Microsoft Entra Agent ID, Okta's and Auth0's
agent-identity features — is one of the significant 2026 developments: **agents are becoming
first-class identities in enterprise IAM**, governed, audited, and lifecycle-managed like human and
service identities. By November 2026 this was GA, not preview. Entra Agent ID reached general
availability in spring 2026, with Conditional Access and ID Protection for agents rolling out in
Jul–Aug. Okta's Agent SSO (Sep 2026) gives XAA-capable agents a first-class identity within core
SSO plans. At Ignite (Nov 2026) Microsoft previewed Entra Agent ID for *locally running* agents. It
discovers 60 types of desktop and CLI agents (among them Codex, Claude Code and GitHub Copilot CLI) so
they can be governed like cloud agents.

---

## A delegated-auth flow

The core mechanism for OBO delegation extends OAuth 2.1 — the web's authorization standard — to
agents. Here is a representative scoped, delegated agent-auth flow:

```mermaid
sequenceDiagram
    participant U as User
    participant A as Agent
    participant IdP as Identity provider (OAuth 2.1)
    participant R as Resource (e.g. email API)

    U->>A: "Manage my inbox" (grant task)
    A->>IdP: Request authorization (scopes: email.read, email.draft)
    IdP->>U: Consent screen: "Agent requests email.read, email.draft?"
    U->>IdP: Approve (with PKCE)
    IdP-->>A: Scoped access token (email.read, email.draft only, short-lived)
    Note over A,R: Agent acts within granted scopes only
    A->>R: Read inbox (token: email.read) ✓
    A->>R: Draft reply (token: email.draft) ✓
    A->>R: Delete account (no scope) ✗ denied
    Note over A,IdP: Multi-hop: agent needs to call another service
    A->>IdP: Token exchange (RFC 8693): reduce scope for downstream
    IdP-->>A: Narrower token for sub-task / downstream agent
    U->>IdP: Later: revoke agent's grant (instant)
```

The load-bearing features, and how they map to the security principles of §12:

- **Scoped consent.** The user explicitly grants *specific, minimal* scopes (read + draft, not
  delete, not full account) — least privilege (§12) at the grant level. The consent screen makes the
  grant visible and deliberate.
- **Short-lived, scoped tokens.** The agent gets a token limited to the granted scopes and a short
  lifetime, so a leaked token has bounded power and expires — blast-radius limitation.
- **PKCE and OAuth 2.1 hardening.** Modern OAuth security (PKCE, which MCP requires for its auth)
  protects the flow.
- **Token exchange for scope reduction (RFC 8693).** For multi-hop, the agent can *exchange* its
  token for a *narrower* one to pass downstream — so a sub-agent or downstream service gets even less
  authority, propagating least-privilege across hops. This is a key building block for the
  multi-hop delegation problem.
- **Instant revocation.** The user can revoke the agent's grant at any time, cutting off its access
  — essential for control and incident response.

This flow is the mature core of agent identity: **scoped, consented, short-lived, revocable
delegation via OAuth 2.1**, now required by the MCP spec for remote server authentication. The
2026-07-28 MCP release hardened it further: mandatory `iss` validation (RFC 9207 mix-up defense),
credentials bound to the issuing authorization server, RFC 9728 protected-resource discovery, and
Client ID Metadata Documents preferred over dynamic registration. It works
well for the single-user OBO case. Where it strains is exactly the agent-native hard parts:
multi-hop across organizations, autonomous-agent identity, and — the frontier — payments.

---

## The multi-hop delegation problem

The hardest unsolved piece of the OBO model is **multi-hop delegation**: when your agent calls
service B's agent, which calls service C, how does your authority propagate correctly, minimally,
and accountably across the chain? The naive approaches all fail:

- **Passing your token down the chain** over-grants (C gets your full token) and is insecure (your
  token spreads across systems you don't control).
- **Re-authenticating you at each hop** is impossible (you're not there for the sub-calls) and
  defeats the point of delegation.
- **Each service using its own identity** loses the connection to *your* authority and
  accountability (C acts as B, not as you-via-B, breaking the audit trail).

The emerging solutions extend OAuth: **token exchange (RFC 8693)** to mint progressively narrower
tokens for each hop, and — the notable 2026 development — **Okta's Cross App Access (XAA)** protocol
(built with Auth0), which standardizes how one application's agent can securely call another
application's data *without a separate interactive credential exchange for every hop*, while
preserving scoped authority and audit. This is the kind of agent-native standard the layer needs,
and its emergence is significant. As of November 2026 it has a concrete standards path: the IETF
**Identity Assertion JWT Authorization Grant (ID-JAG)** draft underlies both Okta's XAA and the MCP
**Enterprise-Managed Authorization** extension (stable since June 2026), and Auth0 and Descope
shipped support by September. On the RFC 8693 side, AWS made On-Behalf-Of token exchange generally
available in AgentCore Identity in April 2026, so scope-narrowing exchange now ships inside a
hyperscaler agent runtime. ID-JAG is still a draft rather than an RFC, and still *emerging* rather
than adopted, so the multi-hop problem remains one of the layer's genuinely hard, unsettled
challenges. Cross-organization multi-hop
(the §06 cross-org multi-agent dream) is harder still, because it involves trust across
organizational boundaries, not just technical delegation.

---

## Agentic payments and commerce

The frontier of this layer — and one of the most contested new sub-layers in the whole agent stack
— is **agentic payments**: how an agent pays for things on your behalf, safely and with authorized
limits. This matters because agents that can *transact* (buy, subscribe, pay for services, pay other
agents) unlock enormous value (autonomous commerce, agent-to-agent economies) and enormous risk (an
agent that can spend your money is a serious thing to get wrong, especially given §12's injection
problem).

The core design requirement, shared across the proposals: **an agent should transact only within
explicit, verifiable authorization limits** — you authorize a specific amount, merchant, or purpose,
and the agent (even if hijacked) cannot exceed that mandate. The competing proposals:

![Agentic payment protocols: a contested new layer](../assets/charts/13_payment_protocols.png)

*Nov 2026 update: UCP added. ACP lowered (Instant Checkout wound down), Mastercard raised (US + EU
issuer enablement). Maturity scores are analyst judgment (inferred).*

*Dec 2026 update: AP2 raised (live in Gemini/Google Pay checkout). Visa raised (Agentic Ready
opened to 140+ merchants and PSPs, and its tokens sit behind both ChatGPT Wallet and Gemini
checkout). Maturity scores are analyst judgment (inferred).*

- **AP2 (Agent Payments Protocol)** — Google-originated (with payment networks), using signed
  *mandates* that cryptographically define what an agent is authorized to spend (amount, merchant,
  conditions), so the agent presents a verifiable authorization rather than holding your full
  payment credentials. Introduced in §06 as the payments layer of the interop stack. In April 2026
  Google **donated AP2 to the FIDO Alliance** and shipped v0.2 with "human-not-present" mandates.
  In November 2026 it reached its first large consumer deployment. Gemini's Tasks now check out
  through Google Pay over AP2, using Visa/Mastercard tokens and a spending cap the user sets.
- **Universal Commerce Protocol (UCP)** — Google's open commerce/checkout protocol (Jan 2026). It
  carries AP2 for payment authorization and exposes A2A/MCP bindings, and is now the merchant-facing
  layer of Google's stack (Universal Cart, announced at I/O 2026). Mastercard has reportedly backed it.
- **Agentic Commerce Protocol (ACP)** — OpenAI + Stripe, enabling agent-driven checkout via delegated
  payment tokens (note: *this* ACP is distinct from AGNTCY's Agent Communication Protocol in §06 —
  an unfortunate name collision). It was launched to power agent-initiated purchases within a
  controlled checkout, but in **March 2026 OpenAI wound down ChatGPT Instant Checkout** after weak
  uptake. ACP has since been refocused on merchant feeds and discovery, with merchants keeping
  their own checkout; the April 2026 spec added MCP compatibility. Stripe's Shared Payment Tokens
  remain the delegated-credential piece. OpenAI came back to the payment step in November 2026 with
  **ChatGPT Wallet**, in which its agents pay with network tokens from eligible Amex, Chase,
  Mastercard and Visa cards after biometric approval of each purchase. Launch materials describe the
  network tokens; how Wallet relates to ACP is not stated.
- **x402** — Coinbase's revival of the dormant HTTP 402 "Payment Required" status code for
  *stablecoin micropayments*, enabling agents (and services) to pay per-request with crypto —
  attractive for agent-to-agent and API micropayments where traditional card rails are too heavy.
  It is now governed by an x402 Foundation hosted at the Linux Foundation, with Cloudflare and AWS
  CloudFront edge support and (Nov 2026) Block's Lightning support. Analysts warn, though, that most
  on-chain "transactions" are protocol signaling and that real commercial volume is small and
  falling. TRM Labs puts genuinely agent-driven volume at only about $5–11K a month (inferred).
- **Card-network schemes** — Visa Intelligent Commerce and Mastercard Agent Pay, where the card
  networks issue *tokenized, agent-specific credentials* with spending controls, bringing the
  existing payment rails and trust infrastructure to agent commerce. Mastercard reports all US
  cardholders enabled since late 2025 and European issuers enabled at network level by mid-2026,
  plus a "Verifiable Intent" trust layer built with Google. Visa has an OpenAI partnership
  (June 2026) and agent signatures via its Trusted Agent Protocol on Cloudflare's Web Bot Auth, but
  said in September 2026 that Intelligent Commerce was still being deployed. In November 2026 Visa
  opened its Agentic Ready program to merchants and PSPs (140+ initial participants, no GA date).
  Visa and Mastercard tokens are the credentials behind both ChatGPT Wallet and Gemini's checkout.
  Mastercard also began piloting agent payments from bank accounts (UK Pay by Bank; PromptPay in
  Thailand).

The competitive dynamic is a genuine land-grab: **card networks (Visa, Mastercard), platforms
(OpenAI/Stripe, Google), and crypto (Coinbase) are all racing to be how agents pay**, and none is
yet dominant. It rhymes with the standards fights elsewhere (§15) — multiple credible proposals from
different power centers, no clear winner, likely eventual consolidation or coexistence. The stakes
are high because payments is where agent autonomy meets real money, and the security requirements
(authorization limits that hold even against a hijacked agent) are stringent. This sub-layer is
firmly **proposed-to-emerging** — real proposals with real backers, minimal production adoption — and
it is one of the most-watched frontiers because agentic commerce is a huge potential market gated on
getting the trust and authorization right. *Nov 2026 read:* the 2026 shake-out sorted the field
into layers more than it picked a winner. Authorization/mandates (AP2, now at FIDO; Mastercard
Verifiable Intent), merchant/checkout protocols (UCP, ACP), agent identification at the edge
(Visa TAP / Web Bot Auth) and settlement rails (card tokens, x402) increasingly stack together
instead of competing head-on. The flagship consumer checkout (ChatGPT Instant Checkout) was pulled
for lack of conversions, a reminder that demand, not just trust, is a gate. *Dec 2026 read:* the
holiday season brought agent checkout to the two largest assistants (ChatGPT Wallet, Gemini via
AP2). Both use card-network tokens, and both keep a human in the loop through per-purchase
biometric approval or confirmation, with user-set caps. That strengthens the card networks' position
and makes "human-present" consent the default pattern. How much agent-completed spending this
produced is not yet measured; Cyber Week's headline "AI-influenced" figures mostly count
recommendations and assisted shopping.

---

## The competitive and standards landscape

Agent identity spans **identity providers** (adapting IAM for agents), **agent-auth specialists**,
**standards bodies**, and **payment providers**. It is a layer where the incumbents (Okta, Microsoft,
the card networks) have strong positions because identity and payments are trust-heavy, incumbency-
favoring domains — but where agent-native startups are carving space.

### Competitive / standards table — agent identity and authentication

| Player | Category | Maturity | Focus | Notable (confidence) | Differentiator | Competitors |
|---|---|---|---|---|---|---|
| **Okta / Auth0** | Identity provider | shipped-reliable | Delegated agent auth | Cross App Access (XAA); Auth for GenAI; Agent SSO + Okta for AI Agents (Sep 2026); acquired Permiso (~$200M reported; closed Aug 26, 2026) (official) | Cross-app agent delegation; token vaulting; agent gateway | Microsoft Entra, WorkOS |
| **Microsoft Entra Agent ID** | Identity provider | shipped-reliable | Agent as first-class identity | GA spring 2026 with Agent 365; Conditional Access/ID Protection for agents GA Jul–Aug 2026; discovery of 60 local agent types in preview, Nov 2026 (official) | Agents governed in enterprise IAM | Okta, Google |
| **AWS AgentCore Identity** | Identity provider | shipped-reliable | Agent credentials and delegation in AWS | On-Behalf-Of token exchange GA Apr 2026; Secrets Manager credential providers Jun 2026 (official) | Token vault + OBO exchange built into a hyperscaler agent runtime | Entra Agent ID, Okta / Auth0 |
| **CyberArk (Palo Alto Networks)** | PAM / identity security | shipped-reliable | Privileged access for agent identities | ~$25B acquisition closed Feb 2026 (inferred) | Treats every agent as a privileged identity | Okta, SailPoint |
| **Oasis Security (now Cyera Identity)** | NHI / agent identity | shipped-reliable | Non-human & agent access governance | Cyera's ~$1B acquisition completed Sep 2026 (official) | NHI discovery + agent access management | Astrix (Cisco), Entro (SailPoint) |
| **SGNL (CrowdStrike)** | Authorization | shipped-reliable | Context-aware runtime authorization | ~$740M acquisition announced Jan 2026 (official) | Zero-standing-privilege for human/machine/agent | Okta, CyberArk |
| **WorkOS** | Identity infra | shipped-reliable | Auth infra for AI apps | Multi-hop delegation work (inferred) | Developer-first agent auth infra | Stytch, Descope |
| **Stytch** | Auth infra | shipped-reliable | Agent/user auth | Agent auth features (inferred) | Embedded agent + user auth | WorkOS, Descope |
| **Descope** | Auth infra | shipped-reliable | Agentic auth flows | Agentic identity; XAA / ID-JAG support Sep 2026 (official) | Flow-based agent auth | Stytch, WorkOS |
| **Arcade.dev** | Tool auth | shipped-reliable | Per-user tool OAuth | Auth-centric tool platform (inferred) | Delegated auth for agent tools (§04) | Composio, native OAuth |
| **OAuth 2.1 / OIDC** | Standard | shipped-reliable | Delegated authorization | IETF; MCP-required, hardened in MCP 2026-07-28 (iss validation, issuer binding) (official) | The foundation everything extends | (none — standard) |
| **ID-JAG / MCP Enterprise-Managed Authorization** | Standard | demoed-brittle | Cross-app agent delegation | IETF draft; MCP extension stable Jun 2026; Okta, Auth0, Descope support (inferred) | IdP-brokered agent access without per-app consent | RFC 8693 token exchange |
| **NIST NCCoE agent identity project** | Standards/guidance | research-only | Reference architecture | Concept paper Feb 2026; 10 design tenets Oct 2026 (official) | Neutral government baseline for agent IAM | (none — guidance) |
| **SPIFFE/SVID** | Standard | shipped-reliable | Machine identity | CNCF (official) | Workload/agent machine identity | client-credentials |
| **AP2** | Payment standard | demoed-brittle | Agent payments | Google + networks; donated to FIDO Alliance, v0.2, Apr 2026 (inferred); live in Gemini checkout via Google Pay, Nov 2026 (official) | Signed spend mandates | ACP, card schemes |
| **Universal Commerce Protocol (UCP)** | Commerce standard | demoed-brittle | Agent checkout/commerce | Google, Jan 2026; carries AP2 (official) | Merchant-facing protocol with A2A/MCP bindings | ACP |
| **Agentic Commerce Protocol** | Payment standard | demoed-brittle | Agent checkout | OpenAI + Stripe (official); ChatGPT Instant Checkout wound down Mar 2026 (inferred) | Delegated checkout tokens; now feed/discovery-led | AP2/UCP, x402 |
| **x402** | Payment standard | demoed-brittle | Crypto micropayments | Coinbase; x402 Foundation (Linux Foundation); Cloudflare/AWS edge (inferred) | HTTP 402 stablecoin payments | AP2, card schemes |
| **Visa Intelligent Commerce** | Payment network | demoed-brittle | Agent card credentials | Visa (official); OpenAI partnership Jun 2026 (inferred); Agentic Ready opened to 140+ merchants/PSPs Nov 2026 (official) | Tokenized agent card credentials + Trusted Agent Protocol | Mastercard, ACP |
| **Mastercard Agent Pay** | Payment network | demoed-brittle | Agent payments | Mastercard (official); US cardholders and EU issuers enabled; Verifiable Intent; Pay by Bank agent pilots Nov–Dec 2026 (inferred) | Agent Pay tokens on card rails | Visa, ACP |
| **Stripe (agent tooling)** | Payments platform | shipped-reliable | Agent commerce infra | Stripe agent tools + ACP (official) | Developer payment infra for agents | card networks |
| **ChatGPT Wallet (OpenAI)** | Agent wallet | demoed-brittle | Agent purchases inside ChatGPT | Launched Nov 13, 2026 for US Pro users; Amex, Chase, Mastercard, Visa cards (official) | Network tokens; card details hidden from agent and merchant; biometric approval per purchase | Gemini + Google Pay (AP2), Visa Intelligent Commerce |

That is twenty-two entries after the December 2026 update (AWS AgentCore Identity and ChatGPT Wallet
added), spanning identity providers, identity-security acquirers, auth infra startups, standards, and payment providers. The structural read: **identity is incumbency-favoring (Okta,
Microsoft, the card networks lead because trust favors incumbents), agent-native startups (WorkOS,
Stytch, Descope, Arcade) build the developer infrastructure, and the payment sub-layer is a fresh
contested land-grab.** The whole layer is early — the foundations are solid (OAuth/OIDC), the
agent-native extensions are emerging (XAA, Entra Agent ID), and payments are barely started — which
is exactly the 3.0-maturity, high-contestedness picture the executive summary paints. The 2026
addition to that picture is **consolidation**. Palo Alto/CyberArk, CrowdStrike/SGNL,
SailPoint/Entro, Cisco/Astrix (reported), Okta/Permiso and Cyera/Oasis (the last two closed by
September) all bought agent or non-human-identity capability within about ten months, so the incumbency advantage is being
reinforced by acquisition.

---

## The non-human-identity explosion

A framing that gained traction in enterprise security circles: agents are accelerating the
**non-human identity (NHI) explosion.** Enterprises already have more machine/service identities than
human ones (API keys, service accounts, workload identities), and agents multiply this dramatically —
every agent, and every sub-agent, is a non-human identity that must be provisioned, scoped, secured,
monitored, and deprovisioned. This creates a governance challenge at scale:

- **Sprawl.** A large enterprise deploying agents can rapidly accumulate thousands of agent
  identities, each with credentials and permissions — a governance and attack-surface nightmare if
  unmanaged (orphaned agents with live credentials, over-permissioned agents, unmonitored agents).
- **Lifecycle management.** Agents need the full identity lifecycle — provisioning with least
  privilege, rotation of credentials, monitoring of usage, and *deprovisioning* when retired.
  Orphaned agent credentials are a classic security liability, and agents make orphaning easy (spin
  up an agent, forget it).
- **Ownership and accountability.** Every agent identity should have a human or team owner
  accountable for it — who deployed it, who's responsible when it misbehaves. Ungoverned agents with
  no clear owner are both a security and an accountability gap.
- **Visibility.** Security teams need to *see* all the agent identities in their environment, what
  they can access, and what they're doing — the discovery problem that NHI-governance tools (and now
  agent-identity features in Okta, Microsoft Entra, and specialized NHI vendors) address.

The enterprise implication: **agent identity governance is becoming a distinct discipline within
IAM**, driven by the NHI explosion agents cause. The vendors positioning here — the identity
incumbents extending to agents, plus non-human-identity specialists — are addressing a real,
scaling problem: not just *how* an agent authenticates (the OAuth mechanics) but *how an enterprise
governs a fleet of thousands of agent identities* without losing control. This governance layer is
early but growing fast, because the sprawl is real and the incidents (orphaned or over-permissioned
agents) are starting to bite. 2026 showed it in the deal flow. The NHI specialists are being
absorbed by identity and security platforms (Oasis by Cyera for ~$1B, now Cyera Identity; Entro by
SailPoint; Astrix reportedly by Cisco; Permiso by Okta, closed Aug 2026). Okta now ships shadow-agent
discovery as a product feature, and Microsoft previewed discovery of local coding agents in Entra
(Nov 2026).

## Credential vaulting and secrets management

A practical pattern central to agent auth is **credential vaulting** — securely storing the
credentials/tokens an agent needs and injecting them at the point of use, rather than embedding them
in the agent or its prompt. Auth0's token vaulting and similar features exemplify this:

- **The vault holds the real credentials** (OAuth tokens, API keys for the services the agent needs
  to call), and the agent requests them from the vault at use time, scoped and audited — so the
  secrets never live in the agent's context (where a prompt injection could exfiltrate them, §12) or
  in code.
- **Just-in-time, scoped injection.** The credential is provided for a specific call, minimally
  scoped, and not retained — limiting exposure. The agent never "holds" broad standing credentials.
- **Audit and revocation.** Every credential use is logged (who/what/when), and access can be
  revoked centrally — the accountability and control the raw "give the agent an API key" approach
  lacks.

The pattern is also attracting dedicated products: in October 2026 secrets-management vendor
Infisical raised a $40M Series B partly to build an "Agent Vault" broker that keeps agents away
from real credentials (inferred).

The security value connects directly to §12: **keeping credentials out of the agent's context and
in a vault limits what a hijacked agent can steal or misuse** — an injection can't exfiltrate a
credential the agent never holds, and can't exceed the scope the vault enforces. Credential vaulting
is thus both an auth-convenience pattern (manage all the agent's credentials centrally) and a
security control (minimize credential exposure), and it is a maturing best practice for production
agents that touch multiple authenticated services. Naively embedding API keys in agent prompts or
code — still distressingly common — is the anti-pattern it replaces.

## Agent discovery and verifiable trust

For agents to interact with *each other* (the §06 multi-agent, cross-org vision), they need not just
to authenticate but to *discover and trust* one another — a harder problem than user-agent auth:

- **Discovery.** How does agent A find an agent with a needed capability and know it's legitimate?
  The A2A "Agent Card" (§06) advertises capabilities and endpoints, but *trusting* the advertised
  agent is separate from finding it.
- **Verifiable identity and credentials.** An agent should be able to *prove* who it is and what
  it's authorized to do — via cryptographic identity (DIDs — decentralized identifiers, as in ANP)
  and verifiable credentials (cryptographically signed attestations of an agent's attributes/
  permissions). This lets agent B verify agent A's claims without a central authority, enabling
  cross-org trust.
- **Reputation and attestation.** Beyond identity, *trust* needs some notion of reputation or
  third-party attestation (this agent is operated by this reputable org, has behaved well) — barely
  existent for agents, and a hard problem (reputation systems are gameable, and agents are new).

The state: **agent-to-agent discovery is emerging (Agent Cards), verifiable agent identity is early
(DIDs, verifiable credentials being explored), and agent reputation/trust is largely unsolved.**
This is precisely why §06 named identity/trust as the gating constraint on cross-org multi-agent —
the *plumbing* to connect agents exists, but the *trust infrastructure* to safely let them transact
across organizational boundaries does not. Building that trust infrastructure — verifiable identity,
credentials, reputation, and the governance around them — is one of the deeper unsolved problems
that gates the more ambitious agent-economy visions, and it is where identity (§13), multi-agent
(§06), and standards (§15) converge.

## Human-agent accountability and audit

A dimension that regulation (§12) and enterprise governance make critical: **when an agent acts, who
is accountable, and how is it audited?** Identity is the foundation of accountability:

- **Attribution.** Every agent action should be attributable — to the agent, to the human it acted
  on behalf of (in OBO), and to the owner of the agent. The identity layer provides this attribution
  (the token/identity that authorized the action), which is the basis for both security
  investigation and accountability.
- **Audit trails.** A complete, tamper-evident log of what agents did, on whose authority, and why
  (connecting to §11's observability) is a compliance requirement and an accountability necessity.
  The identity layer supplies the "on whose authority" that makes the audit meaningful.
- **The accountability gap.** For *autonomous* agents (not acting OBO for a specific human), the
  accountability question is genuinely unsettled — if an autonomous agent causes harm, is the owner
  liable? The deployer? This connects to §12's liability discussion and is an open legal/governance
  question that identity partly addresses (by establishing ownership) but doesn't resolve.

The principle: **identity is the foundation of agent accountability** — you cannot hold an agent (or
its owner) accountable for actions you can't attribute, and you can't attribute actions without
identity. This is why the identity layer, immature as it is, is essential infrastructure for
*trustworthy* agents, not just *functional* ones: it is what makes agent actions attributable,
auditable, and — ultimately — governable. An agent economy without accountability is untenable, and
accountability is built on identity.

## Identity/auth and the other layers

- **↔ Security (§12).** Permission scoping — the load-bearing security defense — *is* the
  authorization half of this layer; §12 and §13 are inseparable. Scoped, revocable, least-privilege
  agent credentials are how you limit a hijacked agent's blast radius.
- **↔ Tool use (§04).** The hard part of real tools is authenticating to third-party services;
  tool-auth platforms (Arcade, Composio) live at the §04/§13 boundary.
- **↔ Multi-agent (§06).** Cross-org agent-to-agent trust needs agent identity — the gating
  constraint on cross-org multi-agent. Multi-hop delegation is the agent-to-agent auth problem.
- **↔ Memory (§03).** Per-user memory isolation is an authorization problem (scope memory to the
  right principal); cross-tenant leakage is an auth failure.
- **↔ Enterprise platforms (§14).** Enterprise agent governance (who can deploy agents, what they
  can access) is built on this identity layer; agent lifecycle management is IAM for agents.

---

## Failure modes specific to identity/auth

1. **Over-broad grants.** The agent gets more scope than the task needs, widening blast radius.
   Mitigate with least-privilege scoped consent.
2. **Credential leakage/spread.** Tokens spread across systems (e.g., passing full tokens
   multi-hop). Mitigate with token exchange to narrower downstream tokens.
3. **Multi-hop authority loss.** Authority doesn't propagate correctly across hops (over-grant or
   broken audit). Mitigate with XAA-style cross-app delegation and RFC 8693.
4. **Unrevocable/long-lived access.** The agent's access can't be quickly cut off. Mitigate with
   short-lived tokens and instant revocation.
5. **Payment authorization bypass.** A hijacked agent exceeds spending limits. Mitigate with signed
   mandates/limits enforced outside the agent (AP2-style), not in the prompt.
6. **Ungoverned autonomous agents.** Standing agents without clear ownership, lifecycle, or audit.
   Mitigate with first-class agent identity governance (Entra Agent ID, Okta).
7. **Confused-deputy via inherited authority.** The agent's inherited authority is misused (§12).
   Mitigate with scoping + gating on consequential actions.

---

## The agent as economic actor

Looking beyond authentication mechanics to where this layer is heading, the ambitious vision is the
**agent as a full economic actor** — an entity that can not only act on your behalf but *transact,
contract, and participate in an economy* semi-independently. This vision, still largely speculative,
requires the whole identity/auth/payment layer to mature:

- **Agents paying agents.** In a multi-agent economy (§06), one agent pays another for a service
  (data, computation, a task) — requiring agent-to-agent payments (x402's micropayment use case),
  agent identity (who's paying whom), and trust (is the paid agent legitimate). This is the
  micro-economic substrate of the "internet of agents" vision.
- **Agents as autonomous purchasers.** An agent that autonomously buys what it needs to accomplish a
  goal (subscribe to an API, purchase data, book a service) within authorized limits — agentic
  commerce at its fullest, requiring robust spending mandates (AP2-style) that hold against §12's
  injection risk.
- **Agents with budgets and accountability.** An agent operating with a budget, accountable for its
  spending, auditable — treating the agent as a semi-autonomous economic entity with financial
  controls, which requires identity (whose budget), payments (how it spends), and audit (what it
  spent).

The requirements this imposes make clear why the layer matters: **an agent economy is built entirely
on identity, authorization, payments, and accountability** — exactly this layer — and every piece is
early. The vision is compelling (autonomous agents transacting to accomplish goals, an economy of
specialized agents trading services) and the infrastructure is nascent (payments proposed, agent
identity emerging, agent trust largely unsolved). This is why agentic commerce is one of the
most-watched-but-least-mature frontiers: the *value* is potentially enormous, and the *trust
infrastructure* to realize it safely — which is this layer — is barely built. The gap between the
agent-economy vision and the identity/payment/trust reality is one of the widest capability-vs-
infrastructure gaps in the whole document, and closing it is a multi-year project that this layer's
maturation gates.

## A brief history of agent identity

The arc explains why this is the least-mature layer. **Before 2024**, agent identity was a
non-problem — early agents either used the developer's own credentials (hard-coded API keys) or acted
in a single user's session with that user's login. There was no notion of "the agent's identity"
distinct from the human's or the developer's, because agents weren't doing enough, across enough
systems, on behalf of enough different users, for it to matter.

**2024** surfaced the problem as agents gained tools and acted across services: the "how does the
agent authenticate to Gmail/Salesforce/the database on the user's behalf" question became concrete,
and teams hacked it with stored OAuth tokens and ad-hoc delegation. The multi-user problem (an agent
serving many users, each with their own permissions) and the multi-hop problem emerged. **2025** was
when the layer began to formalize: MCP's spec required OAuth 2.1 for remote servers (making proper
delegated auth a standard requirement), the identity providers (Okta, Auth0, Microsoft) started
treating agents as first-class identities, agent-auth startups (WorkOS, Stytch, Descope, Arcade)
built developer infrastructure, and the payment networks and platforms began proposing agentic
payment standards (AP2, ACP, x402, Visa/Mastercard schemes) as agent commerce loomed.

**2026** is the current state: the OAuth foundation is solid and required, agents are becoming
governed first-class identities in enterprise IAM, cross-app delegation (XAA) is emerging, the
non-human-identity governance challenge is recognized, and agentic payments are a contested
land-grab. But the layer remains the least mature — the agent-native pieces (multi-hop, cross-org
trust, verifiable agent identity, payments) are emerging-to-proposed, not adopted. The arc is
earlier than any other layer's because the problem itself is newest: identity for *acting-on-behalf-
of-humans-across-systems agents* is a genuinely novel problem, and the field is inventing it in real
time on top of the web-auth foundation. The second half of 2026 added the first standards-body
guidance (NIST's ten design tenets), a hardened MCP auth spec, a stable cross-app delegation
extension, and a wave of identity-vendor acquisitions, but none of the agent-native pieces is yet
an adopted standard. By December the first mainstream agent checkouts (ChatGPT Wallet, Gemini via
AP2) were live on card-network tokens. Its immaturity is why it gates so much (§04, §06, §12), and
its maturation is a precondition for the autonomy, cross-org collaboration, and commerce that the
rest of the stack is reaching toward.

## Roadmap and outlook (confidence-tagged)

- **OAuth 2.1 + OIDC remain the delegated-auth foundation** *(official; high confidence).* The web-
  auth standards, extended for agents (MCP-required OAuth, PKCE, token exchange), are the settled
  base; agent-native standards build on them. — *Nov 2026: confirmed. MCP 2026-07-28 tightened
  rather than replaced the OAuth profile.* — *Dec 2026: unchanged. There was no new MCP spec
  release, and the opencode flaw showed that OAuth metadata from untrusted servers must be
  validated.*
- **Agents become first-class enterprise identities** *(official trend; high confidence).* Agent
  identity governance (Entra Agent ID, Okta/Auth0 agent features) matures — agents get owned,
  scoped, audited, and lifecycle-managed like other principals. — *Nov 2026: confirmed. Entra
  Agent ID is GA, Okta has Agent SSO, and NIST's tenets call for a separate agent identity
  lifecycle.* — *Dec 2026: extending to the desktop. Entra Agent ID now previews discovery of local
  coding agents.*
- **Multi-hop and cross-app delegation standards emerge** *(inferred; medium confidence).* XAA and
  similar solve the multi-hop problem for common cases; cross-organization multi-hop stays harder,
  gated on cross-org trust. — *Nov 2026: partly. ID-JAG/Enterprise-Managed Authorization is stable
  in MCP and shipping from three IdPs, but it is an intra-enterprise, IdP-brokered pattern; no
  agent-specific OAuth draft has been adopted by an IETF working group, and cross-org delegation
  is untouched.* — *Dec 2026: unchanged. AWS's GA On-Behalf-Of exchange (Apr 2026) is another
  intra-platform building block.*
- **Agentic payments consolidate slowly and contestedly** *(speculative; medium confidence).* The
  land-grab (AP2, ACP, x402, card schemes) resolves toward a few surviving approaches — likely the
  card networks' rails plus one or two platform/crypto options — over 2026–2027; agentic commerce
  scales as authorization-limit trust is established. — *Nov 2026: not yet, and the shape is
  changing. Protocols are layering (AP2 mandates under UCP/ACP checkout over card or x402
  settlement) rather than eliminating each other. AP2 moved to FIDO, OpenAI's Instant Checkout was
  pulled, and x402's real volume is tiny. The card networks look strongest.* — *Dec 2026: the card
  networks strengthened further. ChatGPT Wallet and Gemini's AP2 checkout both run on
  card-network tokens (Visa and Mastercard, plus Amex in Wallet), and x402 remains marginal for
  agent spending.*
- **Identity/auth stays a gating constraint that gradually loosens** *(inferred; high confidence).*
  As the agent-native pieces mature, more autonomy (especially cross-org and transactional) becomes
  safely possible — this layer maturing is a precondition for the more ambitious multi-agent and
  commerce visions. — *Nov 2026: unchanged.*
- **New (Nov 2026): Identity platforms become the agent control plane via M&A** *(inferred; high
  confidence).* After the 2026 run of deals (CyberArk, SGNL, Entro, Oasis, Permiso), expect agent
  discovery, kill switches and runtime authorization to be bundled into IAM suites by 2027. That
  squeezes standalone NHI vendors. — *Dec 2026: on track. Permiso (Okta) and Oasis (now Cyera
  Identity) have closed, and Microsoft is bundling local-agent discovery and an MCP Firewall into
  Entra.*
- **New (Nov 2026): NIST tenets become procurement language** *(speculative; medium confidence).*
  NIST's ten agent-IAM design tenets and the NCCoE demonstration (now including software
  development agents) are likely to be cited in US federal and regulated-industry requirements
  ahead of any formal Special Publication.
- **New (Nov 2026): Agent payments shift from "which protocol" to "who carries liability"**
  *(speculative; medium confidence).* With mandates and agent tokens available, the open questions
  are disputes, chargebacks and liability for agent-initiated purchases. Network rules (Visa,
  Mastercard) will decide them sooner than protocol specs. — *Dec 2026: early signs. The first
  mainstream products sidestep the question with per-purchase human approval, and Visa's Agentic
  Ready is an assessment framework, not a liability rulebook.*

---

## Fine-grained authorization: the scoping engine

Underneath the OAuth delegation flow sits the question of *what specifically* an agent is allowed to
do — **fine-grained authorization (FGA)** — and this is where permission scoping (§12's load-bearing
defense) becomes concrete. Coarse OAuth scopes ("email.read") are a start, but real agent
authorization often needs finer control: *this* agent can read *these specific* records for *this*
user in *this* context, but not others.

The relevant technologies, mostly adapted from modern authorization systems:

- **Relationship-based access control (ReBAC).** Systems like **OpenFGA** (CNCF, inspired by Google
  Zanzibar) and **Auth0 FGA** model permissions as relationships ("user X can view document Y
  because X is a member of team Z that owns Y"), enabling fine-grained, context-aware authorization
  decisions. For agents, this means an agent's access can be scoped to exactly the resources the
  on-behalf-of user is entitled to, checked per-request.
- **Policy-as-code.** Engines like **Cedar** (AWS's authorization language) and **OPA/Rego** (Open
  Policy Agent) express authorization policies as code, evaluated at decision time — letting teams
  define precisely what agents can do under what conditions, and change it without redeploying.
- **Permission-aware retrieval and action.** Tying FGA into the agent's actions means every tool
  call and every retrieval (§07) checks the requesting principal's permissions — so the agent
  physically cannot retrieve or act on resources the user isn't entitled to. This is how the
  permission-aware retrieval requirement (§07) and least-privilege action (§12) are actually
  implemented: an FGA check gates each access.

The importance for agents: **fine-grained authorization is the enforcement mechanism behind
least-privilege scoping** — it's what turns "the agent should only access what it's entitled to" from
a principle into an enforced reality, checked on every access. As agents act across more resources on
behalf of more users, coarse scopes become inadequate and FGA becomes necessary — which is why the
authorization vendors (OpenFGA/Auth0 FGA, Cedar, OPA, and specialists like Oso and Permit.io) are
increasingly positioning for the agent use case. The maturity here is better than the payment
sub-layer (FGA technology is real and adopted for non-agent uses) but its *application to agents* —
wiring FGA checks into every agent action and retrieval — is emerging practice, not yet default. It
is, however, one of the more tractable pieces of the identity layer, because it builds on
authorization technology that already works; the work is applying it to agents, not inventing it.

## Section takeaways

- Agent identity/auth is the **lowest-maturity layer** (3.0) — a problem invented in real time: how an
  agent acts on your behalf, across systems, without your passwords, with scoped/revocable/auditable
  authority. It is the gating constraint §04, §06, and §12 all point to.
- **Agents break traditional IAM** — they act *on behalf of* humans (not as them), chain across
  systems (multi-hop), need dynamic fine-grained revocable scope, and are manipulable — so the field
  extends web-auth standards and invents agent-native pieces.
- Two patterns: **on-behalf-of (delegated, inherits scoped user permissions — copilots)** and
  **autonomous (standing agent identity — continuous agents)**; agents are becoming **first-class
  enterprise identities**.
- The mature core is **scoped, consented, short-lived, revocable OAuth 2.1 delegation** (MCP-
  required), mapping directly to §12's least-privilege/blast-radius principles; **multi-hop
  delegation** (XAA, RFC 8693 token exchange) is the hard, emerging frontier.
- **Agentic payments** is a contested new land-grab (AP2/Google, now at FIDO; UCP/Google;
  Agentic Commerce Protocol/OpenAI+Stripe; x402/Coinbase; Visa/Mastercard schemes), all requiring
  authorization limits that hold even against a hijacked agent (§12). It is proposed-to-emerging
  with no winner yet, and by late 2026 the protocols were stacking into layers more than competing
  (OpenAI's Instant Checkout retreat showed demand is a gate too). The 2026 holiday season's first
  mainstream agent checkouts (ChatGPT Wallet, Gemini via AP2) ran on card-network tokens with
  per-purchase human approval or user-set caps.
- The layer is **incumbency-favoring** (Okta, Microsoft, card networks lead; agent-native startups
  build developer infra) and **early** — foundations solid, agent-native extensions emerging,
  payments barely started — and its maturing is a precondition for ambitious autonomy.
- The **agent-as-economic-actor** vision (agents paying agents, autonomous purchasing, agent budgets)
  is one of the widest capability-vs-infrastructure gaps in the document: the potential value is
  enormous, and the trust/identity/payment infrastructure to realize it safely — this layer — is
  barely built, making agentic commerce a most-watched-but-least-mature frontier. In short: the
  agent economy runs entirely on this layer, and this layer is the least finished of them all, which
  makes its steady, coordination-dependent maturation one of the quietly decisive storylines of the
  next few years.

- **Fine-grained authorization** (ReBAC/OpenFGA, Cedar, OPA) is the enforcement mechanism behind
  least-privilege scoping — turning "the agent should only access what it's entitled to" into a
  per-request enforced check, and it is one of the more tractable pieces because it builds on
  authorization tech that already works. **Credential vaulting** keeps secrets out of the agent's
  context (a §12 control), and **identity is the foundation of accountability** — you can't hold an
  agent or its owner accountable for actions you can't attribute.
- The layer lags because it is a **coordination problem** (many independent parties must agree),
  layered on a genuinely novel problem — so it matures slowly, and its maturation is the precondition
  for the autonomy, cross-org multi-agent, and agent-economy visions the rest of the stack reaches
  toward.

*Word count target: 5,500. This section: ~8,900 after the December 2026 update (approx., via `wc`).*

## Sources (November 2026 update)

- https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/
- https://workos.com/blog/mcp-2026-spec-agent-authentication
- https://workos.com/blog/mcp-enterprise-managed-authorization-id-jag
- https://www.descope.com/press-release/cross-app-access-xaa-support
- https://guptadeepak.com/ciam-compass/changelog/cross-app-access-converges-2026/
- https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd
- https://www.nist.gov/news-events/news/2026/09/comments-software-and-agentic-ai-identity-concept-paper
- https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems
- https://www.ietf.org/archive/id/draft-klrc-aiagent-auth-00.html
- https://datatracker.ietf.org/doc/draft-oauth-ai-agents-on-behalf-of-user/
- https://learn.microsoft.com/en-za/entra/agent-id/whats-new-agent-id
- https://mc.merill.net/message/MC1395007
- https://www.okta.com/newsroom/press-releases/okta-brings-first-class-identity-to-ai-agents-with-agent-sso/
- https://www.forrester.com/blogs/oktane-2026-recap-okta-announces-a-unified-iam-control-plane-with-agent-governance-and-identity-details-remaining-unclear/
- https://techcrunch.com/2026/07/30/okta-buys-ai-security-startup-permiso-source-says-for-about-200m/
- https://thenextweb.com/news/cyera-oasis-security-1bn-ai-agent-identity-acquisition
- https://siliconangle.com/2026/06/15/sailpoint-acquires-ai-agent-security-startup-entro-reported-200m/
- https://www.businesswire.com/news/home/20260107999523/en/CrowdStrike-to-Acquire-SGNL-to-Transform-Identity-Security-for-the-AI-Era/
- https://techinformed.com/palo-alto-closes-cyberark-deal-adds-identity-pillar/
- https://pomegra.io/startups/infisical-raises-40m-at-600m-for-ai-agent-security-2026-2026-11-03
- https://developers.googleblog.com/under-the-hood-universal-commerce-protocol-ucp/
- https://www.tokenpost.com/news/technology/45562
- https://digiday.com/marketing/shopify-says-purchases-are-coming-inside-chatgpt-through-agentic-storefronts-as-openai-retreats-on-instant-checkout/
- https://usa.visa.com/about-visa/newsroom/press-releases.releaseId.22496.html
- https://www.pymnts.com/partnerships/2026/visa-launches-agentic-commerce-partnership-with-tencent/
- https://blog.cloudflare.com/secure-agentic-commerce/
- https://www.mastercard.com/us/en/news-and-trends/stories/2025/agentic-commerce-momentum.html
- https://finance.yahoo.com/markets/crypto/articles/x402-foundation-activated-27-old-152440828.html
- https://www.infoq.com/news/2026/07/cloudflare-aws-x402-micropayment/

## Sources (December 2026 update)

- https://openai.com/blog/introducing-chatgpt-wallet
- https://help.openai.com/en/articles/20001654
- https://9to5mac.com/2026/11/13/openai-launches-chatgpt-wallet-enabling-dot-agents-to-make-purchases
- https://unite.ai/google-makes-tasks-in-gemini-free-and-adds-calls-and-payments
- https://scalevise.com/resources/gemini-google-pay-ap2-purchasing-controls/
- https://ppc.land/stripe-and-paypal-among-140-plus-firms-testing-visas-ai-agent-payments
- https://www.financexmagazine.com/post/visa-opens-agentic-commerce-acceptance-to-merchants-and-psps
- https://finance.yahoo.com/technology/ai/articles/mastercard-krungthai-bank-expand-agentic-010000428.html
- https://salesforce.com/news/stories/cyber-week-ai-sales-2026
- https://news.adobe.com/news/2026/09/adobe-us-holiday-shopping-season-to-hit-record
- https://investor.salesforce.com/news/news-details/2025/Salesforce-Data-AI-and-Agents-Propel-Cyber-Week-to-Record-336-6B-in-Global-Spend/default.aspx
- https://www.trmlabs.com/trm-tech-blog/whos-actually-paying-measuring-ai-agent-payments-onchain
- https://aws.amazon.com/about-aws/whats-new/2026/04/amazon-bedrock-agentcore
- https://aws.amazon.com/about-aws/whats-new/2026/06/agentcore-identity-secrets-manager/
- https://www.okta.com/newsroom/press-releases/okta-signs-definitive-agreement-to-acquire-permiso-security/
- https://techintelpro.com/news/ai/agentic-ai/cyera-completes-1-billion-acquisition-of-oasis-security
- https://labs.cloudsecurityalliance.org/research/csa-research-note-mcp-launch-path-rce-opencode-copilot-20261/
- https://petri.com/top-10-microsoft-ignite-2026-announcements/
- https://virtualizationreview.com/articles/2026/11/17/microsoft-ignite-2026-top-azure-announcements-for-enterprise-it.aspx
- https://blog.modelcontextprotocol.io/
