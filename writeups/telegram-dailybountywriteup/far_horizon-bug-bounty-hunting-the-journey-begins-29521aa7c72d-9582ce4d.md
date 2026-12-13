# Bug Bounty Hunting — The Journey Begins

- **Source URL:** https://medium.com/@Far_Horizon/bug-bounty-hunting-the-journey-begins-29521aa7c72d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821174222/https://medium.com/@Far_Horizon/bug-bounty-hunting-the-journey-begins-29521aa7c72d
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10441 (id 10441)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — The Journey Begins

*Quick warning: I got carried away a bit and the article ended up being a lot longer than expected, sorry ;)*

*TLDR: I’m 20, starting a bachelor CS soon, and this is the story of how I’m getting serious about bug bounty hunting after a few failed starts.*

# Introduction

Hey! I’m Horizon — I’m 20 and about to start a bachelor’s in computer science. Along with that, I’ve decided to start bug bounty hunting.

I’ve found bug bounty, and cybersecurity in general, interesting for quite a long time. I still remember hearing about WannaCry for the first time when I was 12 and being blown away that things like that are possible. Back then it was like magic to me, how someone sitting at a laptop could have such enormous consequences.

# My previous experience

It took a long time before I started venturing into cybersecurity though. I went to some coding classes and camps as a kid, but most of that was stuff like building small games in Scratch, very simple Minecraft mods (like, the kind of stuff that makes your snowballs explode, nothing more than that), and messing around with the Mindstorm EV3.

In 2021 I started to get more interested in actually participating in Cybersecurity. Most of it went completely over my head though, and I quickly felt overwhelmed after trying to get started on HTB and HTB Academy. That, combined with having high school to focus on and playing games with friends caused me to give up rather quickly and just do other stuff. Since then, there have been random short periods that I picked it back up, and then dropped it 2 weeks later.

# A new beginning

Now, a couple months ago I randomly got interested again. I decided this time is going to be different though, I wasn’t going to drop it again, I wasn’t going to half-ass it, I was going to get serious and start building discipline. And it was about time too, I’m at the end of a gap year between High School and university, and the way I handled things in the past wasn’t going to cut it in uni.

Well, it’s been fun, but also a struggle at times. Because of the way I handled previous attempts of getting into cybersecurity I hardly retained any information. I used to spin up a random box on HTB, get confused, look up the solution, and just follow the steps without knowing what was going on. Needless to say, I didn’t learn much from this. So I decided I was going to completely start from scratch, learn the basics, and slowly build a solid foundation.

# My goal

I decided I need a goal. Something to work towards. I thought about setting a CTF related goal, but decided that I’d rather have something that is closer related to the real world. That’s when bug bounty crossed my mind, and I quickly decided that that would be my goal. Getting “good” at bug bounty. I know that that is a very abstract goal, but it’s good enough for me. I mean, how could that not be a good goal right? I get to learn real-world cybersec skills, I get to (legally) mess around with actual applications, and I might even make some extra money!

I also knew right away that it was an ambitious goal. Bug bounty is complicated. The competition is fierce, there is no clear path on how to become “good”, and it might take a very long time to start seeing results of my efforts. That is all okay with me though, and honestly even a good thing, as I think it will help me build the discipline I want and need.

# Getting started

Getting started was rough. I think most people, if not everyone, that decides to give bug bounty a try has at least a short period of “where in the world am I even going to start?”. I figured that the best place to start was making a environment dedicated to my goal, which took the form of setting up my laptop for dual booting Windows and Kali. Even this I struggled with… I ended up bricking my windows installation, I messed up my Kali installation, and spent hours figuring out what to do, and how to do it. But, I learned, I made sure I understood what I was doing and what was going on, as I didn’t want to fall into the trap of just copy pasting stuff from the internet without understanding, like I previously had.

When I finally had my dual boot setup in working order I started with learning the basics of how to use Linux. Most of it went fairly quick and smoothly, as I had some previous experience on a VM, but I still had to look a lot up. Once I was able to use the basic functionalities I decided to go to a learning resource I had previously used and found useful: HTB Academy.

# HTB Academy

I quite like HTB Academy. The biggest downside is of course that it’s paid, but the courses are clear, to the point, and include challenges/questions that test if you retained anything of the stuff you just read.

