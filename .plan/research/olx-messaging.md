# OLX.pl messaging for DealHound: how a Python program can message sellers and read their replies

Researched 2026-12-12. Scope: send a message to the seller of a specific OLX.pl listing, and read the seller's replies, automatically, from the user's own OLX account.

**Method.** Plain HTTP GETs of public olx.pl pages and JS bundles (about 40 requests, 1.5–2 s apart). I also read the official Partner API spec, Playwright, Chrome and AWS docs, and the source of open-source projects found with `gh search code`. I did not log in, send a message or touch a captcha. Two unauthenticated GETs were made to the chat API and the inbox page, and they were not used further.

**Legend.** **[FACT]** means directly observed or quoted from a primary source. **[INFERENCE]** means my reading of the evidence. **[UNVERIFIED]** means plausible but not checked in this session.

---

## TL;DR

- **[FACT]** OLX.pl's web chat runs on an undocumented but simple REST API at `https://api.chat.olx.pl` (plus `https://api.classifieds.chat.olx.pl` and `wss://ws.chat.olx.pl`). It takes `Authorization: Bearer <JWT>` and **no cookies** (`credentials:"omit"`).
- **[FACT]** It has an endpoint that **creates a new conversation about an ad**: `POST /api/conversations` with `{ad_id, message:{...}}`. The official Partner API cannot do this.
- **[FACT]** Three open-source projects created in 2026 already use exactly this API from outside the browser. Two are Go Matrix bridges (send, read, and "start a chat about an ad"). One is a TS deal monitor that reads the inbox. They get the token from OLX's own OAuth login (AWS Cognito at `login.olx.pl`, PKCE, public client) and renew a ~15-minute token with a refresh token.
- **Recommendation:** a hybrid design.
  1. The user logs in once by hand in a real browser window.
  2. DealHound takes the refresh token from that session.
  3. A small Python `httpx` client calls `api.chat.olx.pl` to start chats, reply, and poll for replies.
- **Fallback:** Playwright driving the web UI with a persistent profile.
- Email notifications are only a weak read-side backup, because it is unknown whether they contain the message text.

---

## 1. Internal web chat API (olx.pl JS bundles) — confidence: HIGH

### 1.1 Where the API lives

- **[FACT]** The page config embedded in the olx.pl HTML contains:
  ```
  "chatApiConfig":{"api":{"classifieds":"https://api.classifieds.chat.olx.pl","core":"https://api.chat.olx.pl"},"ws":{"url":"wss://ws.chat.olx.pl"}}
  ```
  Observed: `GET https://www.olx.pl/` → 200, 2.1 MB HTML, inline state JSON.
- **[FACT]** The chat client is a shared library, `@olxeu-u2u/chat-js-core` version `1.5.0`, loaded through module federation. It is listed in the webpack runtime, observed via `GET https://www.olx.pl/app/static/js/main.c39667e81.js`. The library code is in:
  - `https://www.olx.pl/app/static/js/74146.3dd2ec090.chunk.js`
  - `https://www.olx.pl/app/static/js/46816.d6523aca8.chunk.js`

  Hashes change with every deploy. The chunk map in `main.*.js` gives the current names.
- **[FACT]** Unauthenticated call. Observed: `GET https://api.chat.olx.pl/api/conversations` (no token) → `HTTP/2 401 {"error":"Unauthorized"}`. The response is served through AWS API Gateway and CloudFront (headers `apigw-requestid` and `x-amz-cf-pop: WAW51-P2`). There was no Cloudflare or bot-challenge page.

### 1.2 Endpoints found in the bundle

Paths are relative to `core` (`https://api.chat.olx.pl`) unless noted.

