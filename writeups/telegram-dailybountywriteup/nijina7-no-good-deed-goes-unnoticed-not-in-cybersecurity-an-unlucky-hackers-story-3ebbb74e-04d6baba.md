# “No Good Deed Goes Unnoticed? Not in Cybersecurity.”

- **Source URL:** https://medium.com/@nijina7/no-good-deed-goes-unnoticed-not-in-cybersecurity-an-unlucky-hackers-story-3ebbb74e5b9e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501122105/https://medium.com/@nijina7/no-good-deed-goes-unnoticed-not-in-cybersecurity-an-unlucky-hackers-story-3ebbb74e5b9e
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9211 (id 9211)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# “No Good Deed Goes Unnoticed? Not in Cybersecurity.” : An unlucky hacker’s Story

Hacking has always been my passion, giving me an adrenaline rush during late nights.

Through this post, I would like to share an unlucky hacking story that I came across.

The story begins with me discovering a **.git** folder exposure on a website. After researching further, I found a tool called **Git Dumper**

🔗 [Git Dumper](https://github.com/arthaud/git-dumper)

which helps in extracting the Git repository from a website.

I successfully dumped the files.

It was a PHP-based site, and I started looking for sensitive secrets or passwords among the files. Finally, I came across **db.config.php**, which contained connectivity details to a database, including the **DB host, username, and password**.

I immediately drafted an email and sent it to the concerned people.

I received a reply stating:

*“There is no database at all in our framework. It must be some junk file left by a developer.”*

I was really disappointed. With great disappointment, I closed my laptop and went to sleep.

But I couldn’t sleep at all. If they had made such a simple mistake, there was a good chance they had made even bigger ones. This thought…
