# Bug Bounty

- **Source URL:** https://medium.com/@nynan/bug-bounty-wordlists-please-do-them-properly-2110babcf482?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230811015926/https://medium.com/@nynan/bug-bounty-wordlists-please-do-them-properly-2110babcf482
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3059 (id 3059)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
You are only so good as your weakest link. And in bug bounty, most people’s weakest link, and most ignored is always their wordlists. Every stage of bug hunting is dependent in some way or another on wordlists, and I’m afraid Seclist’s **raft-medium-words-lowercase.txt**

Today, we’re going to cover 6 things:

- You’re *probably* doing it **wrong**, and why you should care
- **Exploit** specific wordlists
- **Context**-**aware**/*target*-*specific* wordlists
- **Parameter** fuzz wordlists
- **Directory** brute force wordlists
- using wordlists **efficiently** and **strategies**

# You’re probably doing it wrong, and why you should care

Firstly, I’m guilty of this too, and I’ve already had **much** better results when I stopped this. But lots of people will install a tool, be it Amass, Ferox/gobuster, Arjun or anything else under the sun and they come with a *prepackaged/default path wordlist*. This is great because you can point the tool at a target and it just works, but this also means

a) you’re using the **same wordlist** as everyone else, and getting the **same results** as everyone else

b) The amazing developers that make these tools are tool makers, not wordlist curators, they will outsource this or package a wordlist once, and not update it with the tool, meaning *you’re using outdated wordlists.*

Most people have heard of, and use, wordlists from [Seclists](https://github.com/danielmiessler/SecLists), which is a great set of wordlists for everyday use, **but** when you’re trying to find results before thousands of other bug hunters, *you need wordlists which are better than average*.

Seclist’s first commits were in **2012** which makes some of those wordlists over a **decade old**!

To get bugs before other people, and to find bugs you wouldn’t have beforehand, you need higher quality wordlists, and wordlists specific to the task you’re trying to complete.

# Exploit specific wordlists

*Sometimes* specific exploits, exposures or common areas of attack have known paths, for example, `wp-config.php` is a config file which…