| Purpose | Method and path | Evidence |
|---|---|---|
| List conversations | `GET /api/conversations` with header `X-Api-Version: 2`. Query params `offset`, `limit` (the web uses 40), `ad_id`, `buyer_uuid`. Pagination via `links.next.href` | **[FACT]** chunk 46816 |
| Find the conversation for an ad | `GET /api/conversations?ad_id=<id>[&buyer_uuid=..]` → `list[0].id`, or 403 if none | **[FACT]** chunk 46816 |
| Get one conversation with its messages | `GET /api/conversations/{id}` (`X-Api-Version: 2`), 404 if gone | **[FACT]** chunk 46816 |
| Unread counters | `GET /api/conversations/counters` | **[FACT]** chunk 46816 |
| Mark read | `POST /api/conversations/{id}/read` with `{event_uuid}` | **[FACT]** chunk 46816 |
| **Start a new conversation about an ad** | `POST {classifieds}/api/conversations` with body `{ad_id:<number>, message:{message_id:<uuid>, text:..., ...}}`. The client sends this to `classifieds` when a feature flag is on, otherwise to `core` | **[FACT]** chunk 74146: `t.ad_id=Number(n),t.message.message_id||(t.message.message_id=(0,o.Z)()),[4,e.post("/api/conversations",t)]`. The flag choice is in `olxeuweb.chat.olx-chat-service-context-wrapper.ba14fa5bd.chunk.js` (`M=e(A)?C:w`) |
| **Reply in an existing conversation** | `POST /api/conversations/{id}/messages` with `{message:{message_id:<uuid>, text, attachments?}}` | **[FACT]** chunk 74146 |
| Typing indicator | `POST /api/typing` with `{conversation_id, type}` | **[FACT]** chunk 74146 |
| Save, trash, delete | `POST/DELETE /api/conversations/saved[/id]`, `/api/conversations/trash[/id]`, `DELETE /api/conversations/{id}` | **[FACT]** chunk 74146 |
| Attachment upload | `POST /api/apollo/token` (on www.olx.pl) → token → `POST https://ireland.apollo.olxcdn.com/v1/temp-files` | **[FACT]** chunks 74146 and 97402 |
| Live events | WebSocket `wss://ws.chat.olx.pl`. Auth goes in the **subprotocol list**: `["X-Client=<site>", "X-Client-Version=<v>", "access_token=<JWT>"]`. Client pings with `{"action":"ping"}` every 300 s | **[FACT]** chunk 74146 |

**Request headers [FACT]** (chunk 46816):

- `Authorization: Bearer <token>`
- `X-Site-Code: olxpl`
- `X-Client: DESKTOP|MWEB`
- `X-Client-Version`
- `Content-Type: application/json`
- `Accept-Language`

The fetch uses `credentials:"omit"`, so **no cookies are sent**. A 401 triggers a token refresh and one retry.

**Data model [FACT]** (chunk 46816 parser):

- **Conversation:** `id`, `context` (the ad: `id`, `title`, `image_url`, `context_data`), `respondent` (`id`, `site_code`, …), `messages[]`, `unread_count`, `archived`, `read_only`, `is_observed`, `user_id`, `user_uuid`.
- **Message:** `id`, `user_id`, `user_uuid`, `created_at`, `read_at`, `text`, `attachments`, `type` (`standard` or `system`).

### 1.3 Where the token comes from

- **[FACT]** The chat wrapper gets the token from the app's auth context (`getAuthToken()` → `.accessToken`), decodes it as a JWT, and checks `exp`. It logs `"CHAT: EXPIRED TOKEN DETECTED"` when it is expired. Source: the chat-service-context-wrapper chunk.
- **[FACT]** Auth config embedded in `GET https://www.olx.pl/myaccount/answers/` (public HTML shell, 200):
  ```
  "authConfig":{"cognito":{"host":"login.olx.pl","client_id":"6j7elk01p32o648o1io8lvhhab","issuer":"https://cognito-idp.eu-west-1.amazonaws.com/eu-west-1_dUjFuvTf4"},
                "auth0":{"host":"auth.olx.pl","client_id":"JkcMrs31dVPp7d6o6mribrVC26wZgbag",...}}
  ```
  The same HTML contains a feature flag named `identity-migration-useAuth0`. **[INFERENCE]** OLX is migrating its login from Cognito to Auth0, so the token issuer may change.
