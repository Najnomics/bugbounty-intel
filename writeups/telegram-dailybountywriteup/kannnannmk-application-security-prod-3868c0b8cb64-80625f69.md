# Interview joke 1

- **Source URL:** https://medium.com/@kannnannmk/application-security-prod-3868c0b8cb64?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240913151303/https://medium.com/@kannnannmk/application-security-prod-3868c0b8cb64
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7121 (id 7121)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Interview joke 1: Application Security (Prod. Sec) interviews are becoming joke (Security Engineers are trolled and wasted by companies) Part 1

I had a chance to attend a couple of interviews recently for two different company

1. A Payments company
2. Log Analytics product companies.

**Interview 1 (Payments company):**

Let's go with list of things that went wrong during this interview.

This company has people across the globe but have an entity in India with a different name. It was a 60-minute interview, during the first round I was interview by someone from DevOps, who has minimal to no experience in Application Security or Cyber Security overall.

There were around 15 questions asked, few of the questions below didn’t make any sense

1. How would you perform DDOS with BurpSuite? (I was like is it a legit question or a troll, BurpSuite is not a powerful tool for DDOS attack even with intruder and additional, Burp is never recommended for DDOS)
2. Experience Network Segmentation / VPN Assessment? (Not sure how is it a part of Product / AppSec? This is controlled through Cloud Security Services by an Infrastructure / Cloud Security Engineers, this is something shouldn’t be handed over to AppSec), I said No as my answer as the question itself didn’t make any sense (I know IAM Access Analyzer and few other services exist, but they are not something used by Application Security Engineers)
3. There were other basic questions like CSRF, SQLi, etc., other questions about tools I have used for vulnerability management (Yes, I have used a greater number of tools than what they mentioned in their job description)
4. Container Security and PR dependency analysis (CIS benchmarks were way to go for Container Security, SBOM for dependency), btw Container Security wasn’t part of their job requirements
5. There were plenty other questions like PrivEsc detection, logging, HIPAA (Although it wasn’t used in their company) etc., pretty much answered all the questions
6. Do you configure WAF? (I review rules and provide ruleset to Infrastructure team to implement it in an ongoing working session, nope I don’t touch WAF, it wasn’t necessary for me to put hands into it, I just need it to be implemented)

I was expecting positive interview feedback at the end, surprisingly it came out negative without any reason. I have called up recruiter and told, this interview wasn’t tough still no idea why wasn’t selected, I also pointed out that I have been interviewed by someone who was never a part of Security Engineering, it was hard to understand whether the interviewer actually understood depth of my answer or skills, still unclear why did he reject me.

This is one of those few interviews where I felt my time got wasted (To be continued in Part 2 for next interview, that involves a CTF
