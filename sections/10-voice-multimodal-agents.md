# 10 — Voice and Multimodal Agents

*Agents you talk to. Real-time voice architecture, multimodal I/O, and the brutal latency
constraint that governs everything. Target: 6,000 words. Current as of early December 2026
(builds on the snapshot of July 22, 2026; updated November and December 2026).*

---

## The layer where milliseconds are the product

Voice agents are a distinct engineering discipline because they add a constraint no other
layer faces so severely: **real-time latency.** A text agent that takes five seconds to respond
is mildly annoying; a voice agent that takes five seconds to respond is *broken* — human
conversation runs on sub-second turn-taking, and a voice agent that violates that timing feels
unnatural, frustrating, and robotic regardless of how good its content is. The executive
summary scores this layer **6.0/10 maturity, 6.0/10 bottleneck severity** — more mature than the
deep bottlenecks (memory, security) because the core pipeline works, but constrained by the
unforgiving latency budget that makes everything harder.

Voice is also the agent interface most people will actually *experience* first-hand — through
customer-service lines, scheduling assistants, and increasingly consumer devices — which makes it
the layer where the general public forms its intuitions about whether "AI agents" work. A voice
agent that stumbles on latency or interruption does more reputational damage than a clunky text
agent, because the failure is immediate, audible, and emotionally salient. That raises the stakes
on getting the engineering right, and it is part of why this layer attracts such intense platform
competition despite the core pipeline being, in principle, well understood.

The defining number: **natural conversation requires end-to-end round-trip latency under ~900ms,
with sub-700ms widely accepted as good and sub-500ms as excellent.** That budget — from the
moment the user stops speaking to the moment the agent starts speaking — must accommodate
detecting that the user finished, understanding what they said, thinking of a response, and
starting to speak it. Every architectural decision in voice agents is downstream of fitting
inside that budget, and the layer's whole engineering story is the fight against the clock.

---

## What changed since November 2026 (December 2026 update)

November brought iteration, not new physics. Full-duplex S2S got its first point release
(GPT-Live-1.1). Microsoft entered the S2S model race with a model listed at **one cent per audio
minute**. Amazon's Nova 2.5 Sonic, released in October and missed by the November update, brought
better reasoning and tool calling to AWS. Microsoft also bundled voice-agent orchestration into
Foundry, which squeezes the orchestration tier from above. Capital kept concentrating at the
application and full-stack ends: Sierra doubled to $30B, and ElevenLabs was reported in talks at
~$33B. Smaller players consolidated or shut down. Tags follow §17.

