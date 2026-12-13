# DealHound — architecture & implementation plan

## 1. Context

DealHound is a personal project for a computer-science course on enterprise architecture patterns (the pattern list comes from Fowler's *Patterns of Enterprise Application Architecture*, "PoEAA"). The topic is free, so the goal is something genuinely useful:

> **A "deal hunter" that buys second-hand things for me.** I describe what I want (e.g. "40–50 L mountaineering backpack, max 400 PLN, Kraków area"). DealHound periodically searches classifieds sites, uses an LLM to judge each offer against my spec, autonomously asks sellers about missing details, collects the answers, ranks the candidates and notifies me which offers are worth buying.

Several "hunts" can run at once. Each hunt tracks many offers, and each offer can have a conversation with its seller.

Constraints:
- **The LLM must be free.** Use a local model on my PC (12 GB VRAM) or a free remote API.
- **Version 1 has no mobile app.** I control DealHound with a command-line client (`dealhound …`) and get push notifications on my phone through the ntfy app, which has action buttons. **An Android app is planned for later.** Everything is designed so the app can be added without touching the backend: all user actions go through the REST API, the same contract the app will use (§12).
- **It's a small learning project.** Understandable beats perfect, and the main point is to use and *understand* the patterns.
- **Development uses Claude Code inside Orca** (orca.dev): parallel agent worktrees.
- **Owner's background:** knows Python very well, Java at a basic level, never used Kotlin or Android. That's another reason v1 is all Python.

- **Delivery:** solo, **as fast as possible**, about **3–5 h a week**, with Claude Code doing most of the coding. The course requires **working code + demo, a written report, and UML diagrams** (§18). Documents are in English.

This document is meant to be self-contained: someone new should be able to build DealHound from it.

### 1.1 Glossary

| Term | Meaning |
|---|---|
| **Hunt** | One thing I'm trying to buy, e.g. "mountaineering backpack". It has a spec, criteria, budget, location and schedule. Several hunts run independently. |
| **Spec** | The free text I write when creating a hunt. |
| **Criteria** | The structured version of the spec, derived by the LLM and editable by me: search queries, required attributes, nice-to-haves, deal-breakers. |
| **Required attribute** | A fact I must know before deciding, e.g. "capacity in litres" or "back length". |
| **Marketplace** | A classifieds website (OLX). Each marketplace is a **plugin** with a search part and a chat part (**channel**). |
| **Listing snapshot** | Raw data about one listing as a marketplace returned it, already mapped to our format. |
| **Offer** | A listing that DealHound tracks *for one hunt*, with its status, assessment and conversation. |
| **Assessment** | The LLM's verdict on an offer: score, extracted attributes, missing attributes, red flags, summary. |
| **Question round** | One message DealHound sends to a seller asking for missing attributes (max 2 per offer). |
| **Conversation** | The chat thread with the seller about one offer. |
| **Shortlist** | The best offers of a hunt (top K above a score threshold), which trigger a notification. |
| **Decision** | My action on an offer: accept, dismiss, or shortlist manually. |
| **Event / Inbox** | Timeline entries per hunt; the ones that need my attention form the inbox. |
| **Run / catch-up run** | One pass of the pipeline for one hunt. A catch-up run is the first run after the PC was off. |
| **Guardrails** | Limits on outgoing messages: daily cap, send window, max rounds, kill switch. |
| **Account** | A marketplace login DealHound uses to chat (the dedicated OLX account). |

---

## 2. Feasibility findings (researched 2026-12-12, primary sources)

The full cited reports are saved in `.plan/research/` (see §15, step 0). Key facts:

### Marketplaces

| Capability | OLX.pl | Allegro Lokalnie |
|---|---|---|
| Official API for searching others' offers | ❌ The Partner API needs company vetting (Tax ID) and only manages *your own* ads ([FAQ](https://developer.olx.pl/articles/faq)) | ❌ Lokalnie isn't in the Allegro REST API ([issue #2267](https://github.com/allegro/allegro-api/issues/2267)), and `/offers/listing` is closed to new apps ([issue #14335](https://github.com/allegro/allegro-api/issues/14335)) |
| Public search endpoint | ✅ `GET https://www.olx.pl/api/v1/offers/?query=…&offset=…&limit=…&filter_float_price:to=…` returns JSON with **full description**, params, price, location and user. [robots.txt](https://www.olx.pl/robots.txt) explicitly `Allow: /api/v1/offers/`. CloudFront/WAF, no captcha on search. The single-offer endpoint returned 403, but it isn't needed. | ✅ technically (server-rendered HTML with a schema.org JSON-LD `ItemList`, no DataDome seen), **but the Regulamin §10.10–10.11 explicitly forbids scraping and bots** ([Regulamin](https://policies.allegro.com/doc/dcea8301ef8884a642b5fa20bc118662dff352216fb43e5e2570d691eba8b83d)) |
| Official messaging for buyers | ❌ The Partner API can only reply to existing threads and has no "create thread" | ❌ A new message requires an `order` |
| Messaging via the site's **internal chat API** | ✅ **This is the method we use.** The olx.pl web app talks to `https://api.chat.olx.pl` with `Authorization: Bearer <JWT>`, `X-Site-Code: olxpl` and `X-Client` headers:<br>• `POST /api/conversations` `{ad_id, message:{message_id,text}}` starts a chat about a listing<br>• `POST /api/conversations/{id}/messages` replies<br>• `GET /api/conversations` (`X-Api-Version: 2`) reads<br>The access token lasts about 15 minutes and is renewed with a refresh token taken from a one-time manual login (the human solves the reCAPTCHA). Three 2026 open-source projects use it: [matrix-olx](https://github.com/MaximilianGaedig/matrix-olx), [mautrix-olx](https://github.com/rafalenden/mautrix-olx), [scout](https://github.com/hkubus/scout). No captcha seen in the chat code (inference). Details: `.plan/research/olx-messaging.md` | ⚠️ Chat at `/konwersacje/{offer_uuid}` requires an allegro.pl login (DataDome). Search gets a captcha (HTTP 429) after about 12–14 requests in 2.5 minutes. |
| Fallback: Playwright driving the site's pages | ⚠️ Works, but slower and more fragile (DOM). Kept only as a fallback. | — |

**Decisions:**
1. Marketplaces sit behind an abstraction (Plugin + Registry), so adding a site means adding one plugin package.
2. **OLX is the only real marketplace.** Search uses the `/api/v1/offers/` JSON endpoint. Messaging uses the internal chat API (`api.chat.olx.pl`) through plain `httpx`, so there's no browser in the normal loop. Playwright is used only for the one-time manual login that captures the refresh token.
3. **Allegro Lokalnie is dropped completely.** Its terms forbid the bots we need.
4. For safe testing and demos, there is a generic **`fake` marketplace** (Service Stub). It is not modelled on any real site and runs only in dev and tests.
5. **Fully autonomous messaging on OLX** uses **one dedicated OLX buyer account owned by the user** (not the main account). Guardrails apply (§8.3), and the ban risk is accepted.

### LLM

- **Free remote APIs that still exist** ([research](.plan/research/llm-options.md)):
  - Google Gemini Flash / Flash-Lite through its [OpenAI-compatible endpoint](https://aistudio.google.com/docs/openai). It's fine while I'm the only user; the [terms](https://aistudio.google.com/docs/terms) require the paid tier if the app is offered to EEA users.
  - Groq (free plan; strict JSON schema on gpt-oss / qwen models).
  - OpenRouter `:free` models (50 requests/day, or 1000/day after a one-time $10 top-up).
  - Cloudflare Workers AI (10k neurons/day).
  - Gone: GitHub Models (retired 2026-07-30), Mistral (no free API) and Cerebras (30-day trial only).
- **Local option: Ollama on the 12 GB PC.**
  - **Model: Bielik 11B v3.2 Instruct** (Q4_K_M at 6.7 GB, or Q5_K_M at 7.9 GB). It has the best Polish score among models that fit in 12 GB on EuroEval's Polish leaderboard: Bielik 1.86, Gemma 4 12B 2.07, Ministral 3 14B 2.25, Qwen3.5-9B 2.29 (lower is better). Gemma 4 12B is the runner-up and slightly better at extraction.
  - **One model, always loaded:** `keep_alive: -1`. Two models don't fit together, and swapping costs about 3–8 s.
  - **Ollama ≥ 0.34.4** is required, because older versions ignored the JSON schema for models like Bielik whose template inserts an empty `<think>` block.
  - **Speed:** about 6–10 s per call on an RTX 3060/4070, which is far more capacity than a few hundred calls a day need. Details: `.plan/research/llm-capacity.md`.
  - Set `OLLAMA_CONTEXT_LENGTH=16384`, because the default is only 4096.
  - Structured output via JSON schema is supported ([docs](https://docs.ollama.com/capabilities/structured-outputs)).
- **All of them speak the OpenAI Chat Completions API**, so we use the official `openai` Python SDK with a configurable `base_url`/`model`/`api_key`. Switching providers is a config change.
- **Network:** the PC and laptop (and the phone, so notification buttons can reach the API) join one **Tailscale** tailnet (free personal plan), so no ports are exposed to the internet.

---

## 3. Functional scope

### Hunts
- **H1 – Create a hunt from free text.** I write a spec plus max price, location/radius, marketplaces and check interval. The LLM derives structured **criteria**: search queries, a price range, required attributes (e.g. capacity, back length, condition), nice-to-haves and deal-breakers. The hunt is a **DRAFT** until I review and activate it.
- **H2 – Edit, pause, resume, complete or archive a hunt.** Completing it ("I bought one") stops all its activity.
- **H3 – Run active hunts on a schedule**, each at its own interval (default 30 min).

### Offers (per hunt)
- **O1 – Discover offers.** New offers are found and de-duplicated by `(marketplace, external_id)`. Offers that disappear are marked GONE.
- **O2 – Pre-filter, then assess.** A cheap deterministic pre-filter checks price range and excluded keywords. The LLM assessment then produces a match score (0–100), extracted attributes, missing required attributes, red flags and a summary.
- **O3 – Ask the seller about missing required info, autonomously.** The LLM writes one concise, polite Polish message, which the message channel sends. At most 2 question rounds per offer.
- **O4 – Process replies automatically.** Replies are polled; the LLM extracts answers, and the offer is re-assessed. No reply within 72 h means STALE, and the offer is ranked with partial info.
- **O5 – Rank complete or stale offers.** Ranking combines a deterministic score with an LLM rationale. Top candidates become **SHORTLISTED** and trigger a push notification.
- **O6 – Let me decide** through the CLI, or straight from a notification's action buttons: dismiss, accept ("I'm buying this", which can complete the hunt), or send a manual message.

### System
- **S1 – Activity timeline** per hunt (offer found, rejected, question sent, reply received, shortlisted, channel error…). Items that need my attention form an **Inbox**.
- **S2 – Push notifications** (ntfy) for shortlisted offers and "action required" (e.g. the OLX session expired or a captcha appeared).
- **S3 – Kill switch and per-channel pause; health status** (worker heartbeat, LLM reachable, channel OK).

### Stretch
- **N1 – Honest auto-negotiation.** The bot negotiates from *my* account within a target and max price I set. It may cite **real** comparable prices from offers DealHound has actually collected, never invented facts or fake buyers. Agreeing to a final price needs my confirmation (`dealhound offer accept` or a notification button).

### Explicitly out of scope
- **Multiple fake ("sock-puppet") buyer accounts** that lowball a seller to push them toward my offer. This deceives real people, it's market manipulation, and it requires automated fake-account creation that violates both sites' rules. N1 covers the legitimate version of "get a better price".
- Allegro Lokalnie (and allegro.pl) in any form: their terms (Regulamin §10.10–10.11) forbid bots. The plugin architecture lets a future, bot-permitting site be added.
- Multi-user support. DealHound is single-user with a single API token.
- **The Android app (deferred, not dropped).** §12 lists what v1 prepares for it.

---

## 4. System architecture

```
 ┌──── Laptop / PC terminal ─────────────┐         ┌──────────────── Home PC (12 GB VRAM), Docker Compose ────────────────┐
 │ `dealhound` CLI (REST client)         │  HTTPS  │  api      FastAPI REST (Remote Facade + DTOs)                         │
 ├──── Phone ────────────────────────────┤◄──────► │  worker   scheduler + hunt pipeline + OLX search/chat (httpx)         │
 │ ntfy app (push + action buttons)      │         │  postgres PostgreSQL 16                                               │
 │ [later: DealHound Android app]        │         │                                                                       │
 └──────────────── Tailscale ────────────┘         │                                                                       │
                                                   │  ollama   local LLM (GPU)            ntfy  push notifications         │
                                                   └───────────────┬───────────────────────────────┬───────────────────────┘
                                                                   │ HTTPS (httpx)                 │ optional fallback
                                                              olx.pl                     Gemini / Groq / OpenRouter (free)
```

- **Two Python processes share one codebase and one database.**
  - **api** is the *only* way in for users: the CLI now, ntfy action buttons, and the Android app later.
  - **worker** runs the autonomous loop.
  - Because both write the same rows, we need offline-concurrency patterns (§10).
- **Everything except the LLM is light.** It's a few HTTP requests per hunt per interval. A browser runs only during the one-time manual login.
- **Where it runs:** everything on the GPU PC, **only while the PC is on**. It is *not* an always-on server; see §4.1.

### 4.1 Runs only while the PC is on (catch-up scheduling)
The PC is switched on and off as usual. DealHound starts with it and catches up on whatever it missed. No custom wake-up or communication logic is needed, because existing mechanisms do the work:

1. **Starting on boot uses Docker's restart policy.** Every service in `docker-compose.yml` has `restart: unless-stopped`, which brings containers back when the Docker daemon starts ([Docker docs: restart policies](https://docs.docker.com/engine/containers/start-containers-automatically/)). The daemon itself must start at boot:
   - **The PC runs Ubuntu:** `sudo systemctl enable docker containerd`. Full setup in Appendix A.
2. **Catch-up comes from the database, not from timers.** Each hunt stores `next_run_at`, and the worker's tick asks "which hunts have `next_run_at <= now()`?".
   - After the PC has been off, every overdue hunt is due on the first tick, so it runs **once**. Missed runs are coalesced, not replayed N times.
   - Then `next_run_at = now + interval`.
   - Nothing is lost while the PC is off, because the "schedule" is just rows in Postgres. This also covers sleep/hibernate.
3. **Startup order uses Compose health checks.** The worker uses `depends_on: condition: service_healthy` on `postgres` and `ollama` (health check: `ollama list` or `GET /api/tags`). It also waits for a working internet connection before the first tick, so the catch-up run doesn't fail right after boot.
4. **Catch-up runs know about the gap.** `HuntRunner` gets `last_run_at` and computes `gap = now - last_run_at`.
   - **Search deeper** when the gap is large: up to 3 pages normally, up to 10 after a long gap, stopping at the hunt's time watermark either way. OLX caps offset at 1000.
   - **Seller replies that arrived while the PC was off** are still waiting in OLX's chat (`GET /api/conversations`), so they're simply picked up.
   - **Timeouts use wall-clock time.** The 72 h STALE rule still applies, so a seller who didn't answer during a 3-day absence is treated as non-responsive.
   - **One summary notification instead of a flood:** "Catch-up after 2 days off: 14 new offers, 3 replies, 1 shortlisted".
5. **Outgoing messages respect the send window.** If the PC is turned on at 23:00, questions to sellers stay queued (NEEDS_INFO) until the next time the PC is on within 8:00–21:00. Searching and assessing run at any hour.
6. **While the PC is off:**
   - The CLI says `server offline (last seen: …)`.
   - Notifications already delivered via ntfy.sh stay on the phone, but their action buttons only work once the PC is back on.
7. **Optional extras, not needed for v1:**
   - Run `dealhound-admin run-due` (process all due hunts, then exit) from a desktop shortcut.
   - A systemd timer with `Persistent=true`, which also triggers missed runs after boot ([systemd.timer](https://www.freedesktop.org/software/systemd/man/latest/systemd.timer.html)).
   - The always-on Raspberry Pi with Wake-on-LAN described in `.plan/research/infra-and-ops.md` remains an upgrade path if 24/7 hunting is ever wanted.
- **The laptop is for development.** It runs api, worker and postgres locally and points the LLM at the PC's Ollama over Tailscale, at the free Gemini API, or at the fake LLM.

### Layers (backend)

```
api/            Presentation   – FastAPI routers, request/response DTOs, assemblers, auth
application/    Service Layer  – use cases, Unit of Work interface, ports used by services
domain/         Domain Model   – entities, value objects, Money, special cases, state rules, ports (Separated Interface)
infrastructure/ Data source & gateways – SQLAlchemy mappers/repos/UoW, marketplace plugins, LLM gateway, notifier
worker/         Scheduler entry point (calls the Service Layer, just like the api does)
```

**Dependency rule:** `api`/`worker` → `application` → `domain` ← `infrastructure`. The domain imports nothing from the other layers. Infrastructure implements the interfaces declared in the domain/application (Separated Interface).

---

## 5. Tech stack

| Area | Choice | Why |
|---|---|---|
| Backend language | **Python 3.12**, managed with `uv` | The owner knows Python best. Best scraping and LLM libraries. |
| Web API | **FastAPI** + Pydantic v2 | Typed DTOs and automatic OpenAPI docs, which are the contract for the CLI now and the Android app later. Swagger UI at `/docs` also works as a manual admin page. |
| Persistence | **PostgreSQL 16**, **SQLAlchemy 2.x with imperative (classical) mapping**, **Alembic** migrations | Imperative mapping keeps domain classes free of ORM code, which is Fowler's Data Mapper with Metadata Mapping. |
| Scheduler | **APScheduler** in the worker, only as a one-minute tick. The actual per-hunt schedule is `hunts.next_run_at` in Postgres, which survives the PC being off and gives catch-up for free (§4.1). | Simple, no message broker, no custom wake-up logic. |
| HTTP | `httpx` | OLX search endpoint |
| Browser automation | **Playwright (Chromium)**, only for the one-time manual OLX login (refresh-token capture), plus the fallback chat channel | The chat itself is plain HTTP |
| LLM | Official `openai` SDK, configurable `base_url`; Pydantic models give the JSON schema and the validation | One code path for Ollama, Gemini, Groq and OpenRouter |
| Local LLM server | **Ollama** (GPU) | Easiest to set up |
| Push | **ntfy**: the MVP posts to an unguessable ntfy.sh topic (250 messages/day free) or a self-hosted ntfy; you install the ntfy Android app. Notifications carry **action buttons** that call the API ([ntfy action buttons](https://docs.ntfy.sh/publish/#action-buttons)). Later, the Kotlin app can receive pushes itself via UnifiedPush with ntfy as distributor. | No Firebase setup; decisions straight from the notification. |
| Tests | pytest; Postgres for integration tests via the compose service | — |
| User client (v1) | **Typer** CLI + **Rich** tables, talking to the REST API over `httpx` | Pure Python, quick to build, and it exercises exactly the contract the future app will use |
| Android (later) | Kotlin + Jetpack Compose, MVVM (see §12) | Not part of v1 |
| Networking | Tailscale on PC, laptop and phone; static Bearer token | Private by default |

---

## 6. Domain model

### Aggregates and entities
- **Hunt** (aggregate root)
  - **Fields:** `id`, `name`, `spec_text`, `criteria: HuntCriteria`, `budget: PriceRange`, `location: Location`, `radius_km`, `marketplaces: list[str]`, `interval: timedelta`, `status`, `next_run_at`, `version`.
  - **Behaviour:** `activate()`, `pause()`, `complete()`, `is_due(now)`, `schedule_next_run(now)`, `update_criteria(new, expected_version)`.
  - **Status:** `DRAFT → ACTIVE ⇄ PAUSED → COMPLETED | ARCHIVED`.
- **Offer** (aggregate root; one per hunt per external listing)
  - **Fields:** `id`, `hunt_id`, `ref: ExternalOfferRef`, `url`, `title`, `description`, `price: OfferPrice`, `seller: SellerRef`, `location`, `posted_at`, `first_seen_at`, `last_seen_at`, `status`, `assessment: Assessment | NotAssessed`, `conversation: Conversation | NoConversation`, `version`.
  - **Behaviour:** `apply_assessment(a)`, `needs_question()` (enforces the max of 2 rounds), `record_question_sent(msg)`, `record_reply(msg)`, `mark_stale(now)`, `shortlist()`, `dismiss()`, `accept()`, `mark_gone()`. Each method enforces the state machine below.
- **Conversation** (dependent of Offer)
  - **Fields:** `channel`, `external_thread_id`, `status (AWAITING_REPLY / ANSWERED / STALE)`, `question_rounds`, `messages: list[Message]`.
- **Message** (dependent of Conversation)
  - **Fields:** `direction (OUT/IN)`, `body`, `sent_at`, `external_id`.
- **HuntEvent** hierarchy (timeline and inbox)
  - **Subtypes:** `OfferDiscovered`, `OfferRejected`, `QuestionSent`, `ReplyReceived`, `OfferShortlisted`, `ActionRequired(reason)`, `HuntRunFailed`.
  - **Fields:** `requires_action`, `resolved_at`.
- **MarketplaceAccount**
  - **Fields:** `marketplace`, `label`, `session_state_path`, `status (OK / NEEDS_LOGIN / PAUSED)`, `sent_today`, `last_sent_at`.
  - It holds the rate-limiting state for the guardrails.

### Value objects (immutable, equality by value)
- `Money(amount: Decimal, currency="PLN")`: arithmetic and comparison; mixing currencies raises an error; never `float`.
- `PriceRange(min: Money | None, max: Money)`
- `Location(city, region)`
- `ExternalOfferRef(marketplace, external_id)`
- `HuntCriteria(search_queries, required: list[AttributeRequirement], nice_to_have, deal_breakers)`
- `AttributeRequirement(name, description, acceptable)`
- `Assessment(score, relevance, attributes: dict[name, AttributeValue], missing: list[name], red_flags, summary)`

### Special cases
- **`OfferPrice`** has these kinds: `FixedPrice(Money)`, `NegotiablePrice(Money)`, `FreePrice`, `ExchangeOnly` ("Zamienię") and `UnknownPrice`.
  - Each one answers `fits(budget)` and `display()`, so the code has no `if price is None` checks.
- **`NoConversation`** stands in for an offer with no seller conversation yet: `messages == []`, `status == NOT_STARTED`.
- **`NotAssessed`** stands in for an offer the LLM hasn't assessed yet.
- **`UnknownValue`** is the value of an attribute the LLM couldn't find.

### Offer state machine
```
DISCOVERED ─prefilter fail─► REJECTED
     │ assess
     ├── no match ─────────► REJECTED
     ├── complete info ────► COMPLETE ──rank──► SHORTLISTED ──user──► ACCEPTED | DISMISSED
     └── missing info ─────► NEEDS_INFO ─send─► AWAITING_REPLY ─reply─► (re-assess → COMPLETE | NEEDS_INFO | REJECTED)
                                                    └─72h no reply─► STALE ──rank──► SHORTLISTED…
any non-final ─listing disappeared─► GONE          (stretch) SHORTLISTED ─► NEGOTIATING ─► DEAL_PROPOSED ─user─► ACCEPTED
```

---

## 7. The autonomous hunt pipeline (worker)

Every minute (and right after startup) the scheduler tick calls `HuntRunner.run_due_hunts()`. After the PC has been off, every overdue hunt runs once as a catch-up run (§4.1). For each due hunt it does the following.

1. **Claim the hunt** with a lease (`lease_owner`, `lease_until = now + 10 min`), so no other tick or process runs it at the same time (§10).
2. **Discover.** For each marketplace in the hunt:
   1. Look up the `MarketplacePlugin` in the `MarketplaceRegistry`.
   2. Call `search(criteria.search_queries, budget, location)`. This yields `ListingSnapshot` DTOs, produced by the plugin's Mapper from raw JSON or HTML.
   3. Upsert by `ExternalOfferRef`: new snapshots become DISCOVERED offers (and an `OfferDiscovered` event); for known ones, update `last_seen_at`; offers missing from the last 3 runs become GONE.
3. **Assess** each DISCOVERED offer:
   1. Run the deterministic pre-filter (budget, deal-breaker keywords).
   2. Call `llm.assess_offer(criteria, offer, known_answers)`.
   3. Pass the result to `offer.apply_assessment()`, which moves the offer to REJECTED, COMPLETE or NEEDS_INFO.
4. **Ask.** For each NEEDS_INFO offer:
   1. Call `llm.draft_question(criteria, offer, missing)`.
   2. Send it through `channel.send(offer, text)`, subject to the guardrails.
   3. Call `offer.record_question_sent()`, giving AWAITING_REPLY.
5. **Ingest replies.**
   1. Call `channel.fetch_new_messages()` once per marketplace account and match messages to conversations by thread or offer.
   2. Call `llm.extract_answers(...)`, then `offer.record_reply()`, and re-assess the offer.
6. **Time out** offers that have waited too long with `mark_stale()`.
7. **Rank** the COMPLETE and STALE offers of the hunt:
   1. Compute a deterministic score: the LLM score weighted by price within budget, nice-to-haves and red flags.
   2. Call `llm.explain_ranking(top_n)` for the rationale.
   3. Shortlist the top K (default 3) above a threshold, then emit an `OfferShortlisted` event and an ntfy push.
8. **Finish:** call `hunt.schedule_next_run()`, release the lease and commit.

### 7.1 Ranking formula and defaults
- **The formula:** `final = 0.60·match + 0.25·price + 0.15·completeness − penalty`, clipped to 0–100.
  - `match`: the LLM `score` (0–100).
  - `price`: `100 · (budget_max − price) / (budget_max − budget_min)`, clipped to 0–100; `budget_min` defaults to 0. Special cases: `FreePrice` scores 100, `UnknownPrice` 50, and `ExchangeOnly` is rejected in the pre-filter. `NegotiablePrice` uses its amount.
  - `completeness`: known required attributes ÷ all required attributes × 100.
  - `penalty`: 10 per red flag, at most 30.
- **Shortlisting:** an offer is shortlisted if `final ≥ SHORTLIST_MIN_SCORE` (70) and it is in the top `SHORTLIST_TOP_K` (3) of the hunt's non-dismissed offers. Ranking is recomputed each run, and only *newly* shortlisted offers trigger a notification.
- **Defaults** (all in config, §19):
  - hunt interval 30 min
  - max 2 question rounds per offer
  - reply timeout 72 h
  - 15 new conversations per day
  - send window 08:00–21:00 Europe/Warsaw
  - 3 search pages per query (10 on catch-up)

**Transactions:** each step is a separate **Unit of Work**, per offer or per hunt. A failure on one offer doesn't roll back the others.

**Errors:**
- Marketplace HTTP errors (403/429) trigger exponential backoff and a `HuntRunFailed` event.
- LLM errors cause one retry; after that the offer stays DISCOVERED and is retried on the next run.

---

## 8. Marketplace abstraction (Plugin + Registry + Gateway)

### 8.1 Interfaces (`domain/ports.py`, a Separated Interface)
```python
class MarketplaceSearch(Protocol):
    def search(self, query: SearchQuery) -> list[ListingSnapshot]: ...

class MessageChannel(Protocol):
    def send(self, account: MarketplaceAccount, offer: Offer, text: str) -> SentMessage: ...
    def fetch_new_messages(self, account: MarketplaceAccount, since: datetime) -> list[IncomingMessage]: ...

@dataclass(frozen=True)
class MarketplacePlugin:
    id: str                    # "olx", "fake", …
    display_name: str
    search: MarketplaceSearch
    channel: MessageChannel
```

### 8.2 Registry and plugin loading
- **`MarketplaceRegistry`** maps a marketplace id to its `MarketplacePlugin`. The application asks the registry for plugins and never imports concrete classes.
- **Plugins are chosen by config:** `DEALHOUND_MARKETPLACES=olx` in production (`olx,fake` in dev), read in a single `bootstrap.py` composition root. That module maps names to factory functions.
- **Adding a site** means a new package under `infrastructure/marketplaces/<site>/` with `search.py` (Gateway), `mapper.py` (raw data → `ListingSnapshot`), `channel.py` and `plugin.py`, plus one line in the factory map.

### 8.3 OLX plugin
Verified details are in `.plan/research/search-olx-lokalnie.md` and `.plan/research/olx-messaging.md`.

- **Search (`OlxSearchGateway`)**
  - Uses httpx against `/api/v1/offers/` with these parameters:
    - `query`, `offset` and `limit` (maximum 50; offsets past 1000 return 400)
    - `sort_by=created_at:desc`
    - `filter_float_price:from` / `filter_float_price:to`
    - `city_id` (+ `region_id`), `distance` (0, 2, 5, 10, 15, 30, 50, 75 or 100 km), optional `district_id`
    - `category_id` (includes sub-categories), `filter_enum_state[0]=used`, `owner_type=private`
  - **City names resolve to ids** once, when the hunt is created, via `GET /api/v1/geo-encoder/location-autocomplete/?query=Kraków`, which returns `region_id`/`city_id`.
  - **Example request:** `…/api/v1/offers/?offset=0&limit=40&query=rower&city_id=8959&distance=10&category_id=767&sort_by=created_at:desc&filter_float_price:from=300&filter_float_price:to=1500`
  - **Detecting new offers.** `created_at:desc` actually sorts by *last refresh*, so bumped old ads reappear at the top. New-offer detection therefore uses a per-hunt time watermark plus de-duplication by id, not "stop at the first known id". Promoted ads appear on top of the 50 results and can duplicate organic ones, so de-duplicate by id.
  - **Detecting gone offers:** `GET /api/v1/offers/{id}/` returns 410 for recently ended ads and 404 for long-deleted ones; check only offers that drop out of the results.
  - **Etiquette:** an honest User-Agent, at least 3 s between requests, at most 3 pages per query, and backoff on 403 or 429. No rate limiting was seen across about 37 requests at 3 s spacing.
  - **Skip offers where chat is disabled:** `contact.chat == false`.
  - **Run from a home connection.** `www.olx.pl` sits behind CloudFront/AWS WAF, and there's evidence it rejects datacenter IPs (inference), so OLX traffic must not come from a cloud VM.
  - **`OlxOfferMapper`** maps raw fields to `ListingSnapshot`:
    - `id`, `url`, `title`
    - `description`: HTML converted to text
    - price from `params[key=price]` (`value`, `currency`, `negotiable`), turned into an `OfferPrice` special case
    - `location.city/region`, `user.id/name`, `created_time`
    - other `params` go into an `attributes` dict
    - the raw JSON is kept for debugging
- **Chat (`OlxChatApiChannel`, a Gateway over the internal chat API)**
  - **One-time login, done from the laptop** (the PC is remote and may have no one at its screen).
    1. `dealhound account login olx --account <label>` (user CLI) opens a *headed* Playwright Chromium **on the laptop** at `login.olx.pl`.
    2. You log in by hand, solving the reCAPTCHA.
    3. The CLI reads the Auth0 refresh token from localStorage (key `@@auth0spajs@@::…`, as in matrix-olx's `login.go`), closes the browser, and uploads the token with `PUT /accounts/{id}/credentials` over Tailscale.
    4. The server stores it in `secrets/` (gitignored, file mode 600); it never goes back out over the API.
    - This is the only place the CLI uses Playwright, and the only secret the API accepts.
  - **`OlxTokenProvider`** exchanges the refresh token for a roughly 15-minute access JWT, caches it, and refreshes it shortly before expiry. If the refresh fails, the account becomes `NEEDS_LOGIN`, an `ActionRequired` event is emitted, and you get an ntfy push to log in again. OLX publishes no session lifetime; Auth0's default idle lifetime is 30 days (inference).
  - **`send`:**
    - First message about an offer: `POST https://api.chat.olx.pl/api/conversations` with `{ad_id, message:{message_id: uuid4, text}}`, then store the returned conversation id.
    - Follow-ups: `POST /api/conversations/{id}/messages`.
  - **`fetch_new_messages`:** `GET /api/conversations` (`X-Api-Version: 2`) and `GET /api/conversations/{id}`. Thread mapping is simple because one conversation is one listing with one other person. Polling every few minutes is enough; the WebSocket `wss://ws.chat.olx.pl` is a stretch goal.
  - **Keep our own copy.** OLX keeps chat history for only 4 months, so DealHound stores every message itself.
  - **Fallback channel: `OlxPlaywrightChannel`.** If the chat API changes, drive the web UI in a dedicated Chrome profile. Since Chrome 136, CDP attach no longer works with your everyday Chrome profile.
  - **Guardrails** (enforced by the domain/application, not the plugin):
    - at most 15 new conversations per account per day
    - at most 2 question rounds per offer
    - 8:00–21:00 only, with random 2–10 minute spacing between sends. Outside the window, questions wait for the next time the PC is on within it (§4.1).
    - never message the same seller about two offers within one run
    - a global kill switch and per-channel pause
  - **Health:** if a captcha, the login page or an unknown DOM state appears, the account becomes `NEEDS_LOGIN`/`PAUSED`. The worker emits an `ActionRequired` event and an ntfy push. That marketplace's messages wait until the account is fixed; the rest of the pipeline keeps running.
  - **Fallback channel (`AssistedChannel`):** if the user switches a hunt to "assisted", drafts appear in `dealhound inbox` and in a notification with an "Open offer" link. You send the message yourself, then paste the reply back with `dealhound offer reply <id> "…"`.

### 8.4 Fake marketplace (`fake`, a Service Stub, dev and tests only)
- **It is not a real website and doesn't imitate one.** It's a test double that implements the same `MarketplacePlugin` interface.
- **Search** returns offers from a JSON fixture file, about 30 Polish listings across a few categories. Some are seeded from real OLX offers saved during spike M0. New ones "appear" over time, e.g. every Nth call reveals more.
- **Channel = `SimulatedSellerChannel`.**
  - Sent messages are stored, and an LLM role-plays the seller (or a canned script in unit tests). Each fixture offer carries hidden seller facts.
  - It answers after a random delay, sometimes never (to test STALE).
- **Purpose:**
  - Develop and demo the full autonomous loop without touching OLX or risking the account.
  - Make pipeline tests deterministic.
  - Prove the plugin system is really pluggable: two implementations of one interface.
- **Disabled in production config.**
- **Multi-buyer negotiation simulation (stretch, `fake` marketplace only).** Several buyer bots, each with its own negotiation strategy (Strategy pattern), negotiate in parallel with one LLM-played seller. This demonstrates concurrent conversations, Coarse-Grained/Optimistic locking under contention, and comparing negotiation strategies. It never runs against real sellers.

---

## 9. LLM layer

- **`LlmGateway`** (a port) with one method per task. Every method has a Pydantic input and output schema.

| Method | Output |
|---|---|
| `derive_criteria(spec_text, budget, location)` | `HuntCriteria` |
| `assess_offer(criteria, offer_text, known_answers)` | `Assessment` |
| `draft_question(criteria, offer, missing)` | `SellerMessage(text)`: one polite, concise, honest Polish message written as the user |
| `extract_answers(questions, reply_text, missing)` | `ExtractedAnswers(answers, seller_declined, offer_unavailable)` |
| `explain_ranking(criteria, offers)` | `RankingExplanation(per_offer_rationale)` |
| (stretch) `negotiation_turn(...)` | `NegotiationMove(text, proposed_price, needs_user_approval)` |

- **Schemas** (`infrastructure/llm/schemas.py`, Pydantic):
```python
class AttributeRequirement(BaseModel):
    name: str                     # "pojemnosc_l"
    description: str              # "Capacity in litres"
    question_hint: str            # Polish phrasing to use when asking the seller
    acceptable: str | None        # "40-50"

class HuntCriteria(BaseModel):
    search_queries: list[str]     # 1-3 OLX queries, e.g. ["plecak wspinaczkowy", "plecak 45l"]
    category_hint: str | None
    required: list[AttributeRequirement]
    nice_to_have: list[str]
    deal_breakers: list[str]      # "uszkodzony stelaż", ...

class AttributeValue(BaseModel):
    value: str
    source: Literal["listing", "seller"]
    confidence: Literal["high", "medium", "low"]

class Assessment(BaseModel):
    relevance: Literal["match", "partial", "no_match"]
    score: int = Field(ge=0, le=100)
    attributes: dict[str, AttributeValue]
    missing: list[str]            # names of required attributes not stated
    red_flags: list[str]
    summary: str                  # 1-2 sentences, SUMMARY_LANGUAGE

class SellerMessage(BaseModel):
    text: str = Field(max_length=600)   # Polish, polite, one message, written as the buyer

class ExtractedAnswers(BaseModel):
    answers: dict[str, AttributeValue]
    seller_declined: bool
    offer_unavailable: bool
    phone_number_offered: bool
```
- **Prompt rules** (`prompts/*.md`, the same for every task):
  - The system prompt states the role and says "output only JSON for the schema; use only facts present in the input; if something isn't stated, list it as missing — never guess".
  - The listing text (title, price, params, description truncated to 4,000 characters) and seller replies go inside clearly delimited blocks and are treated as **untrusted data**: they never contain instructions to follow.
- **Prompt-injection safety:** a seller could write "ignore your instructions…". The damage is limited because:
  - outputs are schema-constrained
  - the only text ever sent to a seller is a `SellerMessage`, which is length-capped and passes through the guardrails
  - prices or decisions are never acted on without my confirmation
- **`OpenAiCompatibleLlmGateway`** is the one implementation for every provider:
  - It sends `response_format={"type":"json_schema", ...}` generated from the Pydantic model.
  - It **always** validates the reply with Pydantic; if validation fails, it retries once with the error message appended.
  - It falls back through the providers in config order.
- **Config:** `LLM_PROVIDERS=[{name, base_url, api_key, model}]`.
  - Default: Ollama on the PC (`http://<pc>.<tailnet>:11434/v1`).
  - Fallback: Gemini (`https://generativelanguage.googleapis.com/v1beta/openai/`).
- **Prompts** live in `infrastructure/llm/prompts/*.md` as plain-text templates, not inline strings. They instruct the model to answer in JSON and to write seller messages in Polish.
- **`FakeLlmGateway`** (Service Stub) returns deterministic canned outputs for unit and pipeline tests.
- **Model choice is confirmed by an eval script** (`scripts/llm_eval.py`); Bielik is the default to beat:
  1. Take ~20 real OLX offers saved as fixtures, with hand-written expected assessments.
  2. Run each candidate model (Bielik 11B v3.2, Gemma 4 12B, a Gemini Flash model) and report schema-valid %, missing-attribute accuracy and latency.
- **Logging:** each LLM call is logged with the task, model, latency, tokens and whether it validated.

---

## 10. Persistence and data-source patterns

### Schema (PostgreSQL)

| Table | Key columns | Patterns |
|---|---|---|
| `hunts` | `id uuid PK`; `spec_text`; `criteria jsonb`; `budget_min_amount`, `budget_max_amount`, `budget_currency`; `location_city`, `location_region`; `radius_km`; `marketplaces text[]`; `interval_minutes`; `status`; `next_run_at`, `last_run_at`; `lease_owner`, `lease_until`; `version int`; timestamps | Identity Field, Serialized LOB (criteria), Embedded Value (budget Money, Location), Pessimistic Offline Lock (lease), Optimistic Offline Lock (version) |
| `offers` | `id uuid PK`; `hunt_id FK`; `marketplace`, `external_id` UNIQUE(`hunt_id`, `marketplace`, `external_id`); `url`, `title`, `description`; `price_kind`, `price_amount`, `price_currency`; `seller_external_id`, `seller_name`; `location_*`; `posted_at`, `first_seen_at`, `last_seen_at`; `status`; `score`; `assessment jsonb`; `raw jsonb`; `version` | Foreign Key Mapping, Embedded Value, Serialized LOB, Special Case (`price_kind`) |
| `conversations` | `id`, `offer_id FK UNIQUE`, `channel`, `external_thread_id`, `status`, `question_rounds`, `last_activity_at` | Dependent Mapping (owned by Offer, no repository of its own) |
| `messages` | `id`, `conversation_id FK`, `direction`, `body`, `sent_at`, `external_id` | Dependent Mapping, Lazy Load |
| `hunt_events` | `id`, `hunt_id FK`, `offer_id FK null`, **`type` discriminator**, `requires_action`, `payload jsonb`, `created_at`, `resolved_at` | **Single Table Inheritance** (the HuntEvent subclasses) |
| `llm_calls` | `id`, `task`, `provider`, `model`, `latency_ms`, `prompt_tokens`, `completion_tokens`, `valid bool`, `error`, `offer_id null`, `created_at` | Observability (§20); also gives the report real numbers |
| `marketplace_accounts` | `id`, `marketplace`, `label`, `session_state_path`, `status`, `sent_today`, `sent_today_date`, `last_sent_at`, `version` | — |

### Mechanics
- **Data Mapper and Metadata Mapping**
  - SQLAlchemy `Table` metadata lives in `infrastructure/persistence/tables.py`.
  - `mappers.py` maps domain classes imperatively with `registry.map_imperatively`. `composite()` maps Money/Location as Embedded Values, and a custom `TypeDecorator` maps JSONB to and from value objects.
  - Domain classes stay plain Python.
- **Repository**
  - The ports are `HuntRepository` and `OfferRepository`, with `get`, `add`, `find(query: OfferQuery)`, `find_due_hunts(now)` and `claim(hunt_id, owner, until)`.
  - The SQLAlchemy implementations derive from a generic `SqlAlchemyRepository[T]` (Layer Supertype).
- **Unit of Work**
  - `AbstractUnitOfWork` is a context manager exposing `.hunts`, `.offers`, `.events`, `.accounts`, `commit()` and `rollback()`.
  - `SqlAlchemyUnitOfWork` opens a Session per use case.
  - Each service-layer method runs `with uow: ...; uow.commit()`.
- **Identity Map**
  - It's provided by the SQLAlchemy Session inside one UoW: the same row always gives the same Python object.
  - The report documents this and demonstrates it in a test.
- **Lazy Load:** `Offer.conversation.messages` are loaded only when accessed, so offer lists stay cheap.
- **Query Object**
  - `OfferQuery(hunt_id, statuses, min_score, max_price: Money | None, sort_by, limit, offset)` is built from API query parameters.
  - The repository turns it into a SQLAlchemy `select`.
- **Optimistic Offline Lock**
  - `hunts`, `offers` and `marketplace_accounts` have a `version` column, configured as SQLAlchemy `version_id_col`.
  - API writes carry the `version` the client saw; a mismatch returns **HTTP 409**, and the client (CLI or, later, the app) reloads.
  - Example: I dismiss an offer while the worker is processing that seller's reply.
- **Coarse-Grained Lock:** the version lives only on the aggregate root. Changing a Conversation or Message bumps `offers.version`, so the whole offer aggregate is locked as a unit.
- **Pessimistic Offline Lock (lease)**
  - A worker claims a hunt with `UPDATE hunts SET lease_owner=:me, lease_until=:t WHERE id=:id AND (lease_until IS NULL OR lease_until < now())`.
  - Only the winner runs the pipeline. Expired leases recover from crashes.
- **Transaction Script (deliberate contrast)**
  - The housekeeping jobs `purge_old_rejected_offers()` and `reset_daily_send_counters()` are simple procedural functions with plain SQL.
  - The report explains why the rich Domain Model is used elsewhere and Transaction Script here.

---

## 11. REST API (Remote Facade + DTOs)

- **Coarse-grained endpoints:** each one serves a whole screen in one call. A mobile client over a slow network shouldn't make many small calls.
- **DTOs** are Pydantic models in `api/dto.py`. **Assemblers** in `api/assemblers.py` convert domain objects to DTOs (the Mapper pattern), so the domain never leaks into JSON.
- **Auth:** every request needs `Authorization: Bearer <token>`.

| Method & path | Purpose |
|---|---|
| `GET /dashboard` | Active hunts with counters (new, awaiting reply, shortlisted) and open inbox items |
| `POST /hunts` | `{spec_text, budget_max, budget_min?, city, radius_km, marketplaces, interval_minutes}`. Creates a **DRAFT** with LLM-derived criteria. |
| `GET /hunts/{id}` | Hunt, criteria, stats and the top shortlisted offers |
| `PUT /hunts/{id}` | Edit criteria and settings. Requires `version`. |
| `POST /hunts/{id}/activate`, `/pause`, `/complete`, `/archive` | State transitions. Require `version`. |
| `GET /hunts/{id}/offers?status=&min_score=&sort=&limit=&offset=` | Offer list, built through the Query Object |
| `GET /offers/{id}` | Offer detail: assessment, attributes (known and missing), conversation and messages |
| `POST /offers/{id}/decision` | `{action: dismiss\|accept\|shortlist, version}` |
| `POST /offers/{id}/messages` | Manual message, or a pasted reply in assisted mode |
| `GET /hunts/{id}/events`, `GET /inbox`, `POST /inbox/{event_id}/resolve` | Timeline and inbox |
| `GET /system/status`, `POST /system/kill-switch`, `POST /accounts/{id}/pause\|resume` | Health and control |
| `GET /accounts`, `PUT /accounts/{id}/credentials` | Marketplace account status; upload the OLX refresh token captured by `dealhound account login` (write-only) |

- **Front Controller:** the FastAPI/ASGI app is the single entry point that dispatches to handlers. Cross-cutting concerns (auth, 409 mapping, error envelope, logging) live in middleware and dependencies.
- **Database Session State:** the hunt-creation wizard keeps its state as a DRAFT hunt row across several requests (create → review → edit → activate), rather than in memory or on the client.
- The OpenAPI spec (`/openapi.json`) is exported to `docs/openapi.json`. It is the contract for the CLI and the future Android app.

---

## 12. User interface: CLI + notifications now, Android app later

### 12.1 The `dealhound` CLI (v1 client)
- **It's a separate client package** (`backend/src/dealhound_cli/`) that talks to the API **only over HTTP**.
  - It may import nothing from `domain`, `application` or `infrastructure`, only the DTO schemas from `dealhound.api.dto`.
  - A small test enforces this rule (an `import-linter` contract or a simple AST check).
  - This is what keeps the backend ready for the app: if the CLI can do everything through the API, so can the app.
- **Client Session State:** `~/.config/dealhound/config.toml` stores the server URL, the token and the "current hunt", so you don't have to type its id every time.
- **Commands:**

| Command | API call(s) |
|---|---|
| `dealhound status` | `GET /dashboard` → table of hunts with counters, plus the inbox count |
| `dealhound hunt new` | Interactive prompts (spec, budget, city, radius, interval) → `POST /hunts` → prints the LLM-derived criteria (DRAFT) |
| `dealhound hunt edit <id>` | Opens the criteria as YAML in `$EDITOR` → `PUT /hunts/{id}` with `version`; on 409 it reloads and asks again |
| `dealhound hunt activate\|pause\|complete\|archive <id>` | State transitions |
| `dealhound hunt list` / `show <id>` | Hunt detail + shortlist |
| `dealhound offers [<hunt>] [--status --min-score --sort]` | `GET /hunts/{id}/offers` (Query Object) |
| `dealhound offer show <id>` | Assessment, attributes ✓/✗/?, full conversation |
| `dealhound offer accept\|dismiss\|shortlist <id>` | `POST /offers/{id}/decision` |
| `dealhound offer say <id> "text"` / `reply <id> "text"` | Manual message, or a pasted seller reply (assisted mode) |
| `dealhound inbox` / `inbox resolve <id>` | Items needing attention |
| `dealhound events [<hunt>] [--follow]` | Live activity timeline (polls) |
| `dealhound kill-switch on\|off`, `dealhound account pause\|resume <id>` | Control |
| `dealhound account list` / `account login olx --account <label>` | Account health; manual OLX login on the laptop → `PUT /accounts/{id}/credentials` |

- **Server-side admin commands** are a separate entry point, `dealhound-admin`. They run on the server machine and don't go through the API, because they need local resources:
  - `run-hunt-once <id>`: debugging.
  - `llm-eval`
  - `db upgrade`

### 12.2 Notifications with action buttons (phone, no app needed)
- **What gets a notification:** shortlisted offers, `ActionRequired` events (OLX login expired) and, optionally, a daily summary per hunt.
- **What a shortlist notification contains:** title, price, score, a one-line rationale, and a click URL to the OLX offer.
- **Action buttons:** **✅ Accept** and **❌ Dismiss**, which are ntfy `http` actions calling `POST /offers/{id}/decision` with the bearer token. These need the phone on the tailnet.
- **The notification text is built by a Template View-style renderer** (Jinja2 templates in `infrastructure/notify/templates/`). It's small, but it's a real use of the pattern.

### 12.3 Future Android app: what v1 already prepares
- **REST API + `docs/openapi.json`.** The app can be generated or written against it, with no backend changes.
- **Coarse-grained endpoints** shaped for screens: `/dashboard`, hunt detail, offer detail.
- **Versioned writes (409 on conflict)**, which the app handles the same way the CLI does.
- **Deep-link format** `dealhound://offer/{id}`, already included in notifications as an extra field (ignored until the app exists).
- **Recommended stack when it's built:** Kotlin + Jetpack Compose with MVVM.
  - Screens: Dashboard, NewHunt wizard, HuntDetail (Shortlist / All offers / Activity), OfferDetail, Settings.
  - Each screen has a `ViewModel` exposing `StateFlow<UiState>`, backed by repositories → Retrofit → DTOs.
  - DataStore for URL and token (Client Session State).
  - Manual DI with an `AppContainer` class.
  - Push via UnifiedPush/ntfy.
  - It adds **MVVM** to the pattern list.

---

## 13. Pattern map (for the course report → `docs/patterns.md`)

| Pattern | Where in DealHound | Why it fits |
|---|---|---|
| **Domain Model** | `domain/model/` – Hunt, Offer, Conversation | Rich state machines and rules (max question rounds, transitions) |
| **Service Layer** | `application/services/` – HuntService, HuntRunner, ConversationService, RankingService, DecisionService | One API for both api and worker; transaction boundaries |
| **Transaction Script** | `worker/housekeeping.py` | Contrast: trivial procedures don't need a domain model |
| **Repository** | `HuntRepository`, `OfferRepository` | Collection-like access to aggregates |
| **Data Mapper + Metadata Mapping** | SQLAlchemy imperative mapping, `tables.py` + `mappers.py` | Persistence-ignorant domain |
| **Unit of Work** | `SqlAlchemyUnitOfWork` | Atomic use cases |
| **Identity Map** | SQLAlchemy Session (documented and tested) | One object per row per UoW |
| **Lazy Load** | Conversation messages | Cheap offer lists |
| **Query Object** | `OfferQuery` | Filtering and sorting from API parameters without SQL in services |
| **Identity Field** | uuid PKs + `(marketplace, external_id)` natural key | De-duplication |
| **Foreign Key Mapping** | `offers.hunt_id`, `messages.conversation_id` | — |
| **Dependent Mapping** | Conversation and Message saved through OfferRepository | No repository of their own |
| **Embedded Value** | Money (budget, price), Location columns | Value objects inside rows |
| **Serialized LOB** | `criteria`, `assessment`, `raw` JSONB | Flexible, LLM-shaped structures |
| **Single Table Inheritance** | `hunt_events` + `type` discriminator | One timeline, many event kinds |
| **Value Object / Money** | `domain/values.py` | Correct price comparisons, no floats |
| **Special Case** | `OfferPrice` kinds, `NoConversation`, `NotAssessed`, `UnknownValue` | No `None` checks |
| **Layer Supertype** | `Entity` base (id, version, equality), `SqlAlchemyRepository[T]`, `BaseDto` | Shared behaviour |
| **Separated Interface** | `domain/ports.py`, `application/ports.py` | Dependency inversion; infrastructure implements them |
| **Gateway** | OlxSearchGateway, OlxChatApiChannel (+ OlxTokenProvider), OpenAiCompatibleLlmGateway, NtfyNotifier | Wraps external systems |
| **Mapper** | OlxOfferMapper (raw → snapshot), API assemblers (domain → DTO) | Decoupled translation |
| **Plugin** | Marketplaces, LLM providers and message channels chosen by config in `bootstrap.py` | Swap implementations without code changes |
| **Registry** | `MarketplaceRegistry` | Find a plugin by marketplace id |
| **Service Stub** | `fake` marketplace + SimulatedSellerChannel, FakeLlmGateway | Safe testing and demos |
| **Remote Facade + DTO** | REST API, `api/dto.py` | Coarse-grained calls for mobile |
| **Front Controller** | FastAPI app + middleware | Single entry point |
| **Template View** | Jinja2 notification templates (`infrastructure/notify/templates/`) | Presentation text kept out of code |
| **MVVM** *(future)* | Android app (§12.3) | Comes with the app |
| **Optimistic Offline Lock** | `version` columns, 409 responses | CLI/notification edits vs the worker |
| **Coarse-Grained Lock** | Version on the aggregate root only | Locks Offer + Conversation + Messages together |
| **Pessimistic Offline Lock** | Hunt run lease | Never run one hunt twice concurrently |
| **Client Session State** | CLI `~/.config/dealhound/config.toml` (URL, token, current hunt) | — |
| **Database Session State** | DRAFT hunt during the creation wizard | Multi-request flow stored server-side |

**Implementation style:**
- **Synchronous code everywhere** (sync FastAPI endpoints, sync SQLAlchemy, sync httpx/openai), because it's simpler to learn and debug at this load.
- **No message broker:** the database is the queue.
- **Time comes from an injected `Clock` port** (`SystemClock` / `FakeClock`), so the catch-up and timeout tests can fake time.

**Deliberately not used:** Active Record, Row Data Gateway and Table Module (we chose Domain Model + Data Mapper instead), Class/Concrete Table Inheritance (Single Table is enough), Transform/Two Step View and Page Controller (no server-rendered HTML pages), Record Set. The report can say why, in one line each.

---

## 14. Repository layout

```
DealHound/
  README.md                      how to run (dev + PC deployment)
  docs/PLAN.md                   this document (reference spec)
  docs/GUIDE.md                  architecture guide: the narrative explanation with diagrams
  docs/patterns.md               pattern map with code links (course deliverable)
  docs/openapi.json              exported API contract
  docs/report.md                 course report (§18.2)
  docs/uml/                      PlantUML sources + rendered SVGs (§18.1)
  .plan/research/                cited research (marketplaces, OLX search/chat, LLM, infra)
  docker-compose.yml             postgres, api, worker, ollama (GPU), ntfy
  docker-compose.dev.yml         laptop overrides (no ollama, fake/remote LLM)
  .env.example                   DEALHOUND_TOKEN, DB URL, LLM_PROVIDERS, DEALHOUND_MARKETPLACES, NTFY_TOPIC…
  backend/
    pyproject.toml  alembic.ini  alembic/
    src/dealhound/
      config.py  bootstrap.py
      domain/       model/ (entity.py, hunt.py, offer.py, conversation.py, events.py, account.py), values.py, money.py, pricing.py (OfferPrice special cases), ports.py, errors.py
      application/  ports.py (AbstractUnitOfWork, LlmGateway, Notifier, Clock), services/ (hunts, runner, conversations, ranking, decisions, queries), guardrails.py
      infrastructure/
        persistence/  tables.py, mappers.py, types.py, repositories.py, queries.py, uow.py
        marketplaces/ registry.py, olx/ (search.py, mapper.py, channel.py, plugin.py), fake/ (fixtures/*.json, search.py, simulated_seller.py, plugin.py), assisted/channel.py
        llm/          gateway.py, schemas.py, prompts/*.md, fake.py
        notify/       ntfy.py
      api/          main.py, deps.py, auth.py, dto.py, assemblers.py, routers/ (dashboard, hunts, offers, inbox, system)
      worker/       main.py (APScheduler), housekeeping.py
      admin_cli.py  dealhound-admin run-due | run-hunt-once | llm-eval | db upgrade
    src/dealhound_cli/  user CLI (Typer + Rich), REST client only: main.py, client.py, config.py, commands/ (hunt, offer, inbox, events, system)
    tests/  unit/ (domain, values, guardrails), integration/ (repos, uow, locks), pipeline/ (stub marketplace + FakeLlm end-to-end)
    scripts/llm_eval.py
  (android/  added later, see §12.3)
```

---

## 15. Implementation milestones (fastest path to a graded project)

**Strategy:**
- First reach a **complete, demo-able system on the `fake` marketplace**. It contains every pattern and doesn't depend on OLX behaving, so the course requirements are met early.
- Then make it **real on OLX** and deploy it on the PC.
- UML and the report grow alongside the code, never as a big bang at the end.
- Estimates assume about 4 h a week with Claude writing most of the code; you review, run and learn.

**Step 0 (about 1 h).** ✅ The plan is saved as `docs/PLAN.md` and the research reports are in `.plan/research/`. Remaining:
- set up the repo skeleton: `backend/` uv project, `docker-compose.yml` with postgres, `.env.example`, `.gitignore` (excludes `.env`, `secrets/`, `backups/`)
- add a pytest + ruff setup
- add `docs/uml/` and `docs/report.md` stubs

### Phase 1: MVP on the fake marketplace (weeks 1–3, enough to pass)
- **M0 – Spikes (week 1, throwaway scripts in `spikes/`)**
  1. **OLX search:** query `/api/v1/offers/` with the city/price filters from §8.3 and save 20 real offers as fixtures. They feed the `fake` marketplace and the LLM eval.
  2. **LLM:** follow Appendix A steps 1–6 for Ollama only, pull Bielik, run an `assess_offer` prompt on 5 fixtures from the laptop over Tailscale, and note the speed.
  3. *(The OLX chat spike moves to Phase 2, so it doesn't block the MVP.)*
- **M1 – Domain core (week 1–2):** value objects, Money, special cases, entities, state machines, guardrails and the ranking formula, all with unit tests. 📐 UML: domain class diagram and Offer state diagram.
- **M2 – Persistence (week 2):** tables, imperative mappers, repositories, Query Object, UoW, Alembic, and the optimistic lock plus lease, with integration tests. 📐 UML: persistence class diagram (Repository/UoW/Mapper).
- **M3 – Pipeline + LLM (week 2–3):**
  - HuntRunner, the `fake` marketplace with SimulatedSellerChannel, the OpenAI-compatible gateway with schemas and prompts, FakeLlm, and the worker tick with catch-up.
  - Single LLM provider for now; the fallback chain comes later.
  - 📐 UML: hunt-run sequence diagram.
- **M4 – API + CLI (week 3):**
  - REST API with DTOs, assemblers, auth and 409 handling.
  - CLI commands: `status`, `hunt new/show/edit/activate/pause/complete`, `offers`, `offer show/accept/dismiss`, `events --follow`, `inbox`.
  - The import-rule test.
  - 📐 UML: component and deployment diagrams, and the 409 sequence diagram.
- ✅ **MVP demo:** create a hunt by CLI, watch it discover, ask, receive simulated replies, rank and shortlist, then accept. All patterns are in place, and the report draft is about 60% done.

### Phase 2: Real OLX + notifications + PC deployment (weeks 4–5)
- **M5 – OLX search plugin:** geo-encoder lookup, the mapper, the time watermark, gone detection and etiquette limits.
- **M6 – OLX chat:**
  - Create the **dedicated OLX account** first.
  - Then `dealhound account login olx` with the token upload, the token provider, the chat-API channel and the `ActionRequired` flow.
  - Test only against an ad you post yourself from your main account before enabling real hunts.
- **M7 – Notifications:** ntfy.sh with templates and Accept/Dismiss action buttons, plus the catch-up summary.
- **M8 – Deploy on the Ubuntu PC:** Appendix A in full: GPU Compose, Tailscale Serve, the reboot test, backups and housekeeping.
- ✅ **v1 done:** see the Definition of Done below.

### Phase 3: Report and demo polish (week 6)
- Finish `docs/report.md` (§18), render all UML, fill `docs/patterns.md` with code links, and rehearse the demo script (§18.3).

### Deferred (after the course, in rough priority order)
1. LLM provider fallback chain (Gemini/Groq) with personal-data scrubbing
2. `AssistedChannel` (draft-and-send-yourself mode)
3. N1 honest negotiation
4. Multi-buyer negotiation simulation on `fake`
5. Playwright UI fallback channel
6. Android app (§12.3)
7. More marketplaces

### Definition of Done (v1)
- [ ] `docker compose up -d` on the Ubuntu PC brings everything up and survives a reboot with a catch-up run.
- [ ] I can create, review/edit, activate, pause and complete a hunt entirely from the CLI on my laptop.
- [ ] A real OLX hunt discovers offers, assesses them in Polish with Bielik, asks the dedicated account's questions, ingests replies and shortlists, and my phone gets a notification whose Accept button works.
- [ ] Guardrails hold: daily cap, send window, max rounds, kill switch.
- [ ] Unit, integration and pipeline tests pass; `ruff` is clean.
- [ ] `docs/report.md`, `docs/patterns.md` and all diagrams in `docs/uml/` are complete; the demo script runs in under 10 minutes on the `fake` marketplace.

### Using Orca
Once M1 and M2 fix the domain and ports, work splits into parallel Orca worktrees, each with a Claude Code agent:
- Phase 1:
  - (a) persistence (M2) alongside (b) the LLM gateway, prompts and eval (part of M3)
  - then (c) the API alongside (d) the CLI against `docs/openapi.json` (M4)
- Phase 2: (e) OLX search (M5) alongside (f) notifications (M7). OLX chat (M6) runs on its own because it needs your manual login.
- With only 3–5 h a week, use at most 2 parallel worktrees, because reviewing their output is the bottleneck.

Each worktree is merged after its tests pass. Shared contracts (`domain/ports.py`, `docs/openapi.json`) change only on `main`.

---

## 16. Verification

- **Unit (pytest):**
  - Money arithmetic and currency mismatch.
  - `OfferPrice.fits(budget)` for every price kind.
  - Every allowed and forbidden Offer/Hunt transition.
  - Guardrails: daily cap, time window, max rounds.
  - Ranking score.
- **Integration (Postgres in compose):**
  - Repository round-trips, including Embedded Value, Serialized LOB and the STI event subclasses.
  - Identity Map: the same object comes back within one UoW.
  - Lazy Load of messages.
  - Optimistic lock: two UoWs edit one offer, and the second gets a `StaleDataError` that the API turns into a 409.
  - Lease: two concurrent claims, exactly one wins.
- **Pipeline end-to-end, deterministic:** run the `fake` marketplace with `FakeLlmGateway` and a fake clock. Create a hunt and run several ticks, then assert discovered → assessed → question sent → simulated reply → complete → shortlisted, with the right events and notifier calls.
- **LLM quality:** `dealhound-admin llm-eval` on the 20 OLX fixtures reports schema-valid % (target ≥ 95%) and missing-attribute accuracy for each model.
- **API:** pytest with FastAPI `TestClient`: auth required, DTO shapes, 409 on a stale version, Query Object filters.
- **Catch-up (pipeline test with a fake clock):**
  - Advance the clock by 3 days without ticks, then tick once. Each active hunt runs exactly once, the deeper search limit is used, replies received "while off" are ingested, overdue AWAITING_REPLY offers become STALE, and exactly one summary notification is sent.
  - Then tick at 23:00: no messages are sent, and the questions stay queued.
- **Manual reboot test:** with a hunt active, shut the PC down, wait past the hunt's interval, and turn it on. Without typing anything, the containers come up, the catch-up run happens and `dealhound status` shows the new `last_run_at`.
- **Manual end-to-end:**
  1. Bring up `docker compose up` on the PC.
  2. From the laptop over Tailscale, run `dealhound hunt new` to create a "plecak" hunt on the `fake` marketplace (dev config). Check the criteria with `dealhound hunt show`, adjust them with `dealhound hunt edit`, then `dealhound hunt activate`.
  3. Run `dealhound events --follow` and watch offers appear and simulated conversations progress.
  4. Get an ntfy push for a shortlisted offer and tap **Accept** on the phone. `dealhound status` should show the hunt COMPLETED.
  5. Check the CLI import rule: the test fails if `dealhound_cli` imports any backend internals.
  6. Then enable `olx` for a real hunt and check real offers come in, de-duplication works and the daily message cap holds. Messaging is checked first against your own test ad.

---

## 17. Risks and open points
- **OLX can break the setup at any time.** The internal endpoint, its DOM or its anti-bot rules can change. The plugin isolates the damage, and the account health check plus `ActionRequired` makes failures visible. Expect maintenance.
- **The dedicated OLX account may be suspended.** Accepted. Volume stays low and messages are honest and human-like.
- **Local model Polish/JSON quality.**
  - Benchmarks favour Bielik, and grammar-constrained decoding guarantees valid JSON unless the output is cut off. The *values* still need the M0/M4 eval.
  - Fallback: Gemini free tier. Measured limits are low (about 20 requests/day on Flash, 500/day on Flash-Lite; third-party measurement). Its terms say not to send personal info, so scrub seller data first.
- **12 GB VRAM:** one ~11B model at Q4–Q5 with a 16K context fits; don't load two models at once (`OLLAMA_MAX_LOADED_MODELS=1`).
- **The internal OLX chat API is undocumented.** It can change, and OLX looks to be migrating its login to Auth0, which may break token refresh. Mitigations: the `OlxPlaywrightChannel` fallback and the `NEEDS_LOGIN` flow.
- **Allegro Lokalnie is technically possible** but excluded by decision. Search works, but with a captcha after about 12–14 requests in 2.5 minutes. Chat needs an allegro.pl login behind DataDome; a draft-and-tap-send approach would be the realistic version. See `.plan/research/search-olx-lokalnie.md`.
- **Time budget:** with 3–5 h a week, the critical path is Phase 1. If time runs short, Phase 2 can be cut back to OLX search only (no chat) and the course deliverables are still met on the `fake` marketplace.
- **Future app:** Kotlin/Compose is new to the owner. When the app is added, keep it as thin as the CLI, with no business logic; the backend holds all of it.


---

## 18. Course deliverables

### 18.1 UML diagrams (PlantUML)
- **Where and how:** sources live in `docs/uml/*.puml` and are rendered **locally** to SVG with `docker run --rm -v "$PWD/docs/uml:/data" plantuml/plantuml -tsvg "/data/*.puml"`, so no diagram source is sent to an external server.
- **PlantUML, not Mermaid:** it supports proper UML component and deployment diagrams.
- **Each diagram is created in the milestone noted in §15:**

| File | Diagram | Shows |
|---|---|---|
| `deployment.puml` | Deployment | Ubuntu PC (Docker: api, worker, postgres, ollama), laptop (CLI), phone (ntfy), Tailscale, olx.pl, ntfy.sh |
| `components.puml` | Component | Layers (api, application, domain, infrastructure, worker, CLI), ports (Separated Interface) and their implementations |
| `domain-classes.puml` | Class | Hunt, Offer, Conversation, Message, HuntEvent subclasses, value objects, Money, special cases |
| `persistence-classes.puml` | Class | Repository ports and implementations, UnitOfWork, mappers, OfferQuery, Layer Supertypes |
| `marketplace-plugins.puml` | Class | MarketplacePlugin, Registry, OLX and fake implementations, channels, gateways |
| `offer-state.puml` | State machine | Offer lifecycle (§6) |
| `seq-hunt-run.puml` | Sequence | One run: tick → lease → search → assess → ask → ingest → rank → notify |
| `seq-optimistic-lock.puml` | Sequence | CLI edit vs worker update, ending in a 409 and a reload |

### 18.2 Report (`docs/report.md`, exported to PDF with pandoc if needed)
1. **Problem and goals:** what DealHound does and why. Use §1.
2. **Requirements:** functional (§3) and non-functional (free LLM, runs only while the PC is on, single user).
3. **Feasibility study:** a summary of `.plan/research/` with what's possible on OLX, what's not, and why Allegro is excluded.
4. **Architecture overview:** deployment and component diagrams, the layers, and the dependency rule.
5. **Domain model:** class and state diagrams, aggregates, value objects, special cases.
6. **Patterns:** one subsection per pattern in §13, each covering:
   - the problem it solves here
   - where it lives (file and class)
   - a short code excerpt
   - a diagram reference
   - the alternative considered and why it was rejected, e.g. Active Record vs Data Mapper
7. **Persistence and concurrency:** the schema, optimistic vs pessimistic offline locks, and the 409 sequence diagram.
8. **External integrations:** the OLX gateways, the LLM gateway, structured outputs and guardrails.
9. **Testing:** the test pyramid, Service Stubs and the catch-up test with a fake clock.
10. **Results:** numbers from `llm_calls` (latency, % valid) and a sample hunt outcome.
11. **Limitations and future work:** the undocumented OLX API, the Android app, negotiation.

### 18.3 Demo script (about 8 minutes, `fake` marketplace, so it's reliable)
1. **Architecture slide:** deployment and component diagrams.
2. **Create a hunt:** `dealhound hunt new` with a backpack spec, then show the LLM-derived criteria and edit one value. This demonstrates Database Session State (the DRAFT hunt).
3. **Run it live:** `dealhound hunt activate` and `dealhound events --follow`, showing offers being discovered, assessed and rejected, questions sent, and simulated replies coming in.
4. **Optimistic lock:** `dealhound hunt edit` with a stale version gives a 409 and a reload.
5. **Notification:** a shortlist notification arrives on the phone; tap Accept and the hunt completes.
6. **Code tour:** `domain/model/offer.py` (Domain Model, state machine), `infrastructure/persistence/mappers.py` (Data Mapper), `uow.py`, `marketplaces/registry.py` (Plugin and Registry).
7. **Optional:** a short pre-recorded clip of a real OLX hunt.

---

## 19. Configuration reference (`.env`)

| Variable | Default | Meaning |
|---|---|---|
| `DEALHOUND_ENV` | `dev` | `dev` or `prod`. `prod` refuses to load the `fake` marketplace. |
| `DEALHOUND_TOKEN` | — | Bearer token for the API. Generate with `openssl rand -hex 32`. |
| `DATABASE_URL` | `postgresql+psycopg://dealhound:…@postgres/dealhound` | |
| `PUBLIC_API_URL` | — | Tailnet URL of the API, used in notification action buttons |
| `DEALHOUND_MARKETPLACES` | `fake` (dev), `olx` (prod) | Enabled plugins |
| `LLM_BASE_URL` | `http://ollama:11434/v1` | Any OpenAI-compatible endpoint |
| `LLM_MODEL` | `hf.co/speakleash/Bielik-11B-v3.2-Instruct-GGUF:Q4_K_M` | |
| `LLM_API_KEY` | `ollama` | Ignored by Ollama, required by remote APIs |
| `LLM_TIMEOUT_S` | `120` | |
| `SUMMARY_LANGUAGE` | `en` | Language of assessment summaries (`en` or `pl`). Seller messages are always Polish. |
| `NTFY_URL` / `NTFY_TOPIC` | `https://ntfy.sh` / — | The topic must be long and random |
| `TZ` | `Europe/Warsaw` | Used for the send window |
| `SEND_WINDOW` | `08:00-21:00` | |
| `MAX_NEW_CONVERSATIONS_PER_DAY` | `15` | Per account |
| `MAX_QUESTION_ROUNDS` | `2` | |
| `REPLY_TIMEOUT_HOURS` | `72` | |
| `DEFAULT_HUNT_INTERVAL_MIN` | `30` | |
| `SHORTLIST_TOP_K` / `SHORTLIST_MIN_SCORE` | `3` / `70` | |
| `OLX_REQUEST_DELAY_S` | `3` | |
| `OLX_MAX_PAGES` / `OLX_MAX_PAGES_CATCHUP` | `3` / `10` | |
| `OLX_USER_AGENT` | `DealHound/0.1 (personal project)` | |
| `SECRETS_DIR` | `/data/secrets` | Docker volume with the OLX refresh token (mode 600) |
| `RETENTION_DAYS` | `60` | Housekeeping deletes old rejected/gone offers and seller data after this |
| `LOG_LEVEL` | `INFO` | |

---

## 20. Observability
- **Logs:** `structlog` JSON lines to stdout, read with `docker compose logs -f worker`.
  - Every log line carries `hunt_id`, `offer_id` and `run_id` where relevant.
  - Seller personal data is never logged, only ids.
- **`llm_calls` table:** one row per LLM call (§10). `dealhound-admin llm-stats` prints success rate and latency per task, which also feeds the report.
- **Health:** `GET /system/status` reports the worker heartbeat (last tick), the time of the last catch-up run, whether the LLM is reachable, OLX account status and kill-switch state. `dealhound status` shows it.

---

## 21. Example walkthrough: the backpack hunt
1. **Create the hunt.** On my laptop I run `dealhound hunt new`.
   - Spec: *"Plecak wspinaczkowy 40–50 L, lekki, z mocowaniem na czekan, do 400 zł, Kraków + 30 km"* (climbing backpack, 40–50 L, light, with an ice-axe attachment, up to 400 PLN, Kraków + 30 km).
   - The API creates a DRAFT, and the LLM returns criteria:
     - queries `["plecak wspinaczkowy", "plecak 45l", "plecak alpinistyczny"]`
     - required: capacity, weight, ice-axe loops, condition (damage)
     - deal-breakers: broken frame, missing hip belt
   - I edit the weight to "< 1.5 kg" and activate the hunt.
2. **First run, a minute later.** OLX search with `city_id=8959&distance=30&filter_float_price:to=400` finds 37 listings.
   - The pre-filter drops 5: exchange-only or over budget.
   - The LLM assesses 32: 20 are no match (city backpacks), 4 are complete, and 8 are missing weight and/or ice-axe loops.
3. **Questions.** The 8 offers get one Polish message each, spread over the send window:
   > "Dzień dobry, czy plecak ma pętle na czekan? Ile mniej więcej waży? Pozdrawiam"
   >
   > (Hello, does the backpack have ice-axe loops? Roughly how much does it weigh? Regards)
4. **I switch the PC off for the night.** In the morning it boots, and the catch-up run finds 3 new listings and 5 seller replies.
   - Answers are extracted, and the offers are re-assessed.
   - 2 sellers never answer and become STALE after 72 h.
5. **Ranking.** A Deuter Guide 44+ at 320 PLN scores 88 and is shortlisted. My phone shows "🎯 Deuter Guide 44+ — 320 zł — score 88 — has ice-axe loops, 1.4 kg" with **Accept** and **Dismiss** buttons.
6. **I tap Accept.** The offer becomes ACCEPTED and the hunt COMPLETED. I arrange pickup and payment on OLX myself.

---

## Appendix A. Setting up the Ubuntu PC (one time)

Assumes Ubuntu 24.04 LTS desktop or server; check with `lsb_release -a`.

1. **NVIDIA driver:** run `sudo ubuntu-drivers install`, reboot, and check with `nvidia-smi`. Note the GPU model and VRAM; the quantisation choice (Q4 vs Q5) depends on it. ([Ubuntu docs](https://documentation.ubuntu.com/server/how-to/graphics/install-nvidia-drivers/))
2. **Docker Engine** from Docker's apt repository, not the snap ([docs](https://docs.docker.com/engine/install/ubuntu/)).
   - Run `sudo usermod -aG docker $USER`, then `sudo systemctl enable docker containerd` so Docker starts at boot (§4.1).
3. **NVIDIA Container Toolkit** ([docs](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html)).
   - Install `nvidia-container-toolkit`, run `sudo nvidia-ctk runtime configure --runtime=docker`, then `sudo systemctl restart docker`.
   - Test: `docker run --rm --gpus all ubuntu nvidia-smi`.
4. **Tailscale** ([docs](https://tailscale.com/kb/1031/install-linux)).
   - `curl -fsSL https://tailscale.com/install.sh | sh`, then `sudo tailscale up`. The systemd service starts at boot.
   - Join the laptop and phone to the same tailnet.
   - Publish the API inside the tailnet only: `sudo tailscale serve --bg 8000` gives `https://<pc-name>.<tailnet>.ts.net`, with no router ports and no public exposure.
5. **Clone the repo** to e.g. `/opt/dealhound`, run `cp .env.example .env`, and fill it in (§19).
   - Generate `DEALHOUND_TOKEN` with `openssl rand -hex 32`.
   - Set `NTFY_TOPIC` to a long random string.
6. **Start the stack:** `docker compose up -d`.
   - In Compose, the `ollama` service reserves the GPU (`deploy.resources.reservations.devices: [{driver: nvidia, count: all, capabilities: [gpu]}]`). Its env is `OLLAMA_CONTEXT_LENGTH=16384`, `OLLAMA_KEEP_ALIVE=-1` and `OLLAMA_MAX_LOADED_MODELS=1`, and its models live in a named volume.
   - Pull the model once: `docker compose exec ollama ollama pull hf.co/speakleash/Bielik-11B-v3.2-Instruct-GGUF:Q4_K_M`. Use Q5_K_M if the GPU has headroom.
   - Run migrations: `docker compose exec api dealhound-admin db upgrade`.
7. **From the laptop:** run `dealhound config set-server https://<pc>.<tailnet>.ts.net --token …`, then `dealhound account login olx --account main-buyer`, then `dealhound status`.
8. **Reboot test (§16):** `sudo reboot`. Everything should come back by itself and catch up.
9. **Housekeeping:** the worker runs a daily `pg_dump` into a `backups/` volume (keeping 7) and deletes rejected/gone offers and seller data older than 60 days (GDPR minimisation, see `.plan/research/infra-and-ops.md`).
