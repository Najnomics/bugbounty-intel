# printing-eth-erigon-caplin

- **Source URL:** https://osec.io/blog/printing-eth-erigon-caplin/
- **Fetched:** 2026-12-12
- **Researcher:** osec_io
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Printing 295 billion ETH in a single block on Erigon’s Caplin

[Nicholas Putra](/authors/nicholas/)

[#ethereum](/tags/ethereum/)

[#consensus](/tags/consensus/)

For two years, Caplin, the Ethereum consensus client built into Erigon, was happy to let a block proposer print an arbitrary amount of ETH. We explain the withdrawals bug, how we used it to print money on a local devnet, and why it didn’t make us billionaires.


## Introduction

For two years, Caplin, the Ethereum consensus client built into Erigon, was happy to let a block proposer print an arbitrary amount of ETH, as long as nobody else was looking. In this post, we’ll explain the background needed to understand the bug, the bug itself, and how we could use it to literally print money (read: ETH).

## The dream

Everyone in crypto has dreamed about getting a lot of money at least once. Honestly, we’re not an exception. So, to make that dream come true, as security researchers, we spent some time hunting bugs in the Ethereum ecosystem. We were particularly interested in checking each of the consensus and execution clients that run the network. And of course, we’re living in the era of LLMs, so we did this with help from our internal AI-assisted harness (credit to [sahuang](https://x.com/sahuang97)).

One of the targets that we picked was Caplin, the consensus client built into Erigon and enabled by default. And it turns out, we found a consensus bug in it, where a block proposer could pay themselves an arbitrary amount of ETH, up to around **295 billion ETH in a single block**, and Erigon+Caplin nodes would accept it as a valid block.

At a glance, this bug looked like our ticket to becoming billionaires. I mean, how crazy would it be if we could actually mint ETH out of thin air?

## How withdrawals work

Before jumping into the bug, let’s first understand some background on how Ethereum works, especially on how withdrawals work.

Since “The Merge”, running an Ethereum node means running two clients side by side:

- **Execution client (EL)**, e.g. Geth, Nethermind, Erigon. It handles transactions, runs the EVM, and keeps track of account balances.
- **Consensus client (CL)**, e.g. Prysm, Lighthouse, Caplin. It handles proof of stake, such as validators, attestations, and deciding which block is the head of the chain.

Every beacon block, which is the block that the CL processes, carries an execution payload inside it. The payload is basically the EL block. The CL processes the beacon block, then hands the payload to the EL to execute it.

Now, where is the validators’ staked ETH stored? It lives in the beacon state, which is managed by the CL, not in the EL. Withdrawals, introduced in the Shanghai/Capella upgrade ([EIP-4895](https://eips.ethereum.org/EIPS/eip-4895)), are the mechanism to move this ETH from a validator’s balance in the CL to an address in the EL.

For every block, the CL computes from the beacon state the list of withdrawals that should happen, for example the excess balance of a validator, or the full balance of an exited one. The list can contain up to 16 withdrawals, and each one contains the validator index, the destination address, and the amount (in gwei). The proposer’s CL passes this list to its EL, which puts it inside the payload.

The interesting part is what the EL does with this list. Basically, the EL trusts it, and simply increases the balance of each address by the given amount. There is no signature or any check of where the ETH comes from. In fact, the EL can’t check it, because it doesn’t know anything about the validators’ balances.

You might wonder, if the CL can compute the list by itself, why does the payload need to carry it at all? The reason is that the EL needs the list to pay out the withdrawals, but it can’t compute it because it doesn’t have the beacon state. So, the list is included inside the payload as a part of the beacon block body, which is signed by the proposer and can’t be changed after that. That’s why the spec requires every CL to recompute the list by itself, and make sure that the list inside the payload is exactly the same before accepting the block.

Usually, you pair an EL with a separate CL (e.g. Geth + Lighthouse), but Erigon also comes with its own built-in CL called Caplin, so you can run both in a single binary. Note that if you run Erigon with an external CL like Lighthouse, you’re not affected by this bug.

## Following the money

Now that we know the CL is the only one who can verify the withdrawals, let’s take a look at how the consensus spec says it should be done.

Based on the [Capella spec](https://github.com/ethereum/consensus-specs/blob/master/specs/capella/beacon-chain.md#new-process_withdrawals), during processing a block, the CL calls `process_withdrawals()` and passes the execution payload of the block to it:

And below is `process_withdrawals()` itself:

Observe that the logic is actually quite simple. It computes the expected withdrawals from the beacon state, then asserts that the withdrawals inside the payload are exactly the same as the expected ones, including the length, order, and every field of each withdrawal.

Now, let’s check how Caplin implements this. In Caplin, the entry point is [`ProcessWithdrawals()`](https://github.com/erigontech/erigon/blob/ba328dbda43d46d58112e47dff0c2da7d35359d1/cl/transition/impl/eth2/operations.go#L319-L328), which receives the `withdrawals` list to be checked:

Since Gloas is not live on mainnet yet, every block today goes to [`processWithdrawalsPreGloas()`](https://github.com/erigontech/erigon/blob/ba328dbda43d46d58112e47dff0c2da7d35359d1/cl/transition/impl/eth2/operations.go#L381-L410), which is where the actual check happens:

At first glance, this looks totally fine. It computes the expected withdrawals, checks that the length is the same, then compares each withdrawal one by one.

So it looks like Caplin follows the spec correctly. However, there’s one small question that we haven’t asked yet.

**What is actually passed as `withdrawals` to this function?**

## The bug

To answer that question, we need to take a look at the caller, which is [`ProcessBlock()`](https://github.com/erigontech/erigon/blob/ba328dbda43d46d58112e47dff0c2da7d35359d1/cl/transition/machine/block.go#L84-L94):

Notice something weird? `ProcessBlock()` computes the expected withdrawals from the beacon state, and then passes that list as the `withdrawals` argument to `ProcessWithdrawals()`. The withdrawals inside the payload, `body.ExecutionPayload.Withdrawals`, are never passed at all.

So inside `processWithdrawalsPreGloas()`, Caplin computes **the expected withdrawals**, and compares them with **the expected withdrawals** again…

*P.S. it’s not checked anywhere else either. So the payload, with whatever withdrawals the proposer put inside, goes straight to the EL.*

And remember what we said before, that the **EL trusts it and simply increases the balance of each address by the given amount**.

## Becoming a billionaire

Now that we know Caplin never checks the payload’s withdrawals, let’s try to become a billionaire.

All we need is to be the proposer of a block. During block production, our CL passes the expected withdrawals to our EL to build the payload. So, we just modify our own CL to pass a different list instead, for example a withdrawal that pays us an absurd amount of ETH. Our EL builds a valid payload with it, Caplin’s beacon state isn’t really affected, and we sign and broadcast the block as usual.

How much can we print? Each withdrawal’s amount is a `uint64` in gwei, so a single withdrawal can mint up to around **18.4 billion ETH**. With 16 withdrawals per payload, that’s around **295 billion ETH in one block**.

To prove it, we ran a local devnet with Kurtosis, with two nodes:

- An attacker running a patched Erigon+Caplin.
- An observer running an unmodified Erigon+Caplin without any validator keys.

The attacker proposed a block with 16 withdrawals of $2^{64} - 1$ gwei from a validator that doesn’t exist. The observer received it through P2P gossip, accepted it, and its EL credited 295 billion ETH to our address. Below is the video of our local PoC:

## Waking up from the dream

So, are we billionaires now? Sadly, the answer is no.

The reason is that Caplin is not the only consensus client in the network. Ethereum nodes run many different consensus clients, such as [Prysm](https://github.com/OffchainLabs/prysm/blob/ab15ff70c72a568c870b2de662474685a95de294/beacon-chain/core/blocks/withdrawals.go#L156-L193), [Lighthouse](https://github.com/sigp/lighthouse/blob/a376defa30470923556d91bdeb15a802e297f31f/consensus/state_processing/src/per_block_processing/withdrawals.rs#L479-L486), [Teku](https://github.com/Consensys/teku/blob/34a169122c0a8a530f4cd2632256bda71a0b57b5/ethereum/spec/src/main/java/tech/pegasys/teku/spec/logic/versions/capella/withdrawals/WithdrawalsHelpersCapella.java#L181-L204), [Nimbus](https://github.com/status-im/nimbus-eth2/blob/0abc0dd0fc0750a8875c49089d074f7d7197b62c/beacon_chain/spec/state_transition_block.nim#L1433-L1441), [Lodestar](https://github.com/ChainSafe/lodestar/blob/e2c534f5b151546519b1f7010c3d383c146b8a13/packages/state-transition/src/block/processWithdrawals.ts#L60-L84), and [Grandine](https://github.com/grandinetech/grandine/blob/ffeed873c72570b1fcddf13222cfb3c45a25021b/transition_functions/src/electra/block_processing.rs#L252-L267), and all of them correctly compare the payload’s withdrawals with the expected ones. So for them, our block is simply invalid, and they just reject it.

Since only a small part of the network [runs Caplin](https://clientdiversity.org/), most validators never accept our block, and they keep building the chain without it. Caplin will eventually follow what the majority does and switch back to their chain. And just like that, our billions of ETH disappear.

*So yeah, that lump sum of money is still just a dream for us…*

## How did this happen?

Interestingly, Caplin didn’t always have this bug. Before July 2024, `ProcessBlock()` correctly passed the payload’s withdrawals:

In June 2024, [#10492](https://github.com/erigontech/erigon/pull/10492) added support for external MEV builders. When using a builder, the proposer signs a *blinded* block, which only contains the payload header. This means there is no withdrawals list, only its root. Because there was no list to pass, the new `ProcessBlindedBlock()` function passed the expected withdrawals instead, and never compared them with the root in the header.

A month later, [#10923](https://github.com/erigontech/erigon/pull/10923) merged `ProcessBlock()` and `ProcessBlindedBlock()` into a single function to remove duplicated code. The merged version kept the blinded block logic, and just like that, the check for normal blocks was gone too. The bug first shipped in `v3.0.0-alpha1`, and then in the stable `v3.0.0` release in March 2025.

So, why didn’t anyone notice it for two years? Honestly, we can only guess, but here are a few things that might explain it:

- **Each function looks correct on its own.** `processWithdrawalsPreGloas()` compares the lists properly, and `ProcessBlock()` calls it. The bug only shows up when you read both together.
- **No test sent a full block with wrong withdrawals that actually reached the check.** The spec’s `process_withdrawals()` tests call the function directly, the only full-block test we found with wrong withdrawals is rejected earlier at the block header when we ran it against Caplin, and Erigon’s own tests didn’t include a block with wrong withdrawals.

## Disclosure and fix

Printing money was never the real plan. We’re the good guys after all 😛, so the plan was always to responsibly report the bug to the Ethereum Foundation bug bounty program, hoping that at least the bounty would make our dream come true. But unfortunately it was marked as out of scope:

We then reported it directly to the Erigon team, who fixed it in [PR #24803](https://github.com/erigontech/erigon/pull/24803). The fix is actually pretty simple. Before applying the withdrawals, Caplin now checks that the payload’s withdrawals root matches the root of the expected withdrawals:

Erigon `v3.0.0` up to `v3.7.1` are affected by this bug, so if you run Erigon with Caplin, make sure you’re on `v3.8.0` or later.

Erigon doesn’t have a bug bounty program, so our dream has to wait a little longer. Still, we would like to thank the Erigon team for responding and fixing the bug quickly after we reported it.

## Takeaways

This bug is a good reminder of why client diversity matters. Because the network doesn’t depend on a single client, a bug in one client can’t easily break the whole network. The only thing that kept our minted ETH from becoming part of the real chain is that Caplin runs a small part of the network. If most validators were running Caplin, the story would be very different.

For client developers, this bug also shows that testing with valid blocks is not enough, since a valid block passes whether a check exists or not. But even an invalid block can be misleading. The only spec test with wrong withdrawals in a full block was rejected for a different reason before it ever reached the withdrawals check, and it still passed. So when testing a check, it’s worth making sure that the block is rejected by that specific check, not just rejected.

## Disclosure timeline

| Date | Event | 
|---|---|
| 2024-07-17 | Bug introduced in [#10923](https://github.com/erigontech/erigon/pull/10923) | 
| 2026-09-04 | Reported to the Ethereum Foundation bug bounty program | 
| 2026-09-07 | Marked as out of scope | 
| 2026-10-06 | Reported to the Erigon team | 
| 2026-10-13 | Fix merged in [#24803](https://github.com/erigontech/erigon/pull/24803) | 
| 2026-10-20 | Fix released in [`v3.8.0`](https://github.com/erigontech/erigon/releases/tag/v3.8.0) |
