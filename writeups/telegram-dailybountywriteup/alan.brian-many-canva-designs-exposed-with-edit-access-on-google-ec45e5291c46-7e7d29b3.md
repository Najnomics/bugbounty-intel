# Many Canva Designs Exposed with Edit Access on Google

- **Source URL:** https://medium.com/@alan.brian/many-canva-designs-exposed-with-edit-access-on-google-ec45e5291c46?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905094133/https://medium.com/@alan.brian/many-canva-designs-exposed-with-edit-access-on-google-ec45e5291c46
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10133 (id 10133)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Many Canva Designs Exposed with Edit Access on Google

## When sharing designs online, we often focus on who \*sees\* our work not who can \*edit\* it. But what happens when a platform makes it a little too easy to share editing access publicly? That’s exactly the case with Canva.

I recently found that many designs hosted on [https://www.canva.com](https://www.canva.com) are publicly exposed with full **edit permissions**, and some are even indexed by Google and available through the Wayback Machine (you can use tools like Waybackurls, GAU or urlfinder). This means anyone, including unintended viewers, can not only see, but **modify** your designs.

**Try this example Google dork:**

*site:canva.com/design/ + inurl:edit*

You’ll find dozens (if not hundreds) of editable designs, some personal, some business-related, and many clearly not meant to be tampered with by strangers.

## Why Is This Happening?

It all comes down to how Canva handles link sharing.

When you click **Share** on a Canva design and choose **Anyone with the link**, the default permission setting is **Can edit**. That means unless the owner explicitly changes the setting to “View only” or “Comment,” **anyone who gets that link can fully edit the design**.

Many users simply copy and share the link without realizing this, especially if they’re in a rush or not familiar with Canva’s permission system.

**PoC:**

## The Risk

From personal resumes and corporate presentations to brand assets and templates, editable designs could be defaced, deleted, or silently modified. In some cases, malicious actors could inject inappropriate content into designs that are later downloaded or printed without rechecking.

If you’re a designer, marketer, HR professional, or just someone who uses Canva regularly, this matters.

## What Canva Could Do Better

While Canva is a powerful and accessible design platform, its default to **edit** permissions is problematic. A safer default would be **view-only**, requiring the user to manually upgrade access levels when needed not the other way around.

## How This Can Be Used in Bug Bounty Programs

If you’re a bug bounty hunter, this misconfiguration opens up an interesting attack surface.

Many companies use Canva to create pitch decks, social media graphics, internal training slides, and marketing materials. If those designs were shared carelessly (with edit permissions), they could leak sensitive or internal information or be modified to carry out more elaborate social engineering attacks.

You can tailor the Google dork by adding a company’s name to narrow down results:

*site:canva.com/design/ + inurl:edit + “CompanyName”*

## Final Thoughts

This isn’t a vulnerability in the traditional security sense, but it is a user experience decision with serious security implications. Sometimes, the biggest issues come not from bugs..

Stay mindful when sharing. The next person to click that link could be anyone.
