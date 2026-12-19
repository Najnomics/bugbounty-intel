# The Dark Side of Bug Bounties

- **Source URL:** https://medium.com/@justas_b1/the-dark-side-of-bug-bounties-how-hackerones-ruthless-triage-team-took-down-real-cybercriminal-s-0f4464632afe?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251009233138/https://medium.com/@justas_b1/the-dark-side-of-bug-bounties-how-hackerones-ruthless-triage-team-took-down-real-cybercriminal-s-0f4464632afe
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11184 (id 11184)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Dark Side of Bug Bounties: How HackerOne’s Ruthless Triage Team Took Down Real Cybercriminal(s)

And what can we learn from Hacker#1’s approach to CoC rule enforcement.

(Disclaimer: article contains AI generated media)

When you think of bug bounties, you picture hoodie-clad hackers quietly earning rewards for making the internet safer.

But beneath that glossy surface lies a darker reality - one where greed, ego, and outright criminality sometimes creep into the game.

In a world built on trust and ethics, a few bad actors tried to twist the rules for profit.

This is a story about HackerOne’s triage team — part detective and part executioner, hunted down the cybercriminals who thought they could play the system.

## The Unrealistic Scenario

Imagine a hypothetical situation: a HackerOne support officer receives a Code of Conduct violation report from a very large European company.

Apparently, one of their self-hosted GitLab instances is **being “stress-tested” by a HackerOne “researcher.”** The company has received something that looks suspiciously like a veiled threat - maybe even an extortion attempt — but the **details are still unclear**.

The threat is in broken German, it says something like “your security is very good, with automatic scaling, etc.” Clearly not a movie reference.

Suddenly, the H1 mediation hero jumps into action and collides with an unforgiving reality: an “ethical hacker” is exploiting what appears to be a zero-day, **unauthenticated DoS vulnerability**, paired with GitLab’s shared runners, to perform unauthorized “tests” on multiple companies.

It gets worse. The H1 detective discovers that **more than twenty “tests”** have been carried out on GitLab self-hosted instances belonging to elite universities — MIT, Cambridge, Oxford, Harvard — as well as billion-dollar corporations and even military organizations.

Each “test” has photo evidence with timestamps and project pipelines — **undeniable proof of stealthy DoS attacks**. GitLab’s own infrastructure, turned into a weapon.

The attacks could’ve been carried out over days, weeks or even months. Tens of thousands or even hundreds of thousands of free runner minutes needlessly wasted.

Millions of dollars in damages — labor & opportunity costs, reputational hit, and even emotional distress.

**And worse still**: a .txt file is uncovered containing a suspicious list that appears to log the number of hours each GitLab instance was “tested” for.

```
https://gitlab.ailab.airbus.com - 2025–09–19 - ~2hrs - node fail rate 50%+
https://gitlab.esa.int - 2025–09–12 to 2025–09–17 - ~3hrs
https://gitlab.cern.ch - ~6 days
https://git.hilti.com/users/sign_in - ~10hrs
https://gitlab.developers.cam.ac.uk/explore/ - ~20hrs
https://gitlab.srce.hms.harvard.edu/ - ~12hrs
https://salsa.debian.org/public - ~3+ hrs
https://git.drupalcode.org/project/drupal - 1.5hrs
https://gitlab.gnome.org/ - 12hrs
https://git.everymatrix.com/users/sign_in - ~27hrs
https://gitlab.freedesktop.org/explore/groups ~10hrs
https://innersource.soprasteria.com/ - ~3hrs
https://git-ext.ecd.axway.com/users/sign_in - ~1.5hr
https://gitlab.dnm.radiofrance.fr - ~2hr
```
No one knows for sure if the list is real or not. There’s also a photo that seems to confirm [the 6 day DoS attack](https://cern.service-now.com/service-portal?id=service_status_board&spa=1&tab=incidents).

One thing is certain — Gitlab and their enterprise customers have to be informed immediately.

Without hesitation or warning, the modern Raskolnikov is **permanently banned** and swiftly brought to justice. It is clear that more than six counts of unsafe testing result in a permanent platform ban.

The small-minded criminal is caught red-handed by HackerOne’s tireless professionals. **Who else but a fool** leaves such a neat trail of evidence behind?

Further, we will explore what H1 could have done wrong and what not to do in situations like this.

## Lesson #1: Do Not Negotiate

It’s obvious that if you surrender to criminal’s demands, the situation inevitably gets worse. Here’s a hypothetical scenario of what could have happened if H1 tried to negotiate:

H1 support sends a friendly email, asking the tester to stop testing:

But the scum doesn’t stop.

What H1 gets in response is a nasty email that results in an even more evil extortion attempt. The last thing you want to do is respond with something like:

It’s good that H1 instantly banned the evil-doer without rationalizing. And didn’t use AI chatbot for urgent cases like this.

After all, so many rules have already been broken — no reason to let the circus **go on for twelve more hours**.

## Lesson #2: Do Not Rationalize

The last thing you want to do is apply a limp-wristed punishment like suspension, for something that deserved at least 10 permanent bans.

And if you do, don’t let the investigation continue for too long. Or people might suspect you.

Worse yet, **they might think you’re also a criminal.**

Especially if “the investigation” lasts for nearly 2 weeks.

## Lesson #3: Keep Communication Minimal Or Close It Entirely

Every message you exchange is evidence and can be used to manipulate or escalate the situation. Extended back-and-forth can be interpreted as negotiation, which may encourage more demands.

If H1 didn’t ban the perpetrator quick enough, it would’ve made the situation even worse.

The attacker could’ve played a victim or used other tricks.

## Aftermath

GitLab wasted no time in posting **a public statement and informing affected companies**. It was the least they could do — anything less would have been **very unprofessional.**

Gitlab has delivered a fix in just three days, coincidentally matching the industry standard for **high severity**, actively exploited vulnerabilities.

HackerOne also published a public writeup about the incident, describing it in meticulous detail and **omitting nothing**.

## Conclusion

If H1 hadn’t responded quickly enough, the situation could have gotten much worse.

Fortunately, the tester, used his real name and IP address and carelessly left a mountain of evidence behind.

H1 staff acted swiftly and heroically, resulting in a rapid defusal of the situation. No one can accuse HackerOne of being **infested with criminals and small-time fraudsters**!

**Disclaimer:** This is a completely fictional story. Any similarities to real people or events are purely coincidental.
