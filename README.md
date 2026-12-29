# Free AI API tiers and free LLM credits, checked against official pages

Every entry below was read on the vendor's own pages. "Not stated" means the pages we read do not say; we do not guess. Latest check: 2026-12-29. Limits change at any time, so open the official page before you rely on one.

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
- **Checked:** 2026-12-29

### Groq

- **What you get:** Free plan API access to open models
- **Limits:** Example, openai/gpt-oss-120b: 10 requests/min, 100 requests/day, 8K tokens/min, 200K tokens/day
- **Card:** Needed to upgrade to the paid Developer tier; the pages we read do not ask for one on the free tier
- **Phone:** Not stated on the official pages we read
- **Official:** [https://console.groq.com/docs/rate-limits](https://console.groq.com/docs/rate-limits)
- **Checked:** 2026-12-29

### Cloudflare Workers AI

- **What you get:** 10,000 Neurons per day at no charge
- **Limits:** Resets daily at 00:00 UTC; past the limit further operations fail with an error
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Some models require a paid billing method
- **Official:** [https://developers.cloudflare.com/workers-ai/platform/pricing/](https://developers.cloudflare.com/workers-ai/platform/pricing/)
- **Checked:** 2026-12-29

### OpenRouter (:free models)

- **What you get:** Models whose ID ends in :free
- **Limits:** With less than 10 credits purchased: 20 requests/min and 50 requests/day; with at least 10: 1000 requests/day
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** A negative credit balance can block free models too
- **Official:** [https://openrouter.ai/docs/api\_reference/limits](https://openrouter.ai/docs/api_reference/limits)
- **Checked:** 2026-12-29

### Z.ai

- **What you get:** GLM-4.7-Flash, GLM-4.5-Flash and GLM-4.6V-Flash are priced Free
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://docs.z.ai/guides/overview/pricing](https://docs.z.ai/guides/overview/pricing)
- **Checked:** 2026-12-29

### Cohere (trial key)

- **What you get:** A free trial API key, created automatically with your account
- **Limits:** 1,000 API calls a month; chat 20 requests/min
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Trial keys are not permitted for production or commercial use
- **Official:** [https://docs.cohere.com/docs/rate-limits](https://docs.cohere.com/docs/rate-limits)
- **Checked:** 2026-12-29

### NVIDIA NIM

- **What you get:** Free NIM API endpoints for NVIDIA Developer Program members
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** For prototyping
- **Official:** [https://docs.api.nvidia.com/nim/docs/product](https://docs.api.nvidia.com/nim/docs/product)
- **Checked:** 2026-12-29

### Kilo Gateway (:free models)

- **What you get:** Some models at no cost, usable without an account
- **Limits:** Free model rate limits: per account when signed in, per IP address when anonymous
- **Card:** Not needed for anonymous use of free models (no account)
- **Phone:** Not needed for anonymous use of free models (no account)
- **Watch out:** The free list changes; NVIDIA free endpoints are trial only, so send nothing personal or confidential
- **Official:** [https://kilo.ai/docs/gateway/models-and-providers](https://kilo.ai/docs/gateway/models-and-providers)
- **Checked:** 2026-12-29

### Ollama on your own hardware

- **What you get:** Run open models locally
- **Limits:** No usage cap; speed depends on your machine
- **Card:** None needed: it runs on your hardware
- **Phone:** None needed: it runs on your hardware
- **Official:** [https://ollama.com/pricing](https://ollama.com/pricing)
- **Checked:** 2026-12-29

### Vercel AI Gateway

- **What you get:** $5 of AI Gateway credit included every month on the free tier
- **Limits:** A subset of models only; lower per-model rate limits (429 when exceeded); the credit starts with your first request
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Buying credits moves your team to the paid tier
- **Official:** [https://vercel.com/docs/ai-gateway/pricing](https://vercel.com/docs/ai-gateway/pricing)
- **Checked:** 2026-12-29

### Voyage AI (embeddings and rerank)

- **What you get:** The first 200 million tokens free on voyage-4 embedding models, per account
- **Limits:** One-time per account, then billed per token; rerank-3 also has 200 million free tokens
- **Card:** Not needed for the free tokens; adding one raises rate limits and the free tokens still apply
- **Phone:** Not stated on the official pages we read
- **Watch out:** Embeddings and reranking only, no chat models
- **Official:** [https://docs.voyageai.com/docs/pricing](https://docs.voyageai.com/docs/pricing)
- **Checked:** 2026-12-29

### Modal

- **What you get:** $30 of free credits every month on the $0 Starter plan
- **Limits:** Usable for compute and Modal's model APIs; Starter allows 250 containers and 10 GPUs at once; usage beyond the credits is billed
- **Card:** Required: a payment method on file to use Modal
- **Phone:** Not stated on the official pages we read
- **Watch out:** You are auto-charged monthly for usage beyond the credits; set a spend budget
- **Official:** [https://modal.com/pricing](https://modal.com/pricing)
- **Checked:** 2026-12-29

### AssemblyAI (speech-to-text)

- **What you get:** A free tier for its speech-to-text API
- **Limits:** Up to 185 hours of pre-recorded and up to 333 hours of streaming transcription
- **Card:** Not needed
- **Phone:** Not stated on the official pages we read
- **Watch out:** Speech and audio models only, then pay-as-you-go
- **Official:** [https://www.assemblyai.com/pricing](https://www.assemblyai.com/pricing)
- **Checked:** 2026-12-29

### Fireworks AI (serverless training promo)

- **What you get:** Free serverless training promo: Train Inkling 2 Small and GLM-5.3-Flash for free through January 7
- **Limits:** Billed per 1M tokens you prefill, sample and train; repeated prefixes bill 80% off
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** Banner says FREE THROUGH JANUARY 7 with no year — re-check the pricing page before you build on it.
- **Official:** [https://fireworks.ai/pricing](https://fireworks.ai/pricing)
- **Checked:** 2026-12-29

### Exa (search API for AI)

- **What you get:** Starter Free: $10 credits a month plus a $10 bonus on signup
- **Limits:** Starter Free includes 10 Search QPS and up to 100 results per search; about 2,500 Lite searches per month
- **Card:** No payment method required on Starter Free
- **Phone:** Not stated on the official pages we read
- **Official:** [https://exa.ai/pricing](https://exa.ai/pricing)
- **Checked:** 2026-12-29

### Firecrawl (web scraping API)

- **What you get:** Free plan: 1,000 credits every month, refreshed monthly
- **Limits:** Free plan covers 500 searches or 1,000 pages scraped with 2 concurrent requests
- **Card:** No credit card required
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.firecrawl.dev/pricing](https://www.firecrawl.dev/pricing)
- **Checked:** 2026-12-29

### Jina Reader (URL -\> LLM text)

- **What you get:** Both are available at r.jina.ai and s.jina.ai with a free API key (10M tokens)
- **Limits:** Reader: 20 RPM without a key, 500 RPM free/paid, 5,000 RPM premium; per-key free 100 RPM / 100K TPM; IP-based limit: 10,000 requests per 60 seconds
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** The free 10M tokens are for non-commercial use only (CC-BY-NC)
- **Official:** [https://jina.ai/reader](https://jina.ai/reader)
- **Checked:** 2026-12-28

### Tavily (search API for agents)

- **What you get:** Free plan: 1,000 credits per month
- **Limits:** Search and Extract on the free plan; no credit card required
- **Card:** No credit card required
- **Phone:** Not stated on the official pages we read
- **Official:** [https://docs.tavily.com/documentation/api-credits](https://docs.tavily.com/documentation/api-credits)
- **Checked:** 2026-12-29

### Speechmatics (speech-to-text API)

- **What you get:** Self-serve: start free with $100 in credits
- **Limits:** Free tier: 2 concurrent Real-time sessions (paid self-serve: 50); first 1 million characters free (about 20 hours of speech); API access pauses once credits run out
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.speechmatics.com/pricing](https://www.speechmatics.com/pricing)
- **Checked:** 2026-12-29

### Upstage (Solar models)

- **What you get:** Every agent includes 10 free runs to test with real documents
- **Limits:** Free runs come without a credit card; prepaid plans get a +10% bonus and default Tier 1 rate limits
- **Card:** No credit card required
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.upstage.ai/pricing](https://www.upstage.ai/pricing)
- **Checked:** 2026-12-29

## Trials and one-time credits

### Cerebras

- **What you get:** $5 in free credits for new accounts
- **Limits:** Credits expire 30 days after they are granted; no permanently free tier
- **Card:** Required: a verified payment method
- **Phone:** Not stated on the official pages we read
- **Official:** [https://inference-docs.cerebras.ai/support/rate-limits](https://inference-docs.cerebras.ai/support/rate-limits)
- **Checked:** 2026-12-29

### Alibaba Cloud Model Studio

- **What you get:** A free quota per model, typically 1 million tokens
- **Limits:** Valid for 90 days; Singapore region only
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Watch out:** When the quota runs out billing switches to pay-as-you-go unless you enable Free Quota Only (disabled by default); re-registering a new account does not grant a new quota
- **Official:** [https://www.alibabacloud.com/help/en/model-studio/new-free-quota](https://www.alibabacloud.com/help/en/model-studio/new-free-quota)
- **Checked:** 2026-12-29

### SiliconFlow

- **What you get:** $1 in free credits to start
- **Limits:** Not stated on the official pages we read
- **Card:** Not stated on the official pages we read
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.siliconflow.com/pricing](https://www.siliconflow.com/pricing)
- **Checked:** 2026-12-29

### AI21 (Jamba models)

- **What you get:** $10 in trial credits
- **Limits:** Valid for 7 days
- **Card:** Not needed
- **Phone:** Not stated on the official pages we read
- **Official:** [https://www.ai21.com/pricing/](https://www.ai21.com/pricing/)
- **Checked:** 2026-12-29

### Deepgram (speech-to-text, text-to-speech)

- **What you get:** $200 in free credit
- **Limits:** No expiration, no minimums; then pay-as-you-go
- **Card:** Not needed
- **Phone:** Not stated on the official pages we read
- **Watch out:** Speech, voice agent and audio models only
- **Official:** [https://deepgram.com/pricing](https://deepgram.com/pricing)
- **Checked:** 2026-12-29

### Google Cloud Free Trial

- **What you get:** $300 Welcome credit for new Google Cloud accounts
- **Limits:** Valid for 90 days
- **Card:** Needed: a credit card or other payment method; some countries also verify a bank account
- **Phone:** Not stated on the official pages we read
- **Watch out:** For sign-ups or upgrades on or after November 16, 2026 the $300 can't pay for Gemini platform (Vertex AI) services, and it never covers Gemini API costs in AI Studio. For free Gemini, use the AI Studio free tier instead.
- **Official:** [https://docs.cloud.google.com/free/docs/free-cloud-features](https://docs.cloud.google.com/free/docs/free-cloud-features)
- **Checked:** 2026-12-29

## On many old lists, but retired or not free for API use

- **SambaNova Cloud:** The docs still list a Free Tier for accounts with no payment method, but the maintainer of a public free-API list reported on December 22, 2026 that a new account without a card got error 402 (PAYMENT\_METHOD\_REQUIRED) on two models. We have not tested it ourselves, so we no longer list it as free. ([source](https://docs.sambanova.ai/docs/en/models/rate-limits), checked 2026-12-24)
- **Mistral:** Free mode has no API usage. You can create API keys, but model requests fail until you enable pay-as-you-go with prepaid credits or move to a plan that includes API usage: Pro or Team. ([source](https://docs.mistral.ai/admin/billing-usage/usage-limits), checked 2026-12-29)
- **Together AI:** No free trial: a minimum $15 credit purchase is required. ([source](https://docs.together.ai/docs/administration/credits), checked 2026-12-29)
- **Chutes:** Prepaid balance: add credits in Billing and pay per request; no free tier listed. ([source](https://chutes.ai/pricing), checked 2026-12-29)
- **Hugging Face Inference Providers:** Monthly credits for free users: None. Buy credits or upgrade to PRO. ([source](https://huggingface.co/docs/inference-providers/pricing), checked 2026-12-29)
- **GitHub Models:** Retired: fully retired as of July 30, 2026. ([source](https://docs.github.com/en/github-models), checked 2026-12-29)
- **xAI (Grok API):** Prepaid credits: auto top-up charges $25 when the available balance falls below $10; monthly invoiced billing is disabled by default; prepaid purchases currently go through Guest Checkout due to regulatory requirements. ([source](https://docs.grok.com/console/billing), checked 2026-12-29)
- **DeepSeek:** No free tier listed: DeepSeek charges per token; off-peak rates are half of the peak rates (peak hours 01:00 - 04:00 and 06:00 - 10:00 UTC, Monday through Friday). ([source](https://api-docs.deepseek.com/quick_start/pricing), checked 2026-12-29)
- **Fireworks AI (serverless inference):** Serverless pay-per-token from $0.05 / 1M input tokens; cached input billed at half price or less, with no write fee; monthly spend limits and Auto Reload. ([source](https://fireworks.ai/pricing), checked 2026-12-29)
- **DeepInfra:** No free tier listed: per-token rates, e.g. DeepSeek-V4.1-Flash-1017 at $0.098 per million input tokens (1024k context). ([source](https://deepinfra.com/pricing), checked 2026-12-29)

## Recent changes, from official changelogs

### Gemini API: old model names now route to newer models

Google's Gemini API changelog: since December 1, 2026, API requests to gemini-2.5-flash automatically route to gemini-3.5-flash-lite, and requests to gemini-2.5-pro route to gemini-3.8-flash; gemini-2.5-flash-lite is not deprecated and remains available. From December 15, 2026, Gemini 4 Argon can no longer be selected in Google AI Studio and API requests to gemini-4-argon route to gemini-4-carbon.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Effective December 1, 2026, API requests to gemini-2.5-flash automatically route to gemini-3.5-flash-lite” / “API requests to gemini-2.5-pro automatically route to gemini-3.8-flash” / “gemini-2.5-flash-lite is not deprecated and remains available through the API” / “Effective December 15, 2026, Gemini 4 Argon will no longer be available to select in Google AI Studio” / “All API requests to gemini-4-argon will automatically route to gemini-4-carbon”
- **Checked:** 2026-12-29

### Gemini API: newest image model has no free tier

Google's Gemini API changelog: Gemini Nano Banana 3 (gemini-nano-banana-3), generally available since December 8, 2026, runs on the paid tier only (no Free tier). The earlier gemini-nano-banana-2.1 remains available with no announced shutdown date.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Gemini Nano Banana 3 (gemini-nano-banana-3) generally available (GA)” / “on the paid tier (no Free tier) for image generation and editing” / “December 8, 2026” / “gemini-nano-banana-2.1 remains available with no announced shutdown date”
- **Checked:** 2026-12-29

### Gemini API: Lyria RealTime shuts down December 15

Google's Gemini API changelog: lyria-realtime-exp, the only model on the Live Music API, shuts down on December 15, 2026. API requests won't automatically reroute: Live Music sessions will fail with WebSocket close errors and REST calls will return HTTP 4xx errors. There is no drop-in real-time streaming replacement; for non-real-time music Google points to lyria-3.5 or lyria-3-clip-preview.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “lyria-realtime-exp is deprecated and will shut down on December 15, 2026” / “API requests won't automatically reroute” / “Live Music sessions will fail with WebSocket close errors, and REST calls to lyria-realtime-exp will return HTTP 4xx errors” / “lyria-realtime-exp is the only model on the Live Music API” / “There is no drop-in real-time streaming replacement” / “use the lyria-3.5 or lyria-3-clip-preview models” / “Remove or disable Live Music API and live.music.connect calls before December 15, 2026”
- **Checked:** 2026-12-29

### Gemini API: search grounding defaults to 1,500 requests/day per project

AI Studio rate-limits docs: grounding with Google Search on Gemini 3 and newer models is subject to a default limit of 1,500 requests per day (RPD) per project on the Gemini Developer API; spend tiers run from $10 to $200; RPD quotas reset at midnight Pacific time and limits apply per project, not per API key.

- **Official page:** [https://aistudio.google.com/docs/rate-limits](https://aistudio.google.com/docs/rate-limits)
- **The page says:** “Grounding with Google Search on Gemini 3 and newer models is subject to a default limit of 1,500 requests per day (RPD) per project on the Gemini Developer API” / “\| Tier 1 \| $10 \| \| Tier 2 \| $200 \| \| Tier 3 \| $200 \|” / “Requests per day (RPD) quotas reset at midnight Pacific time.” / “Rate limits are applied per project, not per API key.”
- **Checked:** 2026-12-29

### Gemini Live 1 (gemini-live-1) is GA on the free tier

Gemini API changelog: Gemini Live 1 (gemini-live-1), the production real-time conversational audio and video model, is generally available on both the Free and Paid tiers, with 70+ languages and over 2,000 preset voices.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Gemini Live 1 (gemini-live-1) generally available (GA): Released Gemini Live 1, our production real-time conversational audio and video model on both the Free and Paid tiers.” / “70+ languages, and over 2,000 preset voices.” / “gemini-4-live remains active”
- **Checked:** 2026-12-29

### Gemini Live Duplex 1 (v1beta): full-duplex live model on the free tier

Gemini API changelog, December 16, 2026: Gemini Live Duplex 1 (gemini-live-duplex-1) is released on v1beta via the Live Interactions API (WebRTC and WebSocket only), on both the Free and Paid tiers with tiered concurrent-session caps. It listens, sees live 1 FPS camera or screen video, and speaks on one continuous full-duplex timeline.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Released Gemini Live Duplex 1 on v1beta via the Live Interactions API (WebRTC and WebSocket only; available on both the Free and Paid tiers with tiered concurrent-session caps, not for always-on applications)” / “Listens, sees live 1 FPS camera or screen video, thinks asynchronously, and speaks on one continuous full-duplex timeline” / “December 16, 2026 {\#12-16-2026}”
- **Checked:** 2026-12-29

### Gemini Decision 2: zero-output-token yes/no decisions on v1beta

Gemini API changelog, December 15, 2026: Gemini Decision 2 (gemini-decision-2) is released alongside Gemini Decision 1 on the Decisions API (v1beta). It evaluates text, images, video, audio and PDFs with zero output tokens, returning yes/no (noul) probabilities across \[0, 1\] and score confidence.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Released Gemini Decision 2 alongside Gemini Decision 1 on the Decisions API (v1beta). Gemini Decision 2 evaluates text, images, video, audio, and PDFs with zero output tokens, returning yes/no (noul) probabilities across \[0, 1\] and score confidence that reflects how tightly predictions cluster around score” / “December 15, 2026 {\#12-15-2026}”
- **Checked:** 2026-12-29

### Lyria 4 is GA: paid tier only, $0.10 per request, 48 kHz stereo

Gemini API changelog, December 15, 2026: Lyria 4 (lyria-4) is generally available on the paid tier only (no free tier) at $0.10 per request, including each edit turn. It generates 48 kHz stereo full-length songs (roughly 45 seconds to 5 minutes); every output embeds SynthID audio watermarking and provenance metadata.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Released Lyria 4 (lyria-4) on the paid tier (no free tier) at $0.10 per request, including each edit turn” / “Lyria 4 generates 48 kHz stereo full-length songs (roughly 45 seconds to 5 minutes) with default MP3 output and opt-in uncompressed 48 kHz WAV output, and adds: \* Instrumental audio references: Condition new songs” / “lyria-3.5 and lyria-3-clip-preview remain available (including for image-to-music and 30-second clips)” / “December 15, 2026 {\#12-15-2026}” / “Lyria 4 (lyria-4) generally available (GA): Released Lyria 4 (lyria-4) on the paid tier (no free tier) at $0.10 per request, including each edit turn”
- **Checked:** 2026-12-29

### Gemini Transcribe 1: 8-hour audio, 8-speaker diarization, 37% cheaper

Gemini API changelog, December 10, 2026: Gemini Transcribe 1 (gemini-transcribe-1) is a drop-in upgrade from gemini-3.5-transcribe on the Interactions API and generateContent. It supports up to 8 hours of audio with word-level timestamps, 8-speaker diarization (up to 15 minutes), a 1,000-term custom vocabulary and up to 93 languages; paid-tier pricing is 37% lower than gemini-3.5-transcribe ($1.25 audio input / $7.50 text output per 1M tokens, ~$0.0032/min).

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Released Gemini Transcribe 1 on the Interactions API and generateContent API as a drop-in upgrade from gemini-3.5-transcribe. Supports up to 8 hours of audio and word-level timestamps, 8-speaker diarization (up to 15 minutes), 1,000-term custom vocabulary, up to 93 languages, and Smart transcription with voice editing” / “Paid-tier pricing is 37% lower than gemini-3.5-transcribe ($1.25 audio input / $7.50 text output per 1M tokens, ~$0.0032/min)” / “December 10, 2026 {\#12-10-2026}”
- **Checked:** 2026-12-29

### Gemini Transcribe Live 1: telephony transcription on the Live API

Gemini API changelog, December 10, 2026: Gemini Transcribe Live 1 (gemini-transcribe-live-1) is a drop-in upgrade from gemini-3.5-transcribe-live on the Gemini Live API, with improved 8 kHz and 16 kHz telephony accuracy, a 1,000-term custom vocabulary, 88 languages and sessions up to 10 minutes.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Released Gemini Transcribe Live 1 on the Gemini Live API as a drop-in upgrade from gemini-3.5-transcribe-live. Delivers lower turn-taking latency, improved 8 kHz (audio/pcm;rate=8000) and 16 kHz (audio/pcm;rate=16000) telephony and noisy-environment accuracy, 1,000-term custom vocabulary, 88 languages, and Smart transcription with multi-turn voice editing across sessions up to 10 minutes” / “December 10, 2026 {\#12-10-2026}”
- **Checked:** 2026-12-29

### Gemini 4 caching repriced: 1.25x cache writes from January 12, 2027

Gemini API changelog, December 11, 2026: starting January 12, 2027, cache writes on all Gemini 4 models cost 1.25x the service tier's base input rate; in exchange, prompt caching becomes more predictable with a default minimum 5-minute TTL for the 95% read discount (0.05x).

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Starting January 12, 2027, cache writes on all Gemini 4 models cost 1.25x your service tier's base input rate. In exchange, prompt caching becomes more predictable with a default minimum 5-minute TTL for the 95% read discount (0.05x)” / “December 11, 2026 {\#12-11-2026}”
- **Checked:** 2026-12-29

### Gemini 4 Carbon/Argon standard pricing: intro rates ended November 30, 2026

Gemini API changelog, December 1, 2026: the introductory pricing period for Gemini 4 Carbon (gemini-4-carbon) and Gemini 4 Argon (gemini-4-argon) ended on November 30, 2026. Standard paid-tier rates are now $4.00 per 1M input tokens, $20.00 per 1M output tokens (including thinking tokens) and $0.20 per 1M cached input tokens.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “The introductory pricing period for Gemini Carbon (gemini-4-carbon) and Gemini 4 Argon (gemini-4-argon) ended on November 30, 2026.” / “Standard paid-tier rates are now $4.00 per 1M input tokens, $20.00 per 1M output tokens (including thinking tokens), and $0.20 per 1M cached input tokens, with corresponding Batch, Flex, and Priority rates” / “gemini-4-argon is deprecated and is no longer available to select in Google AI Studio. Effective December 15, 2026, API requests to gemini-4-argon from existing projects automatically route to gemini-4-carbon at Gemini Carbon rates” / “December 1, 2026 {\#12-01-2026}” / “December 15, 2026 {\#12-15-2026}”
- **Checked:** 2026-12-29

### gemini-omni-1.1-flash deprecated; requests route to 1.2

Gemini API changelog, December 10, 2026: gemini-omni-1.1-flash is deprecated and no longer selectable in Google AI Studio; from December 10, 2026 API requests to it route to gemini-omni-1.2-flash at Gemini Omni 1.2 Flash rates.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “gemini-omni-1.1-flash is deprecated and is no longer available to select in Google AI Studio. Effective December 10, 2026, API requests to gemini-omni-1.1-flash route to gemini-omni-1.2-flash at Gemini Omni 1.2 Flash rates” / “December 10, 2026 {\#12-10-2026}”
- **Checked:** 2026-12-29

### Durable implicit caching (SSD) on Gemini 4 models: 12 hours

Gemini API changelog, December 4, 2026: Gemini 4 models can now store evicted implicit cache prefixes in encrypted durable storage (SSD) for up to 12 hours, at no extra storage fee. Projects with an approved zero data retention (ZDR) exception remain on in-memory caching.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Gemini 4 models can now store evicted implicit cache prefixes in encrypted durable storage (SSD) for up to 12 hours to increase cache hit rates, at no extra storage fee. Projects with an approved zero data retention (ZDR) exception remain on in-memory caching” / “December 4, 2026 {\#12-04-2026}”
- **Checked:** 2026-12-29

### Mid-conversation system instructions (public preview, v1beta)

Gemini API changelog, December 3, 2026: the Interactions API supports mid-conversation system instructions in public preview via system\_input steps (v1beta) — send new system instructions or update function tools (added\_tools / removed\_tools) mid-conversation without invalidating the prompt cache. Works with Gemini 4 models (gemini-4-carbon, gemini-4-neon, gemini-4-hydrogen).

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “The Interactions API now supports system\_input steps (v1beta). Send new system instructions or update function tools (added\_tools and removed\_tools) mid-conversation without invalidating the prompt cache. Mid-conversation system instructions work with Gemini 4 models (gemini-4-carbon, gemini-4-neon, and gemini-4-hydrogen) in the Interactions API” / “December 3, 2026 {\#12-03-2026}”
- **Checked:** 2026-12-29

### Gemini Helium is GA, free tier included

Gemini API changelog, December 18, 2026: Gemini Helium (gemini-helium), successor to gemini-4-hydrogen, is generally available on both the free and paid tiers in Google AI Studio and the Gemini API (Interactions API and generateContent). It provides a unified 1M-token context window with a 64K-token per-request default and five configurable thinking levels (minimal, low, medium, high default, and xhigh).

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “gemini-helium) on both the free and paid tiers in Google AI Studio and the Gemini API (across both the Interactions API and generateContent). Succeeding gemini-4-hydrogen” / “unified 1M-token context window (with a 64K-token per-request default), five configurable thinking levels (minimal for near-off thinking, low, medium, high default, and xhigh)” / “December 18, 2026 {\#12-18-2026}”
- **Checked:** 2026-12-29

### Automatic video processing mode ("auto")

Gemini API changelog, December 18, 2026: generateContent gained a video processing mode "auto" (media\_processing="AUTO") so the server routes short clips through static processing and long videos through agentic processing without client-side duration checks. Supported Google GenAI SDK versions default to "auto" on gemini-helium.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Added "auto" (media\_processing="AUTO" on generateContent) video processing so the server routes short clips through static processing and long videos through agentic processing without client-side duration checks” / “Supported Google GenAI SDK versions default to "auto" on gemini-helium” / “default "auto" video processing, and streamlined default PDF page-image extraction (page\_image only by default” / “December 18, 2026 {\#12-18-2026}”
- **Checked:** 2026-12-29

### Live Interactions API: WebRTC and WebSocket streaming

Gemini API changelog, December 16, 2026: the Live Interactions API added real-time WebRTC (/v1beta/interactions/{id}:webrtc) and WebSocket (wss://generativelanguage.googleapis.com/v1beta/interactions/live) streaming with interaction-scoped ephemeral auth\_tokens, plus InteractionWebRTCTransport in @google/genai.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Added real-time WebRTC (/v1beta/interactions/{id}:webrtc) and WebSocket (wss://generativelanguage.googleapis.com/v1beta/interactions/live) streaming with interaction-scoped ephemeral auth\_tokens and InteractionWebRTCTransport in @google/genai” / “Gemini Live Duplex 1 on v1beta via the Live Interactions API (WebRTC and WebSocket only; available on both the Free and Paid tiers with tiered concurrent-session caps, not for always-on applications). Listens, sees live 1 FPS camera or screen video, thinks asynchronously, and speaks on one continuous full-duplex timeline” / “December 16, 2026 {\#12-16-2026}”
- **Checked:** 2026-12-29

### Managed Agents Dashboard in Google AI Studio

Gemini API changelog, December 8, 2026: Google AI Studio launched a Managed Agents Dashboard (Observe \> Agents) to observe, configure, trigger and debug API-deployed Gemini Managed Agents per Google Cloud project — inspect multi-turn Interactions (tool calls and token usage), edit configuration inline, manage Cron and Webhook triggers, browse /workspace files and verify outbound allowlists and bound credentials.

- **Official page:** [https://aistudio.google.com/docs/changelog](https://aistudio.google.com/docs/changelog)
- **The page says:** “Launched the Managed Agents Dashboard (Observe \> Agents) to observe, configure, trigger, and debug API-deployed Gemini Managed Agents per Google Cloud project” / “Inspect multi-turn Interactions (including tool calls and token usage), edit Configuration inline, manage Cron and Webhook Triggers (and run scheduled triggers on demand), browse /workspace files in Files & environment, and verify outbound allowlists and bound credentials in Network & credentials” / “December 8, 2026 {\#12-08-2026}”
- **Checked:** 2026-12-29

### OpenRouter: free models 50 req/day, 1000 with 10+ credits

OpenRouter FAQ: free-model rate limits depend on purchased credits — without a purchase, free models are limited to 50 API requests per day total; having purchased at least 10 credits raises the free-model limit to 1000 requests per day. The Free Models Router (openrouter/free) picks a free model automatically.

- **Official page:** [https://openrouter.ai/docs/faq](https://openrouter.ai/docs/faq)
- **The page says:** “These models have low rate limits (50 requests per day total) and are usually not suitable for production use.” / “If you have purchased at least 10 credits, your free model rate limit will be 1000 requests per day.” / “You can also use the Free Models Router (openrouter/free) to automatically select a free model for your requests.”
- **Checked:** 2026-12-29

### Cerebras: $5 free credits for new accounts (30 days)

Cerebras rate-limits doc: new accounts receive $5 in free credits after adding a verified payment method; the credits expire 30 days after they are granted and work across all public models, with a separate Free Trial limit table while the credits last.

- **Official page:** [https://inference-docs.cerebras.ai/support/rate-limits](https://inference-docs.cerebras.ai/support/rate-limits)
- **The page says:** “New accounts receive $5 in free credits after adding a verified payment method. These credits expire 30 days after they're granted and can be used across all public models” / “These limits apply while you use the $5 in Free Trial credits.”
- **Checked:** 2026-12-29

### Groq: published Free Plan limit table (RPM/RPD/TPM)

Groq's rate-limits doc publishes per-model Free Plan limits (RPM, requests per day, TPM, tokens per day) alongside Developer Plan limits — e.g. the canopylabs speech models list 10 RPM / 100 RPD on the free plan; limits are measured in RPM, RPD, TPM, TPD plus audio-seconds buckets for speech models.

- **Official page:** [https://console.groq.com/docs/rate-limits](https://console.groq.com/docs/rate-limits)
- **The page says:** “Free Plan Limits Developer Plan Limits” / “Rate limits are measured in: RPM: Requests per minute RPD: Requests per day TPM: Tokens per minute TPD: Tokens per day” / “canopylabs/orpheus-arabic-saudi 10 100 1.2K 3.6K”
- **Checked:** 2026-12-29

### Mistral: Free mode is the default for new accounts

Mistral subscriptions doc: available plans are Free mode, Pro, Max, Team and Enterprise; Free mode is the default state for new accounts, and paid plans add seats, features and included monthly usage.

- **Official page:** [https://docs.mistral.ai/admin/billing-usage/subscriptions](https://docs.mistral.ai/admin/billing-usage/subscriptions)
- **The page says:** “Available plans include Free mode, Pro, Max, Team, and Enterprise. Free mode is the default state for new accounts. Paid plans add seats, features, and included monthly usage.”
- **Checked:** 2026-12-29

### AI21: Jamba Mini $0.2/$0.4 per 1M tokens; free trial $10 for 7 days

AI21 pricing page: the free trial gives $10 credits for 7 days with no credit card needed; Jamba Mini is $0.2 per 1M input tokens and $0.4 per 1M output tokens, Jamba Large is $2 per 1M input and $8 per 1M output.

- **Official page:** [https://www.ai21.com/pricing/](https://www.ai21.com/pricing/)
- **The page says:** “Pricing - Cost-Effective, Transparent Pricing for AI Products \| AI21” / “Free Trial $10 credits for 7 days. No credit card needed” / “Jamba Mini Efficient & lightweight model for a wide range of tasks $0.2 / 1M input tokens $0.4 / 1M output tokens” / “Jamba Large The most powerful and efficient long context model $2 / 1M input tokens $8 / 1M output tokens”
- **Checked:** 2026-12-29

### Chutes: prepaid credits, per-token rates, usage page

Chutes pricing page: add prepaid credits and requests draw from the balance at the selected model's rate; language models list separate input and output prices per million tokens, and the usage page shows requests, token totals and metered spend.

- **Official page:** [https://chutes.ai/pricing](https://chutes.ai/pricing)
- **The page says:** “Add prepaid credits and pay the selected model's rate as you make requests.” / “Language models list separate input and output prices per million tokens.” / “Your usage page shows requests, token totals and metered spend.”
- **Checked:** 2026-12-29

Corrections and updates: [join the channel](https://t.me/+NIpC1LxUO6xjMTQ1)
