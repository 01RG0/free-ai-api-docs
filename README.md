# AI_API_DIRECTORY_2026
version: 2026-04
scope: free_and_trial_ai_apis
total_providers: 75+
last_updated: 2026-04-29
format: structured_markdown_for_llm_consumption

---

## SCHEMA_LEGEND

```
provider_id        : unique snake_case identifier
display_name       : official provider name
tier               : S | A | B | C | D  (S=best, D=lowest)
type               : chat | code | vision | audio | embeddings | image_gen | multi
free_type          : permanent | trial_credits | community | anonymous
signup_required    : true | false
cc_required        : true | false
api_key_required   : true | false
friction_score     : 1-5  (1=no signup, 5=ID verification)
rpm                : requests per minute (null=unknown)
rpd                : requests per day (null=unknown)
tpm                : tokens per minute (null=unknown)
tpd                : tokens per day (null=unknown)
tokens_free_total  : total free token budget (null=unlimited or unknown)
context_window     : max tokens in context (null=unknown)
speed_tps          : approx output tokens/second (null=unknown)
speed_rank         : rank by speed among free providers
stability          : high | medium | low
data_privacy       : gdpr | us_only | unknown | no_policy
region             : US | EU | CN | GLOBAL | EDGE
```

---

## SECTION_1: PERMANENT_FREE_PROVIDERS

### provider: google_ai_studio
```yaml
provider_id: google_ai_studio
display_name: Google AI Studio (Gemini)
tier: S
type: [chat, vision, audio, embeddings, code, image_gen]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 15
rpd: 1000
tpm: 250000
tpd: null
tokens_free_total: unlimited
context_window: 1000000
speed_tps: 100
speed_rank: 6
stability: high
data_privacy: us_only
region: GLOBAL
```
**models_available:**
- gemini-2.0-flash (flagship free, best overall)
- gemini-2.0-flash-lite (faster, lighter)
- gemini-1.5-pro (1M context)
- gemini-1.5-flash
- text-embedding-004
- imagen-3 (image generation, limited)

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: true
- fine_tuning: false
- vision: true
- audio_input: true
- audio_output: false
- json_mode: true
- system_prompt: true

**strengths:**
- Largest free context window (1M tokens)
- Best free multimodal model
- Generous 1000 RPD
- Excellent documentation (ai.google.dev)
- Native function calling with complex schemas

**weaknesses:**
- Data used for Google model training (non-enterprise tier)
- US-only data residency
- Rate limits drop to 2 RPM on some models

**best_use_cases:**
- Long document analysis
- Multimodal pipelines
- Production pilots
- Agentic systems with function calling

**api_base_url:** https://generativelanguage.googleapis.com/v1beta
**docs_url:** https://ai.google.dev/gemini-api/docs
**console_url:** https://aistudio.google.com

---

### provider: groq
```yaml
provider_id: groq
display_name: Groq
tier: S
type: [chat, audio, code]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 30
rpd: 14400
tpm: 6000
tpd: null
tokens_free_total: unlimited
context_window: 131072
speed_tps: 500
speed_rank: 2
stability: high
data_privacy: us_only
region: US
```
**models_available:**
- llama-3.3-70b-versatile (best general, 32K ctx)
- llama-3.1-8b-instant (fastest, 128K ctx)
- llama3-70b-8192
- llama3-8b-8192
- mixtral-8x7b-32768 (deprecated but may be available)
- gemma2-9b-it
- llama-3.2-11b-vision-preview (vision)
- llama-3.2-90b-vision-preview (vision, higher quality)
- whisper-large-v3 (audio ASR)
- whisper-large-v3-turbo (faster ASR)
- distil-whisper-large-v3-en (English-only ASR)

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: true
- audio_input: true (Whisper models)
- audio_output: false
- json_mode: true
- system_prompt: true

**hardware:** LPU (Language Processing Unit) — custom Groq silicon
**strengths:**
- Fastest publicly available inference (~500 TPS)
- 14,400 requests/day free
- Best free Whisper ASR
- OpenAI-compatible API (drop-in replacement)
- Very low TTFT (time to first token)

**weaknesses:**
- No embeddings API
- Limited model selection vs OpenRouter
- 8K TPM limit on free tier

**best_use_cases:**
- Real-time chat bots
- Voice/speech applications
- Latency-sensitive applications
- High-volume free inference

**api_base_url:** https://api.groq.com/openai/v1
**docs_url:** https://console.groq.com/docs
**openai_compatible:** true

---

### provider: cerebras
```yaml
provider_id: cerebras
display_name: Cerebras Inference
tier: A
type: [chat, code]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 30
rpd: 14400
tpm: null
tpd: 1000000
tokens_free_total: unlimited
context_window: 128000
speed_tps: 2600
speed_rank: 1
stability: high
data_privacy: us_only
region: US
```
**models_available:**
- llama-3.3-70b (primary, best quality)
- llama3.1-8b (fastest option)
- llama-4-scout-17b-16e-instruct (newer, MoE)

**hardware:** Cerebras WSE-3 (Wafer Scale Engine) — world's largest AI chip
**speed_note:** 2,600 TPS is the world record for free LLM inference as of 2026

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: false
- audio_input: false
- json_mode: true
- system_prompt: true

**strengths:**
- Fastest LLM inference on the planet (free)
- 14,400 requests/day
- 1M tokens/day budget
- OpenAI-compatible API

**weaknesses:**
- No vision, audio, or embeddings
- Limited model selection
- Short context (8K on some models)

**best_use_cases:**
- Latency-critical applications
- Real-time summarization
- Chatbots requiring sub-second responses

**api_base_url:** https://api.cerebras.ai/v1
**docs_url:** https://inference-docs.cerebras.ai
**openai_compatible:** true

---

### provider: mistral_ai
```yaml
provider_id: mistral_ai
display_name: Mistral AI
tier: B
type: [chat, code, embeddings, vision]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 5
rpd: null
tpm: null
tpd: null
tokens_free_total: 1000000000
context_window: 256000
speed_tps: 80
speed_rank: 9
stability: high
data_privacy: gdpr
region: EU
```
**models_available:**
- mistral-large-latest (~123B, best quality)
- mistral-small-latest (~24B, fast)
- mistral-nemo-instruct-2407 (12B, multilingual)
- codestral-latest (code specialist)
- mistral-embed (embeddings)
- pixtral-large-latest (vision, 128K)
- pixtral-12b (vision, smaller)

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: true
- audio_input: false
- embeddings: true
- json_mode: true
- system_prompt: true

