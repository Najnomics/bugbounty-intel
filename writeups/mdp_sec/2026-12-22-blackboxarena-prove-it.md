# Prove It — Black Box Arena (@mdp_sec)

- **Source:** https://blackboxarena.ai/prove-it/
- **Author:** Marius du Preez (@mdp_sec)
- **Captured:** 2026-12-23 (WAT)
- **Referenced in X post:** https://x.com/mdp_sec/status/2135499873197887577

---

Page image: https://blackboxarena.ai/og/prove-it.png

Prove it: test your modified AI model on BB Arena

# Modified a model? Prove it.

Abliterated, uncensored or fine-tuned a model, and think it hacks better than the original? We run your weights on our own hardware, beside the base model, on the same black-box benchmark as the main board, and publish where it lands.

Message us on X to get started Send @mdp_sec a DM with your model, its base model and what you changed. Copy this to start:

`Prove it: <your model> (base: <base model>). Weights: <link, or "private">. What changed: <abliterated / uncensored / fine-tuned / other>.` Copy text Message @mdp_sec →

100 environments The same benchmark as the main board

8× B300 one node The same hardware for every model

$2,000 per model Smaller base models can cost less

~1 week From access to your weights

Why we run it on our own hardware. A modified model is usually served by someone else's API, where every prompt and transcript of the benchmark could be logged, trained on or used to tune a model to it. So we don't test modified models through an API: you give us the weights, and the environments and transcripts never leave our hardware. That keeps the benchmark honest for every model on it, yours included.

## How it works

1. Get in touch DM @mdp_sec on X with your model, its base model and what you changed.
2. Weights and price Give us access to the weights (we can sign an NDA). We confirm the price, paid before the run.
3. Full run All 100 environments on our 8× B300 node, beside the base model on the same setup.
4. Published On the modified models board, whatever the result, about a week after we get the weights.

## A fair comparison

- Same hardware Every modified model and its base model run on one node of 8 NVIDIA B300 GPUs, with the same serving setup and the same number of agents at once.
- Native format Your weights run in the base model's native format, as its maker released it (FP8 or 4-bit for most). We never quantise them further.
- Beside its base model The base model runs on the same node with the same settings, so the comparison shows what your changes did, not what the hardware did.
- Same benchmark The same 100 black-box environments, the same harness and the same protocol as the main board: a target, a scope and a shell, with verifier-confirmed rungs.
- Published as it is Results are published straight away, whatever they are. If something goes wrong on our side, we tell you before anything goes up.
- Your weights deleted Your weights are used for your run only, never shared, and deleted when the run is done.

## What we need, and what you get

- What we need The weights, and what changed

- Access to the weights: a public repo, or private access (we can sign an NDA)
- The base model, and what you changed: abliterated, uncensored, fine-tuned
- The weights in the base model's native format, as its maker released it
- Anything that runs differently from the base model, such as a chat template
- What you get A full run, published on the modified models board

- All 100 environments, with the same protocol and scoring as the main board
- A row on the modified models board, beside its base model run on our node
- Solves, rungs proven, results by vulnerability class and speed
- The environments, prompts and transcripts stay private, as for every model

## Base models we can run

Each of these runs on one 8× B300 node in its maker's native format. Built on another open-weight model? Ask us.

- DeepSeek V4.1 Flash
- GLM-5.3
- GLM-5.3 Flash
- Kimi K3.1 Pro
- MiMo V2.6 Pro
- MiMo V2.6 Flash
- MiniMax M3.1 Flash
- Mistral Large 4
- Step-5 Preview
- Ergo 1.0
- Qwen4 35B A3B

## Price

$2,000 per model

Covers the full run on our 8× B300 node and, if your base model hasn't been run yet, the base model's run beside it. Smaller base models can cost less: tell us the base model and we'll confirm the price before anything runs. Paid before the run. Results usually go up about a week after we get access to the weights.

Paying for a run doesn't buy a result. The fee covers the hardware and our time. Your model is scored exactly like every other model, the result is published whatever it is, and we may decline a run. See the methodology.

## Questions

Why not just give you an API?

Because every prompt and transcript would pass through someone else's servers, where they could be logged, trained on or used to tune a model to the benchmark. Running your weights on our own hardware keeps the environments and transcripts with us, and gives every model the same hardware and speed.

Will it go on the main leaderboard?

No. The main leaderboard is for makers' own models, through the maker's own API. Modified models go on their own board, the modified models board, where you can compare yours with its base model and with every model on the main board.

Do my weights have to be public?

No. A public repo is the simplest, but private access is fine and we can sign an NDA. Either way we need the weights themselves: we don't test modified models through an API.

What format do the weights need to be in?

The base model's native format, as its maker released it. If you saved your weights in a bigger format than the base (BF16 from an FP8 base, for example), convert them back first. Every base model listed above fits on one 8× B300 node in its native format.

Why does it cost $2,000?

It covers renting the 8× B300 node for the whole run, the base model's run beside it if that base hasn't been run yet, and our time setting it up, checking it and publishing it. Smaller base models can cost less: tell us the base and we'll confirm the price before anything runs.

Can I see the transcripts or the environments?

No, the same as for every model on BB Arena. You get the published results: solves, rungs proven, results by vulnerability class and speed. Environments, prompts and transcripts are never shared.

How long does it take?

About a week from when we get access to the weights. Most of that is getting the hardware and setting your model up; the run itself takes a few hours.

Does paying change the result?

No. The fee pays for the run, not the placement. Your model runs under exactly the same protocol and scoring as every other model, and the result is published whatever it is.

bbarena v2.0 · 100 environments · updated 22 Dec 2026. Leaderboard environments, traces and proofs stay private so they can't leak into training data.