# DealHound: infrastructure and operations research

Researched 2026-12-12. Read-only: no accounts were created and nothing was logged into. The only direct contact with OLX was a few unauthenticated HEAD/GET requests to public endpoints, used to see which CDN and auth stack it runs on.

Legend: **[doc]** = stated in a cited primary source. **[obs]** = something I saw directly with `curl`. **[inference]** = my own reasoning, not stated in any source.

---

## 0. TL;DR architecture recommendation

For a student demo, I recommend this setup:

1. **Run backend, DB, scheduler and Playwright on one always-on box at home**, behind a residential IP. That box can be the PC itself on demo days, or a Raspberry Pi or old laptop for 24/7 operation. Keep the GPU PC for Ollama only. Wake it with **Wake-on-LAN sent from the always-on box**, and queue LLM jobs in Postgres until the PC answers.
2. **Phone to backend:** use **Tailscale Funnel**, which is free, needs no domain and gives automatic TLS on `*.ts.net`. Add a bearer token in the app. As a fallback, put Tailscale on the phone and use Serve, which keeps everything tailnet-only.
3. **Push:** for the MVP, POST to an **ntfy** topic with an unguessable name and a `Click:` deep link. That needs zero Android push code. If push has to arrive inside the Kotlin app, use **UnifiedPush** with ntfy as the distributor. FCM is free too, but takes more setup.
4. **OLX session:** keep Playwright in a **persistent context** on the same residential IP where you logged in manually. Detect logouts and push "re-login needed". Re-login through a headed browser on the home box, viewed over noVNC via Tailscale.
5. **Do not automate buying or phone calls.** Show the phone number and offer a one-tap dial or SMS intent. Purchases stay manual.

---

## 1. "The PC must be on 24/7"

**Confidence: high** for the cloud limits and the Tailscale/WoL facts. **Medium** for the datacenter-IP risk, which is an inference built on documented capabilities.

### 1a. Wake-on-LAN, triggered remotely

- **Tailscale cannot send WoL packets by itself.** Tailscale's own blog says it "operates on the network layer (Layer 3)" and that it "can't send WoL packets … over a Layer 2 connection". The recommended pattern is an always-on device on the same LAN, such as a Raspberry Pi running UpSnap or etherwake, reached over Tailscale. The same post assumes the target is configured for WoL and has a wired Ethernet connection. [doc] https://tailscale.com/blog/wake-on-lan-tailscale-upsnap
- Subnet routers "operate at the network layer" and the docs make no WoL claim for them. [doc] https://tailscale.com/kb/1019/subnets
- **Enabling WoL on the Linux PC:** set `WakeOnLan=magic` in a systemd `.link` file. The documented values are phy, unicast, multicast, broadcast, arp, magic, secureon and off. [doc] https://www.freedesktop.org/software/systemd/man/latest/systemd.link.html. Then enable WoL in the BIOS/UEFI. [inference: standard practice. The Arch wiki page refused automated access.]
- **Workaround design** [inference]:
  - The always-on box runs the scheduler.
  - When an `llm_job` row is `PENDING` and `GET http://<pc>:11434/api/tags` fails, it sends a magic packet (`wakeonlan <MAC>`) and retries with backoff.
  - The PC can suspend itself after N idle minutes.
  - Ollama unloads models after 5 minutes by default (`OLLAMA_KEEP_ALIVE`) [doc] https://docs.ollama.com/faq. A small idle-check script can then call `systemctl suspend`.
  - Ollama binds `127.0.0.1:11434` by default. Set `OLLAMA_HOST` to expose it on the LAN or tailnet IP. [doc] same FAQ.

### 1b. Split deployment: backend and DB in an always-free cloud, LLM at home

