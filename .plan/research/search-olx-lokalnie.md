# DealHound research: searching OLX.pl and Allegro Lokalnie

- **Date of observations:** 2026-12-12, 17:52–18:04 CET.
- **Method:** plain `curl` GETs. The User-Agent was `DealHound-research/0.1 (student project)` (plus 2 probes with curl's default UA). Requests were at least 2.5 s apart. No cookies were kept, and there was no login, no POST and no captcha solving.
- **Request count:** about 53 requests to the target hosts in total (about 37 to olx.pl, about 14 to allegrolokalnie.pl, 2 JS bundles from a Google Cloud Storage CDN). GitHub code search and web search were used for the open-source evidence.
- **How claims are marked:**
  - `observed:` means I saw it in a live request today.
  - `source:` means an external page or repo.
  - **(inference)** means my own interpretation.
- **ToS:** the owner has accepted ToS concerns for this demo. This report covers only the technical side. Two places still need an owner decision, and they are flagged where they come up: (a) OLX `robots.txt` versus the geo endpoint, and (b) Lokalnie's captcha.

---

## PART A — OLX.pl

### A0. Response shape and hard limits (confidence: HIGH)

**Basic search request**
- observed: `GET https://www.olx.pl/api/v1/offers/?offset=0&limit=5&query=rower&sort_by=created_at:desc` → 200.
- The response has `data[]`, `metadata` and `links` (`self`, `next`, `first`, and `previous` when offset > 0).
- Each offer has these keys: `id, url, title, last_refresh_time, created_time, valid_to_time, pushup_time, description, promotion, params, key_params, business, user, status, contact, map, location, photos, partner, category, delivery, safedeal, shop, offer_type, …`.
- Price is in `params[key=="price"].value.value` (PLN), with a `negotiable` flag. Condition is in `params[key=="state"].value.key` (`used` / `new` / `damaged` / `refurbished`).

**Limits**
- `limit` can be at most **50**.
  - observed: `GET …/api/v1/offers/?offset=0&limit=100&query=plecak` → **400** `"limit: This value should be between 0 and 50."`
- `offset` can be at most **1000**.
  - observed: `GET …/api/v1/offers/?offset=2000&limit=40&query=rower&sort_by=created_at:desc` → **400** `"offset: This value should be between 0 and 1000."`
  - observed: `offset=1000` → 200 with 52 items and no `links.next`.
  - So the deepest reachable result is about 1000 + 50.
- `metadata.total_elements` is always capped at **1000**. The real count is in `metadata.visible_total_count`.
  - observed: 295 485 for "rower" nationwide.
  - observed: 7 825 for "plecak" in Kraków +30 km.
- Broad queries can never be paged through completely. Narrow them with filters.

**Promoted ads**
- Promoted ads are mixed into the results **in addition to** `limit` organic results. Their positions are listed in `metadata.promoted` (and in `metadata.source.organic` / `metadata.source.promoted`).
  - observed: with limit=40, pages had 52 items, of which 40 were organic. The promoted indices were `[0,1,2,13,14,15,25,26,27,38,39,40]`.
- The same ad can appear both as promoted and as organic on one page.
  - observed: id 1118518816 at index 0 (promoted) and again at index 44 (organic).
- `offset` counts organic results only.
  - observed: across offsets 0–200 with limit=40, there were 240 organic ids and 0 duplicates.
  - observed: one `links.next` pointed to `offset=39` after limit=40, apparently because of that de-duplicated item.
- **Recommendation:** follow `links.next.href` instead of computing offsets, and de-duplicate by `id`.

### A1. Location filtering (confidence: HIGH)

**Parameter names** (all verified against the API):

| Param | Meaning | Evidence |
|---|---|---|
| `city_id` | OLX city id | observed: `…&city_id=8959&distance=10…` → results in Kraków plus Skawina, Zielonki, Zabierzów… |
| `region_id` | voivodeship id (optional when `city_id` is given) | observed: the web page's own API call uses both, `…&region_id=4&city_id=8959…` (in `__PRERENDERED_STATE__.listing.listing.links`) |
| `district_id` | city district | observed: `GET …/api/v1/offers/?offset=0&limit=40&query=rower&city_id=8959&district_id=259&sort_by=created_at:desc` → 52/52 results in "Kraków, Bronowice" |
| `distance` | radius in km around the city | observed: works with `city_id`. The allowed UI values are `0,2,5,10,15,30,50,75,100` (from the `<select>` in the HTML of `https://www.olx.pl/krakow/q-rower/`) |

**Resolving a city name to an id.** There are three working options:

1. **Autocomplete (best for free text):** `GET https://www.olx.pl/api/v1/geo-encoder/location-autocomplete/?query=Kraków` → 200.
   - It returns `data[]` entries of the form `{city:{id,name,normalized_name,lat,lon}, municipality, county, region:{id,name,normalized_name}}`.
     - observed: Kraków → `city.id=8959`, `region.id=4`.
   - Ambiguous names come back as several entries with different counties.
     - observed: `?query=Zaborów` → ids 20305, 20301, 20303… with slugs like `zaborow_20305`.
   - source: open-source users of this endpoint include `nikuscs/olx-tracker` (`src/api/client.rs`), `meex28/instant-home-hunt`, `mjuchiewicz/mieszkania` and `Toki1043/estate-tracker`, found via GitHub code search for `geo-encoder/location-autocomplete`.
   - ⚠ Owner decision: this path falls under `Disallow: /api/` in robots.txt (see A5).
2. **Slug to ids (allowed by robots.txt):** `GET https://www.olx.pl/api/v1/friendly-links/query-params/krakow/` → 200.
   - It returns `{"data":{"region_id":4,"city_id":8959},"metadata":{… names.location.city {id,name,normalized_name,lat,lon} …}}`.
   - The slug is OLX's `normalized_name`. That is the lowercase name without diacritics, plus a `_<id>` suffix when the name is ambiguous.
   - It does **not** work for category paths.
     - observed: `…/friendly-links/query-params/sport-hobby/rowery/krakow/` → 404 `"unknown method or incorrect parameters"`.
     - observed: `…/sport-hobby/rowery/` → 404.
3. **Districts:** `GET https://www.olx.pl/api/v1/geo-encoder/cities/8959/districts/` → 200.
   - It returns `[{id:285,city_id:8959,name:"Bieńczyce",latitude,longitude,radius}, …]`.
   - District facets with counts also appear in a listing page's `__PRERENDERED_STATE__.listing.listing.metaData.facets.district`.

**Endpoints that do not exist:**
- observed: `/api/v1/geo-encoder/?query=…` → 404.
- observed: `/api/v1/locations/autocomplete/?query=…` → 404.

### A2. Category, sorting and other filters (confidence: HIGH for the listed params)

**Category**
- `category_id` includes all sub-categories.
  - observed: `category_id=767` (Sport i Hobby) returned items in 1650, 1651, 4327, 4243, … .
- **Category list:** every listing HTML page embeds the full category tree in `__PRERENDERED_STATE__.categories.list`.
  - observed: 3 378 entries in the form `{id,name,normalizedName,path,parentId,children,…}`, for example `461 "Rowery" path sport-hobby/rowery`, `1651 "Rowery górskie"`, `1650 "Rowery miejskie"`.
  - Fetch it once, cache it, and map name or path to id.
- **Category counts for a query:** `GET https://www.olx.pl/api/v1/offers/metadata/search-categories/?query=rower&city_id=8959` → 200.
  - It returns `{"data":{"total_count":15367,"categories":[{"id":767,"count":13693},{"id":461,"count":13207},…]}}`.
  - Useful for suggesting a category to the user.
  - source: also used in `xDepcio/olx-scraper` (`src/olx_scraper/endpoints/fetch_categories.py`).

**Sorting**
- `sort_by` accepts `relevance:desc`, `created_at:desc`, `filter_float_price:asc` and `filter_float_price:desc`.
  - observed: the `sort_by` filter definition in `__PRERENDERED_STATE__.listing.filters.data.sort_by`.
- **Important (inference from observed data):** `created_at:desc` actually orders by **`last_refresh_time`**, not `created_time`. Sellers refresh ads, and paid "pushup" refreshes bump old ads back to the top.
  - observed: in the Kraków "rower" query, organic item #3 had `created_time 2026-07-02` but `last_refresh_time 2026-12-12T17:34`, ahead of ads created on 2026-12-12.
  - observed: the order of `last_refresh_time` is almost monotonic, with only minute-level jitter.

**Other filters**
- `filter_float_price:from` / `filter_float_price:to` work.
  - observed: all 51 prices were between 300 and 1500.
- `filter_enum_state[0]=used` works.
  - observed: all results had `state=used`.
  - The allowed values are `used`, `new`, `damaged` and `refurbished`. Use `[0]`, `[1]`, … for multiple values.
- `owner_type=private|business` works.
  - observed: all results had `business:false`.
- There are 399 filter definitions in `__PRERENDERED_STATE__.listing.filters.data`.
  - Most are category-specific, for example `filter_enum_brand`, `filter_enum_framesize` and `filter_enum_wheelsize`.
  - Each definition lists the category ids it applies to.

**Copy-paste example (verified, 200):**
```
https://www.olx.pl/api/v1/offers/?offset=0&limit=40&query=rower&city_id=8959&distance=10&category_id=767&sort_by=created_at:desc&filter_float_price:from=300&filter_float_price:to=1500&filter_enum_state%5B0%5D=used&owner_type=private
```

### A3. Detecting new and removed offers (confidence: HIGH for the HTTP behaviour; MEDIUM for the algorithm, which is inference)

**New offers.** Poll with `sort_by=created_at:desc` and a narrow filter set.

Two pitfalls, both from the observations in A0 and A2:
- Promoted items are not in time order. Skip the indices in `metadata.promoted` when deciding when to stop.
- Refreshed old ads come back to the top, so "stop at the first known id" fails.

Suggested algorithm (inference):
1. Keep a watermark `W = max(last_refresh_time)` of the organic items from the previous poll.
2. Page forward until an organic item has `last_refresh_time < W - 10 min`. The slack covers the observed minute-level jitter.
3. Classify each item:
   - id never seen → **new**. Optionally also require `created_time >= first_poll` to ignore old ads that were just refreshed.
   - id seen but price changed → **price drop**.
4. With limit=40, one or two requests per saved search per poll are usually enough.
   - observed: Kraków +30 km "plecak" had about 40 organic refreshes in roughly 1 h.

**Removed or sold offers.** Use the single-offer JSON endpoint (see A4).
- Ended recently: observed `GET https://www.olx.pl/api/v1/offers/1109127005/` → **410** `{"error":{"status":410,"detail":"Gone"}}`. The HTML page `…/d/oferta/iphone-13-pro-128gb-CID99-ID1d3MBf.html` → **410**, and its i18n text shows "To ogłoszenie nie jest już dostępne".
- Deleted long ago: observed `GET https://www.olx.pl/api/v1/offers/718850332/` → **404** `{"error":{"status":404,"detail":"Ad not found."}}`. The HTML page `…/d/oferta/agricola-pl-gra-planszowa-pierwsze-wydanie-CID767-IDMEdOc.html` → **404**.
- Still active: observed `GET https://www.olx.pl/api/v1/offers/1086537419/` → 200, `status:"active"`, plus `valid_to_time`.
- Treat **404/410 as gone**. Treat 403, 429 and 5xx as **unknown**, and retry later.

**URL slug ↔ numeric id.** The `ID…` part of the URL is the numeric id in base62 with the alphabet `0-9a-zA-Z`.
- observed/verified: `ID1dBdJQ` = 1117096150, `IDZ6jpC` = 902861088, `ID1d3MBf` = 1109127005.
- This lets you go from a stored URL to the JSON endpoint.

### A4. Full details of one offer (confidence: HIGH, with a caveat)

**JSON endpoint**
- observed today: `GET https://www.olx.pl/api/v1/offers/1117096150/` → **200** (`server: nginx`, `via … CloudFront`, `x-cache: Miss from cloudfront`).
- observed: the same result with curl's default UA, and also without the trailing slash.
- It returns the same object shape as the search results.
- The **earlier 403** in the brief was not reproduced. It is probably intermittent or CloudFront/WAF-dependent (inference). Treat 403 as "unknown" and fall back to HTML.

**HTML fallback**
- observed: `GET https://www.olx.pl/d/oferta/rower-gravelowy-karbonowy-flatbar-CID767-ID1dBdJQ.html` → 200, about 2 MB.
- It contains `window.__PRERENDERED_STATE__ = "<JSON-encoded string>"`. Parse it with `json.loads(json.loads(m.group(1)))`.
- The object is `state.ad.ad` with these keys: `id, title, description, category, map, isBusiness, url, createdTime, lastRefreshTime, validToTime, isActive, status, params, price{regularPrice{value,currencyCode,negotiable}}, photos[], location{cityName,cityId,regionId,districtId…}, contact{chat,phone,negotiation…}, user{id,name,created,lastSeen…}, …`.
- The page also contains one `application/ld+json` block and `__INIT_CONFIG__`.
- The same `__PRERENDERED_STATE__` pattern is on search pages, under `state.listing.listing.ads`. Each ad there already includes the full `description`.
- Note: the search API already returns the full description and params, so single-offer fetches are only needed for liveness checks.

### A5. Stability: how long `/api/v1/offers/` has been used (confidence: MEDIUM-HIGH)

**Archive and GitHub dates**
- source: Wayback CDX (`https://web.archive.org/cdx/search/cdx?url=olx.pl/api/v1/offers*`) → earliest capture **2022-08-02** of `https://www.olx.pl/api/v1/offers/` (status 200).
- source: the earliest GitHub commits I found that use it:
  - `tiit-learn/simple_olx` — `https://www.olx.kz/api/v1/offers/?user_id=…`, commit 2022-05-08 (https://github.com/tiit-learn/simple_olx/commit/1f52c00eeb8192a2b9f414b7c99c28a3309e41a4)
  - `syroiezhin/OLX-parse` — `olx.ua/api/v1/offers/`, 2022-07-09 (https://github.com/syroiezhin/OLX-parse/commit/a17acbe6ebea2b7389516895e6504a7390568c13)
  - `samikoz/scrapes` — `https://www.olx.pl/api/v1/offers/{}`, 2022-10-25 (https://github.com/samikoz/scrapes/commit/0cd88efa1ffb81850eaf0673f62d41173d0e9d14)
- source: GitHub code search for `"olx.pl/api/v1/offers"` returns more than 100 repos, with active ones created up to 2026.
- Conclusion: the endpoint has been publicly used for at least about 4.5 years, on several OLX country sites.

**robots.txt**
- observed: `GET https://www.olx.pl/robots.txt` contains `Disallow: /api/` but also explicitly `Allow: /api/v1/offers/`, `Allow: /api/v1/targeting/` and `Allow: /api/v1/friendly-links/`.
- That suggests OLX tolerates crawling of the offers endpoint (inference).
- `geo-encoder` and `offers/metadata/…` are **not** in the allow-list. **Owner decision:** to stay within robots.txt, resolve cities via `friendly-links`, or with a one-off lookup cached locally, instead of calling `location-autocomplete` at runtime.

### A6. Rate limits (confidence: MEDIUM — small sample)

- observed: about 37 requests to `www.olx.pl` between 17:52 and 18:03, spaced 2.5–40 s apart, including 7 consecutive API calls about 3 s apart (18:00:43–18:01:05).
- **All returned their expected status.** That means 200, the 400 validation errors, and the 404/410s on dead ads. There were no 403, 429 or captcha pages.
- There are no rate-limit headers. Responses carry `cache-control: no-store` and `x-cache: Miss from cloudfront`.
- Not tested: sustained load or parallel requests.
- Suggested budget for DealHound (inference): at most 1 request per 2–3 s per host, polling each saved search every 5–15 min, with back-off on 403/429.

---

## PART B — Allegro Lokalnie

### B7. Search URL parameters (confidence: HIGH)

**URL structure.** Search pages are SEO-path URLs plus query parameters. The pattern below comes from `buildSearchUrl` / `getListingSeoUrl` in `app-*.js` and `listing-*.js` on `lokalnie-prod-assets.storage.googleapis.com`:

```
https://allegrolokalnie.pl/oferty[/{categoryPath}][/q/{phrase}][/{citySlug}][/{conditionSlug}]?odleglosc=&price_from=&price_to=&sort=&page=&zrodlo=&typ=&stan=
```

| Param | Values | Evidence |
|---|---|---|
| `/q/{phrase}` | URL-encoded phrase | observed: `/oferty/q/plecak` → 200 |
| `/{citySlug}` | slug from `/api/cities/` | observed: `/oferty/q/plecak/krakow?…` → title "Plecak - Kraków"; 59/60 results in Kraków or nearby |
| `odleglosc` | km; UI options 0, 5, 10, 25, 50, 75, 100 | observed: the filter text on the category page shows "+0 km +5 km +10 km +25 km +50 km +75 km +100 km"; `odleglosc=10` and `odleglosc=25` gave Kraków plus nearby towns (Wieliczka, Wola Radziszowska) |
| `price_from`, `price_to` | PLN (decimals allowed) | observed: `price_from=50&price_to=200` → all 60 prices between 50 and 200 |
| `sort` | `startingTime-desc` (newest), `price-asc`, `price-desc`, `distanceFrom-asc`; default is relevance | observed: the `<select name="sort">` options |
| `page` | 1-based; the page reports `pages_count` and `next_page_url` | observed: `…&page=2` → "Strona 2", 60 new uuids, 0 overlap with page 1; navigation JSON in the `data-mlc-listing-navigation` attribute: `{"page":2,"has_next_page":true,"pages_count":6,"next_page_url":"…&page=3…"}` |
| `zrodlo` | `lokalnie`, `allegro` (both by default) | observed: by default 6 of 60 results linked to **allegro.pl** offers; `zrodlo=lokalnie` → 0 allegro.pl links. **Always set `zrodlo=lokalnie`**, because allegro.pl pages are DataDome-protected |
| `typ` | `kup-teraz`, `ogloszenie`, `licytacja` | observed: checkbox values |
| `stan` | `nowe`, `bardzo-dobre`, `ze-sladami-uzytkowania`, `uszkodzone`, `cyfrowe`, `kolekcjonerskie` | observed: checkbox values; the canonical URL moves it into the path (`…/krakow/ze-sladami-uzytkowania`) |
| category path | `{parent-slug}/{slug}-{numericId}`, e.g. `artykuly-szkolne/plecaki-szkolne-50678` | observed: `GET /oferty/artykuly-szkolne/plecaki-szkolne-50678/krakow?odleglosc=25&sort=startingTime-desc&zrodlo=lokalnie` → 200, 60 school backpacks. Category links (about 450) appear in every listing page as `href="/oferty/…-<id>"` |

**City resolution**
- observed: `GET https://allegrolokalnie.pl/api/cities/?name=Krak` → 200 `{"cities":[{"id":"daaede3e-…","name":"Kraków","state":"małopolskie","slug":"krakow","county":"Kraków"}, {"name":"Krąków","slug":"krakow-3c4",…}, …]}`.

**What a results page contains**
- The `application/ld+json` `ItemList` has 60 items with `name`, `url`, `offers.price`, `itemCondition` and `image`.
- The `<article>` cards add:
  - the offer **uuid** in `data-card-analytics-click="…"` (and in `data-mlc-follow-button-controller`)
  - the city in `<address itemprop="address">`
  - the type (`mlc-itembox__offer-type--buy_now|classified|bidding`)
  - badges such as "Sprzedający: osoba prywatna"
  - a promoted section ("Ogłoszenia promowane") before "Ogłoszenia".
- There is **no timestamp** on the cards or in the JSON-LD. Detecting new offers therefore means "uuid not seen before" on page 1 or 2 of `sort=startingTime-desc` (inference).
- The offer page has full details. observed: `GET /oferta/plecak-turystyczny-ze-stelazem-z-czasow-prl-oryginal` → 200, with:
  - microdata (`itemprop="price"`, `availability` = `InStock`, `itemCondition`, `sku` = uuid)
  - a description in `#offer-description-content`
  - a JSON attribute `data-mlc-seller-details` = `{location:{state,city}, seller:{id,name,type:"individual",lastSeen}, offer:{id,type,isAvailable,priceNegotiable,…}}`.

**Copy-paste example (verified, 200 before the block):**
```
https://allegrolokalnie.pl/oferty/q/plecak/krakow?odleglosc=10&price_from=50&price_to=200&sort=startingTime-desc&zrodlo=lokalnie&page=2
```

### B8. Blocking (confidence: HIGH that a block happens; LOW on its exact trigger)

**I was blocked after about 12–14 requests in about 2.5 minutes.**

Before the block:
- observed: 17:52–18:03:39, these requests all succeeded (200/30x):
  - `robots.txt`
  - 5 search/category pages
  - `/api/cities/`
  - 1 offer page
  - 3 login-gated URLs (302)
  - 1 nonexistent offer slug (301 → `/o/oferta/…`)
- None contained "datadome" or captcha markers.

The block:
- observed: from 18:03:49, 3 consecutive requests → **HTTP 429**:
  - `/o/oferta/<nonexistent>`
  - `/oferty/q/rower/krakow?odleglosc=25&sort=startingTime-desc&zrodlo=lokalnie`
  - the same URL with `&page=2`
- The body was "Please enable JS and disable any ad blocker" plus `<iframe src="https://allegrocaptcha.com/captcha-frontend/allegrolokalnie.pl/<uuid>">` and a reload script that adds `dd_referrer`. This is a DataDome-style interstitial served through Allegro's own captcha domain (inference from the `dd_` naming and the page template).
- Per the rules, I stopped all Lokalnie requests at that point. I did not measure how long the block lasts.

Likely contributing factors (inference):
- No cookie jar: every response set a fresh `_cmuid` and `wdctx` device-context cookie that I never sent back.
- A non-browser UA.
- Probing auth-gated and nonexistent URLs.

Corroboration:
- source: https://github.com/hkubus/scout/blob/main/docs/marketplace-apis.md (updated 2026-09-21) reports the same thing: "HTML pages got … 429 AllegroCaptcha (allegrolokalnie.pl)".
- The same document claims the undocumented `allegrolokalnie.pl/api/*` JSON endpoints (`/api/offers/{uuid}`, `/api/similar_offers`, `POST /api/additionaldata/offers`, `/api/search/suggestions/`) kept returning 200 while HTML was challenged. I did **not** test this.
- ⚠ Using those endpoints specifically to get around the captcha would be working around bot protection. **Owner decision.** Note also that they offer no phrase search.

**Practical conclusion (inference):** Lokalnie HTML search is feasible only at a **very low rate**: a few requests per poll, minutes apart, with a persistent cookie jar. It must degrade gracefully, meaning "source temporarily unavailable" on a 429. It is not suitable for the OLX-style poll-every-few-minutes approach without a real browser.

robots.txt:
- observed: `GET https://allegrolokalnie.pl/robots.txt` contains only `Disallow: /oferty/wystaw/*` for `*`.
- `Disallow: /api/additionaldata/offers`, `/api/similar_offers` and `/mobile_api` apply to Googlebot only.

### B9. Messaging on Lokalnie (confidence: HIGH for the flow; MEDIUM for whether automation is feasible)

**How a buyer contacts a seller**
- The offer page has a **"Napisz"** button.
  - observed: `<a href="/konwersacje/04bf2a7f-ffc1-4cf8-9825-5700b9dcc414" data-ask-about-offer-link='{"offer_id":"04bf2a7f-…"}'>`.
  - The conversation URL is `/konwersacje/{offer_uuid}`.
- The inbox is `/wiadomosci` (masthead link `data-testid="chat-messages"`).
- Login is required:
  - observed: `GET /wiadomosci` → **302**
  - observed: `GET /konwersacje/{uuid}` → **302**
  - observed: `GET /logowanie` → **302**
  - All three go to `https://allegro.pl/auth/oauth/authorize?redirect_uri=https://allegrolokalnie.pl/auth/allegro/callback?redirect_path=…&client_id=lokalnie_prod2&response_type=code&prompt=confirm`.
- So login is an **OAuth flow on allegro.pl**, which is DataDome-protected (known from the brief: allegro.pl → 403 DataDome to curl). The login button text is "Zaloguj kontem Allegro".
- The pages are Phoenix LiveView.
  - observed: `data-phx-session` on the offer page.
  - observed: `LiveSocket("/live", …)` in `app-*.js`.
- The chat UI is gated behind `/wiadomosci`; the public bundles only have flags such as `chat_debug_ui_errors` and `temp_inbox_read_and_delivered_message_indicators`.
- No chat endpoints were visible in the two public bundles I downloaded.

**Open-source evidence of automated messaging**
- source: `filipwojnicki/ecommerce-autoresponder` (https://github.com/filipwojnicki/ecommerce-autoresponder, file `src/providers/services/allegrolokalnie-provider.service.ts`, commits 2025-01-14 to 2025-03-15). It is a **seller-side** auto-replier that reuses cookies from a logged-in browser and sends a desktop-Chrome UA to `https://allegrolokalnie.pl/api`. It calls:
  - `GET /api/chat/inbox?page_size=20&page=1`
  - `GET /api/chat/messages?conversation_id={id}`
  - `POST /api/chat/messages` with body `{"id":"<uuid4>","conversation_id":"…","type":"text","content":{"body":"…"}}`
  - `POST /api/chat/messages/{id}/mark_as_read`
- This shows that a JSON chat API exists behind the session cookie, at least as of early 2025.
- I did not find an endpoint for **starting** a new conversation as a buyer. The web flow goes through `/konwersacje/{offer_uuid}`.
- I found no other public repo that automates buyer messaging on Lokalnie (GitHub code search: `allegrolokalnie.pl/konwersacje` → 0 hits).

**Is automating it through a real logged-in browser plausible? (inference)**

Plausible:
- Playwright `launch_persistent_context(user_data_dir=…)`, or `chromium.connect_over_cdp("http://localhost:9222")` to the user's own Chrome started with `--remote-debugging-port`.
- The user logs in **manually once**, and any allegro.pl captcha is handled by the human.
- DealHound then opens `https://allegrolokalnie.pl/konwersacje/{offer_uuid}`, fills the message box and clicks send.
- This is the same approach `hkubus/scout` uses for its fallback (`chromium.connectOverCDP(SCOUT_BROWSER_WS)` with imported sessions, as described in its docs).

Risks:
- The UI is LiveView over a websocket, so selectors and timing can change.
- Session cookies expire, so the user must log in again.
- Unusual messaging patterns can get the Allegro account flagged. That affects the user's real Allegro account, not just Lokalnie.

Safest design for a demo: **human-in-the-loop**. DealHound drafts the message and opens the conversation page in the user's own browser, and the user presses "send". Full auto-send should be optional and rate-limited, for example a handful of messages per day.

---

## What works / what doesn't

| Capability | OLX.pl | Allegro Lokalnie |
|---|---|---|
| Keyword search (no login) | ✅ JSON `GET /api/v1/offers/` (observed 200 ×~30) | ✅ SSR HTML plus JSON-LD (observed 200), but ⚠ 429 captcha after about 12 requests in about 2.5 min |
| Location filter | ✅ `city_id` (+`region_id`), `district_id`, `distance` (km) | ✅ `/{citySlug}` path + `odleglosc` |
| City name → id | ✅ `geo-encoder/location-autocomplete` (robots-disallowed), `friendly-links/query-params/{slug}/` (allowed) | ✅ `/api/cities/?name=` |
| Category filter | ✅ `category_id` (includes children); tree in `__PRERENDERED_STATE__.categories` | ✅ `/oferty/{parent}/{slug}-{id}/…` |
| Price / condition / private-only | ✅ `filter_float_price:from/to`, `filter_enum_state[0]`, `owner_type=private` | ✅ `price_from/price_to`, `stan`, `typ`; private shown only as a badge |
| Sort by newest | ✅ `sort_by=created_at:desc` (really by last refresh) | ✅ `sort=startingTime-desc` (no timestamps exposed) |
| Pagination depth | ⚠ `limit` ≤ 50, `offset` ≤ 1000 (400 beyond) | ✅ `page=N`, 60 per page, `pages_count` given |
| Excluding promoted ads | ✅ `metadata.promoted` indices | ✅ separate "Ogłoszenia promowane" section |
| Full offer details | ✅ JSON `/api/v1/offers/{id}/` (200 today; 403 seen earlier) or HTML `__PRERENDERED_STATE__` | ✅ HTML microdata + `data-mlc-seller-details` JSON (subject to the same captcha) |
| Removed/sold detection | ✅ 410 Gone (recently ended), 404 (long gone) on JSON and HTML | ❓ not verified (blocked before testing a real ended offer) |
| Polling every 5–15 min | ✅ no throttling seen at about 3 s spacing | ❌ not at that rate over plain HTTP; very low rate or a real browser needed |
| Endpoint longevity | ✅ public use since at least 2022-05 (GitHub) / 2022-08 (Wayback) | ⚠ HTML structure fine; bot protection is the limit |
| Messaging a seller | not researched here | ⚠ needs Allegro OAuth login (allegro.pl, DataDome). Possible via the user's own logged-in browser (Playwright persistent profile / CDP); seller-side JSON chat API exists in OSS (2025). Recommend human-in-the-loop send |

## Raw request log (summary)

- OLX: about 37 requests, all with the expected status, no throttling. Statuses seen: 200; 400 for validation; 404 for an unknown endpoint path or a deleted ad; 410 for an ended ad.
- Lokalnie: robots 200 → search 200 → cities 200 → search 200 → page 2 200 → category 200 ×2 → offer 200 → `/wiadomosci`, `/konwersacje`, `/logowanie` 302 → missing offer 301→308 → **429 captcha ×3**, then stopped.
- CDN: 2 JS bundles from `lokalnie-prod-assets.storage.googleapis.com` (200), plus 3 OLX JS/HTML assets.
