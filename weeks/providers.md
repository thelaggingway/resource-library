# Inference providers — curated from CheapInfra #providers

151 curated providers, with briefs.

## Isoquant
- URL: https://isoquant.ai/
- Shared by: thelaggingway (25 Sep)
- Categories: providers
- Brief: A new PAYGO inference provider launching with GLM-5.3-Flash at $0.07/$0.20 per 1M input/output tokens with automatic prompt caching; drop-in OpenAI-compatible API, no top-up fees. Its published benchmarks claim the lowest latency and highest throughput versus Together, CoreWeave, Baseten, Fireworks, and Z.ai. Pricing and benchmark figures are vendor-reported and not independently verified.

## Bitdeer AI Cloud model pricing
- URL: https://www.bitdeer.ai/en/pricing/ai-models
- Shared by: Felix (1 Oct)
- Categories: providers
- Brief: Bitdeer AI Cloud's inference pricing page for hosted open-source and enterprise AI models, shared citing GLM-5.3-Flash at $0.075 in / $0.25 out per million tokens ($0.015 cached input) with ~200 tokens/sec. Pricing and throughput figures come from the vendor and are not independently verified.

## Aoru
- URL: https://aoru.ai/pricing
- Shared by: Tom (3 Oct)
- Categories: providers
- Brief: Inference provider serving resident open models with zero-log inference behind one OpenAI-compatible endpoint; Plus at $12/month and Pro at $25/month with refilled token balances, plus usage-based PAYG credits from $5. Shared in reply to a 36B tokens/month, $2000/month budget request; pricing and zero-log claims are vendor-reported and not independently verified.

## HyperCLI
- URL: https://hypercli.com/pricing/
- Shared by: Tom (3 Oct)
- Categories: providers
- Brief: Flat-rate provider plans for coding agents — Solo $39/month (25M tokens/day), Team $79/month (50M pooled), Pro $149/month (100M pooled) — with OpenAI- and Anthropic-compatible API keys drawing from the same daily pool, capped with throttling instead of overage billing. Shared for the same 36B tokens/month request; 7-day free trial, no card. Plan figures are vendor-reported and not independently verified.

## Arilo
- URL: https://arilo.id/#pricing
- Shared by: thelaggingway (2 Oct)
- Categories: providers
- Brief: Flat-rate coding-inference provider with predictable 30-day plans — Coder $0.99, Starter $4.99, Pro $19.99, Hacker $100, up to Small Business $490 — each a prepaid credit allowance against per-token metered pricing, plus an off-peak JSONL batch path at 50% off PAYG. thelaggingway shared it "still to be evaluated", so treat all of this as unevaluated marketing until checked. Conversations are not used for training unless you opt into their Research Program.

## Avian — pricing
- URL: https://avian.io/pricing/
- Shared by: scarywood75 (5 Oct)
- Categories: providers
- Brief: Avian's pricing page — an inference provider billing itself as "the worlds fastest inference for open source LLMs like Llama". Speed claims are vendor-reported; treat the page as a pricing snapshot, not live prices.

## PrimaLabs
- URL: https://www.primalabs.ai/
- Shared by: nixerman (5 Oct)
- Categories: providers
- Brief: PrimaLabs' homepage — a dedicated inference stack for open models; nixerman reports "very fast and cheap Mimo-V2.6-Pro (and deepseek-v4-flash fyi)" and calls it "really the best provider". Performance claims are the sharer's, not verified; distinct from the published PrimaLabs blog benchmark and Artificial Analysis entries.

## Kourier
- URL: https://kourier.sh/
- Shared by: simply_roo (6 Oct)
- Categories: providers
- Brief: Open-model inference for coding with flat monthly pricing and no token metering — Starter $20/month (1 concurrent request), Pro $50/month (3 concurrent); serves DeepSeek V4.1 Flash through an OpenAI-compatible API. A small bootstrapped shop with no uptime SLA yet, so treat reliability as unproven.

## LithosAI
- URL: https://www.lithosai.com/pricing
- Shared by: Felix (6 Oct)
- Categories: providers
- Brief: Tiered Kimi K3 inference (Base/Fast/Ultra) billed per million tokens, serving full-precision open weights on every tier; the Ultra tier claims 250–1000 tokens/sec per user. OpenAI-compatible endpoints with prompt caching on by default; speed figures are vendor-reported.

## OpenRouter: Claude Haiku 5.5
- URL: https://openrouter.ai/anthropic/claude-haiku-5.5
- Shared by: Felix (8 Oct)
- Categories: providers
- Brief: OpenRouter's model page for Claude Haiku 5.5 — 1M-token context, $0.10/$0.50 per million in/out tokens, served by five providers (Vertex, AWS, Azure, Anthropic, Bedrock) with routing modes (Balanced/Nitro/Floor/Exacto) and automatic failover. A provider-comparison-style page with live pricing, throughput, uptime, and benchmark figures — same pattern as the published AA model pages. Figures are live and will shift.

## Anthropic: Claude Haiku 5.5
- URL: https://www.anthropic.com/claude-haiku-5-5
- Shared by: Alp (8 Oct)
- Categories: providers
- Brief: Extracted from @claudeai's 8 Oct announcement tweet (tweets are never dropped for being announcements): Anthropic's announcement page for Haiku 5.5 — positioned as the cheapest, fastest, most capable small model, ~75% cheaper to run than Haiku 4.5, with a 1M context window and adjustable effort. Also announces halved Sonnet 5.5 cache-read pricing and the monthly API credits for Max/Team. All benchmarks and pricing are vendor-reported.

## OpenDocRouter
- URL: https://www.opendocrouter.ai/
- Shared by: simply_roo (8 Oct)
- Categories: providers, ai-tool
- Brief: Extracted from @llama_index's 8 Oct announcement tweet (tweets are never dropped for being announcements; canonical URL found via web search): LlamaIndex's unified API for document parsing — one endpoint serves frontier and open-weight OCR/parsing models (Claude Opus 5.5, GPT-6 Luna, MinerU, PaddleOCR-VL) at the providers' token prices with no markup, benchmarked on ParseBench. Bills purely per token with prepaid credits (new accounts get $5 free); optional layout/grounding engine.

## Neuralwatt: MiMo-V2.6-Pro
- URL: https://portal.neuralwatt.com/models/mimo-v2.6-pro
- Shared by: Alp (8 Oct)
- Categories: providers
- Brief: Neuralwatt Cloud's model page for Xiaomi's MiMo-V2.6-Pro (1M context, sparse MoE) — $0.87/$1.74 per million in/out tokens, a 35%-off Flex tier, live latency/throughput stats, per-request energy figures, and OpenAI-compatible API examples. Model-specific page under the already-published Neuralwatt provider entry. Pricing and performance figures are live and will shift.

## Augure AI
- URL: https://augureai.ca/pricing
- Shared by: scarywood75 (9 Oct)
- Categories: providers
- Brief: Augure's pricing page — a "sovereign AI for Canadian teams" inference provider with a free tier, Pro at C$20/month, Max at C$80/month, and Enterprise. Prices are in Canadian dollars and vendor-reported.

## OpenRouter: Step-5-Preview
- URL: https://openrouter.ai/stepfun/step-5-preview
- Shared by: nixerman (8 Oct)
- Categories: providers
- Brief: StepFun's Step-5-Preview model page — 1M-token context, $1/$2.70 per million in/out tokens, a sparse-MoE flagship (27B active / 600B total) positioned for agentic work. nixerman flags the pricing as steep for this tier; pricing is live and will shift.

## SubQ
- URL: https://subq.ai/
- Shared by: ajthemacboy (12 Oct)
- Categories: providers
- Brief: Inference API from Subquadratic for "SubQ Snap", a multimodal long-context decision model (up to 384K context) aimed at agentic workflows — routing, ranking, classifying, yes/no calls — at a fraction of frontier cost, with free 100M tokens for the first 10,000 users. Built on a proprietary Subquadratic Sparse Attention architecture rather than transformers.

## Prime Intellect Inference
- URL: https://www.primeintellect.ai/
- Shared by: scarywood75 (14 Oct)
- Categories: providers
- Brief: Prime Intellect's serverless inference offering — hosted models run on their own infrastructure plus an Inference Gateway to third-party models, all behind one OpenAI-compatible API. Per the channel their routing "isn't half bad"; the company is the same team behind the Prime Agent RL framework already in the library.