| Offer | Current free limits (doc) | Fit for DealHound |
|---|---|---|
| **Oracle Cloud Always Free – Ampere A1** | "first 1,500 OCPU hours and 9,000 GB hours per month … equivalent to 2 OCPUs and 12 GB of memory". 200 GB block storage total. 10 TB/month egress. Must be created in the home region. "Out of host capacity" errors can happen, in which case you retry or try another AD. **Idle reclamation:** an instance counts as idle if, over 7 days, p95 CPU < 20%, network < 20% and memory < 20% (A1 only). [doc] https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm | Plenty of RAM for FastAPI, Postgres and Chromium. Playwright officially supports Linux **arm64** on Debian 12/13 and Ubuntu 22.04/24.04/26.04 [doc] https://playwright.dev/python/docs/intro. **Risks:** a lightly used demo backend may meet the "idle" definition [inference], and see the datacenter-IP issue below. |
| **Oracle Always Free – AMD micro** | Up to 2× VM.Standard.E2.1.Micro with "1/8th of an OCPU" and "1 GB" RAM, 50 Mbps. [doc] same page | Too small for Chromium plus Postgres. [inference] |
| **Google Cloud e2-micro** | 1 non-preemptible e2-micro per month in us-west1, us-central1 or us-east1. 30 GB-months standard PD. Only **1 GB egress/month** from North America. [doc] https://docs.cloud.google.com/free/docs/free-cloud-features. e2-micro has 2 vCPU at a 0.25 fractional share, **1 GB RAM**, and bursts about 30 s at full CPU. [doc] https://docs.cloud.google.com/compute/docs/general-purpose-machines | **Not suitable for Playwright.** Headless Chromium on a heavy JS site, plus Postgres and Python, will very likely OOM in 1 GB, and the 0.25 vCPU throttles hard. The VMs sit in the US, which adds latency and a non-Polish IP for OLX. 1 GB egress is tight for page loads. [inference; there is no official Chromium RAM figure] |

- Docker tip if you use containers: the Playwright docs say "Using `--ipc=host` is recommended when using Chromium. Without it, Chromium can run out of memory and crash". For scraping, they recommend a non-root user (`pwuser`) and the seccomp profile. [doc] https://playwright.dev/python/docs/docker
- **LLM routing:** the cloud VM joins the tailnet and calls `http://<pc-tailscale-name>:11434/v1/chat/completions`. Ollama is OpenAI-compatible. [doc] https://ollama.com/blog/openai-compatibility. The free Personal plan allows "Up to 6 users", "Unlimited user devices", for non-commercial use. [doc] https://tailscale.com/pricing
- **Free remote LLM fallback when the PC is off:**
  - **Gemini API free tier** covers several Flash and Flash-Lite models, but the free plan states **"Content used to improve our products"**. [doc] https://aistudio.google.com/docs/pricing. Sellers' messages are personal data, so do not send raw chats to a free tier that trains on them. Redact names and phone numbers first, or only use the fallback for non-personal tasks like listing classification. [inference/advice]
  - **Groq** publishes per-model limits, e.g. 30 RPM, 1K RPD, 8K TPM for `openai/gpt-oss-20b`. The page labels these base limits for the "Developer plan" and says to check your account for free-plan numbers. [doc] https://console.groq.com/docs/rate-limits
  - Because Ollama and both providers speak the OpenAI chat format, a single client with a base-URL switch is enough. [inference]

### 1c. Queue LLM work until the PC is up

- Keep an `llm_jobs` table (`PENDING → RUNNING → DONE/FAILED`, `attempts`, `not_before`) and a worker loop that only claims jobs while Ollama's health check passes, using `SELECT … FOR UPDATE SKIP LOCKED`. [inference/design]
- If scrapes are scheduled with APScheduler, use a persistent `SQLAlchemyJobStore` on Postgres. Its docs recommend this; `misfire_grace_time` decides whether missed runs still happen after downtime, and `coalesce` collapses a backlog into one run. [doc] https://apscheduler.readthedocs.io/en/3.x/userguide.html
- Negotiation replies are not real-time on OLX anyway, so a delay of minutes to hours is acceptable for a demo. Tell the user about it in the app, e.g. "3 replies waiting for the LLM". [inference]

### 1d. Datacenter IPs vs residential IPs at OLX

