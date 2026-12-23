# Shopify Store Takeover

- **Source URL:** https://masimshahzad.medium.com/shopify-store-takeover-15k-email-race-condition-046f5295d44a
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15057 (id 15057)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a race between changing and confirming a partner email unlocked collaborator access to stores, and why the first fix was not the last.

A Shopify store takeover reported on Christmas Eve 2017 shows how a timing flaw in email verification can become access to someone else’s business. Researcher cache-money (Tanner) found a Shopify Partner could confirm an email address they did not own. If a store had a staff account on that address, the account was converted into a collaborator account and added to the Partner’s dashboard without merchant action. Shopify rated the issue critical and paid $15,250.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Time-of-check to time-of-use (TOCTOU) race condition in email change and verification, leading to store takeover
- **CWE (analytical mapping, not source-reported):** CWE-367 (TOCTOU Race Condition), CWE-287 (Improper Authentication)
- **CVE:** Not reported
- **CVSS / Severity:** Critical (10.0), as recorded on the HackerOne report
- **Bounty:** $15,250 ($15,000 plus a $250 bonus for helping verify the fix), paid 2 February 2018

### How the Shopify Store Takeover Worked

Through the Partners Dashboard, agencies and developers manage stores. As Shopify explained in an earlier report, a partner who already had a valid user account on a store could have their collaborator request accepted automatically, with that user account converted into a collaborator account. The design assumed the partner had proved ownership of the matching email.

That proof was the weak point: cache-money found that the confirmation step did not reliably tie a confirmation link to the email address it was issued for. By starting a confirmation for an address they controlled and, at nearly the same moment, changing the partner email to a store employee’s address, they could end up with the employee’s address marked as confirmed. The email change took roughly one to two and a half seconds, leaving a window for overlap; the researcher blamed missing database transaction handling.

With the employee’s email confirmed, adding the store as a managed store triggered the conversion and granted collaborator access.

Shopify shipped a temporary fix within 12 hours that disabled automatic conversion, then on 5 January 2018 required administrator approval for every collaborator request. The race still worked, though it took more than 30 tries. A further change on 9 January targeted the race itself, and by 11 January the researcher could not reproduce it after 100 trials. Shopify’s summary says it fixed the issue by locking the database record during email changes and verification.

### Business Impact

Collaborator access to a store puts merchant operations and customer data at risk. The case also shows that automatic approval based on a matching email inherits every weakness of the email verification behind it.

### Developer Fixes and Defense-in-Depth

Bind every confirmation token to the exact address it was issued for, and make change and confirm operations atomic:

def confirm\_email(partner\_id, token, db, audit):

with db.transaction():

partner = db.lock\_partner(partner\_id) # row lock held until commit

pending = db.find\_pending\_change(token)

if pending is None or pending.partner\_id != partner\_id:

audit.append((partner\_id, "confirm\_rejected", "unknown token"))

return "rejected"

if pending.email != partner.pending\_email or pending.used:

audit.append((partner\_id, "confirm\_rejected", "email changed"))

return "rejected"

pending.used = True

partner.email = pending.email

partner.confirmed = True

audit.append((partner\_id, "confirm\_ok", pending.email))

return "confirmed"

Invalidate outstanding confirmation links whenever the email changes, and require merchant approval before granting collaborator access.

### Key Takeaways

1. **Verification must be bound to its subject:** A confirmation link should only ever confirm the address it was sent to.
2. **Race conditions need atomic operations:** Locking or transactional updates close windows that timing-dependent checks leave open.
3. **Mitigations are not fixes:** Disabling auto-conversion reduced impact, but the race survived until the verification logic itself changed.

*Source credit: Original disclosure by cache-money (Tanner), HackerOne report #300305, “Ability to bypass partner email confirmation to take over any store given an employee email” (reported Dec 24, 2017; disclosed Feb 7, 2018). Awesome-Bugbounty-Writeups was used as a discovery index for related research. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Uber account takeover through a $10,000 password reset token leak. Follow @masimshahzad for daily bug bounty breakdowns.