- **[FACT, third-party source]** matrix-olx gives a console snippet that reads the web session's refresh token from **localStorage**, under a key starting with `@@auth0spajs@@::`. Source: https://github.com/MaximilianGaedig/matrix-olx/blob/HEAD/pkg/connector/login.go (`tokenSnippet`).

  **[INFERENCE]** The web session keeps its tokens in localStorage, not in httpOnly cookies. Playwright `storage_state` captures localStorage (see §3), so a saved Playwright session contains what is needed.
- **[FACT, third-party]** The bearer token lives about 15 minutes and is renewed with an OAuth `refresh_token` grant. Sources:
  - matrix-olx `pkg/olxapi/auth.go`: "it lives for 15 minutes and is renewed with the refresh token". It POSTs `https://login.olx.pl/oauth2/token` with `grant_type=refresh_token&client_id=6j7elk01p32o648o1io8lvhhab`.
  - Scout README: "OLX … 15-minute access token, renewed by Scout".

### 1.4 Can it be called from Python with the logged-in session's token?

**[FACT, third-party]** Yes. Three independent open-source projects do it outside the browser:

- **MaximilianGaedig/matrix-olx** (Go, AGPL-3.0, created 2026-10). https://github.com/MaximilianGaedig/matrix-olx
  - README: "OLX has no public chat API. This bridge speaks the one its website uses: a REST API on `api.chat.olx.pl`, a WebSocket for live events…"
  - It offers "`message-ad <ad ID or address> <message>` – write to the seller of an ad. This starts a chat about the ad, or continues the one you already have."
  - `pkg/olxapi/client.go` implements `StartConversation` (`POST /api/conversations` with `{ad_id, message}`), `SendMessage`, `ListConversations` (params `archived`, `my_ads`, `observed`, `unread`, `ad_id`, `limit`, `offset`), `GetConversation`, `MarkRead`, and block/unblock (`/api/respondents/blocked`).
  - Login uses OLX's own Cognito page with OAuth authorization code + PKCE, or by pasting a browser's refresh token.
  - It covers olx.pl, .ua, .ro, .bg, .pt, .kz and .uz, each with its own Cognito client_id (`pkg/olxapi/sites.go`).
- **rafalenden/mautrix-olx** (Go, created 2026-11). https://github.com/rafalenden/mautrix-olx
  - Sends and receives text and files. It polls the conversation list every ~15 s and does not use the WebSocket yet.
  - It renews the session itself: "including the refresh token it renews itself with every 15 minutes". When the refresh token lapses, it re-authenticates silently with the `login.olx.<tld>` cookies via `prompt=none` (`pkg/olx/signin.go`).
  - It honours `Retry-After` on 429/503 (`pkg/olx/client.go`).
  - README: "This uses the API behind OLX's website, which OLX doesn't document. It can stop working if OLX changes its site, and using it may break OLX's terms…"
  - Note: its README says "chats begin on OLX", meaning it only replies.
- **hkubus/scout** (TS deal monitor, created 2026-09). https://github.com/hkubus/scout
  - Read-only inbox via `api.chat.olx.pl`: "the 40 newest unread and 40 newest read conversations, with their messages".
  - Sessions come from a manual login in "an ordinary Chromium window with a temporary profile and no automation or remote-debugging switches", saved as Playwright storage state. Scout then renews the 15-minute token itself.

**Anti-bot notes:**