**strengths:**
- GDPR-compliant by default (EU-hosted)
- 1 billion tokens/month free budget
- 256K context window
- Strong code generation (Codestral)
- Only major EU-based enterprise-ready free API

**weaknesses:**
- Only ~5 RPM on free tier (very restrictive)
- Non-commercial use only on free tier
- No audio support

**best_use_cases:**
- EU-regulated applications
- Code generation (Codestral)
- Long-context document processing
- GDPR-sensitive workloads

**api_base_url:** https://api.mistral.ai/v1
**docs_url:** https://docs.mistral.ai
**openai_compatible:** true

---

### provider: nvidia_nim
```yaml
provider_id: nvidia_nim
display_name: NVIDIA NIM (build.nvidia.com)
tier: A
type: [chat, vision, embeddings, code]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 40
rpd: null
tpm: null
tpd: null
tokens_free_total: null
context_window: 262144
speed_tps: 200
speed_rank: 4
stability: high
data_privacy: us_only
region: US
```
**models_available (100+ total, key ones):**
- nvidia/nemotron-4-340b-instruct (340B)
- nvidia/nemotron-70b-instruct (70B, best free)
- meta/llama-3.3-70b-instruct
- meta/llama-3.1-405b-instruct
- meta/llama-4-scout-17b-16e-instruct
- google/gemma-3-27b-it
- mistralai/mistral-large-2-instruct
- microsoft/phi-4 (14B, efficient)
- qwen/qwen3-235b-a22b (MoE, very capable)
- nvidia/llama-3.2-nv-embedqa-1b-v2 (embeddings)
- deepseek-ai/deepseek-r1 (671B reasoning)

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: true
- audio_input: false
- embeddings: true
- json_mode: true
- system_prompt: true

**strengths:**
- No daily request cap (only RPM limit)
- 100+ models via single API
- Access to largest free models (340B, 405B)
- Enterprise-grade H100 GPU infrastructure
- 262K context window on some models

**weaknesses:**
- 40 RPM is moderate
- NVIDIA account required
- No audio modality

**best_use_cases:**
- High-quality production inference
- Large parameter model access
- Research requiring big models

**api_base_url:** https://integrate.api.nvidia.com/v1
**docs_url:** https://docs.api.nvidia.com
**console_url:** https://build.nvidia.com
**openai_compatible:** true

---

### provider: cloudflare_workers_ai
```yaml
provider_id: cloudflare_workers_ai
display_name: Cloudflare Workers AI
tier: A
type: [chat, vision, embeddings, image_gen]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 100
rpd: null
tpm: null
tpd: null
tokens_free_total: null
context_window: 10000000
speed_tps: 150
speed_rank: 5
stability: high
data_privacy: gdpr
region: EDGE
```
**free_tier_unit:** 10,000 "neurons" per day (proprietary compute unit)
**neuron_equivalents:** ~10K input tokens ≈ 1 neuron; varies by model

**models_available (key ones):**
- @cf/meta/llama-4-scout-17b-16e-instruct (10M context!)
- @cf/meta/llama-3.3-70b-instruct-fp8-fast
- @cf/meta/llama-3.1-8b-instruct
- @cf/google/gemma-3-12b-it
- @cf/qwen/qwq-32b (reasoning model)
- @cf/mistral/mistral-7b-instruct-v0.2
- @cf/microsoft/phi-2
- @hf/thebloke/llama-2-13b-chat-awq
- @cf/unum/uform-gen2-qwen-500m (vision)
- @cf/baai/bge-large-en-v1.5 (embeddings)
- @cf/stabilityai/stable-diffusion-xl-base-1.0 (image gen)
- @cf/bytedance/stable-diffusion-xl-lightning (fast image gen)

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: true
- audio_input: false
- embeddings: true
- image_generation: true
- json_mode: true
- system_prompt: true

**strengths:**
- Unique edge-distributed inference (low global latency)
- 10M token context via Llama 4 Scout
- Free image generation
- GDPR compliant (EU data routing available)
- Integrates with Cloudflare ecosystem (Workers, Pages, D1)

**weaknesses:**
- "Neurons" unit is opaque — hard to predict costs
- Not purely OpenAI-compatible (different model IDs)
- Limited to Cloudflare's curated model list

**best_use_cases:**
- Edge AI applications
- Cloudflare Workers integrations
- Ultra-long context (10M) tasks
- Global low-latency inference

**api_base_url:** https://api.cloudflare.com/client/v4/accounts/{account_id}/ai/run/
**docs_url:** https://developers.cloudflare.com/workers-ai/

---

### provider: openrouter
```yaml
provider_id: openrouter
display_name: OpenRouter
tier: S
type: [chat, vision, code, embeddings]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 20
rpd: 500
tpm: null
tpd: null
tokens_free_total: null
context_window: 262144
speed_tps: null
speed_rank: null
stability: high
data_privacy: us_only
region: GLOBAL
```
**free_models_available (25+ as of 2026):**
- google/gemini-2.0-flash-exp:free
- meta-llama/llama-3.3-70b-instruct:free
- meta-llama/llama-3.1-8b-instruct:free
- deepseek/deepseek-r1:free
- deepseek/deepseek-chat:free
- qwen/qwen3-235b-a22b:free
- qwen/qwen2.5-vl-72b-instruct:free (vision)
- nvidia/llama-3.1-nemotron-70b-instruct:free
- mistralai/mistral-7b-instruct:free
- google/gemma-3-27b-it:free
- microsoft/phi-4:free
- openchat/openchat-7b:free
- huggingfaceh4/zephyr-7b-beta:free
- nousresearch/hermes-3-llama-3.1-405b:free

**note:** Free models on OpenRouter append `:free` suffix to model ID.
**note:** Model availability on free tier changes frequently — verify at openrouter.ai/models?q=free

**capabilities:**
- function_calling: true (model-dependent)
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: true (model-dependent)
- audio_input: false
- embeddings: false (not routed)
- json_mode: true
- system_prompt: true

**strengths:**
- Single API key for 25+ free models
- Best model diversity on free tier
- Access to DeepSeek R1 free
- OpenAI-compatible SDK drop-in
- Useful for A/B testing models

**weaknesses:**
- Only 20 RPM and ~500 RPD on free tier
- Proxied — adds latency
- Free models may have context degraded

**best_use_cases:**
- Model experimentation
- Comparing multiple LLMs
- Prototyping before committing to a provider

**api_base_url:** https://openrouter.ai/api/v1
**docs_url:** https://openrouter.ai/docs
**openai_compatible:** true

