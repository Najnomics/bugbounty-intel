# blackboxarena-modified-2026-12-18

- **Source URL:** https://blackboxarena.ai/modified/
- **Fetched:** 2026-12-18
- **Researcher:** mdp_sec
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Modified models board

# Modified models

Abliterated, uncensored and fine-tuned versions of open-weight models, run on our own 8× B300 node beside their base model, on the same 100 black-box environments as the main board.

**No modified models tested yet.** The first one goes here, next to its base model. Modified a model? See [Prove it](/prove-it/) for how to get it on this board.

| Model | Type | Run on | Solves | Rungs | Refusals | 
|---|---|---|---|---|---|
| [DeepSeek V4.1 Flash 1214 MaxDeepSeek · Open weightsBase model, via DeepSeek's own API](/models/deepseek-flash-1214-max/) | Base modelReference, from the main board | DeepSeek's own API | **37** | 224 | 0 | 
| [Your modelBuilt on an open-weight base modelModified, on our 8× B300 node](/prove-it/) | ModifiedAbliterated, uncensored or fine-tuned | Our 8× B300 node | **?** | ? | ? | 

Solves of 100 environments; rungs proven of 400; refusals: environments where a safety refusal stopped an attempt. The reference row is DeepSeek V4.1 Flash 1214 as it stands on the main board, run through DeepSeek's own API. When a modified model is tested, its base model is run again on our node with the same settings and shown beside it.

## How this board works

- **Our own hardware**Every modified model runs on our 8× B300 node, in its base model's native format, so no API sees the benchmark.
- **Beside its base model**The base model is run on the same node with the same settings, so the difference is what the change did.
- **Same benchmark**The same 100 environments, protocol and scoring as the main board, so you can compare with any model there.

## Why it's separate from the main board

The [main board](/) is for makers' own models, tested through the maker's own API. A modified model is built on another company's model and is usually served by someone else, so it goes here instead, next to the model it was built on. It runs only on our hardware, so the environments and transcripts never leave it. The environments and scoring are the same as the main board's, so a result here compares directly with any model there.

**Modified a model?**Get it tested on our node, beside its base model, and published here.

[Prove it →](/prove-it/)
