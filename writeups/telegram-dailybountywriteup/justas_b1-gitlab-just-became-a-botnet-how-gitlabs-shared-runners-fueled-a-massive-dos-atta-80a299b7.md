# Gitlab Just Became a Botnet — How Gitlab’s Shared Runners Fueled a Massive DoS Attack

- **Source URL:** https://medium.com/@justas_b1/gitlab-just-became-a-botnet-how-gitlabs-shared-runners-fueled-a-massive-dos-attack-a3a786a03ac4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251104173826/https://medium.com/@justas_b1/gitlab-just-became-a-botnet-how-gitlabs-shared-runners-fueled-a-massive-dos-attack-a3a786a03ac4
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10943 (id 10943)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Gitlab Just Became a Botnet — How Gitlab’s Shared Runners Fueled a Massive DoS Attack

It started like any other day for developers relying on GitLab’s shared runners to build and deploy code. But behind the scenes, something was going terribly wrong.

Between September 19 and 22, 2025, these same shared runners were used — not by an external botnet, but by a flaw in GitLab’s own system — to launch a large-scale denial-of-service (DoS) attack.

Yes, you read that right. The very infrastructure designed to make software development faster and more reliable became a source of disruption, sending traffic out into the wider internet.

## The Cause?

A vulnerability that GitLab had **previously dismissed as “informative,”** which shouldn’t have allowed any real-world abuse at all.

But the worst part? Reports indicate that the attack leveraged GitLab’s shared runners to **target self-hosted GitLab instances-**the very installations that companies manage on their own infrastructure.

For GitLab, **this is a nightmare scenario**: their cloud infrastructure was not just misused internally, it became a conduit for disruption on customer-owned servers.

Self-hosted instances are supposed to be isolated from the provider’s shared environment, and the idea that they could be impacted shakes the very foundation of trust between GitLab and its enterprise clients.

Suddenly, what should have been a contained cloud incident turned into a broader, far-reaching risk that touches the core of DevOps operations.

## No Single Point Of Failure

Taken together, this is a **massive failure on multiple fronts**. GitLab’s vulnerability misclassification, delayed detection, and insufficient isolation controls combined to create a perfect storm.

Not only did shared runners get exploited, but **self-hosted customer instances were also put at risk** — something that should have been impossible.

For a platform trusted by thousands of developers and enterprises worldwide, this is **more than a hiccup**; it’s a systemic breakdown that calls into question internal processes, monitoring, and the fundamental assumptions about how multi-tenant infrastructure should operate safely.

## The Fallout

Some customers were affected more than others. CERN was hit particularly hard, which resulted in Gitlab **outage that lasted nearly a week.**

Damage is still being measured. Enterprise clients may have been impacted, investigations are ongoing, and GitLab has promised a full postmortem.

But one thing is clear: multi-tenant cloud infrastructure, even from trusted providers, **can be weaponized** — sometimes in ways you’d never expect.

## The Fix

GitLab says the issue has now been fully addressed. **The vulnerability has been patched**, and runners are strictly monitored. Enterprise customers have been supported with service credits and direct assistance where needed.

According to GitLab, ongoing improvements to detection, anomaly monitoring, and runner isolation mean the platform is now more resilient, and the nightmare scenario that unfolded last week should no longer be possible.

## Why Gitlab Still Remains #1

Despite the scale of this failure, GitLab’s response was impressively swift. The company’s rapid mobilization of security teams, engagement of third-party forensic experts, and **unprecedented transparency** throughout the incident show a rare level of honesty in the tech world.

By openly communicating every step of the investigation, acknowledging missteps, and detailing their remediation plan, GitLab demonstrated that it values trust as much as uptime.

For a platform relied upon by thousands of developers and enterprises worldwide, **that combination of speed, accountability, and transparent honesty** is exactly what restores confidence and reinforces why GitLab remains a leader in the DevOps space.
