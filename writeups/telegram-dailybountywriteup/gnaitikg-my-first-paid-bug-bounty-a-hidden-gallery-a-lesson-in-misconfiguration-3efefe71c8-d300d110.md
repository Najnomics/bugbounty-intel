# My First Paid Bug Bounty

- **Source URL:** https://medium.com/@gnaitikg/my-first-paid-bug-bounty-a-hidden-gallery-a-lesson-in-misconfiguration-3efefe71c8cf?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821173013/https://medium.com/@gnaitikg/my-first-paid-bug-bounty-a-hidden-gallery-a-lesson-in-misconfiguration-3efefe71c8cf
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9523 (id 9523)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🐞 My First Paid Bug Bounty: A Hidden Gallery & A Lesson in Misconfiguration :-)

# 👋 About Me

I’m **Naitik Gupta**, an 18-year-old Cybersecurity Enthusiast and Security Researcher. I’m proud to be ranked among the **Top 1% of security researchers on Com Olho**, currently holding a position in the **Top 15 across India** by **Com Olho**.

I’m also the founder of **TeenXcel** — a **skill-building platform** designed to help **students explore the world of technology through the right resources and expert guidance.**

Over time, I’ve had the privilege of being acknowledged in the **Hall of Fame by organizations such as NASA, Flipkart, Zerodha**, and **several others**. I’m deeply passionate about guiding beginners in cybersecurity and believe in learning by doing — one bug at a time.

Okay So Starting with my First Report :-)

It was a calm evening, just like any other. I had my laptop, a cup of cold coffee (without any ice into it🙃), and a burning curiosity to explore another website. I wasn’t hunting for gold — I was hunting for bugs. And as it turned out, **this would be the evening I’d find my first *paid* one.**

I had stumbled upon a site — let’s call it **example.xyz** — a seemingly straightforward platform for showcasing products and events. While browsing through its structure, I decided to peek into something many overlook: the **robots.txt** file.

## The Curious Case of \[ `/pages/media-gallery-day-3 ] 😗`

For those who don’t know, `robots.txt` is a file that tells search engines which parts of a website should not be crawled or indexed. It's like a digital “No Entry” sign for bots.

As I was reading through the file, one line caught my attention:

`Disallow: /pages/media-gallery-day-3`
“Interesting,” I thought. Out of curiosity (and habit), I tried visiting the page anyway:

👉 [https://example.xyz/pages/media-gallery-day-3](https://example.xyz/pages/media-gallery-day-3)

And guess what?

# It Opened! 🥹

There it was — a full-blown media gallery from what looked like a recent event. No login. No restriction. Just public access.

At first glance, the content didn’t seem too sensitive — just some event photos and promotional banners. But something didn’t feel right. I decided to dig deeper.

# Why This Was a Problem 🤔

The robots.txt file said *“Disallow this page,”* but the page was completely accessible. This wasn’t about search engines anymore — it was about **inconsistent access control**.

When I compared this with other “Disallowed” paths in the same file, they behaved correctly — returning 403 or 404 errors. That’s how it *should* be.

But this one slipped through.

# Why It Matters (Even If It’s Just Photos) 🥸

While the exposed gallery didn’t hold confidential information, this kind of **misconfiguration** can be a red flag. It shows that some parts of the site may not be as secure or well-maintained as others. Today, it’s just event photos. Tomorrow, it could be internal documents or unreleased content.

# I Reported It — And Got Paid 🎉

I drafted a responsible disclosure report, sent it over to the security team at example.xyz, and waited.

A few days later, I received a reply. They appreciated the report, acknowledged the issue — and to my surprise — **offered a bounty!** My very first one.

It wasn’t about the money (okay, maybe a little 😉), but more about the validation. The effort paid off, and I learned something valuable: **Always check the small things.** Even a “boring” file like robots.txt can lead to a rewarding discovery.
