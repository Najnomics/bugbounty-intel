# My first Bugs

- **Source URL:** https://medium.com/@Nightbloodz/my-first-bugs-persistence-and-mentality-not-a-writeup-1017714abc8c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250915192126/https://medium.com/@Nightbloodz/my-first-bugs-persistence-and-mentality-not-a-writeup-1017714abc8c
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4668 (id 4668)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My Bug Bounty Beginnings: Mastering Challenges with Tenacity and Mindset

I’m Alvaro, I’m 19 years old and I’m going to explain my experience in Bug Bounty. I would recommend you to check my first post *My Bug Bounty Failures* before reading further.(All your comments helped me a lot!)

Like I said in my first post, I was very frustrated for not finding valid bugs until I realized that all my failures helped me to grow as a hacker and change my mentality. After that change of mentality, I decided to hack on a well known application using at least 90h to understand how the application is used, try to find all the secrets, generate attack scenarios, connecting concepts and details …

## **A bittersweet Bounty**

I started hacking on **REDACTED, t**he program had 4K bounty for critical bugs and I didn’t have high expectations because I was only trying to find and improve my methodology. My first approach was understanding all the parts of the application and poking on each functionality, I found an easy Access control bug with a low impact, the program description stated that they were not interested in bugs in that specific part of the application but I reported it anyway, I understood that it will be closed as informative.

After that, I fell down a rabbit hole inside a specific functionality, it was a kind of proxy that followed my petitions into a s3bucket, I didn’t find anything. Now that I remember, It was foolish to spend 10 hours trying to find a bug that would not affect the company, at least I learned something about s3buckets. Right after that, I tried to change the focus and I found an UUID IDOR on that exact functionality, the company closed it as Accepted Risk, I understood it perfectly.

After 30 hours, I found a little bug with no impact and I wrote it down to remember. I decided to deep dive into other functionality to find an XSS or something similar.

After 2h I found a self XSS with no impact and I escalated it to XSS using one of my previous noted bugs. Scaling the XSS to Account Takeover was easy and obvious, I could simply get the session token using javascript. I reported the Account takeover and I was very happy, the high impact was clear and an attacker would be able to extract Personal Information, modify the account …

The triager lowered the severity to Medium, I requested a severity change because it was objectively wrong based on CVSS, the company fixed the bug and paid me $500 without any reply, feedback or message.

After 13 days, the company said that it was not an Account Takeover because I can’t change the password and blah blah. They ignored all my messages until now. xd

After that bug, I found other low impact bug that I’m very proud of, the triager followed the bug to the company, I’m still waiting the first response after 1 month …

The most sensible way to take this is to accept that there are crappy programs and you need to learn how to detect them as soon as possible. I could start crying but I prefer to accept the reality and learn from these experiences, I invested 90h in 2 months which is a lot less than I would like, probably there are a lot of full time hunters who deal with shitty programs and they still move on.

Thanks to the bug, I increased my reputation and I received new invitations to private programs.

## Critical Success

2 weeks ago I chose a new private program and I started hacking on it, I used exactly the same methodology on these one, understand the application, what would affect the company or customers? …

I liked a lot this application and I invested 40h until I found a SSRF on a specific functionality, I could access to internal services and make HTTP petitions, I was very excited and I wanted to report the vulnerability immediately to avoid duplicates but I kept calm because I was aware that the bug wasn’t a low hanging fruit, it required a deep understanding of the application and a hidden parameter. I tried to escalate the bug, after 10h of search I found a way to get the token of any user who was using the functionality.

That exact night I reported the bug as **critical(9.1)**. When I woke up, the triager lowered the bug to high but I didn’t care about it. Only one day after that, the company changed the severity to **critical(9.1)** and thanked me for the bug before accepting it, that fact proved that it was a good program.

The company awarded me with $2000 and 40pts of reputation.

## Conclusion

I think that anyone with attitude and persistence can achieve great things, the key to avoid the frustration is accepting the reality. As I said before, If something “bad” happens, you can cry and use your present to think about the bad past, I prefer to accept it as a fact and not as a problem or bad thing and build upon it.

I started writing here to help people who are in my position and to improve my English writing, I think that following the progress of a person who is or was like you can be a great source of inspiration and motivation. I decided to start in bug bounty thanks to this particular [youtube video](https://youtu.be/q9rX5ty3fWI?si=ZuMgkXZu6IGrjUsq).

I will probably publish all my valid REDACTED bugs at some point.
