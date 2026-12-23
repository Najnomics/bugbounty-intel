# @garethheyes

Compiled 11 Nov 2026 (WAT). Full verbatim post text lives under [`posts/garethheyes/`](../posts/garethheyes/); full writeups under [`writeups/garethheyes/`](../writeups/garethheyes/).

| Field | Value |
| --- | --- |
| X | [@garethheyes](https://x.com/garethheyes) (user id 16879627, joined 2008-10-21) |
| Name (profile) | Gareth Heyes \u2028 |
| Followers (11 Nov 2026) | 39816 |
| Bio (verbatim) | Web security researcher at PortSwigger. Author of JS for Hackers and Hackvertor.  https://t.co/akVN6ZR4C8 |
| Specialty | Web (XSS) |
| Platforms | PortSwigger research |
| Evidence of valid finds | XSS research; Frag CSS exfil tool. |
| Links | https://portswigger.net/research |

## Key findings
### PortSwigger "Pwned as intended" (Zak Fedotkin) — quoted 15 Dec 2026

- Post: [`posts/garethheyes/2026-12-15-2132819926356230485.md`](../posts/garethheyes/2026-12-15-2132819926356230485.md)
- Full writeup: [`writeups/garethheyes/portswigger-pwned-as-intended-weaponizing-documentation-at-scale-2026-12-16.md`](../writeups/garethheyes/portswigger-pwned-as-intended-weaponizing-documentation-at-scale-2026-12-16.md)
- **Bug classes:** S3/Wasabi response overrides; Envoy X-Envoy-* DoS/XSS; Akamai Pragma debug → EdgeWorkers SSRF → platform XSS; NetStorage R/W
- **How found:** BigQuery header corpus → Param Miner → worker+validator AI agent loop (Ralph) + Burp MCP
- **Takeaways:** documentation-as-attack-surface; two-agent validation with mandatory replay; human needed for impact after agent finds secret
 and analysis

### XSS from a response header (Firefox XSLT via Link header)

- Post: https://x.com/garethheyes/status/2115088588874650054 — verbatim: [`posts/garethheyes/2026-10-27-2115088588874650054.md`](../posts/garethheyes/2026-10-27-2115088588874650054.md)
- **Bug class:** XSS
- **Root cause:** Firefox loads XSLT from a data: URL in a Link header.
- **How it was found:** —
- **Takeaways:** —

### Frag: CSS-only token exfiltration

- Post: https://x.com/garethheyes/status/2118691773333782693 — verbatim: [`posts/garethheyes/2026-11-06-2118691773333782693.md`](../posts/garethheyes/2026-11-06-2118691773333782693.md)
- **Bug class:** CSS injection
- **Root cause:** See writeups/garethheyes/frag-readme.md.
- **How it was found:** —
- **Takeaways:** —

## All captured posts (verbatim files)

- 2026-10-27 — XSS from a response header 🤯 — [`posts/garethheyes/2026-10-27-2115088588874650054.md`](../posts/garethheyes/2026-10-27-2115088588874650054.md) · https://x.com/garethheyes/status/2115088588874650054
- 2026-11-06 — I built a new tool called Frag. A CSS-only token exfiltration tool. No JavaScript needed. Inject a stylesheet, — [`posts/garethheyes/2026-11-06-2118691773333782693.md`](../posts/garethheyes/2026-11-06-2118691773333782693.md) · https://x.com/garethheyes/status/2118691773333782693
- 2026-10-28 — Hackvertor now supports encoding and decoding reverse JS fuck — [`posts/garethheyes/2026-10-28-2115416967050141971.md`](../posts/garethheyes/2026-10-28-2115416967050141971.md) · https://x.com/garethheyes/status/2115416967050141971
- 2026-10-28 — Oh Hackvertor now decodes JS Fuck now because you know that's like a 2 min job now. — [`posts/garethheyes/2026-10-28-2115425425367199834.md`](../posts/garethheyes/2026-10-28-2115425425367199834.md) · https://x.com/garethheyes/status/2115425425367199834

## Writeups saved (full text)

- [`writeups/garethheyes/frag-readme.md`](../writeups/garethheyes/frag-readme.md)
- [`writeups/garethheyes/ikaes-strings-without-parentheses.md`](../writeups/garethheyes/ikaes-strings-without-parentheses.md)
- [`writeups/garethheyes/portswigger-scalable-vector-grief.md`](../writeups/garethheyes/portswigger-scalable-vector-grief.md)

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 6 finding(s). Full verbatim posts under `posts/garethheyes/`._

- **XSS from a response header (Firefox XSLT via Link header)** (`XSS`)
  - post: https://x.com/garethheyes/status/2115088588874650054
  - local: `posts/garethheyes/2026-10-27-2115088588874650054.md`, `writeups/garethheyes/frag-readme.md`, `writeups/garethheyes/ikaes-strings-without-parentheses.md`
- **Frag: CSS-only token exfiltration** (`CSS injection`)
  - post: https://x.com/garethheyes/status/2118691773333782693
  - local: `posts/garethheyes/2026-11-06-2118691773333782693.md`, `writeups/garethheyes/frag-readme.md`, `writeups/garethheyes/ikaes-strings-without-parentheses.md`
- **CSRF token leaked via search form URL + sandboxed-iframe baseURI theft** (`csrf`)
  - post: https://x.com/garethheyes/status/1834985571422245055
  - local: `posts/garethheyes/ARCHIVE.md`, `data/x_posts.jsonl`
- **frag-readme** (`web`)
  - post: https://raw.githubusercontent.com/hackvertor/frag/main/README.md
  - local: `writeups/garethheyes/frag-readme.md`
- **ikaes-strings-without-parentheses** (`xss`)
  - post: https://blog.ikaes.de/generating-strings-without-parentheses-in-javascript/
  - local: `writeups/garethheyes/ikaes-strings-without-parentheses.md`
- **portswigger-scalable-vector-grief** (`xss`)
  - post: https://portswigger.net/research/scalable-vector-grief
  - local: `writeups/garethheyes/portswigger-scalable-vector-grief.md`

### Blind Trust: CSP form-action credential theft (no JS) — 11 Nov 2026

- Post: https://x.com/garethheyes/status/2120523482220167240 — verbatim: [`posts/garethheyes/2026-11-11-2120523482220167240.md`](../posts/garethheyes/2026-11-11-2120523482220167240.md)
- Writeup: [`writeups/garethheyes/blind-trust-stealing-credentials-through-csp.md`](../writeups/garethheyes/blind-trust-stealing-credentials-through-csp.md)
- **Bug class:** CSP bypass / credential theft via `form-action 'self'` + meta referrer (no JavaScript)
- **Root cause:** `form-action` does not fall back to `default-src`. With `default-src 'none'; form-action 'self'` and a reflected HTML sink, a two-stage self-posting form collects credentials, then re-injects `<meta name=referrer content=unsafe-url>` + `<meta http-equiv=refresh>` so Collaborator receives credentials in the Referer.
- **How found:** PortSwigger Burp AT skill — allow-list gadget lookup (350+ from cspbypass.com) + form-action self-post check.
- **Takeaways for harness:** Always evaluate `form-action` independently of `default-src`; emit the two-stage form PoC when form-action is missing/`'self'` and there is a reflected HTML sink. Lab: https://portswigger-labs.net/csp-form-action-test/?x=123

### Update 2026-11-18

- **Frag update** — https://x.com/garethheyes/status/2122639054638301455 — [`posts/garethheyes/2026-11-17-2122639054638301455.md`](../posts/garethheyes/2026-11-17-2122639054638301455.md): one-shot blind exfiltration, Base64/alphanumeric tokens, smaller CSS. README: [`writeups/garethheyes/frag-readme.md`](../writeups/garethheyes/frag-readme.md).


### Update 2026-11-19

- **XSS in `innerHTML` without `=` via `<selectedcontent>` (Masato Kinugawa guest post, PortSwigger, 18 Nov 2026)** — https://x.com/garethheyes/status/2123063796839125030 — [`posts/garethheyes/2026-11-18-2123063796839125030.md`](../posts/garethheyes/2026-11-18-2123063796839125030.md); full writeup [`writeups/garethheyes/portswigger-xss-innerhtml-without-equals.md`](../writeups/garethheyes/portswigger-xss-innerhtml-without-equals.md).
  - Bug class: DOM XSS / filter & sanitizer bypass. Root cause: Chrome (<153) and Safari execute `<script>` children cloned by `<selectedcontent>` from the selected `<option>`; solves the 'innerHTML, no equals' impossible lab. Found by studying the new element after the DOMPurify `selectedcontent` bypass (GHSA-87xg-pxx2-7hvx). Takeaway: add `<select><selectedcontent></selectedcontent><option><svg><script>` payloads; verify in WebKit as well as Chromium.

## 2026-11-23 — "CSS: the bomb inside your inbox" (OWASP London, 2 Dec 2026)
- Outlook CSS-sanitiser bypass; CSS+HTML-only email account compromise past CSS sanitisation, hardened CSP and a popular HTML filter; deanonymisation of a privacy-first encrypted mail provider; ATO on multiple major webmail providers; open-source CSS weaponisation toolkit promised.
- **Local:** [post](../posts/garethheyes/2026-11-23-2124868803670712723.md), [talk page](../writeups/garethheyes/portswigger-talk-css-bomb-inside-your-inbox.md)

## 2026-11-26 run additions

### Variant of Assetnote's Chrome Sanitizer API bypass (Chrome URL reparsing)

- Post: https://x.com/garethheyes/status/2125629582015611281 — verbatim: [`posts/garethheyes/2026-11-25-2125629582015611281.md`](../posts/garethheyes/2026-11-25-2125629582015611281.md)
- **Bug / class:** Sanitizer API (`setHTML`) bypass; DOM XSS via scheme check on unparsable URL. Gareth built a *variant* of @hash_kitten's "Bypass #2: URL Reparsing" (details of his variant not in the post; a photo is attached, not transcribed).
- **Root cause:** `ProtocolIsJavaScript` via full `KURL` parse missed invalid URLs such as `javascript://://-alert(1)//`.
- **How found:** diffing a suspicious Chromium commit (c7d115c0) touching `sanitizer.cc`; patch-diffing of fixes.
- **Takeaways:** see writeup [`writeups/SLCyberSec/two-bypasses-for-chromes-sanitizer-api.md`](../writeups/SLCyberSec/two-bypasses-for-chromes-sanitizer-api.md) and harness digest [`harness/bug-classes/2026-11-26-human-model-differentials-sanitizer-api-url-reparse-lightwalletd.md`](../harness/bug-classes/2026-11-26-human-model-differentials-sanitizer-api-url-reparse-lightwalletd.md).

## 2026-12-10 run additions

### Hypertext Mischief Language (sanitizer bypasses + mXSS)
- Thread: [`posts/garethheyes/2026-12-02-2128138367447564596.md`](../posts/garethheyes/2026-12-02-2128138367447564596.md)

### Safari 0x0f-as-slash (Shazzer)
- Related post in window (parser quirk)

### Racing past HTTPS-First (CORS lab revived)
- Thread: [`posts/garethheyes/2026-12-08-2130308925258142187.md`](../posts/garethheyes/2026-12-08-2130308925258142187.md)

## 2026-12-12 run additions

### DOM Invader 3 (Burp 2026.12.2)
- **Class:** DOM XSS / DOM clobbering / prototype pollution / client-side request hijack tooling. New: scans every URL param, script-gadget attributes, JSON/XML instrumentation, request sinks (`fetch`, XHR, WebSocket, EventSource, sendBeacon, `new URL` base), per-sink CSP/Trusted Types verdict, nonce-based auto-confirm; instruments before page JS.
- Verbatim: [`posts/garethheyes/2026-12-11-2131344307328287090.md`](../posts/garethheyes/2026-12-11-2131344307328287090.md) (author replies incl. instrumentation timing and Community-edition fix are inside that file and in [`…2131345127075373077`](../posts/garethheyes/2026-12-11-2131345127075373077.md)) · Writeups: [`writeups/garethheyes/portswigger-dom-invader-v3.md`](../writeups/garethheyes/portswigger-dom-invader-v3.md), [`writeups/garethheyes/burp-release-2026-12-2.md`](../writeups/garethheyes/burp-release-2026-12-2.md)
- Also: confirms CSS chunk-graph exfil recovers order from overlaps alone (see @0xacb entry).

## 2026-12-13 run additions

- Recommends Zak Fedotkin's BSides London talk "Pwned as Intended: Weaponising Documentation at Scale" ([post](../posts/garethheyes/2026-12-12-2131714101588209858.md)); no public slides/recording at capture time. Plus one non-security football post.

## 2026-12-18 run additions

- **Response header injection research (PortSwigger, 2026-12-17):** bare `\n` header splitting in Firefox; `Link: <data:text/css…>` CSS injection (Firefox); `Clear-Site-Data` + `Set-Cookie` session fixation (Safari); `No-Vary-Search: params` turns reflected XSS stored in Chrome's disk cache; report-only CSP / Trusted Types / Connection-Allowlist reporting as data exfil; persistent NEL logger (max_age 2147483647 ≈ 68 years, success_fraction 1.0). [post + blog link](../posts/garethheyes/2026-12-17-2133562065881337993.md) · https://x.com/garethheyes/status/2133562065881337993 · [writeup](../writeups/garethheyes/portswigger-response-header-injection-2026-12-17.md).
- DOM Invader HTML-attribute attack to find CSP gadgets: [post](../posts/garethheyes/2026-12-17-2133527670080045524.md). Frag CLI + agent skill, and Cloudflare Quick Tunnels support: [post](../posts/garethheyes/2026-12-17-2133590489299562888.md), [post](../posts/garethheyes/2026-12-17-2133687876055712109.md).


## 2026-12-19 run additions

- Non-technical reply.

## 2026-12-22 run additions

- **Burp Hackvertor v2.2.71 workflow tips:** Smart Paste (`CMD+ALT+P` in Burp, `CMD+SHIFT+V` in web Hackvertor) auto-decodes clipboard content and wraps Hackvertor tags ([`2135072492708302876`](../posts/garethheyes/2026-12-21-2135072492708302876.md)); Multi-encoder (`CMD+ALT+M`) can now register Intruder extension-generated payloads directly ([`2135124436831322131`](../posts/garethheyes/2026-12-21-2135124436831322131.md)).

## 2026-12-23 run additions

- **XSS golfing with AI (PortSwigger Research, 66-char parenthesis-less `alert(1)`):** Uses ES2025 `using` / `Symbol.dispose` and `new class extends Array{0=1}` to execute `alert(1)` with no spaces, quotes, parentheses, square brackets, backticks, or arrow functions. [post](../posts/garethheyes/2026-12-22-2135373736463257842.md) · [writeup](../writeups/garethheyes/2026-12-22-xss-golfing-with-ai.md).
- **Hackvertor Smart Paste & Intruder payload demos:** [Smart Paste](../posts/garethheyes/2026-12-22-2135316501037035978.md), [Intruder payloads](../posts/garethheyes/2026-12-22-2135316960066023720.md).
