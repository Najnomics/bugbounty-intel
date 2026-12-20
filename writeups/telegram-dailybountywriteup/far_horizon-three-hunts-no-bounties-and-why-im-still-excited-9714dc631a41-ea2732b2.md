# Three Hunts, No Bounties — and Why I’m Still Excited

- **Source URL:** https://medium.com/@Far_Horizon/three-hunts-no-bounties-and-why-im-still-excited-9714dc631a41?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171021/https://medium.com/@Far_Horizon/three-hunts-no-bounties-and-why-im-still-excited-9714dc631a41
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10524 (id 10524)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Three Hunts, No Bounties — and Why I’m Still Excited

*This post is about what I’ve been doing in the past week to continue improving and work towards finding my first bug!*

# My week

My week has been full of bug bounty! I’ve learned a lot, struggled a lot, and ultimately progressed a lot. I’m still quite far from being “good” or even “decent”, but the slow progression feels satisfying.

# Change in methodology

In [my first post](/@Far_Horizon/bug-bounty-hunting-the-journey-begins-29521aa7c72d) I talked about how I had been going about learning bug bounty so far. After reading more and thinking a bit I feel like my approach was too broad. I was going a Jack of all trades route (though admittedly, at my skill level it might be more “Jack of no trades”), which is likely hindering me in finding bugs. I’ve decided to, at least for now, narrow down my skill set to XSS, IDOR, and SSRF. I chose these 3 as they are (or at least seem) to be fitting vulnerabilities for a beginner like me.

I’ll also still be keeping an eye out for potential XXE and File Upload attacks, but I won’t be focusing on improving my skill for these bugs for now.

# SSRF

Server-Side Request Forgery (SSRF) is a vulnerability that I had heard about before, but never really looked into. I started with figuring out what it even is. As for most bugs, [Portswigger has a great guide](https://portswigger.net/web-security/ssrf) on SSRF. To put it in very simple terms: SSRF allows the attacker to make the server send a request to an unintended location.

*I’m not even going to try to explain it further than this, as I already know I will likely say things that are wrong, and there are plenty of guides out there that explain it better than I ever could ;)*

