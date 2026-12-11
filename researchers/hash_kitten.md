# @hash_kitten

Searchlight Cyber / Assetnote researcher. Added 10 December 2026 after NemesIIS (CVE-2026-142748) and related Searchlight technical disclosures (with @SLCyberSec).

## Findings / public research

### NemesIIS — IIS + ASP.NET Framework pre-auth RCE (CVE-2026-142748)
- **Class:** Path-handling differential + cookieless VB path injection → pre-auth RCE
- **Root cause:** LegacyNormalizePath collapses multi-dot segments; IsSuspiciousPhysicalPath misses `...` and can be defeated with ≥260-char prefixes; `/(X(A))/` path emitted as VB literals enables code injection
- **How found:** Directed AI reverse-engineering of IIS/ASP.NET (Astra / Daybreak) per Searchlight writeup
- **Takeaways:** multi-dot + long-path probes; flag targetFramework&lt;4.6.2; check every IIS site/web.config
- **Local files:** [`writeups/SLCyberSec/nemesiis-iis-aspnet-preauth-rce-cve-2026-142748-writeup.md`](../writeups/SLCyberSec/nemesiis-iis-aspnet-preauth-rce-cve-2026-142748-writeup.md), [`posts/SLCyberSec/2026-12-08-2130371844012122620.md`](../posts/SLCyberSec/2026-12-08-2130371844012122620.md)

### Related
- WP2Shell / Searchlight IIS research lineage (context from public posts; details in SLCyber writeups)


### Own X posts (verbatim)
- [`posts/hash_kitten/2026-12-08-2130370721524351417.md`](../posts/hash_kitten/2026-12-08-2130370721524351417.md)
- [`posts/hash_kitten/2026-12-09-2130558363931205719.md`](../posts/hash_kitten/2026-12-09-2130558363931205719.md)

## 2026-12-11 backfill
- Timeline completed: 11 earlier posts (back to 2022-09) captured verbatim under [`posts/hash_kitten/`](../posts/hash_kitten/); no further technical disclosures beyond NemesIIS.