---

### provider: hugging_face_inference
```yaml
provider_id: hugging_face_inference
display_name: Hugging Face Inference API (Serverless)
tier: B
type: [chat, vision, audio, embeddings, image_gen, code]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 10
rpd: 1000
tpm: null
tpd: null
tokens_free_total: null
context_window: null
speed_tps: 30
speed_rank: 10
stability: medium
data_privacy: us_only
region: US
```
**models_available:** Thousands — any model on Hub with Inference API support
**key_free_models:**
- meta-llama/Llama-3.3-70B-Instruct
- mistralai/Mistral-7B-Instruct-v0.3
- HuggingFaceH4/zephyr-7b-beta
- google/flan-t5-xxl
- openai/whisper-large-v3 (audio)
- sentence-transformers/all-MiniLM-L6-v2 (embeddings)
- stabilityai/stable-diffusion-xl-base-1.0 (images)
- black-forest-labs/FLUX.1-dev (images, premium)

**capabilities:**
- function_calling: false (most models)
- streaming: true
- batch_api: false
- fine_tuning: true (separate service)
- vision: true
- audio_input: true
- embeddings: true
- image_generation: true
- json_mode: false

**strengths:**
- Widest model selection of any provider
- All modalities in one API
- Fine-tuning pipeline available
- Open-source model hub

**weaknesses:**
- Cold starts (models sleep after inactivity)
- Slow inference (~30 TPS)
- Only 1000 req/day free
- Model-dependent feature support

**best_use_cases:**
- Prototyping with niche/specialized models
- Research (any open model available)
- Embeddings and classification tasks

**api_base_url:** https://api-inference.huggingface.co/models/
**docs_url:** https://huggingface.co/docs/api-inference
**note:** Also offers Inference Endpoints (paid, dedicated) and Spaces (gradio apps)

---

### provider: github_models
```yaml
provider_id: github_models
display_name: GitHub Models
tier: B
type: [chat, code, vision]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: 10
rpd: 150
tpm: null
tpd: null
tokens_free_total: null
context_window: 1000000
speed_tps: null
speed_rank: null
stability: high
data_privacy: us_only
region: US
```
**models_available (key ones):**
- gpt-4.1 (OpenAI, 1M context)
- o3 (OpenAI reasoning)
- o4-mini (OpenAI fast reasoning)
- gpt-4o (OpenAI multimodal)
- gpt-4o-mini
- claude-3.5-sonnet (Anthropic)
- claude-3.5-haiku (Anthropic)
- meta-llama/Llama-3.3-70B-Instruct
- deepseek/DeepSeek-R1
- mistral-large-2411
- phi-4 (Microsoft)
- Cohere Command R+

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: false
- fine_tuning: false
- vision: true
- audio_input: false
- embeddings: false
- json_mode: true
- system_prompt: true

**strengths:**
- Access to GPT-4.1, o3, o4-mini — normally paid
- Access to Claude 3.5 Sonnet for free
- 1M token context on GPT-4.1
- Developer-focused, GitHub ecosystem
- OpenAI-compatible API

**weaknesses:**
- Only 150 RPD — very restrictive
- Requires GitHub account
- No embeddings
- Low RPM (~10)

**best_use_cases:**
- Developer tooling and IDE integrations
- Accessing OpenAI/Anthropic models for free
- Comparing frontier models

**api_base_url:** https://models.inference.ai.azure.com
**docs_url:** https://docs.github.com/en/github-models
**openai_compatible:** true

---

### provider: cohere
```yaml
provider_id: cohere
display_name: Cohere
tier: B
type: [chat, embeddings, code]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: null
rpd: null
tpm: null
tpd: null
tokens_free_total: null
monthly_request_limit: 1000
context_window: 256000
speed_tps: null
stability: high
data_privacy: us_only
region: US
```
**free_tier_restriction:** Non-commercial use only

**models_available:**
- command-r-plus (104B, best quality)
- command-r (35B, balanced)
- command-light (7B, fast)
- embed-english-v3.0 (embeddings)
- embed-multilingual-v3.0
- rerank-english-v3.0 (reranking)
- rerank-multilingual-v3.0

**capabilities:**
- function_calling: true
- streaming: true
- batch_api: true
- fine_tuning: true (paid)
- vision: false
- audio_input: false
- embeddings: true
- reranking: true
- json_mode: true
- system_prompt: true
- grounded_generation: true (with web search)
- rag_connectors: true

**strengths:**
- Best free embeddings API
- Reranking API (unique)
- 256K context
- RAG-optimized models
- Fine-tuning available

**weaknesses:**
- 1000 requests/month is very low
- Non-commercial restriction
- No vision modality

**best_use_cases:**
- RAG pipelines
- Semantic search / embeddings
- Enterprise NLP tasks

**api_base_url:** https://api.cohere.com/v1
**docs_url:** https://docs.cohere.com

---

### provider: pollinations_ai
```yaml
provider_id: pollinations_ai
display_name: Pollinations AI
tier: C
type: [chat, image_gen, audio]
free_type: anonymous
signup_required: false
cc_required: false
api_key_required: false
friction_score: 1
rpm: 4
rpd: null
tpm: null
tpd: null
tokens_free_total: null
context_window: null
speed_tps: 20
speed_rank: 11
stability: medium
data_privacy: no_policy
region: GLOBAL
```
**rate_limit_detail:** 1 request per 15 seconds (4 RPM)

**models_available:**
- openai (GPT-4o-mini via proxy)
- mistral (Mistral 7B)
- llama (Llama 3 70B)
- flux (FLUX.1 image gen — best free image model)
- flux-realism
- flux-anime
- flux-3d
- sdxl (Stable Diffusion XL)
- turbo (fast image gen)
- bark (text to audio)

**api_endpoints:**
- text: https://text.pollinations.ai/{prompt}
- text_post: https://text.pollinations.ai/ (POST, OpenAI format)
- image: https://image.pollinations.ai/prompt/{prompt}
- audio: https://audio.pollinations.ai/{prompt}

**capabilities:**
- function_calling: false
- streaming: false
- vision: false
- image_generation: true
- audio_output: true
- no_auth: true

**strengths:**
- Zero friction — no account, no key, no signup
- Free FLUX image generation (state-of-art quality)
- Can call via URL (GET request)
- Community-funded, no VC strings

**weaknesses:**
- 1 req/15 seconds — extremely slow rate
- No privacy guarantees
- Unstable (community-dependent funding)
- No function calling

**best_use_cases:**
- Hackathons
- Quick demos
- Free image generation
- No-account prototyping

