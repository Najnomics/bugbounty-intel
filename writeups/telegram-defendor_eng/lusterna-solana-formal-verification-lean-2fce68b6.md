# 🛡 Certora Releases Lusterna: Lean-Checked Proofs for Solana

- **Source URL:** https://www.certora.com/blog/lusterna-solana-formal-verification-lean
- **Fetched:** 2026-12-14
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2457 (id 2457)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Lusterna: Open-Source Solana Formal Verification with AI Agents & Lean 4

An open-source workflow that brings AI-assisted proof generation and Lean-checked proofs to Solana developers.

AI agents can now write formal proofs about Rust programs in Lean 4. But that also means that they can report a theorem as proved when the proof rests on a sorry, on an axiom the agent added, or on a weaker statement than the one it was asked to prove.

**Lusterna is an open-source formal verification workflow for Solana programs written in Rust. AI agents prepare selected Rust code for Aeneas, an open-source toolchain that translates Rust into Lean 4, and then formalize properties as theorems and prove them. The agents never decide whether a property holds: Lean's kernel checks every proof, and Lusterna derives the verdict from what Lean accepts.** In the worked example below, Lusterna proved four properties of a Solana vault and refuted a fifth, exposing a bug that can block every deposit into the vault.

Certora built Lusterna with support from the Solana Foundation. It is MIT licensed, runs on macOS and Linux, and is available at [lusterna.sh](https://lusterna.sh). It is under active development.

Lusterna works alongside [AutoProver for Solana](https://www.certora.com/ecosystem/solana). AutoProver states properties as CVLR rules and checks them automatically with an SMT solver. Lusterna states properties as Lean theorems and has agents write the proofs. Lusterna is more expressive and is not restricted by fundamental limitations of SMT solvers. The cost is the resources required to produce the proof itself.

## How Lusterna checks AI-generated Lean proofs

Formal verification on Solana has always been limited by labor. Writing specifications and proofs takes specialists, so most teams verify one or two critical programs and leave the rest. Agents lower the cost of that labor without changing what counts as evidence.

Lusterna splits the work in two. Agents read the code, prepare it for Aeneas to translate into Lean, state the properties as Lean theorems and attempt the proofs. Lusterna supervises them: it evaluates their work with deterministic checks and adversarial agents, rejects what does not pass, and iterates. The result therefore does not depend on trusting any single agent.

The checks of the proofs matter most. A proof only counts if Lean accepts it completely, with no gaps left open and no axioms added. A proof may rely on assumptions, but Lusterna strictly limits what they may say, and the final report lists every one of them.

## Four stages from Rust to Lean 4

The input is a Rust workspace and a specification file, lusterna.json. It names the entrypoints that set the verification scope and the properties to check, written in natural language. Each property is either a rule about one or more functions or an invariant of a struct. The example below specifies a share invariant on a vault and a rule on withdraw:

`{`

"entrypoints": \["crate::vault"\],

"properties": \[

{

"id": 1,

"kind": {"Invariant": {"struct": "vault::Vault"}},

"title": "Shares never exceed the total",

"natspec": "A vault never has more shares than its total."

},

{

"id": 2,

"kind": {"Rule": {"fns": \["vault::Vault::withdraw"\]}},

"title": "withdraw burns the requested shares",

"natspec": "If withdraw returns true, the shares and the total both decrease by the requested amount."

}

\],

"infer": false

}

Lusterna then runs four stages. Each stage is a separate agent session, and Lusterna checks the stage's output before the next one starts.

1. **Infer.** Optional. When "infer" is true, an agent proposes further entrypoints and properties from the code and its design document.
2. **Translate.** [Charon](https://github.com/AeneasVerif/charon) and [Aeneas](https://github.com/AeneasVerif/aeneas) extract a pure functional Lean 4 model of the selected code. Lusterna reruns the extraction, checks that Lean accepts the result, and tests any rewritten Rust against the original. An adversarial agent reviews the agent’s changes for faithfulness and minimality.
3. **Formalize.** An agent states each property as a Lean theorem about the model. Lusterna checks that the theorems build, that every property has its theorems, and that no theorem is trivially true, for example by assuming its own conclusion. An adversarial agent checks that each theorem means what its property says.
4. **Prove.** An agent proves each theorem or refutes it with a counterexample, which the report explains for the project team to confirm.

When either check of a stage fails, Lusterna resumes the agent's session with feedback on what needs fixing.

Lusterna commits the Lean project and the report to a `lusterna/` directory on the checked-out branch. The evidence sits next to the code, under version control.

## How Lusterna decides the verdict

For each theorem an agent proves, Lusterna looks at the set of axioms the proof ultimately depends on. Lean reports this set directly, through `collectAxioms` and Lusterna accepts a proof only if that set contains neither `sorryAx` (no proof that relies on sorry anywhere) nor an axiom that the proof files themselves declare (no axiom the agent wrote itself). The agent can also find that a property does not hold. In that case, it returns a description of a counterexample instead of a proof. Lusterna then sorts each property into one of four verdicts, based on what the agent produced and whether Lusterna accepts it:

- **Proven:** Lean accepts every proof, with no sorry and no added axiom. A proof may rely on added hypotheses, each listed in the report.
- **Refuted:** the agent found a counterexample, which the report explains and a reviewer should confirm.
- **Unprovable:** a limitation of the Aeneas extraction prevents a proof.
- **Open:** neither a proof nor a counterexample was found.

To stop agents from gaming a proof, a **Proven** property may only add hypotheses about what surrounds the function under verification, such as claims about the Solana runtime or the state before the call. Nothing about the function itself can be assumed: if it is true, the agent has to prove it. Lusterna checks the justification for each hypothesis and rejects any that breaks this restriction. In particular, hypotheses may not restrict the inputs so that the conclusion holds, which LLMs tend to add when a theorem is hard to prove. That rule closes the shortcut of assuming the answer.

Lusterna writes a Markdown report that opens with the verdict for each property, then covers the verification scope, the trust assumptions and the status of each theorem.

## ToyVault: four proofs and one deposit bug

The repository includes a worked example, [ToyVault](https://github.com/Certora/lusterna/blob/main/examples/toyvault.md), a tokenized Solana vault written with Anchor. Users deposit assets for shares and redeem shares for assets. An admin can add rewards or slash the vault. The spec fixes three properties and lets Lusterna infer up to two more, so overall, five properties were checked.

Lusterna proved that the vault is solvent (it never has more shares than assets) and that deposits and redemptions never reduce assets per share. It also proved the two properties it inferred: returned amounts match the vault totals, and holders can always redeem their shares on a solvent vault. It refuted a fifth property: a vault without shares holds no assets.

Lusterna found a counterexample to that property: when an admin adds rewards to a newly created vault, the vault holds assets with zero shares outstanding. That is a liveness bug: in that state, every deposit fails because it would issue zero shares. Each function looks correct on its own. The bug only appears in the sequence of initializing a new vault and topping up rewards.

The run took about 20 to 30 minutes and cost about $5 to $10 in model tokens. Lusterna changed one function in the Rust source, because Aeneas could not translate it, and property-based tests confirmed the rewrite matched the original. The report lists that rewrite and the dependency items modeled directly in Lean as trust assumptions.

## Lusterna and the Solana Foundation

The Solana Foundation supported the development of Lusterna. Because Lusterna is open source, any Solana team can run it on its own programs and publish the proofs with its code.

Lusterna builds on Certora's earlier formal verification work on Solana, including the [SPL Token-2022 extensions](https://certora.com/reports/solana-foundation-security-report) and the [P-Token program](https://github.com/Certora/SecurityReports/blob/main/Reports/2026/06_04_2026_Solana-P-Token-Formal_Verification.pdf) for the Solana Foundation, and the [SPL Stake Pool program](https://www.certora.com/reports/solana-stake-pool).

## What a Lusterna proof does not cover

A proof establishes one formal statement about selected, translated code under the stated assumptions. It does not establish that a whole program is secure. Three parts of every run stay inside the trust boundary and need human review:

- **Specification fidelity.** The gates reject known bad theorem shapes. They cannot judge whether a Lean theorem says what the natural-language property meant.
- **Translation fidelity.** Aeneas supports a subset of Rust. Code outside it needs adaptation or an opaque stand-in, and each one changes what was verified.
- **Model coverage.** The Lean models are part of what a result trusts: the model Aeneas extracts from the code, any dependency items modeled directly in Lean, and how closely each one matches the Rust implementation.

Lusterna writes these boundaries into the report for each run.

## Open source, with every artifact in your repository

Lusterna is open source under the MIT license and built on open-source tools: Charon, Aeneas and Lean. Everything a run produces lands in your repository: the Lean model of your code, the theorem statements, the proofs and the report. A reviewer can rebuild the proofs with Lean and read each theorem against the property it claims to state.

A formal verification result is only as good as its specification and its trust assumptions. A closed tool that returns only a written summary asks the reader to accept both without seeing either. With Lusterna, both are open to review.

## Lusterna vs AutoProver for Solana

Certora now offers two routes to Solana formal verification. They differ in how a property is stated and how it gets proved.

[AutoProver for Solana](https://www.certora.com/ecosystem/solana), announced at Breakpoint 2026, states properties in Rust, as CVLR rules. AI agents read the program and its design documents and write the rules, and the Certora Solana Prover checks them automatically with SMT solvers. When a property fails, the Prover returns a counterexample. Each property takes little effort. The limit is the solver: some properties cannot be written as rules, and some rules time out or fall outside what a solver can decide. A free AutoProver skill is available at [github.com/certora/autoprover-skill](https://github.com/certora/autoprover-skill). The Certora product adds customized inference for Solana, built on Certora's proprietary datasets, and unlimited Prover compute.

Lusterna states properties as Lean theorems, and agents write the proofs step by step for Lean's kernel to check. Lean can express properties a rule cannot, and no solver limit applies: a property is proven once there is a proof Lean accepts. The cost is effort. Writing proofs takes far more work than running a solver, and that work is what Lusterna hands to agents. Put simply, AutoProver asks a solver to find the answer, and Lusterna has agents write out the argument for Lean to check. Certora plans to bring Lusterna into AutoProver as a Lean backend, so both routes run from one workflow.

Lusterna depends heavily on Charon and Aeneas. Other open-source tools cover different ground: Kani applies model checking to Rust source, and Verus verifies Rust against developer-written specifications.

## Lusterna FAQ

### **Do I need to know Lean to use Lusterna?**

No. Agents prepare the code for Aeneas, which translates it into Lean, and write the theorem statements and the proofs. Lean experience helps when you investigate a hard proof or review a theorem statement.

### **Do I need to rewrite my Solana program?**

No. You start from your existing Rust repository. Some constructs need adaptations before Aeneas can translate them, and the report records each one.

### **Does Lusterna work on every Solana program?**

Not yet. Support depends on the program, its dependencies, the translatable subset of Rust and the properties you choose. Each run records its own scope and limitations.

### **What does a Lusterna run cost?**

Lusterna is free under the MIT license. Model usage is billed by your AI provider; the ToyVault run costs about $5 to $10 in tokens. For larger programs, expect about $100 to $300 in tokens, depending on the size of the codebase and the number and complexity of the properties.

## Installing and running Lusterna

Lusterna runs on macOS and Linux. The build needs a Rust toolchain, opam, Lean 4 and just. Running it needs the Claude CLI, logged in. To build Lusterna with Charon and Aeneas:

`git clone https://github.com/Certora/lusterna && cd lusterna`

just setup   # builds Aeneas and Charon

just install

Write lusterna.json in the root of your Rust workspace, then run Lusterna from the workspace:

`lusterna run`

Start with one property your program cannot afford to get wrong. For an end-to-end verification of a critical Solana program by Certora's team, see [Certora for Solana](https://www.certora.com/ecosystem/solana). To get properties you can check in CI, use [AutoProver for Solana](https://www.certora.com/ecosystem/solana).
