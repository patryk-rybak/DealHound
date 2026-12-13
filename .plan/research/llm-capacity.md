# LLM capacity and quality research for DealHound

Researched 2026-12-12. Scope: local 11–14B models on one 12 GB NVIDIA GPU (RTX 3060 12GB or RTX 4070 12GB), Ollama or llama.cpp serving, and free remote fallbacks.

Notation: **[fact]** comes from a cited primary source. **[inference]** is my own estimate or reading. Confidence is marked as High, Med, or Low.

---

## TL;DR

- **Best Polish model that fits in 12 GB: Bielik-11B-v3.2-Instruct.** On EuroEval's Polish generative leaderboard it scores 1.86 (mean rank; lower is better). The other candidates score: Gemma-4-12B-it 2.07, Ministral-3-14B-Instruct 2.25, Qwen3.5-9B 2.29. Bielik is the only one of the four in the same rank bucket as gemma-4-31B-it and gpt-oss-120b. Its Q4_K_M GGUF is 6.72 GB and is not gated.
- **JSON reliability.** Ollama and llama.cpp both use grammar-constrained decoding, and current Ollama runs `llama-server` internally. The output is syntactically valid JSON that follows the schema's *supported subset*, provided generation is not cut off. Unsupported schema keywords are **silently skipped**, and the values themselves are not guaranteed to be correct. You still need to validate and retry.
- **Throughput.** Estimates: about 7–10 s per call (1.5k tokens in, 300 out) on an RTX 3060, and about 5–7 s on an RTX 4070. That is roughly 8–12k calls/day of capacity, so a few hundred calls/day is easy (≤ 1 h of GPU time per day).
- **Two models at once don't fit in 12 GB** (Bielik Q4_K_M 6.7 GB + Gemma 4 12B QAT 7.2 GB, plus KV cache). Ollama swaps them automatically. Each swap costs a few seconds from NVMe (estimate). A single model is simpler and sufficient.
- **Gemini free tier.** Google's docs no longer publish free-tier numbers for Flash or Flash-Lite. A third-party measurement from Sep 2026 found Flash at 5 RPM / 20 RPD and Flash-Lite at 15 RPM / 500 RPD. The EEA clause is confirmed verbatim, as is a separate "no personal information in Unpaid Services" rule. Both matter if the demo is offered to other people in Poland.
- **Hybrid fallback is feasible** using one OpenAI-compatible client, a health check, and a schema restricted to the common subset (see section 6).

---

## 1. Polish quality

### 1.1 EuroEval: Polish generative leaderboard (most current source; includes all four candidates)