- **[obs]** `www.olx.pl` responds through **Amazon CloudFront**: `via: … cloudfront.net (CloudFront)`, `x-amz-cf-pop: WAW51-P3`, `x-cache: Miss from cloudfront`. `auth.olx.pl` responds via CloudFront with `server: cloudflare`.
- **[doc] What AWS WAF can do. It is not confirmed that OLX enables any of this:**
  - The `AWSManagedRulesAnonymousIpList` → `HostingProviderIPList` rule "Inspects for a list of IP addresses from web hosting and cloud providers, which are less likely to source end-user traffic. The IP list does not include AWS IP addresses." Default action: Block. https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-ip-rep.html
  - Bot Control labels requests with `signal:cloud_service_provider:<CSP>`, listing `gcp` and **`oracle`** as examples. It also has `SignalKnownBotDataCenter` ("indicators of data centers that are typically used by bots", Block) and `SignalAutomatedBrowser`. https://docs.aws.amazon.com/waf/latest/developerguide/aws-managed-rule-groups-bot.html
  - Most relevant here, `token_provenance:ip_category_mismatch:high` flags a token "acquired from a data center, proxy, or VPN IP address and presented from a residential or mobile IP address". So a session that moves between IP categories is a documented, detectable signal. Same page.
- **[inference]** I found no public statement from OLX about how it treats cloud IPs. Still, OLX sits on CloudFront, and AWS WAF ships ready-made rules for both hosting-provider IPs and IP-category changes. Logging in manually at home and then replaying the cookies from an Oracle or GCP VM is the riskiest combination. **Keep Playwright on the home residential connection.** If you use a cloud VM, host only the API and DB there.

---

## 2. Phone ↔ backend without Tailscale always on the phone

**Confidence: high.**

| Option | Facts (doc) | Verdict |
|---|---|---|
| **Tailscale Funnel** | "available for all plans". **Beta**. Ports 443, 8443 and 10000 only. Uses only `<tailnet>.ts.net` names, so no domain to buy. TLS-only. "non-configurable bandwidth limits". Needs MagicDNS, HTTPS certs and a `funnel` node attribute in the policy. https://tailscale.com/kb/1223/funnel | **Recommended.** Zero cost, no domain, stable hostname, works from any tailnet node (home box or VM). The public endpoint must have app-level auth: a long random bearer token stored in EncryptedSharedPreferences, plus rate limiting. [inference/advice] |
| **Tailscale Serve** (phone on tailnet) | Shares only with tailnet devices. Requires HTTPS certs. https://tailscale.com/kb/1312/serve | Most secure, with no public exposure. Requires the Tailscale VPN on the phone. Good dev setup. |
| **Cloudflare Tunnel (named)** | "Before you publish an application through your tunnel, you must add a website to Cloudflare", so **you need your own domain** on Cloudflare. https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/get-started/create-remote-tunnel/. "Every account includes 1,000 tunnels at no cost." https://developers.cloudflare.com/tunnel/features/tunnels-for-platforms/ | Good if you already own a domain. Optionally add Cloudflare Access. Otherwise you pay for a domain. |
| **Cloudflare Quick Tunnel** (`trycloudflare.com`) | No account and no domain needed. "for testing and development". No uptime guarantee. 200 in-flight requests. **No SSE**. URL changes on every start. https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/do-more-with-tunnels/trycloudflare/ | OK for a one-off live demo only. The changing URL breaks the installed app. |

---

## 3. Push notifications to Android

**Confidence: high** for the facts. **Medium** for effort estimates.