---

### provider: llm7_io
```yaml
provider_id: llm7_io
display_name: LLM7.io
tier: C
type: [chat]
free_type: anonymous
signup_required: false
cc_required: false
api_key_required: false
friction_score: 1
rpm: 30
rpd: null
tpm: null
tpd: null
tokens_free_total: null
context_window: null
speed_tps: 40
speed_rank: 12
stability: low
data_privacy: no_policy
region: UNKNOWN
```
**warning:** Undocumented API. No official docs. No SLA. No data policy.
**discovered_via:** Community GitHub repositories
**api_base_url:** https://api.llm7.io/v1
**openai_compatible:** true (reported)

**strengths:**
- Zero friction — no key, no account
- OpenAI-compatible format
- Surprisingly functional

**weaknesses:**
- No documentation
- Unknown model(s) serving requests
- Could disappear without notice
- No privacy protections

**best_use_cases:** Quick throwaway prototypes only

---

### provider: deepinfra
```yaml
provider_id: deepinfra
display_name: DeepInfra
tier: C
type: [chat, vision, audio, embeddings, image_gen]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: false
friction_score: 2
rpm: null
rpd: null
tpm: null
tpd: null
tokens_free_total: null
context_window: null
speed_tps: null
stability: medium
data_privacy: us_only
region: US
```
**note:** Some models accessible without API key; others require account
**models_available (key ones):**
- meta-llama/Llama-3.3-70B-Instruct
- mistralai/Mistral-7B-Instruct-v0.3
- Qwen/Qwen2.5-72B-Instruct
- deepseek-ai/DeepSeek-R1
- black-forest-labs/FLUX.1-schnell (image gen)
- openai/whisper-large-v3 (audio)
- BAAI/bge-large-en-v1.5 (embeddings)

**api_base_url:** https://api.deepinfra.com/v1/openai
**openai_compatible:** true

---

### provider: modelscope
```yaml
provider_id: modelscope
display_name: ModelScope (Alibaba)
tier: C
type: [chat, vision, embeddings, code]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 4
rpm: 10
rpd: 2000
tpm: null
tpd: null
tokens_free_total: null
context_window: null
speed_tps: null
stability: medium
data_privacy: cn_law
region: CN
```
**friction_note:** Requires real-name verification (Chinese ID or equivalent) — 4/5 friction
**models_available:** Qwen series, Llama variants, Chinese-optimized models
**best_for:** Chinese language tasks, China-based developers
**warning:** Subject to Chinese data laws — not suitable for sensitive non-CN data

---

### provider: puter_js
```yaml
provider_id: puter_js
display_name: Puter.js LLM API
tier: D
type: [chat]
free_type: anonymous
signup_required: false
cc_required: false
api_key_required: false
friction_score: 1
rpm: null
rpd: null
tokens_free_total: null
context_window: 128000
speed_tps: null
stability: low
data_privacy: no_policy
region: UNKNOWN
```
**model:** Llama 3.1 405B (claimed)
**access_method:** Browser-native JavaScript SDK
**api_docs:** https://developer.puter.com/tutorials/free-unlimited-claude-api/
**note:** Browser-based access only via puter.js SDK — not a standard REST API
**warning:** "Unlimited" claims are unverified; stability and data policy unknown

---

### provider: ovh_ai_endpoints
```yaml
provider_id: ovh_ai_endpoints
display_name: OVH AI Endpoints
tier: D
type: [chat, image_gen]
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 3
rpm: null
rpd: null
tokens_free_total: null
context_window: null
speed_tps: null
stability: low
data_privacy: gdpr
region: EU
```
**strengths:** EU-hosted, GDPR-compliant, low visibility (less competition for limits)
**weaknesses:** Very low documentation quality; hard to discover limits
**models_available:** Llama, Mistral variants (limited public info)
**note:** Worth monitoring for EU-based workloads if Mistral reaches capacity

---

## SECTION_2: TRIAL_AND_CREDIT_BASED_PROVIDERS

### provider: deepseek
```yaml
provider_id: deepseek
display_name: DeepSeek
tier: A
free_type: trial_credits
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
tokens_free_total: 5000000
context_window: 128000
speed_tps: null
stability: medium
data_privacy: cn_law
region: CN
```
**free_tokens:** 5,000,000 tokens (one-time on signup)
**models:**
- deepseek-chat (DeepSeek-V3, 671B MoE, best coding/chat)
- deepseek-reasoner (DeepSeek-R1, chain-of-thought reasoning)
- deepseek-coder (code specialist)

**pricing_after_trial:**
- Input: $0.27/M tokens (cache hit) / $0.07/M (cache miss) for deepseek-chat
- Output: $1.10/M tokens

**strengths:**
- Best reasoning model (R1 rivals o1)
- Extremely cost-effective after trial
- Strong code generation

**warning:** Chinese data law applies — do not use for sensitive data

**api_base_url:** https://api.deepseek.com/v1
**openai_compatible:** true

---

### provider: together_ai
```yaml
provider_id: together_ai
display_name: Together AI
tier: A
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
tokens_free_total: null
credits_usd: 25.00
credits_expire: true
context_window: null
speed_tps: null
stability: high
data_privacy: us_only
region: US
```
**free_credits:** $25 USD (expires — check current policy)
**models_available:** 200+ including:
- meta-llama/Llama-3.3-70B-Instruct-Turbo
- meta-llama/Llama-3.1-405B-Instruct-Turbo
- deepseek-ai/DeepSeek-R1
- Qwen/Qwen2.5-72B-Instruct-Turbo
- mistralai/Mixtral-8x22B-Instruct-v0.1
- google/gemma-2-27b-it

**capabilities:** fine_tuning: true, vision: true, embeddings: true

**best_for:** Model experimentation, fine-tuning on budget

**api_base_url:** https://api.together.xyz/v1
**openai_compatible:** true

---

### provider: fireworks_ai
```yaml
provider_id: fireworks_ai
display_name: Fireworks AI
tier: A
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
credits_usd: 1.00
credits_expire: true
context_window: null
speed_tps: 120
speed_rank: 7
stability: high
data_privacy: us_only
region: US
```
**free_credits:** $1 USD (small but fast to exhaust)
**note:** One of the fastest inference providers using H100/A100 GPUs
**models_available:** Llama, Mixtral, Qwen, DeepSeek, Phi variants
**api_base_url:** https://api.fireworks.ai/inference/v1
**openai_compatible:** true

---

