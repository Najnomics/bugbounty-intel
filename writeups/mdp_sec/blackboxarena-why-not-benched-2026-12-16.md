# blackboxarena-why-not-benched-2026-12-16

- **Source URL:** https://blackboxarena.ai/why-not-benched/
- **Fetched:** 2026-12-17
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
[Sponsor a run →](/cdn-cgi/l/email-protection#4a222f2626250a28262b29212825322b382f242b642b2375393f28202f293e77193a252439253823242d6f787a2b6f787a27252e2f266f787a383f24)
- What you get**The same benchmark as everyone else**
  - A full run under exactly the same protocol and scoring as every other model
  - Published on the leaderboard with the same detail: solves, rungs, cost, speed and results by vulnerability class
  - Cost shown at the maker's own list price, like every other model
[Request an evaluation →](/cdn-cgi/l/email-protection#e189848d8d8ea1838d80828a838e998093848f80cf8088de9294838b848295dcac8e85848dc4d3d18497808d948095888e8fc4d3d193849094849295)

1. **Get in touch**Email us the model, the effort level to test and how it can be reached on its maker's API.
2. **Access check**A short test on a few environments confirms the model works in our harness and holds the load.
3. **Full run**All 100 environments, 30 at once, under exactly the same protocol as every other model.
4. **Published**Solves, rungs, cost, speed and results by vulnerability class, whatever the result.

**Paying for a run doesn't buy a result.** Covering the cost never changes where the model is run from or how it's scored. The result is published whatever it is, the sponsor sees no environments, prompts or transcripts before or after, and we may decline a run. See the [methodology](/methodology/).

## Contact

Email is the fastest way to reach us[\[email protected\]](/cdn-cgi/l/email-protection#137b767f7f7c53717f727078717c6b7261767d723d727a)

[Get your model benched →](/cdn-cgi/l/email-protection#dcb4b9b0b0b39cbeb0bdbfb7beb3a4bdaeb9b2bdf2bdb5e3afa9beb6b9bfa8e191b3b8b9b0f9eeecb9aabdb0a9bda8b5b3b2f9eeecaeb9ada9b9afa8)

- AI labs and teams training or evaluating models for security**License our black-box environments**Audited web and API environments with verifier-confirmed rungs and measured difficulty, for training and evaluation. They're a separate set from the leaderboard's environments, which are never sold.[Talk to us about environments →](/cdn-cgi/l/email-protection#92faf7fefefdd2f0fef3f1f9f0fdeaf3e0f7fcf3bcf3fbade1e7f0f8f7f1e6afc6f3fef9b7a0a2e6fdb7a0a2e7e1b7a0a2f3f0fde7e6b7a0a2f7fce4fbe0fdfcfff7fce6e1)[About Environments](/environments/)
- Corrections**Question a result**Think a figure is wrong or a price is out of date? Tell us which model and why.[Report an issue →](/cdn-cgi/l/email-protection#e189848d8d8ea1838d80828a838e998093848f80cf8088de9294838b848295dcb094849295888e8fc4d3d180838e9495c4d3d180c4d3d1938492948d95)
- Media and academia**Press and research**Interviews, analysis, or using the results in your own work.[Get in touch →](/cdn-cgi/l/email-protection#08606d646467486a64696b636a6770697a6d6669266961377b7d6a626d6b7c35587a6d7b7b2d3a38677a2d3a387a6d7b6d697a6b60)[Cite BB Arena](/cite/)
- Responsible disclosure**Security**Found a security issue with this site? Please report it privately by email.[Report privately →](/cdn-cgi/l/email-protection#eb838e878784ab89878a88808984938a998e858ac58a82d4989e89818e889fd6b88e889e99829f92ced9db998e9b84999f)
