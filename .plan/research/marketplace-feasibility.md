# Marketplace feasibility: OLX.pl and Allegro Lokalnie (researched 2026-12-12)

Labels used below:
- **Observed:** seen directly in live responses (about 20 GETs to OLX, 3 to allegrolokalnie.pl).
- **Inference:** my own reading of the evidence.
- **Secondary:** blogs, GitHub projects, forums.

Follow-up deep dives:
- [olx-messaging.md](olx-messaging.md)
- [search-olx-lokalnie.md](search-olx-lokalnie.md)

## OLX.pl

### Official API (OLX Partner API v2)
- **What it's for:** "Publish ads, manage replies and sync stock from your own system." — https://developer.olx.pl/
- **Getting access:**
  - You need an OLX account in that country.
  - The partner form asks for company name, **Tax ID**, purpose, activity area and website; OLX then reviews it ("waiting for acceptance" → active/declined). — https://developer.olx.pl/articles/getting-access-to-api
  - Inference: approval without a company is unlikely.
- **Auth: OAuth2.** Source: https://developer.olx.pl/swagger/v2/partner_api.yaml
  - Flows: `authorization_code` (authorize at `https://www.olx.pl/oauth/authorize`), `client_credentials`, `refresh_token`.
  - Token URL: `https://www.olx.pl/api/open/oauth/token`. Scopes: `v2 read write`.
- **It can't read other people's adverts.** FAQ: "Can I use the API to read other people's adverts? — **No.**" — https://developer.olx.pl/articles/faq
- **Rate limit:** 4500 requests per IP per 5 minutes; above that, a 30-minute block with 403s. (FAQ above)
- **Messaging** (same spec):
  - Endpoints: `GET /threads`, `GET /threads/{id}`, `GET`/`POST /threads/{id}/messages`, and `POST /threads/{id}/commands` (mark-as-read, set-favourite).
  - **There's no way to create a thread**, so a buyer can't start a conversation. Inference: it's built for sellers.

### Public search endpoint (observed)
- **robots.txt:** `Disallow: /api/` but **`Allow: /api/v1/offers/`**. — https://www.olx.pl/robots.txt
- **Search works anonymously.**
  - Request: `GET https://www.olx.pl/api/v1/offers/?offset=0&limit=3&query=plecak%20turystyczny&filter_float_price:to=400` → **200 JSON**, no cookies.
  - Behaviour: 15 consecutive paginated requests all returned 200. Served via CloudFront.
- **Response shape:**
  - Top level: `data[]`, `metadata` (`total_elements`, `visible_total_count`, `search_id`), `links` (`self`, `next`, `first`).
  - Each offer: `id`, `url`, `title`, `created_time`, `last_refresh_time`, `valid_to_time`, **`description`** (HTML), `params[]`, `user{id,name,…}`, `status`, `contact{chat, phone, negotiation, courier}`, `location{city, region}`, `photos`, `category`, `delivery`, `offer_type`.
  - Price is in `params` as `{value, currency, negotiable, label}`.
- **The single-offer endpoint is blocked:** `GET /api/v1/offers/{id}/` → **403 CloudFront** "Request blocked". It isn't needed, because search already includes descriptions.
- **The HTML search page** embeds `window.__PRERENDERED_STATE__`, which works as a fallback.
- **Anti-bot:**
  - No Cloudflare, DataDome or captcha challenge on search.
  - The 403 page looks like AWS WAF.
  - The HTML config includes a reCAPTCHA site key. Inference: it's used for login, contact and chat.

### ToS (Regulamin, versions of 12 May 2025 and 29 Sep 2025)
Sources:
- https://pomoc.olx.pl/olxplhelp/sfc/servlet.shepherd/document/download/069Wy00000CAXewIAH
- secondary copy: https://www.tabletowo.pl/wp-content/uploads/2025/09/Regulamin-Serwisu-OLX-od-29-wrzesnia-2025-r.pdf

What they say:
- There's no explicit ban on bots or scraping.
- **13.1(a):** don't disrupt the service or interfere with its IT components.
- **13.1(e):** don't abuse features or use the service contrary to its purpose.
- **13.2:** this applies especially to messaging.
- **12.14:** chats aren't private, and OLX may scan them to prevent abuse.
- **13.11:** accounts can be suspended or blocked.

### Open-source evidence (secondary)
- **Search monitors:**
  - DEENUU1/olx-rent (uses the `/api/v1/offers` URL)
  - darwin3x/Olx.pl-scraper
  - kamerozkan/olx-pl-scraper
  - Playwright/Telegram monitors: superdanik228/TelegramBot_Portfolio, Ivaniuta-admin/olx-apartment-monitor
- **Messaging:** no maintained open-source OLX.pl auto-messaging project was found. The closest is b3mug1/eldos-mal (Playwright).
- **Official API wrapper:** Pawikoski/olx-api-wrapper.

## Allegro Lokalnie

- **Not in the Allegro REST API.**
  - "Nie, oferty z Allegro Lokalnie nie będą dostępne w REST API" ("No, Allegro Lokalnie offers will not be available in the REST API"). — https://github.com/allegro/allegro-api/issues/2267
  - The public `GET /offers/listing` is no longer granted (2026-11-17). — https://github.com/allegro/allegro-api/issues/14335
- **Messaging API:** `POST /messaging/messages` requires an `order`, so you can't ask before buying. — https://developer.allegro.pl/swagger.yaml
- **Search page (observed):**
  - `GET https://allegrolokalnie.pl/oferty/q/plecak` → 200 server-rendered HTML (Phoenix LiveView).
  - It contains a JSON-LD `ItemList` with 60 items (name, url, image, price).
  - Offer pages contain the full description.
- **robots.txt** disallows only `/oferty/wystaw/*` (and some `/api/...` paths for Googlebot).
- **Anti-bot (observed):**
  - allegro.pl answers 403 to curl, with DataDome headers.
  - allegrolokalnie.pl showed no DataDome markers on 2 requests.
- **ToS** (Regulamin in force from 4 Dec 2026): https://policies.allegro.com/doc/dcea8301ef8884a642b5fa20bc118662dff352216fb43e5e2570d691eba8b83d
  - §10.10 requires consent for downloading or using data and names scraping with bots.
  - §10.11 bans bots and data-extraction tools.
  - §2.8: automated login is at the user's own risk.
  - §2.12: Allegro may suspend accounts and apply bot-blocking measures.
- **Project decision:** Allegro is dropped from DealHound. A deeper technical check is in [search-olx-lokalnie.md](search-olx-lokalnie.md).

## Bottom line

| Capability | OLX.pl | Allegro Lokalnie |
|---|---|---|
| Official API search | ❌ partner-only, own ads | ❌ not covered, listing endpoint closed |
| Public search | ✅ `/api/v1/offers/` JSON | ✅ technically (JSON-LD), ❌ ToS |
| Official messaging for buyers | ❌ | ❌ |
| Messaging via logged-in browser | ⚠️ possible, account risk | ⚠️⚠️ DataDome on login |