## Experiential Labs
- URL: https://www.experientiallabs.ai/pricing
- Shared by: one_phantomic (14 Oct)
- Categories: providers
- Brief: An inference gateway routing every provider through one OpenAI-compatible endpoint at 0% token markup — credits are the single billing unit, with budgets, model allowlists, and per-token attribution built in. Pro at $20/mo advertises "unlimited" DeepSeek V4.1 Flash, GPT-6 Luna, Claude Haiku 5.5, and Jev — but only for the plan's first 2,000 credits each month, then list price.

## OpenScale
- URL: https://app.openscale.so/
- Shared by: thelaggingway (15 Oct)
- Categories: providers
- Brief: An inference provider for open models behind one OpenAI-compatible endpoint — currently serving DeepSeek V4.1 Flash at 200+ tokens per second, with input priced at $0.06 per M tokens (advertised as 50% off the typical $0.12). Pay-as-you-go with no seats or minimums, autoscaling from a single request to millions, and chat request bodies never written to disk.

## Flovia
- URL: https://flovia.dev
- Shared by: baanish (15 Oct)
- Categories: providers
- Brief: "Costco for your API spend": a group-buying pool that aggregates demand from individuals and startups, buys top-tier API plans in bulk, and covers the cost so members use premium APIs (including AI inference) without enterprise-sized commitments. Early access via waitlist with your X account.

## Vercel Token Pass
- URL: https://vercel.com/changelog/introducing-token-pass
- Shared by: baanish (16 Oct)
- Categories: providers
- Brief: Vercel's $30/month Token Pass subscription (early access for Pro teams) gives $80 in monthly inference credit for GLM 5.3 and Kimi K3 through the Vercel AI Gateway, with zero data retention on by default. Useful for running coding agents like fx, Command Code, or Pi on a shared team token budget — credit doesn't roll over and there are no overage charges.

## Xiaomi MiMo Token Plan
- URL: https://mimo.mi.com/docs/en-US/price/token-plan
- Shared by: asx (15 Oct)
- Categories: providers
- Brief: Xiaomi's official Token Plan pricing docs for its MiMo models (mimo-v2.6-pro/flash plus ASR/TTS): individual plans run $6–$100/month and team plans are per-seat, with token-to-credit conversion tables and an off-peak (00:00–08:00 Beijing) discount. Useful for pricing MiMo inference inside coding tools like OpenCode or Claude Code.

## XPLabs (Experiential)
- URL: https://platform.xplabs.ai
- Shared by: nixerman (17 Oct)
- Categories: providers
- Brief: XPLabs (Experiential) is a small inference provider with published per-token prices for models including DeepSeek V4.1 Flash, GLM 5.3, Kimi K3, and Claude/GPT-6 variants. The share announced a free uncensored DeepSeek V4.1 Flash tier (~41M TPM shared, ~403 TPS peak) — worth a look for free or discounted access to recent open-weight models.

## Engy
- URL: https://engy.ai/
- Shared by: Felix (18 Oct)
- Categories: providers
- Brief: Engy is a "verified inference" provider serving frontier open-weight models — DeepSeek V4.1 Flash, GLM 5.3/5.2, Kimi K3, Qwen3.x, MiniMax-H3 — over an OpenAI-compatible API, advertising cryptographic proof of correct inference and zero data retention. Its pricing table undercuts official API prices by up to 90% on a 3:1 input/output blend.

## Refuseless
- URL: https://refuseless.com/pricing
- Shared by: ROman (19 Oct)
- Categories: providers
- Brief: Refuseless is an inference provider serving "abliterated" models — GLM 5.3 Abliterated, GLM 5.3 Flash Abliterated, Qwen3.8 Flash Next Abliterated, and DeepSeek V4.1 Flash Abliterated (refusal behavior removed from the weights) — plus the vendor-original non-abliterated DeepSeek V4.1 Flash, over an OpenAI-compatible /v1/chat/completions API with per-token USD pricing (cards and crypto accepted for top-ups).

## BlackBox AI
- URL: https://www.blackbox.ai/models/blackboxai/deepseek/deepseek-v4.1-flash-fast
- Shared by: Felix (19 Oct)
- Categories: providers
- Brief: BlackBox AI's secure-inference platform serves DeepSeek V4.1 Flash Fast — a higher-throughput variant for coding, reasoning, and agentic workloads — at $0.60 input / $2.40 output per 1M tokens with a 1M context window, advertising zero data retention, a model router, and dedicated deployments.

## Baseten
- URL: https://www.baseten.co/library/deepseek-v41-flash-fast/
- Shared by: Felix (19 Oct)
- Categories: providers
- Brief: Baseten's model API serves DeepSeek V4.1 Flash Fast — a speed-optimized DeepSeek MoE (552B-parameter backbone, 8B/16B active per token) with a 1M context window and multimodal input — at $0.60 input / $2.40 output per 1M tokens, callable through an OpenAI-compatible client, with OpenAI commitment credits usable on open models.

## Wally
- URL: https://www.runwally.com/
- Shared by: nixerman (23 Oct)
- Categories: providers
- Brief: Wally is RunAnywhere's cloud inference product: an OpenAI-compatible API serving frontier open models (GLM-5.3 Flash, DeepSeek V4.1 Flash, MiMo V2.6 Pro), with cloud and local as explicit choices and zero data retention on prompt/completion bodies. Pricing lives in the console behind sign-in.

## Piramyd Cloud
- URL: https://piramyd.cloud/
- Shared by: Aspiring UBI Recipient (25 Oct)
- Categories: providers
- Brief: Piramyd Cloud is a flat-rate unified model API for coding agents: one monthly price buys unlimited tokens across 59 frontier models (Claude, GPT, Gemini, DeepSeek, Kimi and more) through OpenAI- and Anthropic-compatible endpoints, set up via npx piramyd without touching existing agent configs. Plans run $30/month (Solo, about 2 agents) to $90/month (Scale, about 10 agents), with throughput capped by requests per minute rather than tokens.

## Ollama
- URL: https://ollama.com/pricing
- Shared by: plainskill (28 Oct)
- Categories: providers
- Brief: Ollama's pricing page compares its cloud plans for running open models without local hardware: pay-as-you-go per-token billing, plus Pro, Max, Team and Enterprise tiers with monthly usage credits, concurrency limits and model access controls. Running models on the user's own hardware stays unlimited, and the table lists per-million-token input, cached-input and output prices for each cloud model.

## APIKEY.FAN
- URL: https://apikey.fun/pricing
- Shared by: t (29 Oct)
- Categories: providers
- Brief: APIKEY.FAN is a third-party AI gateway selling access to Claude, ChatGPT, Gemini, Grok, Zhipu, Kimi, DeepSeek and more at a fraction of official prices — Claude at 15% of official rates on the pricing page, via shared group multipliers — with a client that connects Codex in one click. It presents itself as enterprise-quota routing behind standard endpoints, so existing SDKs and tools point at it with only an endpoint and key change, and balances never expire.

## Open Inference
- URL: https://www.openinference.ai/
- Shared by: Felix (1 Nov)
- Categories: providers
- Brief: Open Inference reshapes open models to run fast on any accelerator, reworking how attention is organized, how context is selected, and how weights are stored, instead of only optimizing for GPUs. Its models are listed on OpenRouter, and the team says it shares the engineering as it goes.

## CodeFast
- URL: https://www.codefast.app/
- Shared by: one_phantomic (1 Nov)
- Categories: providers
- Brief: CodeFast is a Turkish AI API platform selling packaged access to Claude, GPT, Gemini, Grok, GLM, Kimi, and open-source models from a single panel, with balance tracking, API keys, usage limits, and card or crypto payment. It also covers image and video generation models and Codex, Claude Code, and OpenCode-style coding tools.

## luoluoAI
- URL: https://luoluocoder.com/
- Shared by: Aspiring UBI Recipient (31 Oct)
- Categories: providers
- Brief: luoluoAI is a multi-model API gateway offering GPT, Claude, and Grok through one OpenAI-compatible endpoint, with familiar SDKs, a console for keys, balance, and usage, and pay-as-you-go top-ups via Stripe. It advertises up to 90% off list prices on its model plaza.

## Autoloops
- URL: https://autoloops.ai/
- Shared by: scarywood75 (5 Nov)
- Categories: providers
- Brief: Autoloops serves open-weight models — DeepSeek V4.1 Flash, Gemma 4, Qwen3.8, plus speech-to-text and text-to-speech — through one API aimed at realtime voice and agent workloads, with calibrated-answer ("Jev") variants of its models. The site advertises DeepSeek V4.1 Flash at 50% off and $1 of free credit for new accounts, and the sharer reports DeepSeek at off-peak pricing with about 300 tokens/sec throughput. Throughput (~300 tok/s), the 2 req/s limit, and the ~$7/B pricing figure are unverified claims from the sharer's messages.

