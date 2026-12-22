# When a Tiny Sensitive Leak Gave Me a Big $$$ Surprise‍️

- **Source URL:** https://medium.com/@iski/when-a-tiny-sensitive-leak-gave-me-a-big-surprise-%EF%B8%8F-a5feb54d8d82?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250226212348/https://medium.com/@iski/when-a-tiny-sensitive-leak-gave-me-a-big-surprise-%EF%B8%8F-a5feb54d8d82
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8904 (id 8904)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi there!😊,

I had all kinds of friends in life: depression, stress, dark spots, pimples, and even breakup stories😑. But you know what I didn’t have? A job.

Surviving as a so-called failure, I started my day by applying to jobs from the careers page of various companies.

Then my evil lazy mind whispered: **“Why not test the job portal itself?”**

For sensitive data leaks, I used the site:

🔗 **LeakIX**

I randomly tried a domain name, **example.com**.

LeakIX turned out to be an impressive tool, capable of uncovering leaked sensitive data like Git config files, Apache plugins, and more.

To my shock, I found Accenture’s Git config file, leaking sensitive information like API keys, database names, passwords, and config files.

I quickly grabbed the files using the **DOTGIT** extension:

📂 **Folder contents:** `index`, `config`, `HEAD`, `objects`, etc.

I immediately reported the issue to the company, hoping for a big win…😃

but surprisingly a plot twist — someone had already reported the vulnerability.

My report was marked as a **duplicate**. So, instead of a **BOOOMMM**, it was more like a **UHHHMMMMMM**. 😅

But hey, I tried, I learned, and I’m ready for the next hunt!

Thanks for reading! 🚀

# Connect with Me!

- [LinkedIn](https://www.linkedin.com/in/esakkiammal-v/)
- Instagram: **rev\_shinchan**
- Gmail: **rev30102001@gmail.com**
