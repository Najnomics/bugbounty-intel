# thn-critical-fortinet-flaw

- **Source URL:** https://thehackernews.com/2026/12/critical-fortinet-flaw-allowing.html
- **Fetched:** 2026-12-11
- **Researcher:** irsdl
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

A critical vulnerability impacting Fortinet FortiManager and FortiAnalyzer has come under active exploitation in the wild, the company has disclosed.

Tracked as **CVE-2026-147577** (CVSS score: 9.6), the flaw refers to a case of authentication bypass in the administrative interface.

"An improper authentication \[CWE-287\] vulnerability in FortiManager and FortiAnalyzer may allow an unauthenticated attacker to execute unauthorized code or commands via crafted HTTP or HTTPS requests," Fortinet [said](https://fortiguard.fortinet.com/psirt/FG-IR-26-290).

Fortinet said the vulnerability has been exploited in the wild, with the attacks originating from the following IP addresses -

- 166.88.100\[.\]226
- 13.193.195\[.\]208
- 96.126.191\[.\]254
- 107.149.105\[.\]246

An indicator of compromise associated with the activity is the presence of a file named "/tmp/a\_auth\_keys.bak," which Fortinet said can be checked by running the command: "diagnose system filesystem list tmp"

The shortcoming affects the following versions -

- FortiAnalyzer 8.0.1 through 8.0.2 (Upgrade to 8.0.3 or above)
- FortiAnalyzer 7.6.8 (Upgrade to 7.6.9 or above)
- FortiAnalyzer Cloud 8.0.1 through 8.0.2 (Upgrade to 8.0.3 or above)
- FortiAnalyzer Cloud 7.6.8 (Upgrade to 7.6.9 or above)
- FortiManager 8.0.1 through 8.0.2 (Upgrade to 8.0.3 or above)
- FortiManager 7.6.8 (Upgrade to 7.6.9 or above)
- FortiManager Cloud 8.0.1 through 8.0.2 (Upgrade to 8.0.3 or above)
- FortiManager Cloud 7.6.8 (Upgrade to 7.6.9 or above)

As workarounds, Fortinet is recommending one of the following actions -

- For FortiManager, add local-in policies to allowlist the IP addresses of administrators that are allowed to connect
- Set trusted hosts setting for ALL administrators to restrict access to a set of IP addresses
- Disable HTTP or HTTPS interface

The development has prompted the U.S. Cybersecurity and Infrastructure Security Agency (CISA) to add the flaw to its Known Exploited Vulnerabilities ([KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)) catalog, mandating that federal agencies apply the patches by December 13, 2026.

Besides CVE-2026-147577, Fortinet has also shipped updates for another critical vulnerability in FortiManager, FortiAnalyzer, FortiManager Cloud, and FortiAnalyzer Cloud ([CVE-2026-149137](https://fortiguard.fortinet.com/psirt/FG-IR-26-295), CVSS score: 9.8) that could allow an unauthenticated attacker to execute arbitrary code or commands via specially crafted packets.

Another vulnerability of note is [CVE-2026-142383](https://fortiguard.fortinet.com/psirt/FG-IR-26-280) (CVSS score: 9.8), a path traversal flaw in the GUI component of FortiWeb that could allow a remote unauthenticated attacker to bypass authentication and execute any requests as an administrator.

[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ),
