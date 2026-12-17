# Day 13 Bug Bounty — 60 days 60 bugs challenge (Found P1!!! Hope it gets accepted)

- **Source URL:** https://medium.com/@avbhijitdutta99/day-13-bug-bounty-60-days-60-bugs-challenge-found-p1-hope-it-gets-accepted-670f0dcc25f3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240110094029/https://medium.com/@avbhijitdutta99/day-13-bug-bounty-60-days-60-bugs-challenge-found-p1-hope-it-gets-accepted-670f0dcc25f3
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4709 (id 4709)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Day 13 Bug Bounty — 60 days 60 bugs challenge (Found P1!!! Hope it gets accepted)

--

Hi there, its cyberbeat again! Well I was busy with the exams for couple of days as I am a cybersecurity grad student and I am having exams. I was finding it difficult to get down as I had to spend lot of time on my capstone project which I will share it with everyone some day. I will be graduating end of this week. 😃😃

Back to the story, so I got up at 5, I was kind of feeling stressed about the presentation with all other exams, but I still wanted to work on this goal for some time so I worked on the project for a bit, studied for the other classes too and got down to hack around 9:30. I got down to look for bugs. I checked email and I saw there was an email from Bugcrowd support about the availability of the application.

So what happened was, two months back I was tying to find bug on a platform and I was not able to create an account on their platform, so I opened a ticket with Bugcrowd support and they reached out to the program for the fix. They reached out to me with a note:

I knew that there is a high probability that I could find some good bugs and report to them. Soon I started to look for bugs. I was just exploring the application, trying to look for business logic errors, authentication bypass as it had a login page, CSRF and XSS.

I figured out that when I tried to log in to the application, the URL had my username in the URL bar. I copied the URL and opened up an incognito browser and pasted the URL and it worked!!!

I was so amazed looking at the reports as I had control over the username field. Next I went to look for common usernames out in the internet and found out a website that had list of common usernames. The website is [https://nordpass.com/blog/all-time-most-popular-usernames/](https://nordpass.com/blog/all-time-most-popular-usernames/) . I tried with some usernames and it worked! Not gonna tell you which one worked 😜

I gathered three usernames that was working, made the report and submitted it.

Even though I gave the title as “Authentication Bypass”, I still feel that I could have said IDOR as I was…