- **[FACT, third-party]** matrix-olx: "OLX refuses requests to `www.olx.pl` from datacenter addresses … Chatting does not depend on it." It also copies a real Chrome's TLS fingerprint and WebSocket handshake headers. **[INFERENCE]** Running DealHound from a home connection avoids the www restriction. The chat API itself looked like a plain API Gateway in my probe.
- **[FACT]** No captcha, friction or reCAPTCHA reference appears in any chat chunk I downloaded:
  - 74146 and 46816
  - chat-service wrapper
  - `olxeuweb.ad-chat-popup.9f0f452f0`
  - `olxeuweb.chat.olx-chat-formik.841e8a369`
  - `olxeuweb.chat.desktop-conversation-component.b2ffd01d6`

  A `frictionSdk` / `frictionPhone` challenge exists, but only for **revealing the phone number** (`24474.a1f9d5db9.chunk.js`, `olxeuweb.ad.chatBottomContactBar.77372ee0f.chunk.js` → `phoneFrictionChallenge`). The login page uses reCAPTCHA (`captchaSiteKey` in the page config).
- **[INFERENCE, medium]** Sending chat messages is not captcha-gated today. Server-side anti-spam is likely (rate limits, 429s, "replyBlocked" UI events), and none of the three projects contains captcha handling for sends.

**Effort:** low to medium. Roughly 150–250 lines of Python with `httpx`: token refresh, list, get, start, reply, plus optional `websockets`.
**Fragility:** medium. The API is undocumented, but it is versioned (`X-Api-Version: 2`) and three third-party clients target it. The Cognito → Auth0 migration is the biggest known risk to the login and refresh step.

---

## 2. Official Partner API and the mobile app API — confidence: HIGH (Partner API), LOW (mobile)

### 2.1 Partner API (`https://www.olx.pl/api/partner`)

