# Breaking the Rules

- **Source URL:** https://medium.com/@manibharathi.b/breaking-the-rules-how-a-race-condition-allowed-me-to-bypass-the-limits-by-mani-d6840746a04e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241104080324/https://medium.com/@manibharathi.b/breaking-the-rules-how-a-race-condition-allowed-me-to-bypass-the-limits-by-mani-d6840746a04e
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7759 (id 7759)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Breaking the Rules: How a Race Condition Allowed Me to Bypass the Limits

Back in February, while most people were looking for love, I was on a different mission: trying to find race conditions and HTTP request smuggling vulnerabilities.

I was obsessed with finding at least one [race condition](https://youtu.be/VzqG_-a8_Jo?si=bDmM3g5FYezziP5a) or a [HTTP request smuggling](https://youtu.be/w-eJM2Pc0KI?si=GT3hq2gqadvLUJVY) vulnerability after watching the GOAT of security research [Albinowax](https://www.linkedin.com/in/james-kettle-albinowax/)’s Black Hat videos.

I didn’t find any valid HTTP request smuggling bugs, only a lot of false positives but I did manage to find a Race condition.

At first I was trying to apply it in the promo codes and discount coupons of online commerce websites like in the [web security academy lab](https://portswigger.net/web-security/race-conditions/lab-race-conditions-limit-overrun) but they were all using the same framework which was not vulnerable. Then I started applying it wherever there’s a limit and I finally found it.

# **Limit overrun Race condition leads to Business Logic Error**

The app lets you say ‘Thanks’ to your friends but you can only send 2 same type of Thanks(there are many types of thanks) in a month.

So I finished my 2 attempts of Thanks(type A) and sent a third one and the response was “you have exceeded your attempts of Thanks(type A) for the month”.

Now I sent a Thanks(type B) and intercepted the API request and sent it to the Repeater. Duplicated the request 20 times and added all the tabs to a group.

Set the Group send options to “single-packet attack” and sent it.

Out of 20 requests, 11 returned a 200 Success status. The other 9 requests were blocked as they missed the race window and returned the error.

The race window in this functionality would be the time between:

- The app checking the ‘Thanks’ count for the month.
- The app updating this count after a “Thanks” is sent.

By grouping requests into a [single-packet attack](https://portswigger.net/research/the-single-packet-attack-making-remote-race-conditions-local), all requests hit the server at the same time, bypassing the server’s ability to update the count and restrict in real-time. Some requests were processed before the app could update the count, allowing me to bypass the monthly limit.

The app displayed “Awards remaining: -9” because I managed to send 11 ‘Thanks’, which was 9 over the monthly limit of 2.

This is just a cool bug, there’s no real impact to the Business because of this vulnerability. But hey a win is a win.

These vulns were reported to the company’s Private VDP


# Other normal everyday usual vulns

I also found a Stored XSS and an IDOR leaking PII in the same site.

Payload: *\<script>alert(1)\</script>*

The IDOR was just another sequential numerical IDOR leaking Email ID, phone number and Location.

Apologies for the quality of the POCs. I wasn’t good at taking POCs back in February.


That’s it for now! If you’re into this kind of content, follow me — I’ve got vulns for days.

**LinkedIn** — [https://www.linkedin.com/in/mani-bharathi-b-cyber/](https://www.linkedin.com/in/mani-bharathi-b-cyber/)

**Twitter** — [https://x.com/maniiiii\_b](https://x.com/maniiiii_b)
