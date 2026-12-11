# From Open Redirect to Credential Theft

- **Source URL:** https://medium.com/@sabna1961/from-open-redirect-to-credential-theft-a-login-flow-story-79f7a8de2720?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260102014722/https://medium.com/@sabna1961/from-open-redirect-to-credential-theft-a-login-flow-story-79f7a8de2720
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12195 (id 12195)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🎭 From Open Redirect to Credential Theft: A Login Flow Story

## How a harmless-looking parameter turned login into credential theft

It started with a login request.

Just a parameter quietly passing through the authentication flow

The application provides:

- Standard email/password login
- A post-login redirect mechanism
- A parameter used to send users back to where they came from after authentication

At first glance, everything worked exactly as intended.

I logged out and modified the URL:

`/sign_in?user_return_to=https://evil.com`
The result?

**The application redirected me to an external domain without validation.**No whitelist.

No restriction.

No warning.

This confirmed a **classic open redirect vulnerability**.

But the real danger wasn’t the redirect itself — it was *where it existed*.

Here’s where the issue becomes critical:

1. The attacker creates a link that looks like the real site’s login page.
2. The attacker sends this link to the victim:
[https://redacted.com/sign_in?user_return_to=https://myserver.com](https://redacted.com/sign_in?user_return_to=https%3A%2F%2Fmyserver.com)
3. The `user_return_to` parameter secretly points to a domain controlled by the attacker.

4\. The victim sees the familiar login page and enters their credentials.

5\. The page shows an “invalid password, please try again” message, prompting the victim to log in a second time.

6\. The victim enters their credentials again — both attempts are captured by the attacker.

7\. After submission, the victim is redirected to the real site and sees the home page, already authenticated.

8\. From the victim’s perspective, nothing seems wrong — the attack leaves **no visible trace**.

From the victim’s perspective:

- Login “failed once”
- Second attempt “worked”
- Nothing suspicious happened

From a security perspective:

- Credentials are compromised
- Trust is broken
- Detection is extremely difficult

So This vulnerability leads to **Credential harvesting**

*Let’s Connect*

LinkedIn: [SabNa](https://www.linkedin.com/in/mohamed-saber01/)
