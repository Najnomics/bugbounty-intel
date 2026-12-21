# System Integration Blind Spots

- **Source URL:** https://medium.com/@khode4li/inconsistencies-663e5da2c8c5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250831233033/https://medium.com/@khode4li/inconsistencies-663e5da2c8c5
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9792 (id 9792)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# System Integration Blind Spots

Hey cybersecurity folks! How’s everyone doing today? I’ve been feeling tired and sleepy, which got me wondering what to do today. Hunting and learning aren’t really options when I’m this unfocused. Then I remembered something from a few days ago: I should write about inconsistencies.

Actually, I’m not sure if the word “inconsistencies” is the correct term for what I’m about to write. GPT suggests “integration gap” and some other alternatives, but the exact word doesn’t matter — it’s the idea that’s important.

I’ve written about this idea and these vulnerabilities before, but in multiple places at different times, so I thought it would be good to compile everything in one place.

## The Idea

The main idea is that vulnerabilities most commonly occur at the points where two systems combine to form a larger one. I’ll give you more examples as we continue, but think about this: cache deception happens because programmers don’t understand how CDNs work. Another example is when a programmer validates a user-provided URL with regex, but the HTTP request library parses the URL differently — creating a vulnerability. You get the idea — I’m not talking about the OWASP Top 10.

## Example #1: The Race Condition Chronicles: When Guards Sleep

