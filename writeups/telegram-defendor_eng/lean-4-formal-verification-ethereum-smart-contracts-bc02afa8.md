# 🧮 Lean 4 Can Prove Smart Contract Math Holds for Every Input

- **Source URL:** https://www.pashov.com/blog/lean-4-formal-verification-ethereum-smart-contracts
- **Fetched:** 2026-12-25
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2500 (id 2500)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Formal Verification

# Lean 4 Formal Verification for Ethereum Smart Contracts: What It Is and Where It Fits

How Lean 4 works, how it compares to manual audits, Foundry fuzzing, and Halmos, and how to apply it to a Solidity codebase.

Formal verification

Lean 4

Proofs over every valid input, checked by a small trusted kernel.

Lean 4 formal verification lets you prove mathematical properties about smart contracts using a small, strict proof checker. For years, interactive theorem proving stayed mostly in academia because writing proofs by hand took months.

Two things changed for Ethereum security: executable EVM and Yul semantics now exist in Lean 4, and coding agents can draft routine proof scripts against Lean’s type checker. Here is what Lean 4 does, how it fits next to manual audits, fuzzing, and Halmos, and what a green build actually guarantees.

### What Lean 4 is (and how its kernel works)

Lean 4 is a compiled functional programming language and interactive theorem prover built on dependent type theory. You write executable models of protocol math or state transitions, state invariants as theorems, and prove they hold for every valid input.

Its security value comes from a strict trust boundary: tactics, editors, and AI agents are untrusted. They only search for proof terms. Lean’s small core kernel type-checks every logical step and rejects any skipped edge case.

You can verify that boundary with two checks: running `#print axioms` to confirm only Lean’s standard axioms (`propext`, `Classical.choice`, `Quot.sound`) with zero `sorryAx`, `native_decide`, or custom axioms, and replaying `.olean` artifacts through `lean4checker`.

### Why Lean 4 is reaching Ethereum smart contracts now

1. **Real EVM, Yul, and Solidity tooling exists.** Open-source projects now provide executable EVM and Yul semantics tested against official Ethereum conformance suites (`EVMYulLean`), Yul verification (`Clear`), Lean-to-Yul/EVM compilers (`Verity`), and executable Solidity semantics (`solidity-lean`).
2. **Coding agents work well against a strict type checker.** Unlike generated Solidity, which can hide subtle bugs behind passing unit tests, every Lean proof step is checked mechanically by the kernel. Agents iterate through repetitive tactics while security engineers focus on threat modeling and specs.

### How Lean 4 compares to manual audits, fuzzing, and Halmos

Lean 4 does not replace manual audits, Foundry fuzzing, or SMT symbolic tools like Halmos and Kontrol. Each layer catches different bugs:

| Security layer | Core question answered | Strength | Natural limit | 
|---|---|---|---|
| Manual audit | Does the design hold up against real attackers? | Business logic, economic attacks, bad assumptions | Point-in-time; human coverage | 
| Fuzzing (Foundry / Echidna / Medusa) | Can random call sequences break invariants? | Fast, native, permanent CI gate | Checks sampled paths only | 
| SMT / Symbolic (Halmos, Kontrol) | Can a solver find a violating input? | High automation, concrete counterexamples | Loop bounds, timeouts on non-linear math | 
| Interactive proving (Lean 4) | Does this property hold for all inputs? | Unbounded induction, non-linear math, executable specs | Requires clean specs and modeling | 

Halmos is ideal for bounded symbolic testing inside Foundry syntax. Lean 4 handles unbounded induction and heavy non-linear math without solver timeouts, making it well suited for AMM curves, lending accrual, vault rounding, and core accounting invariants.

### Three levels of Lean 4 verification for Solidity

Formal verification in Lean 4 does not have to be all-or-nothing. You can structure the work across three levels of depth:

- **Layer 01 - Clean-room spec in Lean 4:** Write a short plain-English and Lean 4 specification of core math and state transitions independent of Solidity, and prove it self-consistent.
- **Layer 02 - Foundry-to-Lean differential CI:** Compile the Lean model with `lake build` and replay it against untouched Solidity via Foundry (`vm.ffi` or batch replay). It is empirical testing rather than a bytecode proof, but it surfaces arithmetic bugs fast, produces Foundry PoCs, and stays in CI.
- **Layer 03 - Compiled-code proofs:** Once core contracts freeze, bridge compiled Yul or EVM semantics to the abstract Lean spec (for example, via single-call refinement bridges) and verify with independent kernel checks.

Independent specs matter. Porting a Solidity Newton-Raphson square root loop line by line copies any off-by-one bug straight into your model. Instead, state only the mathematical property a floor square root must satisfy:

/-- Independent specification of floor integer square root over Nat. -/
def IsFloorSqrt (n r : Nat) : Prop :=
  r \* r ≤ n ∧ n \< (r + 1) \* (r + 1)

Prove a simple binary search satisfies IsFloorSqrt, then run it differentially against the optimized Solidity helper in Foundry. Any mismatch hands you an immediate failing test case.

### What a green Lean 4 build does not guarantee

Lean’s kernel checks that your proof matches your specification. It cannot check whether your specification matches your protocol’s economics or your deployed bytecode.

Four failure modes can still make a compiling Lean 4 proof meaningless:

- **Circular specifications:** Translating Solidity math line by line only proves the code matches a copy of itself.
- **Vacuous preconditions:** In logic, P x → Q x holds trivially whenever no reachable state satisfies P x, guarding nothing.
- **Hidden axioms or shortcuts:** Leftover sorry (sorryAx), native\_decide, or unreviewed custom axioms widen what you must trust outside the kernel.
- **Unreadable models:** If a lead engineer cannot read and validate the spec in ten minutes, nobody can verify it matches business intent.

### Conclusion

Lean 4 gives Ethereum security engineers something fuzzing and bounded solvers cannot: machine-checked proofs over unbounded math and state transitions, backed by a small trusted kernel. It works best alongside manual audits and Foundry invariant suites, not as a replacement for them. Keep specifications short, independent, and readable, verify the axiom boundary, and match proof depth to the actual risk of your contracts.

### Frequently asked questions

## Does Lean 4 replace manual smart contract audits or Foundry fuzzing?

No. Audits catch design, oracle, and integration flaws outside formal specs, and Foundry fuzzing tests behavior on every commit. Lean 4 complements both by proving unbounded math and accounting invariants.

## How is Lean 4 different from symbolic testing tools like Halmos?

Halmos runs SMT solvers over bounded EVM paths inside Foundry tests. Lean 4 is an interactive theorem prover suited for unbounded induction, complex non-linear math, and compiled differential reference models.

## How can a team check whether a Lean 4 proof is sound?

Run #print axioms on target theorems to verify zero sorryAx, native\_decide, or custom axioms, replay .olean files with lean4checker, check preconditions are reachable, and review the spec independently of Solidity.

Building a DeFi primitive and want manual audits, Foundry invariant suites, or a clean-room Lean 4 spec with differential CI? [Reach out to Pashov Audit Group.](https://www.pashov.com/services/formal-verification)

Newsletter

## Get new research by email.

One email when a new post is out. No spam, unsubscribe any time.
