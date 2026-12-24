# Honey, did you leave the APIs open again?

- **Source URL:** https://medium.com/@l_s_/honey-you-left-the-apis-open-again-c382a3a2d917?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241122222621/https://medium.com/@l_s_/honey-you-left-the-apis-open-again-c382a3a2d917
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7925 (id 7925)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hola Amigos, I want to cover a couple of broken access control bugs I found somewhat recently in a program that got me several bounties. These were pretty simple in their nature but had some nuances in the ways I found each one so I wanted share some tricks and my thought process during the discovery.

The target is a retail website that we’ll call shop.com, through my time testing I knew there was a subdomain called ecom.shop.com that is an eCommerce backend API that handles various internal retail operations.

When navigating to ecom.shop.com you immediately get a 401 error despite having an active session on shop.com, with a very useful description that says “Missing Header: Authorization”. The main site uses cookies for authentication so I figured i’d try add it here as a token in the form of Authorization: Bearer \[cookie here\] and this time I got a an error that said “Missing oauth token”. The backend kept giving me very useful errors, a trend that’ll bite them in the ass later.

The cookie on the main site was named “oa” so I figured this was definitely it, I url decoded the cookie and sent it in a Authorization: OAuth \[cookie here\] format and all of sudden I was getting a 404 error and not 401.

This was great because I can interact with the backend API when there was really no obvious way to do it on the main site, I started fuzzing using FFUF with a basic raft SecLists wordlist and immediately got a 303 redirect on the word “backup”. It was a GG for them at this point.

# Bug 1: Issuing myself a full refund

I started fuzzing further in the backup directory and found numerous HTML files of what looked like parts of a system used by their customer service representatives. I found one HTML file in particular that had an endpoint /v2/issueRefund that accepted POST requests. The parameters needed were clearly listed in the AJAX calls within the HTML file and it just took a parameter of ‘agent’ and ‘orderNumber’ but even sending an empty POST request to /v2/issueRefund returned an error that said these were the parameters needed so this made everything easy.

I sent a POST request with the below of a real order I had placed:

```
{
  "agent":"test", 
  "orderNumber":123456789
}
```
I got a 200 OK response and an immediate email saying my order was being refunded.

After some deliberation with the triage team they said they couldn’t see the refund issued in real time on a test order but I noticed the actual charge hadn’t cleared on my credit card so I figured it was a waiting game. Couple of days passed and the charge disappeared from my account meaning the refund worked, easy peasy.

# Bug 2: Pwning the promo service

Fuzzing the same host some more I noticed something strange, there was an endpoint /v1/promo that returned a 404 but with a content length of 9 words instead of the standard 579 that all other invalid endpoints were returning.

Important note here: when using FFUF to fuzz, make sure you match ALL codes using the flag -mc all because by default any 404 result doesn’t print on the feed. I would’ve missed this discrepancy if I wasn’t matching all codes and this discrepancy ended up being a real bug.

I took a look at it on burp the response was a simple “Not found” from nginx which again was different from all the other 404s. I tried some Nginx bypasses from HackTricks but nothing was working. Now through my knowledge of the target I knew they use the `?id=` parameter on various other endpoints on the frontend so I figured i’d use it here with an arbitrary string and to my surprise the response body this time was “promotion code not found”, we’re getting somewhere.

I just needed a valid promotion ID to query this service, by chance I sent the same request but removed the arbitrary string so the id parameter was empty and it returned \~**every**\~ single promo code resource.

This in itself wasn’t too bad since a lot of these promo codes were public and issued to customers regularly, I did find a couple internal promo codes meant for employees however I wanted to go for maximum impact. I was wondering if i’d be able to edit these promo resources so I changed the method to POST and sent 1 of the returned promo code ID and what do you know, another error telling me exact parameters that were missing: name, startDate, endDate, percentOff, description, productGroup and others. After filling all these out I resent the JSON data in a POST request and successfully overwrote the promo code, I could now in theory create my own promo codes to discount any amount to any thing on the entire site.

# Bug 3: Full access to service order system

More fuzzing on the host but this time I changed the method to POST and immediately saw another weird behavior: I was getting the same 404 + 9 content length responses on the following:

/v1/promo

/v1/promos

/v1/promotioncodes

Now the only valid endpoint here as I knew was /v1/promo however since the others also started with the string ‘promo’ it was also triggering the same nginx response. This means I could build more wordlists with potential valid endpoints and as long as the valid endpoint was the start of a string in the wordlist it would elicit this response which would warrant more investigation.

I created some custom wordlists by combining various words together and eventually I got a nginx 404 on the word `serviceordersystem`. I tried the id parameter trick but this didn’t work here, I knew for sure this string contained a valid endpoint so I tried `/v1/serviceorders?id=1234` which also didn’t work. The last logical thing would be `/v1/serviceorder?id=1234`and once again I was in business, I got a response that stated the service order couldn’t be found. This string never came up when I was fuzzing using only GET requests since `serviceordersystem` wasn’t a valid path, but by observing the behaviors while fuzzing using POST I was able to discover this.

Applying the knowledge from Bug #2 I sent an empty id parameter and again I got a response that contained all the service orders in the system. There was nothing too sensitive here but you know how we roll, going for a max impact always. The ability to modify these service orders would cause serious damage to their operation since these were sent to third party vendors to fulfill customer orders. Same scenario as the previous bug, I sent a POST request to a resource ID I retrieved and got an error that gave all the parameters needed, I resent it with the necessary parameters and the service order was successfully overwritten with my arbitrary data.

**Disclaimer**: the resources I overwrote were not in use any more and I returned them to their previous state, it is not advisable to overwrite production data willy nilly but I had an understanding from the team that I could test this.

Unfortunately not all stories have the happiest endings, due to some CVSS nonsense all these were marked high which in my opinion should’ve warrant a critical severity given the monetary impact of all of them. On top of this, I actually had found a couple more endpoints with similar weaknesses which the team duped to my previous findings (lol) stating that they were from the same root cause. I didn’t fully understand this given there were other endpoints that DID have authorization protection on this host and furthermore these were all fixed at separate points in time rather than 1 hollistic fix that fixed all of them. Regardless, we move — it was a good learning experience and it shot me to no.1 on their leaderboard.

# Takeaways

- Sometimes hacking is all about noticing deviations from the norm, make note of these and rinse them
- As stated in bug 2, always match all responses when fuzzing, filter out invalid responses by either size or content length once you determine a pattern for consistent invalid responses
- Try your authentication cookies everywhere, someone I collaborated with found out that the token generated from the mobile app of this same program was actually an admin token! They used the token on this same host and had access to everything. Shocking
- When you’re blocked by a 401/403, send the same request with a variation of parameter types: empty, a string instead of an integer, an integer instead of a string, an empty object etc. You may coax the system to give you a bit more information than was intended.
