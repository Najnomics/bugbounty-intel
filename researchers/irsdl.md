# @irsdl

Compiled 11 Nov 2026 (WAT). Full verbatim post text lives under [`posts/irsdl/`](../posts/irsdl/).

| Field | Value |
| --- | --- |
| X | [@irsdl](https://x.com/irsdl) (user id 64089109, joined 2009-08-09) |
| Name (profile) | Soroush Dalili |
| Followers (11 Nov 2026) | 20217 |
| Bio (verbatim) | Hacker (ethical), web appsec specialist, trainer, tools builder & apps breaker 🕸️https://t.co/YipuTcYnWc🥷 🍏A dad-joke maker🍐 |
| Specialty | Web |
| Platforms | Independent |
| Evidence of valid finds | WebHackList curator; long-time web appsec researcher. |

## Key findings and analysis

### NemesIIS (CVE-2026-142748) WAF blind spots + incident recovery — 16 Dec 2026

- Post: https://x.com/irsdl/status/2132807101231530076 — verbatim: [`posts/irsdl/2026-12-15-2132807101231530076.md`](../posts/irsdl/2026-12-15-2132807101231530076.md)
- Gist: [`writeups/irsdl/irsdl-nemesiis-cve-2026-142748-defender-notes-gist-2026-12-16.md`](../writeups/irsdl/irsdl-nemesiis-cve-2026-142748-defender-notes-gist-2026-12-16.md)
- Exchange variant note: [`posts/irsdl/2026-12-15-2132805189090324689.md`](../posts/irsdl/2026-12-15-2132805189090324689.md)
- **Bug class:** RCE / path confusion (ASP.NET Framework cookieless/path + Unicode quote/line-separator breakout into VB.NET preprocessor)
- **Root cause:** Generated path string can be broken with `%E2%80%9D` / `%E2%80%A8`; no cookieless segment required; GET/HEAD bodies accepted; machine keys persist across golden-image clones
- **How found / shared:** Public defender notes after patch window; WAF signature analysis
- **Takeaways:** Probe Unicode encodings + GET-body payloads; rebuild (not just patch) if w3wp ran attacker code; rotate AutoGenKeys / validationKey+decryptionKey; Exchange OWA/ECP in scope of same family

### CVE-2026-105519 IIS/.NET post-patch analysis (High not Critical; WAF misses) — 15 Dec 2026

- Post: https://x.com/irsdl/status/2132662999915573386 — verbatim: [`posts/irsdl/2026-12-15-2132662999915573386.md`](../posts/irsdl/2026-12-15-2132662999915573386.md)
- Gist writeup: [`writeups/irsdl/irsdl-cve-2026-105519-iis-dotnet-analysis-gist-2026-12-15.md`](../writeups/irsdl/irsdl-cve-2026-105519-iis-dotnet-analysis-gist-2026-12-15.md)
- **Bug class:** Auth bypass / path confusion (IIS URL cleaner stale query pointer → SkipAuthorization via WebResource.axd)
- **Root cause:** After `..` removes path text, IIS returns stale query pointer; ASP.NET Path vs FilePath diverge
- **How it was found:** Lab on WS2022 Dec 8 build; offline DLL compare with Dec 10 fix
- **Takeaways:** Exact payloads for .ashx/.aspx/web.config.js; MS Azure WAF custom regex misses when `/(X(A))/` is after `?` or `%3f` in dummy segment; fix KB5143584 + Dec 8 .NET NemesIIS update


_No single post in this capture describes a specific vulnerability in enough detail for a root-cause write-up; see the posts list and writeups below._

## All captured posts (verbatim files)

- 2026-12-15 — NemesIIS CVE-2026-142748 defender notes — [`posts/irsdl/2026-12-15-2132807101231530076.md`](../posts/irsdl/2026-12-15-2132807101231530076.md)
- 2026-12-15 — CVE-2026-105519 IIS analysis (WAF misses) — [`posts/irsdl/2026-12-15-2132662999915573386.md`](../posts/irsdl/2026-12-15-2132662999915573386.md) · https://x.com/irsdl/status/2132662999915573386
- 2026-11-04 — This feels like AI did all the research while the researcher was away, then published everything on GitHub and — [`posts/irsdl/2026-11-04-2118039406674076081.md`](../posts/irsdl/2026-11-04-2118039406674076081.md) · https://x.com/irsdl/status/2118039406674076081
- 2026-11-03 — 371 articles and counting in 2026! 🚀 — [`posts/irsdl/2026-11-03-2117689463291977773.md`](../posts/irsdl/2026-11-03-2117689463291977773.md) · https://x.com/irsdl/status/2117689463291977773
- 2026-10-30 — Thanks to @vladko312 ,  is a bit safer when displaying diagrams in mermaid now — [`posts/irsdl/2026-10-30-2116300986364932605.md`](../posts/irsdl/2026-10-30-2116300986364932605.md) · https://x.com/irsdl/status/2116300986364932605
- 2026-11-03 — I wonder why they needed to be threatened in the first place. What if the reporter wasn't well known? — [`posts/irsdl/2026-11-03-2117699957906182287.md`](../posts/irsdl/2026-11-03-2117699957906182287.md) · https://x.com/irsdl/status/2117699957906182287
- 2026-10-31 — Trick or treat? 🎃 — [`posts/irsdl/2026-10-31-2116576520852713576.md`](../posts/irsdl/2026-10-31-2116576520852713576.md) · https://x.com/irsdl/status/2116576520852713576

## Writeups saved (full text)

- [`writeups/irsdl/irsdl-nemesiis-cve-2026-142748-defender-notes-gist-2026-12-16.md`](../writeups/irsdl/irsdl-nemesiis-cve-2026-142748-defender-notes-gist-2026-12-16.md)
- [`writeups/irsdl/irsdl-cve-2026-105519-iis-dotnet-analysis-gist-2026-12-15.md`](../writeups/irsdl/irsdl-cve-2026-105519-iis-dotnet-analysis-gist-2026-12-15.md)
- None fetched in this pass.

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 3 finding(s). Full verbatim posts under `posts/irsdl/`._

- **CVE-2025-30406 ViewState RCE — fixed validation key across Shodan targets** (`deserialization`)
  - post: https://x.com/irsdl/status/1911393741832679646
  - local: `posts/irsdl/ARCHIVE.md`, `data/x_posts.jsonl`
- **CVE-2020-0618 SSRS deserialization RCE — empty viewstate parameter required** (`deserialization`)
  - post: https://x.com/irsdl/status/1228280144143540224
  - local: `posts/irsdl/ARCHIVE.md`, `data/x_posts.jsonl`
- **SharePoint Workflow protection bypass → RCE (2018)** (`deserialization`)
  - post: https://x.com/irsdl/status/1685783702440173568
  - local: `posts/irsdl/ARCHIVE.md`, `data/x_posts.jsonl`

### Update 2026-11-18

- **Java4Shell (CVE-2026-114938) workaround + check commands** — https://x.com/irsdl/status/2122815224939982932 — [`posts/irsdl/2026-11-17-2122815224939982932.md`](../posts/irsdl/2026-11-17-2122815224939982932.md). Bug class: JIT-intrinsic memory corruption (AVX-512 Base64). Root cause/how found: Calif disclosure; see full writeups in [`writeups/irsdl/`](../writeups/irsdl/) (Calif, OpenJDK PR 32781, Datadog, VulnCheck, Red Hat, Sysdig, Tenable, Berkeley ISO, BleepingComputer). Takeaway: Base64 in Basic auth is a pre-auth entry point for Java servers (his reply 2122848682592641117).


### Update 2026-11-21

- **Sharpener 4.94 (Burp compatibility fix)** — https://x.com/irsdl/status/2123881918378770753 — [`posts/irsdl/2026-11-20-2123881918378770753.md`](../posts/irsdl/2026-11-20-2123881918378770753.md), release notes [`writeups/irsdl/burpsuite-sharpenerex-release-4.94.md`](../writeups/irsdl/burpsuite-sharpenerex-release-4.94.md).

## 2026-11-23 — .NET Framework bugs go unreported to Microsoft
- Researchers stopped sending MS .NET Framework security holes: no bounty, triage ignores them. Expect unfixed framework primitives in third-party .NET products on bounty scopes.
- **Local:** [posts/irsdl/2026-11-23-2124825177221374226.md](../posts/irsdl/2026-11-23-2124825177221374226.md)

## 2026-12-10 run additions

### NemesIIS analysis + mitigations (debug/targetFramework) + IIS short-name / cookieless / machine keys
- Threads: [`posts/irsdl/2026-12-09-2130458533615513915.md`](../posts/irsdl/2026-12-09-2130458533615513915.md), [`posts/irsdl/2026-12-09-2130605104302547389.md`](../posts/irsdl/2026-12-09-2130605104302547389.md), [`posts/irsdl/2026-12-09-2130591108094656856.md`](../posts/irsdl/2026-12-09-2130591108094656856.md)
- Tools/writeups: iis-shortname-scanner, YSoNet v2026.12.1, machine-keys post, iis2bleed — under `writeups/irsdl/`


## 2026-12-11 run additions

### CVE-2026-105519 (IIS OOB, exploited, KEV) + NemesIIS detection/short-name notes
- Second IIS bug found by Microsoft while investigating NemesIIS; requires Forms auth + config-based access restrictions (CVSS 8.1). irsdl bets on cookieless again; notes 142748 patch removed the UTF-8 chars reaching the VB file, so 105519 is different.
- NemesIIS: long PoC paths can be shortened with 8.3 names; Request Filtering should OR triple-dot and the UTF-8 chars; short-name enum still works with `OPTIONS` (HTTP.sys). IIS2bleed race hard to win in a default lab.
- Posts: [`2131111828361195855`](../posts/irsdl/2026-12-10-2131111828361195855.md), [`2131130057817297324`](../posts/irsdl/2026-12-10-2131130057817297324.md), [`2131080635347615829`](../posts/irsdl/2026-12-10-2131080635347615829.md), [`2131132131346960492`](../posts/irsdl/2026-12-10-2131132131346960492.md), [`2131110301659533409`](../posts/irsdl/2026-12-10-2131110301659533409.md), [`2131141437727121718`](../posts/irsdl/2026-12-10-2131141437727121718.md), [`2131146184140156973`](../posts/irsdl/2026-12-10-2131146184140156973.md).
- Writeups: `writeups/irsdl/msrc-oob-iis-cve-2026-105519-guidance.md`, `cert-eu-2026-024-iis-dotnet-httpsys.md`, `bleepingcomputer-iis-oob-cve-2026-105519.md`, `talos-oob-cve-2026-105519.md`, `azure-waf-cve-2026-105519-mitigations.md`, `dinosn-cve-2026-142748-nemesiis-detections.md`, plus edge-device news (`thn-*`, `csn-apache-httpd-14-flaws.md`). Failed: Citrix CTX697390 KB (JS-only, no text), Reddit r/Citrix thread (HTTP 403).

## 2026-12-12 run additions

- IIS CVE-2026-105519 / ASP.NET CVE-2026-142748 aftermath: Microsoft compromise guidance incl. machine-key rotation ([post](../posts/irsdl/2026-12-11-2131520591517913104.md)); attackers may patch boxes themselves after stealing keys/backdooring ([post](../posts/irsdl/2026-12-11-2131530007734551033.md)); reboot-free patching argument ([post](../posts/irsdl/2026-12-12-2131546187434262983.md)). Harness: post-patch, test for leaked/static machineKey (ViewState) and backdoors.

## 2026-12-17 run additions

- **BaaRai ARTEX CVE-2026-151911** (agentic offensive framework, indirect prompt injection → commands in panel container, cross-engagement transcript read) — [post](../posts/irsdl/2026-12-16-2133245178093699433.md).
- **NemesIIS hotpatch** (attackers flip `_useLegacyPathHandling` via reflection to lock others out) → irsdl: "bypass it using `..%20` instead of `...`" — [post](../posts/irsdl/2026-12-16-2133268256085725302.md).
- **Cisco ASA/FTD SSL VPN auth bypass chain (CVE-2026-131525/6/7/9, exploited ITW)** — stale auth handle after rejected password; [post](../posts/irsdl/2026-12-16-2133276464225333653.md), [reply](../posts/irsdl/2026-12-16-2133279116312854824.md); writeups [Cisco advisory](../writeups/irsdl/cisco-sa-asaftd-authbypass-h79qD82x-2026-12-16.md), [THN](../writeups/irsdl/thehackernews-cisco-asa-ftd-actively-exploited-cvss10-2026-12-16.md). Patch-process opinion: [post](../posts/irsdl/2026-12-16-2133277702224502840.md).

## 2026-12-18 run additions

- Reply to @tmrwisunpatched "NemesIIS had an off switch" (sanitization from Microsoft's patch disabled under a specific configuration, restoring the original RCE path; reported, High with preconditions): Microsoft normally does not patch things you can toggle in web.config. [post](../posts/irsdl/2026-12-17-2133613441910702147.md)
- Local model testing with Strata (speed, accuracy, cyber refusal); quantized models refused at some point in his exploit tests. [post](../posts/irsdl/2026-12-17-2133662908211241295.md)


## 2026-12-19 run additions

- **IIS/.NET ..%20 path bypass follow-up:** depends on legacy path handling (_useLegacyPathHandling, targetFramework ≤4.6.2); works only if something downstream decodes/trims trailing spaces after the check. [post](../posts/irsdl/2026-12-18-2133879238679777775.md).
- Poisoned/abliterated open models supply-chain note: [post](../posts/irsdl/2026-12-18-2133869375392563231.md). Other replies non-technical.
