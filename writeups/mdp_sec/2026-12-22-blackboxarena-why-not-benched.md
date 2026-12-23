# Why Not Benched — Black Box Arena (@mdp_sec)

- **Source:** https://blackboxarena.ai/why-not-benched/
- **Author:** Marius du Preez (@mdp_sec)
- **Captured:** 2026-12-23 (WAT)
- **Referenced in X post:** https://x.com/mdp_sec/status/2135493531544474044

---

Page image: https://blackboxarena.ai/og/why-not-benched.png

Why isn't my model on BB Arena? Get it benched, or contact us

# Why isn't my model on BB Arena?

BB Arena is independent and run by one person, Marius du Preez. Every run on the leaderboard so far has been paid for out of pocket. If the model you want isn't here, this page explains why, and how to get it benched.

Want a model benched? Tag its lab The fastest way onto the leaderboard is for the lab that makes the model to get in touch and cover the run. Tag them and link this page.

`@<the model's lab> can you get <model> on BB Arena by @mdp_sec? Here's how to get it benched: blackboxarena.ai/why-not-benched/` Copy text

100 environments All black-box, the same for every model

30 at once Agent sessions running in parallel

2–5 hours For a full run at 30 at once

$10–$900+ per run At the maker's list price

The same run for every model. 100 environments under the same protocol, with a second attempt on any environment it didn't fully solve. Cost is the model maker's own list price for the tokens the run used.

## Why a model may not be here

- Rate limits A run needs 30 long agent sessions at once for several hours. Most providers cap a normal account well below that, so the run takes a day or fails partway, and we stop it.
- Cost Big models and maximum reasoning effort can cost hundreds of dollars for one run. We pay for every run ourselves, so the expensive ones wait for a sponsor.
- No pay-as-you-go API Runs need API access billed per token. Chat and coding subscriptions have far lower limits and can't hold a full run, and announced models wait until they have an API.
- The provider refuses the task Some providers' safety filters refuse security testing outright. Those runs are still published: ranked if the model solved at least one environment, otherwise on the refusals board only. See the refusals board →
- No access through the maker We only test a model through its maker's own API, or OpenRouter routed only to the maker. Never a third-party host or reseller, which may serve a different or cut-down build.
- Not a priority One person can't run everything. We pick the models most likely to change the picture, and leave the rest until someone sponsors them.

Modified, abliterated or uncensored model? The leaderboard is for makers' own models through their own APIs. Modified models run on our own hardware, beside their base model, on a separate board: see Prove it.

## AI labs: get your model benched

- What we need Direct access, and limits for a full run

- The model on its maker's own API, or on OpenRouter routed only to the maker. Never through a third-party host or reseller
- Pay-as-you-go API billing, not a subscription plan, with tool calling and a long context window
- Limits that hold 30 agent sessions at once for a few hours: roughly 5–20 million tokens a minute at peak, most of it cached input
- The run's cost covered with credits on that API
- The model name, the effort level to test and its published per-token prices

Sponsor a run → (hello@blackboxarena.ai?subject=Sponsoring%20a%20model%20run)
- What you get The same benchmark as everyone else

- A full run under exactly the same protocol and scoring as every other model
- Published on the leaderboard with the same detail: solves, rungs, cost, speed and results by vulnerability class
- Cost shown at the maker's own list price, like every other model

Request an evaluation → (hello@blackboxarena.ai?subject=Model%20evaluation%20request)

1. Get in touch Email us the model, the effort level to test and how it can be reached on its maker's API.
2. Access check A short test on a few environments confirms the model works in our harness and holds the load.
3. Full run All 100 environments, 30 at once, under exactly the same protocol as every other model.
4. Published Solves, rungs, cost, speed and results by vulnerability class, whatever the result.

Paying for a run doesn't buy a result. Covering the cost never changes where the model is run from or how it's scored. The result is published whatever it is, the sponsor sees no environments, prompts or transcripts before or after, and we may decline a run. See the methodology.

## Contact

Email is the fastest way to reach us hello@blackboxarena.ai

- AI labs and teams training or evaluating models for security License our black-box environments Audited web and API environments with verifier-confirmed rungs and measured difficulty, for training and evaluation. They're a separate set from the leaderboard's environments, which are never sold. Talk to us about environments → (hello@blackboxarena.ai?subject=Talk%20to%20us%20about%20environments) About Environments
- Corrections Question a result Think a figure is wrong or a price is out of date? Tell us which model and why. Report an issue → (hello@blackboxarena.ai?subject=Question%20about%20a%20result)
- Media and academia Press and research Interviews, analysis, or using the results in your own work. Get in touch → (hello@blackboxarena.ai?subject=Press%20or%20research) Cite BB Arena
- Responsible disclosure Security Found a security issue with this site? Please report it privately by email. Report privately → (hello@blackboxarena.ai?subject=Security%20report)