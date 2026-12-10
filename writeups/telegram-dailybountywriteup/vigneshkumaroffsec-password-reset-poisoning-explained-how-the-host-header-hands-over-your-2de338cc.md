# Password Reset Poisoning Explained

- **Source URL:** https://medium.com/@vigneshkumaroffsec/password-reset-poisoning-explained-how-the-host-header-hands-over-your-account-403f542c7f77?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@vigneshkumaroffsec
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15009 (id 15009)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*An attacker never touches your account. They ask the site to reset your password, change one header, and the site mails you a reset link that points at their server. Here’s how Host header password reset poisoning works, how to test it, and how to shut it down. Authorized testing only.*

By Vignesh Kumar | Security Researcher

Password reset is the one flow every app has and almost nobody hardens. It takes an email address you don’t own, generates a secret token, and emails a link. The whole thing rests on one assumption: that the link in the email points at the real site.

**Password reset poisoning** breaks that assumption with a single changed header. The site itself sends the victim a genuine reset email, with a valid token, on a link that leads to the attacker. First documented by James Kettle in 2013, it’s still a live finding in bug bounty today. This guide covers how it works, the variants, how to test it, and the fix, all for systems **you own or are explicitly authorized to test.**

### How a normal reset works

1. You submit your username or email.
2. The server confirms the account exists and generates a **temporary, unique, high-entropy token** tied to your account.
3. It emails you a link like [https://normal-website.com/reset?token=0a1b2c3d4e5f...](https://normal-website.com/reset?token=0a1b2c3d4e5f...)
4. You click, the server validates the token, identifies your account, you set a new password, and the token is destroyed.

The token is good security. The weak point is step 3: **how does the server decide the domain to put in that link?** Many apps build it from the Host header of the incoming request, and the Host header is attacker-controlled.

### The attack, step by step

1. The attacker knows the victim’s email (victim@example.com). They submit a password reset request **for the victim**, intercept it in a proxy, and change the Host header to a domain they control:

POST /reset-password HTTP/1.1

Host: evil-user.net

...

email=victim@example.com

1. The server looks up the victim, generates a **real, valid token for the victim’s account**, and builds the reset link using the Host value it was handed. It emails the victim:

https://evil-user.net/reset?token=\<valid token for victim>

1. The victim gets a genuine email from the real service. If they click the link, their browser sends the token to the attacker’s server. The attacker just reads it from their access logs.
2. The attacker opens the **real** site’s reset page with the stolen token, sets a new password, and logs in as the victim.

Notice who did what. The attacker never saw the victim’s inbox and never touched their account. The site generated the token, the site sent the email, and the victim clicked a link from a service they trust.

### The honest part: it needs a click

This is where the clickbait version oversells it. The token lands in the victim’s inbox, not the attacker’s, so **something has to fetch the attacker’s link.** Usually that’s the victim clicking it. But it doesn’t have to be a human: PortSwigger notes the link can be “fetched in some other way, for example, by an antivirus scanner” or a link-preview bot that follows URLs in email automatically.

Attackers raise the click rate with context: a fake “we detected a login from a new device” or “your account was in a breach, reset now” message that makes the real reset email look expected. So treat it as one-click account takeover, not zero-click. That’s still critical.

### When the plain Host swap gets blocked

Real apps often validate the Host header or sit behind a proxy that rewrites it. These are the variants that get past that. Test them only against a target you're authorized to assess.

- **X-Forwarded-Host (the common one).** Many frameworks trust X-Forwarded-Host over Host when it's present, and proxies add it by default. Leave Host correct and inject the override:

Host: vulnerable-website.com

X-Forwarded-Host: evil-user.net

- **Other override headers.** If X-Forwarded-Host is filtered, try X-Host, X-Forwarded-Server, X-HTTP-Host-Override, and Forwarded. Burp's Param Miner ("guess headers") enumerates which ones the stack actually reads.
- **Duplicate Host headers.** Send two. The front-end and back-end may disagree on which one wins, so one routes the request and the other poisons the link:

Host: vulnerable-website.com

Host: evil-user.net

- **Absolute URL in the request line.** Some servers take the request-line host, others the Host header:

POST https://vulnerable-website.com/reset-password HTTP/1.1

Host: evil-user.net

- **Injected port or indented header.** Append a non-numeric port (vulnerable-website.com:evil-user.net) to slip past a validator that only checks the hostname, or indent a second Host: line with a leading space so the two systems parse it differently.
- **Dangling markup, when you can’t move the link.** Even if the link domain is locked down, if the Host value gets reflected into the email body you may be able to inject HTML. Email clients don't run JavaScript, but a **dangling markup** payload (an unclosed img tag that swallows the rest of the email into a URL) can still exfiltrate the token.

### How to test it

1. **Find the reset flow** and capture the reset request in your proxy.
2. **Swap the Host.** Change Host to a domain or collaborator endpoint you control (Burp Collaborator, interactsh). Send the request.
3. **Watch where the token goes.** Trigger the reset for a test account you own, then check: does the email link point at your domain? Does your collaborator log a hit when the link is opened? A logged token is proof.
4. **If it’s filtered, work the variants** above, one at a time: X-Forwarded-Host first, then the other override headers, then duplicate Host, absolute URL, and port tricks.
5. **Prove impact safely.** Show that a valid token for your own test account was delivered to your server. Don’t harvest other users’ tokens.
6. **Report it** with the exact request, the poisoned link or collaborator hit, and the account-takeover impact.

### The fix

The root cause is simple: **the server trusts the Host header to build a security-critical URL.** Stop doing that.

- **Don’t build reset links from the Host header.** Store the canonical domain in configuration and use that fixed value for every link the app generates. PortSwigger says this alone “would eliminate the threat of password reset poisoning.”
- **Prefer relative URLs** wherever a link doesn’t need to be absolute, so there’s no host to inject.
- **Whitelist allowed hosts.** Validate Host against a list of known-good domains and reject or redirect anything else (Django's ALLOWED\_HOSTS is the model).
- **Don’t honor override headers.** Strip X-Forwarded-Host and friends unless you genuinely need them, and remember proxies may add them by default.
- **Validate at the edge too.** Whitelist permitted domains at the load balancer or reverse proxy, and don’t host internal-only vhosts beside public content.

### Common mistakes to avoid

- Testing reset flows on sites you don’t own or aren’t authorized to assess.
- Trying only the raw Host swap and stopping when it's blocked, instead of working X-Forwarded-Host and the other variants.
- Assuming it’s zero-click. The victim (or an automated fetcher) still has to open the link.
- Fixing it by validating the Host string while still building the link from it. Use a configured domain instead.
- Stripping X-Forwarded-Host in the app but leaving the proxy to re-add it.

### A quick checklist

- You’re testing only reset flows you’re authorized to assess.
- The reset request is captured and the Host value is traced into the email link.
- Plain Host, X-Forwarded-Host, other override headers, duplicate Host, absolute URL, and port tricks are all tried.
- Impact is proven with a token for your own test account, not harvested from real users.
- On the fix side: reset links come from a configured domain, not the request.
- Override headers are stripped; allowed hosts are whitelisted in the app and at the proxy.

### Final thoughts

Password reset poisoning is dangerous because it turns the application into the attacker’s delivery system. The email is real, the token is real, the sender is the service the victim trusts, and the only thing wrong is the domain, which the victim will never inspect. You can’t patch this with a smarter token. You patch it by deciding, in configuration, the one domain your app is allowed to put in a reset link, and never letting an incoming header change it.

If you build or test authentication, do one thing this week: send yourself a password reset, intercept it, change the Host header, and see where the link in your inbox points. If it followed your header, so will an attacker.

### About me

I’m Vignesh Kumar, a security researcher working across application security, DevSecOps, cloud security, and vulnerability research.

I share practical findings from security assessments and responsible disclosures to help improve the security of real-world systems.

*The techniques in this article are described for defending and testing systems you own or are authorized to assess.*