I struggled a bit with retaining information at first. I read a lot, but it felt like not much of it was sticking. To solve this I started taking notes. I decided to take notes in Obsidian, I’ve used it before and love everything about it. Probably my favorite feature is the graph view. I’m sure there are ways to make it useful, but the way I use it isn’t necessarily functional: I like it because of the fact that it visualizes everything I’ve learned. Everything I’ve read about, all the notes I’ve taken, all have their own node and connections, and seeing the web slowly grow as I learn is incredibly satisfying. I feel that it helps me a lot with staying consistent, as even though all the time I’ve spent learning has not yielded any actual results yet it is proof to myself that I am making progress. I can’t recommend it enough, especially for those who struggle to stay consistent.

Anyway, back to the topic: HTB Academy. I started with redoing some modules I had already done before. I quickly realized how little I had retained from the things I had done, and often felt like it was the first time I was seeing something, even though it clearly said I had completed that module already. This time it felt like I retained much more, and it’s a great feeling.

After having completed give or take 10 modules I decided I was ready to start looking at some real world bug bounty programs. Oh how wrong I was.

# The first venture into real world bug bounty

This was a fun one. Having completed some HTB academy modules and feeling great about myself my confidence couldn’t have been any higher. I started with looking at HackerOne. Mind you, at this point I didn’t really know what I was doing yet (honestly, I still don’t). I knew the basics of SQLi, IDOR, HTTP verb tampering, XSS, and XXE due to what I learned on HTB Academy, and I had some primitive recon capabilities.

Perhaps foolishly, I entered with a mentality of “I’ll find something in no time”. The first target I picked was Uber, I skimmed it a bit, and quickly realized it was much more complicated than the small challenges I was used to. I figured “well, surely Uber is just really complicated right? I’m sure other programs are simpler”. I hopped between a few more programs, rapidly being humbled that my supposed “skill” might not be as good as I thought it is.

# Back to learning

That puts us at about \~2 weeks ago. Previously I would have called it quits here, but I’m not doing that anymore. I’ve been doing a couple of things in these past 2 weeks. One of these things is that I’ve changed my method of learning a bit. Instead of purely relying on HTB Academy I’ve started to diversify my methods of learning. Portswigger has been huge. Their lessons on various vulnerabilities and the related labs have taught me some new vulnerabilities, and helped me refine my knowledge of the ones I already knew a bit. I’m still anything but an expert, but the feeling that I’m making progress is satisfying.

Aside from Portswigger I also still use HTB Academy, though I’ve been spending less time there than I used to. I’ve also spent time reading write ups on real-world bounties, and have been taking notes on how these were found.

I’ve also started my journey into automation: I made a (fairly primitive) “automated” subdomain discovery script with python. It’s a simple, \~35 line script that runs Subfinder on a specified domain, spits out the results to a file, then runs DNSX on this file and makes 2 new files: one containing all the “alive” subdomains and one containing the “dead” subdomains. Did it take me way too long to figure out how to do this? Yes. Could I have found a tool/script online that does the same but better? Probably. But, like many things I’ve talked about in this post, it feels satisfying to have done it myself. I’ll probably soon add a functionality where it checks a previously generated file to see if any subdomains have come to life/have been added. I’ll set this up with a cron job on my VPS and periodically scan targets to see if anything changes. And before I do that I should probably integrate more subdomain discovery tools (like Amass?) into my script, might help me find more things :).

Lastly, even though I got humbled quite hard I’ve not stopped prodding and poking at real-world web apps. I haven’t found any bugs, and don’t expect to find them anytime soon, but I find enjoyment in figuring out how certain web apps work. It does most of the time leave me confused, but that’s okay ;).

# Conclusion

Well, this article is already much longer than I expected it to be, so I’ll start wrapping it up. I don’t expect many people to read this, but who knows, maybe someone will enjoy reading it. I’ll probably keep posting somewhat regularly, expect them to be shorter posts about my experiences (and struggles ;p) as I keep learning and improving. Who knows, maybe I’ll even find my first bug soon, that will surely give me something to post ;)

If you made it this far, thank you for reading! Please let me know what you think, both about the post itself and about the way I’ve been doing things!