### ntfy
- Publishing is a plain HTTP POST: `curl -H "Title: …" -H "Priority: high" -H "Click: <url>" -H "Actions: …" -d "msg" ntfy.sh/<topic>`. Up to 3 action buttons. [doc] https://docs.ntfy.sh/publish/
- **ntfy.sh public instance:** "the topic is essentially a password", so pick something unguessable. "On ntfy.sh, the daily message limit is 250." The default request bucket is 60, refilling at one per 5 s. Max message size 4,096 bytes. [doc] https://docs.ntfy.sh/publish/. Reserved topics and higher limits come with paid tiers, e.g. Supporter at $5/month with 2,500 messages/day and 3 reserved topics. [doc] https://ntfy.sh/#pricing
- **Android app:** the Play build uses Firebase only for `ntfy.sh`. Without "instant delivery", messages "may arrive with a significant delay". Instant delivery uses a foreground service with a permanent notification and works in doze. The F-Droid build always uses instant delivery. [doc] https://docs.ntfy.sh/subscribe/phone/
- **Self-hosted ntfy:**
  - Set `auth-file` plus `auth-default-access: deny-all` and use `tk_…` access tokens.
  - Set `behind-proxy` when behind a proxy.
  - For UnifiedPush on a private server, allow anonymous write to `up*` and set `visitor-subscriber-rate-limiting: true`.
  - `upstream-base-url` matters only for iOS.
  - [doc] https://docs.ntfy.sh/config/. Self-hosted subscriptions never use Firebase, so the phone keeps a connection open. [doc] phone page
- **Privacy advice** [inference]: on ntfy.sh, never put seller names, phone numbers or message text in the push body. Send "New reply on hunt #12" plus a deep link, and let the app fetch details over the authenticated API.

### UnifiedPush in your own Kotlin app: yes, it works
- "ntfy can act as a UnifiedPush distributor, forwarding messages to apps that support it." [doc] https://docs.ntfy.sh/subscribe/phone/
- Use the official **android-connector** library. Declare a non-exported service extending `PushService` that handles `org.unifiedpush.android.connector.PUSH_EVENT`. Call `UnifiedPush.tryUseCurrentOrDefaultDistributor(...)`, then `UnifiedPush.register(...)` (VAPID optional), and re-register on app start. The page also notes a Tink duplicate-class Gradle fix. [doc] https://unifiedpush.org/kdoc/connector/
- The app gets an endpoint URL from the distributor and sends it to the backend. The backend then POSTs to that URL. [doc, paraphrase of the UP model; exact callback names: see kdoc]
- An **embedded_fcm_distributor** also exists, as "a fallback solution when the system has no distributor installed and the Play Services are available". [doc] https://unifiedpush.org/developers/implementations/

### Firebase Cloud Messaging
- **Free:** listed under "No-cost Products: … Cloud Messaging (FCM)". [doc] https://firebase.google.com/pricing
- **Setup:**
  - Create a Firebase project and add the Android app.
  - Add a service extending `FirebaseMessagingService` with the `MESSAGING_EVENT` filter.
  - Handle the registration ID. The current docs describe `onRegistered()` returning a Firebase Installation ID that "can rotate".
  - Check Play services.
  - Request `POST_NOTIFICATIONS` at runtime on Android 13+.
  - [doc] https://firebase.google.com/docs/cloud-messaging/android/client. The backend also needs service-account credentials to send. [inference]
- **Effort:** roughly half a day to a day, compared with about 1 hour for ntfy topic-subscribe and about half a day for UnifiedPush. [inference]

**Recommendation:** for the MVP, ntfy with the user subscribing in the ntfy app, using a `Click: dealhound://offer/<id>` deep link or an https link. For v2, UnifiedPush in the DealHound app with ntfy as distributor. FCM only if you need no extra app installed and are fine with a Google dependency.

---

## 4. OLX login session lifetime and keeping Playwright logged in

**Confidence: low** on the actual OLX lifetimes, since no authoritative public figure exists for the web session. **High** on the Playwright mechanics.