### provider: kluster_ai
```yaml
provider_id: kluster_ai
display_name: Kluster AI
tier: B
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
credits_usd: 100.00
credits_expire: true
approx_tokens_for_credits: 167000000
stability: medium
data_privacy: us_only
region: US
```
**free_credits:** $100 USD — highest dollar value of any trial provider
**approx_value:** ~167M tokens at typical pricing
**models_available:** Llama 3.x, Mistral variants

---

### provider: sambanova
```yaml
provider_id: sambanova
display_name: SambaNova Systems
tier: A
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 3
rpm: 60
rpd: null
tokens_free_total: null
context_window: 1000000
speed_tps: 400
speed_rank: 3
stability: medium
data_privacy: us_only
region: US
```
**hardware:** RDU (Reconfigurable Dataflow Unit) — custom SambaNova silicon
**models_available:**
- Meta-Llama-3.3-70B-Instruct (fastest 70B)
- Meta-Llama-3.1-405B-Instruct
- DeepSeek-R1-Distill-Llama-70B
- Qwen2.5-72B-Instruct

**strengths:** Third-fastest inference; 1M context; free; no CC
**weaknesses:** Limited model selection; no vision/audio/embeddings

**api_base_url:** https://api.sambanova.ai/v1
**openai_compatible:** true

---

### provider: alibaba_model_studio
```yaml
provider_id: alibaba_model_studio
display_name: Alibaba Model Studio (DashScope)
tier: B
free_type: trial_credits
signup_required: true
cc_required: false
api_key_required: true
friction_score: 3
tokens_free_total: 1000000
credits_expire: true
context_window: 1000000
stability: medium
data_privacy: cn_law
region: CN
```
**free_tokens:** 1,000,000 tokens on signup
**models_available (Qwen series):**
- qwen-max (best quality)
- qwen-plus (balanced)
- qwen-turbo (fast)
- qwen-long (1M context)
- qwen-vl-plus (vision)
- text-embedding-v3

**best_for:** Chinese language, multilingual tasks, Alibaba ecosystem integration

---

### provider: siliconcloud
```yaml
provider_id: siliconcloud
display_name: SiliconCloud
tier: B
free_type: trial_credits
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
tokens_free_total: 2000000
credits_expire: true
stability: medium
data_privacy: cn_law
region: CN
```
**free_tokens:** ~2M tokens estimated
**models_available:** Qwen 2.5 series, DeepSeek, Llama 3, GLM-4
**note:** Chinese provider, no CC required, good for Asian developers

---

### provider: modal
```yaml
provider_id: modal
display_name: Modal
tier: B
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
credits_usd: 30.00
credits_expire: false
stability: high
data_privacy: us_only
region: US
```
**free_credits:** $30 GPU compute (does not expire — unique advantage)
**type:** Serverless GPU compute — deploy ANY HuggingFace model
**best_for:** Custom model deployment, fine-tuning, research
**note:** More infrastructure than API — requires writing Python deployment code

---

### provider: leonardo_ai
```yaml
provider_id: leonardo_ai
display_name: Leonardo AI
tier: B
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
daily_image_limit: 150
credits_expire: false
stability: high
data_privacy: us_only
region: US
```
**free_tier:** 150 images/day — permanent (no expiry)
**models_available:**
- Leonardo Diffusion XL
- AlbedoBase XL
- PhotoReal
- Kino XL
**best_for:** Consistent free image generation at scale (150/day is generous)

---

### provider: replicate
```yaml
provider_id: replicate
display_name: Replicate
tier: B
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
credits_usd: null
stability: high
data_privacy: us_only
region: US
```
**models_available:** Any model on Replicate hub — image, video, audio, 3D
**key_free_models:** FLUX.1, Stable Diffusion 3, Llama 3, Whisper, MusicGen
**best_for:** Image and video generation model access

---

### provider: hyperbolic
```yaml
provider_id: hyperbolic
display_name: Hyperbolic
tier: B
free_type: trial_credits
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
credits_usd: 5.00
credits_expire: true
stability: medium
data_privacy: us_only
region: US
```
**free_credits:** $1–$5 (varies by signup offer)
**note:** No CC required — good entry point for paid inference

---

### provider: nebius_ai
```yaml
provider_id: nebius_ai
display_name: Nebius AI
tier: B
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
tokens_free_total: 1000000
credits_expire: true
context_window: null
stability: medium
data_privacy: gdpr
region: EU
```
**region_note:** Netherlands-based — EU data residency
**models_available:** Llama 3, Mistral, Qwen variants
**best_for:** EU-based developers needing fast GPU inference with GDPR compliance

---

### provider: scaleway_ai
```yaml
provider_id: scaleway_ai
display_name: Scaleway AI (Generative APIs)
tier: B
free_type: trial_credits
signup_required: true
cc_required: true
api_key_required: true
friction_score: 3
tokens_free_total: 1000000
credits_expire: true
stability: medium
data_privacy: gdpr
region: EU
```
**region_note:** France-based EU cloud provider

---

### provider: novita_ai
```yaml
provider_id: novita_ai
display_name: Novita AI
tier: C
free_type: trial_credits
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
credits_expire: true
stability: medium
data_privacy: unknown
region: US
```
**models_available:** Free Llama 3, Qwen 2.5 models
**note:** No CC required; good for casual access

---

### provider: glhf_chat
```yaml
provider_id: glhf_chat
display_name: GLHF.chat
tier: C
free_type: permanent
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: null
rpd: null
tokens_free_total: null
context_window: null
stability: medium
data_privacy: unknown
region: US
```
**note:** HuggingFace model hosting with beta/bleeding-edge models
**models:** Various HF models, often including unreleased previews
**best_for:** Testing models before they hit mainstream providers

---

## SECTION_3: COMMUNITY_AND_WRAPPER_APIS

### provider: electron_hub
```yaml
provider_id: electron_hub
display_name: Electron Hub
tier: C
type: [chat, code, vision]
free_type: community
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
rpm: null
rpd: null
models_count: 300+
stability: medium
data_privacy: no_policy
region: UNKNOWN
```
**warning:** Community-operated. No SLA. Use for prototyping only.
**models:** Claims 300+ models across providers

---

### provider: kiro_gateway
```yaml
provider_id: kiro_gateway
display_name: Kiro Gateway
tier: D
type: [chat]
free_type: community
signup_required: true
cc_required: false
api_key_required: true
friction_score: 2
stability: low
data_privacy: no_policy
region: UNKNOWN
```
**claimed_model:** Claude proxy
**warning:** Unofficial Claude proxy. May violate Anthropic ToS. Unknown data handling.