## Mistral — pricing
- URL: https://mistral.ai/pricing/
- Shared by: ROman (4 Nov)
- Categories: providers
- Brief: Mistral's pricing page covers Mistral Vibe, its personal AI agent, and API access: Vibe runs from a free tier through Pro at $14.99/month and Team at $24.99/user/month to custom Enterprise, with API credits bundled into the paid tiers. The page also lists Vibe's interfaces — web, CLI, IDE plugins, and mobile — and notes fair-usage limits apply.

## OpenRouter: DeepSeek V4.1 Flash 1017
- URL: https://openrouter.ai/deepseek/deepseek-v4.1-flash-1017
- Shared by: Felix (8 Nov)
- Categories: providers
- Brief: OpenRouter's model page for DeepSeek V4.1 Flash 1017 — the October 17, 2026 snapshot of DeepSeek V4.1 Flash, served by 40 providers with routing modes (Balanced/Nitro/Floor) and automatic failover, with live pricing from $0.006/$0.50 per million in/out tokens and per-provider throughput, latency, and uptime side by side. A provider-comparison-style page, same pattern as the published OpenRouter model pages for Claude Haiku 5.5 and Step-5-Preview; Felix shared it for the abnormal error rates on some providers (a few rows show availability as low as 38%), and figures are live so they will shift.

## Morph Ultra
- URL: https://www.morphllm.com/products/ultra
- Shared by: thelaggingway (10 Nov)
- Categories: providers
- Brief: Morph's flat $200/month plan for coding agents — unlimited Kimi K3.1 and DeepSeek V4.1 Flash with no token meter and no monthly cap, served over OpenAI- and Anthropic-compatible endpoints so two environment variables point Claude Code at it. Only 1,000 subscriptions are available, and "unlimited" means per-minute rate limits on uncached tokens rather than reserved capacity, so requests can return 429 when Morph is busy. (The Discord embed said "Kimi K3"; the live page lists Kimi K3.1.)

## Lyber
- URL: https://lyber.ai/
- Shared by: ROman (10 Nov)
- Categories: providers
- Brief: Lyber is an OpenAI-compatible API router for uncensored ("abliterated") models — Kimi K3.1 Pro and DeepSeek V4.1 Flash 1017, with MiniMax M3.1 Flash coming back soon — sold as monthly credit plans from $15/month ($20 credit) to $180/month ($250 credit). DeepSeek V4.1 Flash 1017 runs $0.29 in / $0.029 cached / $0.99 out per million tokens with a 126,976-token output cap; the tweet's $300 bonus credit was a 24-hour promo and is not on the live page.

## OpenGateway
- URL: https://opengateway.ai/
- Shared by: ROman (10 Nov)
- Categories: providers
- Brief: OpenGateway is a unified LLM gateway — one OpenAI-compatible endpoint for models from OpenAI, Anthropic, Google, DeepSeek, Z.ai, Moonshot AI, and more, with automatic retries, failover chains, live request inspection, and team keys with prepaid credits and spend caps. Shared via its model pages for DeepSeek V4.1 Flash Eco and Ultrafast, two serving routes of the already-listed DeepSeek V4.1 Flash.

## Deploy
- URL: https://deploy.com/
- Shared by: ROman (12 Nov)
- Categories: providers
- Brief: Deploy is an inference provider serving open-source and proprietary models — DeepSeek V4.1 Flash 1017 at $0.10 in / $0.35 out per million tokens, Z.ai GLM-5.3-Flash, its own DeployVLM, plus moderation and detection models — on pay-as-you-go usage billing. Shared via its signup page; the homepage states no free tier.

## DeepRelay
- URL: https://deeprelay.ai/
- Shared by: ROman (12 Nov)
- Categories: providers
- Brief: DeepRelay is an inference relay putting 48 open models — DeepSeek, GLM, Kimi, Qwen, plus image and video models — behind one OpenAI-compatible API key, with a flat $0.99/month Base plan (500M input / 50M output tokens) and pay-as-you-go rates past the allowance. It also publishes weights-verification results, running Model Equality Testing against independent deployments of the same weights.

## SiberAI
- URL: https://siberai.net/
- Shared by: simply_roo (14 Nov)
- Categories: providers
- Brief: SiberAI is a security-focused inference provider serving DeepSeek V4.1 Uncensored and its own Cyber v3-tuned model through an OpenAI-compatible API, with a downloadable agent for code review, vulnerability research, and debugging. It charges per token ($0.018/1M input, $1.32/1M output) with no KYC and no card required.

## Silk Compute
- URL: https://silkcompute.com/models
- Shared by: Thoor (15 Nov)
- Categories: providers
- Brief: Silk Compute is an inference provider serving abliterated (refusal-removed) open-weight models — Kimi K3.1 Pro, DeepSeek V4.1 Flash 1017, GLM-5.3, GLM-5.3 Flash, and Hy4 — through OpenAI- and Anthropic-compatible APIs with 1M-token context windows and per-token pricing. It targets security research, red teaming, and coding agents that get refused elsewhere, with zero data retention, prepaid credits from $5, and per-key budgets for teams.

## Alysis Code
- URL: https://alysiscode.com/pricing
- Shared by: ROman (18 Nov)
- Categories: providers
- Brief: Alysis Code is a coding agent for desktop and CLI that runs on your choice of 16 models — DeepSeek V4.1 Flash, GLM 5.3, GPT-6 Luna, Claude Haiku 5.5 and more — on credit plans, or free with your own API key or a local model. Every account starts with 50 free credits; paid plans run from Beta to Pro with more credits, more models and cloud compute hours.

## Nous Portal
- URL: https://portal.nousresearch.com/
- Shared by: one_phantomic (19 Nov)
- Categories: providers
- Brief: Nous Portal is Nous Research's inference portal, serving a large catalogue of frontier and open models — Claude, GPT-6, Gemini, DeepSeek, Qwen, Kimi and more — with published per-token pricing. Accounts buy credits and call the models through one API, with batch pricing listed alongside standard rates.

## Unaligned
- URL: https://unaligned.pw/pricing
- Shared by: Thoor (24 Nov)
- Categories: providers
- Brief: Unaligned is a pay-as-you-go inference provider with per-token pricing across 43 models, including uncensored GLM and DeepSeek variants alongside frontier models. There is no subscription or monthly fee — top up in crypto from $5 and call any model from the browser chat or API.

## OpenKodo
- URL: https://openkodo.dev/
- Shared by: thelaggingway (26 Nov)
- Categories: providers
- Brief: OpenKodo is a $9.9/month coding-agent subscription that puts 79 frontier models from seven vendors — OpenAI, Anthropic, DeepSeek, Zhipu, Moonshot, Qwen and MiniMax — behind one key, with Responses, Chat and Anthropic-compatible APIs at a vendor-stated 200+ tokens/sec. It also bundles video models (Seedance, Kling, Vidu) billed per second, and works with Codex, OpenCode, Claude Code, Cline and other agents.

## Scalattice
- URL: https://scalattice.com/
- Shared by: scarywood75 (28 Nov)
- Categories: providers
- Brief: Scalattice is an OpenAI-compatible inference API selling token access to open-weight models, with regional routing, response vetting and data-residency controls. It also lets GPU owners earn by hosting inference through its open-source hosting software.

## Z.ai
- URL: https://z.ai/
- Shared by: ROman (28 Nov)
- Categories: providers
- Brief: Z.ai is Zhipu AI's international platform for the GLM model family, offering an OpenAI-compatible API with pay-as-you-go keys alongside a GLM Coding Plan for agentic coding tools. Developers sign up, create an API key and point any OpenAI-compatible client at api.z.ai to call GLM models including GLM-5.3 and GLM-5.4.

## CrowLLM
- URL: https://crowllm.com/
- Shared by: thelaggingway (30 Nov)
- Categories: providers
- Brief: CrowLLM is a one-key inference gateway that puts a single OpenAI-compatible endpoint in front of models from every major provider — Claude, Gemini, GPT and DeepSeek — with streaming, automatic failover to another upstream when one fails, and per-token billing. Free models are usable with no card after signing in with Discord, and paid use is pay-as-you-go, with a monthly pass option.