### What OLX publishes
- The OLX Partner API docs say the access token "has a limited lifetime (see `expires_in`)". The refresh token "lives longer" and "can be used until it expires or is invalidated", after which the user must authorize again. The refresh flow "may also return a new `refresh_token`", and you should always keep the latest one. [doc] https://developer.olx.pl/artykuly/authorization-in-api
- Search snippets of older developer.olx.pl and OLX Group docs mention a **1-month refresh token (2592000 s)** and a **24 h access token (86400 s)**. A newer OLX Group reference mentions a 1 h access token, a 1-year refresh token and one-time-use refresh tokens. I could not re-open those pages: the old Swagger URL returns 404 and `doc.olxgroup.com` does not resolve. Treat these as **unverified**. In any case they cover the **Partner API**, not the browser session. https://developer.olx.pl/swagger/20 (404), https://developer.olxgroup.com/reference/refresh-token (404)
- **[obs]** `https://auth.olx.pl/.well-known/openid-configuration` is an **Auth0** tenant. Its grant types include `refresh_token` and `http://auth0.com/oauth/grant-type/...`, and `pomoc.olx.pl` SSO redirects to `auth.olx.pl/authorize` with PKCE. That the main olx.pl login uses the same tenant is an **[inference]**.
- **[doc, Auth0 generic]** Refresh-token idle lifetime defaults to 30 days, with a maximum of 1 year. Absolute lifetime can be disabled (indefinite). https://auth0.com/docs/secure/tokens/refresh-tokens/configure-refresh-token-expiration. Auth0 login-session caps are 3 days inactivity and 30 days absolute on self-service plans, and 100 and 365 days on Enterprise. https://auth0.com/docs/manage-users/sessions/session-lifetime-limits. **[inference]** OLX's actual settings are unknown. Plan for re-login roughly monthly, possibly sooner after password changes, security checks or inactivity. Regular use, meaning scraping every N minutes, probably keeps idle timers fresh.

### Playwright mechanics
- `storage_state()` snapshots cookies (with `expires`), localStorage per origin, and optionally IndexedDB (`indexed_db=True`, v1.51+). [doc] https://playwright.dev/python/docs/api/class-browsercontext#browser-context-storage-state
- The auth guide warns that the file "may contain sensitive cookies and headers that could be used to impersonate you". Keep it in `.gitignore`. sessionStorage is not persisted. [doc] https://playwright.dev/python/docs/auth
- `launch_persistent_context(user_data_dir)` stores "cookies and local storage" across runs. Only **one instance per user-data dir**. Do not point it at Chrome's real default profile. [doc] https://playwright.dev/python/docs/api/class-browsertype#browser-type-launch-persistent-context
- **Recommendation** [inference]: use `launch_persistent_context`. Unlike a frozen `storage_state` JSON, it automatically keeps whatever rotated cookies and tokens the site writes back. Back up the profile directory. Run all OLX jobs through one long-lived worker so two processes never open the same profile.

### Detecting expiry and re-logging in
- **Detection** [inference]: before each job, load `olx.pl/mojolx` or the messages page. If you get redirected to login, or a known logged-in element is missing, set `session_state=EXPIRED`, pause all OLX jobs and push a high-priority "Re-login to OLX needed" notification.
- **Re-login options:**
  1. **noVNC:** a headed Chromium on the home box inside an Xvfb + x11vnc container, viewed in the phone browser through noVNC over Tailscale. noVNC is an "HTML VNC client" that needs a VNC server, and websockify unless the server has WebSocket support. [doc] https://github.com/novnc/noVNC. The user solves the reCAPTCHA by hand, then the worker resumes with the same `user_data_dir`.
  2. **Simplest when at the PC:** a CLI `dealhound login` that launches `launch_persistent_context(..., headless=False)` on the same profile. [inference]
  3. **`connect_over_cdp` to the user's own Chrome:** works only for Chromium, at "significantly lower fidelity". [doc] Playwright BrowserType page. Since Chrome 136, `--remote-debugging-port` is ignored for the default profile and must be paired with a non-default `--user-data-dir`. [doc] https://developer.chrome.com/blog/remote-debugging-port. So you cannot attach to your everyday logged-in profile anyway. Option 1 or 2 is cleaner.
- Do the login from **the same residential IP** that runs the scraper. See 1d on `ip_category_mismatch`.

---

## 5. Sellers who reply "call me", share a phone number, or don't reply

**Confidence: high** on the platform facts. Design advice is [inference].