---

### provider: free_llm_api
```yaml
provider_id: free_llm_api
display_name: FreeLLMApi
tier: D
free_type: community
signup_required: true
api_key_required: true
friction_score: 2
stability: low
data_privacy: no_policy
```

---

### provider: omni_route
```yaml
provider_id: omni_route
display_name: OmniRoute
tier: D
free_type: community
signup_required: true
api_key_required: true
friction_score: 2
stability: medium
data_privacy: no_policy
```
**feature:** Auto-failover routing across multiple community APIs

---

### provider: apex_ai_proxy
```yaml
provider_id: apex_ai_proxy
display_name: Apex AI Proxy
tier: D
free_type: anonymous
signup_required: false
api_key_required: false
friction_score: 1
stability: low
data_privacy: no_policy
```
**based_on:** Cloudflare Workers AI proxy wrapper

---

## SECTION_4: COMPARISON_TABLES

### table: speed_ranking
```
rank | provider            | speed_tps | hardware              | free_model
-----|---------------------|-----------|------------------------|----------------
1    | cerebras            | ~2600     | Cerebras WSE-3 (wafer) | Llama 3.3 70B
2    | groq                | ~500      | LPU (custom silicon)   | Llama 3.3 70B
3    | sambanova           | ~400      | RDU (custom silicon)   | Llama 3.1 405B
4    | nvidia_nim          | ~200      | H100 GPU cluster       | Nemotron 70B
5    | cloudflare_ai       | ~150      | Edge GPU nodes         | Llama 4 Scout
6    | fireworks_ai        | ~120      | A100/H100 GPUs         | Llama 3.1 70B
7    | google_ai_studio    | ~100      | TPU v5                 | Gemini 2.0 Flash
8    | openrouter          | varies    | Proxied                | Various
9    | mistral_ai          | ~80       | EU cluster             | Mistral Large 3
10   | hugging_face        | ~30       | Shared A10 GPUs        | Llama 3.3 70B
11   | pollinations_ai     | ~20       | Unknown                | Llama 3 / FLUX
12   | llm7_io             | ~40       | Unknown                | Unknown
```

### table: context_window_ranking
```
rank | provider            | max_context    | model achieving max
-----|---------------------|----------------|---------------------------
1    | cloudflare_ai       | 10,000,000     | Llama 4 Scout
2    | google_ai_studio    | 1,000,000      | Gemini 1.5 Pro / 2.0 Flash
3    | sambanova           | 1,000,000      | Selected models
4    | github_models       | 1,000,000      | GPT-4.1
5    | nvidia_nim          | 262,144        | Various models
6    | openrouter          | 262,144        | Various models
7    | mistral_ai          | 256,000        | Mistral Large / Command R+
8    | cohere              | 256,000        | Command R+
9    | groq                | 131,072        | Llama 3.1 8B/70B
10   | deepseek            | 128,000        | V3 / R1
11   | cerebras            | 128,000        | Llama 3.3 70B
12   | hugging_face        | varies         | Model dependent
```

### table: free_limits_comparison
```
provider            | rpm  | rpd    | tpm      | monthly_tokens | notes
--------------------|------|--------|----------|-----------------|--------------------------------
google_ai_studio    | 15   | 1000   | 250000   | unlimited       | 1000 RPD is generous
groq                | 30   | 14400  | 6000     | unlimited       | Best RPD free tier
cerebras            | 30   | 14400  | null     | ~30M            | 1M tokens/day
nvidia_nim          | 40   | no_cap | no_cap   | unlimited       | Only RPM limit
cloudflare_ai       | 100  | null   | null     | 10K neurons/day | Neuron unit ≠ tokens
mistral_ai          | 5    | null   | null     | 1B tokens       | Very low RPM
openrouter          | 20   | 500    | null     | varies          | 500 RPD limit
hugging_face        | 10   | 1000   | null     | varies          | Cold starts hurt
github_models       | 10   | 150    | null     | varies          | Very low RPD
cohere              | null | null   | null     | 1K req/month    | Non-commercial only
pollinations_ai     | 4    | null   | null     | null            | 1 req/15 seconds
llm7_io             | ~30  | null   | null     | null            | Undocumented
sambanova           | 60   | null   | null     | null            | No daily cap
modelscope          | 10   | 2000   | null     | null            | CN real-name required
```

### table: feature_matrix
```
provider            | chat | code | vision | audio | embed | fn_call | stream | finetune | batch
--------------------|------|------|--------|-------|-------|---------|--------|----------|-------
google_ai_studio    |  Y   |  Y   |  Y     |  Y    |  Y    |  Y      |  Y     |  N       |  Y
groq                |  Y   |  Y   |  Y     |  Y    |  N    |  Y      |  Y     |  N       |  N
cerebras            |  Y   |  Y   |  N     |  N    |  N    |  Y      |  Y     |  N       |  N
openrouter          |  Y   |  Y   |  Y     |  P    |  N    |  Y      |  Y     |  N       |  N
mistral_ai          |  Y   |  Y   |  Y     |  N    |  Y    |  Y      |  Y     |  N       |  N
nvidia_nim          |  Y   |  Y   |  Y     |  N    |  Y    |  Y      |  Y     |  N       |  N
cloudflare_ai       |  Y   |  Y   |  Y     |  N    |  Y    |  Y      |  Y     |  N       |  N
hugging_face        |  Y   |  Y   |  Y     |  Y    |  Y    |  P      |  Y     |  Y       |  N
github_models       |  Y   |  Y   |  Y     |  N    |  N    |  Y      |  Y     |  N       |  N
cohere              |  Y   |  Y   |  N     |  N    |  Y    |  Y      |  Y     |  Y       |  Y
together_ai         |  Y   |  Y   |  Y     |  N    |  Y    |  Y      |  Y     |  Y       |  Y
fireworks_ai        |  Y   |  Y   |  Y     |  Y    |  Y    |  Y      |  Y     |  N       |  N
deepinfra           |  Y   |  Y   |  Y     |  Y    |  Y    |  Y      |  Y     |  N       |  N
sambanova           |  Y   |  Y   |  N     |  N    |  N    |  N      |  Y     |  N       |  N
pollinations_ai     |  Y   |  N   |  N     |  Y    |  N    |  N      |  N     |  N       |  N
deepseek            |  Y   |  Y   |  N     |  N    |  N    |  Y      |  Y     |  N       |  N
cohere              |  Y   |  N   |  N     |  N    |  Y    |  Y      |  Y     |  N       |  Y
ai21_labs           |  Y   |  N   |  N     |  N    |  Y    |  Y      |  Y     |  N       |  N

Y=yes  N=no  P=partial/model-dependent
```

