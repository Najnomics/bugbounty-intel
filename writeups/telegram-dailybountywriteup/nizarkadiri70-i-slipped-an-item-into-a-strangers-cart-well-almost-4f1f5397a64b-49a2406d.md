# I Slipped an Item Into a Stranger’s Cart(Well, Almost)

- **Source URL:** https://medium.com/@nizarkadiri70/i-slipped-an-item-into-a-strangers-cart-well-almost-4f1f5397a64b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822032643/https://medium.com/@nizarkadiri70/i-slipped-an-item-into-a-strangers-cart-well-almost-4f1f5397a64b
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9696 (id 9696)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I Slipped an Item Into a Stranger’s Cart(Well, Almost)

It started the same way most bug bounty journeys begin — with a bit of curiosity, a browser & a proxy, and way too much coffee.

I was poking around the cart functionality on *Target.com* (not the real Target, of course), testing how items were added, removed, and updated. You know the drill: burp open, intercepting requests, watching for anything interesting. That’s when I noticed something small — a cart ID. It looked like a UUID at a GET api request. Harmless, right?

Well, maybe not.

I wondered: *What happens if I copy this ID and try to use it on another account?*

A few minutes later, I spun up a separate session, loaded the cart using the same ID… and there it was. The cart wasn’t just accessible — it was writable. I could inject new items into it with Only a PATCH request to the same api endpoint and json body with the item ID. No authorization checks. No ownership verification. EVEN WITHOUT ANY COOKIES. Just an open door.

It was like slipping a product into someone else’s shopping basket at a store — quietly, invisibly, and without a trace.

I double-checked to make sure it wasn’t just a fluke. Different sessions, incognito windows, fresh accounts. Same result. I could post any product I wanted into a stranger’s cart just by knowing their cart ID.

this was an **Insecure Direct Object Reference (IDOR)**.

No token validation. Just a raw UUID, passed in a request, determining whose cart I was manipulating.

I reported it right away, of course. Still waiting on triage, but it’s one of those bugs that feels both simple and significant. It’s not flashy. It doesn’t scream “RCE” or “SQLi.” But in the wrong hands, it could create chaos — especially on a large-scale e-commerce platform.

Because what’s more personal than your shopping cart?
