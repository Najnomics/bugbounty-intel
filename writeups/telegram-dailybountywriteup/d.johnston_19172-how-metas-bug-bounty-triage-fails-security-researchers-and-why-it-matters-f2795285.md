# How Meta’s Bug Bounty Triage Fails Security Researchers — And Why It Matters

- **Source URL:** https://medium.com/@d.johnston_19172/how-metas-bug-bounty-triage-fails-security-researchers-and-why-it-matters-7dc3d8d56b16?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905085215/https://medium.com/@d.johnston_19172/how-metas-bug-bounty-triage-fails-security-researchers-and-why-it-matters-7dc3d8d56b16
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9891 (id 9891)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How Meta’s Bug Bounty Triage Fails Security Researchers — And Why It Matters

**TL;DR:** Meta’s automated bug bounty triage system is deeply flawed. It falsely classifies any report that mentions loopback addresses (like 127.0.0.1 or “localhost”) as an SSRF vulnerability, locks the report, and demands irrelevant proof. This has made it nearly impossible to report several critical client-side security vulnerabilities. I’m publishing this so others don’t waste time getting ignored.

**What Happened**

I recently discovered multiple vulnerabilities on Facebook’s signup flow — the part of the platform that often gets the least security testing, as most researchers focus on authenticated areas. Among these issues:

- A **host header injection** that impacted the Referer and Permissions-Policy headers.
- A **Content-Security-Policy (CSP) misconfiguration** that allowed scripts from 127.0.0.1.
- A **script injection vector** that, while blocked by a nonce, exposed an architectural weakness.

Each of these is non-trivial and potentially severe in the right context.

So I submitted them. But what happened next exposed a serious flaw in Meta’s own infrastructure — not in the application, but in the **bug bounty triage system itself.**

**The Auto-Rejection Nightmare**

Every time I submitted a report that mentioned 127.0.0.1 — even as a **string in a Content-Security-Policy directive** — it was automatically flagged as an SSRF. The report was locked, and I was forced to fill out their SSRF form to proceed. That form only accepts reports if you:

1. Use their internal SSRF test tool (which doesn’t apply to CSP bugs).

2\. Prove a hit count.

3\. Confirm the User-Agent contains “facebookexternalhit.”

None of that applied. My bug wasn’t SSRF.

The result? The report would either:

- Get ignored entirely,
- Get closed for not meeting SSRF criteria,
- Or damage my reputation by increasing my “noise score.”

And all because I dared to mention a localhost address in a legitimate report.

**Why This is a Security Problem**

This isn’t just a bad UX — it’s a **security issue in Meta’s own bug bounty intake.**

- It **discourages researchers** from fully explaining their findings.
- It **silently filters out valid reports** without a single human eye seeing them.
- It **punishes transparency**, pushing people to withhold key details just to get through the automated system.

And worst of all? **Many critical vulns are only exploitable via localhost** (e.g. developer misconfig, Electron apps, loopback attacks, extension abuse). Meta’s system effectively bans them from ever being reported.

**What Meta Said**

I tried reporting this triage problem itself — and even that got rejected as an SSRF.

Their reply boiled down to:

*“Some of our features make outbound requests to arbitrary hosts. We have protections in place. Unless you can prove internal access, we don’t consider this a security risk.”*


But this response missed the point: **the problem wasn’t SSRF.** It was that real vulnerabilities couldn’t be reported *because* the system refuses to accept anything that includes 127.0.0.1. That’s dangerous.

**What Finally Got Through**

Out of multiple reports, three were eventually accepted — only after stripping every mention of localhost, restructuring wording, and submitting through alternate channels.

Imagine being a new researcher and hitting this wall. You’d quit.

**Final Thoughts**

Meta is one of the largest, most well-funded tech companies in the world. Their bug bounty program should reflect that. Researchers should be encouraged to report edge case vulnerabilities — not punished for submitting them clearly.

**Automated misclassification of reports is a security bug.**

If Meta wants to maintain a strong security posture, they need to fix their own intake process. Right now, it’s actively silencing the very people trying to help.

I hope this story helps others — and gets Meta to take this problem seriously.

If you’re a researcher who has faced something similar, I’d love to hear from you. You’re not alone.

-Derek Johnston

Founder, LTH Cybersecurity
