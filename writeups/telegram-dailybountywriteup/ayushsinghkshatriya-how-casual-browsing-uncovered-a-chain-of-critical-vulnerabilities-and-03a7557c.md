# How Casual Browsing Uncovered a Chain of Critical Vulnerabilities (and What I Did Next)

- **Source URL:** https://medium.com/@ayushsinghkshatriya/how-casual-browsing-uncovered-a-chain-of-critical-vulnerabilities-and-what-i-did-next-f55b5eb9ec4e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250531181220/https://medium.com/@ayushsinghkshatriya/how-casual-browsing-uncovered-a-chain-of-critical-vulnerabilities-and-what-i-did-next-f55b5eb9ec4e
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9788 (id 9788)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How Casual Browsing Uncovered a Chain of Critical Vulnerabilities (and What I Did Next)

Cybersecurity isn’t always glamorous. Sometimes, it’s late nights at your desk, Burp Suite humming in the background, and your mom calling you to help with groceries. That’s how it began for me this summer — I had just wrapped up a few certification courses and was deep into learning real world vulnerability testing. With the summer break offering me some flexibility, I decided to put my skills into practice on a real website. I wanted more than just labs — I wanted hands-on, ethical analysis. So I picked a publicly accessible site, kept it completely non-intrusive, and began exploring.

I started by casually exploring the exposed API endpoints of a WordPress-based website. Nothing intrusive — just passive enumeration. Within a few minutes, I noticed the public REST API was responding to unauthenticated requests. The site handed over structured user data freely: admin names, roles, and metadata that really shouldn’t have been exposed. I knew right away this wasn’t just a misconfiguration — it was a door wide open.

My curiosity paid off further when I located a public backup file containing full database credentials. At that point, I had to step back — not because of the risk, but because my mom needed help moving the plants to a new location. Seriously. Balancing packet inspection and family life isn’t as dramatic as the movies, but it’s the reality for learners like me.

Once I got back to my desk, I dove deeper. I got so immersed in tracing endpoints, testing inputs, and validating headers that I completely lost track of time. What started as a quick 2-hour session quietly turned into 6, and then into 9, and by the time I looked at the clock, it was past 10 PM. That’s the thing about cybersecurity: when you’re in the zone, time just disappears. I returned to discover the login form lacked proper rate-limiting — allowing multiple attempts before any kind of block. A simple time-delay payload confirmed a SQL injection vulnerability, and reflected script input hinted at a possible XSS flaw. Even the password reset endpoint had zero CAPTCHA or brute-force control.

I wrapped it up by inspecting the site’s HTTP headers, which revealed missing protections like `Strict-Transport-Security` and exposed backend software versions — all low-hanging fruit for attackers. What made this experience valuable wasn’t just finding issues — it was connecting the dots. I didn’t follow a checklist. I followed the logic of how systems behave when stressed, misconfigured, or forgotten. That mindset is what turns a student into a practitioner.

This also pushed me to take documentation more seriously. Writing the responsible disclosure report — clearly, respectfully, and technically — taught me how to communicate risk to non-technical stakeholders. That’s a skill every security analyst needs, not just the technical ones.

Instead of sitting on it, I documented everything: proof of concept, screenshots, risks, and solutions. I wrote a full responsible disclosure report and sent it to the organization — not to brag, but to help. That’s what ethical hacking means.

This experience reminded me: even from your bedroom, even with interruptions, you can contribute to security in the real world. I didn’t exploit, I didn’t go public, and I didn’t overstep — I just wanted to help fix what was broken.

I always believed in cybersecurity: curiosity matters. Your voice matters. But your **ethics** matter more than anything.
