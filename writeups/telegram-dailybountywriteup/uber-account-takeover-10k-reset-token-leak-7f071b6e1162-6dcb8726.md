# Uber Account Takeover

- **Source URL:** https://masimshahzad.medium.com/uber-account-takeover-10k-reset-token-leak-7f071b6e1162
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15057 (id 15057)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a password reset response that carried the reset token let anyone with a user’s email take over the account.

An Uber account takeover disclosed in 2017 came down to one design mistake: the server answered a password reset request with the secret that was supposed to arrive only by email. Researcher procode701 reported that, with nothing more than the email address of a valid Uber account, it was possible to start a password reset and immediately receive that account’s reset token in the HTTP response. Uber rated the issue critical and paid a $10,000 bounty.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Account takeover through a password reset token exposed in the reset response (improper authentication)
- **CWE (analytical mapping, not source-reported):** CWE-640 (Weak Password Recovery Mechanism for Forgotten Password), CWE-200 (Exposure of Sensitive Information)
- **CVE:** Not reported
- **CVSS / Severity:** Critical (9–10 range), as recorded on the HackerOne report
- **Bounty:** $10,000

### How the Uber Account Takeover Worked

Password reset by email rests on one assumption: only the owner of the inbox can see the reset link or token. The application generates a secret, sends it to the address on file, and accepts a new password only from someone who presents that secret.

In this case the secret did not stay in the inbox. According to Uber’s summary of the report, the reset token was exposed in the response of the password reset HTTP request. Anyone who knew a valid account’s email address could initiate the reset and read the token straight from the reply, then use it to complete the reset and take over the account. No phishing, no mailbox access, and no interaction from the victim were needed.

The disclosed report is short and does not include requests, endpoints, or parameter names, so this breakdown stays at the level of the flow. What it does establish is the trust failure: a value meant for a separate channel was returned to the requester.

The timeline was quick. The report was submitted on 2 October 2016, triaged on 4 October, and resolved on 6 October. Uber awarded the $10,000 bounty on 17 October 2016, and the report was disclosed on 17 May 2017.

### Business Impact

Account takeover on a ride-hailing platform puts trip history, saved payment methods, and personal details at risk, and it scales to any account whose email address is known. Reset flows are attractive targets because they are unauthenticated by design and reachable by anyone.

### Developer Fixes and Defense-in-Depth

Keep recovery secrets out of responses, store only their hashes, and give every response the same shape whether or not the account exists:

```
GENERIC_REPLY = {"message": "If an account exists, a reset link has been sent."}
def request_password_reset(email, db, mailer, audit):
    user = db.find_user_by_email(email)
    if user is None:
        audit.append(("reset_requested", "unknown"))
        return dict(GENERIC_REPLY)
    token = new_reset_token()
    db.store_reset_token(user.id, hash_token(token), ttl_minutes=30, single_use=True)
    mailer.send_reset_link(user.email, token)
    audit.append(("reset_requested", user.id))
    return dict(GENERIC_REPLY)  # token never leaves the out-of-band channel
```
Also expire tokens quickly, invalidate them after use and after a password change, rate-limit reset requests per account and per source, and add response checks to tests so tokens and other secrets cannot reappear in API output.

### Key Takeaways

1. **Out-of-band means out-of-band:** A reset token delivered by email must never be echoed in the HTTP response that triggered it.
2. **Review responses, not just inputs:** Security reviews should inspect what APIs return, including debug fields and serialized objects.
3. **Knowing an email is not authentication:** Any flow that treats an email address as sufficient proof of ownership needs a second, private channel.

*Source credit: Original disclosure by procode701, HackerOne report #173551, “password reset token leaking allowed for ATO of an Uber account” (reported Oct 2, 2016; disclosed May 17, 2017). Awesome-Bugbounty-Writeups was used as a discovery index for related research. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: another real bug bounty case. Follow @masimshahzad for daily bug bounty breakdowns.
