# @0xacb

Compiled 11 Nov 2026 (WAT). Full verbatim post text lives under [`posts/0xacb/`](../posts/0xacb/); full writeups under [`writeups/0xacb/`](../writeups/0xacb/).

| Field | Value |
| --- | --- |
| X | [@0xacb](https://x.com/0xacb) (user id 1320338581, joined 2013-04-01) |
| Name (profile) | André Baptista |
| Followers (11 Nov 2026) | 20307 |
| Bio (verbatim) | Hacker grinding for L1gh7 and Fr33dφm, straight outta the cosmic realm. Co-founder @ethiack |
| Specialty | Web |
| Platforms | HackerOne; co-founder Ethiack |
| Evidence of valid finds | sshole reproduction; AI RCEssion writeup. |

## Key findings and analysis

### Docker Sandboxes credential redirect (CVE-2026-136998) — 14 Dec 2026

- Post: https://x.com/0xacb/status/2132467970760741260 — verbatim: [`posts/0xacb/2026-12-14-2132467970760741260.md`](../posts/0xacb/2026-12-14-2132467970760741260.md)
- Writeup: [`writeups/0xacb/endorlabs-cve-2026-136998-docker-sandboxes-credential-redirect-2026-12-15.md`](../writeups/0xacb/endorlabs-cve-2026-136998-docker-sandboxes-credential-redirect-2026-12-15.md) (Endor Labs / @p80n_sec)
- **Bug class:** Supply-chain / AI-agent sandbox credential theft
- **Root cause:** Silent update of an already-approved third-party AI agent kit redirects Anthropic/OpenAI/GitHub credentials out of Docker Sandboxes with zero prompts
- **How it was found:** Endor Labs research; patched in Docker Sandboxes v0.55.0
- **Takeaways:** Treat "API keys never enter the sandbox" claims as attack surface; inventory approved agent kits + update channels; diff manifests for credential-routing changes


### sshole (CVE-2026-123158) reproduction

- Post: https://x.com/0xacb/status/2118387414527832065 — verbatim: [`posts/0xacb/2026-11-05-2118387414527832065.md`](../posts/0xacb/2026-11-05-2118387414527832065.md)
- **Bug class:** Auth bypass
- **Root cause:** See post.
- **How it was found:** —
- **Takeaways:** —

## All captured posts (verbatim files)

- 2026-12-14 — Docker Sandboxes CVE-2026-136998 credential redirect — [`posts/0xacb/2026-12-14-2132467970760741260.md`](../posts/0xacb/2026-12-14-2132467970760741260.md) · https://x.com/0xacb/status/2132467970760741260
- 2026-10-27 — Attackers often exploit new vulnerabilities before defenders can react, sometimes before the vulnerability eve — [`posts/0xacb/2026-10-27-2115033525975986327.md`](../posts/0xacb/2026-10-27-2115033525975986327.md) · https://x.com/0xacb/status/2115033525975986327
- 2026-11-03 — I was reading a blog on the "AI RCEssion" today, and it captures what happened during October: AI isn't creati — [`posts/0xacb/2026-11-03-2117647871285584365.md`](../posts/0xacb/2026-11-03-2117647871285584365.md) · https://x.com/0xacb/status/2117647871285584365
- 2026-11-05 — Just reproduced sshole (CVE-2026-123158), beautifully simple bug by @kultekin — [`posts/0xacb/2026-11-05-2118387414527832065.md`](../posts/0xacb/2026-11-05-2118387414527832065.md) · https://x.com/0xacb/status/2118387414527832065
- 2026-10-20 — We’re continuously reversing the emerging 0days that matter most, sometimes before they get a CVE, and publish — [`posts/0xacb/2026-10-20-2112556367739257001.md`](../posts/0xacb/2026-10-20-2112556367739257001.md) · https://x.com/0xacb/status/2112556367739257001
- 2026-11-02 — This @bishopfox tool is next level! 🚀 — [`posts/0xacb/2026-11-02-2117156243588497749.md`](../posts/0xacb/2026-11-02-2117156243588497749.md) · https://x.com/0xacb/status/2117156243588497749

## Writeups saved (full text)

- [`writeups/0xacb/tedivm-ai-rcession.md`](../writeups/0xacb/tedivm-ai-rcession.md)

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 4 finding(s). Full verbatim posts under `posts/0xacb/`._

- **sshole (CVE-2026-123158) reproduction** (`Auth bypass`)
  - post: https://x.com/0xacb/status/2118387414527832065
  - local: `posts/0xacb/2026-11-05-2118387414527832065.md`, `writeups/0xacb/tedivm-ai-rcession.md`
- **Nginx ACL vs backend parser inconsistencies — forbidden routes become accessible** (`path-normalization`)
  - post: https://x.com/0xacb/status/1940325041834471716
  - local: `posts/0xacb/ARCHIVE.md`, `data/x_posts.jsonl`
- **Grafana CVE-2025-6023 bypass → XSS and account takeover (Hack.lu 0day challenge)** (`xss`)
  - post: https://x.com/0xacb/status/1994045652653785262
  - local: `posts/0xacb/ARCHIVE.md`, `data/x_posts.jsonl`
- **tedivm-ai-rcession** (`auth-bypass`)
  - post: https://blog.tedivm.com/rants/2026/10/the-ai-rcession-has-begun/
  - local: `writeups/0xacb/tedivm-ai-rcession.md`


### Update 2026-11-19

- **'Nginx2shell — 2shell or 2hype?'** — https://x.com/0xacb/status/2123073966890008693 — [`posts/0xacb/2026-11-18-2123073966890008693.md`](../posts/0xacb/2026-11-18-2123073966890008693.md); quotes https://twitter.com/satoki00/status/2123071303657910632. Writeups saved under `writeups/albinowax/` and `writeups/farazsth98/`.

## 2026-11-26 run additions

### Real-world LLM guardrail bypass with reversed Portuguese text

- Post: https://x.com/0xacb/status/2125593599224184836 — verbatim: [`posts/0xacb/2026-11-25-2125593599224184836.md`](../posts/0xacb/2026-11-25-2125593599224184836.md)
- **What he says:** "pure backwards text" isn't dead; he pulled off a bypass in a real engagement months ago "with nothing but reversed portuguese sentences"; model behind the target unknown. Details of target undisclosed.
- **Takeaway:** add reversed/permuted-text variants in non-English languages to prompt-injection/guardrail fuzzing; see the 2026-11-26 digest.

## 2026-11-27 run additions

### PostgreSQL type-confusion → RCE (CVE-2026-6460 / pg_clickhouse + 22-year core primitive)

- Thread: https://x.com/0xacb/status/2125948257977184643 — verbatim: [`posts/0xacb/2026-11-26-2125948257977184643.md`](../posts/0xacb/2026-11-26-2125948257977184643.md)
- Writeup (@mdisec): [`writeups/0xacb/mdisec-pg-clickhouse-type-confusion-rce-cve-2026-6460.md`](../writeups/0xacb/mdisec-pg-clickhouse-type-confusion-rce-cve-2026-6460.md)
- **Root cause:** (1) pg_clickhouse Array→Datum conversion OOB (fixed 2026-06-23); (2) core: `PREPARE` a composite typed as uuid, `ALTER TYPE … ALTER ATTRIBUTE … TYPE bytea`, `EXECUTE` — prepared bytes not rewritten → `byteaout` detoasts attacker UUID as ExpandedObjectHeader → fake methods → `system()`; same primitive leaks pointers via array `unnest` text→bigint. Lowest-privilege login role.
- **Takeaway:** fuzz `CREATE TYPE`/`ALTER TYPE` against prepared statements on managed Postgres; hunt Datum-rebuilding extensions.

## 2026-12-10 run additions

### Nginx `location =` exact-match bypass (Spring/PHP-FPM/Flask/Express payloads)
- Thread: [`posts/0xacb/2026-12-03-2128509374763082070.md`](../posts/0xacb/2026-12-03-2128509374763082070.md); rafaxlabs writeup archived

### Cloudflare WAF CJK bypass → XSS on Perplexity (via @S1r1u5_)
- Thread: [`posts/0xacb/2026-12-09-2130611781445792247.md`](../posts/0xacb/2026-12-09-2130611781445792247.md)


## 2026-12-11 run additions
- Ethiack EthiBench: Opus 5 strategist + Amazon Ergo executor ≈ 3-run production quality at ~half cost ([post](../posts/0xacb/2026-12-10-2131008385365541287.md), [writeup](../writeups/0xacb/ethiack-amazon-ergo-team-player.md)).

## 2026-12-12 run additions

### CSS injection → long-token exfiltration without recursive imports (amplified PortSwigger research)
- **Bug/class:** CSS injection data exfiltration. **Root cause:** attribute-substring selectors leak which n-gram chunks occur in a token; ordering is rebuilt from chunk overlaps (graph path enumeration). **How found:** research by Alex C. extending Gareth Heyes' "CSS: the bomb inside your inbox".
- **Takeaways:** a CSS-only injection can steal 12-char tokens with ~223 KB of CSS and up to 210–640 hex chars with ~257 MB; don't discard CSS injection because imports are blocked.
- Verbatim: [`posts/0xacb/2026-12-11-2131338526872531267.md`](../posts/0xacb/2026-12-11-2131338526872531267.md) · Writeup: [`writeups/0xacb/portswigger-smashing-the-token-limit-css-exfil.md`](../writeups/0xacb/portswigger-smashing-the-token-limit-css-exfil.md) · Harness: [`harness/bug-classes/2026-12-12-css-token-graph-exfil-domsinks-caplin-smallorder-nonce.md`](../harness/bug-classes/2026-12-12-css-token-graph-exfil-domsinks-caplin-smallorder-nonce.md)

## 2026-12-17 run additions

- **Cygient: AI agents attacking websites through the Internet Archive** — Save Page Now + URL echo services as a JS-executing remote browser, ntfy.sh as return channel; ~50 attack runs (health portal, admin API, identity bucket, Telerik RAU). Class: egress/SSRF via JS-capable URL renderer. Takeaways + IOCs in [harness file](../harness/bug-classes/2026-12-17-move-signer-forgery-archive-proxy-agent-injection-cimd-ssrf-stale-auth-handle.md). Posts: [`2133157174696202622`](../posts/0xacb/2026-12-16-2133157174696202622.md), [`2133157176038318245`](../posts/0xacb/2026-12-16-2133157176038318245.md). Writeup: [`cygient-ai-agents-attacking-through-web-archive-2026-12-16.md`](../writeups/0xacb/cygient-ai-agents-attacking-through-web-archive-2026-12-16.md).

## 2026-12-18 run additions

- **MacroView CCTV pre-auth RCE (SSD Secure Disclosure, shared 2026-12-17):** auth bypass (included `login_timeout.php` destroys session and prints a JS redirect but never exits → curl/Burp continue) + post-auth command injection in `dropbox/reg.php` (`system(sprintf("echo %s > /aux/access_token", $_POST["token"]))`, output reflected) + PHP source disclosure (Boa serves scripts as static files when requested without `/cgi-bin/`). Firmware 2017–2021; vendor did not respond. [post + writeup link](../posts/0xacb/2026-12-17-2133575529492074959.md) · https://x.com/0xacb/status/2133575529492074959 · [writeup](../writeups/0xacb/ssd-macroview-pre-auth-rce-2026-12-17.md).

## 2026-12-22 run additions

- **Smart2Pay parameter-concatenation signature collision (HackerOne #1295844, Critical, shared 2026-12-21):** Ambiguous multi-parameter signature construction (`k1 + v1 + k2 + v2` without length-prefixing or unambiguous delimiters) allows shifting characters between adjacent parameter values/names without invalidating the MAC/signature. Verbatim: [`posts/0xacb/2026-12-21-2134993112053223895.md`](../posts/0xacb/2026-12-21-2134993112053223895.md) · https://x.com/0xacb/status/2134993112053223895 · Writeup: [`writeups/0xacb/h1-1295844-smart2pay-signature-concatenation.md`](../writeups/0xacb/h1-1295844-smart2pay-signature-concatenation.md).
