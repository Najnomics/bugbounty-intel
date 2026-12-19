# Silence After Security.txt

- **Source URL:** https://medium.com/@d.johnston_19172/silence-after-security-txt-when-a-promise-to-report-is-ignored-9efc2741f7a4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251219193021/https://medium.com/@d.johnston_19172/silence-after-security-txt-when-a-promise-to-report-is-ignored-9efc2741f7a4
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11314 (id 11314)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Silence After Security.txt: When a Promise to Report Is Ignored

I’ve been scanning for web vulnerabilities as part of my bug-hunting routine. Lately I focused on sites that publish a `security.txt`—the file that’s supposed to tell researchers who to contact and how to report a vulnerability responsibly.

What surprised me: when I reported XSS and other low-to-medium issues, roughly half of the sites fixed the problem quietly and never acknowledged my report. They had the paperwork — `security.txt`—but not the process.

## What `security.txt` promises (in theory)

At `/.well-known/security.txt`, orgs list:

- A **contact** for security reports
- A link to a **vulnerability disclosure policy** or program
- Optional items like **encryption keys** or a **disclosure timeline**

The intent is simple: make reporting easy, set expectations, and acknowledge the people who help you.

## What I actually did

Targeted only sites with `security.txt`, and ran **lightweight, non-destructive** checks for common issues (reflected XSS, open redirects, insecure file handling). For each confirmed finding I:

1. Wrote a concise report with impact and repro steps
2. Sent it to the address listed in `security.txt`
3. Logged responses and re-checked later for fixes

**By the numbers (N = 9):**

- Confirmed issues: XSS, open redirect, insecure file upload
- Fixed quietly (no reply): \~50%
- Fixed **and** acknowledged: \~25%
- No fix / no reply: \~25%

*Mini-case: One site publicly advertises cash rewards. They fixed within 24 hours — then went silent. No acknowledgement, no ticket, nothing.*


## Why the silence hurts

- **Trust:** Publishing `security.txt` signals openness. Silence looks like checkbox compliance.
- **Operational risk:** Without receipts and status updates, teams can’t deduplicate reports or confirm fixes across environments. Bugs can linger or regress.
- **Legal clarity:** Researchers need to know whether testing is authorized, what timelines apply, and whether safe harbor is in place. No response = ambiguity.
- **Researcher fatigue:** Time and recognition matter. If helpful reports disappear into a void, people will stop sending them.
- **Breaks disclosure:** Communication is the glue. Without it, researchers can’t coordinate timelines, share details responsibly, or validate that risk is actually remediated.
- **Breaks the disclosure process:** Communication is the backbone of responsible disclosure. When it stops, the entire system breaks down — researchers lose trust and stop reporting, leaving future vulnerabilities undiscovered or unreported. Organizations lose visibility into real threats, weaken their operational security, and risk recurring exploits because lessons aren’t documented or shared. In the long run, silence doesn’t just end a conversation — it undermines the cooperative security model the internet depends on.

## A practical checklist for organizations

If you publish `security.txt`, make it useful:

- ✅ **Monitored contact:** Use an inbox that’s actually monitored and answered.
- ✅ **Clear policy:** State disclosure timelines (e.g., acknowledge in 3 business days; triage in 7–10; fix ETA varies by severity).
- ✅ **Auto-reply + ticket #:** Immediately confirm receipt with a reference ID.
- ✅ **Status updates:** Communicate stages (Received → In triage → Fix planned → Fixed).
- ✅ **Safe harbor:** Offer plain-language legal protections for good-faith testing.
- ✅ **Recognition:** Maintain a Hall of Fame or “Thanks” page for those who opt-in.

## What good looks like (example flow)

1. Auto-reply with ticket # in minutes
2. Human acknowledgement in ≤3 business days
3. Triage decision in ≤10 business days (severity + whether reproducible)
4. Periodic updates until fix + request for retest
5. Optional public thank-you and coordinated disclosure

## Closing / ask

`security.txt` is a small, low-friction promise. When vendors publish it but ignore reports, the promise rings hollow—and the internet stays riskier than it needs to be. If you manage a site, **test your reporting pipeline today**. Make sure messages aren’t landing in spam or an unmonitored inbox. If you’re a researcher, **be concise, include clear repro steps, and keep a simple contact log**—and don’t be afraid to nudge politely.

Have you seen similar silence after sending a report through `security.txt`? I’d love to hear your experience in the comments.

— **Derek Johnston (LTH Cybersecurity)**

Visit: [lthcybersecurity.com](https://lthcybersecurity.com)
