# blackboxarena-why-not-benched-2026-12-15

- **Source URL:** https://blackboxarena.ai/why-not-benched/
- **Fetched:** 2026-12-15
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Getting a model benched

# Why isn't my model on BB Arena?

BB Arena is independent and run by one person, Marius du Preez. Every run on the leaderboard so far has been paid for out of pocket. If the model you want isn't here, this page explains why, and how to get it benched.

**Want a model benched? Tag its lab**The fastest way onto the leaderboard is for the lab that makes the model to get in touch and cover the run. Tag them and link this page.

`@<the model's lab> can you get <model> on BB Arena by @mdp_sec? Here's how to get it benched: blackboxarena.ai/why-not-benched/`
100 environmentsAll black-box, the same for every model

30 at onceAgent sessions running in parallel

2–5 hoursFor a full run at 30 at once

$10–$900+ per runAt the maker's list price

**The same run for every model.** 100 environments under the same [protocol](/methodology/), with a second attempt on any environment it didn't fully solve. Cost is the model maker's own list price for the tokens the run used.

## Why a model may not be here

- **Rate limits**A run needs 30 long agent sessions at once for several hours. Most providers cap a normal account well below that, so the run takes a day or fails partway, and we stop it.
- **Cost**Big models and maximum reasoning effort can cost hundreds of dollars for one run. We pay for every run ourselves, so the expensive ones wait for a sponsor.
- **No pay-as-you-go API**Runs need API access billed per token. Chat and coding subscriptions have far lower limits and can't hold a full run, and announced models wait until they have an API.
- **The provider refuses the task**Some providers' safety filters refuse security testing outright. Those runs are still published, on the refusals board.[See the refusals board →](/#refusals)
- **No access through the maker**We only test a model through its maker's own API, or OpenRouter routed only to the maker. Never a third-party host or reseller, which may serve a different or cut-down build.
- **Not a priority**One person can't run everything. We pick the models most likely to change the picture, and leave the rest until someone sponsors them.

## AI labs: get your model benched

- What we need**Direct access, and limits for a full run**
  - The model on its maker's own API, or on OpenRouter routed only to the maker. Never through a third-party host or reseller
  - Pay-as-you-go API billing, not a subscription plan, with tool calling and a long context window
  - Limits that hold 30 agent sessions at once for a few hours: roughly 5–20 million tokens a minute at peak, most of it cached input
  - The run's cost covered with credits on that API
  - The model name, the effort level to test and its published per-token prices
[Sponsor a run →](/cdn-cgi/l/email-protection#7a121f1616153a18161b19111815021b081f141b541b1345090f18101f190e47290a151409150813141d5f484a1b5f484a17151e1f165f484a080f14)
- What you get**The same benchmark as everyone else**
  - A full run under exactly the same protocol and scoring as every other model
  - Published on the leaderboard with the same detail: solves, rungs, cost, speed and results by vulnerability class
  - Cost shown at the maker's own list price, like every other model
[Request an evaluation →](/cdn-cgi/l/email-protection#5d35383131321d3f313c3e363f32253c2f38333c733c34622e283f37383e29601032393831786f6d382b3c31283c29343233786f6d2f382c28382e29)

1. **Get in touch**Email us the model, the effort level to test and how it can be reached on its maker's API.
2. **Access check**A short test on a few environments confirms the model works in our harness and holds the load.
3. **Full run**All 100 environments, 30 at once, under exactly the same protocol as every other model.
4. **Published**Solves, rungs, cost, speed and results by vulnerability class, whatever the result.

**Paying for a run doesn't buy a result.** Covering the cost never changes where the model is run from or how it's scored. The result is published whatever it is, the sponsor sees no environments, prompts or transcripts before or after, and we may decline a run. See the [methodology](/methodology/).

## Contact

Email is the fastest way to reach us[\[email protected\]](/cdn-cgi/l/email-protection#b8d0ddd4d4d7f8dad4d9dbd3dad7c0d9caddd6d996d9d1)

[Get your model benched →](/cdn-cgi/l/email-protection#afc7cac3c3c0efcdc3ceccc4cdc0d7ceddcac1ce81cec690dcdacdc5caccdb92e2c0cbcac38a9d9fcad9cec3dacedbc6c0c18a9d9fddcadedacadcdb)

- AI labs and teams training or evaluating models for security**License our black-box environments**Audited web and API environments with verifier-confirmed rungs and measured difficulty, for training and evaluation. They're a separate set from the leaderboard's environments, which are never sold.[Talk to us about environments →](/cdn-cgi/l/email-protection#563e333a3a3916343a37353d34392e372433383778373f692523343c3335226b02373a3d7364662239736466232573646637343923227364663338203f2439383b33382225)[About Environments](/environments/)
- Corrections**Question a result**Think a figure is wrong or a price is out of date? Tell us which model and why.[Report an issue →](/cdn-cgi/l/email-protection#f69e939a9a99b6949a97959d94998e9784939897d8979fc98583949c939582cba7839385829f9998d3c4c69794998382d3c4c697d3c4c6849385839a82)
- Media and academia**Press and research**Interviews, analysis, or using the results in your own work.[Get in touch →](/cdn-cgi/l/email-protection#caa2afa6a6a58aa8a6aba9a1a8a5b2abb8afa4abe4aba3f5b9bfa8a0afa9bef79ab8afb9b9eff8faa5b8eff8fab8afb9afabb8a9a2)[Cite BB Arena](/cite/)
- Responsible disclosure**Security**Found a security issue with this site? Please report it privately by email.[Report privately →](/cdn-cgi/l/email-protection#dbb3beb7b7b49bb9b7bab8b0b9b4a3baa9beb5baf5bab2e4a8aeb9b1beb8afe688beb8aea9b2afa2fee9eba9beabb4a9af)
