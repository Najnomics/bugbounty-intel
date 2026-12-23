# A $500+ Open Redirect Bounty in Under 10 Minutes

- **Source URL:** https://grahamzemel.medium.com/a-500-open-redirect-bounty-in-under-10-minutes-fbb1cce063e5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221017062609/https://grahamzemel.medium.com/a-500-open-redirect-bounty-in-under-10-minutes-fbb1cce063e5
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/492 (id 492)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# A $500+ Open Redirect Bounty in Under 10 Minutes

This post is a quick guide on how to utilize the Open Redirect bug on any sites you test, including a real-world step-by-step.

Open redirect isn’t tough to find if you know what you’re looking for. To determine if you should even try and find bugs on a site as a somewhat unexperienced cybersecurity enthusiast, take a look at my other post →

If you’re on the second step of that article, or in other words you’ve done a few tests and determined you might have an open redirect vulnerability, continue reading for my steps on exploiting it (legally).

I’ll be referring to the site as ‘redacted.com’, in accordance with certain privacy-related requests.

Surfing *redacted.com*, there was a URL like this:

*https://www.redacted.com/en_US/login&****redirect=https://redacted.com/*en_US/home.html**
The URL points to a login page upon a first glance, but taking a look at the rest you’ll see a parameter with a URL value for the redirection after login. Make note of it, as this practice can sometimes lead to vulnerabilities. In this case, it does, and it’s fairly simple to exploit.

Upon attempting to exploit the vulnerability for white-hat (the good guy) purposes, a test URL one might use could be this:

*https://www.redacted.com/en_US/login&****r*edirect=https://evil.com**
Going more into detail, we’re now modifying the URL redirect parameter in order to send a different request when the victim clicks on the link. Instead of forwarding them to the harmless and intended

*https://redacted.com/en\_US/home.html*

it now forwards them to the potentially harmful

*https://evil.com*

This is a pretty significant issue, and could lead to a lot of malicious and dangerous consequences. It’s best to address and fix this issue as soon as possible, as the longer it’s exploitable the more potential regular users have to become victims.

While it isn’t a critical P1 bug, it’s one that’s **definitely on the VRT (Vulnerability Rating Taxonomy) for some $$$**. Depending on the severity, you might earn more money if you can chain other exploits, but an open redirect is a great bug by itself. I’ve got a few scripts that can help with bug hunting on my Github, feel free to check them out →

If you learned something new or want to see more posts like this, check out [**The Gray Area**](https://medium.com/the-gray-area). Give a few claps to let me know I should post similar content, and check out [**grahamzemel.xyz**](https://grahamzemel.xyz) for more information on who I am as a writer and developer. Thanks!
