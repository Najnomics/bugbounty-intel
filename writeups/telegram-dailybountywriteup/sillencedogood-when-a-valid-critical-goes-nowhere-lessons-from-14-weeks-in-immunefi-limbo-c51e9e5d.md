# When a Valid Critical Goes Nowhere

- **Source URL:** https://medium.com/@sillencedogood/when-a-valid-critical-goes-nowhere-lessons-from-14-weeks-in-immunefi-limbo-7764039316a2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250827081759/https://medium.com/@sillencedogood/when-a-valid-critical-goes-nowhere-lessons-from-14-weeks-in-immunefi-limbo-7764039316a2
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10601 (id 10601)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# When a Valid Critical Goes Nowhere: Lessons from 14 Weeks in ImmuneFi Limbo

*Foreword: This is not an encomium of ImmuneFi, nor is it intended as condemnation. I write this article as constructive feedback, and in the hopes that the wider web3 security research community can benefit. ImmuneFi is a significant improvement on many other security platforms, and its staff have generally been professional and respectful towards me and others I know. Many projects on ImmuneFi do pay fairly, and I know first-hand the system can work. But sometimes it doesn’t.*

Back in May I submitted a critical report on ImmuneFi for a project (who shall remain nameless) boasting a generous 7-figure max payout. Within 2 days the project responded, closing the report as invalid. They cited a brief technical reason that had **NOTHING** to do with the report’s substance. At the time I naively thought:

“Okay, this is just a misunderstanding. Either the project didn’t bother reading the report, or they were on a completely different planet when they did. No matter. I’ll call in the ImmuneFi mediation cavalry and this will all be cleared up in a week or two.”


Little did I know this would be the start of a 14-week slog, ultimately ending up with nothing.

Firstly, it took 2+ weeks from my initial request for ImmuneFi to officially start the mediation proceedings (even with me following up multiple times in the report thread, with their Community Support Manager in Discord and with their “Hacker Success” rep on X). The project remained absolutely silent during this time, and ImmuneFi did very little to further engagement.

Fast forward another month and ImmuneFi mediation is now concluded, confirming my report is **indeed a valid critical**, eligible for a minimum critical payout. Still crickets from the project. After following up twice over the next two weeks, ImmuneFi suddenly notifies me over the weekend that the project has **completely** changed how they view the report. Now 2 months after the original submission and 2 weeks after a valid mediation ruling from ImmuneFi, the project has had a come to Jesus moment. They now believe the report would have been valid, but it’s actually a duplicate. So sorry.

It is disappointing to note that ImmuneFi didn’t seem to care about the project completely changing their rejection reason 2 months in (and conveniently **after** the confirmed mediation). Nevertheless ImmuneFi, to their credit, did call the project’s bluff and asked for evidence of this alleged duplicate. Let’s also bear in mind that for several key technical reasons I won’t get into here, I have strong reason to believe the claim of a duplicate was extremely unlikely (aside from the suspect timing).

Nevertheless I waited patiently for another 30 days, until the project reached the 30-day no-contact threshold, and got hit with a 7-day warning before being “paused” on the platform. Another 7 days later, I follow up with ImmuneFi and enquire if the project has been removed from the platform and what will happen to the status of the report. I was assured the project is now “paused” and can’t receive any new submissions until they resolve all outstanding reports. But beyond pausing a BBP, ImmuneFi actually has no enforcement mechanisms in place for most projects, and bad-faith actors clearly don’t care about being booted from the platform, if it means avoiding a fair resolution of a critical report.

It is worth noting that ImmuneFi support was generally professional and responsive during this period, but they were also completely happy to leave my case rotting, without me proactively following up. ImmuneFi could greatly improve security researchers’ trust in their platform by enforcing their vault bond. *e.g. If a project doesn’t post x% of their max payout within 30 days as a bond, they are removed*. However for a variety of reasons I doubt ImmuneFi will take a step this “bold”. In a recent interview MacKenzie “Hacker Success” MacKenzie had on the well-received bountyhunt3rz podcast, he claimed:

as few as “3–5 bug bounty programs over the past 2.5 years have just come in in bad faith and refused to pay one or multiple whitehats”.


Well based on basic Bayesian inference, I would say that statement is optimistic.

So now my report drifts silently through the eternal void, a place where ImmuneFi uses comforting language such as the project *“must”* respond, and is *“required to act”* to resolve reports, except they aren’t. They just sit back and do nothing, ergo they have successfully scammed another whitehat and gotten away with it.

Ultimately, I have found ImmuneFi to be a good but broken platform. Professional, friendly and willing to display public solidarity with security researchers, but ultimately not being there when it matters most. Independent security researchers already face a treacherous path: irregular income and long-nights often with nothing to show for it. Most budding security researchers are at least able to sleep at night with the comfort in knowing that **if they did find that one crit**, that ImmuneFi themselves even agreed was valid, they would be rewarded fairly. The sad reality is that this is not necessarily the case. It may just be 14 weeks chasing shadows.
