# The Subdomain Discovery Method That Actually Finds Forgotten Servers (Google Dorks That Still Work)

- **Source URL:** https://medium.com/@userwithheart/the-subdomain-discovery-method-that-actually-finds-forgotten-servers-google-dorks-that-still-work-7611d10ca59c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260602080905/https://medium.com/@userwithheart/the-subdomain-discovery-method-that-actually-finds-forgotten-servers-google-dorks-that-still-work-7611d10ca59c
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13789 (id 13789)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Yesterday I mentioned I broke my 2-week drought by hunting on forgotten subdomains.

A few people messaged me asking – okay but how do you actually find those?

Not with Sublist3r or Amass. I mean yeah those are fine. But everyone runs them. Every program has seen those results a thousand times.

Here’s what I actually do. And three Google dorks that somehow still work in 2026.

– -

Why Normal Tools Miss The Good Stuff

Most tools just scrape certificate logs and DNS records. That’s cool. But it only finds subdomains that are public and linked somewhere.

The juicy ones? They’re usually not linked anywhere. Not in any certificate log. Just sitting there forgotten.

You have to think like someone digging through old boxes in a basement. Not like a robot running a scan.

– -

What I Actually Do

First – Google dorks people ignore.

Everyone thinks Google dorks are dead. Nah. You just can’t use the obvious ones from 2018.

I literally type this into Google:

site:\*.target.com -www -mail -support

That’s it. Shows me subdomains Google has indexed that aren’t the obvious ones. You’d be surprised how many dev-xyz.target.com pop up here that aren’t in any tool.

Another one I use:

site:target.com intitle:”index of” “../”

This finds open directory listings. Found a subdomain called assets.target.com once with an open folder of old JS files. Inside one of them? A commented out API endpoint for internal-admin.target.com. That subdomain wasn’t listed anywhere else. Jackpot.

Last one:

site:github.com “target.com” “subdomain”

People hardcode subdomains in config files and push to public repos. Constantly. I’ve found staging URLs, internal dashboards, even a Jenkins server this way. It’s honestly ridiculous how common this is.

Second – Weird ports nobody checks

Most scanners only check 80, 443, 8080, 8443. Boring.

I run a quick nmap on anything interesting:

nmap -p 81,88,3000,5000,8000,9000 dev-xyz.target.com

Why these ports? Because developers spin up test servers on random ports and forget about them. I once found a Node.js app running on port 3000 with debug mode enabled. No login. Nothing. Just open.

Third – Looking for “scrape marks”

This sounds weird but stay with me.

If a subdomain has been scanned before by tools, sometimes you’ll find mentions of it on paste sites, old HackerOne reports, or even Reddit comments where someone said “I tested xyz.subdomain.com and found nothing.”

That’s actually a signal. If someone tested it a year ago and found nothing, maybe there’s something new now. Or maybe they missed something obvious.

I search:

site:reddit.com “target.com” “subdomain”

You’d be shocked how often hunters accidentally reveal their targets in old posts. People forget what they typed years ago.

– -

Real Example That Paid Me $800

Found a subdomain called cdn-test.target.com using that first Google dork. Wasn’t in any tool result. Just sitting there in Google’s index like nobody had touched it in years.

It had a file upload feature for testing images. No rate limiting. No authentication on the upload endpoint. Just a POST request that accepted any file.

I uploaded a simple test.html file with a script tag. The server served it back from cdn-test.target.com/test.html.

Stored XSS. $800.

The crazy part? The main cdn was locked down tight. But this test subdomain? Wide open. And nobody had looked because it wasn’t in any subdomain list.

– -

The Point Of All This

You don’t need better tools. You need to look where nobody else is looking.

Google dorks. Weird ports. Old mentions. These aren’t fancy. They just work because most hunters are lazy and run the same scanners.

Be the person who checks the thing everyone else skipped.

– -

If this helped, clap and follow. Tomorrow I’m showing you the exact way I test password reset flows – including the thing I messed up for 6 months before someone corrected me in the comments.
