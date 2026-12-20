# How a Misconfigured API Endpoint Helped Me Earn a $$$ Bounty

- **Source URL:** https://medium.com/@r3dd404/how-a-misconfigured-api-endpoint-helped-me-earn-a-bounty-0a6d54c46c2d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250830130904/https://medium.com/@r3dd404/how-a-misconfigured-api-endpoint-helped-me-earn-a-bounty-0a6d54c46c2d
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10752 (id 10752)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How a Misconfigured API Endpoint Helped Me Earn a $$$ Bounty

Hey everyone, I’m R3DD. I’ve been into cybersecurity for almost 2 years now, and recently started bug bounty hunting. This story is about my third bounty, and how a simple misconfiguration in an API endpoint helped me secure it.

## **The Beginning**

It all started when I was exploring a gaming website. The platform allowed users to play games, win badges, and earn rewards.

As always, the first step was to add the target to Burp Suite scope and turn on the proxy. While browsing the site, I began testing for the usual suspects:

\- IDOR (Insecure Direct Object References) 

- XSS 

- SQLi

…but none of those attempts worked out.

That’s when I noticed something interesting.

## **The Discovery**

While monitoring requests, I came across two API endpoints:

\- \`/api/user-badges\` → showed user-specific badge details 

- \`/api/badges\` → returned all available badges along with details like name, ID, and creation date

This immediately caught my attention.

So, I decided to test further by sending an OPTIONS request to \`/api/user-badges\` to check which HTTP methods were allowed. To my surprise, all methods were enabled.

## **Playing Around**

Next, I modified the request to \`/api/user-badges\`. 

- Originally, it was a GET request. 

- I changed it to a POST request instead.

The response came back with:

```
json
{ "error": "body should have required property 'badgeId'" }
```
That was interesting. The server was literally telling me what was missing.

## **Exploitation**

At this point, I knew I was onto something. 

- The request didn’t had any Authorization bearer token, so I inserted mine. 

- And it needed Content-Type: application/json and a badgeId.

So, I grabbed a badgeId from the \`/api/badges\` response and sent the following payload:

```
json
{ "badgeId": 3 }
```
The server responded with a 200 OK.

When I refreshed the website, that badge was sitting right there in my account, without me ever playing the game.

## **Reporting**

I immediately wrote up a report and submitted it as an IDOR in the badge awarding system.

The team confirmed it was indeed a misconfiguration, appreciated the report, and rewarded me with a bounty.

## **Key Takeaways**

This bug was simple yet impactful. Here’s what made it possible:

\- The server responded with overly specific error messages (“badgeId required”) instead of something generic. 

- The API allowed all HTTP methods without proper restrictions. 

- Lack of proper checks made it possible to assign badges directly.

Always test APIs with different methods (GET, POST, PUT, DELETE, etc.) by sending an OPTIONS request. You never know what’s enabled.

## **Final Thoughts**

This wasn’t a super complex exploit, but it reinforces one important lesson: 

Never underestimate simple misconfigurations.

Thanks for reading. If you’ve got questions or just want to chat about security, hit me up on [Twitter/X](https://x.com/R3DD404) or join my [Discord community.](https://discord.gg/NGxQKputRJ)

Stay curious, start hacking.

— **R3DD**

**X: @R3DD404**

**Discord: @R3DD404**
