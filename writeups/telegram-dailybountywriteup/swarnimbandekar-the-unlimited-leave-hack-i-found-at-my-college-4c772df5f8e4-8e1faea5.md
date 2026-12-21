# The “Unlimited Leave” Hack I Found at My College

- **Source URL:** https://medium.com/@swarnimbandekar/the-unlimited-leave-hack-i-found-at-my-college-4c772df5f8e4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250515195113/https://medium.com/@swarnimbandekar/the-unlimited-leave-hack-i-found-at-my-college-4c772df5f8e4
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9644 (id 9644)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🎭 The “Unlimited Leave” Hack I Found at My College

*“With great power comes great responsibility.”*

Uncle Ben (and every ethical hacker ever)


# 🏫 The Setup: Life Inside the Hostel

Being a college student living in a hostel means every outing feels like a **covert military mission**.

You don’t just leave.

You apply for a pass.

Then wait for mentor approval.

Then warden approval.

Then — *maybe* — you get to step outside for a couple of hours.

At VIT-AP, all of this happens on a student portal called **VTOP**.

One day, while casually navigating through old outing passes (okay, maybe with Burp Suite open 😅), I noticed something that made me freeze.

# 🕵️♂️ The Discovery:

After applying for a new leave, I looked at the request that generated the outing form. It looked something like this:

`GET /sensored/sensored/sensored/WXXXXXXX?authorizedID=XYZ&_csrf=ABC...`
That `WXXXXXXX`?

That’s the **leave ID**.

So I had a thought:

What if I changed that ID?

What if I put in an **older leave ID** that had already been approved?

Or what if I… **guessed someone else’s leave ID**?

So I tried. I intercepted the request, modified the leave ID, and…

# 🚨 The Vulnerability: IDOR Strikes Again

The server didn’t ask questions.

No validation. No permission check.

I was able to:

✅ **Download my own outing pass even if it wasn’t approved yet**

✅ **Access outing passes of other students — just by guessing theirs**

✅ **Bypass the entire mentor and warden approval workflow**

This, my friends, is a **textbook IDOR** — Insecure Direct Object Reference.

The kind of bug that’s simple, but devastating.

# 🤯 The Temptation

I won’t lie. For a second, I sat there like:

“So… I can leave the hostel anytime now?” “No more waiting on approvals?”

“I could generate outing passes for anyone?”

Unlimited outings. Unlimited freedom. Zero oversight.

But here’s the thing: **that’s not why I do this**.

I don’t hack to escape. I hack to secure.

# 📬 The Responsible Disclosure

Instead of exploiting it, I did the right thing. I wrote a detailed vulnerability report and sent it to the college IT team. (SDC)

What I included:

- 📌 A step-by-step breakdown of the bug
- 📌 The exact affected URL and how to replicate the issue
- 📌 A video PoC showing the vulnerability in action
- 📌 Recommendations on how to fix it

# ⏱️ The Response: Fast. Respectful. Responsible.

To my surprise — and respect — the VIT-AP team took action **immediately**.

The issue was **patched in just 4 days.** ✅

No debates, no denials — just good security hygiene. That’s rare. And awesome.

# 💡 Lessons Learned

🛡️ **Always validate access on the server-side.**

🧠 **Security isn’t about complex hacks. It’s about overlooked logic.**

🤝 **Ethical hacking builds bridges — not walls.**

This experience was more than just a bug find. It was a crash course in access control, ethics, and responsible disclosure.

# 🧠 Final Thoughts

You don’t need zero-days to make an impact.

Sometimes, all it takes is **a changed ID in a URL** — and the right mindset.

So if you’re a budding hacker reading this:

Stay curious. Stay ethical.

Hack not to break things, but to fix them.

— *Swarnim Bandekar*

**Tags:**

#CyberSecurity #EthicalHacking #WebSecurity #IDOR #VulnerabilityDisclosure #VITAP #StudentHacks #BugBounty #HackWithPurpose #Infosec
