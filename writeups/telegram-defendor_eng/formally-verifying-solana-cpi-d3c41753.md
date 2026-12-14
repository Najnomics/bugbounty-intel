# 🔬 Formally Verifying Solana CPI: AI Proofs Hit a Limit

- **Source URL:** https://osec.io/blog/formally-verifying-solana-cpi
- **Fetched:** 2026-12-14
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2459 (id 2459)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Formally verifying Solana CPI

[Max Cai](https://osec.io/authors/max/)

[#solana](https://osec.io/tags/solana/)

[#ai](https://osec.io/tags/ai/)

We explored the recent hype around LLM-driven theorem proving in Lean, and tried to prove two safety properties on Agave’s cross-program invocation. The proofs worked, but the model had to drop too much detail to make real security claims about CPI.


## Note (Publication note)

This project was done over the summer. With newer AI models, we may have been able to do the proofs more rigorously. Here are my thoughts on the project, based on the recent news:

- Perhaps we committed some sort of “bitter lesson” error by trying to keep the proofs tractable and human-readable. We may have been able to make more rigorous security claims by feeding the AI prover the raw compiled program binary.
- However, formally verifying Solana is different from formally verifying a math theorem: with the Riemann hypothesis proof you can still look at the final theorem and have a human verify that the final thing you’ve proven is actually the correct statement of the Riemann hypothesis. With Solana, we need to make sure the property we’re verifying is actually relevant to the program’s security.
- As explained in the article, these proof objectives can actually be quite tricky to define. Not only does the program need to be crash-free (with the unsafe Rust code), it also needs to never mismanage funds within the complex account management system! This requires us to express complex high-level properties of the program at the machine code level. Making sure that we’re actually verifying the correct thing requires additional domain expertise.

LLM-assisted theorem proving capabilities have improved significantly over the summer. Even though Solana is still difficult to fully verify due to the reasons outlined in the article, I believe that more progress can be made with newer models and research into different approaches and tooling that enables rigorous verification over the raw source code. I’m excited to see how formal verification with AI could help security researchers analyze programs, alongside traditional source code auditing.

Can LLMs solve blockchain security? According to recent news, they can. Just set up an agent, download the trendiest formal proof language, and tell it to make no mistakes, right?

Driven by the recent hype around using LLMs for formal verification, we built a Lean model of Solana’s Cross Program Invocation (CPI) implementation, and proved two safety properties on it. In our two months of exploration, we found that AI made proof writing dramatically faster, but keeping the model tractable required abstracting away a lot of the details that mattered. As a result, our proofs found no new bugs and were not strong enough to make broad security claims about Agave CPI. In this article, we explain our approach, where it failed, and why AI does not eliminate the inherent challenges associated with formally verifying large computer systems.

## How does CPI work?

*In this project, we focused on [Agave](https://github.com/anza-xyz/agave), Solana’s reference Rust implementation, with all the direct mapping feature gates enabled.*

CPI allows one on-chain program to invoke another using Solana’s account-based execution model. CPI interacts with several different contexts in order to transfer account state between the caller and the callee, and has been a historical source of vulnerabilities in Solana. For this reason, we felt that CPI would be a useful target for formal verification.

CPI is a syscall that allows one program to invoke another during its execution. In order to run correctly, the runtime must pass the correct account state into the callee’s VM, while enforcing the permission hierarchy.

### The Solana execution model

The runtime maintains a transaction-global account state in the `TransactionContext`, while each program interacts with a serialized copy of the account in its VM address space. At runtime boundaries, Agave must synchronize these different contexts. This is what the high-level flow looks like:

Before executing a program, Agave first serializes the account state into the VM’s input memory region. The input region contains records for each unique instruction account, encoding information such as public key, owner, lamport balance, and data length. The input memory also includes a view of each account’s data, which can be written to if the current program has the correct permissions (i.e., the account is writable and owned by the current program). Inside the guest VM, the standard Solana SDK wraps this ABI to allow programs to interact with accounts.

Most operations directly modify the serialized views of the accounts in the input region. Once the program finishes successfully, Agave then deserializes the VM input region, committing permitted changes back into the `TransactionContext`. If the deserialization detects an invalid modification (such as lamports not being conserved), the instruction fails, reverting the transaction.

In short, Agave prepares an instruction-local view of each account in the VM, and later writes back the changes to `TransactionContext`. On its own, this execution model is fairly simple, but direct mapping and CPI introduce more complex state interactions.

### Direct mapping

Direct mapping is an optimization in Agave that eliminates expensive copies of account data buffers in the VM. Instead of holding its own copy of the account data payload, which needs to be copied back and forth for each instruction, Agave creates a custom memory mapping backed by the raw `&mut [u8]` slice held by the transaction account’s `payload: Arc<Vec<u8>>` object.

With direct mapping, we’re no longer able to directly compare the old and new account states to detect unauthorized changes. Instead of checking the entire account state afterwards, the VM is now responsible for authorizing every single write operation. Direct mapping introduces more invariants that we need to verify in the runtime.

### CPI syscalls

Syscalls introduce another complication, because they can transfer control to Agave in the middle of a program. In order to invoke another program, CPI temporarily suspends the current execution to set up a new VM memory context, which must be updated with the correct state information.

Before a CPI call, the caller may have already modified the account locally, meaning the `TransactionContext` may be outdated. Agave solves this by looking up the provided CPI input accounts’ fields in the caller’s serialized VM memory and synchronizing any changes to `TransactionContext` before executing the inner program.

After the inner program returns, Agave updates the caller’s view of the accounts. Information such as the current lamports, owner, and data length must be copied from the `TransactionContext` back into the caller’s serialized account representation. With direct mapping, the backing pointer of the account data region must also be replaced, in case the child program reallocated the buffer.

These state interactions are critical to the correctness of the Solana runtime. Errors in this logic can violate account permissions and corrupt VM memory, resulting in high-impact security vulnerabilities.

## Historical bugs in CPI

Direct mapping and CPI have led to a number of critical vulnerabilities in the Solana runtime. One historical example is with the abandoned Loader V4 project. Loader V4 violates the invariants required by CPI, allowing mutable executable accounts to be loaded into the program. At the CPI boundary, their translation is skipped, and their memory regions are not repaired, resulting in a use-after-free bug if an executable account’s data is reallocated during CPI.

This example shows how large the scope can be when analyzing the correctness of CPI. In order to formally verify CPI, we need to consider all aspects of the VM, including the invariants upheld by the program loader and serializer.

Other logic errors can also have significant impacts on the blockchain. If a program is somehow able to write to an account that it doesn’t own, then it can result in forged token accounts and catastrophic loss-of-funds exploits. For this reason, we want to make sure that all memory accesses in Agave CPI respect account authorities, and interact only with live allocations.

## Formal verification in Lean

Recently, there’s been a lot of excitement around using AI and formal verification to build safer software. The idea is that with an AI harness over formal proving tools, we can verifiably eliminate *all* bugs from software. [Humans won’t even need to look at code anymore](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html), as long as an AI proved that it meets the formal specification! As my intern project, I decided to test AI’s capabilities on a real, messy target, to see how far we could get with the current models.

One proposed approach is to compile software to a small instruction set such as RISC-V, and then prove that the resulting machine code satisfies a specification in Lean. Recent work has shown that this can work for small, well-defined components, such as [individual EVM opcodes](https://github.com/Verified-zkEVM/evm-asm) and [cryptographic algorithms](https://github.com/leanprover/LNSym/tree/main/Proofs/AES-GCM).

This type of verification is attractive because we can reason about the raw machine code directly, without relying on any assumptions made by the higher-level programming language. For a simple operation such as `ADD`, we can concretely specify how the opcode should behave, and then prove that the actual compiled output always matches that specification. However, when applying this approach to Solana’s CPI, we ran into several problems.

First, CPI does not operate on a small, self-contained state. CPI can interact with the entire runtime’s state, managing the VM memory mapping, the transaction context, the program cache, and much more. As seen in previous bug findings, all of these details play a role in the correctness of CPI. A useful proof therefore has to model much more than the CPI syscall itself.

Additionally, many of the properties we want to prove do not exist directly at the machine code level: the CPU does not have concepts such as memory liveness or account authority. In order to recover these details, we need additional models and instrumentation that relate machine state back to allocations, accounts, and runtime state.

After some experimentation with model checkers such as [Kani](https://model-checking.github.io/kani/) and [CBMC](https://www.cprover.org/cbmc/), we determined that it would not be feasible during my two-month internship to verify useful security properties over the original source code. In order to make progress in our short time span, I would need to make aggressive simplifications to our model of the code.

## Modeling Agave in Lean

In order to verify direct mapping, I created a symbolic heap model in Lean, which assigns each allocation reference a unique ID. Each pointer is expressed as an ID into the heap, and refers to its current state in order to query for liveness and data.

Then, I implemented the behavior of `Arc<Vec<u8>>`, for handling unsharing and resizing. Our model always takes the worst-case path for data reallocation: a vector resize will always invalidate the old backing pointer and initialize a new one. This helps us rigorously eliminate heap use-after-free bugs: if Agave never errors on a heap that constantly moves, then it will never fail on a real heap implementation either.

With this system, I could port Agave code into Lean, and then prove that use-after-free was unreachable in our model of CPI.

Once I had a framework to model basic Rust primitives, I used AI to model the relevant Agave structs and then port each function into Lean. I gave my LLM access to a fixed version of the Agave source code, and had it transcribe each function, using monadic Lean statements to represent state mutations. Here’s an example of the AI-generated translation:

In total, our Agave Lean port included 5,600 lines of code, modeling the transaction and instruction contexts, as well as the full CPI code (with a symbolic memory serialization). Using LLMs, I was able to prove our two original properties on CPI, meaning that no input instruction was able to trigger a heap error or an illegal account write on my model. These theorems were proven with around 50,000 lines of proof code.

Given the capability of AI-assisted formal theorem proving in Lean, surely we should be able to easily reach a conclusion about the correctness of Agave CPI, right?

…right?

## Why CPI is not formally verified (yet)

Although AI can help us prove theorems faster than ever, we still run into issues when applying our tactics to a codebase as large as Agave. Each time we want to expand our model, we need to reconsider its effects on the rest of the system. With a system as complex and interwoven as Solana, this makes a complete proof of the code extremely difficult to create.

As an example, let’s say we want to model Solana’s account serialization deduplication logic in our proof. This code is quite relevant to the correctness of CPI: the serialization behavior determines how programs interact with accounts at runtime. In ABIv1, Solana will serialize the instruction accounts in order, placing a duplicate marker if the account has already been seen:

If we naïvely modeled this code directly by pushing bytes to a list in Lean, like the Agave code does, we would lose information on the accounts. Later proofs would become much messier, as we’d then have to recover fields from byte offsets and reason about their encoding, and prove the bytes still correspond to their original accounts. Raw analysis on this data could easily lead to a state explosion, as the formal verifier needs to consider all the possibilities with memory access.

In order to keep the proof feasible, I kept the VM account state in a structured form. This preserves the information that the CPI logic needs, without forcing the proof to reason about byte offsets.

This simplification preserves the fields CPI cares about, but it diverges from the original implementation. Agave operates directly on VM addresses and memory regions, whose details we omitted in order to generate a usable model for our proofs. By making this simplification, we lose precise understanding of the lower-level details. And those details *are* necessary; issues with memory mapping have been the source of critical vulnerabilities in the past.

This abstraction also introduces new bookkeeping that does not exist in the original code. In the real VM, a duplicate account implements aliasing automatically, but in our Lean model, we have to manually track which views refer to the same transaction account to prove that they remain consistent after each update.

As the model grows, this extra state management accumulates across the codebase, making it even more difficult to maintain. When we translate Agave’s Rust code into Lean, we not only lose precise understanding, but we gain additional complexity!

Because of these modeling issues, I believe that our Lean proof is not strong enough to make clear security guarantees about the Agave CPI implementation.

## What does a formal proof actually guarantee?

Even when the AI output is validated in Lean, we still can’t be sure about the safety of CPI. Formal proofs of large systems are expensive, as it becomes increasingly difficult to model more behavior and bug classes. During my internship, I found that using LLMs with Lean did not result in more efficient bug elimination.

The agentic setup still leaves several gaps behind. Even if an AI-written proof is accepted by the Lean verifier, we don’t know whether it actually means the program is secure, due to several concerns:

1. **Model fidelity**. The LLM-written Lean model may not actually represent the actual behavior of the program. The AI might slightly tweak the semantics of the code in order to fit its model, overlooking potential bug classes.
2. **The compiler**. Even if the code is faithful to the Agave source, the Rust compiler may behave unexpectedly due to undefined behavior in the Agave source code. In order to rigorously prove properties, we’d also have to show that our model has equivalent semantics to functions in the compiled Rust binary.
3. **The prover**. The AI agent may “cheat” in its proof, and exploit a bug in the Lean verifier or runtime. During a one-day side quest in my internship, I managed to identify a [heap use-after-free bug in the Lean runtime](https://github.com/leanprover/lean4/issues/14584) that led to type confusion and RCE. It’s possible that an agent will use one of these bugs to complete its task somewhere hidden in the millions of lines of proof code.
4. **The spec**. The specification of the problem may be incorrect. It is possible to write theorems that don’t actually capture the whole scope of a bug. There might still exist other ways to reach a loss-of-funds bug, if you can reach privilege escalation in a way that bypasses our spec.

Without bridging the gaps in the verification process, a validated proof is basically meaningless: all it says is that the Lean program accepted our long input. Without additional checks, we can’t assume that anything in the proof would actually apply to our actual target program.

When working on such a big problem, it becomes infeasible for humans to review all the modeled semantics that the AI generates. In order to be able to actually trust the code that LLMs generate, we’d need hardened tooling that covers every step of the verification process.

## The future of formal verification

AI can now tell you whether code works. It can review codebases, translate code, and fill proof obligations in Lean all on its own. In the AI era, when execution is cheap and correctness is abundant, building safe software should be easy, right?

My experiments this summer lead me to believe otherwise. While LLMs greatly speed up the mechanical work of formal verification, they do not remove the deep understanding that is required to reason about code.

In the two months I had, I *was* able to model the core CPI code in Lean, and then prove some impressive properties on it, thanks to the acceleration brought by AI. However, the model I had was too crude and simple to find any new bugs. For now, the best I can say is this:

Ignoring the implementation details of Loader V3, program cache, VM bytecode execution, memory mapping, compute budget instructions, ABI layout, and anything else outside of the core runtime account management logic, we can (maybe) assume (if the AI did everything correctly) that Agave CPI with direct mapping will never lead to unauthorized account writes or heap use-after-free bugs.


CPI almost certainly *does* have more bugs, but within the short amount of time I had, I wasn’t able to expand the model adequately enough to generate novel findings. Formal verification is not a one-size-fits-all solution to computer security. With systems as large and complex as Solana, the problem must be broken down into smaller, logical elements to be verified from the ground up. This process is still time-consuming, and requires the dedication of security researchers (who could otherwise be spending their time looking for bugs in a more efficient way).

Agave is also constantly changing. A proof is tied to a particular implementation, and changes to the runtime can invalidate large parts of the model or require old invariants to be reproven. [Klein et al.](https://www.sigops.org/s/conferences/sosp/2009/papers/klein-sosp09.pdf) describe this as “the cost of change”: new features in the runtime, such as direct mapping, fundamentally change how account data is exposed in the VM, requiring researchers to re-evaluate everything. Even if we produced a stronger proof for one version of Agave, the codebase may have evolved significantly by the time the work is complete. Any bugs we encounter in this slow process may have already been found through conventional code auditing. All of these issues make formal verification a less practical approach to cybersecurity.

Verifying large programs like Agave is difficult because their smaller elements are not independent. CPI depends on invariants established by the loader, the SVM, the transaction context, memory mapping, and other runtime components. The correctness of Agave’s program execution relies on the interaction between all of these systems. As the verification scope expands, this task becomes increasingly difficult.

Inside the [Agave serialization code](https://github.com/anza-xyz/agave/blob/5ed01ccff7424c592f84c09d1e0ec4fb2699492a/program-runtime/src/serialization.rs#L31-L43), there is a comment that describes the dilemma that security engineers face:

Formal verification code must be faithful to the original source code, while still conveying enough information to analyze its behavior on a high level. As new functionality accumulates, the interactions between different systems become incredibly complex. Even in the original Rust codebase, these invariants are difficult to manage!

Building a stronger proof of CPI would require integrating more details about the code. In order to achieve this, we would need research into more sophisticated tooling and harnesses, as well as more dedicated manual review. Formal verification is still drastically slower at finding bugs in large systems than targeted security research.

Computer security cannot simply be replaced by an agent in a box with Lean installed. However, formal verification still has potential as a supplement for security auditors. It can give us stronger confidence in specific properties, but is not necessarily able to find novel bugs more efficiently than traditional vulnerability research.

For large systems like Solana, automated theorem proving will likely never be able to model the full program specification while keeping up with its rapid development pace. However, formal verification still shows promise, helping security engineers make the world safer, one component at a time.

Basically, you still need auditooors and security researchers lol
