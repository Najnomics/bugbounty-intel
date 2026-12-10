# Entra ID Actor Token Flaw

- **Source URL:** https://masimshahzad.medium.com/entra-id-actor-token-flaw-global-admin-in-any-tenant-80ce88a09594
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Dirk-jan Mollema found undocumented Microsoft tokens that, through one validation bug, could impersonate anyone in any Entra ID tenant

*AI-assisted: drafted with AI help from public sources, then reviewed and edited. This is an analytical case study of a public disclosure, not my own discovery.*

A token requested in a researcher’s own lab tenant could impersonate any user, Global Admins included, in other organisations’ Microsoft clouds, with no logs in the victim tenant and no Conditional Access in the way. That is the Entra ID actor token flaw, CVE-2025–55241, found by Dirk-jan Mollema and rated CVSS 10.0 by Microsoft.

***Disclaimer:*** *Educational and defensive use only. Mollema reported it on 14 July 2025, Microsoft fixed it globally by 17 July, and the write-up followed on 17 September 2025. Microsoft says its telemetry showed no abuse. Token formats and exploitation steps are deliberately left out.*

### Vulnerability Overview

- **Type:** Cross-tenant authentication bypass: the legacy Azure AD Graph API accepted impersonation tokens without checking the originating tenant
- **CWE:** CWE-287 (Improper Authentication), as listed by Microsoft in the CVE record
- **CVE / CVSS:** CVE-2025–55241; CVSS 3.1 base 10.0 (Microsoft), 9.8 (NVD)
- **Bounty:** Not reported

### How the Entra ID Actor Token Attack Worked (high level)

Microsoft services such as Exchange Online use “Actor tokens” for service-to-service calls on behalf of users. They are issued by a legacy service and, per Mollema, were undocumented. A service holding one wraps it in an unsigned impersonation token naming the user to act as, and the receiving API trusts that.

That design already worried him. Issuing Actor tokens left no logs, they lasted 24 hours with no revocation, and they skipped Conditional Access entirely.

The fatal bug was in the old Azure AD Graph API. While testing variants, Mollema changed the tenant in the impersonation token to a different tenant. Instead of rejecting the mismatch, the API accepted the token and looked up the user in the target tenant.

The only other input needed was a user’s internal identifier in that tenant. He showed those could be found or guessed in several ways, including through guest accounts in partner tenants. That made a chained, tenant-to-tenant spread plausible. He tested only in his own tenants.

### Business Impact

Read access to directory data, including users, groups, policies, app permissions and BitLocker keys synced to Entra ID, without a trace in the victim tenant. Impersonating a Global Admin meant full tenant control, reaching Microsoft 365 and Azure. Writes would usually create audit logs, though they would look like a legitimate admin.

### Defending Against Entra ID Actor Token Abuse (my own analysis)

**1. Bind every token to one tenant and check it at the resource.** The tenant in the outer token, the inner token and the target data must all match.

**2. Sign delegation, log issuance, allow revocation.** An unsigned wrapper around a powerful credential is a bearer key to everything.

**3. Retire legacy APIs.** For tenants, the practical move is removing dependencies on Azure AD Graph and hunting with Mollema’s published audit-log query.

\# Pseudocode: resource-side check for delegated (actor) impersonation

def accept\_impersonation(outer, now):

actor = verify\_signature(outer\["actor\_token"\]) # actor token must be validly signed

if not verify\_signature(outer, key=actor.service\_key):

return deny("unsigned wrapper") # wrapper signed by the acting service

t\_actor, t\_outer = actor\["tenant"\], outer\["tenant"\]

if t\_actor != t\_outer:

return deny("cross-tenant") # the CVE-2025-55241 class of bug

if not actor.get("trusted\_for\_delegation") or now > outer\["exp"\]:

return deny("not delegable or expired")

user = directory.find(tenant=t\_outer, user\_id=outer\["user\_id"\])

if user is None:

return deny("unknown user")

audit.log(tenant=t\_outer, actor=actor\["app"\], impersonated=user.id) # victim-side log

return user

# Test: actor from tenant A + wrapper naming tenant B -> denied; same-tenant valid pair -> accepted and logged

### Key Takeaways

- One missing tenant comparison turned a convenience token into a global key.
- Logs and Conditional Access cannot protect paths that bypass them by design.
- Legacy APIs keep legacy trust assumptions; plan their retirement.

### Credit & Sources

Research by **Dirk-jan Mollema** (Outsider Security). Primary source: [One Token to rule them all — obtaining Global Admin in every Entra ID tenant via Actor tokens](https://dirkjanm.io/obtaining-global-admin-in-every-entra-id-tenant-with-actor-tokens/), 17 September 2025. Supporting: [NVD entry for CVE-2025–55241](https://nvd.nist.gov/vuln/detail/CVE-2025-55241). Facts come from those pages; analysis and code are original.

Next breakdown: another real-world bug bounty case study with the fix that would have stopped it. Follow @masimshahzad for daily bug bounty breakdowns.
