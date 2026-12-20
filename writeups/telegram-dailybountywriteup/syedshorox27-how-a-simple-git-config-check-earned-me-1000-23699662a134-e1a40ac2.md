# How a Simple .git/config Check Earned Me $1000

- **Source URL:** https://medium.com/@syedshorox27/how-a-simple-git-config-check-earned-me-1000-23699662a134?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171657/https://medium.com/@syedshorox27/how-a-simple-git-config-check-earned-me-1000-23699662a134
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10427 (id 10427)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How a Simple `.git/config` Check Earned Me €1000

# 🕵️♂️ “Oops, You Left Your `.git` Open!" – How I Stumbled Upon a €1000 Bounty by Accident

“Why break in when the front door is already open?”


# 🚀 Intro — The Day I Met a Leaky Git Repo

One fine evening, as I was sipping my coffee and mindlessly probing random websites (like every other bored bug bounty hunter), I accidentally hit **gold** — or more accurately, I hit `/.git/config` and it said **"Download me!"** like a clingy ex.

What happened next earned me a **$1000 bounty**, some self-esteem, and an even bigger addiction to recon. So sit back, grab your laptop, and let me walk you through this journey — from **“hmm, let me check this”** to **“Boom! Full source code in my pocket.”**

# 🔍 Step 1: Recon Like a Stalker (But Ethical)

It all started with some passive recon. You don’t need fancy tools here. Just a browser and a bit of curiosity.

I visited:

`https://victim.com/.git/config`
And guess what?

💥 **HTTP 200 OK** — and boom, it downloaded a config file!

Most beginners don’t realize this, but **if .git/config is accessible**, it likely means the **entire .git folder is public**. That’s like leaving your diary on the street with a sign that says “pls don’t read.”

# ⚙️ Step 2: “git clone but make it cursed” — Using GitDumper

Now that I knew `.git/` was exposed, I pulled out my weapon — [git-dumper](https://github.com/internetwache/GitTools/tree/master/Dumper)

## 🧪 The command:

`./git_dumper.py https://victim.com/.git/ /tmp/victim-source`
It started dumping like my ex after 2 years of silence.

A few seconds later… I had the **entire Git history and source code**.

I felt like Tony Stark when he saw his suit fly for the first time. 😎

# 🧠 Step 3: Let’s See What You Hid, Dev

Once dumped, I ran this:

```
cd /tmp/victim-source
git log
```
And boy oh boy — API keys, secrets, database creds, internal endpoints… the devs weren’t shy in committing secrets to version control. One file literally had:

`db_password = "SuperSecret123"`
I’m not saying this is bad practice…

**But this is bad practice.**

# 🎯 Impact — Why This Is Serious

When `.git/` is exposed:

- You can reconstruct the entire source code
- Find old files, deleted secrets, comments
- Steal database credentials, API keys, access tokens
- Understand internal logic for further attacks

**This is no joke.** I could’ve weaponized the app, but I reported it instead (because karma is real and bug bounty is better 😉).

# 💰 Step 4: Report It, Sleep, Wake Up Rich

I submitted the report with:

- A short summary of the issue
- Steps to reproduce (including the `.git/config` test)
- Full evidence of the extracted repo
- The juicy credentials I found (responsibly blurred)

✅ Few hours later:

“Thanks for reporting! Here’s €1000 🎉”

# 🛡️ Fix? It’s Simple, Devs!

If you’re reading this and you’re a developer:

**don’t push your .git to prod** at all. Seriously.

# 🧠 Final Thoughts — Keep It Ethical, Keep It Fun

This wasn’t a high-tech, Hollywood-style hack. It was just:

- Curiosity
- Basic recon
- A bit of knowledge
- And a dash of luck

And yet, it landed me **$1000**. That’s the beauty of bug bounty: sometimes all you need to do is check if the door is unlocked.

So go forth, recon warriors. Hunt ethically. Get that bag. And remember…

*🔐 “If it’s public, it’s probably a problem.”*


Stay safe, stay curious!

— *YourFriendlyNeighborhoodPentester*

#BugBounty #WebSecurity #Hacking #CyberSecurity #PenetrationTesting #InfoSec #SecurityResearch #EthicalHacking #RedTeam #BugBountyTips #CTF #OWASP #WebAppSecurity #SecurityVulnerabilities #HackThePlanet #BugHunters
