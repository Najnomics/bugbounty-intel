# How I Hacked Proton VPN and Got Paid

- **Source URL:** https://medium.com/@josekuttykunnelthazhebinu/how-i-hacked-proton-vpn-and-got-paid-501a9eee39c9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251104182835/https://medium.com/@josekuttykunnelthazhebinu/how-i-hacked-proton-vpn-and-got-paid-501a9eee39c9
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11271 (id 11271)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Hacked Proton VPN and Got Paid🤑

Hello fellas 👋

Today I wanna say about one of my previous finding which earned me a bounty from proton VPN with the help of 2Pac. Also, stick around till the end for the moral of the story.

## **Without further time wasting lets get directly to point**

When I get too lazy to dig in deep I test for low hanging fruits sometimes, this one came like that. When testing for rate limiting on proton VPN login I found it was blocking the request after 8 request. I tried to bypass this using race condition by adding the requests in group tab and sending them parallelly but I failed.

At this point, I paused testing because it started raining, one of those perfect moments to chill on the balcony and enjoy the rain.

Later that day, while listening to **2Pac’s ‘Changes’** one of my favorite artists I got this inner feeling to test the rest of ProtonVPN’s endpoints.

*“I know what you’re thinking: ‘Why the duck is this guy rambling about music now? I came here to learn how he hacked Proton and scored a bounty!’ Short answer: Nothing, just bored out of my mind.”*

I opened Burp Suite, found all the endpoints I could test for rate limiting or race conditions, and came across the password reset OTP API request. Normally, it allowed only 8–10 requests before returning a 403 Forbidden.

Switching to another email, I sent 100 parallel requests via repeater grouped together, and to my surprise, **I got all 100 OTP emails!**

I quickly drafted a report with a title “**Race Condition on OTP Triggering Request which can Leads to Resource Exhaustion & Unwanted Financial Expenses**” and send it to the team and got the response initially saying they are reviewing the report, after couple of days I got this email.

I hope you understood the moral of story ?

*Listen to 2Pac more often🎶*