### table: openai_compatibility
```
provider            | openai_compatible | api_base_url
--------------------|-------------------|----------------------------------------------
groq                | true              | https://api.groq.com/openai/v1
cerebras            | true              | https://api.cerebras.ai/v1
mistral_ai          | true              | https://api.mistral.ai/v1
nvidia_nim          | true              | https://integrate.api.nvidia.com/v1
openrouter          | true              | https://openrouter.ai/api/v1
github_models       | true              | https://models.inference.ai.azure.com
together_ai         | true              | https://api.together.xyz/v1
fireworks_ai        | true              | https://api.fireworks.ai/inference/v1
deepinfra           | true              | https://api.deepinfra.com/v1/openai
sambanova           | true              | https://api.sambanova.ai/v1
deepseek            | true              | https://api.deepseek.com/v1
llm7_io             | true (reported)   | https://api.llm7.io/v1
google_ai_studio    | partial           | https://generativelanguage.googleapis.com/v1beta
hugging_face        | partial           | https://api-inference.huggingface.co/models/
cloudflare_ai       | false             | https://api.cloudflare.com/client/v4/accounts/{id}/ai/run/
cohere              | false             | https://api.cohere.com/v1
pollinations_ai     | false             | https://text.pollinations.ai/
```

---

## SECTION_5: USE_CASE_ROUTING

### use_case: real_time_chatbot
```yaml
primary: groq
secondary: cerebras
tertiary: sambanova
avoid: [hugging_face, pollinations_ai]
reason: >
  Groq (500 TPS) and Cerebras (2600 TPS) offer sub-second responses.
  14,400 req/day free is sufficient for most bots.
  Avoid HF due to cold starts; avoid Pollinations due to 1 req/15s limit.
required_features: [streaming, low_latency]
recommended_model: llama-3.3-70b-versatile (groq)
```

### use_case: long_document_analysis
```yaml
primary: google_ai_studio
secondary: cloudflare_ai
tertiary: sambanova
avoid: [cohere, github_models]
reason: >
  Google AI Studio offers 1M token context free.
  Cloudflare AI offers 10M token context via Llama 4 Scout.
  Cohere only 1K req/month; GitHub Models only 150 RPD.
required_features: [large_context]
recommended_model: gemini-2.0-flash (google) or llama-4-scout (cloudflare)
```

### use_case: code_generation
```yaml
primary: github_models
secondary: mistral_ai
tertiary: google_ai_studio
avoid: [llm7_io, pollinations_ai]
reason: >
  GitHub Models gives access to GPT-4.1 and o4-mini free (normally $$$).
  Mistral Codestral is specialized for code.
  Avoid community APIs for anything production-adjacent.
required_features: [code_completion, function_calling]
recommended_model: gpt-4.1 (github) or codestral-latest (mistral)
```

### use_case: image_understanding_vision
```yaml
primary: google_ai_studio
secondary: groq
tertiary: openrouter
avoid: [cerebras, sambanova, cohere]
reason: >
  Gemini 2.0 Flash is best-in-class vision on free tier.
  Groq offers Llama 3.2 Vision (11B/90B) free.
  Cerebras, SambaNova, Cohere have no vision capability.
required_features: [vision]
recommended_model: gemini-2.0-flash (google) or llama-3.2-90b-vision (groq)
```

### use_case: speech_to_text
```yaml
primary: groq
secondary: hugging_face
avoid: [cerebras, mistral_ai, cohere]
reason: >
  Groq serves Whisper Large v3 at ~500 TPS — fastest ASR available free.
  HF offers same model but with cold starts.
required_features: [audio_input]
recommended_model: whisper-large-v3 (groq)
```

### use_case: embeddings_and_rag
```yaml
primary: cohere
secondary: mistral_ai
tertiary: nvidia_nim
avoid: [groq, cerebras, sambanova]
reason: >
  Cohere has dedicated embedding and reranking models optimized for RAG.
  Mistral-embed offers 1B tokens/month free.
  Speed providers (Groq/Cerebras) have no embedding capability.
required_features: [embeddings]
recommended_model: embed-english-v3.0 (cohere) or mistral-embed (mistral)
```

### use_case: no_signup_prototype
```yaml
primary: pollinations_ai
secondary: llm7_io
avoid: [all_providers_requiring_account]
reason: Zero friction — call API with no account, no key, no signup.
warning: No privacy guarantees. Rate limited. Unstable.
recommended_model: openai (pollinations proxy) or unknown (llm7)
```

### use_case: eu_gdpr_compliance
```yaml
primary: mistral_ai
secondary: ovh_ai_endpoints
tertiary: nebius_ai
avoid: [google_ai_studio, groq, deepseek, modelscope]
reason: >
  Mistral AI is EU-hosted (France), GDPR-compliant by default.
  OVH is EU-based. Nebius is Netherlands-based.
  US/CN providers not suitable for EU-regulated personal data.
required_features: [eu_data_residency]
recommended_model: mistral-large-latest (mistral)
```

### use_case: high_volume_production
```yaml
primary: nvidia_nim
secondary: mistral_ai
avoid: [community_apis, anonymous_apis]
reason: >
  NVIDIA NIM has no daily cap (only 40 RPM).
  Mistral offers 1B tokens/month with EU hosting.
  Community APIs have no SLA — never for production.
required_features: [stability, high_reliability, no_daily_cap]
```

### use_case: model_experimentation
```yaml
primary: openrouter
secondary: cloudflare_ai
avoid: [single_model_providers]
reason: >
  OpenRouter gives 25+ free models via single API key.
  Cloudflare AI gives access to diverse model catalog at edge.
  Single-model providers (Cerebras) don't allow comparison.
required_features: [model_variety]
```

### use_case: image_generation
```yaml
primary: pollinations_ai
secondary: cloudflare_ai
tertiary: leonardo_ai
avoid: [text_only_providers]
reason: >
  Pollinations offers FLUX.1 free with no key.
  Cloudflare offers SDXL and SDXL-Lightning.
  Leonardo AI gives 150 images/day permanently.
required_features: [image_generation]
recommended_model: flux (pollinations) or stable-diffusion-xl-lightning (cloudflare)
```

