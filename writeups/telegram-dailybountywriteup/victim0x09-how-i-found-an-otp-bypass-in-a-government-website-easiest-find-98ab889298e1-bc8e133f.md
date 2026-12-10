# How I found an OTP bypass in a government website [Easiest find]

- **Source URL:** https://medium.com/@victim0x09/how-i-found-an-otp-bypass-in-a-government-website-easiest-find-98ab889298e1?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@victim0x09
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15023 (id 15023)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Greetings, fellow Cybersecurity folks!🥂

Welcome to my first writeup👀 (on a mission of sharing my knowledge among fellow members of cybersecurity community). I’m ***Carlos…*** of course the guy whom y’all delete and get your labs solved😭😂

Anyways, let’s not talk ‘bout that…

So, it was another fine day and I was bored as usual, so I decided to spend some time on government websites in hope of finding something interesting as they have a huge scope and poorly maintained sites (*Don’t mind me spitting the facts*) and as expected I got one, below is the complete walkthrough of how I found that and got it resolved:

So, this was the google dork I used:

site:gov.in signup

So, as you can see a lot of sites are there, so I took one of them randomly… It was a healthcare record website of one of the state governments of India.

Now a simple signup page appeared:

So, in first look it seemed fine and perfect, let’s proceed further and see where the vulnerability sits quietly…

So, here you can see the OTP is requested and everything “SEEMS FINE” until… you see the actual response sent by the server, not the site displayed on the client side.

So, let’s see how you can do that:

1. visit the website and open the signup form and fill it, don’t request OTP yet.
2. Open your BurpSuite, in Proxy tab, turn **on** the “intercept”

3\. Return back to the filled signup form and request the OTP

4\. forward until you see the request asking for an OTP

Now right click on this request and “Send it to repeater”

From Repeater “**send”** the request in order to see the response.

Here you can see, the server is responding with the OTP in response…

So, ***do you really need to check your phone for the OTP🤷♂️***??

Now, imagine an ***attacker is trying to register with your phone number, do they really need your phone***? Ofc NO!!

So, hope you understood the impact now, an attacker can use this vulnerability to pre-register an account on behalf of others and may perform some actions using their account.

Another Issue in here was: The application was accepting the wrong phone numbers too, the ones that doesn’t even exist. So, you could have just received an OTP for arbitrary phone numbers and could’ve successfully signup for an account, resulting into the database pollution (in case attacker creates a lot of accounts in order to pollute database).

So, I reported the vulnerability to CERT-In, they notified the authorized organization and they fixed the issue.

Also, received an acknowledgement for the same:

So, this was all for today… I’d try to share some more interesting findings, until then keep grinding & keep hacking guys! Wishing y’all all the very best🥂
