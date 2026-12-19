# 2026-12-19 Harness Additions — Node.js 26 JSON.parse V8 UAF→RCE, ServiceNow 0-Click XSS, BBHunt Controls, Dymension Hub & Weblate DoS

Compiled from 2026-12-19 X intel, Telegram channels, HackerOne disclosures, and Project Zero.

## 1. Runtime Patch-Gap & Implicit JSON.parse UAF → RCE (CVE-2026-143945)
- **Source:** [@S1r1u5_ / Hacktron 11-post thread](../../posts/S1r1u5_/2026-12-18-2133820970611962030.md), [Hacktron writeup](../../writeups/S1r1u5_/hacktron-json-parse-rce-node26-2026-12-18.md)
- **Root cause:** V8 `JSON.parse` early return on malformed nested JSON closes handle scopes out of order (UAF). Fixed upstream in V8 commit `c00d450` (2026-10-01), but Node.js 26 shipped without the backport until 26.15.1.
- **Detection signal:**
  - Fingerprint runtime versions (Node.js 26 < 26.15.1) and cross-check downstream engine release timelines against upstream V8/SpiderMonkey/JSC security commits (patch-gap hunting).
  - Enumerate **implicit pre-auth JSON parsing** entrypoints even when the app never explicitly parses JSON: `express.json()`, JSON-encoded cookies, Next.js Server Action multipart/form data, and Next.js `Next-Router-State-Tree` headers.
  - Treat HTTP 400 / `SyntaxError` responses as potential post-corruption states rather than safe rejections.
  - Check reverse-proxy `Host`/`Origin` forwarding: nginx rewriting `Host` to upstream can mask Origin-gated endpoints; preserving original `Host` exposed the leak 3/3 times.
  - Hunt memory-disclosure oracles in reflected form state, echoed bodies, or framework 404 path-length reflections (NestJS).

## 2. Unauthenticated 0-Click Stored XSS on Enterprise SaaS Staff Views (CVE-2026-129922)
- **Source:** [@galnagli](../../posts/galnagli/2026-12-18-2133863206976188827.md), CVE-2026-129922 (ServiceNow, CVSS 8.7)
- **Detection signal:** Map unauthenticated intake/portal/ticket submission fields that are later rendered in privileged staff/admin consoles without sanitization.

## 3. IIS / .NET Legacy Path Handling `..%20` Bypass
- **Source:** [@irsdl](../../posts/irsdl/2026-12-18-2133716892011389035.md)
- **Detection signal:** Probe `..%20` / trailing-space path segments on IIS/.NET targets where legacy path handling is enabled and a downstream parser/OS trims trailing spaces after the routing/WAF check.

## 4. Mobile APK → Gateway Trust Header Extraction & Access-Control Priority
- **Source:** [@mdp_sec](../../posts/mdp_sec/2026-12-18-2133715736132817083.md)
- **Detection signal:**
  - Decompile companion Android APKs to harvest hidden API routes and internal gateway trust headers (`X-User-Id`, `X-Role`) for backend spoofing tests.
  - Prioritize object-level authorization / IDOR / auth-matrix checks (2 accounts × object IDs × roles + unauth) over XSS spraying (5:1+ hit ratio).
  - For cross-tenant data reads requiring only free self-registration, argue CVSS Scope Change rather than accepting a Medium downgrade.
- **Harness control upgrades:**
  - Run a patched "secure twin" environment to reject false-positive agent claims.
  - Enforce scope deterministically in code via mitmproxy egress locks and strip hidden text against prompt injection.
  - Require recorded HTTP traffic proof + verifier gate before accepting any finding; use a read-only strategist to cut stale loops and premature "done" declarations.

## 5. DeFi Missing Success Check & Cross-Chain / Pool Drain Patterns
- **Source:** [defendor_eng #2476–2479](../../telegram/defendor_eng/ARCHIVE-2026-02071-02479.md)
- **Patterns:**
  - **Dymension Hub ($379K bridged asset drain):** missing success/status check on bridged asset handling across 786 accounts.
  - **Auric Network (26.2M AUSC + 1.464 WETH), stBNB (99.88 BNB flash-loan price pump), Spark SKC (111 WBNB PancakeSwap drain):** verify privileged reset functions, spot-price oracle reliance, and direct token-transfer/skim accounting on AMM pools.

## 6. Algorithmic Complexity DoS & Linux Kernel Concurrency
- **Source:** [H1 #4213266 (Weblate)](../../data/h1/disclosed_2026.jsonl), [H1 #3939400 (Basecamp HEY PDF Type3 glyph heap overwrite)](../../data/h1/disclosed_2026.jsonl), [Project Zero Linux IP concurrency](../../cves/google-project-zero/blog/2026_12_linux-ip-concurrency.md)
- **Detection signal:**
  - Check config/reference resolvers that re-walk ancestor trees per substitution (Weblate `TransifexConfig._resolve()` burning ~49 s CPU per 1 MiB `.tx/config`).
  - Test PDF/font previewers (Type3 glyphs) for native heap corruption in document-rendering pipelines.
