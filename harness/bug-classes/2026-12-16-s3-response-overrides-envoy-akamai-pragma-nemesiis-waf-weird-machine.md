# 2026-12-16 — S3 response overrides / Envoy internal headers / Akamai Pragma debug / NemesIIS WAF blind spots / dynamic weird-machine exploitability

Harness-actionable extracts from the 2026-12-16 morning intel pass. Full verbatim sources under `posts/` and `writeups/`.

## 1. Object-storage / CDN response-header overrides (AWS S3, Wasabi)

**Source:** PortSwigger Research — Zak Fedotkin, *Pwned as intended* ([writeups/garethheyes/portswigger-pwned-as-intended-weaponizing-documentation-at-scale-2026-12-16.md](../../writeups/garethheyes/portswigger-pwned-as-intended-weaponizing-documentation-at-scale-2026-12-16.md)); quoted by [@garethheyes](../../posts/garethheyes/2026-12-15-2132819926356230485.md), [@irsdl](../../posts/irsdl/2026-12-15-2132860745507655990.md).

**Signals / payloads:**
- `GET /static.js?response-content-type=text/html` (and `response-content-disposition=inline`) on any URL whose backend is a signing proxy in front of S3 — Content-Type flips → AngularJS gadget XSS / attachment stored XSS once Varnish caches the overridden headers.
- Wasabi: any `response-*` query param is reflected as a response header → `?response-refresh=0;url=https://attacker/` open redirect; `response-content-length` / transfer-encoding → response smuggling.

**Automate:** Param Miner + BigQuery-derived header name list; canary GET with `response-content-type=text/html` then re-GET without params and compare Content-Type / X-Cache.

## 2. Envoy `X-Envoy-*` trusted from the internet

**Signals:** `X-Envoy-Force-Trace: 1` → `X-Request-Id` appears; retry amplification `X-Envoy-Upstream-Rq-Per-Try-Timeout-Ms: 1` + `X-Envoy-Max-Retries: 1000` + `X-Envoy-Retry-On: 5xx,gateway-error,reset`; backend fingerprint via short per-try timeout; blind XSS via `X-Envoy-Upstream-Alt-Stat-Name: </script><img src/onerror=1>`.

**Automate:** inject the canary set on every host; flag any new `x-envoy-*` / `x-request-id` response headers.

## 3. Akamai Pragma debug headers

**Signals:** any `Pragma` value returning `Akamai-X-True-Ttl`; `Pragma: akamai-x-get-extracted-values` leaking `X-Akamai-Session-Info: name=PMUSER_*;value=…` (tokens, origin hostnames). Token reused as Authorization on sibling `dev.` TLD = auth bypass; EdgeWorkers debug token → SSRF/failover → CSP nonce rewrite XSS; NetStorage misconfig → cross-account R/W.

**Automate:** Pragma canaries on every CDN front; extract `PMUSER_*` values; never reuse tokens outside authorized scope (report only).

## 4. NemesIIS (CVE-2026-142748) WAF blind spots

**Source:** [@irsdl gist](../../writeups/irsdl/irsdl-nemesiis-cve-2026-142748-defender-notes-gist-2026-12-16.md), [post](../../posts/irsdl/2026-12-15-2132807101231530076.md).

**Signals:** Unicode RIGHT DOUBLE QUOTATION MARK `%E2%80%9D` + LINE SEPARATOR `%E2%80%A8` path breakout into VB.NET `#If`/`Shared Sub New`; no cookieless segment required; `..%20` traversal; GET/HEAD bodies with form Content-Type; Exchange OWA/ECP variants.

**Automate (authorized targets only):** fingerprint ASP.NET; differential compile-error probe with Unicode encodings; replay payload in GET body; Exchange path set `/owa/`, `/ecp/`. Detection marker `Response.Write(<nonce>)`.

## 5. Dynamic weird-machine programming (exploitability reassessment)

**Source:** OpenAI ([writeups/S1r1u5_/openai-dynamic-weird-machine-programming-2026-12-16.md](../../writeups/S1r1u5_/openai-dynamic-weird-machine-programming-2026-12-16.md)); HEIF Heist ([writeups/S1r1u5_/heif-heist-com-2026-12-16.md](../../writeups/S1r1u5_/heif-heist-com-2026-12-16.md)).

**Harness:** when a candidate has a memory-disclosure/oracle primitive, run an adaptive exploit loop and measure reliability over N trials before downgrading severity. Crash-tolerant workers (NGINX/php-fpm) = retry budget.

## 6. Harness meta (from @mdp_sec)

- Discovery workers over-tag High (~97%); severity recalibration (pass 1.5), cross-model claim check (pass 1.6 ~40% catch), cold policy gate (~20% kill) → >1/3 auto-closed before human. [post](../../posts/mdp_sec/2026-12-16-2133015503925084546.md)
- Program selection beats prompt tweaks: H1 64.6% dupe / $32k vs Bugcrowd 40.4% / $156k on similar volume. [post](../../posts/mdp_sec/2026-12-15-2132758812717400165.md)
- Mobile API ATO closed N/A because "web app is fine" — enumerate mobile hosts as distinct assets. [post](../../posts/mdp_sec/2026-12-15-2132796562363556346.md)
- Inject `X-Bug-Bounty` / researcher headers at mitmproxy, not in prompts. [post](../../posts/mdp_sec/2026-12-16-2133043739484667997.md)
- Best leads in raw XHR (over-fetch) not DOM; self-XSS → login CSRF / OAuth swap.

## 7. HackerOne #4266784 — Mermaid stored XSS on H1 itself

YAML escapes `\x3c`/`\u003c` in Mermaid `A@{ label: "..." }` → `<`; denylist sanitizer left `<button data-remote data-url data-type="script">`; jquery-ujs fetched CSP-allowed Marketo JSONP. Fix: tighten Mermaid filter + allowlist sanitizer. [report](../../hackerone/reports/2026/4266784.md).