## 60dB Token Factory
- URL: https://60db.ai/token-factory
- Shared by: thelaggingway (1 Dec)
- Categories: providers
- Brief: 60dB Token Factory serves the open-weight GLM-5.3-Flash coding model from 60db's own GPUs for a flat $200 per seat per month, with no token metering and a 1M-token context window. It plugs into Claude Code, OpenCode, Pi, Crush, Zed and any OpenAI-compatible agent through one API key, with OpenAI and Anthropic message formats, streaming, tool calls and automatic prompt caching.

## Infron
- URL: https://infron.ai/
- Shared by: scarywood75 (1 Dec)
- Categories: providers
- Brief: Infron is an inference broker that routes requests to DeepSeek, Qwen, GLM, Kimi, Claude, Gemini, GPT and more through one OpenAI-compatible API key, passing on partner pricing negotiated with Alibaba Cloud, AWS Bedrock and Google Cloud Vertex AI. Four service tiers trade latency for price — Priority, Standard, Flex and Batch — with separate capacity pools per tier, plus dedicated and custom deployments for sustained demand.

## Fenrir Unlimited
- URL: https://fenrir.lio.id/unlimited
- Shared by: nixerman (1 Dec)
- Categories: providers
- Brief: Fenrir Unlimited is a flat-rate plan serving DeepSeek-V4.1-Flash for US$15 per 30 days, with no token counting and up to 350 tokens per second. Only 100 founding spots are offered, and the vendor claims zero data retention.

## TokenPortal
- URL: https://tokenportal.id/pricing
- Shared by: one_phantomic (1 Dec)
- Categories: providers
- Brief: TokenPortal is an Indonesian AI gateway selling one OpenAI-compatible API key for Claude, GPT, DeepSeek, GLM, Kimi, Qwen, Grok and more, with pay-as-you-go balance that never expires or flat unlimited plans from Rp10,000 per day to Rp75,000 per 30 days. The unlimited plans cover 18 models including DeepSeek V4.1 Flash, GLM 5.3 Flash and Grok 4.7, paid by QRIS, card or crypto.

## Perch AI
- URL: https://perchai.app/pricing
- Shared by: baanish (3 Dec)
- Categories: providers
- Brief: Perch AI is a subscription service for hosted frontier-model access — Gemini, Claude, GPT and more — through its web, desktop and CLI apps, with a free Starter tier and $10/mo Pro and $30/mo Ultra plans carrying included usage allowances. It can pick the model for you or let you choose, reads screenshots and scanned documents on every plan, and lets you bring your own key from any OpenAI-compatible provider.

## Numes
- URL: https://numes.ai/
- Shared by: scarywood75 (2 Dec)
- Categories: providers
- Brief: Numes is an OpenAI-compatible inference marketplace that routes each request across independent verified providers — about 150 models — picking the fastest, lowest-cost endpoint ready to serve it, with one API key and pay-per-request billing from a USD or Bitcoin balance. It works with OpenCode, Pi, OMP and any OpenAI-compatible client, lists some open-weight models at $0, and lets anyone with spare GPU capacity sell inference through it.

## Shadeform
- URL: https://shadeform.com/
- Shared by: thelaggingway (4 Dec)
- Categories: providers
- Brief: Shadeform is a GPU cloud marketplace that aggregates on-demand GPU capacity from 30+ underlying clouds behind one platform and API, so you compare live per-GPU-hour prices across 150+ regions and launch where capacity is cheapest instead of holding accounts with every cloud. It also brokers reserved clusters — submit the hardware you need and it returns quotes from its provider network.

## Spheron
- URL: https://www.spheron.network/features/inference/
- Shared by: thelaggingway (4 Dec)
- Categories: providers
- Brief: Spheron sells managed LLM inference on open models (GLM-5.3, GLM-5.3-Flash, DeepSeek V4.1 Flash) as prepaid monthly token plans: an OpenAI-compatible API with a fixed price for the term, reserved concurrency held for you, an uptime SLA and zero data retention. Dedicated plans run a custom or fine-tuned model on single-tenant nodes behind the same API.

## Rate Cloud
- URL: https://rate-cloud.com/en/pricing.html
- Shared by: one_phantomic (8 Dec)
- Categories: providers
- Brief: Rate Cloud sells flat-rate API subscriptions to five self-hosted open models — GLM 5.3 and 5.3 Flash, DeepSeek V4.1 Flash and V4 Pro, Qwen 3.8 Max — with no token quota: you pay for a 3-, 7- or 30-day term and get 4 parallel request slots per model subscription (30 days from $32.49; a Full model pack with 1 slot on each of the five is $62.55 per 30 days). One account key in OpenAI or Anthropic format plugs into OpenCode, Codex, Claude Code, VS Code or Cursor, and a 3-hour free trial (email and Telegram linked) lets you test before paying.

## Fortytwo
- URL: https://fortytwo.network/
- Shared by: ROman (9 Dec)
- Categories: providers
- Brief: Fortytwo is a decentralized inference provider whose Fortytwo Engine API runs open-weight models through "Swarm Inference" — multiple small models generate and peer-rank answers to pick a consensus response — behind an OpenAI-compatible endpoint (v1/chat/completions, streaming, function calling, structured outputs). Current models include Qwen3.8-27B, DeepSeek V4.1 Flash 1017 ($0.30 input / $1.20 output per 1M tokens) and a free Nemotron 3.5 Super VL tier, with rate limits from 30 RPM (Core) to 600 RPM (Scale); a separate Harbor product runs the swarm on-premises inside your own perimeter.

## Radius by Earendil
- URL: https://radius.earendil.com/
- Shared by: npfy (11 Dec)
- Categories: providers
- Brief: Radius is Earendil's Pi-native inference gateway and control plane: a curated set of language, image and decision models (inference run with OpenRouter) with virtual models, routing and rewrite rules, shared organization budgets, service-account API keys, usage analytics, plus web search and artifact hosting via an MCP server. It is paid — memberships or pay-as-you-go credit, connected from Pi with `pi auth login radius`.

## EpsilonCode
- URL: https://epsiloncode.eu/
- Shared by: one_phantomic (14 Dec)
- Categories: providers
- Brief: EpsilonCode sells prepaid 30-day plans (from 40 PLN, no subscription or auto-renewal) for one API key covering Claude, GPT and Gemini models, used in Claude Code (terminal, VS Code or desktop) or its own optional EpsilonCLI. Plans carry a monthly dollar-denominated usage limit at API prices plus a separate "Ultra" pool for blocked or errored requests, with slower queue-last "-slow" models available once the normal limit runs out on higher tiers.

## Canada Quant Labs
- URL: https://cql.ca/
- Shared by: thelaggingway (15 Dec)
- Categories: providers
- Brief: Canada Quant Labs (CQL) is a Canadian sovereign-AI provider offering an OpenAI-compatible API (api.cql.ca/v1) to its Digby-Dart-1 multimodal reasoning model — vendor-reported 1M context, structured tool calling and configurable reasoning effort — hosted on dedicated Canadian-owned GPU nodes in Kamloops, BC, plus dedicated-GPU compute aimed at regulated and air-gapped deployments. Pricing is in CAD: $0.14/$0.70 per 1M input/output tokens for Digby-Dart-1, with prompt-cache reads at $0.007 per 1M and a zero-data-retention policy.

## Malibu
- URL: https://malibu.tech/
- Shared by: baanish (15 Dec)
- Categories: providers
- Brief: Malibu is an OpenAI- and Anthropic-compatible inference router (api.malibu.tech/v1) that routes requests across competitively priced providers for Claude, GPT, Gemini, DeepSeek and uncensored open-weight models, with pay-as-you-go per-token rates, deposit plans that keep 100% of the deposit as non-expiring credits in exchange for 30 days of member rates, and a $25/30-day Unlimited plan for flat-rate DeepSeek V4.1 Flash across two concurrent agent slots. It also runs a marketplace where you can connect your own API keys or unused credits and earn USDC for serving routed requests.

## Sail Research
- URL: https://www.sailresearch.com/pricing
- Shared by: thelaggingway (16 Dec)
- Categories: providers
- Brief: Sail is a serverless open-model inference provider priced per token, with three service tiers trading speed for cost — Default (50–100 TPS), Balanced (30–50 TPS) and Flex (10–20 TPS, for background/agent work) — across DeepSeek V4.1 Flash checkpoints, Kimi K3/K3.1 Pro, GLM-5.3, Gemma 4 and other open models, plus automatic prompt caching with a 1-hour TTL. Flex-tier DeepSeek V4.1 Flash is $0.05/$0.15 per 1M input/output tokens with free cache reads; Sail also offers LoRA fine-tune serving, Reserved TPM, and usage-billed Sailbox sandboxes.

