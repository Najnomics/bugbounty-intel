# Public Bucket, Private Tears – The Day I Found an Open S3 and Still Got “Informative”

- **Source URL:** https://medium.com/@Tony_29/public-bucket-private-tears-the-day-i-found-an-open-s3-and-still-got-informative-a0bcfca59760?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821181136/https://medium.com/@Tony_29/public-bucket-private-tears-the-day-i-found-an-open-s3-and-still-got-informative-a0bcfca59760
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10183 (id 10183)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Public Bucket, Private Tears – The Day I Found an Open S3 and Still Got “Informative”

Bug bounty isn’t always about token leaks or full-blown takeovers.

Sometimes, it’s about discovering a wide-open S3 bucket just sitting there – like a free vending machine with no lock – and expecting a triage team to go,

“Whoa. Nice find.”

But instead, you get:

“Thanks. Informative.”

So here’s how I found an exposed Amazon S3 bucket with downloadable files, demonstrated its risk, and still walked away with nothing but a polite dismissal and some emotional bruises.

⸻

🕵️♂️ The Discovery

While digging around one of my usual targets, I ran across a familiar pattern: a subdomain that looked like it was linked to Amazon S3 storage.

I gave it a shot:

https://s3.\[redacted\].com/tdesk-files/documents/79cdf18b-0571-4def-8bf1-49c3d1ad364d.xlsx

No redirects.

No 403s.

Just a clean, silent download – unauthenticated.

That’s when I knew I had something.

⸻

🧪 Steps to Reproduce

1\. Open any browser or terminal.

2\. Visit

https://s3.\[redacted\].com/tdesk-files/documents/\<uuid>.xlsx

3\. The file downloads without any login or headers.

No auth, no signed URLs, no permissions – just open cloud storage for the world to enjoy.

⸻

💥 Potential Impact

Even if the example file wasn’t ultra-sensitive, the risk was obvious:

• Information Disclosure – if any PII, internal docs, or customer data lands here, it’s exposed.

• Predictable Enumeration – if UUIDs follow a pattern, attackers could enumerate more files.

• Future-Proof Exploitation – even if this file is harmless, the open bucket is a ticking time bomb.

The file I found did contain user-related content, which definitely bumps it above “just misconfiguration.”

🧠 What I Thought Would Happen

“Oh damn. You found an exposed storage endpoint with real files? We’ll lock that down immediately. Thanks, here’s a bounty or at least a badge.”

That would’ve been nice.

⸻

📬 What Actually Happened

“Thanks for the submission. After review, there’s no significant security impact. Marking this Informative.”

In other words:

“Yes, it’s open. No, we don’t really mind.”

Bruh.

⸻

💭 The Bigger Problem

Public cloud storage isn’t just a config issue – it’s a common entry point in many real-world breaches.

Leaving this kind of door open is like leaving your apartment unlocked because “there’s nothing valuable in there… today.”

⸻

🎓 What I Learned

• Even obvious vulnerabilities aren’t bounty-worthy without sensitive content or real-world damage.

• Always include worst-case abuse scenarios in your report – make the risk feel real.

• Not all bugs get love – but they all help you level up.

⸻

Final Thoughts

Even if the platform didn’t think this was high risk, it was still a valuable find – and a solid reminder that misconfigurations matter, even if the impact isn’t immediate.

I’ll keep digging. One of these buckets will pay off.

Until then, I’m just out here… reporting exposures and collecting vibes.

⸻

💬 Found this familiar? Drop your own “Informative” story in the comments.

🔍 Read my other write-ups:
