# How I Hacked Netflix? 100 Followers Special | Bug Bounty Tour #2 (Reupload)

- **Source URL:** https://medium.com/meetcyber/100-followers-special-how-i-hacked-netflix-bug-bounty-tour-2-reupload-caa59cf41af1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906022058/https://medium.com/meetcyber/100-followers-special-how-i-hacked-netflix-bug-bounty-tour-2-reupload-caa59cf41af1
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9682 (id 9682)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Hacked Netflix?100 Followers Special | Bug Bounty Tour #2 (Reupload)

## Greetings, Hackers. I am not going anywhere. Nn on mic, hahah

## **Let’s get to work to short intro and to the story!**

### Worth-Reading Intro. “Debriefing”

**Before name “NnFace” was ever on medium, YouTube or whatever, I was doing something on BugBounty, I have good softs to bug bounty (One written by Me ;) ), pretty good knowledge, hacking skills and I love HTML, CSS and JS, so why not?**

**And looking for an opportunities**

**And Boom! Netflix popped up. So why not? Great Player, Great Chances, More to Wrap up, Let’s just go with the flow! This is kind of a pro tip, that sometimes domain with more expanded wings is easier to hack than a small hermetic No Name domain. (Without offense)**

## Practise. Presenting Chain Reaction On Netflix!

**Presented actions was censored due to Netflix privacy, that was a chain reaction, from the basic 403 bypass to the Sqli misconfiguration! From smaller to the highest, through My own footsteps.**

*So here is My Ariadne’s Thread, that leaded Me to find SQLI misconfiguration:*

### #1 Subdomain Content Misconfiguration With Exposed API Schema

**Subdomain Enumeration, Directory Fuzzing, boooring but…**

I crawled and fuzzed each subdomain that was possible to enumerate with the wordlist containing most vulnerable directories, and….

**My eye was happier when this eye saw this**

That was a dirsearch output. One of the domain returned 200 OK, and have 260 Bytes, so there must be something right there. Let’s check!

**Ahh… Seems pretty, I entered this link and I saw something better**

**This was the first Juice…. In 2'nd point I had to also turn My brain on. Let’s focus on the third line from the left \<link> section**

### #2 Subdomain Content Misconfiguration Leads Me to 403 Bypass

**What Hacker Can do with link with an API schema?**

**Ahh to be sure…. But I was not much happier, when I saw, that this api subdomain which that sub navigated me to,** does not brings anything new to the game, it displays exactly same info like previous sub did, baiting that, the previous directory (https://api.hackme.com/) is ‘403 Forbidden’ directory, and our directory (https://api.hackme.com/users/) is ‘200 OK’ directory so we have got our second shot…

From the upper text

**“baiting that, the previous directory (https://api.hackme.com/) is ‘403 Forbidden’ ”**


That is no blockade for Me, let’s bypass it

### #3 403 Bypass

**What Hacker else can do?**

**For example brute force user id on this schema :)** I was not so suprised that every single one is forbidden, so I hopped into the game 7 different payloads for bypass and **I have recieved info that it can be bypassed by changing HTTP method “GET” to “OPTIONS”**

**THATS THIS SH\*T!!! (Nothing new happens but is this a bug? Absolutely Yes!)**

**Still not enough, one thing I want today is for Me to win this match, I’ve found 3 misconfigurations and I can’t give up, I must push it harder to actually hack Netflix.**

### #4 SQLI

**As if I was sitting on my closet, Big, Nasty One Comes, SQL Injection.**

Let Me explain if You do not understand how SQLI works:


**When SQLi can be fired the status code is 500 “Internal Server Error”, directory that operates on user’s id is strict connected to the Database so harvest can be harmfull to the company, I immediately, or even faster tried Sqli payload (First single quote)**

(Second AND ‘1’ = ‘1’ — )

Ahhhh, Seems pretty, Do not beat me, please, if Iprovided wrong payload, I am not SQL coder, my two Sql friends, ghauri and sqlmap did not help me, so i had to report that site is just vulnerable :(

### Worth Reading Outro “Just Last Relapse”:

You have to know that this is a resurrection of My forgotten story **“Chain Reaction on big player”, today I am here to explain more detailed, and just expose that that was Netflix,** because since Hackerone didn’t do anything about it, and to make things funnier they didn’t want Me to acknowledge the bug even as a misconfiguration, and even deducted my respect points for it, it was Netflix,

**I wrote it with new knowledge and more with details, and treated it as a bug that I can throw in as the biggest one as a special for the 100 followers that are already standing around the corner…**

**Mr. Hackerone did not pay me a single dollar so I feel great, that any of these 4 bugs was f\*cking applicable even if I provided why there are and they did not even reagle to respond me, but Nevertheless I hope that I helped and inspired You, Guys ❤**

### The Great Moral of This Story:

In this case, small misconfiguration has led me through:

- **Api syntax exposing,**
- **Two 403 bypasses**
- **To providing Sqli vulnerability,**

**This all bugs can cause ATO, IDOR, SQLI etc. (Yeah I know I did not provided impact), but IDGAF, when it comes to serioulsy misconfiguration on a fcking netflix, and I have hope that I helped you with your artifice skills and your great knowledge, ‘cuz this is tactic of combinatorism and hacking skills, if I commited some mistake, feel free to write!**

**I’ll keep working for my another shot!**

**I recommend You to follow My Medium account, and check out My YouTube if You want, I’ll be Your Debtor 🤍**

- **May God Bless You All, Dear Hackers ❤️🙏**

**-NnFace :\***

— — — — — — — — — — — — — —

And great shoutout to MeetCyber for publicating this ❤
