# Exposing Secrets in Public Repositories Using GitLeaks

- **Source URL:** https://medium.com/@amitgy04/exposing-secrets-in-public-repositories-using-gitleaks-a-bug-bounty-learning-experience-bfbbd9e1310a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261107135944/https://medium.com/@amitgy04/exposing-secrets-in-public-repositories-using-gitleaks-a-bug-bounty-learning-experience-bfbbd9e1310a
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10476 (id 10476)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔐 Exposing Secrets in Public Repositories Using GitLeaks: A Bug Bounty Learning Experience

“Even when a report is marked duplicate, the journey to finding it can still teach a lot.”


## 🧭 Recon Tip: Don’t Ignore GitHub in Bug Bounty

When you’re starting your recon on a bug bounty target, always check whether the organization maintains any public GitHub repositories. Many researchers skip this — but it’s often a goldmine.

## Get Amitishacked’s stories in your inbox

Join Medium for free to get updates from this writer.

During your reconnaissance:

- Look for repositories linked from the target’s website, HackerOne program, or public GitHub profile.
- Once you’ve found them, run secret-scanning tools to check if anything sensitive — like **API tokens**, **private keys**, or **access credentials** — has been accidentally committed.

That’s exactly where my recent findings began.

## 🎯 What I Discovered: Secrets in Plain Sight

While reviewing two public repositories belonging to in-scope bug bounty programs, I identified:

- 🔐 **Private keys** exposed in plaintext files and commit history
- 🔑 **API tokens and secrets** hardcoded in test configurations
- 📁 Secrets stored in folders named `test`, `resources`, or `dev`, yet following real-world patterns

These secrets, if ever tied to production systems, could allow attackers to:

- Access internal APIs
- Impersonate trusted devices or services
- Decrypt sensitive communications
- Inject malicious code via the software supply chain

## 🧠 The Tool: GitLeaks

To aid my discovery process, I used **GitLeaks**, an open-source tool designed to detect hardcoded secrets in Git repositories, including historical commits.

### Example command I used:

`gitleaks detect --source=https://github.com/organization/repo-name`
GitLeaks uses pattern-based detection (regex rules) to identify secrets like:

- `PRIVATE_KEY`
- `AWS_SECRET_ACCESS_KEY`
- `BEGIN RSA PRIVATE KEY`
- Bearer tokens, OAuth secrets, and more

You can run it against local clones or directly scan remote URLs.

## 🕵️♂️ The Discovery

By running GitLeaks against public GitHub repositories that were in scope for bug bounty programs, I detected multiple instances of:

- **Private Keys** exposed in plaintext within the codebase or commit history
- **API Tokens and Client Secrets** hardcoded in test files
- Keys included under testing folders but with names, structures, and patterns resembling production credentials

These were exactly the kind of issues that, in a real-world attack scenario, could lead to:

- Unauthorized access to APIs
- Impersonation of devices or services
- Tampering with encrypted data or software packages
- Potential supply chain attacks if the keys were linked to firmware, certificates, or deployment systems

Although I couldn’t proceed further due to hardware limitations on the target, exposures like these are often the first step toward real-world exploits. Even if not immediately usable, such secrets reveal structure and context that attackers can build on — making them important to report, regardless of direct exploitation.

## 🧾 Reporting the Vulnerabilities

I responsibly disclosed both issues through HackerOne under their respective bug bounty programs. The reports were reviewed by program analysts and were eventually **marked as duplicates** — as the same vulnerabilities had already been reported earlier by other researchers.

## 📝 Report Outcome: Marked as Duplicate, But Still a Win

While it was slightly disappointing to not receive a recognition for these valid findings, the outcome still meant a lot.

✅ Being marked as a duplicate still means the issue **was real and important**

🧭 It validated that I was looking in the **right places**, using the **right tools**, and following the **right process**


This experience not only sharpened my technical skills but also strengthened my mindset. Bug bounty isn’t just about rewards — it’s about learning, discipline, and responsible disclosure.

## 🔐 Lessons for Developers

If you’re a developer, here are a few key takeaways:

- ❌ Never commit secrets directly into code — even in testing files
- 🔐 Use a `.gitignore` file to exclude `.pem`, `.env`, `.key`, or any file with credentials
- 🔄 Rotate keys if they’ve ever been exposed
- ✅ Integrate secret-scanning tools (like GitLeaks or GitGuardian) into your CI/CD pipelines
- 🧽 Use `git filter-repo` or GitHub’s built-in tools to scrub secrets from commit history

## 🛡️ Disclaimer

This article reflects my personal experience and observations during independent security research. The issue was reported responsibly to the vendor, and no exploit code or sensitive data has been shared. The content is intended for educational and awareness purposes only.

👉 Hit that **clap**, leave a comment, or follow for more simplified, real-world cybersecurity insights.
