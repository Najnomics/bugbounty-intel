# Don’t miss this while working on a bounty target!

- **Source URL:** https://medium.com/@sb12121111/dont-miss-this-while-working-on-a-bounty-target-fa8c8368129c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250227091259/https://medium.com/@sb12121111/dont-miss-this-while-working-on-a-bounty-target-fa8c8368129c
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8907 (id 8907)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Don’t miss this while working on a bounty target!

Hi, welcome to a new write-up!

Today I want to talk about vulnerabilities that you might not even consider during your hunting sessions but they are pretty significant and they can boost your chance of finding an actual threat in a web application. discovering these type of vulnerabilities will even motivate you for better findings in the future.

Some people call them “low hanging fruits”. they are indeed easy to recognize but a lot of hunters may ignore them because they’re not expecting to discover such an easy bug or security misconfiguration.

Let’s talk about one of my own experiences when I was struggling to find a vulnerability on a public bounty target with a vast scope. I was just overwhelmed and disappointed of finding threats but I suddenly told myself:

“Why don’t you look for some type of classified document or file so you might at least find an information disclosure?” the thing that I had ignored before.

so I just went back from kali to windows and started google dorking.

I searched this: “site:target.com ext:pdf”

As I was expecting, I didn’t find anything interesting at the beginning, but I didn’t give up till I reached the 12th page of google results and found a document from 2017.

I opened it and got shocked!

it was an internal document from one of branches containing credentials and contact information of both compliance officer and senior manager. this is pretty dangerous because an attacker can start to brute force that credentials or even abuse discovered phone number for social engineering purposes.

Another example is the time that I was looking for a broken authentication, I was so locked in, trying to discover what ever I can but suddenly the login page dragged my attention to itself and I told myself one more time “Why don’t you look for a simple thing?” and yes you guessed it right, I found something.

The login function let me to use “s12345678” as a password which is obviously a password policy misconfiguration due to potential brute force attacks and after that I tried to spam wrong passwords. at the beginning I thought the page doesn’t have any type of rate limitation but after about 20 attempts they locked my email for 24 hours which is another issue because it lets a malicious user to perform DoS(Denial of Service) attack against you and lock your account constantly.

The thing I’m actually trying to state is that don’t overlook a specific thing as I used to overlook XSS in the past. try to think outside the box and stop ignoring simple things and you’re going to find more bugs during your ethical hacking journey.

Thank you for your attention and I hope you enjoyed my story

stay tuned for upcoming ones.
