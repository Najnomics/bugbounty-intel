# Last Week in tech — 5th edition

- **Source URL:** https://medium.com/@azefox/last-week-in-tech-5th-edition-0f559055dcf6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817003024/https://medium.com/@azefox/last-week-in-tech-5th-edition-0f559055dcf6
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6922 (id 6922)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# “AI”

# **Announcing the release of the official PyTorch implementation of SelfDZSR++ and SelfTZSR++!**

This TPAMI 2024 work extends SelfDZSR (ECCV 2022), focusing on real-world super-resolution from dual and multiple zoomed observations. Key enhancements include patch-based optical flow alignment for better data pair alignment, Local Overlapped Sliced Wasserstein (LOSW) loss for improved visual results, and a progressive fusion scheme for multiple zoomed observations. Evaluated on a larger iPhone dataset and triple zoomed images, this release also includes extensive ablation experiments. Check it out on GitHub and start enhancing your super-resolution tasks! 

[Source](https://github.com/cszhilu1998/selfdzsr_plusplus?utm_source=tldrai)

# Introducing FlexiFilm: A Diffusion Model for Long and Consistent Video Generation

Generating long and consistent videos has emerged as a significant yet challenging problem. While most existing diffusion-based video generation models, derived from image generation models, show promising performance for short videos, their simple conditioning mechanism and sampling strategy — originally designed for images — cause severe performance degradation when adapted to long video generation, leading to temporal inconsistency and overexposure. To address this, we introduce FlexiFilm, a new diffusion model tailored for long video generation. Our framework incorporates a temporal conditioner to establish a more consistent relationship between generation and multi-modal conditions, and a resampling strategy to tackle overexposure. Empirical results demonstrate FlexiFilm generates long and consistent videos, each over 30 seconds in length, outperforming competitors in both qualitative and quantitative analyses.

[source](https://y-ichen.github.io/FlexiFilm-Page/?utm_source=tldrai)

# Emerging Patterns in AI Acquisitions: Microsoft and Amazon’s Strategic Moves

A couple of months ago, an audience at a tech conference in San Francisco watched Bloomberg’s Emily Chang interview Reid Hoffman. She inquired about Microsoft’s hiring of the team behind Inflection, a would-be OpenAI competitor that Hoffman co-founded. This move, essentially an acquisition in everything but name, appeared to be designed to avoid antitrust scrutiny. Microsoft, where Hoffman serves as a board member, not only hired most of Inflection’s employees but also licensed the startup’s technology in a manner seemingly intended to satisfy its investors.

During the interview, Hoffman predicted that the Inflection scenario would become a “pattern” for future AI deals. This prediction is now unfolding. Last Friday, Amazon announced it is hiring most of the team behind Adept, another potential OpenAI competitor. Adept had raised approximately $400 million from top-tier investors to develop what CEO David Luan described as “a new type of giant model that turns natural language into actions on your machine.”

# “Security”

# CocoaPods Vulnerabilities Expose Thousands of macOS and iOS Apps to Supply-Chain Attacks

Long-undetected vulnerabilities left thousands of macOS and iOS apps vulnerable to supply-chain attacks, compromising millions of users. Fixed last October, these flaws were in a “trunk” server managing CocoaPods, a repository for Swift and Objective-C projects. EVA Information Security discovered the issues, stemming from an insecure verification email mechanism. Attackers could inject malicious code, gaining access to sensitive user data. Specific vulnerabilities included URL manipulation (CVE-2024–38367), control over abandoned pods (CVE-2024–38368), and code execution on the trunk server (CVE-2024–38366). These findings emphasize the critical need for enhanced security in app development supply chains. [source](https://arstechnica.com/security/2024/07/3-million-ios-and-macos-apps-were-exposed-to-potent-supply-chain-attacks/?utm_source=tldrinfosec)

# Twilio Confirms Data Breach After Hackers Leak 33M Authy User Phone Numbers

Twilio has confirmed a data breach after hackers leaked 33 million phone numbers associated with the Authy app. The ShinyHunters hackers announced the leak on the BreachForums website in late June, revealing account IDs and some non-personal data as well. Twilio’s security alert explained that an unauthenticated endpoint allowed access to the data, which has since been secured. While there’s no evidence of further system access or other sensitive data being compromised, Twilio urged Authy users to update their security and remain vigilant against phishing and smishing attacks.

[source](https://www.securityweek.com/twilio-confirms-data-breach-after-hackers-leak-33m-authy-user-phone-numbers/?utm_source=tldrinfosec)
