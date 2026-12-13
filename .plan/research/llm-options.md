# LLM options: free APIs vs local 12 GB GPU (researched 2026-12-12)

Deeper follow-up on throughput and Polish quality: [llm-capacity.md](llm-capacity.md).

## Free remote APIs

| Provider | Free tier? | Limits | JSON / structured output | OpenAI-compatible base URL | Notes |
|---|---|---|---|---|---|
| Google Gemini (AI Studio) | Yes | Free limits are per project and shown in AI Studio — https://aistudio.google.com/docs/rate-limits | JSON Schema subset — https://aistudio.google.com/docs/structured-output | `https://generativelanguage.googleapis.com/v1beta/openai/` — https://aistudio.google.com/docs/openai | Free models: Flash / Flash-Lite family, Gemma 4 — https://aistudio.google.com/docs/pricing. The EEA rule: "You may use only Paid Services when making API Clients available to users in the European Economic Area", and for EEA users the free tier gets paid-tier data terms — https://aistudio.google.com/docs/terms |
| Groq | Yes ("Free Plan") | Shown in the console — https://console.groq.com/docs/rate-limits | `json_object` on all models; strict `json_schema` on gpt-oss and qwen3.8-27b — https://console.groq.com/docs/structured-outputs | `https://api.groq.com/openai/v1` | Logs inputs for up to 30 days — https://console.groq.com/docs/your-data |
| OpenRouter `:free` | Yes | 20 RPM; 50 requests/day, or 1000/day after $10 total credit purchases — https://openrouter.ai/docs/api-reference/limits | Depends on the provider; use `require_parameters: true` — https://openrouter.ai/docs/features/structured-outputs | `https://openrouter.ai/api/v1` | The model list changes often |
| Cloudflare Workers AI | Yes | 10,000 neurons/day, roughly 400–500 small calls on Gemma 4 26B A4B / Qwen3 30B A3B (estimate) — https://developers.cloudflare.com/workers-ai/platform/pricing/ | JSON mode with no schema guarantee — https://developers.cloudflare.com/workers-ai/features/json-mode/ | `…/accounts/{id}/ai/v1` | |
| Mistral | ❌ no free API — https://docs.mistral.ai/deployment/ai-studio/tier | | | | |
| Cerebras | ❌ 30-day trial only — https://inference-docs.cerebras.ai/support/rate-limits | | | | |
| GitHub Models | ❌ retired 2026-07-30 — https://docs.github.com/en/github-models/use-github-models/prototyping-with-ai-models | | | | |

## Local serving on a 12 GB NVIDIA GPU

**Ollama** is recommended.
- **API:** OpenAI-compatible `/v1/chat/completions` — https://docs.ollama.com/api/openai-compatibility
- **Structured output:** JSON-schema via `format`/`response_format` — https://docs.ollama.com/capabilities/structured-outputs
- **Settings to know** — https://docs.ollama.com/faq
  - It binds to 127.0.0.1 by default; set `OLLAMA_HOST=0.0.0.0`.
  - Default context is 4096 tokens; set `OLLAMA_CONTEXT_LENGTH`.
  - The docs mention no built-in authentication.

**Alternatives:**
- **llama.cpp `llama-server`:** has `--api-key`, `--json-schema` and GBNF grammars — https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- **vLLM:** too heavy for 12 GB.
- **LM Studio:** headless server mode is available.

### Candidate models

| Model | Quant | Weights | VRAM with 8–16K context (estimate) | Notes |
|---|---|---|---|---|
| Bielik 11B v3.2 Instruct | Q5_K_M | 7.91 GB | ~9.5–11 GB | Polish-focused, Apache 2.0 — https://huggingface.co/speakleash/Bielik-11B-v3.2-Instruct-GGUF |
| Gemma 4 12B-it | QAT Q4_0 | 6.98 GB | ~8.5–10 GB | 140+ languages, tool use — https://huggingface.co/google/gemma-4-12B-it-qat-q4_0-gguf |
| Qwen3.5-9B | Q6_K | 7.46 GB | ~9–11 GB | Turn thinking off (`enable_thinking: false`) for JSON — https://huggingface.co/Qwen/Qwen3.5-9B |
| Ministral 3 14B | Q4_K_M | 8.24 GB | ~10–11.5 GB | Native JSON — https://huggingface.co/mistralai/Ministral-3-14B-Instruct-2512 |

## Remote access to the PC
- **Tailscale (recommended):** the free Personal plan is for non-commercial use — https://tailscale.com/pricing. Tailscale Serve keeps the service inside your tailnet — https://tailscale.com/kb/1312/serve
- **Cloudflare Tunnel:** needs a domain on Cloudflare — https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/
- **Plain port forwarding:** not recommended, because Ollama has no auth.

## Switching providers
Every option above speaks OpenAI Chat Completions.
- **Recommended:** use the official `openai` SDK with a configurable `base_url` — https://github.com/openai/openai-python — validate every reply with Pydantic, retry once, and keep a fallback chain.
- **LiteLLM** is an alternative, but its PyPI releases were compromised in 2026 (secondary: Snyk, BleepingComputer). Pin versions if you use it.
