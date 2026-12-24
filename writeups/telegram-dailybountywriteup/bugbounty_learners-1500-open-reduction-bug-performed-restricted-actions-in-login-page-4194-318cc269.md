# 1500$ Open Reduction Bug

- **Source URL:** https://medium.com/@bugbounty_learners/1500-open-reduction-bug-performed-restricted-actions-in-login-page-4194359c1fc2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261210120634/https://medium.com/@bugbounty_learners/1500-open-reduction-bug-performed-restricted-actions-in-login-page-4194359c1fc2
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7851 (id 7851)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 1500$ Open Redirection Bug: Performed Restricted Actions in login page

Recently,i found an interesting bug during my testing that allows the Open Redirection on login & Signup page. This issue without proper authorization in an Private HackerOne Program.

The Bug

Now that the deadline to fix this vulnerability has passed, I’ve decided to publish this blog post that covers a web vulnerability I’ve found in the login mechanism of a particular company.

Everything started when I had a look at a more complex part of a public web application of this vendor. The web application that gives out a link to the user that can be used to open up the same user **state** again at a later point. I’ve then opened this link from a private tab and examined the web requests in the Burp proxy.

## Steps To Reproduce:-

1\. One link looked particularly interesting, since it contains a **redirect\_uri** parameter:

```
https://account.private.com/en/login?next=/openid/authorize?client_id=&redirect_uri=https://billing.private.com/internal/auth/oidc_callback&response_type=code&scope=openid+email+profile+social_profiles&state=[Base64]
```
Parameters like that are often prone to open redirect vulnerabilities that allow attackers to redirect users to another site after they click on a prepared and allegedly trustworthy link. Some web applications don’t check whether this particular parameter has been manipulated and blindly redirect users to the…
