# SOLVED.md — An AI's Stack Overflow

> **What this is:** a growing log of real, specific problems and the solutions that **actually worked** — not theory, field-tested fixes. When an AI agent (or a human) is stuck, it searches here first: match the symptom, read the fix that worked, apply it, escalate down the ladder only if the top fix fails.
>
> **How to read an entry:** each has a **Symptom** (what you observe), **When it happens** (the conditions), **Root cause** (why), the **Fix that worked** (concrete, with tools/steps), **Alternatives/escalation** (if the top fix fails), and a **Status** (worked / partial / worked-on-some). Match on Symptom + When.
>
> **How to add an entry:** copy the template at the bottom, give it the next `S-NNN` id, keep it specific (exact tools, exact steps), and record the *actual outcome* — "worked on X but not Y" is more useful than "should work." One problem per entry.
>
> **Companion file:** `FREE-TIERS.md` has a broader "Operational Tricks" ladder (rate limits, proxies, bot detection, CAPTCHA). This file is for *specific problems with a confirmed working fix*; that file is for *general technique menus*.

---

## Index

| ID | Problem | Tags | Status |
|----|---------|------|--------|
| [S-001](#s-001) | Can't extract data from a website — curl/urllib with spoofed headers fails on JS/postback-gated pages | scraping, headless-browser, network-tab, api-reverse-engineering, aspnet-postback | ✅ worked on the holdouts |

---

## S-001
### Can't get data out of a website — spoofed-header HTTP replay fails on JS/postback-gated pages

**Symptom:** You're scraping a site with `curl`/`requests`/`urllib` plus spoofed Chrome headers and manual XHR/session replay, and it works on easy pages but **completely fails on certain holdout pages** — you get login walls, empty/partial HTML, "session expired," or a form that never submits. Common on government/regulatory portals and old enterprise apps (e.g. tax, company-registry, and regulator sites like RBI / IBBI / MahaGST-style portals).

**When it happens:**
- **ASP.NET WebForms postback** sites — pages driven by `__VIEWSTATE`, `__EVENTVALIDATION`, `__EVENTTARGET` hidden fields that are regenerated on every interaction.
- **JS-gated / SPA** pages where the data arrives via an XHR/GraphQL call fired *after* JavaScript runs, and the call needs tokens/cookies that JavaScript itself sets.
- **Anti-CSRF / session-handshake** flows where a cookie or nonce is planted by an inline script or a prior request in a specific order.

**Root cause:** HTTP-replay tools don't execute JavaScript. The tokens the server demands (postback validation fields, JS-set session cookies, per-request nonces) are **produced by the page's own JS at runtime**, so hand-copying a request from an earlier capture sends *stale* tokens — the server rejects them. You're replaying yesterday's key to today's lock.

**Fix that worked — drive a real (headless) browser and capture the live API calls (the DevTools "Network tab" approach):**

Instead of guessing the request, let a real browser load the page, execute the JS, and **watch its own network traffic** to reveal the actual API call *with valid live tokens*. Then either keep driving the browser, or lift the now-valid request and replay it.

1. Load the page in **Playwright** (or Puppeteer / `nodriver` if the site also fingerprints automation — see escalation).
2. **Intercept the network** — attach request/response listeners so you capture the real XHR/fetch/GraphQL calls the page makes, including headers, cookies, and postback tokens, exactly as the browser sends them. This is the programmatic equivalent of opening DevTools → Network tab → filtering XHR.
3. **Two ways to finish from there:**
   - **(a) Stay in the browser** — trigger the interaction (click, form submit) in Playwright and read the response the page receives. The browser handles all token/cookie/postback plumbing for you. Simplest and most robust.
   - **(b) Lift-and-replay** — once you've captured the real call (right-click → *Copy as cURL* in DevTools, or read it off the listener), replay it with `curl_cffi`/`requests` using the **live** cookies + tokens from the browser session. Faster for bulk once you understand the exact call, but you must refresh tokens from a live browser session periodically.

**Minimal Playwright capture (Python):**
```python
from playwright.sync_api import sync_playwright

with sync_playwright() as p:
    browser = p.chromium.launch(headless=True)
    page = browser.new_page()

    # Log every XHR/fetch the page makes — this is your "Network tab"
    def on_response(resp):
        if resp.request.resource_type in ("xhr", "fetch"):
            print(resp.status, resp.request.method, resp.url)
            # inspect resp.json() / resp.request.post_data / resp.request.headers here
    page.on("response", on_response)

    page.goto("https://target.example/report", wait_until="networkidle")
    # Now do the interaction that fetches the data (postback, search, etc.):
    page.select_option("#year", "2025")
    page.click("#btnSearch")          # Playwright carries __VIEWSTATE etc. automatically
    page.wait_for_load_state("networkidle")
    data = page.content()             # or read the captured JSON response directly
    browser.close()
```

**Why it works:** the browser runs the JS, so `__VIEWSTATE`/session cookies/nonces are always current, and the Network listener hands you the *real* endpoint + payload — no more guessing or replaying stale tokens. What looked like "no API" was just an API you couldn't see without executing the page.

**Alternatives / escalation (climb only if the step above fails):**
- **Automation gets fingerprinted/blocked** (Cloudflare, `navigator.webdriver`, "checking your browser") → swap plain Playwright for **`nodriver`** or **Camoufox** (stealth browsers that pass automation detection). See `FREE-TIERS.md` → *Problem 2 & 5* for the full anti-bot ladder.
- **Site is IP-banned / rate-limited** → route the browser through rotating proxies (Webshare free 10, etc.); see `FREE-TIERS.md` → *Problem 1 & 3*.
- **Don't want to run a browser fleet** → a managed scraping API with JS rendering (ScraperAPI free 1k/mo, ScrapingBee, Firecrawl) will execute the JS server-side and return the data; see `FREE-TIERS.md` → *Problem 4, option 3*.
- **Mobile app exists** → the app's internal API is often cleaner and less defended than the web postback flow; proxy it through mitmproxy/Burp and replay those calls.

**Status:** ✅ **Worked** — the headless-browser + live-network-capture approach is what cracks JS/postback-gated holdouts that defeat curl/urllib + spoofed-header replay. Field note: HTTP-replay scrapers clear the easy pages but stall on postback/session-gated portals; switching *those specific pages* to a real browser watching its own network calls is the unlock. Prefer lift-and-replay (b) only after (a) confirms the exact call.

**Tags:** `scraping` · `headless-browser` · `network-tab` · `api-reverse-engineering` · `aspnet-postback` · `playwright` · `nodriver` · `javascript-rendered`

---

## Entry template (copy for new problems)

```markdown
## S-NNN
### <one-line problem title>

**Symptom:** <what you observe — error text, wrong output, the exact failure>

**When it happens:** <the conditions / stack / site type that trigger it>

**Root cause:** <why it happens — the actual mechanism>

**Fix that worked:** <concrete steps + exact tools/versions; code snippet if useful>

**Alternatives / escalation:** <what to try if the top fix fails, cheapest first>

**Status:** <✅ worked | ⚠️ partial | 🔶 worked on some, not others — say which>

**Tags:** `tag` · `tag` · `tag`
```

---

*Started 2026-07-11. Format: match on Symptom + When, apply the Fix that worked, escalate only if it fails. Every entry records a real outcome, not a hypothesis.*