## Koi Compute
- URL: https://koicompute.co/stream
- Shared by: Febryan | フェブリアン (16 Dec)
- Categories: providers
- Brief: Koi Compute's Stream is an OpenAI-compatible API for open models paid per token from the same prepaid credit as its GPUs: point any OpenAI or Anthropic SDK (or Claude Code/Cursor) at api.koicompute.co/v1, with streaming, tool calls and JSON output on the models marked for them. The live price list (also at GET /v1/models with no key) runs from DeepSeek V4.1 Flash at $0.02/$0.12 per 1M input/output tokens with $0.001 cached reads up to Kimi K3.1 Pro at $0.40/$2.00, and Koi says it records only model, token counts and cost, never prompts or replies.

## omp pass
- URL: https://pass.omp.sh/
- Shared by: thelaggingway (18 Dec)
- Categories: providers
- Brief: omp pass is a flat-priced subscription that puts four frontier models — Gemini 4 Neon, DeepSeek V4.1 Flash, Opus 5.5 and Astra 6.3 — inside the omp coding-agent CLI on one sign-in (`omp login`), with Spotlight tool-output ranking (vendor-reported 41% fewer tool-result tokens), Jev and web search included in every plan. Plans run Core $9.89/mo ($60 of starting usage), Pro $49.89/mo ($350) and Max $98.99/mo ($1,000, plus `/fast` and `/ultrafast` on supported models) when billed quarterly, with higher monthly-billing prices and no extra charges beyond the flat price.

## Boundless Inference
- URL: https://inference.boundless.network/plans
- Shared by: thelaggingway (19 Dec)
- Categories: providers
- Brief: Boundless Inference serves open-weight models (including GLM-5.3 Flash, DeepSeek V4.1 Flash 1017 and Kimi K3.1 Pro) over OpenAI Chat Completions, the Codex-compatible Responses subset and the Anthropic Messages API, sold as monthly plans that include more usage than they cost: Starter $19/mo for $25 of usage, Pro $49 for $100, Max $199 for $500 and Mega $499 for $1,250, with endpoints in the US, EU and Asia and zero data retention. New Unlimited tiers (Max Unlimited $199/mo, Mega Unlimited $499/mo) remove the monthly cap on eligible hosted models for a personal key, paced by sustained-usage and concurrency limits rather than capped.

## Umans AI
- URL: https://app.umans.ai/landing
- Shared by: one_phantomic (23 Dec)
- Categories: providers
- Brief: Umans AI is a Europe-based inference provider serving frontier open coding models (DeepSeek V4.1 Flash 1214, Kimi K3.1 Pro and GLM 5.3 at collection) from its own in-house inference stack behind an OpenAI-compatible endpoint, so existing coding tools need only a base URL and key change. Pricing is pay-per-token in USD with a prepaid wallet — for example DeepSeek V4.1 Flash at $0.15 input / $0.60 output per 1M tokens — with zero data retention by default and EU-only inference on request.

## Canopy Wave
- URL: https://canopywave.com/
- Shared by: scarywood75 (25 Dec)
- Categories: providers
- Brief: Canopy Wave is an AI infrastructure and inference provider (GPU cloud through to inference-as-a-service) whose developer-facing offer is a fixed-price monthly "Unlimited Token Plan" for agent workflows, vendor-reported at $15.99/month (50M high-speed tokens), $59.99 (200M) and $159.99 (500M). Beyond the high-speed allowance, API access continues at reduced request rates, so it suits recurring, cost-predictable agent workloads rather than bursty per-token use.

## Tarka
- URL: https://tarkahq.com/
- Shared by: ROman (25 Dec)
- Categories: providers
- Brief: Tarka is an agent cloud combining OpenAI-compatible model inference with hosted agents, sandboxes, storage and databases under one account and bill; its Unlimited seat gives one person or verified agent host fixed-price DeepSeek V4.1 Flash access (vendor-reported ₹949/month in India, $10/month in the US) with 5 concurrent requests, rising to 20 when capacity allows. A `tarka addto` CLI wires the seat key into OpenCode, Pi or Oh My Pi.

## RouterPlus
- URL: https://routerplus.com/
- Shared by: ROman (26 Dec)
- Categories: providers
- Brief: RouterPlus is an LLM gateway and inference marketplace — one API key and prepaid balance across closed and open-weight models from many providers over OpenAI- and Anthropic-compatible APIs, with routing scored on your own evals and production traffic rather than global benchmarks. It also sells fixed-price DeepSeek Pass plans (vendor-reported $5/$10/$50 a month for $125/$260/$1,500 of DeepSeek V4.1 Flash usage, no 5-hour or weekly limit) and bring-your-own-key routing where your provider bills you directly.

## Beam
- URL: https://beam.cloud/
- Shared by: ROman (27 Dec)
- Categories: providers
- Brief: Beam is a cloud for agents and models that rents sandboxes, persistent Linux VMs and GPUs on demand, billed only while they run. Sandboxes start in about half a second (vendor-reported), VMs come with SSH, Docker and a desktop, and GPUs serve inference and batch jobs serverlessly or as whole machines, with a CLI and MCP server for agent-driven operation.

## Gonka24
- URL: https://gonka24.com/
- Shared by: thelaggingway (31 Dec)
- Categories: providers
- Brief: Gonka24 sells OpenAI-compatible inference API access to open-weight models (Kimi K2.6, MiniMax M2.7, DeepSeek V4 Flash, GLM-5.3 Flash at listing time) through the Gonka decentralized inference network, with one API key, usage/billing visibility and per-1M-token pricing on the homepage. It starts with $1 in free credits after email and human verification, with no credit card required to start.

## Prism Inference
- URL: https://prisminference.com/pricing
- Shared by: thelaggingway (25 Sep)
- Categories: providers
- Brief: Pay-as-you-go inference with no minimums across serverless, elastic, private and dedicated endpoints, plus batch. Lists per-model rates (GLM-5.3 $1.40/$4.40, Kimi K3 $3/$15 per 1M tokens) and states strict zero data retention — inputs and outputs are never used for training.

## InferHub
- URL: https://inferhub.dev/pricing
- Shared by: one_phantomic (21 Sep)
- Categories: providers
- Brief: Proxy service that pools AI subscriptions into one API. Shared as "a rly interesting proxy" with per-plan pricing on its site.

## AIHubMix
- URL: https://aihubmix.com/
- Shared by: one_phantomic (20 Sep)
- Categories: providers
- Brief: Multi-model API with per-model pricing, including a GLM 5.3 coding endpoint. Shared via its GLM 5.3 API pricing page.

## Surplus Intelligence
- URL: https://www.surplusintelligence.ai/
- Shared by: Felix (17 Sep)
- Categories: providers
- Brief: OpenAI-compatible inference marketplace that routes each request to the cheapest current offer. Vendor claims ~38% savings via routing; pricing and retention terms weren't independently verified.

## Kitani
- URL: https://kitani.ai/
- Shared by: rah (15 Sep)
- Categories: providers
- Brief: Open inference on independent hardware with a prepaid USD balance — the max request cost is reserved, then settled on completion. API is OpenAI-compatible at api.kitani.ai/v1.

## Pareto Inference
- URL: https://paretoinference.com/
- Shared by: Rykuuun (14 Sep)
- Categories: providers
- Brief: Pay-per-token inference running on Pareto's own GPUs, including GLM 5.3 Flash. Shared via its pricing page.

## BytePlus ModelArk
- URL: https://www.byteplus.com/en/activity/codingplan
- Shared by: Rykuuun (14 Sep)
- Categories: providers
- Brief: BytePlus's Coding Plan for Claude Code, Cursor, Cline, Kilo Code, Roo Code and OpenCode, covering models like Dola-Seed-2.0-pro, GLM-5.1 and DeepSeek V4. Exact plan prices weren't visible on the promo page.

## Parasail
- URL: https://parasail.io/
- Shared by: tom (App) (13 Sep)
- Categories: providers
- Brief: Inference provider whose homepage FAQ states explicit zero data retention alongside SLA terms. Surfaced in #providers via a comparisons board post.

