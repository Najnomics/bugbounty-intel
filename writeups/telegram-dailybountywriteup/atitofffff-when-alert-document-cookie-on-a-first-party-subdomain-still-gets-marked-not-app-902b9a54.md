# When alert(document.cookie) on a First-Party Subdomain Still Gets Marked “Not Applicable”

- **Source URL:** https://medium.com/@atitofffff/when-alert-document-cookie-on-a-first-party-subdomain-still-gets-marked-not-applicable-ee76d7b7bb5d
- **Fetched from:** https://medium.com/feed/@atitofffff
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15044 (id 15044)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
الحمد لله الذي عَلَّمَ بالقلم.. عَلَّمَ الإنسانَ ما لم يَعْلَم.. والصلاة والسلام على خيرِ مُعَلِّمي الناسِ الخير محمد صلى الله عليه وسلم

While hunting on a target under the **Swisscom Bug Bounty program**, I found something that looked pretty exciting at first.

On one of the program’s subdomains let’s say (app.example.com), there was an image upload feature for profile settings. The page said only normal image types were allowed: **PNG, JPEG, and WebP**. So of course, I tried uploading an SVG file with JavaScript inside.

#### Step 1: Uploading the SVG

I made a simple .svg file with this code:

\<svg xmlns="http://www.w3.org/2000/svg"> \<script>alert(document.cookie)\</script> \</svg>

I uploaded it and clicked save. No block, no error, no warning. It just went right through.

#### Step 2: Same Domain, Exposed Cookies, and an Alert

What made it stand out to me was that the file wasn’t on a separate third-party domain — it lived right on the **company’s own subdomain** (cloud.example.com).

When I opened the image link in a new tab, JavaScript ran with no problem. There was no HttpOnly flag on the cookies and no strict protection stopping it, so alert(document.cookie) popped up right in front of me.

At that moment, I thought: *“Okay, the script runs on the official domain and shows cookies. Even if it’s small, it should at least count as something, right?”*

Nope. It got closed as **Not Applicable**.

#### Step 3: Pushing Back and Why It Still Got Rejected

At first, triage closed the report as rejected, saying it was already known and only ran when opening the raw image in a new tab on my own account without a proven impact on another user.

I replied and explained my side clearly: the form only listed PNG, JPEG, and WebP, yet accepted an SVG with code. To me, sending that link to another user isn’t just “self-XSS” because the link is on a domain the user already trusts — and on top of that, there was no HttpOnly, SameSite, or strong CSP to stop cookies from showing up in the alert. I even added a PoC video to show what could happen.

They took 15 days to reply, and still after reviewing the video and my reply, they kept their final decision and closed it explaining that the team was already aware of this behavior and chose not to act on it under their validity rules.

If you enjoyed this write-up or feel like you learned something new from it, I’d appreciate it if you could share it and follow me for more bug hunting stories and technical breakdowns. Let’s connect!

Thanks for reading!