- **[FACT]** The spec (https://developer.olx.pl/swagger/v2/partner_api.yaml) has only these thread endpoints:
  - `GET /threads` (filters `advert_id`, `interlocutor_id`, `offset`, `limit`)
  - `GET /threads/{id}`
  - `GET|POST /threads/{id}/messages`
  - attachments
  - (per the portal) `POST /threads/{id}/commands`

  **There is no endpoint that creates a thread.** `POST …/messages` "Posts a new message in the given thread".
- **[FACT]** Thread schema: "Thread object groups all messages for given interlocutor and advert" (fields `uuid`, `advert_id`, `interlocutor_id`, `unread_count`, …). `GET /threads` "Returns threads for the authenticated user".
- **[FACT]** The developer portal (https://developer.olx.pl/) describes the chat section as covering an advert "…and the messages buyers send about it". Registration needs company details and an app review: "We review it and email your keys."
- **[INFERENCE, medium]** The spec wording does not rule out buyer-side threads appearing in `GET /threads`. However, everything in the API is framed around the seller's own adverts, and I found no example or issue showing buyer-side threads. Even if it did work, a buyer could only reply in a thread that the seller UI or another channel had already created.
- **[FACT]** Token lifetime in the spec: `expires_in: 900`, no fixed TTL guaranteed. The refresh token is valid one month if used.
- **Verdict:** unsuitable for DealHound. It cannot start the conversation, and it needs company vetting.

### 2.2 Mobile app API

- **[FACT]** The web config contains `atlasAuthConfig: {"scope":"i2 read write v2","client_id":"100449", "apiRoot":"/api/v1/"}`, which is the legacy "atlas" API on www.olx.pl.
- **[FACT, weak]** A freelance post asks how to compute `device_id`/`device_token` for `grant_type=device`, `scope=i2 read write v2` on `/api/open/oauth/token`. It has no answer. Source: https://www.peopleperhour.com/freelance-jobs/technology-programming/programming-coding/oauth-scraping-data-how-to-calculate-device-id-device-t-3782858
- **[INFERENCE]** The apps most likely use the same `api.chat.olx.pl` chat service: the chat library has an explicit `platform`/`X-Client` switch, and the chat hosts are per site. So reverse-engineering the app (device-grant auth, possible certificate pinning) gains nothing over §1.
- I found no open-source project that uses the mobile API for messaging.
- **Verdict:** skip.

---

## 3. Playwright/Selenium driving the web UI with a persistent session — confidence: MEDIUM

- **How it works.**
  - Playwright `launch_persistent_context(user_data_dir=…)`: "Path to a User Data Directory, which stores browser session data like cookies and local storage."
  - Or `storage_state` save/restore: "Stored state covers cookies, local storage, IndexedDB…"
  - Sources: https://playwright.dev/python/docs/api/class-browsertype and https://playwright.dev/python/docs/auth
  - Flow: the user logs in once by hand (reCAPTCHA is solved by the human). The bot then opens `https://www.olx.pl/d/oferta/...`, clicks the chat button, types into the composer, and sends.
  - Replies are read from `https://www.olx.pl/myaccount/answers/`. The `header-chat-button` links there (observed in the home HTML), and the routing alias is `answers → odpowiedzi`.
- **Session lifetime.**
  - **[FACT, third-party]** The access token is about 15 minutes. The page JS renews it itself while a page is open, using the refresh token in localStorage (§1.3).
  - **[FACT]** AWS Cognito refresh tokens default to **30 days**, configurable from 60 minutes to 10 years. With rotation on, "The session still expires 30 days after the *first* sign-in". Source: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html
  - **[UNVERIFIED]** OLX's actual setting is unknown. mautrix-olx says the refresh token "lapses … after a while unused, such as while a Mac sleeps" and silently re-authenticates with the `login.olx.pl` cookie, so a cookie-backed SSO session also exists.
  - **[INFERENCE]** Expect to log in again somewhere between days and ~1 month. Re-check the session every few hours, as Scout does every 6 h with `/myaccount/`.
- **Captcha on sending:** see §1.4. None is visible in the chat bundles. Phone reveal does have a friction challenge.
- **Open-source evidence:**
  - I found no OLX-EU bot that sends messages with Selenium or Playwright. The GitHub results are monitors and scrapers, for example https://github.com/jakubbak-online/deal-hunter.
  - The closest is https://github.com/victoria-rose/olx-bot, which targets **olx.in** (India). That is a different stack (`xchat.olx.in`, `_bifro_jwt`), not applicable to olx.pl, but it does fall back to headless Chrome clicking `btnSend`.
  - Freelance listings describe Playwright OLX messaging bots with 2–5 minute random delays (https://freelancehunt.com/en/project/monitoring-soobscheniy-olx-do-akkauntov/1541461.html). These are weak, secondary sources.
- **Effort:** medium. Selectors for the ad page, the chat composer and the inbox, plus wait and retry logic.
- **Fragility:** high. CSS classes are generated (`css-10sb3ob`); prefer `data-testid` / `data-cy` (e.g. `header-chat-button`, `messages-list-container` exist). Automation fingerprints (`navigator.webdriver`) can be detected.

**Variant: browser for login only.** Use the browser only to obtain and refresh the session, intercept the `Authorization` header on requests to `api.chat.olx.pl` (`page.on("request")`) or read localStorage, and do all messaging over HTTP (§1). This removes most selector fragility. Scout and matrix-olx effectively do this.

---

## 4. Attaching to the user's real Chrome via CDP — confidence: HIGH

- **[FACT]** Playwright `browser_type.connect_over_cdp(endpoint_url)`:
  - "attaches Playwright to an existing browser instance using the Chrome DevTools Protocol"
  - "only supported for Chromium-based browsers"
  - "significantly lower fidelity than the Playwright protocol connection"

  Source: https://playwright.dev/python/docs/api/class-browsertype. Usage: `browser = p.chromium.connect_over_cdp("http://localhost:9222"); ctx = browser.contexts[0]` reuses the existing logged-in context.
- **[FACT]** **Since Chrome 136, `--remote-debugging-port` is ignored for the default profile.** It "must now be accompanied by the `--user-data-dir` switch to point to a non-standard directory". Source: https://developer.chrome.com/blog/remote-debugging-port

  Playwright likewise warns: "automating the default Chrome user profile is not supported … Create and use a separate directory." So "attach to the Chrome I normally use" with the default profile no longer works.
- **Workable variant:** launch a **dedicated** Chrome profile with `chrome --remote-debugging-port=9222 --user-data-dir=~/.dealhound-chrome`. The user logs into OLX there once and can keep using that window normally. DealHound then attaches over CDP. The browser is genuine, with no `webdriver` launch flags from Playwright.
- **[FACT]** Chrome 144+ adds an opt-in at `chrome://inspect/#remote-debugging` that lets the Chrome DevTools MCP server connect to the running personal browser after a per-session "Allow" prompt. Source: https://developer.chrome.com/docs/devtools/agents/use-cases/auto-connect

  **[UNVERIFIED]** Whether generic CDP clients such as Playwright can use this the same way is not documented.
- **Effort:** low on top of §3. **Fragility:** same UI fragility as §3, lower detection risk. The browser must be running whenever DealHound acts.

---

## 5. Reading replies via email — confidence: MEDIUM-LOW

- **[FACT, via search snippet of official help]** OLX sends an email about a new chat message if the setting is on: "Konto → Ustawienia → Powiadomienia … Nowe wiadomości". The emails come from `noreply@olx.pl` / `no-reply@olx.pl`. Messages are kept on the account for 4 months. Sources:
  - https://pomoc.olx.pl/olxplhelp/s/article/jak-ustawi%C4%87-powiadomienia-V20-olx
  - https://pomoc.olx.pl/olxplhelp/s/article/wysy%C5%82anie-i-odbieranie-wiadomo%C5%9Bci-V17-olx

  These are Salesforce pages that render client-side. My WebFetch got only a "Sorry to interrupt / CSS Error" shell, so the content comes from search-engine extracts of these pages.
- **[UNVERIFIED]** Whether the email includes the message **text** (rather than "you have a new message" plus a link) could not be confirmed. The user should check one real notification.
- **[INFERENCE]** Replying by email is almost certainly unsupported, because the sender is `noreply@`. The help pages also push users to keep conversations "w czacie OLX".
- **Use:** IMAP polling (`imaplib` / `imap-tools`) as a cheap "something happened in thread X" trigger, followed by a §1 or §3 fetch. It cannot send.
- **Effort:** low. **Fragility:** low to medium (email template changes). Value: trigger only.

---

## 6. Android device automation (ADB / UIAutomator2 / Appium) — confidence: MEDIUM (feasibility), not tested

- **[INFERENCE]** Technically feasible: Appium with the UiAutomator2 driver, or the Python `uiautomator2` library, driving the OLX app on a phone or emulator. The OLX app on emulators may need Google Play Services, and Play Integrity checks are possible.
- **Downsides:** slowest, most brittle (app updates change view IDs), and needs a device or emulator running 24/7. It offers no capability beyond §1 or §3.
- **[UNVERIFIED]** I made no OLX-specific checks.
- **Verdict:** not worth it for a demo.

---

## 7. Threads vs listings and concurrency — confidence: HIGH

- **[FACT]** One conversation = one advert × one other user:
  - Partner API: "Thread object groups all messages for given interlocutor and advert".
  - Web model: `conversation.context` = the ad, `conversation.respondent` = the other person.
  - matrix-olx: "An OLX chat is always between you and one other person, about one ad."
- **[FACT]** The web client finds an existing chat for an ad with `GET /api/conversations?ad_id=…` and uses `list[0].id`. It starts a new one with `POST /api/conversations {ad_id, message}`, and matrix-olx's `message-ad` "starts a chat … or continues the one you already have".
- **[INFERENCE]** For DealHound:
  - Store `listing_id → conversation_id` (and `respondent.id`).
  - Run any number of negotiations in parallel, one conversation per listing.
  - Poll `GET /api/conversations?unread=1` (or `/counters`) every 15–60 s, or subscribe to `wss://ws.chat.olx.pl`, then `GET /api/conversations/{id}` for new messages.
  - Detect seller replies as messages whose `user_id`/`user_uuid` is not your own (your id is in the JWT `sub` and in `conversation.user_id`).
  - Ignore `type:"system"` messages. These include OLX's own questions, e.g. "Udało się sprzedać?" seen in matrix-olx tests.
- **Ad metadata:** `GET https://www.olx.pl/api/v1/offers/?…` (anonymous) returns `contact.chat: true|false` per offer, so DealHound can skip ads with chat disabled. Observed: `GET https://www.olx.pl/api/v1/offers/?limit=1&query=rower` → 200, `"contact":{"phone":false,"chat":true,...}`.

---

## 8. Risks common to all automated methods

- **Terms of service.** mautrix-olx warns "using it may break OLX's terms … at your own risk on your own account". I could not retrieve OLX's regulamin text (`GET https://www.olx.pl/regulamin/` → 404; the help centre renders client-side), so the exact clause is unverified.
- **Account restrictions and anti-spam.**
  - Mitigations: keep the volume human (a few new chats per hour), add random delays, write one message per listing, never repeat a template across many sellers, and run from a home IP (www.olx.pl rejects datacenter IPs per matrix-olx).
  - Handle `429 Retry-After`.
  - Use a demo or own account.
- **Login migration.** The `identity-migration-useAuth0` flag means the token refresh endpoint may move from `login.olx.pl` (Cognito) to `auth.olx.pl` (Auth0). Design the token provider so it is swappable. The fallback is to re-capture tokens from a browser session.
- **Secrets.** The refresh token amounts to full account access. Store it encrypted, out of git (Playwright docs warn the same about storage-state files).
- **Ethics (inference).** Sellers think they are talking to a person. Consider having the LLM disclose that it is an assistant, and never auto-commit to a payment without human approval.

---

## Recommended method and fallback (ranked)

1. **Recommended: hybrid "manual login → HTTP chat client"** (§1 + §3 login only)
   1. `dealhound login` opens a **headed** Chromium with a fresh profile. The user logs into OLX by hand (the human solves the reCAPTCHA).
   2. DealHound saves `storage_state`, or reads the `@@auth0spajs@@::…` localStorage entry or the intercepted `Authorization` header, and extracts the **refresh token**.
   3. A Python `OlxChatClient` (httpx):
      - `refresh()` → `POST https://login.olx.pl/oauth2/token` (grant `refresh_token`, public `client_id` from the page config), done before each ~15-minute expiry.
      - `start(ad_id, text)` → `POST /api/conversations`.
      - `reply(conv_id, text)` → `POST /api/conversations/{id}/messages`.
      - `poll()` → `GET /api/conversations?unread=1` + `GET /api/conversations/{id}`.
      - Optional WebSocket for push.
   4. When refresh fails (`invalid_grant`), alert the user to log in again.

   Evidence: three working open-source clients plus the OLX bundle itself.
2. **Fallback A: Playwright UI automation in a CDP-attached dedicated Chrome profile** (§3 + §4). Use it if the HTTP path starts returning 401/403 for non-browser clients, or after the Auth0 switch breaks refresh. Send by typing in the ad page's chat box; read from `/myaccount/answers/`.
3. **Fallback B (read only): email notifications over IMAP** (§5), as a "new message" trigger. It cannot send.
4. **Not recommended:** Partner API (cannot start threads, needs company vetting), mobile app API (no evidence, harder auth), Android automation (slow and brittle).

### Comparison table

| Method | Send (new chat about ad) | Read replies | Effort | Fragility | Evidence |
|---|---|---|---|---|---|
| Internal chat API over HTTP (`api.chat.olx.pl`) with tokens from a manual login | Yes: `POST /api/conversations {ad_id,message}` | Yes: list, get, WebSocket | Low–Med | Medium (undocumented; Auth0 migration) | **Strong**: OLX JS bundles (observed) + matrix-olx, mautrix-olx, scout source |
| Playwright persistent profile, UI-driven | Yes (click and type) | Yes (scrape inbox, or intercept XHR) | Medium | High (selectors, bot detection) | Medium: Playwright docs; no OLX-EU OSS sender found |
| Playwright `connect_over_cdp` to a dedicated real Chrome | Yes | Yes | Low on top of the above | High UI fragility, lower detection | Strong for mechanism (Playwright and Chrome docs); default profile blocked since Chrome 136 |
| Official Partner API | **No** (no create-thread endpoint) | Seller-side threads; buyer-side unclear | High (company vetting) | Low (documented) | Strong: official spec and portal |
| Mobile app API | Unknown | Unknown | High (reverse engineering, device auth) | High | Weak: one unanswered forum post |
| Email notifications + IMAP | **No** | Trigger only; message text unverified | Low | Low–Med | Medium-weak: help-centre snippets |
| Android ADB/Appium | Yes in principle | Yes in principle | High | Very high | None OLX-specific (inference) |

---

## Source index

**OLX primary sources (observed)**

- `https://www.olx.pl/` (HTML: chatApiConfig, captchaSiteKey)
- `https://www.olx.pl/myaccount/answers/` (HTML shell: authConfig cognito/auth0, atlasAuthConfig, flags)
- `https://www.olx.pl/app/static/js/main.c39667e81.js` (chunk map, `@olxeu-u2u/chat-js-core` 1.5.0)
- `…/74146.3dd2ec090.chunk.js`, `…/46816.d6523aca8.chunk.js` (chat API client)
- `…/olxeuweb.chat.olx-chat-service-context-wrapper.ba14fa5bd.chunk.js` (API URL selection, token check)
- `…/97402.e96aeb913.chunk.js` (apollo upload)
- `…/24474.a1f9d5db9.chunk.js`, `…/olxeuweb.ad.chatBottomContactBar.77372ee0f.chunk.js` (phone friction)
- `…/olxeuweb.ad-chat-popup.9f0f452f0.chunk.js`, `…/olxeuweb.chat.olx-chat-formik.841e8a369.chunk.js`, `…/olxeuweb.chat.desktop-conversation-component.b2ffd01d6.chunk.js` (no captcha found)
- `https://api.chat.olx.pl/api/conversations` → 401 without token
- `https://www.olx.pl/api/v1/offers/?limit=1&query=rower` → `contact.chat`

**Official documentation**

- https://developer.olx.pl/swagger/v2/partner_api.yaml and https://developer.olx.pl/
- https://pomoc.olx.pl/olxplhelp/s/article/jak-ustawi%C4%87-powiadomienia-V20-olx and https://pomoc.olx.pl/olxplhelp/s/article/wysy%C5%82anie-i-odbieranie-wiadomo%C5%9Bci-V17-olx (via search extracts)
- Playwright: https://playwright.dev/python/docs/api/class-browsertype and https://playwright.dev/python/docs/auth
- Chrome: https://developer.chrome.com/blog/remote-debugging-port and https://developer.chrome.com/docs/devtools/agents/use-cases/auto-connect
- AWS Cognito: https://docs.aws.amazon.com/cognito/latest/developerguide/amazon-cognito-user-pools-using-the-refresh-token.html

**Open-source code**

- https://github.com/MaximilianGaedig/matrix-olx (`pkg/olxapi/{auth,client,sites,socket,browser}.go`, `pkg/connector/login.go`)
- https://github.com/rafalenden/mautrix-olx (`README.md`, `pkg/olx/{signin,client}.go`)
- https://github.com/hkubus/scout (README, sections "negotiation tools" and "Optional marketplace sessions")
- https://github.com/victoria-rose/olx-bot (olx.in, different stack; contrast only)
