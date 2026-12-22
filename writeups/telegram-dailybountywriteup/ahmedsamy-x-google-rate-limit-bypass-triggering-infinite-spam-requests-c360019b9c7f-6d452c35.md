# Google Rate Limit Bypass

- **Source URL:** https://medium.com/@AhmedSamy-X/google-rate-limit-bypass-triggering-infinite-spam-requests-c360019b9c7f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250405094949/https://medium.com/@AhmedSamy-X/google-rate-limit-bypass-triggering-infinite-spam-requests-c360019b9c7f
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9262 (id 9262)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*اللَّهُــمَّ صَلِّ وَسَـــلِّمْ وَبَارِكْ على نَبِيِّنَـــا مُحمَّدﷺ وعلى اله وأصحابه أجمعين*

*Hello Hunters,*

*I hope you’re all doing well. Today, I’m going to share a vulnerability I discovered in one of the world’s most secure programs: Google. Let me walk you through how I came across this vulnerability and the steps I took to exploit it.*

*The Challenge*

*The most difficult part of this process was dealing with the advanced security measures and gathering information, including subdomains, URLs, and other elements. However, my primary focus was to work on the main domain.*

*I attempted several attack vectors, such as Host Header Injection, Open Redirect, and others, but none of these worked. I spent days researching, but I didn’t give up. Eventually, an idea struck me: Rate Limit Bypass. Initially, I wasn’t sure it would be as powerful as other vulnerabilities, but I thought it was worth a try.*

*So, I reached out to Support, and they informed me that they accept such reports as P4 with a Severity S4 rating. I decided to move forward and explore this possibility.*

*The Exploit*

*1. Starting Point: I began by trying to send an email from my account to another, but before hitting Send, I intercepted the request using Burp Suite to see if it would go through. Unfortunately, it didn’t work. The system wouldn’t allow me to send multiple messages.*

*2. Switching Tactics: After some thought, I realized I could use Google Drive to create a template. I shared the link with someone and gave them access as a Viewer, but they needed to accept the request to view the file.*

*3. The Attack: As the attacker, I sent a request to view the shared content. On the page where I sent the request, there was an option to attach a message. I typed a simple message and used Burp Suite to intercept the request. I then forwarded it to the Repeater to test how many times it would send the message.*

*4. Exploiting Rate Limits: I sent the message more than 10 times, and to my surprise, the message was successfully delivered. I then sent it to the intruder, and within the User-Agent header, I targeted the numbering section, using a payload of numbers. I set it to send 500 requests.*

*And there it was — 500 requests went through successfully. The vulnerability was real!*

*Proof of Concept (PoC)*

*I quickly created a Proof of Concept (PoC) to demonstrate the vulnerability in action. You can find the video and the full PoC linked on my LinkedIn profile.*

*They responded promptly, saying the issue had been triaged. However, it was later marked as a duplicate since someone else had reported it earlier, but they couldn’t track the problem. I was disappointed because I had spent a lot of time and effort on this, and my goal was to make it to the Hall of Fame.*

*Final Thoughts*

*Even though I didn’t succeed this time, I’m not giving up. I will continue collaborating with them until I achieve something big.*

*Remember, don’t get discouraged — keep going with your hunting!*

*I hope you found this write-up helpful. Here’s the LinkedIn link where you can watch the PoC video, step-by-step. Feel free to connect with me, as I’m* very active there!

POC Video:

*📌Facebook: \[https://www.facebook.com/share/167bvbqJiq/\]*
