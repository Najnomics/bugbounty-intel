# HOW I Got My First Bug Bounty In Few Steps– $50 AUD for an HTML Injection

- **Source URL:** https://medium.com/@sohambughunt3636/how-i-got-my-first-bug-bounty-in-few-steps-50-aud-for-an-html-injection-a6b40472fc76?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142126/https://medium.com/@sohambughunt3636/how-i-got-my-first-bug-bounty-in-few-steps-50-aud-for-an-html-injection-a6b40472fc76
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11751 (id 11751)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# HOW I Got My First Bug Bounty In Few Steps– $50 AUD for an HTML Injection

For a long time, **I wondered if beginners could really earn a bounty**. I’d submitted valid reports to public VDPs before and never got a reply. It felt like the first reward was impossible.

**Finding the program :**

One day, I opened ChatGPT and asked for dorks to find public vulnerability disclosure programs. The first site I clicked was **Qwilr**. While reading their scope and policy, I noticed a **“Book a Demo”** button and thought, *why not see what this form accepts?*

**Step 1 :**

I entered a harmless `<u>` tag in the first name field and booked the demo. The email arrived — the title looked normal — but when I read it carefully, my name was underlined.

That tiny underline meant HTML wasn’t being escaped.

**Step 2 :**

Next, I checked the VDP scope again to be sure it was allowed. HTML injection wasn’t listed as out of scope, so I safely tried a simple hyperlink payload

`<a href="https://example.com">click me</a>`
When the confirmation email arrived, the link was clickable, even for the **guest** email I’d added. I also found that the “Reschedule Meeting” feature could trigger **unlimited emails** to those guests.

**Step 3 :**

I documented everything and, with ChatGPT’s help, wrote a clean, policy-compliant report. I wasn’t expecting much — previous reports had gone unanswered — but Qwilr surprised me.

The next morning, I received a reply saying my submission was acknowledged and under triage. Just a day later, they confirmed it: the bug was **accepted**, rated **Low Risk**, and they were awarding me **AUD $50** plus a **Hall of Fame mention**.

**Hall of fame mention:-**

[https://product.qwilr.com/Security-Hall-of-Fame-eBToaufcTv0t](https://product.qwilr.com/Security-Hall-of-Fame-eBToaufcTv0t)

After retesting, I confirmed they’d fixed it — the form no longer allowed HTML and the vulnerable fields were removed. Payment arrived quickly, and I couldn’t feel more happy.

It might be a small bounty, but to me, it meant everything.

It proved that patience, proper scope reading, and responsible reporting really do pay off.

*You get rewarded the moment you stop expecting it and just focus on learning.*


Big thanks to the Qwilr security team for being fast, professional, and incredibly kind.

\- 

**Soham** 

Linkedin: — [https://www.linkedin.com/in/soham-bhosale-9a2ba3376](https://www.linkedin.com/in/soham-bhosale-9a2ba3376)
