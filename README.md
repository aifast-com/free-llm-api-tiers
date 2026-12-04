# Free AI API tiers and free LLM credits, checked against official pages

Every entry below was read on the vendor's own pages. "Not stated" means the pages we read do not say; we do not guess. Latest check: 2026-12-04. Limits change at any time, so open the official page before you rely on one.

Only official free tiers, trials and self-hosting: no shared keys, shared accounts, bulk sign-ups or limit bypasses.

We re-check weekly and post changes in our Telegram channel: [Free LLM API](https://t.me/+NIpC1LxUO6xjMTQ1)

## Free tiers

### Google AI Studio (Gemini API)

- **What you get:** Free input and output tokens on some Gemini models; check the pricing page for the current list
- **Limits:** Per-model limits are shown inside AI Studio and are not guaranteed
- **Card:** Not stated on the official pages we read; some projects need verification
- **Phone:** Not stated on the official pages we read
- **Watch out:** On the free tier your content is used to improve Google's products
- **Official:** [https://aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)
- **Checked:** 2026-12-04

### Groq

- **What you get:** Free plan API access to open models
- **Limits:** Example, openai/gpt-oss-120b: 30 requests/min, 1K requests/day, 8K tokens/min, 200K tokens/day
- **Card:** Needed to upgrade to the paid Developer tier; the pages we read do not ask for one on the free tier
- **Phone:** Not stated on the official pages we read
- **Official:** [https://console.groq.com/docs/rate-limits](https://console.groq.com/docs/rate-limits)
- **Checked:** 2026-12-04

### Cloudflare Workers AI

- **What you get:** 10,000 Neurons per day at no charge
- **Limits:** Resets daily at 00:00 UTC; past the limit further operations fail with an error
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Some models require a paid billing method
- **Official:** [https://developers.cloudflare.com/workers-ai/platform/pricing/](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- **Checked:** 2026-12-04

### OpenRouter (:free models)

- **What you get:** Models whose ID ends in :free
- **Limits:** With less than 10 credits purchased: 20 requests/min and 50 requests/day; with at least 10: 1000 requests/day
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** A negative credit balance can block free models too
- **Official:** [https://openrouter.ai/docs/api\_reference/limits](https://openrouter.ai/docs/api_reference/limits)
- **Checked:** 2026-12-04

### Z.ai

- **What you get:** GLM-4.7-Flash, GLM-4.5-Flash and GLM-4.6V-Flash are priced Free
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://docs.z.ai/guides/overview/pricing](https://docs.z.ai/guides/overview/pricing)
- **Checked:** 2026-12-04

### Cohere (trial key)

- **What you get:** A free trial API key, created automatically with your account
- **Limits:** 1,000 API calls a month; chat 20 requests/min
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Trial keys are not permitted for production or commercial use
- **Official:** [https://docs.cohere.com/docs/rate-limits](https://docs.cohere.com/docs/rate-limits)
- **Checked:** 2026-12-04

### NVIDIA NIM

- **What you get:** Free NIM API endpoints for NVIDIA Developer Program members
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** For prototyping
- **Official:** [https://docs.api.nvidia.com/nim/docs/product](https://docs.api.nvidia.com/nim/docs/product)
- **Checked:** 2026-12-04

### Kilo Gateway (:free models)

- **What you get:** Some models at no cost, usable without an account
- **Limits:** Anonymous: 200 requests per hour per IP
- **Card:** Not needed for anonymous use of free models (no account)
- **Phone:** Not needed for anonymous use of free models (no account)
- **Watch out:** The free list changes; NVIDIA free endpoints are trial only, so send nothing personal or confidential
- **Official:** [https://kilo.ai/docs/gateway/models-and-providers](https://kilo.ai/docs/gateway/models-and-providers)
- **Checked:** 2026-12-04

### Ollama on your own hardware

- **What you get:** Run open models locally
- **Limits:** No usage cap; speed depends on your machine
- **Card:** None needed: it runs on your hardware
- **Phone:** None needed: it runs on your hardware
- **Official:** [https://ollama.com/pricing](https://ollama.com/pricing)
- **Checked:** 2026-12-04

## Trials and one-time credits

### Cerebras

- **What you get:** $5 in free credits for new accounts
- **Limits:** Credits expire 30 days after they are granted; no permanently free tier
- **Card:** Required: a verified payment method
- **Phone:** Not stated on the official pages we read
- **Official:** [https://inference-docs.cerebras.ai/support/rate-limits](https://inference-docs.cerebras.ai/support/rate-limits)
- **Checked:** 2026-12-04

### Alibaba Cloud Model Studio

- **What you get:** A free quota per model, typically 1 million tokens
- **Limits:** Valid for 90 days; Singapore region only
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** When the quota runs out billing switches to pay-as-you-go unless you enable Free Quota Only (disabled by default); re-registering a new account does not grant a new quota
- **Official:** [https://www.alibabacloud.com/help/en/model-studio/new-free-quota](https://www.alibabacloud.com/help/en/model-studio/new-free-quota)
- **Checked:** 2026-12-04

### SiliconFlow

- **What you get:** $1 in free credits to start
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.siliconflow.com/pricing](https://www.siliconflow.com/pricing)
- **Checked:** 2026-12-04

## On many old lists, but retired or not free for API use

- **Mistral:** Free mode has no API usage. You can create API keys, but model requests fail until you enable pay-as-you-go with prepaid credits or move to a Pro, Education or Team plan. ([source](https://docs.mistral.ai/admin/billing-usage/usage-limits), checked 2026-12-04)
- **Together AI:** No free trial: a minimum $15 credit purchase is required. ([source](https://docs.together.ai/docs/billing-credits), checked 2026-12-04)
- **Hugging Face Inference Providers:** Monthly credits for free users: None. Buy credits or upgrade to PRO. ([source](https://huggingface.co/docs/inference-providers/pricing), checked 2026-12-04)
- **GitHub Models:** Retired: fully retired as of July 30, 2026. ([source](https://docs.github.com/en/github-models), checked 2026-12-04)

Corrections and updates: [join the channel](https://t.me/+NIpC1LxUO6xjMTQ1)