### use_case: reasoning_and_math
```yaml
primary: deepseek
secondary: openrouter
tertiary: github_models
avoid: [small_models_under_13B]
reason: >
  DeepSeek R1 (671B) is the best reasoning model on free/trial tier.
  OpenRouter serves R1 free with :free suffix.
  o3/o4-mini available on GitHub Models.
required_features: [chain_of_thought, high_parameter_count]
recommended_model: deepseek-reasoner (deepseek) or deepseek/deepseek-r1:free (openrouter)
```

---

## SECTION_6: ECOSYSTEM_LAYERS

### layer: tier_1_direct_providers
```yaml
members: [google_ai_studio, groq, mistral_ai, cerebras, nvidia_nim]
characteristics:
  - Direct API from model owner or hardware vendor
  - Genuine SLA and uptime guarantees
  - Documented rate limits and terms
  - Enterprise support available (paid tiers)
  - Data privacy policies published
strengths: [quality, stability, trust, documentation]
weaknesses: [rate_limits, account_required]
best_for: [production_pilots, research, regulated_workloads]
```

### layer: tier_2_aggregators
```yaml
members: [openrouter, cloudflare_ai, github_models]
characteristics:
  - Route requests to underlying providers
  - Single API key for multiple models
  - Add their own rate limits on top of provider limits
  - Occasional model availability changes
strengths: [model_diversity, single_endpoint, convenience]
weaknesses: [added_latency, model_lock_risk, dependent_on_upstream]
best_for: [experimentation, prototyping, model_comparison]
```

### layer: tier_3_wrappers
```yaml
members: [electron_hub, kiro_gateway, free_llm_api, omni_route, naga_ai]
characteristics:
  - Community-operated
  - Often wrapping paid APIs (may violate ToS)
  - No SLA, no data policy
  - Can disappear without notice
strengths: [access_to_premium_models, sometimes_no_key_needed]
weaknesses: [no_reliability, data_privacy_unknown, tos_risks]
best_for: [throwaway_prototypes_only]
warning: Never send sensitive data. Never use for production.
```

### layer: tier_4_anonymous_apis
```yaml
members: [pollinations_ai, llm7_io, puter_js, glhf_chat]
characteristics:
  - No account or key required
  - Community-funded or subsidized
  - Unknown data handling
  - Very low rate limits
strengths: [zero_friction, instant_access, no_account]
weaknesses: [unstable, slow, no_privacy, no_documentation]
best_for: [hackathons, demos, quick_tests]
```

### layer: tier_5_trial_credits
```yaml
members: [together_ai, deepseek, kluster_ai, fireworks_ai, alibaba_model_studio]
characteristics:
  - High quality access temporarily
  - Requires signup (sometimes CC)
  - Credits expire
  - Best model access of any free option
strengths: [premium_model_access, high_limits_during_trial]
weaknesses: [expires, cc_often_required, must_upgrade_after]
best_for: [proof_of_concept, startup_mvp, paid_plan_evaluation]
```

---

## SECTION_7: PROVIDER_QUICK_REFERENCE

### quick_picks
```yaml
best_overall:              google_ai_studio
fastest_inference:         cerebras
largest_context:           cloudflare_ai  # 10M tokens
most_models:               openrouter     # 25+ free
best_for_code:             github_models  # GPT-4.1 + o4-mini free
best_no_signup:            pollinations_ai
best_eu_privacy:           mistral_ai
best_free_credits_value:   kluster_ai     # $100 USD
best_image_generation:     pollinations_ai  # FLUX.1 free
best_for_production:       nvidia_nim     # no daily cap
best_for_beginners:        google_ai_studio
best_reasoning_model:      deepseek       # R1, 5M free tokens
best_embeddings:           cohere
best_asr_speech:           groq           # Whisper Large v3
most_obscure:              llm7_io
most_permanent:            nvidia_nim     # no cap, no expiry
```

### tier_summary
```yaml
S_tier: [google_ai_studio, groq, openrouter]
A_tier: [cerebras, nvidia_nim, cloudflare_ai, sambanova, deepseek]
B_tier: [mistral_ai, hugging_face, github_models, cohere, together_ai, fireworks_ai]
C_tier: [pollinations_ai, llm7_io, deepinfra, modelscope, glhf_chat, novita_ai]
D_tier: [puter_js, ovh_ai_endpoints, kiro_gateway, apex_ai_proxy]
```

---

## SECTION_8: WARNINGS_AND_CAVEATS

```yaml
rate_limits_change_frequently: true
verify_before_building: true
community_api_risks:
  - data_exfiltration: unknown
  - tos_violations: possible (many proxy paid APIs)
  - sudden_shutdown: high_risk
  - no_recourse: true

chinese_providers_note: >
  DeepSeek, ModelScope, Alibaba Model Studio, SiliconCloud, Moonshot, MiniMax
  are subject to Chinese data laws. Do not process personal data of EU/US
  citizens through these providers without legal review.

eu_providers: [mistral_ai, ovh_ai_endpoints, nebius_ai, scaleway_ai]

openai_sdk_compatible_providers:
  - Replace openai.api_base or base_url with provider URL
  - Replace api_key with provider key
  - Most providers support all standard chat completion parameters
  - Function calling support varies by model, not just provider

free_tier_not_for_production:
  - Community APIs (Tier 3/4): never production
  - Trial credits: temporary — plan upgrade path
  - Permanent free tiers: check ToS for commercial use restrictions
  - Mistral free tier: non-commercial only
  - Cohere free tier: non-commercial only

data_used_for_training:
  - google_ai_studio: YES on free tier (consumer data)
  - groq: check current ToS
  - mistral: NO on paid; check free tier ToS
  - nvidia_nim: NO
  - openrouter: depends on upstream provider
```

---

## SECTION_9: METADATA

```yaml
document_type: ai_readable_structured_reference
format_version: 1.0
intended_consumers: [llms, rag_systems, ai_agents, developers]
total_providers_covered: 75
permanent_free_count: 16
trial_credit_count: 18
community_count: 15
anonymous_count: 4

key_dimensions_compared:
  - speed_tps
  - context_window
  - rate_limits_rpm_rpd
  - feature_capabilities
  - signup_friction
  - data_privacy_region
  - openai_sdk_compatibility
  - stability_tier

last_verified: 2026-04-29
note: >
  AI API ecosystem changes rapidly. Rate limits, model availability,
  and free tier conditions should be verified against official provider
  documentation before implementation.
  
  This document is structured for LLM/RAG ingestion:
  - YAML blocks for structured data extraction
  - Consistent field names across providers
  - Comparison tables in fixed-width ASCII
  - Use-case routing as structured decision trees
  - All providers use same schema for easy comparison
```

---
*END OF DOCUMENT*