Source: [euroeval.com/leaderboards/Monolingual/polish](https://euroeval.com/leaderboards/Monolingual/polish/). The page is rendered with JS. I read the underlying data bundles (`/assets/polish_generative_simplified-*.js` and `/assets/polish_generative-*.js`) on 2026-12-12. The score is a mean rank: **lower is better**. The first column is the rank bucket.

| Bucket | Model | Mean rank score | Params | Notes |
|---|---|---|---|---|
| 2 | gemini-3.6-flash (zero-shot) | 1.64 ± 0.12 | – | remote |
| 3 | gemini-3.1-flash-lite-preview (zero-shot) | 1.83 ± 0.11 | – | remote |
| 4 | **speakleash/Bielik-11B-v3.2-Instruct** | **1.86 ± 0.00** | 11.2B | same bucket as gemma-4-31B-it (1.89) and gpt-oss-120b (1.87) |
| 5 | Bielik-11B-v3.1-Instruct | 1.99 | 11.2B | |
| 5 | **google/gemma-4-12B-it** | **2.07 ± 0.14** | 12.0B | |
| 5 | gemini-3.5-flash-lite (zero-shot) | 2.07 ± 0.12 | – | remote |
| 6 | Qwen3-14B (no-thinking) | 2.21 | 14.8B | |
| 6 | Bielik-11B-v3.0-Instruct | 2.17 | 11.2B | |
| 6 | gpt-oss-20b (medium) | 2.17 | 20.9B | used for the Groq fallback |
| 7 | **mistralai/Ministral-3-14B-Instruct-2512** | **2.25 ± 0.15** | 13.9B | |
| 7 | **Qwen/Qwen3.5-9B** | **2.29 ± 0.17** | 9.7B | thinking model |
| 8 | PLLuM-12b-nc-instruct-2507 | 2.43 | 12.2B | non-commercial licence |
| 8 | gemma-3-12b-it | 2.38 | 12.2B | |

Per-task scores for the candidates (first metric / second metric, from the same bundle):

| Task (PL) | Bielik v3.2 | Gemma-4-12B-it | Ministral-3-14B | Qwen3.5-9B | Gemini 3.5 Flash-Lite |
|---|---|---|---|---|---|
| Sentiment | 98.8 / 99.0 | 98.5 / 98.8 | 87.1 / 87.3 | 91.8 / 92.5 | 75.4 / 71.7 |
| NER (extraction-like) | 57.8 / 42.8 | **67.4 / 65.4** | 39.8 / 22.6 | 50.6 / 44.3 | 57.0 / 43.4 |
| Linguistic acceptability | **59.1** / 78.6 | 54.4 / 77.0 | 42.5 / 71.2 | 50.6 / 74.9 | 65.0 / 82.2 |
| Reading comprehension | **67.6 / 44.7** | 49.2 / 24.8 | 45.7 / 25.0 | 29.5 / 20.0 | 45.2 / 23.8 |
| Summarization | 23.2 | 20.2 | **25.1** | 20.2 | 22.9 |
| Knowledge | 52.2 / 64.5 | 53.7 / 65.3 | 55.2 / 66.5 | **69.2 / 76.8** | 71.5 / 78.5 |
| Common-sense reasoning | 43.9 / 73.4 | 43.2 / 72.1 | 49.1 / 74.9 | **57.3 / 80.4** | 43.3 / 72.5 |

Reading for DealHound **[inference, Med]**:
- Bielik is clearly strongest at reading comprehension (judging a listing against criteria) and at linguistic acceptability (natural, grammatical Polish for seller messages and negotiation).
- Gemma 4 12B is clearly strongest at NER, which is the closest proxy for pulling fields out of seller replies.
- Qwen3.5-9B wins on knowledge and reasoning but is weak on Polish reading comprehension.

Caveats:
- Bielik's EuroEval rows show "± 0.00", and the bundle's per-task sample counts are 256 for Bielik versus 2560 for most other models. Bielik was evaluated with fewer samples, so its confidence interval is unknown. **Confidence: Med.**
- EuroEval evaluates full-precision checkpoints, not Q4 GGUFs.

### 1.2 Open PL LLM Leaderboard (SpeakLeash): stale for 2026 models

Source: [HF Space speakleash/open_pl_llm_leaderboard](https://huggingface.co/spaces/speakleash/open_pl_llm_leaderboard). The results dataset `speakleash/open_pl_llm_leaderboard_results` is private (HTTP 401). I read the table from the running Gradio app's `/config` (the 5-shot table, 670 rows). The Space was last modified 2026-02-27. **There are no rows for Bielik v3.2, Gemma 4, Qwen3.5, or Ministral 3.**

Useful rows (5-shot average; higher is better):

| Model | Average |
|---|---|
| gemma-3-27b-it | 66.48 |
| Bielik-11B-v3.0-Instruct | 65.93 |
| **Bielik-11B-v3.0-Instruct Q4_K_M GGUF** | **65.91** |
| Bielik-11B-v3.0-Instruct Q8_0 GGUF | 65.82 |
| Qwen3-14B | 62.24 |
| gemma-3-12b-it | 62.20 |
| Mistral-Nemo-Instruct-2407 | 55.27 |
| Qwen3-8B | 55.78 |

**Key takeaway [fact]:** Q4_K_M quantization of Bielik 11B v3.0 lost only 0.02 points against the full model. This supports running Bielik at Q4_K_M on 12 GB. **[inference]** v3.2 shares the v3.0 architecture, so it is likely just as robust.

### 1.3 Bielik 11B v3.2 practical facts

- Licence Apache-2.0. Context length 32768 (GGUF `llama.context_length`). Architecture: llama-arch, 50 layers, 32 heads / 8 KV heads, hidden size 4096. These were read from the GGUF header. [fact]
- The base repo [speakleash/Bielik-11B-v3.2-Instruct](https://huggingface.co/speakleash/Bielik-11B-v3.2-Instruct) is **gated**. The [GGUF repo](https://huggingface.co/speakleash/Bielik-11B-v3.2-Instruct-GGUF) is **not gated** (HF API `gated: false`). File sizes: Q4_K_M 6.72 GB, Q5_K_M 7.91 GB, Q6_K 9.16 GB, Q8_0 11.87 GB. Suggested command: `ollama run hf.co/speakleash/Bielik-11B-v3.2-Instruct-GGUF:Q4_K_M`. [fact]
- The ollama.com namespace `SpeakLeash/` has v3.1 but not yet v3.2 ([ollama.com/SpeakLeash](https://ollama.com/SpeakLeash)). [fact as of 2026-12-12]
- The chat template is a 63 KB Jinja ChatML variant. It has `reasoning_effort` (`none` by default, which emits a closed `<think></think>` pair; `low`…`max` opens thinking). By default it also prepends a "provider system prompt". The model card says request-level `response_format` does not reach the template. [fact, from GGUF metadata and model card]

### Answer to Q1

**Bielik-11B-v3.2-Instruct is the best Polish model at ≤ 12 GB** (High confidence for writing and reading-comprehension tasks). Gemma-4-12B-it is a close second and is better at extraction/NER (Med confidence). Ministral-3-14B and Qwen3.5-9B are behind for Polish.

---

## 2. JSON reliability (grammar-constrained decoding)

### 2.1 What is guaranteed

- **Ollama ≥ 0.40 runs `llama-server` internally.** Its source says: *"For structured output, a JSON schema is passed to llama-server via its json_schema field … A format that applies after a response's thinking is sent as a grammar built around the GBNF llama-server itself derives from the schema."* ([ollama/llm/llama_server.go](https://github.com/ollama/ollama/blob/main/llm/llama_server.go)). So Ollama and llama.cpp behave the same way: JSON Schema is converted to GBNF and decoding is constrained token by token. [fact]
- **llama.cpp supports only a subset of JSON Schema** ([grammars/README.md](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)). [fact]
  - Supported: `type`, `properties`, `required`, `items`, `enum`, `minItems`/`maxItems`, `minLength`/`maxLength`, and `pattern` (only if anchored `^…$`).
  - `additionalProperties` defaults to **false**.
  - Not supported or broken: mixing `properties` with `anyOf`/`oneOf` in the same type, `prefixItems`, nested `$ref`, remote `$ref`, `minimum`/`maximum` on non-integers, `uri`/`email` formats, `patternProperties`, `uniqueItems`, `contains`, `not`, `if`/`then`/`else`.
  - Quote: **"Unsupported features are skipped silently."**
  - Quote: *"The JSON schema is only used to constrain the model output and is not injected into the prompt"*. You must describe the format in the prompt.
- Ollama docs: *"It is ideal to also pass the JSON schema as a string in the prompt to ground the model's response."* They also recommend temperature 0. ([docs.ollama.com/capabilities/structured-outputs](https://docs.ollama.com/capabilities/structured-outputs)) [fact]

**[inference, High]** The grammar guarantees well-formed JSON that matches the supported part of the schema **only if generation ends normally**. Three cases break that:
- `num_predict` / `max_tokens` cuts the output off, which produces truncated JSON.
- The prompt overflows the context. Ollama then truncates the *input* and logs `"truncating input prompt"` ([llama_server.go](https://github.com/ollama/ollama/blob/main/llm/llama_server.go)), and the default `num_ctx` is 4096 ([Ollama FAQ](https://docs.ollama.com/faq)).
- A schema keyword is skipped silently.

Field *values* (for example a wrong price, or a made-up "missing info" item) are never guaranteed. Always validate with Pydantic or Zod and retry once.

### 2.2 Known caveats

- **Thinking models plus `format`:** [ollama/ollama#14645](https://github.com/ollama/ollama/issues/14645), "format is ignored when think is disabled for qwen3.5 series". Templates that inject an empty `<think></think>` meant Ollama never started the grammar mask, and the output came back as prose. The bug persisted from 0.17.6 through 0.30.x. The fix was PR #15901, confirmed fixed in **0.31.2**. Release notes: v0.31.2 *"Fixed structured output for thinking models when thinking is disabled"*; v0.34.4 *"Structured outputs on thinking models now apply in a single pass"* ([releases](https://github.com/ollama/ollama/releases)). [fact]
  **This applies to Bielik v3.2**, whose template emits exactly that closed `<think></think>` pair by default [inference, Med]. **Use Ollama ≥ 0.34.4** (latest is v0.40.22, 2026-12-05) and test `format` with Bielik before relying on it.
- **Bielik chat template under Ollama:** for HF GGUFs, Ollama either uses a Go renderer or lets the runner render the GGUF's embedded Jinja. `/api/show` reports `template_source` (`gguf_chat_template` = embedded Jinja) ([openapi.yaml](https://github.com/ollama/ollama/blob/main/docs/openapi.yaml)). The SpeakLeash v3.1 Ollama page recommends a minimal Modelfile with `PARAMETER stop "<|im_end|>"`, `PARAMETER stop "<|im_start|>"`, `temperature 0.1` and no TEMPLATE ([ollama.com/SpeakLeash/bielik-11b-v3.1-instruct](https://ollama.com/SpeakLeash/bielik-11b-v3.1-instruct)). [fact] **Action:** run `ollama show --verbose` and check `template_source`.
- **Gemma 4 on Ollama** uses a built-in Go renderer, chosen by size ([renderer_resolution.go](https://github.com/ollama/ollama/blob/main/server/renderer_resolution.go)), and a gemma4-specific `format` fix shipped in v0.21.1 (#14645 thread). [fact]
- **llama-server directly:** use `response_format: {"type":"json_schema","json_schema":{"schema":…}}` on `/v1/chat/completions`, or `-j/--json-schema` for a server-wide default. `--reasoning-budget 0` disables thinking. `--chat-template-kwargs '{"reasoning_effort":"none"}'` passes Bielik's template switch ([server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)). [fact]

### Answer to Q2

The JSON is syntactically guaranteed, and conforms to the schema *within the supported subset*, when generation finishes normally. Values are not guaranteed, and unsupported keywords are dropped silently. Use a recent Ollama (≥ 0.34.4) and validate everything app-side.

---

## 3. Throughput on RTX 3060 12GB and RTX 4070 12GB

### 3.1 Measured reference points (Llama-2 7B Q4_0, 3.56 GiB, llama-bench)

| GPU | pp512 (t/s) | tg128 (t/s) | Source |
|---|---|---|---|
| RTX 3060 12GB, CUDA, FA on | 2407.67 | 76.92 | [llama.cpp #15013 scoreboard](https://github.com/ggml-org/llama.cpp/discussions/15013) (build baa9255) |
| RTX 3060 12GB, CUDA, FA on, Nov 2025 build | 2452.67 | 78.19 | same thread, comment by pebaryan |
| RTX 3060 12GB, WSL2, Aug 2026 | 2407.93 | 75.58 | same thread (grgsim). Note: idle Windows GPU load cut tg by about 12% |
| RTX 4070 12GB, Vulkan coopmat2, FA on | 4293.57 | 91.49 | [llama.cpp #10879 Vulkan scoreboard](https://github.com/ggml-org/llama.cpp/discussions/10879) |
| RTX 4070 Ti SUPER 16GB, CUDA, FA on | 7612 | 132.85 | #15013 (upper bound, for comparison) |

There is no plain RTX 4070 entry on the CUDA scoreboard. Its Vulkan number is used as a proxy; CUDA on Ada is usually equal or faster. [inference]

### 3.2 Scaled estimate for an 11–12B Q4 model **[inference, Med]**

Token generation is memory-bandwidth bound, so it scales roughly with weight size: 3.56 GiB → 6.26 GiB (Bielik Q4_K_M) is a factor of about 0.57. Prompt processing is compute bound and scales roughly with parameter count: 6.7B → 11.2B is a factor of about 0.6.

| | RTX 3060 12GB | RTX 4070 12GB |
|---|---|---|
| Generation, Bielik 11B Q4_K_M | ~38–44 t/s | ~48–55 t/s |
| Prompt processing | ~1,200–1,450 t/s | ~2,300–2,600 t/s |
| **One DealHound call (1.5k in + 300 out)** | **~1.2 s + ~7.5 s ≈ 8–10 s** | **~0.6 s + ~6 s ≈ 6–7 s** |
| Sequential capacity / day | ~8,500 calls | ~12,000 calls |

Gemma-4-12B QAT (7.2 GB on Ollama) would be about 10% slower than Bielik Q4_K_M. Third-party aggregator sites show 28–34 t/s for 12B Q4 models on a 3060 ([bestllmfor.com](https://bestllmfor.com/guide/llm-rtx-3060-12gb/), [gemma4all.com](https://gemma4all.com/blog/gemma-4-on-rtx-3060)). Those are low-trust sources, but they are consistent with the estimate within about 25%.

VRAM budget for Bielik Q4_K_M at 8k context [inference, High]:
- Weights: 6.7 GB.
- KV cache (f16, 2 × 50 layers × 8 KV heads × 128 dims × 2 B ≈ 0.2 MB/token): about 1.7 GB.
- Compute buffers: about 0.5 GB.
- **Total ≈ 9 GB, which fits.** Q5_K_M (7.9 GB) also fits at 8k context (about 10 GB) on a headless or light desktop.

### Answer to Q3

At a few hundred calls/day, the GPU is busy for **under 1 hour/day** on either card. Capacity is not a concern. The thing that actually affects user-facing latency is the 6–10 s per call, plus the model load on the first call after idle (see section 4).

---

## 4. Two models on 12 GB with Ollama swapping

- [fact] [Ollama FAQ](https://docs.ollama.com/faq):
  - `OLLAMA_MAX_LOADED_MODELS` defaults to 3 × the number of GPUs.
  - *"When using GPU inference new models must be able to completely fit in VRAM to allow concurrent model loads."* Otherwise requests are queued while idle models are unloaded.
  - `keep_alive` defaults to 5 min. `-1` keeps a model loaded forever and `0` unloads it immediately. The per-request API value overrides `OLLAMA_KEEP_ALIVE`.
  - `OLLAMA_NUM_PARALLEL` defaults to 1 on CUDA, and `OLLAMA_MAX_QUEUE` defaults to 512.
  - `OLLAMA_KV_CACHE_TYPE=q8_0` halves KV memory, with flash attention.
- Sizes [fact, ollama.com tags]: Bielik Q4_K_M 6.72 GB + gemma4:12b-it-qat 7.2 GB = 13.9 GB of weights alone, which is **more than 12 GB, so they cannot be co-resident**. Bielik plus qwen3.5:9b (6.6 GB) does not fit either.
- Swap cost [inference, Med]: loading 6.7–7.2 GB from NVMe (2–3.5 GB/s), or from the OS page cache if RAM ≥ 32 GB, plus CUDA graph and KV allocation, takes about **3–8 s per swap**. A SATA SSD would take about 15 s, and an HDD more than 60 s. Ollama reports the real figure as `load_duration` in each response ([openapi.yaml](https://github.com/ollama/ollama/blob/main/docs/openapi.yaml)). Measure it on the target PC.
- Alternative: `llama-server` router mode (`--models-dir`, `--models-max`, `--models-memory-margin` for LRU unloading) does the same job without Ollama ([server README](https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md)). [fact]

### Answer to Q4

It is possible, but each switch between the two models costs several seconds. Interleaved pipelines (assess → write message → extract) would swap on almost every step. **Recommendation: one model (Bielik v3.2) for all five tasks, with `keep_alive: -1`.** Add Gemma 4 12B only if a small golden-set test shows Bielik's extraction (tasks 2 and 4) is weak. In that case, batch jobs per model, for example run all listing assessments first and all message writing afterwards.

---

## 5. Gemini API free tier

### 5.1 Limits

- [fact] The official rate-limits page ([ai.google.dev → aistudio.google.com/docs/rate-limits](https://aistudio.google.com/docs/rate-limits)) **no longer lists free-tier RPM/RPD for Flash or Flash-Lite text models**. It points to "View your active rate limits in AI Studio". Other points on that page:
  - Limits are *"applied per project, not per API key"*.
  - RPD resets at midnight Pacific.
  - *"Specified rate limits are not guaranteed and actual capacity may vary."*
- [fact] The pricing page ([aistudio.google.com/docs/pricing](https://aistudio.google.com/docs/pricing)) shows Free Tier "Free of charge" for `gemini-3.8-flash`, `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-flash-lite`, `gemini-3-flash-preview`, and `gemini-2.5-flash-lite`. "Used to improve our products": **Yes** on free, No on paid.
- [third-party, Med-Low] A measurement published 2026-09-02 read the limits from 429 `QuotaFailure` bodies on a fresh project ([aiplug.work](https://aiplug.work/en/blog/gemini-free-tier-limits)):
  - Flash (3.5/3.6/3.7/3-preview): **5 RPM, 20 RPD**.
  - Flash-Lite (3.5/3.1): **15 RPM, 500 RPD**.
  - Other blogs agree (Flash 20 RPD, Flash-Lite 500 RPD) ([imisofts](https://imisofts.com/blog/gemini-api-free-tier-limits/), [aifreeapi](https://www.aifreeapi.com/en/posts/gemini-api-rate-limits-per-tier)).
  - Check the live values in AI Studio.
- [fact] On Gemini 3+, reasoning **cannot be turned off** ([OpenAI-compat docs](https://aistudio.google.com/docs/openai): "Reasoning cannot be turned off for Gemini 3 or Gemini 4 models"). Use `reasoning_effort: "minimal"` and leave headroom in `max_tokens`.

**[inference]** Flash at 20 RPD is too small to be DealHound's fallback. Flash-Lite at about 500 RPD covers "a few hundred calls/day" if the PC is off for a whole day. Its Polish quality is on par with or better than local: 3.1-flash-lite-preview scores 1.83 and 3.5-flash-lite 2.07 on EuroEval.

### 5.2 EEA clause: confirmed

From the [Gemini API Additional Terms](https://aistudio.google.com/docs/terms), effective 23 March 2026, section "Use Restrictions":
> "You may only access the Services (or make API Clients available to users) within an available region. You may use only Paid Services when making API Clients available to users in the European Economic Area, Switzerland, or the United Kingdom."

Also from the "Unpaid Services" section: Google uses submitted content *"to provide, improve, and develop"* products; *"human reviewers may read, annotate, and process your API input and output"*; and **"Do not submit sensitive, confidential, or personal information to the Unpaid Services."** Age requirement: 18+.

**[inference, Med; not legal advice]**
- A single developer in Poland calling the free tier from their **own** backend for their **own** use is arguably not "making API Clients available to users". The clause targets distributing an app to EEA users.
- If DealHound is demoed or deployed for **other people** in Poland (classmates, testers, public URL), the conservative reading is that the free tier is not allowed for them. You would need billing enabled (Paid Services), or a non-Google fallback.
- Separately, OLX listings and seller replies can contain personal data (names, phone numbers). The "no personal information" rule plus human review means you should **strip PII before sending to any free tier**, or use only the local model for seller-reply extraction (task 4).

---

## 6. Hybrid fallback design (home PC off → free remote API)

Feasible. Every candidate exposes an OpenAI-compatible `/chat/completions`, so one client with a per-provider `base_url`, `model`, and schema adapter works:
- Ollama: `/v1`.
- llama-server: `/v1`.
- Gemini: `https://generativelanguage.googleapis.com/v1beta/openai/`.
- Groq, OpenRouter, Cloudflare Workers AI.

**Per-provider structured-output differences [fact]:**

| Provider | Mechanism | Guarantee | Gotchas |
|---|---|---|---|
| Ollama / llama-server | GBNF from JSON Schema ([grammars README](https://github.com/ggml-org/llama.cpp/blob/master/grammars/README.md)) | Syntax yes. Schema only within the supported subset. | Unsupported keywords skipped silently; `additionalProperties` defaults to false; schema not injected into the prompt |
| Gemini (native or OpenAI-compat) | Schema compiled to a state machine ([structured-output docs](https://aistudio.google.com/docs/structured-output)) | Syntactically valid JSON. Semantics not guaranteed. | Supports `prefixItems`, `$ref`, nullable via type arrays. **Strips** `minLength`/`maxLength`, `minProperties`, `uniqueItems`, `contains`. Overly complex schemas get `400 INVALID_ARGUMENT`. OpenAI-compat layer is "still in beta". |
| Groq | `strict: true` only on gpt-oss-20b/120b, qwen3.8-27b, muse-spark-open ([docs](https://console.groq.com/docs/structured-outputs)) | Strict: "never errors or produces invalid JSON". Best-effort: may return **HTTP 400** "Generated JSON does not match the expected schema". | Strict needs **every property in `required`** (optional = `["string","null"]`) and `additionalProperties:false` on every object. Other models offer only `json_object` mode. |
| OpenRouter `:free` | Per-endpoint support ([docs](https://openrouter.ai/docs/guides/features/structured-outputs)) | "Exact compliance is not guaranteed on every endpoint" | Set `provider.require_parameters: true`. Limits: 20 RPM; 50 RPD (<10 credits ever bought) or 1000 RPD (≥10) ([limits](https://openrouter.ai/docs/api/reference/limits)) |
| Cloudflare Workers AI | `response_format: json_schema` on a short model list ([docs](https://developers.cloudflare.com/workers-ai/features/json-mode/)) | "Workers AI can't guarantee…" Returns error "JSON Mode couldn't be met". | No streaming in JSON mode. The supported list is old models (llama-3.x-8B/70B, hermes-2-pro). Free tier is 10,000 neurons/day ([pricing](https://developers.cloudflare.com/workers-ai/platform/pricing/)). For gemma-3-12b that is about 62 neurons per DealHound call, so ~160 calls/day [inference]. |

Groq Developer-plan base limits ([rate-limits](https://console.groq.com/docs/rate-limits); the page labels them "base limits for the Developer plan", so the free-plan numbers are unconfirmed): gpt-oss-20b at 30 RPM, 1K RPD, 8K TPM, 200K TPD. That is about 110 DealHound calls/day before the TPD limit [inference]. gpt-oss-20b's Polish score is 2.17–2.67 on EuroEval, below Bielik.

**Design recommendations [inference, High]:**
1. **One "portable" schema dialect.**
   - Use: `type`, `properties`, `required` listing **all** keys (nullable via `["T","null"]`), `additionalProperties:false`, `enum`, `items`, `minItems`/`maxItems`.
   - Avoid: `$ref`, `oneOf`/`anyOf` mixed with properties, `pattern`, `format`, string-length and number bounds.
   - This subset is accepted by llama.cpp, Gemini and Groq-strict alike.
2. **Always validate** with Pydantic/Zod after every provider, then retry once on failure with the validation error appended, then move to the next provider.
3. **Health check plus circuit breaker.**
   - Probe `GET /api/version` (Ollama) or `/health` (llama-server) with a 1–2 s timeout, and cache the result for about 30 s.
   - On connection refused or timeout, route to the fallback.
   - Use long request timeouts (≥ 60 s) for local calls, because the first call after idle includes the model load.
4. **Reachability.** If the backend is not on the home PC, the home GPU needs a private tunnel (for example Tailscale or Cloudflare Tunnel). Do not expose Ollama's port publicly.
5. **Provider-specific knobs:** Gemini 3 needs `reasoning_effort:"minimal"` and a generous `max_tokens`. Local Bielik needs `num_ctx: 8192` and `temperature` 0–0.2 for JSON tasks. Put the schema text in the prompt for every provider.
6. **Quota awareness:** count daily calls per provider (Gemini RPD resets at midnight Pacific; OpenRouter per UTC day), and degrade gracefully, for example by queueing non-urgent assessments until the PC is back.
7. **Privacy:** before any free remote call, redact phone numbers and e-mail addresses (and ideally names) from seller replies.

---

## 7. Recommendation table

| # | Task | Primary (home PC) | Remote fallback (PC off) | Notes |
|---|---|---|---|---|
| 1 | Free-text PL spec → JSON criteria | Bielik-11B-v3.2 Q4_K_M via Ollama `format`=schema, temperature 0 | Gemini 3.5/3.1 Flash-Lite (OpenAI-compat, `json_schema`) | Low volume; validate enums and units |
| 2 | Assess listing vs criteria → JSON incl. missing info | Bielik v3.2 (best PL reading comprehension) | Gemini Flash-Lite → Groq gpt-oss-20b (`strict`) | Longest prompt (≤ ~2k tokens); `num_ctx` 8192 |
| 3 | Polite PL message to seller | Bielik v3.2 (best PL linguistic acceptability) | Gemini Flash-Lite | Plain text, no schema needed |
| 4 | Extract answers from PL seller reply → JSON | Bielik v3.2; A/B test Gemma-4-12B-it QAT (best PL NER) | Gemini Flash-Lite **after PII redaction** | If Gemma wins clearly, batch task-4 jobs to avoid swaps |
| 5 | PL price negotiation | Bielik v3.2 | Gemini Flash-Lite | Keep hard price limits in code, not in the LLM |

Serving: Ollama ≥ 0.34.4 (current v0.40.22), `keep_alive: -1`, `OLLAMA_CONTEXT_LENGTH=8192` or per-request `num_ctx`, flash attention on. Alternative: `llama-server -hf speakleash/Bielik-11B-v3.2-Instruct-GGUF:Q4_K_M -c 8192 --chat-template-kwargs '{"reasoning_effort":"none"}'`.

---

## 8. Is anything here a blocker?

**No hard blockers.** The local path works on either GPU with large headroom. Soft blockers and risks:

1. **Gemini free tier and the EEA clause (soft blocker for a public demo).** If anyone other than the developer uses DealHound from Poland, the Terms require Paid Services. Mitigations: enable billing (Flash-Lite is cheap), use a non-Google fallback, or accept "local only, retry later" when the PC is off. The "no personal information in Unpaid Services" rule adds a PII-redaction requirement.
2. **Ollama `format` with templates that emit `<think></think>` (Bielik v3.2, Qwen3.5).** This silently ignored the schema in Ollama 0.17–0.30. It is fixed in ≥ 0.31.2 / 0.34.4. **Pin a recent Ollama and add an integration test** that asserts JSON output from Bielik.
3. **Free-tier quotas are unofficial and can change without notice.** Google no longer documents them, and Groq's page labels its table "Developer plan". The fallback must handle 429s and keep working without any single provider.
4. **The benchmark evidence for Bielik v3.2 rests on EuroEval only**, with fewer samples than the other models; the Open PL leaderboard has not been updated since Feb 2026. **Build a 20–30-example golden set of real OLX listings and replies** and compare Bielik and Gemma 4 12B before committing. It takes about 1 hour of GPU time.
5. **Exact GPU unknown.** This does not matter for feasibility: the 3060 gives about 8–10 s/call and the 4070 about 6–7 s/call (estimates). Both fit Bielik Q4_K_M with 8k context.
6. **Ollama defaults.** The default `num_ctx` of 4096 silently truncates long prompts, and the default `keep_alive` of 5 min causes cold loads. Override both.