This idea came to my mind when I started reading James Kettle’s writeup about [cracking reCAPTCHA](https://portswigger.net/research/cracking-recaptcha-turbo-intruder-style). I suggest you read it too, even though it’s old and I’m not sure if Google has fixed it yet.

It’s about Google reCAPTCHA being vulnerable to a race condition, which makes all websites using reCAPTCHA vulnerable too. The flow of exploitation is:

1. The user sends multiple requests at once to the server.
2. The server sends those multiple requests’ `g-recaptcha-response` to Google to check if they are valid.
3. Because Google is vulnerable to a race condition, it responds to multiple requests with valid responses.
4. The server sees valid responses and processes all requests.

```
User                 Server               Google reCAPTCHA
 |                     |                        |
 |  Multiple           |                        |
 |  Requests           |                        |
 |-------------------->|                        |
 |                     |   g-recaptcha-response |
 |                     |----------------------->|
 |                     |                        |
 |                     |   Valid Response 1     |
 |                     |<-----------------------|
 |                     |   Valid Response 2     |
 |                     |<-----------------------|
 |                     |   Valid Response 3     |
 |                     |<-----------------------|
 |                     |                        |
 |  All requests have  |                        |
 |  been proccessed    |                        |
 |<--------------------|                        |
 |                     |                        |
```
This can cause a race condition or, as James calls it, a “second race condition.”

This sparked something in my mind: what if we applied this concept beyond just reCAPTCHA?

## Example #2: Realm of the Forbidden Upload

a few days after reading james writeup. i came across a perfect case for testing my idea. the website has a image upload functionality which work like this:

1. user upload it’s image to the website
2. the website upload the file directly to the imgure.

I’m not sure whether the website saved the file to its server before uploading to Imgur, or uploaded it directly, but that detail isn’t important.

I tried uploading a small file multiple times and, surprisingly, there was no rate limiting on the web application. However, I realized there might be a rate limit on Imgur, so I sent more and more requests until I hit Imgur’s rate limit — and the image upload functionality stopped working.

```
User                 Website              Imgur
 |                     |                    |
 | Upload Image 1      |                    |
 |-------------------->|                    |
 |                     | Forward Image 1    |
 |                     |------------------->|
 |                     | Success            |
 |                     |<-------------------|
 |                     |                    |
 | Upload Image 2      |                    |
 |-------------------->|                    |
 |                     | Forward Image 2    |
 |                     |------------------->|
 |                     | Success            |
 |                     |<-------------------|
 |                     |                    |
 | Many rapid uploads  |                    |
 |-------------------->|                    |
 |                     | Many forwards      |
 |                     |------------------->|
 |                     | Rate Limit Error   |
 |                     |<-------------------|
 |                     |                    |
 |                     |                    |
 |---------------------|--------------------|
 |                     |                    |
 |                     |                    |
 |                     |                    |
 | Upload attempts     |                    |
 |  (Other users)      |                    |
 |-------------------->|                    |
 |                     |   Forward Attempt  |
 |                     |------------------->|
 |                     | Rate Limit Error   |
 |                     |<-------------------|
 | (I can't do it      |                    |
 |    anymore)         |                    |
 |<--------------------|                    |
 |                     |                    |
```
No one could upload any images after that. While the impact was minor, It was so interesting to me.

## Example #3: Where Decimals Dance with Dollars

While pentesting an exchange website integrated with Perfect Money, I found a glitch that allowed me to get infinite money while selling. Here’s what happened, simplified: I wanted to sell $1 to the exchange. The site redirected me to the Perfect Money payment gateway where I paid the amount. Perfect Money then generated an ID and redirected me back to the exchange with that ID. The exchange used this ID to verify if the payment was successful and saved it to the database to prevent the same ID from being used twice.

here is the diagram:

```
User                 Exchange             Perfect Money
 |                     |                     |
 | Request to sell $1  |                     |
 |-------------------->|                     |
 | Redirect to PM      |                     |
 |<--------------------|                     |
 |                     |                     |
 |         Complete payment process          |
 |------------------------------------------>|
 |                     |                     |
 |   Generate payment ID and redirect back   |
 |<------------------------------------------|
 |                     |                     |
 | Submit payment ID   |                     |
 |-------------------->|                     |
 |                     | Verify payment      |
 |                     |-------------------->|
 |                     | Confirm success     |
 |                     |<--------------------|
 |                     |                     |
 | Complete            |                     |
 |<--------------------|                     |
 |                     |                     |
```
But there was a catch: the ID data wasn’t being saved properly on the Exchange. I’m not sure exactly what was happening on the Exchange backend server, but here’s an example: imagine we have an ID from Perfect Money: 123. If I send it twice to the Exchange, the first time it gets accepted and the second time it gets rejected. However, if I send “123.0”, somehow the Exchange backend doesn’t recognize it as equal to “123”. It forwards this to Perfect Money, which sees it as “123” and returns a payment success response back to the Exchange. As a result, my account in the Exchange gets charged again.

```
User                 Exchange             Perfect Money
 |                     |                     |
 | Request to sell $1  |                     |
 |-------------------->|                     |
 | Redirect to PM      |                     |
 |<--------------------|                     |
 |                     |                     |
 |         Complete payment process          |
 |------------------------------------------>|
 |                     |                     |
 |   Generate payment ID and redirect back   |
 |<------------------------------------------|
 |                     |                     |
 | Submit ID "123"     |                     |
 |-------------------->|                     |
 |                     | Verify "123"        |
 |                     |-------------------->|
 |                     | Confirm success     |
 |                     |<--------------------|
 |                     |                     |
 | Complete            |                     |
 |<--------------------|                     |
 |                     |                     |
 | Submit ID "123"     |                     |
 | (second attempt)    |                     |
 |-------------------->|                     |
 | Rejected (duplicate)|                     |
 |<--------------------|                     |
 |                     |                     |
 | Submit ID "123.0"   |                     |
 |-------------------->|                     |
 |                     | Verify "123.0"      |
 |                     |-------------------->|
 |                     | Confirm success     |
 |                     | (sees as "123")     |
 |                     |<--------------------|
 |                     |                     |
 | Complete again      |                     |
 |<--------------------|                     |
 |                     |                     |
```
So now, whenever I need a dollar, I simply add another zero at the end of “123.0” and receive the money in my account.

## Example #4: The Creditless Void: A Tale of Digital Drain

In the same exchange, they used a third-party service for verifying user PII. After reviewing the service’s documentation, I found no obvious vulnerabilities or attack vectors. However, I noticed something interesting: each verification request to their endpoint cost the company a small amount of credit. Upon testing, I discovered the endpoint had no rate limiting — meaning I could send rapid requests and drain the company’s credits.

```
User                 Exchange             3rd Party Service
 |                     |                     |
 | Request PII Check   |                     |
 |-------------------->|                     |
 |                     | Forward PII Data    |
 |                     |-------------------->|
 |                     |                     |
 |                     | Verify & Deduct     |
 |                     | Credit              |
 |                     |<--------------------|
 |                     |                     |
 | Rapid Requests      |                     |
 |-------------------->|                     |
 |                     | Multiple Forwards   |
 |                     |-------------------->|
 |                     |                     |
 |                     | Credits Depleted    |
 |                     | Rapidly             |
 |                     |<--------------------|
 |                     |                     |
```
## Example #5: The Infinite Loop of Digital Gold

This is another writeup where an attacker could add infinite funds to their account because the programmer didn’t properly understand the documentation.

report: [https://hackerone.com/reports/1295844](https://hackerone.com/reports/1295844)

explanation: [https://www.youtube.com/watch?v=gPphv\_KpSyY](https://www.youtube.com/watch?v=gPphv_KpSyY) (english folks should use auto generated subtitle)

more about it: [https://heady-hat-c49.notion.site/Adding-infinite-funds-to-your-Steam-wallet-7-500-bug-bounty-report-d5216667b1724ccdb0b5d0095925c097](https://heady-hat-c49.notion.site/Adding-infinite-funds-to-your-Steam-wallet-7-500-bug-bounty-report-d5216667b1724ccdb0b5d0095925c097)

## Example #6:

Here’s another example of inconsistency between browsers and JavaScript from my friend: [https://soltanali0.medium.com/bypassing-origin-checks-using-trailing-dot-trick-a65007041d3a](https://soltanali0.medium.com/bypassing-origin-checks-using-trailing-dot-trick-a65007041d3a)

## So what?

Inconsistencies are everywhere, and what I’m trying to say here is when you do your bug bounty, pentest, or whatever, you should carefully look at these points.

And from a developer’s perspective, these vulnerabilities mostly occur because developers don’t properly read the documentation. It’s not just about other systems and REST API calls — it can also happen in libraries that you use. Carefully read the docs and learn how that “X” library parses URLs or email addresses that you give them.

**small note:**

I haven’t had the chance to look at the NahamCon conference yet, but according to my friends, Voorivex’s presentation on night 2 also covers these kinds of inconsistencies. When I get the chance to watch it, I’ll probably write about it here.
