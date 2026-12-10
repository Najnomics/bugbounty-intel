# I Hacked an API by Sending the Same Parameter Twice (SSPP Explained)

- **Source URL:** https://medium.com/@psaibtech/i-hacked-an-api-by-sending-the-same-parameter-twice-sspp-explained-6df2a4ee66e6
- **Fetched from:** https://medium.com/feed/@psaibtech
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15039 (id 15039)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
A hands-on lab showing how duplicate parameters can bypass authorization, with 4 hidden bypass tricks most bug hunters miss.

Every bug hunter knows the feeling. You find an API endpoint. You try SQL injection, you try IDOR, you try fuzzing. Nothing works.

But what if the flaw isn’t in the data you’re sending? What if the flaw is in how many times you send it?

I built a small lab to simulate a real-world API. Within an hour, I found a critical flaw: when I sent the same parameter twice (?id=1&id=2), the server got confused. It checked authorization against the first value, but fetched data using the second value.

This isn’t a theory. This is Server-Side Parameter Pollution (SSPP).

### The Lab (Quick Look)

I wrote a tiny Python Flask server that mimics a real user API. It has one job: return user data based on the id parameter. It looks secure. It isn't.

The vulnerability was simple:

- The authorization check read the first id parameter (which was 1, passing the check).
- The database query read the last id parameter (which was 2, the admin user).

Result? I got admin data. Without ever knowing a password.

### Why This Matters

This isn’t just a lab bug. In real programs, this same flaw appears in:

- Password Reset Poisoning: ?email=victim@email.com&email=attacker@email.com
- Privilege Escalation: ?role=user&role=admin
- 2FA Bypass: Duplicate keys in JSON payloads.

### But Here’s Where It Gets Interesting

Sending ?id=1&id=2 is just the surface. In modern microservices and API gateways, duplicate parameters get filtered—so attackers use 4 lesser-known bypass tricks to get past WAFs and API gateways.

I documented all of them (with the exact payloads and framework-specific behavior) in a detailed writeup.

If you want to see the full lab, the exact requests, and the 4 hidden tricks, I published the deep-dive here:

\*[Read the full writeup on HackLogs](https://hacklogs.com/server-side-parameter-pollution-sspp-the-bug-hiding-in-duplicate-parameters/)

*Trust me, the 4th trick is something I haven’t seen in any other writeup.*
