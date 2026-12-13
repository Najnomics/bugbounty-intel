# From HTML Injection to Admin Info Leak — My First Bug Bounty Payout

- **Source URL:** https://medium.com/@shabutaher0/from-html-injection-to-admin-info-leak-my-first-bug-bounty-payout-751a16b41518?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261123140655/https://medium.com/@shabutaher0/from-html-injection-to-admin-info-leak-my-first-bug-bounty-payout-751a16b41518
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10244 (id 10244)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From HTML Injection to Admin Info Leak — My First Bug Bounty Payout

So I was just casually bug hunting, using **Google dorks** to find sites I could test. After going through a few, I landed on one. While going through it I got an enquiry-type form. Looked pretty basic, but I thought why not try something.

I started with the usual recon used some automated tools like paramspider, httpx, etc. But nothing useful popped up.

Then I thought, let me just do manual testing on the site. Sometimes that’s when you find the real stuff.

## Testing the Enquiry Form

I found this enquiry form where users can send messages, probably to the admin. So like every bug hunter I tried XSS payloads in the message field. I used Burp Suite to see the request and response and noticed that when I put:

\</textarea>\<h1>Test\</h1>


On submission, that \<h1> tag actually rendered in the admin’s preview of the message (I checked it by giving the non accepted inputs in other fields). So even though JS tags like \<script> were getting filtered, **HTML tags weren’t**.

At first, I got excited thinking it might be XSS but after trying tons of payloads nothing worked, every JS-based input was being stripped. So I figured okay it’s just **HTML Injection**, and maybe won’t be impactful enough for a bounty.

## Then Came the Idea

I was talking to a mentor/friend who’s more experienced in bug hunting, and he once showed me how he tried 

**“An image tag with an external link of IPLogger and see if the admin loads it”**

That gave me an idea. I went to **IPLogger**, generated a tracking image link, and submitted a payload like this:

\</textarea>\<img src=”https://iplogger.example.com/pixel.png" style=”display:none”>


The form didn’t allow full ‘https’ links, so it was rejecting it and that's when I asked chatgpt if there is something I can do and chatgpt told me I could just paste:

\</textarea>\<img src=”//iplogger.example.com/pixel.png” style=”display:none”>


I could submit the form without any issues and then I waited.

## Get Taher’s stories in your inbox

Join Medium for free to get updates from this writer.

After a few hours — boom! Got a hit on IPLogger! It showed me the **IP address, browser details, country, and more**. That proved that my input not only reached the admin panel, but the **admin browser actually rendered remote HTML**, which is a **real info leak**.

## Reporting It

I submitted a video recording instead of screenshots. The video showed the injection and the logger hit clearly.

Explained it properly in the report:

- How the form was vulnerable to stored HTMLi
- How it was possible to include external resources
- And how that could lead to info leaks or further exploitation if used creatively

## And It Got Accepted

A few days later, they replied appreciated the detailed report and rewarded me with my **first ever bounty**. Felt amazing especially because it started from something small like a HTML injection.

## What I Learned

- **Don’t ignore HTML Injection** — it might seem harmless, but if it’s stored and reaches an internal panel, it can lead to something big.
- **Manual testing is underrated**. Tools help, but your eyes and ideas matter more.
- **Ask for advice to people more experienced** — that one suggestion turned my average bug into a bounty-worthy one.

This was a simple one, but for me it was a big deal. Hope it helps someone else who’s starting out. Your first bounty might just be one `<img>` tag away

**Let’s Connect:**If you’ve got questions, feedback, or just wanna chat about bugs — feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/taher-shabu/)