## Inceptron
- URL: https://inceptron.io/
- Shared by: tom (App) (13 Sep)
- Categories: providers
- Brief: Inference provider with ISO 27001 certification, GDPR compliance and EU residency. No zero-retention statement was found on its site.

## Subconscious
- URL: https://www.subconscious.dev/pricing
- Shared by: Tom (13 Sep)
- Categories: providers
- Brief: An inference platform built for long-running coding agents, using runtime context compression to cut token bills on extended agentic traces; it drops into Claude Code, Codex, OpenCode, or any OpenAI-compatible harness, and can also be deployed inside your own cloud. Plans sell as daily token allocations with no per-seat pricing — Base at $100/month for 60M tokens/day, Pro at $500/month for 300M/day, Heavy at $2,000/month for 1.2B/day — plus per-token overflow billing. Its savings and performance claims (2× faster task completion, up to 80% cost reduction) are vendor-reported and not independently verified.

## FEIHOA
- URL: https://feihoa.com/
- Shared by: Tom (13 Sep)
- Categories: providers
- Brief: Unlimited AI plans from €6. States prompts and outputs are not used for training, though it may retain data briefly for security, abuse prevention and legal reasons.

## Crof
- URL: https://crof.ai/
- Shared by: tom (App) (13 Sep)
- Categories: providers
- Brief: Inference provider at crof.ai; public evidence is thin (snippet-based). Third-party substitution allegations seen during research are unverified and not repeated here.

## OpenCode Go
- URL: https://opencode.ai/go
- Shared by: UT (10 Sep)
- Categories: providers
- Brief: OpenCode's own $10/month subscription bringing its agentic coding experience to OpenCode or any agent, with generous per-model request limits on a curated open-source lineup (Kimi K2.7 Code, MiniMax M3, GLM-5.3-Flash, DeepSeek V4.1 Flash, and others) — limits shown as estimated requests per 5-hour window, with optional top-up credits. Free rotating models appear on a limited-time basis; cancel any time. Usage limits are vendor-stated estimates, and the free rotating models are time-limited.

## SingularityAPI
- URL: https://singularityapi.dev/
- Shared by: uur (10 Sep)
- Categories: providers
- Brief: A unified AI gateway routing to DeepSeek, Kimi, GLM, and 300+ models through one endpoint, with smart routing by cost, speed, quality, or availability, built-in failover, and usage analytics; it also sells reserved GPU-lane capacity from $0.20/hr for dedicated inference and is currently offering 100% bonus credits on recharges up to $1,000. A forwarded announcement noted DeepSeek-V4.1-Flash going live on the platform. The homepage publishes no per-token price list, and the bonus-credit promo terms are vendor-published.

## Token Harbor
- URL: https://tokenharbor.ai/pricing
- Shared by: thelaggingway (8 Sep)
- Categories: providers
- Brief: A pass-based inference API: a free tier with a rotating model allowance, an Agent Pass at $1.99/month ($10 included usage, for always-on agent scripts), an Office Pass at $9.99/month ($35 usage), and a Frontier Pass at $99/month ($180 usage) — each tier unlocking progressively heavier models, with boosted models billing at reduced rates. 'Included usage' is measured at the site's own published per-token prices rather than as a cash wallet balance, so the effective deal is vendor-reported and not independently verified.

## StreamLake
- URL: https://www.streamlake.ai/
- Shared by: tom (App) (7 Sep)
- Categories: providers
- Brief: Kuaishou's AI cloud / model-as-a-service platform with API and SDK integration for online inference. Holds ISO 27001/27017/42001 and MLPS Level 3; no explicit zero-retention statement found.

## CoreWeave
- URL: https://www.coreweave.com/
- Shared by: tom (App) (7 Sep)
- Categories: providers
- Brief: GPU cloud infrastructure company offering serverless inference APIs, dedicated endpoints and GPU clusters. Infrastructure rather than a retail model API.

## GMI Cloud
- URL: https://gmicloud.ai/
- Shared by: tom (App) (7 Sep)
- Categories: providers
- Brief: GPU cloud with serverless inference APIs and dedicated endpoints; lists H100 at $2/GPU-hour and H200 at $2.60/GPU-hour.

## Venice
- URL: https://venice.ai/
- Shared by: tom (App) (7 Sep)
- Categories: providers
- Brief: Private AI chat and API with free entry and paid tiers (Pro $18/mo). Its API carries a zero-data-retention promise.

## Relace
- URL: https://www.relace.ai/
- Shared by: tom (App) (7 Sep)
- Categories: providers
- Brief: Coding-focused API (Instant Apply model, code retrieval, embeddings, reranking) rather than general LLM inference. Available via Continue.dev, with a self-host/VPC option.

## AntSeed
- URL: https://antseed.com/
- Shared by: Tom (6 Sep)
- Categories: providers
- Brief: Open market for AI inference with no account or email required and optional TEE-backed providers. That design is not the same as a universal zero-retention promise.

## Inco
- URL: https://inco.ai/
- Shared by: Tom (4 Sep)
- Categories: providers
- Brief: Inference company from the Inco (confidential-computing) team, branding itself 'inference, reimagined for the agentic era.' It open-sourced Splash, a local inference engine claiming 144 tokens/s on an M5 Max with Qwen3.8-27B (integrated into LM Studio), and its earlier DFlash speculative-decoding tech was adopted by SGLang, vLLM, TensorRT-LLM, llama.cpp, plus Meta, NVIDIA, and Xiaomi. The 144 tokens/s figure is a peak vendor-demonstration value, not an independently verified benchmark; the public site is still sparse with no visible pricing or hosted-API details.

## Kenari
- URL: https://kenari.id/
- Shared by: ROman (3 Sep)
- Categories: providers
- Brief: An Indonesian AI cloud and gateway: one API key and one Rupiah wallet behind an OpenAI-compatible endpoint, with per-token prices quoted in Rupiah (e.g. DeepSeek V4 Flash at Rp 2,750 input / Rp 5,500 output per 1M tokens, GLM-5.3-Flash at Rp 2,000/Rp 6,000), top-ups from Rp 1,000, free models, and free BYOK routing through its dashboard. Also bundles one-click app hosting ('Pods' — n8n, OpenClaw, a WhatsApp gateway) and monthly plans from Rp 49rb.

## InferenceSaver
- URL: https://www.inferencesaver.com/en
- Shared by: Rykuuun (3 Sep)
- Categories: providers
- Brief: Unified API and SDK routing requests across 1,000+ models from many providers with automatic fallbacks, best-price optimization, and a real-time observability dashboard. Markets itself as one API for every AI model, advertising per-model 'up to 70% off' rates and 40–80% savings on inference spend. The savings and discount figures are vendor marketing, not independently verified.

## Nube
- URL: https://nube.sh/
- Shared by: baanish (30 Aug)
- Categories: providers
- Brief: Inference API with published per-token pricing. States explicit zero data retention with an upstream no-training clause.

## Cline Pass
- URL: https://cline.bot/
- Shared by: linker (30 Aug)
- Categories: providers
- Brief: Subscription for Cline's coding agent at $9.99/mo, positioned as 2–5x the quota versus direct API spend. The "5x cheaper than API" phrasing seen in chatter is not verified.

## Nebius Token Factory
- URL: https://tokenfactory.nebius.com/
- Shared by: ajthemacboy (30 Aug)
- Categories: providers
- Brief: Nebius's pay-per-token hosted inference for open text/vision models (~23 models incl. DeepSeek, Llama, Qwen). New accounts get trial credit; uses separate v1 API credentials.

## Coral Bricks
- URL: https://www.coralbricks.ai/
- Shared by: scarywood75 (29 Aug)
- Categories: providers
- Brief: High-throughput inference aimed at agents. A forwarded promo code (SUPERINT) covered GLM 5.2 and Kimi K3.

## Fast Inference
- URL: https://fast.inference.net/pricing
- Shared by: baanish (27 Aug)
- Categories: providers
- Brief: Gateway for AI models and coding agents with provider failover. $9/mo gives $10 gateway credit, $49/mo gives $60, then pay-as-you-go at direct rates.

## Entrim
- URL: https://entrim.ai/
- Shared by: Tom (25 Aug)
- Categories: providers
- Brief: $10 in credits plus pay-as-you-go inference. Processes prompts and outputs in RAM only and does not train on them.

## Merge Gateway
- URL: https://merge.dev/
- Shared by: 0xSaiya (24 Aug)
- Categories: providers
- Brief: Multi-provider gateway. A Discord-shared "75% off DeepSeek V4 Flash through September 30" promo was not corroborated on its site.

