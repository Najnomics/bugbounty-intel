# Bug Bounty from Africa

- **Source URL:** https://medium.com/@emokpaireisaac3/bug-bounty-from-africa-a-complete-newbies-step-by-step-guide-73bbcd4b404f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250910235811/https://medium.com/@emokpaireisaac3/bug-bounty-from-africa-a-complete-newbies-step-by-step-guide-73bbcd4b404f
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10886 (id 10886)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Bug Bounty from Africa: A Complete Newbie’s Step‑by‑Step Guide

I stumbled into bug bounty the way many beginners do: sapa-ridden, wanting quick cash and thinking bug bounty is like hacking in movies. I was so wrong it’s laughable in hindsight. If you’re reading this from Africa, maybe with MTN showing you shege or power that cuts mid‑scan, I want you to know: you can absolutely do this and actually be successful. This is the guide I wish I had when I started.

The ground rules

Before we dive in, let’s set the basics:

• Only hack where you’re invited. If a company hasn’t put up a bug bounty or disclosure program, it’s off‑limits.

. Africa in itself already has a bad name, don’t add to it(you’re not a scammer. if you were you probably won’t be here reading this trying to better you life like this)

• Read the rules of every program carefully. Each has a scope, safe harbor terms, and limits.

• Keep your impact low. Don’t pull down real customer data or crash services.

• Document everything you try. Screenshots, requests, notes. It will save you later.

Picking your lane

When I first started, I tried learning everything at once—mobile, APIs, cloud. It was overwhelming and I quit(multiple times actually but I’d remember my bank account and try again with plenty tears).

My advice: pick one lane for your first three months. For me, that was web apps and APIs. They’re everywhere, and they’re easier to practice on with free labs.

Setting up a simple lab

You don’t need a hacker’s fortress to begin. I started with a HP pentium that turned off once the power was out(everytime I remember that system, tears start to form in my eyes), Ubuntu, and a few free tools. Here’s the same setup you can copy:

• Burp Suite Community or OWASP ZAP for intercepting traffic

• Firefox/Chromium as your browser

• Postman or Insomnia for testing APIs

• git, VS Code, and the SecLists wordlist

• Recon tools like amass, subfinder, httpx

• Nuclei for templated checks (use carefully, only in scope)

Optional but useful: screen recorder, note‑taking app, and a power backup if you can manage it(you will crashout if your system dies during recon walahi).

