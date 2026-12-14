# How a Routine Security Review Turned Into a Full Supply Chain Risk Discovery

- **Source URL:** https://medium.com/@mothersamantha/how-a-routine-security-review-turned-into-a-full-supply-chain-risk-discovery-02cac53fe174?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260327213437/https://medium.com/@mothersamantha/how-a-routine-security-review-turned-into-a-full-supply-chain-risk-discovery-02cac53fe174
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13339 (id 13339)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How a Routine Security Review Turned Into a Full Supply Chain Risk Discovery

I spend a lot of time looking at how real applications behave in the browser. Recently, during a routine review of a retail platform, I ran into a pattern that reminded me why supply chain security is never a theoretical topic.

The site relied heavily on third party scripts. This is normal for modern ecommerce, but what caught my attention was the lack of browser level protections. There was no SRI (Subresource Integrity) on external scripts and no CSP (Content Security Policy) to limit where scripts could load from. This meant the browser was willing to execute anything those external origins served.

At first glance, this looks like a best practice issue. Missing SRI. Missing CSP. Something that often gets dismissed as low impact. But the real story started when I looked at the session handling.

The authenticated pages exposed several session cookies to JavaScript. They were readable through document.cookie, which confirmed that the HttpOnly flag was not set. These cookies were also the only thing the backend API used to authenticate requests. When the cookies were included, the API returned user specific data. When they were omitted, the API rejected the request.

This created a very simple chain. Third party scripts already executed inside authenticated pages. Those scripts had access to document.cookie. The cookies authenticated directly to the API. No extra vulnerability was needed. No user interaction was required. The browser was doing exactly what it was told to do.

What made this interesting was not any single issue. It was the way the pieces interacted. Supply chain exposure. Session handling. API trust boundaries. Browser execution context. Each one on its own might look harmless. Together, they formed a complete account takeover path.

I documented the behavior carefully. I reproduced the API responses. I validated the cookie behavior. I confirmed that the chain required no hypothetical conditions. Everything happened inside a normal user session.

This experience reinforced something I have learned repeatedly in security work. The browser is an ecosystem. You cannot evaluate risks in isolation. You have to look at how the moving parts interact. You have to understand the trust boundaries the application creates, intentionally or not.

It also reminded me that clear communication matters. When a chain involves multiple components, it is easy for reviewers to focus on one piece and miss the combined impact. My job is not only to find the issue, but to explain it in a way that makes the risk visible.

This was one of those cases that sharpened my thinking and strengthened my reporting process. It pushed me to articulate the chain more clearly, to anticipate misunderstandings, and to present evidence in a way that stands on its own.

I am sharing this story because supply chain security is not abstract. It is not something that only matters when a vendor is compromised. It is something that lives inside every browser session, every time a user loads a page that pulls code from multiple origins. The trust model is real, and the consequences are real.

This case helped me grow as a researcher, and it reminded me why I care so much about clarity, evidence, and the browser security model. It is the kind of work that keeps me curious and keeps me improving.