## sference
- URL: https://sference.com/
- Shared by: scarywood75 (21 Aug)
- Categories: providers
- Brief: Managed inference for open models on European GPUs. Public evidence is snippet-based; details unverified.

## Unifically
- URL: https://unifically.com/
- Shared by: scarywood75 (21 Aug)
- Categories: providers
- Brief: Pay-per-use multi-model API (no subscription) with a $0.20 free balance and per-generation pricing, e.g. $0.03 per image. The sharer called it "sus" — treat vendor claims cautiously.

## Reflex
- URL: https://spark.reflex.inc/
- Shared by: Alp (21 Aug)
- Categories: providers
- Brief: Post-trained Kimi K3 served with 6x context at a claimed 490 tokens/sec. Performance claims come from the provider's own page.

## OpenModels
- URL: https://openmodels.market/plans
- Shared by: Rykuuun (20 Aug)
- Categories: providers
- Brief: Credit-subscription marketplace spanning 333 models, 100+ live routes, and 24+ providers: plans from $5/mo ($6 credits) to $99/mo ($110 credits), with credits that never expire and roll over. Every plan unlocks every model route; usage is billed per token based on the selected provider route, and one-time top-ups accept USDC.

## OpenRouter
- URL: https://openrouter.ai/
- Shared by: scarywood75 (19 Aug)
- Categories: providers
- Brief: Multi-provider model gateway charging a 5.5% fee, with 50 free requests/day. Shared via its GLM 5.3 provider/pricing page.

## TensorX
- URL: https://tensorx.ai/pricing/
- Shared by: Alp (19 Aug)
- Categories: providers
- Brief: EU-hosted pay-as-you-go inference whose pricing page states verbatim: "all inference is zero data retention."

## AI Router
- URL: https://airouter.ch/
- Shared by: thelaggingway (18 Aug)
- Categories: providers
- Brief: Swiss-hosted inference API ("All of AI. One API. Made in Switzerland") with GDPR compliance and data hosted in Switzerland. Flat CHF 39/mo unlimited under a fair-use policy; OpenAI-compatible at api.airouter.ch/v1.

## B.AI
- URL: https://b.ai/
- Shared by: Tom (18 Aug)
- Categories: providers
- Brief: Unified LLM API at api.b.ai/v1 where one key speaks three protocols — OpenAI Chat Completions, OpenAI Responses, and Anthropic Messages — with docs at docs.b.ai. It gained traction for generous free models (DeepSeek-V4-Flash, Tencent HY3, MiMo-V2.5, GLM-5.3-Flash), though its promotions page moved free offers to limited-time 10%-of-reference discounts on 16 Sep 2026, leaving only a 300,000-credit (~$0.30, 30-day) referral gift; login is via Web3 wallet or Google. Homepage details are unverified beyond third-party reviews from mid-Sep 2026, so confirm current pricing on the site itself.

## OrcaRouter
- URL: https://www.orcarouter.ai/
- Shared by: simply soy (18 Aug)
- Categories: providers
- Brief: Zero-markup BYOK router with an open-source self-hostable Lite (MIT); the hosted plan includes free credits. Pass-through per-token pricing, e.g. DeepSeek V4 Flash $0.15/$0.29 per 1M in/out.

## OpenFerence
- URL: https://openference.ai/
- Shared by: Tom (17 Aug)
- Categories: providers
- Brief: Inference API at openference.ai; public evidence is snippet-based only. A Discord claim that its GLM 5.2 "is not even real" is unverified.

## wafer
- URL: https://wafer.ai/
- Shared by: baanish (16 Aug)
- Categories: providers
- Brief: Inference provider, with DeepSeek V4 Flash mentioned on it in later chatter. Surfaced via an X post from @wafer_ai.

## Fireworks AI
- URL: https://fireworks.ai/
- Shared by: baanish (16 Aug)
- Categories: providers
- Brief: Serverless inference from $0.10/1M tokens (under 4B params), $1 free starter credit, 50% off batch. 100–400+ open models with an OpenAI-compatible API, FireAttention engine, LoRA/RFT fine-tuning and dedicated GPUs.

## RunInfra
- URL: https://runinfra.ai/
- Shared by: Aditya Borkar (16 Aug)
- Categories: providers
- Brief: Inference provider; its DeepSeek V4 Flash $0.13/M input price was corroborated. A "1.8¢/M blended" figure seen in chatter is not a list price.

## GripHubRouter
- URL: https://griphubrouter.com/
- Shared by: Febryan (14 Aug)
- Categories: providers
- Brief: A pay-as-you-go multi-model router aimed at Indonesian developers: 47 models from 12 vendors behind one OpenAI-compatible endpoint, with credits at Rp 300 each, top-ups from Rp 15,000 via QRIS, and no subscription or foreign card required. A one-click installer wires it into VS Code, Claude Code, OpenCode, GitHub Copilot, and Hermes Agent, and a live status widget shows gateway response times.

## Melious
- URL: https://melious.ai/
- Shared by: Sewer56 (14 Aug)
- Categories: providers
- Brief: EU-hosted pay-as-you-go inference; the sharer cited ~240 tok/s on DeepSeek V4 Flash. States it does not train on user data.

## SiliconFlow
- URL: https://www.siliconflow.com/
- Shared by: thelaggingway (14 Aug)
- Categories: providers
- Brief: One OpenAI-compatible API for open and commercial LLMs with serverless pay-as-you-go and dedicated endpoints. Homepage claim: "No data stored, ever."

## CheaperInference
- URL: https://cheaperinference.com/
- Shared by: 0xSaiya (14 Aug)
- Categories: providers
- Brief: Pay-as-you-go inference with published example rates. Prompt and response bodies are not logged, with zero data retention on supported routes.

## Novita
- URL: https://novita.ai/
- Shared by: kenn (13 Aug)
- Categories: providers
- Brief: AI-native cloud combining serverless model APIs (200+ models through one API, billed per token) with dedicated private endpoints, secure isolated agent sandboxes, and GPU cloud (on-demand instances, serverless GPU, bare metal). One platform for the full AI stack — model APIs, GPUs, and agent runtimes — backed by testimonials from Hugging Face, Kilo Code, and Fish Audio. Its 'up to 50% less than major cloud providers' claim is vendor-reported and not independently verified.

## Command Code
- URL: https://commandcode.ai/docs/plans/goat
- Shared by: Alp (13 Aug)
- Categories: providers
- Brief: GOAT plan — $10/mo for $70 in credits (limits $14/5h, $35/week, $70/month) across 30+ open and closed models. No zero-retention statement found.

## DeepSeek
- URL: https://api-docs.deepseek.com/quick_start/pricing
- Shared by: Sewer56 (13 Aug)
- Categories: providers
- Brief: DeepSeek's official API pricing: pay-as-you-go with 50% off-peak discounts (Flash $0.15/$0.60, Pro $0.66/$1.98 per 1M in/out on cache miss; peak is 2x). The $0.13/$0.30 figures seen in Discord are stale.

## YOLO Auto
- URL: https://yolo-auto.com/
- Shared by: Rykuuun (12 Aug)
- Categories: providers
- Brief: Unlimited-token API plans, currently $19/$39 — the Discord-era $6/mo claim is superseded. Shared as an unlimited Qwen3.6-35B API.

## Claudin.io
- URL: https://claudin.io/
- Shared by: Rykuuun (12 Aug)
- Categories: providers
- Brief: Credit-based subscription for coding agents: plans run $19/mo (3,000 credits) to $399/mo (72,000 credits), a typical request on their tuned Claudinio model costs about one credit, and there is no hourly cap — a hot month is fixed with a top-up instead of waiting for a clock. Catalogue models (DeepSeek V4.1 Flash, GLM-5.3, Kimi K3, Claude Opus, GPT-6, Gemini, Grok) cost a fixed 2×–36× multiple of a credit, and one API key plugs into Claude Code, Cursor, Cline, and other OpenAI/Anthropic-compatible clients.

## regolo.ai
- URL: https://regolo.ai/pricing/
- Shared by: Rykuuun (12 Aug)
- Categories: providers
- Brief: European inference platform with EUR per-token pay-as-you-go (e.g. Llama-3.3-70B €0.60/€2.70 per 1M in/out) and 70% off the first 3 months. Marketing claim: "Zero data retention on European green infrastructure."

