# Facebook Privilege Escalation

- **Source URL:** https://masimshahzad.medium.com/facebook-privilege-escalation-8k-ads-manager-roles-074022953d97
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15056 (id 15056)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How an Analyst on a shared ad account could call the add-user endpoint and grant Admin rights.

A Facebook privilege escalation from 2015 shows a classic broken-authorization pattern: the interface hid an action, but the backend never checked whether the caller was allowed to perform it. Researcher Pouya Darabi found that a user with limited access to a Facebook ad account could give Admin rights on that account. Facebook fixed it within three days and awarded $8,000.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Privilege escalation through broken authorization on a role-management endpoint
- **CWE (analytical mapping, not source-reported):** CWE-285 (Improper Authorization), CWE-269 (Improper Privilege Management)
- **CVE:** Not reported
- **CVSS / Severity:** Not reported
- **Bounty:** $8,000

### How the Facebook Privilege Escalation Worked

Facebook ad accounts supported three roles: Admin, Advertiser, and Analyst. Through Business Manager, launched in 2014, a business could give an agency access to one of its ad accounts and deliberately limit that agency to a lower role, for example Analyst, which is meant for viewing performance rather than managing people.

The endpoint that added users to an ad account accepted the target user and the requested permission level, encoded as numeric values: 1001 for Admin, 1002 for Advertiser, and 1003 for Analyst. The backend did not properly check the permission level of the person making the request. A user who only had Analyst access could therefore send the add-user request directly and choose the Admin value, adding a user, including themselves or a collaborator, as an administrator.

In the agency scenario, this let a partner that the owner had intentionally restricted take administrative control of the ad account, overriding the role the owner had assigned.

Darabi reported the issue on 14 March 2015. Facebook acknowledged it on 17 March and confirmed the fix the same day, then awarded the $8,000 bounty on 20 March 2015. The fix stopped lower-privileged users from assigning roles they were not authorized to grant. Some parts of the original proof of concept were removed by the researcher because they contained user IDs or email addresses.

### Business Impact

Ad accounts control budgets, payment methods, audiences, and creative. An agency or contractor that can promote itself to Admin can change who has access, alter campaigns, and lock out the legitimate owner, turning a limited partnership into full control of advertising spend.

### Developer Fixes and Defense-in-Depth

Check the caller’s role on the server for every role-management action, and never let a caller grant a role higher than their own:

```
ROLE_RANK = {"analyst": 1, "advertiser": 2, "admin": 3}
def grant_role(actor, account_id, target_user, requested_role, roles, audit):
    actor_role = roles.get(account_id, actor.id)
    if actor_role != "admin":
        audit.log(actor.id, account_id, "denied", requested_role)
        raise PermissionError("Only admins can manage roles")
    if requested_role not in ROLE_RANK:
        raise ValueError("Unknown role")
    if ROLE_RANK[requested_role] > ROLE_RANK[actor_role]:
        raise PermissionError("Cannot grant a higher role than your own")
    roles.set(account_id, target_user, requested_role)
    audit.log(actor.id, account_id, "granted", requested_role)
    return "OK"
```
Enforce the same rule for API, mobile, and legacy endpoints, and alert account owners when roles change.

### Key Takeaways

1. **Hidden buttons are not access control:** If the UI hides role management from Analysts, the backend must still reject their requests.
2. **Roles are objects too:** Endpoints that assign permissions need stricter checks than ordinary data endpoints.
3. **Delegated access needs ceilings:** When owners share assets with partners, the platform must guarantee the chosen limits hold.

*Source credit: Original disclosure by Pouya Darabi, Bypass ad account roles vulnerability 2015 (Mar 15, 2015; discovered via Awesome-Bugbounty-Writeups (researcher index) and the author’s darabi.me blog). This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: another real bug bounty case. Follow @masimshahzad for daily bug bounty breakdowns.
