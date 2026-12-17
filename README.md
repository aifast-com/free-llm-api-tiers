# Free AI API tiers and free LLM credits, checked against official pages

Every entry below was read on the vendor's own pages. "Not stated" means the pages we read do not say; we do not guess. Latest check: 2026-12-18. Limits change at any time, so open the official page before you rely on one.

Only official free tiers, trials and self-hosting: no shared keys, shared accounts, bulk sign-ups or limit bypasses.

## What this page checks

- Each entry below carries four checked fields: what you get, limits, whether a card or phone number is required, and the date we read the vendor's official page.
- Retired or no-longer-free entries are listed separately, each with the official page that shows the change and the date we checked it.

We re-check weekly and post changes in our Telegram channel: [Free LLM API](https://t.me/+NIpC1LxUO6xjMTQ1)

## Free tiers

### Google AI Studio (Gemini API)

- **What you get:** Free input and output tokens on some Gemini models; check the pricing page for the current list
- **Limits:** Per-model limits are shown inside AI Studio and are not guaranteed
- **Card:** Not stated on the official pages we read; some projects need verification
- **Phone:** Not stated on the official pages we read
- **Watch out:** On the free tier your content is used to improve Google's products
- **Official:** [https://aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- **Checked:** 2026-12-18

### Groq

- **What you get:** Free plan API access to open models
- **Limits:** Example, openai/gpt-oss-120b: 10 requests/min, 100 requests/day, 8K tokens/min, 200K tokens/day
- **Card:** Needed to upgrade to the paid Developer tier; the pages we read do not ask for one on the free tier
- **Phone:** Not stated on the official pages we read
- **Official:** [https://console.groq.com/docs/rate-limits](https://console.groq.com/docs/rate-limits)
- **Checked:** 2026-12-18

### Cloudflare Workers AI

- **What you get:** 10,000 Neurons per day at no charge
- **Limits:** Resets daily at 00:00 UTC; past the limit further operations fail with an error
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Some models require a paid billing method
- **Official:** [https://developers.cloudflare.com/workers-ai/platform/pricing/](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- **Checked:** 2026-12-18

### OpenRouter (:free models)

- **What you get:** Models whose ID ends in :free
- **Limits:** With less than 10 credits purchased: 20 requests/min and 50 requests/day; with at least 10: 1000 requests/day
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** A negative credit balance can block free models too
- **Official:** [https://openrouter.ai/docs/api\_reference/limits](https://openrouter.ai/docs/api_reference/limits)
- **Checked:** 2026-12-18

### Z.ai

- **What you get:** GLM-4.7-Flash, GLM-4.5-Flash and GLM-4.6V-Flash are priced Free
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://docs.z.ai/guides/overview/pricing](https://docs.z.ai/guides/overview/pricing)
- **Checked:** 2026-12-18

### Cohere (trial key)

- **What you get:** A free trial API key, created automatically with your account
- **Limits:** 1,000 API calls a month; chat 20 requests/min
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Trial keys are not permitted for production or commercial use
- **Official:** [https://docs.cohere.com/docs/rate-limits](https://docs.cohere.com/docs/rate-limits)
- **Checked:** 2026-12-18

### NVIDIA NIM

- **What you get:** Free NIM API endpoints for NVIDIA Developer Program members
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** For prototyping
- **Official:** [https://docs.api.nvidia.com/nim/docs/product](https://docs.api.nvidia.com/nim/docs/product)
- **Checked:** 2026-12-18

### Kilo Gateway (:free models)

- **What you get:** Some models at no cost, usable without an account
- **Limits:** Anonymous: 200 requests per hour per IP
- **Card:** Not needed for anonymous use of free models (no account)
- **Phone:** Not needed for anonymous use of free models (no account)
- **Watch out:** The free list changes; NVIDIA free endpoints are trial only, so send nothing personal or confidential
- **Official:** [https://kilo.ai/docs/gateway/models-and-providers](https://kilo.ai/docs/gateway/models-and-providers)
- **Checked:** 2026-12-18

### Ollama on your own hardware

- **What you get:** Run open models locally
- **Limits:** No usage cap; speed depends on your machine
- **Card:** None needed: it runs on your hardware
- **Phone:** None needed: it runs on your hardware
- **Official:** [https://ollama.com/pricing](https://ollama.com/pricing)
- **Checked:** 2026-12-18

### SambaNova Cloud

- **What you get:** A Free Tier on accounts with no payment method linked
- **Limits:** Free-tier table rows (official page): gpt-oss-120b 20 20 200000 (same shape for the second free-tier model)
- **Card:** Not needed: the Free Tier applies when no payment method is linked
- **Phone:** Not stated on the official pages we read
- **Watch out:** All models are preview models for evaluation and experimentation, not production, and may be removed at short notice
- **Official:** [https://docs.sambanova.ai/docs/en/models/rate-limits](https://docs.sambanova.ai/docs/en/models/rate-limits)
- **Checked:** 2026-12-18

### Vercel AI Gateway

- **What you get:** $5 of AI Gateway credit included every month on the free tier
- **Limits:** A subset of models only; lower per-model rate limits (429 when exceeded); the credit starts with your first request
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Buying credits moves your team to the paid tier
- **Official:** [https://vercel.com/docs/ai-gateway/pricing](https://vercel.com/docs/ai-gateway/pricing)
- **Checked:** 2026-12-18

### Voyage AI (embeddings and rerank)

- **What you get:** The first 200 million tokens free on voyage-4 embedding models, per account
- **Limits:** One-time per account, then billed per token; rerank-3 also has 200 million free tokens
- **Card:** Not needed for the free tokens; adding one raises rate limits and the free tokens still apply
- **Phone:** Not stated on the official pages we read
- **Watch out:** Embeddings and reranking only, no chat models
- **Official:** [https://docs.voyageai.com/docs/pricing](https://docs.voyageai.com/docs/pricing)
- **Checked:** 2026-12-18

### Modal

- **What you get:** $30 of free credits every month on the $0 Starter plan
- **Limits:** Usable for compute and Modal's model APIs; Starter allows 250 containers and 10 GPUs at once; usage beyond the credits is billed
- **Card:** Required: a payment method on file to use Modal
- **Phone:** Not stated on the official pages we read
- **Watch out:** You are auto-charged monthly for usage beyond the credits; set a spend budget
- **Official:** [https://modal.com/pricing](https://modal.com/pricing)
- **Checked:** 2026-12-18

### AssemblyAI (speech-to-text)

- **What you get:** A free tier for its speech-to-text API
- **Limits:** Up to 185 hours of pre-recorded and up to 333 hours of streaming transcription
- **Card:** Not needed
- **Phone:** Not stated on the official pages we read
- **Watch out:** Speech and audio models only, then pay-as-you-go
- **Official:** [https://www.assemblyai.com/pricing](https://www.assemblyai.com/pricing)
- **Checked:** 2026-12-18

### Fireworks AI (serverless training promo)

- **What you get:** Free serverless training promo: Train Inkling 2 Small and GLM-5.3-Flash for free through January 7
- **Limits:** Billed per 1M tokens you prefill, sample and train; repeated prefixes bill 80% off
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Banner says FREE THROUGH JANUARY 7 with no year — re-check the pricing page before you build on it.
- **Official:** [https://fireworks.ai/pricing](https://fireworks.ai/pricing)
- **Checked:** 2026-12-18

## Trials and one-time credits

### Cerebras

- **What you get:** $5 in free credits for new accounts
- **Limits:** Credits expire 30 days after they are granted; no permanently free tier
- **Card:** Required: a verified payment method
- **Phone:** Not stated on the official pages we read
- **Official:** [https://inference-docs.cerebras.ai/support/rate-limits](https://inference-docs.cerebras.ai/support/rate-limits)
- **Checked:** 2026-12-18

### Alibaba Cloud Model Studio

- **What you get:** A free quota per model, typically 1 million tokens
- **Limits:** Valid for 90 days; Singapore region only
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** When the quota runs out billing switches to pay-as-you-go unless you enable Free Quota Only (disabled by default); re-registering a new account does not grant a new quota
- **Official:** [https://www.alibabacloud.com/help/en/model-studio/new-free-quota](https://www.alibabacloud.com/help/en/model-studio/new-free-quota)
- **Checked:** 2026-12-18

### SiliconFlow

- **What you get:** $1 in free credits to start
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.siliconflow.com/pricing](https://www.siliconflow.com/pricing)
- **Checked:** 2026-12-18

### AI21 (Jamba models)

- **What you get:** $10 in trial credits
- **Limits:** Valid for 7 days
- **Card:** Not needed
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.ai21.com/pricing/](https://www.ai21.com/pricing/)
- **Checked:** 2026-12-18

### Deepgram (speech-to-text, text-to-speech)

- **What you get:** $200 in free credit
- **Limits:** No expiration, no minimums; then pay-as-you-go
- **Card:** Not needed
- **Phone:** Not stated on the official pages we read
- **Watch out:** Speech, voice agent and audio models only
- **Official:** [https://deepgram.com/pricing](https://deepgram.com/pricing)
- **Checked:** 2026-12-18

### Google Cloud Free Trial

- **What you get:** $300 Welcome credit for new Google Cloud accounts
- **Limits:** Valid for 90 days
- **Card:** Needed: a credit card or other payment method; some countries also verify a bank account
- **Phone:** Not stated on the official pages we read
- **Watch out:** For sign-ups or upgrades on or after November 16, 2026 the $300 can't pay for Gemini platform (Vertex AI) services, and it never covers Gemini API costs in AI Studio. For free Gemini, use the AI Studio free tier instead.
- **Official:** [https://docs.cloud.google.com/free/docs/free-cloud-features](https://docs.cloud.google.com/free/docs/free-cloud-features)
- **Checked:** 2026-12-18

## On many old lists, but retired or not free for API use

- **Mistral:** Free mode has no API usage. You can create API keys, but model requests fail until you enable pay-as-you-go with prepaid credits or move to a plan that includes API usage: Pro or Team. ([source](https://docs.mistral.ai/admin/billing-usage/usage-limits), checked 2026-12-18)
- **Together AI:** No free trial: a minimum $15 credit purchase is required. ([source](https://docs.together.ai/docs/administration/credits), checked 2026-12-18)
- **Chutes:** Prepaid balance: add credits in Billing and pay per request; no free tier listed. ([source](https://chutes.ai/pricing), checked 2026-12-18)
- **Hugging Face Inference Providers:** Monthly credits for free users: None. Buy credits or upgrade to PRO. ([source](https://huggingface.co/docs/inference-providers/pricing), checked 2026-12-18)
- **GitHub Models:** Retired: fully retired as of July 30, 2026. ([source](https://docs.github.com/en/github-models), checked 2026-12-18)
- **xAI (Grok API):** Prepaid credits: auto top-up charges $25 when the available balance falls below $10; monthly invoiced billing is disabled by default; prepaid purchases currently go through Guest Checkout due to regulatory requirements. ([source](https://docs.grok.com/console/billing), checked 2026-12-18)
- **DeepSeek:** No free tier listed: DeepSeek charges per token; off-peak rates are half of the peak rates (peak hours 01:00 - 04:00 and 06:00 - 10:00 UTC, Monday through Friday). ([source](https://api-docs.deepseek.com/quick_start/pricing), checked 2026-12-18)
- **Fireworks AI (serverless inference):** Serverless pay-per-token from $0.05 / 1M input tokens; cached input billed at half price or less, with no write fee; monthly spend limits and Auto Reload. ([source](https://fireworks.ai/pricing), checked 2026-12-18)
- **DeepInfra:** No free tier listed: per-token rates, e.g. DeepSeek-V4.1-Flash-1017 at $0.20, 51% off (1024k context). ([source](https://deepinfra.com/pricing), checked 2026-12-18)

## Recent changes, from official changelogs

### Gemini API: old model names now route to newer models

Google's Gemini API changelog: since December 1, 2026, API requests to gemini-2.5-flash automatically route to gemini-3.5-flash-lite, and requests to gemini-2.5-pro route to gemini-3.8-flash; gemini-2.5-flash-lite is not deprecated and remains available. From December 15, 2026, Gemini 4 Argon can no longer be selected in Google AI Studio and API requests to gemini-4-argon route to gemini-4-carbon.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Effective December 1, 2026, API requests to gemini-2.5-flash automatically route to gemini-3.5-flash-lite” / “API requests to gemini-2.5-pro automatically route to gemini-3.8-flash” / “gemini-2.5-flash-lite is not deprecated and remains available through the API” / “Effective December 15, 2026, Gemini 4 Argon will no longer be available to select in Google AI Studio” / “All API requests to gemini-4-argon will automatically route to gemini-4-carbon”
- **Checked:** 2026-12-18

### Gemini API: newest image model has no free tier

Google's Gemini API changelog: Gemini Nano Banana 3 (gemini-nano-banana-3), generally available since December 8, 2026, runs on the paid tier only (no Free tier). The earlier gemini-nano-banana-2.1 remains available with no announced shutdown date.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Gemini Nano Banana 3 (gemini-nano-banana-3) generally available (GA)” / “on the paid tier (no Free tier) for image generation and editing” / “December 8, 2026” / “gemini-nano-banana-2.1 remains available with no announced shutdown date”
- **Checked:** 2026-12-18

### Gemini API: Lyria RealTime shuts down December 15

Google's Gemini API changelog: lyria-realtime-exp, the only model on the Live Music API, shuts down on December 15, 2026. API requests won't automatically reroute: Live Music sessions will fail with WebSocket close errors and REST calls will return HTTP 4xx errors. There is no drop-in real-time streaming replacement; for non-real-time music Google points to lyria-3.5 or lyria-3-clip-preview.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “lyria-realtime-exp is deprecated and will shut down on December 15, 2026” / “API requests won't automatically reroute” / “Live Music sessions will fail with WebSocket close errors, and REST calls to lyria-realtime-exp will return HTTP 4xx errors” / “lyria-realtime-exp is the only model on the Live Music API” / “There is no drop-in real-time streaming replacement” / “use the lyria-3.5 or lyria-3-clip-preview models” / “Remove or disable Live Music API and live.music.connect calls before December 15, 2026”
- **Checked:** 2026-12-18

### Gemini API: search grounding defaults to 1,500 requests/day per project

AI Studio rate-limits docs: grounding with Google Search on Gemini 3 and newer models is subject to a default limit of 1,500 requests per day (RPD) per project on the Gemini Developer API; spend tiers run from $10 to $200; RPD quotas reset at midnight Pacific time and limits apply per project, not per API key.

- **Official page:** [https://aistudio.google.com/docs/rate-limits](https://aistudio.google.com/docs/rate-limits)
- **The page says:** “Grounding with Google Search on Gemini 3 and newer models is subject to a default limit of 1,500 requests per day (RPD) per project on the Gemini Developer API” / “\| Tier 1 \| $10 \| \| Tier 2 \| $200 \| \| Tier 3 \| $200 \|” / “Requests per day (RPD) quotas reset at midnight Pacific time.” / “Rate limits are applied per project, not per API key.”
- **Checked:** 2026-12-18

### Gemini Live 1 (gemini-live-1) is GA on the free tier

Gemini API changelog: Gemini Live 1 (gemini-live-1), the production real-time conversational audio and video model, is generally available on both the Free and Paid tiers, with 70+ languages and over 2,000 preset voices.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Gemini Live 1 (gemini-live-1) generally available (GA): Released Gemini Live 1, our production real-time conversational audio and video model on both the Free and Paid tiers.” / “70+ languages, and over 2,000 preset voices.” / “gemini-4-live remains active”
- **Checked:** 2026-12-18

Corrections and updates: [join the channel](https://t.me/+NIpC1LxUO6xjMTQ1)