## Arli AI
- URL: https://arliai.com/
- Shared by: Rykuuun (12 Aug)
- Categories: providers
- Brief: Inference API with unlimited-request plans and an explicit zero-logging statement. The sharer noted it seemed new and unstable.

## Hetzner
- URL: https://inference.hetzner.com/api/v1
- Shared by: baanish (11 Aug)
- Categories: providers
- Brief: Hetzner's free experimental open-weight LLM inference API (announced July 2026), EU-hosted. Roughly 4M input / 100k output tokens per 60s per key, no SLA — not for production.

## Synthetic
- URL: https://synthetic.new/
- Shared by: baanish (8 Aug)
- Categories: providers
- Brief: $30/month subscription (or usage-based billing) for running LLMs privately, usable in its own app or any OpenAI-compatible tool (Roo, Cline, Octofriend). It also built Synbad, an open-source evaluation suite sourced from real coding-agent bugs, and positions itself as coding-agent-optimized inference. Synbad's '100% vs as low as 66%' pass-rate comparison is vendor marketing, not independently verified.

## Aster
- URL: https://asterlab.ai/
- Shared by: scarywood75 (7 Aug)
- Categories: providers
- Brief: OpenAI-compatible inference with free, Pro and Max tiers. States zero data retention on the free tier; Pro around $20 for $30 in tokens.

## Featherless
- URL: https://featherless.ai/
- Shared by: whaaaat (7 Aug)
- Categories: providers
- Brief: A serverless inference platform for open-weight models with a catalog of 40,000+ models on a single OpenAI-compatible API — headlined by a flat-rate Chat plan at $25/month with unlimited tokens. Also offers a usage-based Developer tier ($50/month in credits, per-token, with rollover) and custom dedicated-GPU Business plans; the company raised a $20M Series A in December 2025. The flat-rate Chat plan is for interactive human-driven use only — not for automation, reselling, app/API traffic, or benchmarking, and the site says misuse may lead to cancellation without refund.

## Meituan LongCat
- URL: https://longcat.ai/
- Shared by: asx (3 Aug)
- Categories: providers
- Brief: Meituan's LongCat with Token Packs — 50M tokens for $4.90 (promotion corroborated). Surfaced via an X post.

## DeepInfra
- URL: https://deepinfra.com/
- Shared by: Alp (2 Aug)
- Categories: providers
- Brief: Pay-as-you-go inference across 100+ models with explicit zero data retention. Example: GLM-5.3 Flash $0.075/$0.25 per 1M.

## CheapestInference
- URL: https://cheapestinference.com/
- Shared by: tushii (31 Jul)
- Categories: providers
- Brief: Flat-rate unlimited time-block subscriptions — Core pool from $22/mo per 8-hour daily block, Frontier $71/mo, Flagship $199/mo. Prompts and completions are processed in memory and discarded, never used for training.

## OpenAI API pricing
- URL: https://platform.openai.com/docs/pricing
- Shared by: simply soy (31 Jul)
- Categories: providers
- Brief: OpenAI's official per-1M-token pricing page (e.g. gpt-6-luna $0.10 in / $0.50 out short-context). Useful as the first-party reference behind third-party price comparisons.

## Zro
- URL: https://zro.moonmath.ai/pricing
- Shared by: Tom (30 Jul)
- Categories: providers
- Brief: $20/mo including $60 of inference spend, OpenAI/Anthropic-compatible. Explicit zero request retention — prompts and completions are never used for training, evaluation or analytics.

## InferX
- URL: https://inferx.net/models
- Shared by: thelaggingway (30 Jul)
- Categories: providers
- Brief: Pay-as-you-go inference across 200+ production-ready models you can deploy with one click from its console. 'Ready now' endpoints publish per-token input/output/cached-input pricing, with promotional models showing the original rate crossed out beside the active InferX price — the catalog explicitly marks unpublished fields as missing rather than estimating them.

## xKiro
- URL: https://xkiro.com/
- Shared by: thelaggingway (30 Jul)
- Categories: providers
- Brief: Unified gateway — free tier with 40+ free models and 5M tokens/day (no card), pay-as-you-go about 35% below official prices on select models. 90+ models across 16 providers on one API key.

## StepFun
- URL: https://platform.stepfun.ai/
- Shared by: thelaggingway (29 Jul)
- Categories: providers
- Brief: StepFun's open platform with a usage-billed API (api.stepfun.ai/v1) and a 15-day trial needing no card. Serves Step 5 Preview and StepAudio 3.

## Phoenix Grove
- URL: https://pgsgrove.com/
- Shared by: thelaggingway (29 Jul)
- Categories: providers
- Brief: A privacy-first AI company selling a Coding Plan with 'near-endless messaging' for agents and coding tools on one API key, running open models including GLM 5.2, MiniMax M3, and Kimi K2.6, with per-token access from $5 and the first month free. It frames itself around data sovereignty and an 'altruistic AI' charter, and also sells a $3.95/month memory-migration tool (Memory Forge) and an AI workspace subscription. 'Near-endless messaging' is marketing language with no published allowance numbers — actual limits are unverified.

## Neuralwatt
- URL: https://portal.neuralwatt.com/
- Shared by: Blessed Piss Enjoyer (28 Jul)
- Categories: providers
- Brief: $10/kWh pay-as-you-go (or per-token), $1 free credit after adding a payment method; monthly plans $20–$200. Hosted multi-model OpenAI-compatible API plus on-prem deployment; 14 models.

## Chutes
- URL: https://chutes.ai/
- Shared by: thelaggingway (28 Jul)
- Categories: providers
- Brief: Decentralized, open-source serverless compute platform in the Bittensor ecosystem, aiming to serve new SOTA open-source models 'minutes after release' across text, image, video, speech, and music. Pay-as-you-go billed per token consumed with a live cost estimator, plus TEE/secure compute and a Chutes Chat consumer app. Throughput claims are vendor-reported and not independently verified.

## Telnyx
- URL: https://telnyx.com/pricing/inference-api
- Shared by: thelaggingway (28 Jul)
- Categories: providers
- Brief: Inference API with published per-token pricing — Kimi K3 at $2.70/M input, $0.27/M cached input, $13.50/M output. The sharer noted they're open to negotiating volume pricing.

## Charm Hyper
- URL: https://hyper.charm.land/
- Shared by: Alp (27 Jul)
- Categories: providers
- Brief: Charm's coding-optimized inference for its Crush agent community: a free tier with 100 Hypercredits per month, a $20/month subscription with 250 Hypercredits refreshing daily, and prepaid bundles ($5–$20) that never expire — one Hypercredit currently maps to 5¢ of token spend. It ships with team governance features (master/sub keys, per-model and per-user usage reports) and advertises zero data retention with GDPR compliance. The zero-data-retention and GDPR claims are vendor-stated and not independently audited or verified.

## Zyloo
- URL: https://zyloo.io/subscription
- Shared by: thelaggingway (27 Jul)
- Categories: providers
- Brief: Tiered subscriptions selling 'unlimited' access to named models: LITE at $4.22/week and LITE+ at $12.89/month (Gemini 3/2.5 previews, GPT-4.1, GPT-4o), up to ULTIMATE at $899/month (Claude Opus 4.7/4.8, GPT-5.5/5.6, Claude Sonnet 5, GPT-5.6-Sol). Card payments auto-renew via Stripe with a cancel-anytime portal; crypto, WeChat Pay, Alipay and UPI buy a single non-renewing period. The PRO+ ($199/mo) and ULTRA ($599/mo) tiers were sold out at research time, and the site publishes no fair-use or rate-limit policy behind the 'Unlimited' label.

## Moonshot platform docs
- URL: https://platform.kimi.ai/docs
- Shared by: Manar (27 Jul)
- Categories: providers
- Brief: Moonshot AI's platform documentation for the Kimi model family. Shared originally via a Kimi-K3 Hugging Face link.

## Verboo Code
- URL: https://verboo.ai/
- Shared by: thelaggingway (25 Jul)
- Categories: providers
- Brief: Free trial, then unlimited-token subscriptions from Junior $24/mo to Ultra $269/mo, plus a usage API from $0.12/1M input tokens. Coding agent plus OpenAI-compatible API on Brazilian servers; states it does not train on or review code and calls.

## Makora
- URL: https://www.makora.com/
- Shared by: 0xSaiya (25 Jul)
- Categories: providers
- Brief: Inference provider and optimization service — Starter $20/mo and Developer $200/mo (both shown sold out), with private model serving and on-prem options. Starter covers unlimited models under 40B parameters.
