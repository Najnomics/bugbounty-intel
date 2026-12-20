# The Thousand Dollar Bug

- **Source URL:** https://medium.com/@RaunakGupta1922/the-thousand-dollar-bug-07955ff2ba57?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250907191747/https://medium.com/@RaunakGupta1922/the-thousand-dollar-bug-07955ff2ba57
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10699 (id 10699)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Thousand Dollar Bug

## My Introduction

Hiyya, I am Raunak Gupta, a Security Researcher and Bug Bounty Hunter for fun and profit.

All sensitive data is blurred due to privacy reasons.


## Target Overview

Target Overview is not relevant to this bug, as it was discovered in a common functionality known as the “Forgot Password” page.

## Now Main Story

I received a fresh private invite on YesWeHack, and luckily, at that time, I was learning Android pentesting while also looking for a new Bug Bounty program with an Android app in scope. As soon as I saw the invite, I checked the scope and found an Android app. I installed it in my emulator, bypassed root detection and SSL pinning, and directly started API/Dynamic testing.

After testing for basic API bugs, I was super tired then I opened my checklist in notion page

and started with forgot password functionality.

## My hunting approach while testing any specific xyz functionality

1. clean burp history
2. Go to the desired functionality (e.g., signup, forgot password, invite user), run it through the proxy, and use it as a normal user.
3. analyse burp traffic
what Specific I do in “analyse burp traffic”
1. Checking how many API calls being made by that specific functionality.
2. What data being taken to server in request and what data being servered by the server in response to me ?
3. what and how many parameters being used ? can I do IDOR ? can I do SQLI ?, Can I do Mass assignment etc…………..
4. Then I look for any anomaly

## Back To Story

so while testing I entered my email and analyse the request and response in burpsuite

Wait what the password reset token doing in response ?

is it temporary token ?

what let me check password reset link i got on my mail

wait WTFFFFF both token are exact sameeee!!

Now, I just need to add the victim’s email in the request, extract the password reset token from the response, and insert it as the value of the `pwrt` parameter.

So now its time for $9999999999 bounty for my critical bug right ?

NOOOOOOOO!!!!!

After a month of continuous discussions, they finally sent me a message stating that since the attacker needs to bypass root and SSL pinning, the attack complexity is high. Therefore, they categorized the bug as *High* instead of *Critical* with a payout of only $1000. However, due to my patience and the live session I provided (they asked me to demonstrate the exploitation on Google Meet), they decided to give me as $400 bonus.

## Learn Android Bug Bounty

you can always refer to my gitbook where i mentioned tone of free resources there is no perfect roadmap so start reading articles and watching video from this list

## Connect with me

LinkedIn: [https://www.linkedin.com/in/raunak-gupta-772408255/](https://www.linkedin.com/in/raunak-gupta-772408255/)

My Discord server: [https://discord.gg/8SSx5Ma9ve](https://discord.gg/8SSx5Ma9ve)

My YouTube Channel: [https://www.youtube.com/@BiscuitSecurity/featured](https://www.youtube.com/@BiscuitSecurity/featured)
