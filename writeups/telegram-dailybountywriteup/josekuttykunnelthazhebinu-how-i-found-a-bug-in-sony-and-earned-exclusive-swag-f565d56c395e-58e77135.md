# How I Found a Bug in Sony and Earned Exclusive Swag!

- **Source URL:** https://medium.com/@josekuttykunnelthazhebinu/how-i-found-a-bug-in-sony-and-earned-exclusive-swag-f565d56c395e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250126145607/https://medium.com/@josekuttykunnelthazhebinu/how-i-found-a-bug-in-sony-and-earned-exclusive-swag-f565d56c395e
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8574 (id 8574)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found a Bug in Sony and Earned Exclusive Swag!

Hello, amigos!

It’s been almost a month since I last wrote an article — I was busy with some personal matters.

I’ve been thinking about sharing my experience of how I found a bug in Sony’s system and was awarded a place in their Hall of Fame, along with some cool swag.

So, let’s begin!

I had been trying to hunt a valid bug on Sony for quite a while, but my previous report turned out to be a duplicate. However, I didn’t let that discourage me. One day, I decided to test again — this time with the aim of earning some swag!

I started testing various subdomains but faced significant challenges in finding an entry point. To tackle this, I enumerated all the subdomains using multiple sources and ran vulnerability scanners to look for any easy wins. Unfortunately, I wasn’t finding anything useful.

After trying and failing with all the automated tools, I decided to shift my focus to manual testing. Manual testing often yields better results, and my first method is google dorking.

After some analysis, I came across an interesting parameter named error. This caught my attention, and I knew it was worth digging deeper. The url was like this:

*https://target.com/my/login/errormessage?error=*

I tried the text injection and when I added the injection text it was not reflecting the way I expected, then I encoded the text and when submitted it was reflecting in the page in the format as expected.

I knew this alone wouldn’t be enough to ensure the report gets triaged, so I aimed to increase the impact. I decided to test one of my favourite vulnerabilities — HTML injection.

To my surprise, the h1 tag was successfully rendering on the page! Encouraged by this, my next step was to confirm if I could inject an image on the vulnerable endpoint. To my delight, that worked as well.

I created a proof-of-concept (PoC) image demonstrating the vulnerability with the injected image.

The truth is, I’m not a pro at finding XSS vulnerabilities, even though I’ve discovered quite a few cross-site scripting bugs in the past. However, since I had already confirmed HTML injection on this endpoint, I decided to test for some basic XSS.

I started with the classic \<script>alert(‘xss’)\</script> payload, and to my surprise, it was getting triggered! Excited by this, I created a payload to reflect document.cookie and tested.

To my surprise that worked and the cookies were getting reflected!!!

I knew this was more than enough to report the issue on HackerOne. Without wasting any time, I carefully crafted a detailed report, including all the information, proof of concept (PoC), and supporting evidence.

A couple of days later, the team triaged my report and marked it with a medium severity rating of 4.7.

They requested me to confirm the IP I used during testing and provide some additional details. I promptly shared the necessary information with them.

A couple of days later, I received an exciting message — they had fixed the issue and were rewarding me with exclusive Sony swag!
