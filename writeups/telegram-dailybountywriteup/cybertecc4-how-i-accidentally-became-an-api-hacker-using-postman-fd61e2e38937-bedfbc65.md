# How I “Accidentally” Became an API Hacker Using Postman

- **Source URL:** https://medium.com/@cybertecc4/how-i-accidentally-became-an-api-hacker-using-postman-fd61e2e38937?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260519145631/https://medium.com/@cybertecc4/how-i-accidentally-became-an-api-hacker-using-postman-fd61e2e38937
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13470 (id 13470)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I “Accidentally” Became an API Hacker Using Postman

*“I was just clicking buttons… and suddenly I had access to another user’s data.”*

— Every bug bounty hunter at least once 😅

When I first started bug bounty, I thought hacking meant typing green text in a black screen like in movies.

Reality?

I was just staring at APIs and sending requests using **Postman** like a confused developer.

But one day… something interesting happened.

What Even Is Postman?

If you’re new:

👉 **Postman** is like WhatsApp… but instead of messaging people, you message servers.

You send:

Requests 

And get:

Responses

And sometimes…

💥 You get vulnerabilities


The ‘What Happens If I Click This?’ Phase”

So I logged into a web application like a normal user.

Clicked profile.

Clicked settings.

Clicked everything like I just bought a new phone.

Then I opened Developer Tools (F12) and saw this:

`GET /api/user/101/profile`
My brain:

👀 “Why is there a number?”

My hacker brain (activated):

😏 “Let’s change it.”

## Step 2 — The “What If…” Moment

Every bug bounty hunter has this moment:

👉 “What if I change this one small thing?”

So I did the most dangerous thing in cybersecurity:

I changed **101 → 102**

```
GET https://target.com/api/user/102/profile
Authorization: Bearer mytoken123
```
Pressed **Send**…

## Step 3 — Boom. Unexpected Response.

Instead of an error…

I got:

```
{
  "name": "Random User",
  "email": "randomuser@email.com"
}
```
My reaction:

😳

😳😳

😳😳😳

Bro…

That is NOT my account.

What Just Happened?

Congratulations 🎉

We just found an:

👉 **IDOR (Insecure Direct Object Reference)**

Conclusion


This experience showed me that bug bounty is not always about complex exploits or advanced tools. Sometimes, a simple change — like modifying an API parameter — can reveal serious vulnerabilities.

Using tools like Postman makes it easy to test APIs and understand how applications handle data. The key is to stay curious, observe carefully, and never assume that the system is secure.

In the end, bug bounty is less about hacking skills and more about mindset — asking questions like *“What happens if I change this?”* can lead to unexpected discoveries.

#BugBounty #CyberSecurity #EthicalHacking #Postman #APISecurity #IDOR #WebSecurity #InfoSec
