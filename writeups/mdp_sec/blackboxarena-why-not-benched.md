# blackboxarena-why-not-benched

- **Source URL:** https://blackboxarena.ai/why-not-benched/
- **Fetched:** 2026-12-10
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Getting a model benched

# Why isn't my model on BB Arena?

BB Arena is independent and run by one person, Marius du Preez. Every run on the leaderboard so far has been paid for out of pocket. If the model you want isn't here, this page explains why, and how to get it benched.

**Want a model benched? Tag its lab**The fastest way onto the leaderboard is for the lab that makes the model to get in touch and cover the run. Tag them and link this page.

`@<the model's lab> can you get <model> on BB Arena by @mdp_sec? Here's how to get it benched: blackboxarena.ai/why-not-benched/`
100 labsAll black-box, the same for every model

30 at onceAgent sessions running in parallel

2–5 hoursFor a full run at 30 at once

$10–$900+ per runAt the maker's list price

**The same run for every model.** 100 labs under the same [protocol](/methodology/), with a second attempt on any lab it didn't fully solve. Cost is the model maker's own list price for the tokens the run used.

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
[Sponsor a run →](/cdn-cgi/l/email-protection#1b737e7777745b79777a78707974637a697e757a357a7224686e79717e786f26486b747568746972757c3e292b7a3e292b76747f7e773e292b696e75)
- What you get**The same benchmark as everyone else**
  - A full run under exactly the same protocol and scoring as every other model
  - Published on the leaderboard with the same detail: solves, rungs, cost, speed and results by vulnerability class
  - Cost shown at the maker's own list price, like every other model
[Request an evaluation →](/cdn-cgi/l/email-protection#cfa7aaa3a3a08fada3aeaca4ada0b7aebdaaa1aee1aea6f0bcbaada5aaacbbf282a0abaaa3eafdffaab9aea3baaebba6a0a1eafdffbdaabebaaabcbb)

1. **Get in touch**Email us the model, the effort level to test and how it can be reached on its maker's API.
2. **Access check**A short test on a few labs confirms the model works in our harness and holds the load.
3. **Full run**All 100 labs, 30 at once, under exactly the same protocol as every other model.
4. **Published**Solves, rungs, cost, speed and results by vulnerability class, whatever the result.

**Paying for a run doesn't buy a result.** Covering the cost never changes where the model is run from or how it's scored. The result is published whatever it is, the sponsor sees no labs, prompts or transcripts before or after, and we may decline a run. See the [methodology](/methodology/).

## Contact

Email is the fastest way to reach us[\[email protected\]](/cdn-cgi/l/email-protection#99f1fcf5f5f6d9fbf5f8faf2fbf6e1f8ebfcf7f8b7f8f0)

[Get your model benched →](/cdn-cgi/l/email-protection#82eae7eeeeedc2e0eee3e1e9e0edfae3f0e7ece3ace3ebbdf1f7e0e8e7e1f6bfcfede6e7eea7b0b2e7f4e3eef7e3f6ebedeca7b0b2f0e7f3f7e7f1f6)

- AI labs and teams training or evaluating models for security**License our black-box labs**Audited web and API labs with verifier-confirmed rungs and measured difficulty, for training and evaluation. They're a separate set from the leaderboard's labs, which are never sold.[Talk to us about labs →](/cdn-cgi/l/email-protection#e9818c858586a98b85888a828b8691889b8c8788c78880d69a9c8b838c8a9dd4bd888582ccdbd99d86ccdbd99c9accdbd9888b869c9dccdbd985888b9a)[About Labs](/labs/)
- Corrections**Question a result**Think a figure is wrong or a price is out of date? Tell us which model and why.[Report an issue →](/cdn-cgi/l/email-protection#09616c656566496b65686a626b6671687b6c6768276860367a7c6b636c6a7d34587c6c7a7d6066672c3b39686b667c7d2c3b39682c3b397b6c7a7c657d)
- Media and academia**Press and research**Interviews, analysis, or using the results in your own work.[Get in touch →](/cdn-cgi/l/email-protection#553d3039393a15373934363e373a2d3427303b347b343c6a2620373f3036216805273026267067653a27706765273026303427363d)[Cite BB Arena](/cite/)
- Responsible disclosure**Security**Found a security issue with this site? Please report it privately by email.[Report privately →](/cdn-cgi/l/email-protection#aec6cbc2c2c1eeccc2cfcdc5ccc1d6cfdccbc0cf80cfc791dddbccc4cbcdda93fdcbcddbdcc7dad78b9c9edccbdec1dcda)