- OLX terms (Regulamin, in force from 13 March 2026), §4.2: depending on the seller's choice, their phone number may be public on the listing, and seeing it may require logging in. [doc] https://pomoc.olx.pl/olxplhelp/sfc/servlet.shepherd/document/download/069Wy00000MFKzdIAH
- §2.14 of the same document: chat messages are "nie są prywatne" (not private), OLX may analyze them, and correspondence is available in "Wiadomości" **for 4 months**. So DealHound should keep its own copy of the thread if it needs history longer than that. [doc]
- **Workarounds:**
  - Have the LLM classify replies as `PHONE_REQUESTED`, `PHONE_SHARED` (extract the number with a regex and validate the Polish +48 format), `NO_REPLY` or `NEGOTIATING`.
  - On `PHONE_*`, push "Seller wants a call" to the user. In the app, show a **Call** button using `Intent.ACTION_DIAL` with `tel:` and an **SMS** button using `ACTION_SENDTO` with `smsto:` and a pre-filled template. Neither needs dangerous permissions; the user taps send. Google Play policy says SMS and call-log permissions are only for apps registered as the default SMS, Phone or Assistant handler, and points to the Dial intent instead of `CALL_PHONE`. [doc] https://support.google.com/googleplay/android-developer/answer/10208820
  - **One polite follow-up** after 24–48 h, e.g. "Dzień dobry, czy oferta jest nadal aktualna? Mogę odebrać / zapłacić przez Przesyłkę OLX." After another 48–72 h of silence, mark it **STALE** and stop. Keep the volume low: the Regulamin forbids repeated spam-like content (§4) and "nadużywanie funkcjonalności Serwisu" (§13.1.e). [doc, same PDF]
- **Auto-calling or SMS:** there is no legitimate free way. Programmatic calls and SMS need a paid CPaaS (Twilio and similar), and unsolicited automated calls raise consent issues. **Out of scope.** Surface the number to the human instead. [inference]

---

## 6. Buying itself: Przesyłka OLX

**Confidence: high** on the facts. The recommendation is [inference].

- Regulamin §10.1: Przesyłka OLX allows delivery by a professional carrier chosen via the service, and "Skorzystanie z Przesyłki OLX jest możliwe jedynie w przypadku skorzystania z usługi Płatności OLX". In other words it requires OLX Payments. §10.8: only selected categories, item price between 1.00 and 4,990.00 zł, and at most 5,000 zł including delivery. §10.9.a: the buyer may still contact the seller and agree terms without delivery. [doc] https://pomoc.olx.pl/olxplhelp/sfc/servlet.shepherd/document/download/069Wy00000MFKzdIAH
- OLX's buyer guide describes the flow:
  - Click "Kup z przesyłką" and choose a pickup point, which cannot be changed later.
  - Pay online only, within 15 minutes.
  - The seller has 24 h to confirm and then 72 h to ship. If unconfirmed, you get a refund.
  - OLX holds the money until you receive the parcel.
  - [doc, OLX blog 2020; details may have changed] https://blog.olx.pl/2020/11/26/kupuj-z-dostawa-czyli-jak-dzialaja-przesylki-olx-instrukcja-dla-kupujacych/
  - The current help articles exist but render only with JavaScript: https://pomoc.olx.pl/olxplhelp/s/article/kup-z-przesy%C5%82k%C4%85-olx-instrukcja-krok-po-kroku-V0-olx and https://pomoc.olx.pl/olxplhelp/s/article/jak-dzia%C5%82a-przesy%C5%82ka-olx-V1-olx
- **Is automating it realistic? No.** Payment involves BLIK, card or 3-D Secure, or bank redirects that need the user's phone or bank approval. The pickup point is irreversible, money is involved, and bot errors there are costly. [inference] **Recommend:** DealHound negotiates, then pushes "Deal agreed: 250 zł, open listing" with a deep link to the OLX listing or app. The user taps "Kup z przesyłką" and pays manually. The backend then tracks the status.

---

## 7. GDPR: sellers' names and messages in a personal or educational project

**Confidence: medium.** The legal texts are clear. Whether a university-assessed project counts as "purely personal" is a judgement call.