- **Oct 5, 2026 — Amazon Nova 2.5 Sonic reaches GA on Bedrock** (missed in November). AWS says it
  improves reasoning, instruction following and tool calling over Nova 2 Sonic. It has a 256K
  context window, supports voice and text in one session, and runs in four regions *(official)* —
  [AWS model card](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-5-sonic.md).
  In one customer evaluation cited by AWS, tool-call accuracy rose from 73% to >90% *(inferred;
  single customer)* —
  [AWS Builder Center](https://builder.aws.com/content/3KJAQYY0FWlxLkdJxeA6wp7VOaD/getting-started-with-nova-sonic).
- **Sep–Oct 2026 — Research targets the duplex logging and tools gap.** Preprints describe an
  open full-duplex S2S model with tool calling (NemotronLabs VoiceChat) and streaming user
  transcription inside full-duplex models. A survey proposes evaluation from component quality up
  to grounded outcomes *(research-only; preprints)* —
  [arXiv 2609.21967](https://arxiv.org/pdf/2609.21967),
  [arXiv 2609.15759](https://arxiv.org/pdf/2609.15759),
  [arXiv 2609.30798](https://arxiv.org/pdf/2609.30798).
- **Nov 6, 2026 — Phonic raises a $27.5M Series A** for S2S models for voice agents. Guava raises
  a $12.5M seed round for voice calls in regulated industries *(inferred; funding roundups)* —
  [CX Network](https://www.cxnetwork.com/cx-experience/news/every-cx-start-up-funding-deal-you-need-to-know-november-6),
  [FinTech Global](https://fintech.global/2026/11/06/guava-secures-12-5m-for-high-stakes-voice-ai-calls/).
- **Nov 10–16, 2026 — Consolidation week.** ElevenLabs ships Scribe v3 and Scribe v3 Live
  (streaming STT), moving into Deepgram's and AssemblyAI's segment, and agrees to acquire Kotoba.
  Kotoba is the Japanese voice lab whose model Salesforce uses in Agentforce Voice. Dialpad and Ada
  agree to merge, and Baseten previews a Voice Agent Stack. The company behind the on-device
  Moonshine voice framework enters liquidation *(inferred; weekly digests)* —
  [Voice AI Space W46](https://www.voiceaispace.com/news/voice-ai-news-2026-11-15-w46),
  [W47](https://www.voiceaispace.com/news/voice-ai-news-2026-11-22-w47).
- **Nov 17, 2026 — Microsoft AI announces MAI Realtime 1** at Ignite. It is an S2S model listed at
  **$0.01 per audio minute**, with reasoning tokens billed separately at $1/$5 per million in/out.
  It is compatible with the OpenAI Realtime API and is in limited-access preview in Foundry.
  Microsoft claims it beats GPT voice models *(official pricing via coverage; quality claim
  vendor-reported)* —
  [Scalevise](https://scalevise.com/resources/microsoft-mai-realtime-1-pricing-preview-gpt-realtime-claims/),
  [Voice AI Space](https://www.voiceaispace.com/articles/microsoft-mai-realtime-1-speech-to-speech-model).
- **Nov 18, 2026 — Voice agents reach GA in Microsoft Foundry Agent Service**, with real-time
  conversation handling and native telephony connections *(official; via Book of News and
  recaps)* — [Microsoft Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/),
  [Voice AI Space W47](https://www.voiceaispace.com/news/voice-ai-news-2026-11-22-w47).
- **Nov 19, 2026 — GPT-Live-1.1 reaches the API** (`/v1/live/sessions` only). It has powered
  ChatGPT Voice since mid-October. OpenAI cites more natural accents and better handling of
  language switching and of mixed letters and numbers, but gives no figures. A new **standby mode**
  bills idle sessions at ~$0.02/min *(inferred; multi-outlet)* —
  [MarkTechPost](https://www.marktechpost.com/2026/11/21/openai-gpt-live-1-1-api-standby-mode/),
  [AI TL;DR](https://ai-tldr.dev/releases/openai-gpt-live-1-1-api/). One guide says the original
  `gpt-realtime` shuts down on Jan 20, 2027 *(inferred; single source)* —
  [Forasoft](https://www.forasoft.com/blog/article/openai-realtime-api-voice-agent-production-guide-2026).
- **Nov 23–26, 2026 — Alibaba releases qwen-audio-3.1-live**, a full-duplex model that keeps
  talking while a backend model works. DeepL's Aure v2 voice translation claims 50% lower delay
  *(inferred; newsletter)* —
  [Voice AI Space W48](https://www.voiceaispace.com/news/voice-ai-news-2026-11-29-w48).
- **Nov 23, 2026 — Sierra raises a $1.75B Series F at $30B**, double its May valuation. Greenoaks
  and Lightspeed led, and Sierra says its ARR has passed $400M *(official; ARR company-reported)* —
  [TechCrunch](https://techcrunch.com/2026/11/23/sierra-doubles-valuation-to-30b-within-six-months-as-demand-for-ai-in-cx-takes-off/).
- **Nov 25, 2026 — ElevenLabs is reported in early talks to raise at ~$33B**, on ~$700M of
  annualized revenue, with the process possibly starting in Q1 2027 *(inferred; Bloomberg via
  coverage)* —
  [SiliconANGLE](https://siliconangle.com/2026/11/25/voice-ai-startup-elevenlabs-reportedly-seeking-new-funding-at-33b-valuation/),
  [Tech Funding News](https://techfundingnews.com/report-elevenlabs-in-early-talks-to-raise-at-33b-valuation-as-annualised-revenue-hits-700m/).

**Net read:** five large vendors now offer hosted S2S (OpenAI, Google, Amazon, xAI and, in limited
preview, Microsoft), and open full-duplex entrants are arriving. Model-layer list prices hit $0.01/min. Value is
accruing to CX applications (Sierra) and to full-stack voice vendors (ElevenLabs), and less to
standalone orchestration.

---

## What changed since July 2026 (November 2026 update)

The four months after the July snapshot did not change this layer's physics. The latency budget
is the same, and so is the cascade-vs-S2S trade. What changed is **where the speech-to-speech
frontier sits**. Three things happened at once. **Full-duplex** models moved from research into a
paid API (OpenAI's GPT-Live-1), and Block showed a text-free one (Dessa). **Reasoning-capable S2S**
became normal: GPT-Realtime-2.x has reasoning-effort controls, and Gemini 3.8 Live ships an
"Extended Thinking" variant. Finally, **voice-layer prices fell** below the old full-stack range.
These changes weaken two of the cascade's traditional advantages: tool and reasoning control,
and cost. They also sharpen the strategic question for orchestration platforms. On funding,
voice infrastructure went from "well-funded" to multiple unicorns, and ElevenLabs reached a
$22B valuation. The log below also picks up material January–July 2026 items that the July
snapshot missed. Confidence tags follow §17: *official* is a vendor announcement, linked to the
primary source where reachable and otherwise to coverage of it; *inferred* is single-source or
analyst-derived.

- **Jan 13, 2026 — Deepgram raises a $130M Series C at a $1.3B valuation** (led by AVP) and buys
  restaurant-voice startup OfOne *(official)* —
  [Deepgram](https://deepgram.com/learn/press-release-deepgram-raises-series-c).
- **Jan 22, 2026 — LiveKit raises a $100M Series C at a $1B valuation** (led by Index Ventures). It
  is positioned as the transport engine behind ChatGPT voice *(official)* —
  [press release](https://fortune.com/press-releases/livekit-raises-100m-1b-valuation-voice-first-computing-2026-01-22).
- **Feb 2026 — ElevenLabs raises a $500M Series D at an $11B valuation** *(inferred; multi-outlet)* —
  [Creati.ai](https://creati.ai/ai-news/2026-02-04/elevenlabs-raises-500m-at-11b-valuation-tripling-value).
- **Mar 2026 — Google ships Gemini 3.1 Flash Live (preview).** It is Google's highest-quality
  audio model to date and powers the consumer Gemini Live and Search Live *(official)* —
  [Google blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-live/).
- **May 7, 2026 — OpenAI launches GPT-Realtime-2, GPT-Realtime-Translate and
  GPT-Realtime-Whisper.** OpenAI describes GPT-Realtime-2 as the first API voice model with
  GPT-5-class reasoning, with reasoning effort set from minimal to xhigh *(official; via
  coverage)* — [eWeek](https://www.eweek.com/fr/news/openai-gpt-realtime-2-voice-agents/).
- **May 12, 2026 — Vapi raises a $50M Series B and reports 1 billion calls** *(official)* —
  [GlobeNewswire](https://www.globenewswire.com/news-release/2026/05/12/3292882/0/en/vapi-raises-50m-series-b-as-it-reaches-1-billion-calls-powering-the-next-generation-of-enterprise-voice-ai.html).
- **May 2026 — Amazon Nova 2 Sonic refresh**, which improves speech-generation quality. Nova 2
  Sonic itself shipped in Dec 2025 *(official)* —
  [AWS release notes](https://docs.aws.amazon.com/nova/latest/nova2-userguide/release-notes.html).
- **Jul 6, 2026 — gpt-realtime-2.1 and gpt-realtime-2.1-mini**, with ≥25% lower p95 latency
  *(official)* —
  [OpenAI community](https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896).
- **Sep 10, 2026 — GPT-Live-1 reaches the API.** It is a **full-duplex** voice model on a new
  `/v1/live/sessions` route. The voice layer costs **$0.05/min**, billed per second, and backend
  model and tool use are billed separately. It accepts no image or video input *(official)* —
  [OpenAI docs](https://developers.openai.com/api/docs/models/gpt-live-1.md),
  [Unite.AI](https://www.unite.ai/openais-gpt-live-1-arrives-in-the-api-at-0-05-per-minute/).
  Retell and Pipecat added integrations quickly *(official)* —
  [Retell docs](https://docs.retellai.com/build/gpt-live).
- **Sep 15, 2026 — Gemini 3.8 Live and 3.8 Live Extended Thinking.** Both are audio-to-audio
  models that support **asynchronous function calling while the model keeps speaking**. Listed
  pricing is ~$0.005/min audio in and ~$0.018/min audio out *(official)* —
  [Google blog](https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/).
  One third-party guide reports a Nov 17 retirement for older Live previews *(inferred)* —
  [Developers Digest](https://www.developersdigest.tech/blog/gemini-3-8-live-extended-thinking-release-guide-2026).
- **Sep 15–17, 2026 — Dreamforce: Agentforce Voice adds six languages** (Spanish, Italian, German,
  Portuguese, Japanese, Canadian French) *(inferred; recaps)* —
  [Cyntexa](https://cyntexa.com/blog/dreamforce-2026-highlights/).
- **Sep 30, 2026 — ElevenLabs closes a $300M employee tender at a $22B valuation**, about 2× the
  February price, led by Wellington and T. Rowe Price *(official; company statement)* —
  [Billboard](https://www.billboard.com/pro/elevenlabs-ai-startup-valued-22-billion-tender-offer/).
  On Nov 3 the CEO pointed to IPO preparation from 2028 *(inferred)* —
  [PYMNTS](https://pymnts.com/news/investment-tracker/ipo/2026/elevenlabs-ceo-eyes-2028-ipo-prep-voice-ai-firm).
- **Oct 14, 2026 — xAI releases Grok Voice 3.0**, a hosted S2S model at ~$0.08/min. xAI claims
  first place on Artificial Analysis's S2S index *(inferred; vendor claim via aggregators)* —
  [DevX](https://www.devx.com/artificial-intelligence-ai/what-is-grok-voice-3-0-xai-speech-to-speech-model/).
- **Oct 24, 2026 — Block unveils Dessa**, a full-duplex S2S model trained only on conversational
  audio, with no text pretraining. Block says it runs locally. Only safety researchers have
  access, and Block has published no benchmarks *(official; vendor demo)* —
  [TechCrunch](https://techcrunch.com/2026/10/24/blocks-new-voice-model-sounds-eerily-human/).

**Net read:** S2S gained more in four months than in the prior year, and **full-duplex** is now
the bar for frontier conversational quality. The cascade's remaining advantages are inspectable
text, best-of-breed component choice, and telephony maturity. Those advantages are real but
narrower than in July.

---

## The two architectures: cascade vs. speech-to-speech

The foundational architectural split — and the most important thing to understand about this
layer — is between the **cascade** (or "pipeline") architecture and the **speech-to-speech**
(native, or "S2S") architecture.

**Cascade** chains three separate models: **Speech-to-Text (STT)** transcribes the user's audio
to text → the **LLM** processes the text and generates a text response → **Text-to-Speech (TTS)**
synthesizes the response to audio. This is the traditional, modular approach. Its strengths are
*control and flexibility*: you can swap any component, inspect the text at each stage (crucial
for logging, moderation, tool use), use the best model for each job, and reason about the system
as discrete parts. Its weaknesses are *latency* (three sequential model calls, plus the wait to
detect the user finished before STT can finalize) and *lost paralinguistics* (converting to text
throws away tone, emotion, emphasis — the LLM sees "I'm fine" without hearing that it was said
angrily).

**Speech-to-speech** uses a single model that takes audio in and produces audio out directly,
with no intermediate text. OpenAI's Realtime API popularized this. The current generation is
GPT-Realtime-2.x plus the full-duplex GPT-Live-1.1 (Nov 2026), alongside Google's Gemini 3.8 Live,
Amazon Nova 2.5 Sonic (Oct 2026), xAI Grok Voice 3.0 and Microsoft's MAI Realtime 1 (preview, Nov
2026). Its strengths are *lower
latency* (no STT-finalize wait, no TTS startup delay — one model instead of three sequential
ones) and *richer prosody* (the model *hears* emotion and *produces* emotion, because it never
discards the audio's paralinguistic information). Its weaknesses are *less control and
inspectability* (there's no text stage to log, moderate, or hook tool calls into as cleanly) and
*less maturity* (a newer approach with fewer knobs). The 2026 model generation narrowed that
second gap. Reasoning-effort settings (GPT-Realtime-2) and asynchronous tool calls that run while
the model keeps speaking (Gemini 3.8 Live) are exactly the knobs S2S lacked in 2025.

```mermaid
flowchart LR
    subgraph Cascade["Cascade architecture"]
        direction LR
        A1[User audio] --> VAD1[Turn detection / VAD]
        VAD1 --> STT[STT model]
        STT --> LLM1[LLM]
        LLM1 --> TTS[TTS model]
        TTS --> O1[Agent audio]
        LLM1 -.text visible:<br/>log, moderate, tools.-> HOOK1[Control hooks]
    end
    subgraph S2S["Speech-to-speech architecture"]
        direction LR
        A2[User audio] --> VAD2[Turn detection]
        VAD2 --> S2SM[Single speech-to-speech model<br/>audio in → audio out]
        S2SM --> O2[Agent audio]
        S2SM -.harder to hook<br/>text/tools.-> HOOK2[Limited hooks]
    end

    classDef s2s fill:#ede9fe,stroke:#7c3aed,color:#4c1d95;
    classDef casc fill:#dbeafe,stroke:#2563eb,color:#1e3a8a;
    class S2SM s2s;
    class STT,LLM1,TTS casc;
```

The latency consequence is concrete and decisive:

![Voice-agent latency budget: cascade vs. speech-to-speech](../assets/charts/10_latency_budget.png)

Speech-to-speech collapses the STT + LLM + TTS sequence into one model, cutting the latency floor
substantially — the chart shows a representative cascade at ~760ms against a speech-to-speech
path at ~510ms. That difference is the gap between "acceptable" and "excellent," and it is why
speech-to-speech is ascendant for latency-critical conversational agents.

But the 2026 reality is **not** a clean victory for speech-to-speech. The cascade's control,
inspectability, and component-choice advantages matter enormously for *production* agents that
must log conversations, moderate content, call tools reliably, and integrate with business
systems — so many production voice agents remain cascade-based, aggressively optimized to hit the
latency budget through streaming and overlap (below). The honest state: **speech-to-speech leads
on latency and naturalness; cascade leads on control and production-integration; both are viable,
and the choice depends on whether raw conversational latency/quality or production control
matters more for the use case.** Hybrid approaches give S2S text side-channels for logging and
tools. They were "emerging" in mid-2026 and are now the default shape of the vendor APIs.
GPT-Live-1, for example, bills its voice layer separately from a backend model and tools that
the developer chooses *(official)*. The architectural line is blurring from the S2S side.

---

## Streaming and overlap: how cascades fight the clock

The cascade's latency problem is mitigated by a set of streaming techniques that are the real
engineering craft of production voice agents, and understanding them explains how cascades stay
competitive:

- **Streaming STT.** Don't wait for the user to finish — transcribe incrementally as they speak,
  so by the time they stop, the transcription is nearly done. Modern streaming STT (Deepgram
  Nova-class, etc.) runs well under 300ms to finalize.
- **Streaming LLM.** Don't wait for the full response — start generating and emit tokens as they
  come, so TTS can begin on the first sentence while the rest is still generating.
- **Streaming TTS.** Don't wait for the full text — synthesize and start playing audio on the
  first chunk (first-audio latency under 100ms for good TTS like Cartesia Sonic-class), so the
  user hears the response beginning almost immediately.
- **Overlapping the stages.** The key trick: run the stages *concurrently* rather than
  sequentially — STT is finalizing the end of the user's utterance while the LLM is already
  processing the beginning, and TTS is speaking the LLM's first sentence while it generates the
  second. Pipelining the cascade this way hides much of the sequential latency.
- **Turn detection / VAD.** Deciding *when the user has finished speaking* (voice activity
  detection + semantic turn detection) is deceptively critical — end the turn too early and you
  cut the user off; too late and you add dead air. Good turn detection (increasingly
  semantic — understanding whether the *thought* is complete, not just whether audio stopped) is
  a major differentiator and a common failure point.

These techniques let well-optimized cascades reach sub-700ms end-to-end despite three models,
which is why the cascade remains competitive. The platform comparison shows where systems land:

![Voice platform end-to-end latency, 2026](../assets/charts/10_platform_latency.png)

Speech-to-speech (OpenAI Realtime) leads on latency; orchestrated cascades (Retell, Vapi,
Cartesia+Deepgram stacks) trade some latency for modularity and control; framework-based
self-composed stacks (LiveKit Agents, Pipecat) trade more latency for maximum flexibility. All
cluster around the 700–850ms band that is "good enough" for most use cases, with speech-to-speech
pushing toward the sub-500ms "excellent" frontier. (*Nov 2026 note:* the chart reflects mid-2026
configurations. OpenAI reports ≥25% lower p95 latency for gpt-realtime-2.1, and full-duplex models
such as GPT-Live-1 change what "round-trip" means, since they listen while speaking. We have not
re-benchmarked, so the S2S bar is probably conservative *(inferred)*. *Dec 2026:* still not
re-benchmarked. GPT-Live-1.1, Nova 2.5 Sonic and MAI Realtime 1 are not reflected, and none of their
vendors published comparable latency figures.)

---

## Interruption handling and conversational dynamics

Beyond latency, the thing that separates a natural voice agent from a robotic one is
**conversational dynamics** — and chief among them, **interruption handling (barge-in).** Humans
interrupt each other constantly; a voice agent that can't be interrupted (that keeps talking over
the user, or ignores an interruption) feels broken. Handling barge-in requires: detecting that
the user started speaking while the agent is talking, *stopping the agent's speech immediately*,
discarding the interrupted response, and processing the user's interruption — all in real time.
This is hard (it requires full-duplex audio and fast detection) and it is a major differentiator
between platforms. Late 2026 brought **natively full-duplex models**, which listen and speak at
the same time instead of emulating barge-in on top of turn-based models. GPT-Live-1 is
API-available, and Block's Dessa is research-access only. Natively full-duplex models are the
most direct attack yet on this problem *(official; quality claims vendor-reported)*. By December
2026 the duplex line was iterating: GPT-Live-1.1 reached the API on Nov 19, and Alibaba shipped
the full-duplex qwen-audio-3.1-live *(inferred)*.

Related conversational-dynamics challenges:

- **Backchanneling.** Humans emit "mm-hm," "yeah," "right" to signal listening; agents that don't,
  or that mistake the user's backchannels for turn-taking, feel unnatural.
- **Turn-taking timing.** The natural gap between turns is a few hundred milliseconds; too fast
  feels pushy, too slow feels laggy. Getting the rhythm right is part of the latency budget and
  part of the naturalness.
- **Disfluency and repair.** Real speech has "um," restarts, and corrections; the agent must
  handle the user saying "send it to John — no wait, to Jane" correctly.
- **Emotion and prosody.** Detecting the user's emotional state (frustrated, confused) and
  responding with appropriate tone — where speech-to-speech has a structural advantage (it hears
  and produces emotion) over cascade (which discards it in the text bottleneck).

The 2026 state: **latency is largely solved for good implementations (sub-700ms), and the
frontier of naturalness has moved to conversational dynamics** — interruption, timing, emotion,
and turn-taking — where the difference between platforms is now most audible. A voice agent can
hit the latency budget and still feel robotic if it handles interruption and prosody poorly,
which is why these dynamics, not raw latency, are increasingly the competitive battleground.

---

## Multimodal agents beyond voice

Voice is the most latency-critical multimodal case, but "multimodal agents" spans more — agents
that handle **images, video, and audio as input and/or output**, not just text. The broader
multimodal picture:

- **Vision input** is the most mature and widely-used non-text modality — agents that see images,
  documents, charts, and screenshots (feeding computer-use §08, document retrieval §07, and
  multimodal reasoning §05). This is production-ready and improving fast.
- **Audio input beyond speech** — understanding non-speech audio (sounds, music, tone) — is
  emerging, mostly relevant for specialized applications.
- **Video input** — understanding video streams — is earlier; real-time video understanding
  (watch a live feed and act) is demoed but latency- and cost-intensive, and mostly
  research-to-early-application.
- **Image/video generation as agent output** — agents that produce visual artifacts (diagrams,
  images, edited media) — is a distinct capability, increasingly integrated as a tool the agent
  can call.

The unifying trend is toward **natively multimodal models** — single models that handle text,
image, audio, and (increasingly) video in one, rather than stitching separate modality-specific
models together. This is the same cascade-vs-native tension as voice, generalized: native
multimodal models are lower-latency and richer (they don't lose information at modality
boundaries) but less controllable and inspectable than pipelines of specialized models. The
direction of travel is toward native multimodality as the models improve, with pipelines
persisting where control and component-choice matter.

For *agent* purposes specifically, the most consequential multimodal capabilities are **vision
input** (which powers the computer-use, document, and screen-understanding verticals) and
**real-time voice** (which powers conversational agents) — the others are earlier. And as §05
noted, multimodal *perception* is often the weaker link than multimodal *reasoning* — an agent
reasons well over what it accurately perceives, so improvements in perceiving cluttered screens,
noisy audio, and complex documents directly improve the agent verticals built on them.

---

## The competitive landscape

Voice/multimodal is a layered market: **foundation model providers** (native speech-to-speech and
multimodal models), **component providers** (STT, TTS, specialized), **orchestration platforms**
(compose and run voice agents), and **application/vertical players** (voice agents for specific
industries). It is dense and well-funded.

### Competitive table — voice and multimodal agents

| Player | Category | Maturity | Role | Notable (confidence) | Differentiator | Competitors |
|---|---|---|---|---|---|---|
| **OpenAI Realtime API / GPT-Live** | Model (S2S) | shipped-reliable | Speech-to-speech model | GPT-Realtime-2.1; full-duplex GPT-Live-1 at $0.05/min voice layer, Sep 2026 (official); GPT-Live-1.1 with standby billing, Nov 2026 (inferred) | Reasoning-capable native S2S; full-duplex | Google, xAI, Microsoft, cascade stacks |
| **ElevenLabs** | TTS + platform | shipped-reliable | Voice quality + agent stack | $22B tender valuation, Sep 2026 (official); talks at ~$33B and Scribe v3 STT, Nov 2026 (inferred) | Best-in-class voices; multilingual; bundled agents; now STT too | Cartesia, PlayHT, Deepgram |
| **Deepgram** | STT (+ TTS) | shipped-reliable | Streaming STT | Nova/Flux STT; $130M Series C at $1.3B, Jan 2026 (official) | Fast, accurate streaming STT | AssemblyAI, Whisper |
| **Cartesia** | TTS | shipped-reliable | Low-latency TTS | Sonic Turbo TTS (inferred) | Ultra-low first-audio latency | ElevenLabs, PlayHT |
| **Vapi** | Orchestration | shipped-reliable | Voice-agent platform | $50M Series B; 1B calls, May 2026 (official) | Modular, swap any component | Retell, Bland |
| **Retell AI** | Orchestration | shipped-reliable | Voice-agent platform | HIPAA, sub-second (inferred); GPT-Live integration (official) | Compliance + low latency out of box | Vapi, Bland |
| **Bland AI** | Orchestration | shipped-reliable | Outbound voice at scale | Dialer scale (inferred) | Outbound calling infrastructure | Vapi, Retell |
| **LiveKit** | Infra/framework | shipped-reliable | Real-time transport + agents | $100M Series C at $1B, Jan 2026 (official) | Real-time media infra + Agents framework | Daily/Pipecat |
| **Pipecat (Daily)** | OSS framework | shipped-reliable | Compose voice pipelines | Open-source (official) | Open, flexible voice-agent framework | LiveKit Agents |
| **Google (Gemini Live)** | Model | shipped-reliable | Native multimodal + voice | Gemini 3.1 Flash Live → 3.8 Live / Extended Thinking, Sep 2026 (official) | Native multimodal incl. video; async tool calls while speaking | OpenAI, Amazon |
| **AssemblyAI** | STT | shipped-reliable | Speech understanding | STT + audio intelligence (inferred) | STT with rich audio analysis | Deepgram, Whisper |
| **PlayHT / Rime / others** | TTS | shipped-reliable | Voice synthesis | Voice variety (inferred) | Niche/vertical voices | Cartesia, ElevenLabs |
| **Synthflow / Bland-like no-code** | No-code platform | shipped-reliable | Visual voice-agent builder | No-code (inferred) | Non-developer voice agents | Retell, Vapi |
| **Amazon Nova 2.5 Sonic** | Model (S2S) | shipped-reliable | Speech-to-speech | Nova 2 Sonic, Dec 2025; Nova 2.5 Sonic GA, Oct 2026 (official) | AWS-integrated voice; improved reasoning and tool calling | OpenAI Realtime, Google |
| **Sierra** | Vertical platform | shipped-reliable | CX voice/chat agents | $1.75B Series F at $30B, Nov 2026; >$400M ARR (official; ARR company-reported) | Enterprise customer-experience agents | Decagon, vendor CX |
| **xAI Grok Voice** *(new)* | Model (S2S) | shipped-reliable | Speech-to-speech API | Grok Voice 3.0, Oct 2026, ~$0.08/min (inferred) | Vendor-claimed top S2S benchmark score | OpenAI, Google |
| **Block Dessa** *(new)* | Model (full-duplex S2S) | research-only | Text-free conversational model | Unveiled Oct 2026; research access only (official) | Trained purely on audio; runs locally | GPT-Live, Sesame |
| **Microsoft MAI Realtime 1** *(new, Dec 2026)* | Model (S2S) | demoed-brittle | Speech-to-speech model | $0.01/audio-min plus reasoning tokens; limited preview in Foundry, Nov 2026 (official) | Lowest listed S2S price; OpenAI Realtime-API-compatible | OpenAI, Google, Amazon |
| **Alibaba qwen-audio live** *(new, Dec 2026)* | Model (full-duplex S2S) | demoed-brittle | Full-duplex voice model | qwen-audio-3.1-live, Nov 2026 (inferred) | Keeps talking while a backend model works | GPT-Live, Gemini Live |

That is nineteen entries — well past ten — spanning models, components, orchestration, and vertical
applications. The structural read: **the market is a stack** — foundation models (S2S and
multimodal) at the base, best-of-breed STT/TTS components in the middle, orchestration platforms
(Vapi, Retell, Bland, LiveKit, Pipecat) that compose them into runnable agents, and vertical
applications (Sierra, Decagon for CX) at the top. The recommended production pattern in 2026 is
often a *composed stack* (e.g., Deepgram STT + Cartesia TTS + a fast LLM + Retell orchestration)
rather than a single vendor — because best-of-breed components beat any one vendor's full stack on
the latency/quality/cost frontier, though the single-vendor S2S option (OpenAI Realtime, Gemini
Live) trades some of that for simplicity and lower latency. By November 2026 the orchestration
platforms are treating the new S2S models as *components* too. Retell and Pipecat both shipped
GPT-Live integrations within weeks of its launch *(official)*. "Composed stack vs. single-vendor
S2S" is therefore turning into "orchestration around whichever model is best this quarter."
*Dec 2026:* the orchestration tier is now squeezed from above as well. Microsoft made voice agents
GA inside Foundry Agent Service with native telephony *(official)*. Baseten previewed its own
voice-agent stack, and ElevenLabs keeps adding layers, now including streaming STT *(inferred)*.

---

## Production voice: the telephony and real-world-audio reality

The benchmark latency numbers assume clean conditions; **production voice agents operate over
telephony and in noisy real-world audio**, which introduces a whole layer of difficulty the lab
numbers hide. This is where many voice-agent deployments stumble, and it is worth detailing
because it separates "works in the demo" from "works on a real phone call":

- **Telephony degrades audio.** Phone calls (PSTN, especially) are low-bandwidth, compressed, and
  8kHz — far worse than the clean 16–48kHz audio STT models prefer. Transcription accuracy drops
  on phone audio, and the whole pipeline must be tuned for it. Voice platforms that specialize in
  telephony (Bland for outbound, Retell, Vapi) invest heavily here.
- **Network jitter and packet loss** add latency and audio artifacts on top of the model
  latencies — real-time media transport (WebRTC, which is why LiveKit and Daily/Pipecat matter as
  *infrastructure*) is a genuine engineering problem, not just an afterthought.
- **Real-world noise, accents, and jargon.** Background noise, diverse accents, domain-specific
  terminology (drug names, product SKUs, addresses), and multiple speakers all degrade STT and
  are exactly where curated benchmarks are cleanest and production is messiest. Domain-tuned STT
  and confirmation of critical items (spelling back a name, confirming a number) are necessary
  mitigations.
- **Endpointing on real speech.** Deciding when a real person on a bad phone line has finished
  their thought — through pauses, disfluencies, and noise — is much harder than on clean audio, and
  a bad endpointing decision (interrupting or lagging) is the most audible failure.

The production lesson: **the gap between a voice-agent demo and a voice-agent product is largely
the messy-audio, telephony, and endpointing engineering** — the unglamorous reliability work that
the specialized orchestration platforms (Vapi, Retell, Bland) exist to handle. A team building
voice on raw models often underestimates this and ships something that works in the office and
fails on a real customer call from a noisy environment. This is the voice analogue of §07's
"ingestion determines the ceiling" and §08's "real websites are hostile" — the real world is
harder than the benchmark, and the production value is in handling that.

## The economics of voice agents

Voice agents have a distinctive cost structure that shapes where they're deployed:

- **Per-minute pricing.** Voice is typically priced per minute of conversation (bundling STT +
  LLM + TTS + orchestration + telephony), commonly in the **$0.05–$0.15/minute** range for the
  full stack (ElevenLabs' bundled offering around $0.08–$0.12/min is representative). This is a
  fundamentally different economic model than text agents' per-token pricing, and it makes voice
  agents' cost *predictable per call* but *significant at scale* (a call center doing millions of
  minutes). *Nov 2026:* the model layer alone is getting much cheaper. GPT-Live-1's voice layer
  lists at $0.05/min, plus the backend model, and Gemini 3.8 Live lists at roughly $0.023/min of
  combined audio in and out *(official list prices)*. Model cost is shrinking as a share of the
  bundle, so margin and differentiation shift toward telephony, orchestration and reliability.
  *Dec 2026:* Microsoft's MAI Realtime 1 lists at $0.01/audio-min plus reasoning tokens
  *(official, preview)*. GPT-Live-1.1 adds a cheaper standby rate (~$0.02/min) for idle sessions
  *(inferred)*.
- **The cost/quality/latency trilemma.** Cheaper components (smaller LLMs, cheaper TTS) reduce
  cost but risk quality and latency; the best components cost more. The recommended production
  stacks (fast small LLM like GPT-5 mini or Gemini Flash + efficient STT/TTS) are chosen to hit
  the latency budget *and* control cost — you generally can't afford a large, slow, expensive
  reasoning model on the real-time path.
- **The reasoning-on-the-critical-path problem.** Because a big reasoning model blows the latency
  budget, voice agents use *fast* models for the real-time turn and push heavy reasoning off the
  critical path (pre-computed, or a slower background process) — the "fast front, slow back" split
  from §05. This constrains how "smart" a real-time voice agent can be in the moment, which is a
  genuine limitation: voice agents are conversationally fast but often less deeply reasoned than a
  text agent that can afford to think. *Nov 2026:* the constraint is relaxing but has not gone
  away. GPT-Realtime-2 exposes adjustable reasoning effort inside the S2S model. Gemini 3.8 Live
  Extended Thinking and its async tool calls let the model keep talking while slower work runs.
  Both effectively move the "slow back" *inside* the voice model's turn *(official)*. Amazon's
  Nova 2.5 Sonic (Oct 2026) follows the same path, with better reasoning and tool calling inside
  the S2S model *(official)*.
- **ROI concentrates in high-volume, labor-replacing use cases.** Voice agents make the most
  economic sense replacing or augmenting high-volume human phone work (support triage, appointment
  scheduling, outbound qualification) where the per-minute cost is far below the human
  alternative — which is why customer experience and telephony-heavy verticals are the commercial
  center of gravity.

## Enterprise voice: customer experience and vertical agents

The largest commercial application of voice agents is **customer experience (CX)** — support,
service, and sales calls — and a set of players target it specifically, connecting this layer to
enterprise platforms (§14):

- **Sierra** (co-founded by Bret Taylor) and **Decagon** are the notable enterprise CX-agent
  companies, building voice-and-chat agents that handle customer interactions end-to-end for
  brands, with the enterprise governance, integration, and reliability that regulated CX requires.
  They raised large rounds on the thesis that AI agents will handle a large fraction of customer
  interactions. Decagon raised $250M at a $4.5B valuation in January 2026. Sierra raised $950M at a
  $15.8B valuation in May 2026, then $1.75B at **$30B** in November 2026, saying ARR had passed
  $400M *(official; ARR company-reported)*. Incumbents are
  pushing in as well: Agentforce Voice added six languages at Dreamforce 2026 *(inferred)*, and
  Salesforce bought the CX-agent vendor Fin, formerly Intercom, for ~$3.6B (see §14). The
  contact-center tier is consolidating too, with Dialpad and Ada agreeing to merge in November
  *(inferred)*.
- **Vertical specialization** matters because CX has domain requirements: healthcare voice agents
  need HIPAA compliance (Retell's out-of-the-box HIPAA is a selling point), financial services
  need their compliance regime, and each vertical has its own scripts, integrations, and
  regulatory constraints.
- **The human-handoff requirement.** Enterprise voice agents must gracefully escalate to a human
  when they hit their limits (the caller is upset, the request is out of scope, a high-stakes
  decision is needed) — the human-in-the-loop pattern (§02) as a *handoff to a live agent*, which
  is a core CX-agent capability and a trust requirement (customers must be able to reach a human).

The state of enterprise voice: **CX voice agents are crossing from pilot into production for
well-scoped, high-volume interactions** (Tier-1 support, scheduling, order status, qualification)
while the long tail of complex, emotional, or high-stakes interactions still routes to humans — the
same short-horizon-works/long-horizon-and-complex-doesn't pattern, expressed in customer service.
This is one of the more commercially mature agent applications precisely because the use case is
well-scoped and the ROI (versus human call-handling cost) is clear.

## The safety, trust, and ethics dimension of voice

Voice raises safety and ethics concerns sharper than text, because a human voice carries trust,
emotion, and identity in ways text doesn't:

- **Disclosure.** Should a voice agent disclose that it's an AI? Increasingly, yes — both
  ethically and, in some jurisdictions, legally (regulations requiring AI disclosure in calls are
  emerging). An agent that convincingly passes as human without disclosure is manipulative, and
  the more natural voice agents become, the sharper this issue.
- **Voice cloning and consent.** The technology to clone a specific person's voice (ElevenLabs and
  others) is powerful and dangerous — enabling both legitimate uses (a person's own voice for their
  agent) and abuse (impersonation, fraud, deepfake voice scams). Consent, watermarking, and
  authentication of synthetic voice are active concerns, and voice-based fraud (scam calls using
  cloned voices) is a real and growing threat that the identity layer (§13) and society more
  broadly are grappling with.
- **Emotional manipulation.** A voice agent that reads and responds to emotion can build rapport —
  and can exploit it. An emotionally persuasive agent in a sales or persuasion context raises
  manipulation concerns that a text bot doesn't, because voice's emotional bandwidth is higher.
- **Accessibility and inclusion.** Conversely, voice agents have genuine accessibility benefits
  (for users who can't type, or prefer speech), and doing voice well across accents, languages, and
  speech differences is an inclusion issue — poor performance on non-standard speech excludes
  users.

The ethics posture that's emerging: **disclose AI status, obtain consent for voice cloning,
watermark synthetic voice, and guard against emotional manipulation** — but the tooling and
regulation are immature, and the abuse potential (voice fraud especially) is a serious,
under-addressed risk that grows as voice agents become more natural and widespread. This is a
place where the capability (natural, emotional, cloned voice) is ahead of the safeguards.

## Evaluating voice agents

Voice-agent evaluation is multidimensional and harder than text evaluation (§11), because you're
measuring not just *what* was said but *how* the conversation went:

- **Task success** — did the agent accomplish the goal (booking made, question answered, issue
  resolved)? The bottom-line metric, but it misses the conversational quality.
- **Latency metrics** — end-to-end round-trip, and its components (STT, LLM, TTS, turn detection) —
  measurable and critical, since latency violations are the most common failure.
- **Conversational quality** — naturalness, interruption handling, appropriate turn-taking, tone —
  much harder to measure objectively, often requiring human evaluation or specialized models, and
  where the "feels robotic despite hitting latency" problems live.
- **Transcription accuracy** — STT word error rate on the actual audio conditions (telephony,
  noise, accents), which upstream-determines everything.
- **Escalation appropriateness** — did the agent hand off to a human when it should have, and not
  when it shouldn't? A key CX metric.

The methodology mirrors the rest of the stack: **measure task success and latency (objective),
plus conversational quality (harder, often human-judged), on realistic audio conditions** — and,
critically, evaluate on *real telephony/noisy audio*, not clean studio audio, since that's where
production lives. As everywhere, you cannot improve voice-agent quality you cannot measure, and
voice's multidimensional, partly-subjective quality makes honest measurement especially hard —
another instance of the §11 evaluation bottleneck, sharpened by real-time multimodal complexity.

## A brief history of voice agents

The arc explains the current inflection. **Before 2024**, voice agents were the domain of IVR
("press 1 for billing") and brittle, scripted voice bots — frustrating, rigid, and universally
disliked, because the underlying speech and language tech couldn't handle natural conversation.
The cascade existed but was slow and robotic.

**2024** brought two shifts: STT/TTS quality jumped (Whisper-class STT, neural TTS approaching
human quality), and — pivotally — **OpenAI's Realtime API introduced production speech-to-speech**,
demonstrating that a single model could converse in near-real-time with natural prosody. This
reframed what voice agents could be, from scripted IVR to genuine conversation. A wave of
orchestration platforms (Vapi, Retell, Bland) and component providers (Cartesia, Deepgram's
newer models) emerged to make production voice agents buildable.

**2025** was the production-scaling year: latency dropped below the naturalness threshold for good
implementations, telephony integration matured, enterprise CX agents (Sierra, Decagon) raised big
and deployed, and the cascade-vs-S2S architectural debate crystallized. **2026** is the current
state: latency largely solved for good stacks, the frontier moved to conversational dynamics and
naturalness, native multimodality advancing, and voice established as a mainstream agent interface
for high-volume customer-facing use cases — with the safety/ethics issues (disclosure, cloning,
manipulation) becoming pressing exactly as the technology becomes convincing. The arc — from
hated IVR to genuine conversation — is one of the more visible agent-driven transformations in
everyday life, and it is still early in its commercial expansion. The second half of 2026 added
a new chapter. Full-duplex S2S arrived in a public API (GPT-Live-1, September). Reasoning-capable
voice models became standard (GPT-Realtime-2.x, Gemini 3.8 Live). Valuations re-rated sharply,
with ElevenLabs at $22B and Deepgram and LiveKit each at $1B+. By December, Microsoft had
listed an S2S model at one cent a minute. Sierra was valued at $30B, and ElevenLabs was reportedly
seeking ~$33B.

## Voice/multimodal and the other layers

- **↔ Memory (§03).** Voice's hard latency budget rules out slow memory lookups on the critical
  path — memory must be pre-fetched or kept in fast working memory, constraining memory
  architecture from above.
- **↔ Planning/reasoning (§05).** Reasoning-heavy planning can't happen in the sub-second turn
  budget; the "fast reactive front, slow deliberative back" split (a fast model for real-time
  turns, heavier reasoning off the critical path) is the voice-specific pattern.
- **↔ Tool use (§04).** Voice agents call tools (check an order, book an appointment), but tool
  latency eats the budget — fast tools or async handling ("let me check that for you" while the
  tool runs) are needed.
- **↔ Computer-use / multimodal reasoning (§05, §08).** Vision input powers screen understanding
  and document work; perception quality gates those verticals.
- **↔ Enterprise platforms (§14).** Voice agents for customer service/CX are a major enterprise
  agent application (Sierra, Decagon, and the CX platforms), connecting this layer to §14.

---

## Failure modes specific to voice/multimodal

1. **Latency budget violation.** Total round-trip exceeds ~900ms; conversation feels broken.
   Mitigate with streaming, overlap, S2S, fast components.
2. **Turn-detection errors.** Cutting the user off (too-early turn end) or dead air (too-late).
   Mitigate with semantic turn detection.
3. **Interruption-handling failure.** Agent talks over the user or ignores barge-in. Mitigate
   with full-duplex audio and fast interruption detection.
4. **Prosody loss (cascade).** Emotion/tone discarded in the text bottleneck, producing
   tone-deaf responses. Mitigate with S2S or emotion-aware components.
5. **STT errors compounding.** Mis-transcription (accents, noise, jargon) corrupts everything
   downstream. Mitigate with domain-tuned STT and confirmation of critical items.
6. **Tool latency stalls.** A slow tool call creates dead air. Mitigate with async handling and
   verbal acknowledgment while waiting.
7. **Multimodal perception errors.** Misreading an image/document/screen (§05/§08). Mitigate with
   better perception and verification.

---

## On-device and edge voice

An emerging dimension worth flagging is **on-device voice processing** — running some or all of
the voice pipeline locally on the user's device rather than in the cloud. The motivations are
latency, privacy, and cost:

- **Latency.** Local processing eliminates the network round-trip to the cloud, which is pure
  latency savings on top of the model latencies — potentially decisive for the sub-500ms frontier.
  Wake-word detection and voice-activity detection already run on-device universally.
- **Privacy.** Processing voice locally (never sending audio to the cloud) is a strong privacy
  guarantee, valuable for sensitive contexts and for regulatory compliance. On-device STT means
  the raw audio never leaves the device.
- **Cost and offline.** Local processing avoids per-minute cloud costs and works offline — relevant
  for embedded and consumer devices.

The constraint is that **on-device models are smaller and less capable** than cloud models, so
the trade is capability for latency/privacy/cost. The emerging pattern is *hybrid*: run the
latency-critical, privacy-sensitive pieces (wake word, VAD, sometimes STT) on-device, and the
heavy reasoning in the cloud — or use a capable small on-device model for common cases and
escalate to the cloud for hard ones. As on-device models improve and hardware (NPUs in phones,
laptops, and dedicated devices) advances, more of the voice pipeline moves local, which will push
the latency frontier further and address the privacy concerns that cloud voice raises. This is
earlier than cloud voice but a meaningful direction, especially for consumer hardware and
privacy-sensitive verticals. One straw in the wind: Block says its full-duplex Dessa model (Oct
2026) runs locally and faster than real time. That would put a frontier-style conversational
model on the edge, but it is unverified, since there is no public access and no benchmarks yet
*(official claim; unverified)*. The commercial side is harder. In November 2026 the company
behind the on-device Moonshine voice framework entered liquidation after about $12M raised
*(inferred)*. On-device voice is a sound technical direction, but it has been a hard standalone
business.

## Real-time video and embodied agents

The frontier of multimodal agents extends toward **real-time video understanding** and
**embodied agents** — agents that perceive and act in the physical or streaming-visual world in
real time. This is the earliest and most research-adjacent part of the layer, but worth mapping:

- **Real-time video input** — an agent watching a live camera feed or screen-share and responding
  (Gemini Live's video mode is an early production example) — enables use cases like visual
  assistance ("what am I looking at?"), live monitoring, and richer computer-use (watching the
  screen as video rather than discrete screenshots). It is latency- and compute-intensive, and
  currently more demoed than deployed at scale. As of November 2026 the frontier voice models
  disagree on whether vision belongs in the voice model. Gemini 3.1 Flash Live and its successors
  are billed as voice-*and-vision* models. GPT-Live-1 accepts only audio and text, with no image
  or video input *(official)*.
- **Embodied/robotics agents** — agents controlling physical robots, perceiving via cameras and
  sensors and acting via actuators — are a distinct and much harder domain (real-world physics,
  safety, real-time control) mostly outside this document's software-agent scope, but converging
  with it as the same foundation-model reasoning increasingly drives robotic action. The
  vision-language-action (VLA) model line is the bridge.
- **The latency and safety stakes rise** in these domains: a video/embodied agent acting in real
  time on the physical world has both a harder latency constraint (physical dynamics don't wait)
  and higher safety stakes (physical actions can cause physical harm) than any software agent.

The state of play: **real-time video understanding is early-production (Gemini Live) and
embodied agents are research-to-early-application**, both gated on latency, compute, and — for
embodied — safety. They are the leading edge of "multimodal agents" and where the next several
years of multimodal capability will develop, but they are not yet mainstream production agent
technology. They matter here as the trajectory: the same agent architecture (perceive, reason,
act) is extending from text to voice to vision to real-time video to physical embodiment, with
latency and safety constraints tightening at each step.

## Voice as the interface that changes agent design

A closing observation about why voice matters beyond its own vertical: **voice is the interface
that most forces the rest of the stack to be fast**, and that pressure shapes agent design
broadly. A text agent can hide latency (the user waits, reads, tolerates a spinner); a voice
agent cannot — the latency is *audible* as dead air. This makes voice the most demanding
integration test for the whole stack's real-time performance, and it drives architectural
patterns that then benefit other agents:

- The **"fast reactive front, slow deliberative back"** split (§05) — a fast model for real-time
  interaction, heavy reasoning off the critical path — was sharpened by voice and applies to any
  latency-sensitive agent.
- **Pre-computation and caching** of likely-needed context (§07) is forced by voice's budget and
  helps any interactive agent.
- **Async tool handling** ("let me check that for you" while a tool runs) is a voice necessity
  that generalizes to any agent calling slow tools.
- **Streaming everything** (partial results as they're produced) is a voice requirement that
  improves the perceived responsiveness of text agents too.

So voice is not just an application; it is a *forcing function* for real-time agent architecture,
and the techniques it demands propagate to interactive agents generally. As voice becomes a more
common agent interface, its latency discipline raises the bar for responsiveness across the whole
field — much as coding (§09) is the forcing function for reliability and verification, voice is
the forcing function for latency and real-time responsiveness.

## Roadmap and outlook (confidence-tagged)

- **Speech-to-speech gains share for latency-critical conversation** *(official trend; high
  confidence).* Native S2S models keep improving on latency and prosody; cascade persists where
  control/inspectability/component-choice matter, with hybrids bridging the two. — *Nov 2026:
  confirmed and accelerating. Five new S2S releases landed in Jul–Oct: gpt-realtime-2.1,
  GPT-Live-1, Gemini 3.8 Live, Grok Voice 3.0 and Dessa (preview).* — *Dec 2026: continuing.
  Nova 2.5 Sonic (Oct), MAI Realtime 1 (preview), GPT-Live-1.1 and Alibaba's qwen-audio-3.1-live
  extend the field to five hosted vendors plus open entrants.*
- **The frontier moves from latency to conversational dynamics** *(inferred; high confidence).*
  Latency is largely solved for good implementations; interruption handling, turn-taking, emotion,
  and naturalness are where competition now concentrates. — *Nov 2026: confirmed. Full-duplex
  (GPT-Live-1, Dessa) is the explicit selling point of the newest models.*
- **Native multimodality becomes the default** *(inferred; medium-high confidence).* Single
  models handling text/image/audio/video replace stitched pipelines where control isn't
  paramount, tracking model improvement. — *Nov 2026: partly. Google's Live models are
  voice+vision, but OpenAI's GPT-Live-1 is audio/text only.*
- **Composed best-of-breed stacks remain competitive with single-vendor** *(inferred; medium
  confidence).* Orchestration platforms (Vapi, Retell, LiveKit, Pipecat) composing best components
  hold their ground against single-vendor S2S, especially where control and cost matter. — *Nov
  2026: holding so far. Vapi reported 1B calls and a $50M Series B, LiveKit reached a $1B
  valuation, and orchestrators absorb new S2S models as components. Falling model-layer prices are
  the test to watch.* — *Dec 2026: under more pressure. Microsoft made voice agents GA inside
  Foundry Agent Service with native telephony (official), and Baseten previewed a voice-agent
  stack. Hyperscalers and inference platforms now bundle orchestration too.*
- **Voice agents scale in customer-facing verticals** *(inferred; high confidence).* CX, support,
  scheduling, and outbound applications (Sierra, Decagon, Bland) grow as latency and naturalness
  cross the "acceptable" threshold — voice becomes a mainstream agent interface for these use
  cases. — *Nov 2026: confirmed by capital flows. Sierra is at $15.8B, Decagon at $4.5B and
  ElevenLabs at $22B; disclosed revenue figures are still sparse.* — *Dec 2026: revenue figures
  are now emerging. Sierra reports >$400M ARR at a $30B valuation (company-reported), and
  ElevenLabs is reported at ~$700M annualized revenue (inferred).*
- **New (Nov 2026): full-duplex becomes table stakes for premium voice agents by late 2027**
  *(speculative; medium confidence).* Expect orchestration platforms to expose duplex sessions and
  evaluation suites to add overlap/backchannel metrics. The open questions are moderation and
  logging on duplex streams. — *Dec 2026: early signs. GPT-Live-1.1 and a full-duplex Qwen model
  shipped, and preprints now address tool calls and streaming transcription inside full-duplex
  models, which is the logging gap (inferred).*
- **New (Nov 2026): model-layer price compression shifts voice margins to orchestration,
  telephony and reliability** *(inferred; medium-high confidence).* List prices of
  ~$0.02–0.08/min for S2S voice layers sit well below the $0.05–0.15/min full-stack range. —
  *Dec 2026: confirmed and extended. MAI Realtime 1 lists at $0.01/audio-min plus reasoning
  tokens (preview).*

---

## Designing voice agents: what changes from text

Building a good voice agent is not "put a text agent behind a phone line" — the medium changes the
design in ways that trip up teams porting text agents to voice:

- **Responses must be short.** Text users skim long responses; voice users must *listen* to every
  word in real time, and a long spoken response is painful. Voice agents need terse, conversational
  responses — a sentence or two, not a paragraph — which means the prompting and the whole
  interaction design differ from text.
- **No visual formatting.** Voice can't use bullet points, tables, or links; information must be
  conveyed conversationally and sequentially, which constrains how much and what kind of
  information an agent can deliver by voice. Complex information often needs a visual channel
  (send a text/email) alongside the voice.
- **Confirmation and grounding are spoken.** Critical details (a phone number, a date, a name)
  must be confirmed audibly ("so that's the 3pm on Tuesday, correct?") because there's no screen
  to show them and STT errors are common — a design pattern voice requires that text doesn't.
- **The agent must handle the mess of speech.** Interruptions, "um"s, corrections mid-sentence,
  and ambiguity are constant in speech and must be handled gracefully, where text input is
  comparatively clean and deliberate.
- **Personality and voice matter.** The choice of voice, pace, and conversational style is part of
  the product in a way text tone isn't — a voice agent *has a voice*, and that voice carries brand
  and trust. This is design territory (voice selection, persona) that text agents don't have.

The design lesson: **voice is a distinct interaction medium requiring its own design discipline** —
terse conversational responses, audible confirmation, interruption-tolerance, and deliberate voice/
persona choice — not a text agent with speech bolted on. Teams that treat voice as "text agent +
TTS" produce voice agents that are technically functional and experientially poor, because they
ignore how differently humans process spoken versus written interaction. The best voice agents are
designed *for* voice from the start.

## Accessibility and the inclusion imperative

Worth emphasizing as more than a footnote: voice agents have real **accessibility** value, and
doing them well is an inclusion issue. Voice interfaces serve users who can't easily type or read
(motor or visual impairments), users who prefer speech, users in hands-busy contexts (driving,
cooking), and users with limited literacy. A well-built voice agent can be genuinely empowering for
these users — expanding who can access digital services.

But the flip side is that **poor voice performance excludes people**: an agent that fails on
non-standard accents, dialects, speech differences (stutters, atypical speech), or non-dominant
languages effectively locks those users out. Speech technology has historically underperformed on
exactly these populations (accented speech, underrepresented languages, atypical speech patterns),
so building voice agents that work *equitably* across the diversity of human speech is both a
technical challenge and an inclusion responsibility. The 2026 state is uneven — voice agents work
well for standard speech in major languages and less well at the margins — and closing that gap is
both an ethical imperative and a market opportunity (the underserved populations are large). As
with the safety issues, the capability is advancing faster than the equitable-coverage work, and
inclusion deserves deliberate attention rather than being assumed to follow automatically from
better models.

## Section takeaways

- Voice adds a constraint no other layer faces so severely: **real-time latency** — natural
  conversation needs sub-~900ms round-trip (sub-700ms good, sub-500ms excellent), and every
  architectural choice serves that budget.
- The core split is **cascade (STT→LLM→TTS: control, inspectability, component choice) vs.
  speech-to-speech (one model: lower latency, richer prosody, less control)** — both viable,
  choice depends on whether latency/naturalness or production control matters more; hybrids emerge.
- **Streaming and overlapping the pipeline** keep cascades competitive (sub-700ms despite three
  models); good **turn detection** is a deceptively critical differentiator.
- **Latency is largely solved for good implementations; conversational dynamics** (interruption/
  barge-in, turn-taking timing, emotion/prosody) are the new frontier of naturalness. In late 2026
  that frontier became **full-duplex, reasoning-capable S2S** (GPT-Live-1, Gemini 3.8 Live), with
  model-layer prices falling toward a few cents per minute, and to $0.01/min for Microsoft's MAI
  Realtime 1 (preview) by December.
- Multimodal beyond voice: **vision input is mature and powers key verticals** (computer-use,
  documents), video is earlier; the trend is toward **native multimodal models** over stitched
  pipelines, and **perception is often the weaker link than reasoning**.
- The market is a **stack** (models / components / orchestration / vertical apps), and a
  **composed best-of-breed stack** often beats a single vendor on the latency/quality/cost
  frontier — though single-vendor S2S trades that for simplicity and the lowest latency.

- **Production voice is a telephony/noisy-audio engineering problem** (bad phone audio, accents,
  endpointing) — the gap between demo and product — and **voice is a distinct design medium** (terse
  spoken responses, audible confirmation, interruption-tolerance, deliberate voice/persona), not a
  text agent with TTS bolted on.
- **Voice is a forcing function for real-time architecture** (fast-front/slow-back, streaming,
  async tools) whose techniques benefit all interactive agents — and it carries sharp
  **safety/ethics** stakes (AI disclosure, voice-cloning fraud, emotional manipulation) and
  **accessibility/inclusion** responsibilities where capability is currently ahead of the
  safeguards and equitable coverage.

*Word count target: 6,000. This section: ~9,100 after the December 2026 update, including the update logs and sources lists (verified via `wc`).*

## Sources (November 2026 update)

- Deepgram Series C press release — https://deepgram.com/learn/press-release-deepgram-raises-series-c
- TechCrunch, Deepgram $130M at $1.3B — https://techcrunch.com/2026/01/13/deepgram-raises-130m-at-1-3b-valuation-and-buys-a-yc-ai-startup
- LiveKit $100M / $1B press release — https://fortune.com/press-releases/livekit-raises-100m-1b-valuation-voice-first-computing-2026-01-22
- SiliconANGLE, LiveKit Series C — https://siliconangle.com/2026/01/22/livekit-raises-100m-1b-valuation-scale-real-time-ai-media-platform/
- Creati.ai, ElevenLabs Series D — https://creati.ai/ai-news/2026-02-04/elevenlabs-raises-500m-at-11b-valuation-tripling-value
- Billboard, ElevenLabs $22B tender — https://www.billboard.com/pro/elevenlabs-ai-startup-valued-22-billion-tender-offer/
- Unite.AI, ElevenLabs tender — https://www.unite.ai/elevenlabs-closes-300m-employee-tender-offer-at-22b-valuation/
- PYMNTS, ElevenLabs IPO timing — https://pymnts.com/news/investment-tracker/ipo/2026/elevenlabs-ceo-eyes-2028-ipo-prep-voice-ai-firm
- Google, Gemini 3.1 Flash Live — https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-live/
- Google, new Gemini audio models (3.8 Live) — https://blog.google/innovation-and-ai/technology/developers-tools/build-real-time-voice-applications-gemini-audio/
- Developers Digest, Gemini 3.8 Live guide — https://www.developersdigest.tech/blog/gemini-3-8-live-extended-thinking-release-guide-2026
- Google Cloud docs, Gemini 2.5 Flash Live API (GA/retirement dates) — https://docs.cloud.google.com/vertex-ai/generative-ai/docs/models/gemini/2-5-flash-live-api
- eWeek, GPT-Realtime-2 launch — https://www.eweek.com/fr/news/openai-gpt-realtime-2-voice-agents/
- OpenAI community, gpt-realtime-2.1 / 2.1-mini — https://community.openai.com/t/new-realtime-models-on-the-api-gpt-realtime-2-1-and-gpt-realtime-2-1-mini/1385896
- OpenAI docs, GPT-Live-1 — https://developers.openai.com/api/docs/models/gpt-live-1.md
- Unite.AI, GPT-Live-1 at $0.05/min — https://www.unite.ai/openais-gpt-live-1-arrives-in-the-api-at-0-05-per-minute/
- Retell docs, GPT-Live — https://docs.retellai.com/build/gpt-live
- Pipecat docs, OpenAI Live service — https://docs.pipecat.ai/api-reference/server/services/s2s/openai-live
- Vapi Series B (GlobeNewswire) — https://www.globenewswire.com/news-release/2026/05/12/3292882/0/en/vapi-raises-50m-series-b-as-it-reaches-1-billion-calls-powering-the-next-generation-of-enterprise-voice-ai.html
- AWS Nova 2 Sonic announcement — https://aws.amazon.com/about-aws/whats-new/2025/12/amazon-nova-2-sonic-real-time-conversational-ai
- AWS Nova 2 release notes — https://docs.aws.amazon.com/nova/latest/nova2-userguide/release-notes.html
- DevX, Grok Voice 3.0 — https://www.devx.com/artificial-intelligence-ai/what-is-grok-voice-3-0-xai-speech-to-speech-model/
- TechCrunch, Block Dessa — https://techcrunch.com/2026/10/24/blocks-new-voice-model-sounds-eerily-human/
- Cyntexa, Dreamforce 2026 highlights (Agentforce Voice languages) — https://cyntexa.com/blog/dreamforce-2026-highlights/
- Bloomberg, Decagon $4.5B — https://www.bloomberg.com/news/articles/2026-01-28/ai-customer-support-startup-decagon-valued-at-4-5-billion
- SiliconANGLE, Sierra Series E — https://siliconangle.com/?p=746652

## Sources (December 2026 update)

- AWS, Amazon Nova 2.5 Sonic model card — https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-nova-2-5-sonic.md
- AWS Builder Center, getting started with Nova Sonic (tool-call accuracy example) — https://builder.aws.com/content/3KJAQYY0FWlxLkdJxeA6wp7VOaD/getting-started-with-nova-sonic
- arXiv, NemotronLabs VoiceChat (open full-duplex S2S with tool calling) — https://arxiv.org/pdf/2609.21967
- arXiv, streaming user transcription in full-duplex S2S models — https://arxiv.org/pdf/2609.15759
- arXiv, evaluating real-time voice agents (survey) — https://arxiv.org/pdf/2609.30798
- CX Network, CX start-up funding (Phonic Series A) — https://www.cxnetwork.com/cx-experience/news/every-cx-start-up-funding-deal-you-need-to-know-november-6
- FinTech Global, Guava $12.5M seed — https://fintech.global/2026/11/06/guava-secures-12-5m-for-high-stakes-voice-ai-calls/
- Voice AI Space, week 46 digest (Scribe v3, Dialpad–Ada) — https://www.voiceaispace.com/news/voice-ai-news-2026-11-15-w46
- Voice AI Space, week 47 digest (Foundry voice agents GA, ElevenLabs–Kotoba, Baseten, Moonshine) — https://www.voiceaispace.com/news/voice-ai-news-2026-11-22-w47
- Voice AI Space, week 48 digest (qwen-audio-3.1-live, DeepL Aure v2) — https://www.voiceaispace.com/news/voice-ai-news-2026-11-29-w48
- Scalevise, MAI Realtime 1 pricing and preview — https://scalevise.com/resources/microsoft-mai-realtime-1-pricing-preview-gpt-realtime-claims/
- Voice AI Space, Microsoft MAI Realtime 1 — https://www.voiceaispace.com/articles/microsoft-mai-realtime-1-speech-to-speech-model
- Microsoft Ignite 2026 Book of News — https://news.microsoft.com/events/ignite/2026/book-of-news/
- MarkTechPost, GPT-Live-1.1 API and standby mode — https://www.marktechpost.com/2026/11/21/openai-gpt-live-1-1-api-standby-mode/
- AI TL;DR, GPT-Live-1.1 release — https://ai-tldr.dev/releases/openai-gpt-live-1-1-api/
- Forasoft, OpenAI Realtime API production guide (gpt-realtime shutdown date) — https://www.forasoft.com/blog/article/openai-realtime-api-voice-agent-production-guide-2026
- TechCrunch, Sierra $30B valuation — https://techcrunch.com/2026/11/23/sierra-doubles-valuation-to-30b-within-six-months-as-demand-for-ai-in-cx-takes-off/
- SiliconANGLE, ElevenLabs reportedly seeking $33B valuation — https://siliconangle.com/2026/11/25/voice-ai-startup-elevenlabs-reportedly-seeking-new-funding-at-33b-valuation/
- Tech Funding News, ElevenLabs $33B talks and ~$700M annualized revenue — https://techfundingnews.com/report-elevenlabs-in-early-talks-to-raise-at-33b-valuation-as-annualised-revenue-hits-700m/
- CNBC, Salesforce to buy Fin for $3.6B — https://www.cnbc.com/2026/06/15/salesforce-ai-customer-service-fin-acquistion.html
