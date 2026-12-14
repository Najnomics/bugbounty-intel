# SharePoint and OneDrive as Exfil Channels

- **Source URL:** https://medium.com/@paritoshblogs/sharepoint-and-onedrive-as-exfil-channels-5df52352eb02?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260514063809/https://medium.com/@paritoshblogs/sharepoint-and-onedrive-as-exfil-channels-5df52352eb02
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13562 (id 13562)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# SharePoint and OneDrive as Exfil Channels

## Data exfiltration doesn’t always look like a hacker sending files to a sketchy IP in Eastern Europe. Modern attackers increasingly exfiltrate data through the same cloud services your organization already trusts and whitelists — Microsoft SharePoint and OneDrive.

From a network monitoring perspective, traffic to `*.sharepoint.com` and `onedrive.live.com` looks completely normal. It's HTTPS, it's authenticated, it's expected. Security tools that would flag a connection to an unknown IP won't blink at a Microsoft 365 upload. That's exactly why these platforms have become a preferred exfiltration channel for both nation-state actors and commodity threat groups.

This article breaks down the mechanics of how SharePoint and OneDrive are abused for exfiltration, the techniques used in the wild, and what detection looks like.

## Why Microsoft Cloud Services Are Ideal for Exfil

Before getting into technique, it’s worth understanding why these platforms specifically are attractive to attackers.

**Trusted by default** — most enterprise firewalls and proxies whitelist `*.sharepoint.com`, `*.onedrive.com`, and associated Microsoft CDN domains. Blocking them would break core business workflows. Attackers know this.