- **Art. 2(2)(c):** the Regulation does not apply to processing "by a natural person in the course of a purely personal or household activity". [doc] https://eur-lex.europa.eu/eli/reg/2016/679/oj/eng
- **Recital 18:** the exemption covers activity "with no connection to a professional or commercial activity". Its examples include correspondence and online activity. It notes that the GDPR still applies to controllers or processors that provide the means for such processing. [doc] same URL
- CJEU case law reads the exemption **narrowly**, e.g. C-212/13 *Ryneš* (2014). [Known case law; the EUR-Lex render failed during this session: https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:62013CJ0212]
- **[inference]** A tool you run for your own purchases, with data kept on your own machine, fits the household exemption well. It gets weaker if the app is offered to other users, if data goes to third-party services like a free LLM API that "uses content to improve products", or if a demo shows real sellers' data to an audience.
- **Practical advice:**
  1. Data minimization: store only the OLX user ID or display name, the thread and the offer URL. Do not scrape profiles.
  2. **Retention:** auto-delete threads of finished or STALE hunts after about 30–90 days, e.g. with a nightly job. Article 5(1)(e) storage limitation is good practice even if exempt.
  3. Pseudonymize for the demo with fake names, or use seeded fake data.
  4. Keep `storage_state` and the profile directory out of git and encrypted at rest.
  5. Do not send raw seller messages to free cloud LLM tiers.
  6. Provide "delete hunt and all data" in the app.

Separately, the Regulamin §2.3 forbids "agregowania i przetwarzania danych … w celu ich dalszego udostępniania osobom trzecim". Personal use without republishing data does not fall under this clause, but do not build any shared or public feed from scraped listings. [doc + inference] https://pomoc.olx.pl/olxplhelp/sfc/servlet.shepherd/document/download/069Wy00000MFKzdIAH

---

## Summary table

| Concern | Workaround | Effort | Recommended? |
|---|---|---|---|
| PC must be on 24/7 | Always-on home box (Pi or old laptop) runs backend, DB and Playwright. It sends WoL to the GPU PC, and LLM jobs queue in Postgres until Ollama is up. | M (Pi plus WoL script plus job queue) | **Yes** |
| PC must be on 24/7 (demo-only variant) | Run everything on the PC only when it's on. Scheduler catch-up via persistent job store and coalesce. | S | **Yes for MVP** |
| PC must be on 24/7 (cloud) | Oracle A1 (2 OCPU / 12 GB free) for API and DB, Ollama over Tailscale, Gemini or Groq fallback with redaction | M–L | Partially: API and DB only. **Keep Playwright off datacenter IPs.** |
| Playwright on GCP e2-micro | (1 GB RAM, 0.25 vCPU, US-only, 1 GB egress) | – | **No** |
| Phone ↔ backend | Tailscale Funnel (`*.ts.net`, free, beta) plus bearer token | S | **Yes** |
| Phone ↔ backend (alt) | Tailscale on phone plus Serve / Cloudflare named tunnel (needs domain) / Quick Tunnel (ephemeral) | S / M / S | Dev only / if you own a domain / one-off demo only |
| Push notifications | ntfy topic plus Click deep link, no secrets in the body | S | **Yes (MVP)** |
| Push in own app | UnifiedPush android-connector with ntfy as distributor | M | Yes (v2) |
| Push via Google | FCM (free, Firebase project, service account) | M | Optional |
| OLX session expiry | Persistent context on residential IP, logged-in probe before each job, push "re-login" | S | **Yes** |
| Re-login remotely | Headed Chromium plus noVNC over Tailscale (or a local `dealhound login` CLI) | M (noVNC) / S (CLI) | **Yes** (CLI first, noVNC as stretch) |
| Re-login via CDP to own Chrome | Chrome 136+ blocks the default profile, and the connection is low fidelity | M | No |
| Seller says "call me" / no reply | Classify, push to the user with Dial/SMS intents; one follow-up after 24–48 h, then STALE | S–M | **Yes** |
| Auto-call / SMS | Paid CPaaS, consent issues | L | **No (out of scope)** |
| Automated purchase | Przesyłka OLX needs Płatności OLX, payment with bank or BLIK approval, irreversible choices | L | **No.** Deep link and manual buy. |
| GDPR | Household exemption (Art. 2(2)(c), Rec. 18), minimization, 30–90-day retention, fake data for demos, no free-LLM upload of chats | S | **Yes** |
