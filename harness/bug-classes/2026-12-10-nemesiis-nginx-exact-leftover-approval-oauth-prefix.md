# 2026-12-10 harness additions — NemesIIS, Nginx exact-match, leftover-approval, OAuth prefix, prompt-inject

## NemesIIS (CVE-2026-142748) — IIS/ASP.NET pre-auth RCE
- **Check:** for every IIS/.NET target, probe multi-dot traversals with ≥260-char valid prefix (`/AAA…AAA/.../.../Windows/...`) and cookieless `/(X(A))/` path injection; flag `targetFramework<4.6.2` or unset.
- **Signals:** `X-AspNet-Version`, Microsoft-IIS, `.aspx` stack; per-site web.config may differ.
- **Citations:** `writeups/SLCyberSec/nemesiis-iis-aspnet-preauth-rce-cve-2026-142748-writeup.md`, `posts/SLCyberSec/2026-12-08-2130371844012122620.md`, `posts/irsdl/2026-12-09-2130605104302547389.md`.

## Nginx `location =` exact-match deny bypass
- **Check:** against any exact `location = /path { deny all; }`, retry `/path;`, `/path.php/index.php`, `/path\x85`, `/path\xa0`, control chars `\x09\x0c\x1f`.
- **Fix expectation:** `location ~* ^/path` + app-level authz.
- **Citations:** `posts/0xacb/2026-12-03-2128509374763082070.md`.

## Edge semicolon path-param auth bypass
- **Check:** when edge returns 403, retry `GET /api;/…` with `--path-as-is`; compare proxy vs app.
- **Citations:** `posts/mdp_sec/2026-11-30-2127246238856696026.md`.

## Leftover router approval + output-only swap check (vault drain)
- **Check:** vault/swap functions that (a) check only output token received and (b) do not reset router approvals; model donate→fake-swap→inflate-share→redeem→pull-via-allowance.
- **Citations:** `posts/immunefi/2026-11-30-2127440777097970109.md`.

## OAuth redirect_uri prefix-only validation
- **Check:** `victim.com-x.attacker.tld`, `victim.com.attacker.tld`, `victim.com@attacker.tld` across every client_id.
- **Citations:** `posts/mdp_sec/2026-12-07-2129820702412869995.md`.

## Prompt-injecting in-scope targets
- **Check:** pin host allow-list; treat page content as data; deny exfil of system prompt / env / tool list.
- **Citations:** `posts/albinowax/2026-11-30-2127427949158670768.md`, `posts/mdp_sec/2026-11-30-2127721872682811643.md`.
