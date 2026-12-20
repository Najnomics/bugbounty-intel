# How i Got $$$ For Token Based Rate limit Bypass

- **Source URL:** https://medium.com/@test123cybertest/how-i-got-for-token-based-rate-limit-bypass-4841bbb3051c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250930223913/https://medium.com/@test123cybertest/how-i-got-for-token-based-rate-limit-bypass-4841bbb3051c
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11085 (id 11085)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Got $$$ For Token Based Rate limit Bypass

Hello folks hope you’re doing well with whatever you’re working on. I’m Praveenarsh, a security engineer and bug bounty hunter. It’s been a while since I posted (career things!), but I wanted to share a recent finding that took me a bit to put together and hopefully helps other hunters.

After taking a break from bug bounty games, I went back to my old targets which paid with loyalty. I picked `target.com` as my test case and started with the usual account-creation flow.

Functions:


The flow was straightforward: Enter your email → an verification is sent to your inbox for the verification → click the link → you’re in. I was mostly interested in how the site enforced rate limits on sending mails.

Here I just want to try a rate limit mechanism in verification mail sending flow. I just analyzed and tried asusual way like “unlimit request using intruder” , “Adding Bypass addresses like X-Forwarded-for , X-Original-Host , and tried null bytes( %00) etc. Nothing worked :) because of its tracking the tokens. we cant make a request after 5 requsts.

Yes , in the each request there is a parameters called “\_token=” and XSRF-TOKEN” , i just decoded the XSRF-TOKEN which is encoded in JSON base64 , inside that token just my MAC value and some ,

Idea’s


I thought the server might count requests by token, If i change any values in the MAC value , again encoded it and sent a request , it will create a difference response token. — — — — — -YES — — — — — we got i think. Suddenly i tried to make a some 5 request manually, its sent and got a bunch OTP’s in my inbox. Yes for automate this i just mark a random two values in a MAC (For rectifying MAC based (48-bit)) as a payload positions and add some two values like (ew, rt , ty, ui gh, ju, kj, uj ,ik ) list for the attack. I just change my mac value like “00” to “67” in the XSRF-TOKEN= , the request structure is changing like “N**ty**eywiwiwcjcdi” to “N**er**eywiwiwcjcdi” and got a different response token in the response.

After that started the attacks and now everytime my MAC value will be change and the rate limit mechanism is bypassed. I got a OTP’s in inbox. Because its strictly verify the token for the repeated mechanism in a system using MAC values, simple it as.

I reported it to the appropriate team , they promplty verified it and assigned a good $$$ for this.

Thank you for serve with this simple blog , The conclusion is please take a look a each request and parameters in the request queries especially in the places where you looking the rate limiting vulnerability.If you see base64/JSON tokens, decode them you might find mutable fields that change how the server treats requests.

Linkedin Handle:

[https://www.linkedin.com/in/praveenkumar-praveenarsh-945636248/](https://www.linkedin.com/in/praveenkumar-praveenarsh-945636248/)
