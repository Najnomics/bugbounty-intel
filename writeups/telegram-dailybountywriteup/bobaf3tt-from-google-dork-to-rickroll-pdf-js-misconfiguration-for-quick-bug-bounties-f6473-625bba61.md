# From Google Dork to Rickroll

- **Source URL:** https://medium.com/@BobaF3tt/from-google-dork-to-rickroll-pdf-js-misconfiguration-for-quick-bug-bounties-f6473a2bdda4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251002154350/https://medium.com/@BobaF3tt/from-google-dork-to-rickroll-pdf-js-misconfiguration-for-quick-bug-bounties-f6473a2bdda4
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11147 (id 11147)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From Google Dork to Rickroll: PDF.js misconfiguration for quick Bug Bounties

I’ve seen plenty of posts about **PDF.js** on Medium. People write about CVEs, sensitive information leaks, reconnaissance, but I believe nobody has mentioned a ridiculously trivial PDF.js misconfiguration that turns into delicious low-hanging fruit 🍊

Using simple **Google dork** or recon scripts like **GAU** you can find public misconfigured endpoints, point them at *(almost)* any externally hosted **PDF** *(or even internal URL…)*, render attacker-controlled content inside a trusted corporate domain, and collect a tidy bug bounty️.💸💸💸

## Why this is tasty low-hanging fruit

- **Easy to discover**: a small Google dork or a `gau` scan finds dozens of endpoints. No deep fuzzing required. I could even find it on one of the most famous car company domains, unfortunately this subdomain was out of scope 😕
- **Minimal skills needed**: host a pdf, craft a URL, and load it in the victim’s viewer. You can even use a pdf from another website. In my bug report I used a PDF file with Rick Astley lyrics from a random website, which was happily accepted.
- **High impact vectors**: potential SSRF (haven’t tried that one) , social engineering, potentially DoS another endpoint if there is no rate-limit. However, our main idea about this bug is brand abuse.
- **Traffic & trust**: the PDF is displayed under the company’s domain — more convincing than an off-domain phishing page.

## Discovery and exploitation

- **Google dorks:**
*inurl:”/web/viewer.html?file=”
inurl:”viewer.html?file=”
inurl:”viewer.html”
inurl:”pdfjs”
inurl:”pdf-js”
inurl:”pdf.js”*
- Run **gau**
 or similar against the target and grep for `viewer.html`
- **Shodan search**: http.html:”/web/viewer.html” / http.title:”PDF.js viewer”

### PoC:

*https://victim.com/web/viewer.html?file=https://attacker.com/poc.pdf*

This is how you should setup your PDF.js:

and this how you shouldn’t:

You can try SSRF-style fuzzing against the `file=` parameter — you might uncover something more interesting. Drop a comment below if you managed to turn it into a P1.

## Moral of the story

Yes — most of you will spot a `file=` parameter during recon, it’s not hidden. This writeup is less about discovery and more about how often admins don’t bother to configure something as trivial as PDF.js correctly. There are hundreds of misconfigured endpoints. In short: a feature becomes a bug, which can be abused by attackers to send QR phishing emails, because someone skipped the basic checks.

If you enjoyed this and you are looking for an **interesting IT job** (so you can stop living off bug bounties and buy a proper espresso machine☕), check out **@jobrionbot** — a free **Telegram** bot that i build. We are scraping IT jobs from hundreds of sources and keep them in database. The bot helps you to browse this database using set of useful filters. Thank you!