One Africa‑specific tip: download labs and docs so you can study offline when internet is shaky(unless you're a nepo baby with no data problems).

Learning the basics

The first two weeks, I didn’t hunt at all. I just learned. I spent evenings going through PortSwigger Web Security Academy and practicing on OWASP Juice Shop. I kept notes—short checklists, not essays—so I had something to fall back on when I forgot a concept.

Focus on:

• HTTP basics, cookies, sessions

• How APIs use tokens, OAuth, JWTs

• The OWASP Top 10

• Recon: finding subdomains and endpoints

• CREATE SHORT NOTES ON EVERYTHING!!!!(don’t worry when you start you’ll understand)

The trick is to learn one thing, then immediately practice it on a lab.

Practicing before you go live

Don’t rush into real targets. Run Juice Shop or DVWA locally. Try PortSwigger labs in order: start with XSS, then access control, then SSRF. If you can’t exploit them in a controlled environment, production will only frustrate you.

**The first bugs worth chasing.**

When I finally moved to live programs, I stopped chasing “unicorn” bugs like SQL injection. What actually paid off were the everyday issues:

• IDOR / BOLA: change an ID in a request, and suddenly you see another user’s data(most common bug you'll find tbh, it's the most common thing devs miss)

• Broken Access Control: endpoints meant for admins still worked for normal users

• Rate limit issues: sending too many password resets or OTPs without restriction

• XSS: input fields that echoed back what I typed

• SSRF: apps fetching URLs without validation

These bugs may sound simple, but they’re real, and they matter to companies.

**Choosing programs**

I made the mistake of jumping into programs with thousands of hackers, pressure nearly took my life. I learned to look for smaller ones: new programs, clear scopes, and platforms that paid through services available in my country. HackerOne, Bugcrowd, Intigriti, and YesWeHack are all solid places to start.

Check payment methods early. In Africa, Payoneer or direct transfer, if you're Nigerian like me this is life saving advice, tears of "had I known " aren't funny fr

Recon done right

Recon was a game changer for me. My flow looked like this:

• Pull subdomains with subfinder or amass

• Check which ones are alive with httpx

• Crawl endpoints with katana

• Pull historical URLs with gau

Then, instead of drowning in results, I picked one domain and explored it deeply. Recon is only a map—the real value comes from testing endpoints yourself.

A repeatable flow

Here’s the exact flow I used:

• Pick one asset, like app.example.com

• Sign up, click through every feature, and watch the requests in Burp

• Change IDs, switch HTTP methods, try requests as different users

• Test workflows: password reset, sign‑up, file upload

• Write proof of concepts as you go. Don’t wait until “later”

I gave myself 2–3 hours per target. If nothing came up, I switched to another asset.

Reporting well

Your report is your product. A bad report can kill a good bug(I lost so so many gigs cause of this 😭). After much trial and error, my structure looked like this:

• Title: “IDOR lets users access invoices of others on billing.example.com”

• Summary: a plain‑language paragraph explaining the bug

• Impact: tie it to money, privacy, or abuse

• Steps to reproduce: clear, numbered steps with screenshots

• Proof of Concept: a small payload or short video

The tone matters. Be respectful, concise, and ready to answer triage questions.

**Payments and reality**

When I got my first bounty, I had no idea how long payouts could take, I didn’t collect my first pay for almost a month. Do your KYC early. Keep a record of your reports and rewards. Taxes differ by country, but track everything in a simple spreadsheet. Also, if you can, get a multi‑currency account so you don’t lose too much to exchange rates(\*coughs in don't try UBA or access\*).

Building momentum

Here’s how I stayed consistent:

• I hunted three evenings a week for 1–2 hours each(sometimes less because of school, life, hunger, Nigeria…)

• I logged every attempt, even when I found nothing, my note has a 37 day streak where all I logged was nothing, dark times.

• I joined my local OWASP chapter, WhatsApp groups for newbies, Discord channels and connected with other hackers

• I had a Discord channel where I would go to crash out, honestly? better and far cheaper than any therapy

Consistency matters more than marathon sessions. Progress feels slow at first, but it compounds.

**A simple 90‑day roadmap**

Weeks 1–2: install tools, complete PortSwigger’s basics, finish Juice Shop’s warm‑ups, maybe submit your first low‑severity report to a VDP.

Weeks 3–4: study access control and SSRF, do recon on a couple of programs, submit 1–2 real reports.

Weeks 5–8: add OAuth and API testing, aim for 3–5 quality reports, experiment with Android if you’re curious.

Weeks 9–12: specialize on either web+API or mobile, build custom checklists, and publish a case study on your process.

What I wish I knew earlier

• Don’t just spray tools at targets. Manual testing finds the good stuff.

• Read the scope every time. Don’t get disqualified for being careless.

• Always explain business impact in your reports, use metrics a lot, reduced the company risk of blah blahby 30 percent, its very important.

• Short, clear videos help more than long text dumps.

• Burnout is real. Time‑box your hunts and celebrate small wins.

Final words

Bug bounty is not easy money. It’s skill, patience, and persistence. But if you stay consistent, you can grow from a total beginner to someone earning bounties and even private program invites. From Africa, the road can be bumpy—power cuts, payment delays, internet drops—but none of those block determination. If you start today, three months from now you’ll already be ahead of where I was when I began.

And when you get your first accepted report, trust me, the feeling is worth it.
