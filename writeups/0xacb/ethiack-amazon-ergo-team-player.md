# ethiack-amazon-ergo-team-player

- **Source URL:** https://ethiack.com/info-hub/research/amazon-ergo-is-a-team-player-pair-it-accordingly
- **Fetched:** 2026-12-11
- **Researcher:** 0xacb
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Since mid-2026 we've been watching open-weight models get steadily better at cybersecurity, which was barely a thing when we started working on Agentic Pentesting. So when Amazon announced itself as a new player in the LLM world, of course we were eager to try Ergo. And once we had, we were eager to write about it. Not to jump on the bandwagon, but because some of our conclusions may be genuinely useful to the community.

As in some of our previous posts, **we plugged Amazon Ergo into Hackian's harness as both Strategizer and Executor** (more details on these roles \[[here](https://ethiack.com/info-hub/research/strategy-is-key-evaluating-the-pentesting-skills-of-frontier-LLMs)\]) and evaluated it on (our private version of) [EthiBench](https://ethiack.com/info-hub/research/evaluating-pentesting-agents-part-1). The results were underwhelming: cost-efficient, yes, but clearly behind our current production version. A less experienced researcher might discard the model right there. We know from experience that this isn't a good reason to.

Ergo looked a lot like other frontier models we've tested in recent months: highly capable, but without a sense of the big picture, which is what turns a lot of good individual attacks into proper coverage. So **we paired it with a model we know is a strong Strategizer, Claude Opus 5**... and what a pleasant surprise!

As an Executor, backed by a good Strategizer, **the average single run of Amazon Ergo** reached the cumulative performance (pass@3) of our current production version, at roughly half the cost. Interestingly, and unlike other model combinations we've tried, aggregating multiple consecutive runs of the Opus 5 + Amazon Ergo setup brings little advantage: we pay 3 times more for only small F1 gains. Our reading is that this combination is already very thorough within a single run, using up most of its capacity and leaving little of the run-to-run randomness that makes repeated runs so valuable in other setups.

Once again, this shows that it's not just about the models, but about how we use them. Ergo on its own was an unremarkable pentester; guided by the right Strategizer, it matched our production setup for half the price. We made a similar point in [Strategy is Key: Evaluating the Pentesting Skills of Frontier LLMs](https://ethiack.com/info-hub/research/strategy-is-key-evaluating-the-pentesting-skills-of-frontier-LLMs) and in [When Better Models Fall Short: The Harness Sets How Close You Get to the Ceiling](https://ethiack.com/info-hub/blog/ai-pentesting-harness-matters), and this result points the same way. 
Benchmarking a model in isolation tells you little about what it can do inside the right system. **The real gains come from deciding which model plays which role, and building the harness around them**.

EthiBench benchmark results comparing Amazon Ergo configurations with the current production setup. ## Validate your exposure now.

### 30-day free trial. No commitment.
