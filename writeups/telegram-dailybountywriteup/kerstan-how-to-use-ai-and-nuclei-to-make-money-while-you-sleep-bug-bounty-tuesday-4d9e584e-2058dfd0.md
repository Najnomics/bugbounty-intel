# How To Use AI And Nuclei To Make Money While You Sleep — Bug Bounty Tuesday

- **Source URL:** https://medium.com/@kerstan/how-to-use-ai-and-nuclei-to-make-money-while-you-sleep-bug-bounty-tuesday-4d9e584e6553?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240401154116/https://medium.com/@kerstan/how-to-use-ai-and-nuclei-to-make-money-while-you-sleep-bug-bounty-tuesday-4d9e584e6553
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5667 (id 5667)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How To Use AI And Nuclei To Make Money While You Sleep — Bug Bounty Tuesday**

**Subscribed to:** [https://medium.com/@kerstan](/@kerstan)

Hello everyone, I’m Kerstan.

Today is Bug bounty Tuesday, I will share with you how to use AI and Nuclei to make money while you sleep.

So, let’s dive right in.

# 1. Run nuclei

First of all, if you can use a server or any kind of droplet (for Axiom, Hakq or Nuclei Cloud) that would be great!

Use them and run nuclei on a large number of subdomain.

# 2. Nuclei config

1. max number of templates to be executed in parallel (-c)
2. number of hosts to be analyzed in parallel per template (-bs)
3. rate limit number (-rl)

- Final command:

`nuclei -o output.txt -bs <> -c <> -rl <>`
Learn more about [**nuclei**](https://docs.projectdiscovery.io/introduction).

If this writing has been helpful to you, please consider giving it a clap and following. Thanks bro.
