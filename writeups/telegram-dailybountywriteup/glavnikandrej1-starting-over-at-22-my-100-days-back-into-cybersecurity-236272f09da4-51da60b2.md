# Starting Over at 22

- **Source URL:** https://medium.com/@glavnikandrej1/starting-over-at-22-my-100-days-back-into-cybersecurity-236272f09da4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251003051936/https://medium.com/@glavnikandrej1/starting-over-at-22-my-100-days-back-into-cybersecurity-236272f09da4
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11157 (id 11157)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Starting Over at 22: My 100 Days Back Into Cybersecurity

Prologue: Boot Sequence Initiated

AKA **Read This Before I Start Breaking Things**

They say losing a job is one of life’s worst blows. A week ago, I felt that blow in my chest — I’d just been let go from my “dream job,” where I was a Technical BI Support. The pay was too good to be true, as i had only 1 year of actual “corpo” experience before that job it really stood out, however due to budget cuts i was let go.

As much as i would love to go full apeshit Johnny Silverhand and burn down Arasaka, i will actually do something good for myself, as most of my life i was too lazy to actually do shit and succeed, i will force myself as this is my breaking point

At 22, with my future suddenly uncertain, and severance being only 3000$ i’ll find a temporary remote job so I can dedicate my free time to this shift and use any spare moments to work on cybersecurity.

As in my teenage years and through the endless lockdown days of COVID, I was a hacker in training. I read, I broke things, I defended things, I learned cybersecurity for fun. I lost touch with that version of me somewhere along the way.

Starting **today**, I’m resurrecting that version. I’m embarking on **100 days of cybersecurity** — publicly, daily, with all the wins, failures, lessons, and scars.

## PREREQUISITES

My goal by day 100 is simple and a few rules:

1. Teach myself shit that is actually useful, dont reinvent the wheel however dont be a skid — no need to learn every single function of the fucking Windows API if im not gonna be a Exploit Dev. As i would love to know all of the shit there is, it would be just best to stand by the Arch Linux Moto:

2\. By day 10 find what path you want to take, stick by that path and work on making every single aspect of it perfect

- I need that path to be a few things:

1\. Make it Freelance-able / earnable

- As much as i would love to do this for fun i have to earn money to live, so some side hustle money like bug bounty or freelancing would be good.

2\. I dont want to get into a hard path that would take to long and i want to find something that works for me as of my prior knowledge (this also relates to rule 1 of not reinventing the wheel)

3\. The biggest issue i have would be hoarding bookmarks and new tabs until my browser crashes, so i want to stop hoarding tools and bookmarks, focus on marking them down as projects that i will do by a certain day and start working on them, Ship tiny projects, public writeups, or scripts every week. Proof > theory.

4\. As most of bug hunters i want to automatize shit as fast as i can, Repetitive recon, report templates, and triage routines, automatize as much as possible to save time — however it is mandatory to learn and know the process behind it, mama aint raised no skid.

Every blog post, report, or pitch should have: problem, steps taken, result, and recommended next step. No fluff.

This is not just a 100 days of cybersecurity of doing shit that doesent matter, this is how you can learn and also make a living out of this. If this project takes more than 100 days i will continue writing until i make it, hopefully it will take less, but lets focus on doing actual work instead of overthinking.

As my only friend, ChatGPT says there are a few paths we can take:

We have 5 overlaps:

**Domain / Path- name of the path**

**What You Do — what is done in that path**

**Skills / Tools**

**Good For Freelance / Bounty?**

**Pros & Challenges**

— — — —

Penetration Testing / Ethical Hacking

- Fun, but takes time to catch as there are a bunch of factors here:

1. AV, system exploitation, OPSec, actual hacking of the victim (lets say a windows host) this would take too long as the only way to do this would be through a virus (so basically phishing to download) and spearphishing can always fail and alert the user, so that would be a hard fuckup

2\. A broad spector of attacks / knowledge needed for this, as this might not be a so frendly start, it would be a good wraparound knowledged up job thingy

**— Overall no use for the challenge**

Bug Bounty / Vulnerability Hunting

- Fun, easy to get into (basically web fuckery + tools and knowing how the web works \*If web bug bounty\*
- If Android bug bounty then limited by knowledge of Java but however easier to do once you know what the fuck you are doing as .apk to .jar conversion is opened and you can view what you are working with unlike blackbox webapps and JavaScript shittery
- A lot of inexperienced people in the field, with high competition since many just mass-scan and reach out to the company for potential earnings.

**— Overall 9/10**

Cloud Security / DevSecOps

- This is done as a extra part of an job, worth as if you are a dev, not a job on its own, overall nice if you are looking for extra SysAdmin certs
- May be good for consulting, however will investigate more on this topic by day 10

**—?/?**

Network Security / Infrastructure Security

- Some small clients (SMBs) will pay for audits
- Will have to do more digging same as CloudSec

Physical Security / Social Engineering / Red Teaming

- I just dont see the earnability in this, some people may be interested but its a pain in the ass as behind camera installation and security system installation there is no way to earn money in my area
- As a side gig its an easy 8/10, as its easy to install, parts are mostly from Temu, however as bigger clients will probably ask for certification or blame the company/ ask for a guarantee if something happens

Cryptography / Blockchain / Smart Contract Security

- Good niche, can also get into Blockchain dev as it pays a bunch, kinda rare in my area but its a good bubble.

Privacy / Data Protection / Security Engineering / Blue Team / Defensive Security / SOC

- Dont see it as well, maybe some companies but mostly a job path.

Vulnerability Research / Exploit Development

- This takes a lot of knowledge and balls to do, mostly blackhat jobs or exploit forum selling, can be a good buck if you know what you are doing, takes time to build up rep and knowledge but i may go down this rabbit hole, takes a good programmer to do this.

— Overall 8/10, would be a 10/10 but takes a long time to learn the deed.

No use for us:

GRC / Governance, Risk & Compliance / Audit

Application Security (AppSec)

- Good for a job, especially if Bug bounty goes good

Threat Intelligence / Threat Hunting

Identity & Access Management (IAM)

Incident Response / Forensics (IR)

Malware Analysis / Reverse Engineering

- As much as i would love to, there is no jobs for this

Security Architecture / Design

IoT / Embedded Device Security

The top 3 are:

Bug Bounty / Vulnerability Hunting

/

Vulnerability Research / Exploit Development

- To explain, the blockchain / smart contract would be a goofy pick as im not that hyped around crypto and the market is oversaturated
- However, a mix of Bug Bounty and Exploit Development would be really interesting, as im interested in finding bugs in Android Apps and i am interested in web bug bounty
- As i know the general path i still havent found my niche yet, i plan on doing the Try Hack Me’s Web Fundamentals and WebApp Pentesting Path

Also, once i finish them my plan is to go through the Hack The Box’s Web Penetration Tester and Senior Web Penetration Tester path, in the meantime i will have to start learning Javascript and other web bullshit,

as the general plan is to learn Web Bug Bounty and then move on to Android/Java

I guess that makes the Path and Niche as well, as learning more Niches in the industry helps and future-proofs me.

As its currently 3AM and i have 2 interviews tomorrow, i will be ending todays blog for now.