Anyway, after getting a basic understanding of what SSRF even is, I decided that my best bet would be to go to HTB Academy to further learn about the vulnerability. I already had the [Server-Side Attacks](https://academy.hackthebox.com/module/details/145) module unlocked, but never actually opened it. This module contains a section dedicated to SSRF, along with more sections dedicated to other bugs which I will not be focusing on for now.

The module, or at least the sections related to SSRF, were quite easy. I felt like it really only scratched the surface, though that also might just be my inexperience speaking, as for all I know SSRF really might just be that simple.

# XSS

After finishing the SSRF sections in that HTB Academy module I figured I would get some practice in with XSS. In my opinion the best place to get this is in Portswigger’s labs. I’ve completed some of their XSS labs already, but admittedly I did not fully understand what was going on in all of them so I decided to do some I had already completed, and so some new ones as well.

DOM-XSS is what trips me up the most. I’ve never put in the time and effort to learn JS, and while I can make up most of the function of a script it can at times confuse me a bit. I think the problem partially lies in the fact that the syntax is more complicated than the languages I am used to. That’s okay though, I feel like this is a problem that will lessen with time and experience. For example the important bit of JS in [this lab](https://portswigger.net/web-security/cross-site-scripting/dom-based/lab-jquery-href-attribute-sink) took me much longer to understand than it should have ;)

# More Labs

With all the easy/apprentice XSS and SSRF labs (and the singular IDOR lab) on Portswigger it was time to move on to something slightly more difficult: The medium/practitioner labs!

I decided to do the SSRF labs first, as there are only 3 of them compared to the 15 XSS labs. The SSRF labs were honestly not that difficult. The only one that gave me a bit of struggle was the third one, as it requires the use of a second vulnerability: Open Redirect. This is a vulnerability that I had not done anything with in the past, but it turned out to be quite simple (at least in this lab, I have no idea how simple/complicated open redirect is in the real world).

The XSS labs were significantly more difficult than the SSRF ones, and after messing around with them and solving a couple I decided I wanted take a break from labs for a bit. I went looking for a program on Bugcrowd to hunt on.

# Hacking Real World Targets

## The first program — Locked Out Gambler

Well, this didn’t go great. I started with a gambling website I found on BugCrowd. I chose this target as it had multiple domains and their subdomains in scope. The program was also fairly young and did not have that many reports, so I went in hoping that there was still some low hanging fruit available.

After starting my initial investigation I decided that I should probably make an account, as it seemed that most of the website was gated behind authentication. This also quickly became a big problem, as it turned out that you could only register an account if you have a phone number registered in a few specific countries, none of which I had a phone number for. I also checked on their other domains, and while all had different countries that were eligible for an account none of them were ones I could use.

Quite disappointing, but that didn’t mean I was going to give up on that program quite yet. I decided to attack everything I could on the non-authenticated pages. I spent a couple hours doing this. Sadly, I was unable to find anything. Frustrated about not being able to access the majority of the scope and the fact that most of the unauthenticated parts had little to no potential points to attack (or at least, ones that I might be able to exploit) I decided to change programs.

*Lesson learned: Go for programs where you are able to access the entire scope, or at least a large part of it.*

## The second program — SaaS Request Flood

The second program I targeted was another one from BugCrowd. The company was a SaaS company that provided data to monitor and improve entire software stacks. Their scope was quite interesting, there was a lot going on, and most if not all functionalities were easily accessible after creating an account. To me this seemed like a perfect target.

Well, it was not. The web app was complicated. Even just the normal functionalities were giving me trouble, and trying to understand the traffic passing through my Burp was even worse. Every action I took caused easily over 150 requests to be sent, and I couldn’t for the life of me figure out what most of them did.

In total I think I spent around 12 hours on this target. Most of that time was trying (and failing) to understand what was going on, and a smaller part was spent trying to actually exploit the functionalities. Alongside notes about the things I was figuring out I also occasionally made notes about how I was feeling about the hunt. Here are the most notable:

I wish not 90% of the requests went to out of scope subdomains

Why are so many requests sending empty variables?

What the fuck is going on


So yeah, most of those 12 hours were spent in confusion. I did learn a little bit though, the most important thing being what JWTs are, what they’re used for, and how they work. So 12 hours not entirely wasted, I guess ;)

*Lesson learned: What JWTs are, and some general flow of more advanced web apps, though that second part might have left me with more questions than answers.*

## The third program — 403 Everywhere

The third and for now final program was what is best described as the Asian Uber. I chose this program because of the huge scope (over 1000 live subdomains). It was however, quite a mature program. I spent \~10 hours looking around on many of the subdomains, avoiding the “main” (sub)domains, as my guess is that all the low hanging fruit would be long gone on those due to the age of the program.

Most of the subdomains gave a 403. Because of this, I decided to look into some 403 Bypass techniques. I actually found these quite interesting. Sadly none of them seemed to work on the pages I tried it on, but hey, learned something nonetheless.

The pages I found that did not 403 were mostly boring/useless, without any places/things that I was able to utilize to potentially attack.

*Lesson learned: How to bypass 403 pages (in theory)*

# Conclusion

This week was quite something ;). I’ve learned a lot though. These steps might be small, but I don’t mind that since I can feel myself slowly progressing and getting better. I think changing my methodology was a great choice (We’ll see if it actually is ;p), and the things I’ve learned will be a great addition to my understanding of the complex world that is bug bounty. The practice on real targets didn’t yield much of a result, but it was fun nonetheless and I did end up learning a bit from it.

That’s it for now! I hope you enjoyed reading this! Please leave a comment about what you think, either about the post itself or the things I have done and learned. I’ll see you on the next one!
