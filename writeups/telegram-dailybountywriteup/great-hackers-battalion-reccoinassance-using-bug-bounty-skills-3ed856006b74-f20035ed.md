# 4 Counterfeited Valid Certificates Leaked Using Bug Bounty Skills

- **Source URL:** https://medium.com/great-hackers-battalion/reccoinassance-using-bug-bounty-skills-3ed856006b74?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905134938/https://medium.com/great-hackers-battalion/reccoinassance-using-bug-bounty-skills-3ed856006b74
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10553 (id 10553)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 4 Counterfeited Valid Certificates Leaked Using Bug Bounty Skills. Self-Issued Certificates By Reconnaissance. Hacking Epam #3. Bug Bounty Tour #6

## Greetings, Hackers/B.B Hunters. Ready for gain 4 Certificates? Come On!

**Okay, so to the point**

Bug Bounty target today is [EPAM SYSTEMS](https://www.epam.com/)


**From reccoinassance to Bug. Let’s get to work!**

## 1. Why Recon is so important?

**Because today’s bug is comming out from a good recconaissance.** Recon is streching out Your target to find what You migh attack, or a bug itself. Simple

### №1 Subdomains

**13 subdomains searchers to the game** (Subfinder, amass, subdominator, wayback, cert.sh etc.) and I’ve found over **120 domains**, because when I see in scope

‘ \*.target.com ‘

**I know that this is a WILDCARD, real playground for Bug Bounty hunters, that like to do recon so wide. Oh, and to find a bugs sometimes with no action, mostly vulnerable directories like…**

### №2 Directory Exploring

Like these ones, that are found by step “Directories Finding”. So the methodology is simple

- ***You have gathered all subdomains by fuzzing + crawling***
- ***You are then using a few tools (like katana, waymore, waybackurls etc.) to gather all subdomains***
- ***Then You are using ffuf with recursion depth with custom wordlists to find other interesting files***

And that was all required…


## 2. Manual Checking

**“Good Admin is a lazy one”**


You can use grep with specific pattern to filter out AUTOMATICLY vuln ones, but **You can also check manually while crawling and fuzzing is processing.**

**So I was sipping coffee, looking on all gathered directories, ready to go to the step of JS Files and suddenly BOOM!**

*Okay, plans are about to change a little bit…*

## 3. Alive Certs

**Q: So what now Bug Bounty Hunter have to do seeing these links?**

**A: Look for alive hosts by httpx.**

I’ve listed all URL’s that contains string:

*“certificates.epam.com/certificates”*


Simply using grep, and I’ve found 4 active, here are results

**BUT NOT ESCAPE YET, THIS IS NOT ALL**

*\*Due to Epam’s and their laureates Names, IDs and Significations are censored\**

### №1

### №2

### №3

### №4

And now. Bug Bounty validation-checking teams defend with legs and arm to not to pay when proof of impact is too low.

**Okay. Let’s play on their rules**

**Look at №2**

**This certificate is signed, valid and has a signification of Great Peoples, and most important: The Font is so basic, is normal Arial avaible in paint**, so let’s play with this a little bit more to prove this impact as they wish.

**Hehe, now I am certificated to proof the impact. But what I can do as a Hacker, I have certificate and so what?**

Let’s Proof the impact!


## 4. Proving Impact

**So turn Yourself and put into Hackers mind. What Hacker can do?**

- **Low Severity:** Flexing in the internet
- **Medium Severity:** Showing this certificate on a job interview
- **High Severity:** Selling counterfieted certificates for Money.

**Nobody look on a job interview if this cert is valid and call to Epam to prove it. Be real, so proved? Proved!**

### Worth-Reading Outro: “You can be next to write”

**Dear Hacker/B.B Hunter/Cybersec Guy.**

**This was the first article in New Publication.**

**If You want to write and publish YOUR article here, recrutation is still open and I am waiting for You!**

**Okay this was all. Have a nice rest of Your day and I hope You’ll get Your bug soon in Your Bug Bounty Career!**

**I encourage You to follow, clap and catch Me out on YouTube, if You want to watch, rather than read!**

- **May Jesus Christ Bless You ❤️🙏**
- **Take Care, Hacker/B.B Hunter🤍**

*-NnFace:\**
