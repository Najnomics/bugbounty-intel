# Facebook Authorization Bug

- **Source URL:** https://masimshahzad.medium.com/facebook-authorization-bug-30k-invisible-page-posts-543dedfa8d57
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15056 (id 15056)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a missing permission check on Creative Hub’s share page let anyone create an unlisted post on any Facebook Page.

A Facebook authorization bug from 2020 shows how a feature can enforce permissions in its main flow and forget them in a side door. Researcher Pouya Darabi found that Creative Hub, Facebook’s tool for building ad mockups, could be made to create an invisible (unlisted) post on an arbitrary Page by someone with no role on that Page. Facebook paid a $30,000 bounty.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Missing authorization / broken access control on preview-post generation, plus a bypass of the initial fix
- **CWE (analytical mapping, not source-reported):** CWE-862 (Missing Authorization), CWE-639 (Authorization Bypass Through User-Controlled Key)
- **CVE:** Not reported
- **CVSS / Severity:** Not reported
- **Bounty:** $30,000

### How the Facebook Authorization Bug Worked

Creative Hub let advertisers design ad mockups and collaborate on them. To preview a mockup, Facebook generated an invisible post on the selected Page. Invisible posts do not appear on the Page timeline, but they have their own ID and direct URL, and they can be shared through that link.

When saving a mockup, the request carried a page\_id. Swapping it for another Page's ID was accepted without an error. The normal preview flow still checked that the user held an advertiser role on the selected Page, so the changed ID alone was not enough.

The gap was in Creative Hub’s newer sharing feature. Clicking Share returned a shareable preview link, and the preview post generated from that share page skipped the Page permission check. Changing page\_id before saving, then opening the shareable link, produced an unlisted post attached to the target Page. The resulting post ID was exposed through the ad-preview endpoints.

Facebook fixed the issue on 11 November 2020, five days after the report. The next day Darabi reported a bypass: the “Send to Mobile” action regenerated the preview and sent a notification to the user’s phone, and that path did not check Page permissions either. The bypass was fixed on 20 November 2020, and the bounty was awarded on 16 December 2020.

### Business Impact

Unlisted posts published under a brand’s Page can be shared by direct link and look like they come from the brand itself, which opens the door to impersonation, scams, and reputational damage. Because they stay off the timeline, Page admins may not notice them quickly.

### Developer Fixes and Defense-in-Depth

Put authorization in one server-side function and call it from every path that can create or regenerate the protected object:

def can\_preview\_for\_page(user, page\_id, roles):

role = roles.get(page\_id, user.id)

return role in ("advertiser", "admin")

def generate\_preview\_post(user, mockup, entry\_point, roles, posts):

# entry\_point: "preview", "share", or "send\_to\_mobile"

if entry\_point not in ("preview", "share", "send\_to\_mobile"):

raise ValueError("Unknown entry point")

if not can\_preview\_for\_page(user, mockup.page\_id, roles):

raise PermissionError("No advertiser role on this Page")

return posts.create\_unlisted(mockup.page\_id, mockup.content, created\_by=user.id)

Treat identifiers such as page\_id as untrusted input, re-check ownership when a stored object is reused, and add regression tests for every entry point, including share links, notifications, and mobile flows.

### Key Takeaways

1. **Authorize every entry point:** A check in the main preview flow does not protect share links or notification actions that reach the same logic.
2. **Verify fixes across workflows:** Retest sibling features after a patch; the first fix here was bypassed within a day.
3. **Unlisted is not harmless:** Content hidden from a timeline can still be shared and attributed to the owner.

*Source credit: Original disclosure by Pouya Darabi, Create post on any Facebook page (Jan 8, 2021; discovered via Awesome-Bugbounty-Writeups (researcher index) and the author’s darabi.me blog). This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Facebook privilege escalation in Ads Manager that turned an Analyst into an Admin for $8,000. Follow @masimshahzad for daily bug bounty breakdowns.
