# zksecurity-compilers-considered-harmful-2026-12-17

- **Source URL:** https://blog.zksecurity.xyz/posts/compiler/
- **Fetched:** 2026-12-18
- **Researcher:** zksecurityXYZ
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

## My predictions in April have come true

At the beginning of 2026, I was using AI tools to generate [Lean proofs about succinct proofs](https://github.com/zksecurity/simple-rbr-fri). I noticed they can prove theorems about RISC-V assembly code, so I started telling people about that.

On April 2, 2026, in Cannes, I presented a slide with a prediction:

On April 29, 2026, I [wrote](https://blog.zksecurity.xyz/posts/end-coding/)

```
the assembly + Lean paradigm is the final form of software development.
```
Half a year later, companies started announcing machine-checked proofs about assembly or machine code.

- Anthropic [generalized](https://www.anthropic.com/research/formal-verification) the sanitizer and fuzzing approach to arbitrary inputs below a certain length in RISC-V assembly. This used theorem proving in [Rocq](https://rocq-prover.org/).
- Google [announced](https://deepmind.google/blog/introducing-alphaproof-code/) a project involving millions of lines of Lean code to prove security properties, under stated assumptions, of machine code implementing Signal's key exchange and key management.
- Intrinsic Technologies [posted](https://www.intrinsictech.com/blog/rustcrypto-fv) a project proving correctness theorems about x86-64 code produced by the Rust compiler.
- Zellic [announced](https://www.zellic.io/blog/x86-formal-verification-intro/) a project proving properties of a statically linked x86-64 program, including its glibc execution, using a model of x86 and Linux.

I haven't examined the trust boundaries of these projects. How do we get ISA (instruction set architecture) semantics right, get specifications right, and make sure there are no gaps in the middle? Sometimes theorems are not useful at all (for example, when the assumptions cannot ever hold at the same time). Integration is the best way to detect and fix these problems. I'll be happier when the proof chain spans from the physics of hardware up to the security properties during (and after) user-system interactions. Then all intermediate lemmas are proven and are usable at the same time. I don't need to know what they say; only the definitions and the statements at the bottom and at the top matter. The developments seem to be getting closer to end-to-end proofs.

What happened this year? The fuel is tokens. If you spend tokens, you can get Lean proofs about the behavior of realistic software. People (including me) were trying to do all this by hand. I am happily a horse replaced by combustion engines.

After combustion engines replaced horses, logistical planning continued. Even if proof generation is cheap, the economy will prize better ways of getting software with correctness proofs. The first thing to do is to stop getting more software without correctness proofs, especially the kind that is hard to read.

## These projects are big because optimizing compilers make puzzles

We are generating code that is harder to read, and then making sense of it in proof assistants. The projects above produce machine-checked proofs about code coming out of compilers. And they are using compilers that do not provide correctness proofs. The compilers they are using are not formally verified. The compilers do not even produce correctness proofs about each specific compilation run. Compiler developers are not documenting their intuitions as theorems in proof assistants such as Lean, Rocq, Isabelle, HOL4 or ACL2. So whenever these compilers run, they produce a puzzle. Compiled code is a puzzle for those figuring out how the compiler transformed the source code and why those transformations preserved its meaning. AI agents are able to figure this out. That's wasteful.

## Value of abstractions

Math, Inc posted [Abstraction considered helpful](https://www.math.inc/position). I remember a thing in mathematical logic called proof normalization (or cut elimination). It replaces uses of intermediate lemmas with their proofs, which can cause the size of the whole proof to explode. If you remove all abstractions, you get wasteful repetition.

So, state and prove lemmas and apply them repeatedly. That's good. Programming languages are just tools for developing intermediate lemmas.

## What are good abstractions?

Mathematics provides examples of abstractions. Famous mathematical concepts are useful abstractions.

A good abstraction needs a definition. This is a minimum. A good abstraction gathers certain similar things and gives them a name based on a common set of properties that these things share. All the reasoning based on the definition applies to everything in this box. A definition is useful for building a theory and for identifying which things benefit from the theory.

A good abstraction has to be justified by previous developments. You can define a notion of integers (positives and negatives and zero) using just the notion of natural numbers (only zero and positives). Integers can be pairs of natural numbers with some equivalence relation. This is great because when you use integers and prove things, it's also possible to prove the same things using only natural numbers. A good higher-level abstraction is justified using lower-level abstractions.

A good abstraction should be useful for developing theories above it. Abstraction is an interface between the things below and above.

## Most programming languages are not good abstractions

Computer programs work in computers, where electricity comes in and heat and noise go out, so the entropy is very low and everything is very close to math, correct? Wrong.

Most programming languages come without definitions in a proof assistant. Some come with international standards written in English that are often ignored and [give way to some different conventions](https://dl.acm.org/doi/epdf/10.1145/2980983.2908081). There are [lists of ambiguities](https://www.open-std.org/jtc1/sc22/wg21/docs/cwg_toc.html) that are discussed. These standards require interpretation before they can be used for mechanized reasoning. Other programming languages are worse because they don't have a language specification even in English.

All of these programming languages correspond to abstractions without definitions. These language specifications are like texts describing a mathematical concept over dozens of pages. When you ask people to formalize the definition in a proof assistant, they spend decades discussing and approximating the community’s intentions. In these cases, we just have ideas that may or may not converge. In these situations, I don't say we have a definition. Starting from this position is extremely hard:

One might even claim that the exact text of the standard ... is inconsistent, i.e. ... the standard implies anything one likes.
--- Robbert Krebbers, Freek Wiedijk: [Subtleties of the ANSI/ISO C standard](https://www9.open-std.org/JTC1/SC22/WG14/www/docs/n1637.pdf)


Most programming languages are not defined precisely enough to be formalized without human deliberation.

Even if a programming language has a formal semantics, the interpreter used in practice usually carries no proofs in a proof assistant. These programming languages correspond to abstractions that are not yet justified by lower-level abstractions. You have a formal definition of the language and an interpreter (or a compiler), but you have not proven that the interpreter (or compiler) satisfies that definition. If the interpreter or compiler doesn't satisfy the definition, you are willing to repair it, and that is probably doable through successive approximations.

What do we do instead of successive approximations? We can write an interpreter in Lean. The Lean interpreter is the specification, and we can run it. Almost. When Lean extracts to C and C compiles to machine code, we don't get Lean proofs about the machine code.

When you use a compiler that does not come with correctness proofs, you get machine code without proofs. Figuring out what the machine code does is token-expensive. If the compiler is optimizing, it's worse because the machine code is harder to figure out. If the compiler is fast, it's worse because people casually compile millions of lines of source code and produce a lot of machine code without proofs. So compilers are harmful unless they come with proofs. Optimizing compilers are more harmful because they produce harder puzzles. Performant compilers are more harmful because they produce more puzzles fast. Harm is relative to what else you can do. You can use a formally verified compiler.

## Some programming languages can be good abstractions

RISC-V is an ISA and its authoritative specification is available for interactive theorem provers. [CakeML](https://cakeml.org/) is based on a subset of Standard ML with operational semantics in [HOL4](https://hol-theorem-prover.org/) and a formally verified compiler. [Pancake](https://cakeml.org/pancake) is an imperative language with operational semantics and a compiler with correctness theorems (a usable fragment of Pancake has been [ported to Lean](https://flapjack-lang.dev/)). These programming languages have definitions, and they are connected with lower layers.

CakeML and Pancake are relatively easy to reason about. Pancake looks a bit like C, but has much less undefined behavior. That's how Pancake is designed to be easy to reason about.

WebAssembly has a formal semantics, and it is also easy to reason about. WebAssembly doesn't have undefined behavior, and it has control flow structures. Axiom Math [announced](https://axiommath.ai/research/technical-report-openssl/) functional correctness proofs for supported configurations of OpenSSL’s TLS 1.3 client compiled into WebAssembly. The approach is still detective work, but reasoning about WebAssembly is probably more efficient than reconstructing what machine code does.

## Application-specific languages

Creating a formally specified programming language is easy if you start from scratch. Turning an existing programming language into a formally specified programming language takes decades (it is a combination of puzzle-solving and politics).

Creating a formally verified compiler is not that hard if you start from scratch. Turning an existing compiler into a formally verified compiler is quite hard because it is puzzle-solving.

In many cases it's quicker to create a programming language in a proof assistant than to wait for a formal semantics of an existing programming language.

[L](https://github.com/leanprover/con-agua/tree/db10345fdd71c2a3255e1ba9b7ca3790b4a24de8/ConAgua/L) is a programming language for [con-agua](https://github.com/leanprover/con-agua), a Lean proof checker with a proof of its machine code’s soundness relative to reference checkers.

[leanVM](https://github.com/leanEthereum/leanVM) is a zkVM with an instruction set designed especially for signature aggregation.

You might worry about proliferation of languages. The two examples above are intermediate constructions that do not appear in the end-to-end results. Clever setup of intermediate lemmas and intermediate programming languages will be a core of creativity in software engineering. Every application getting coded in its own programming laugnage might even be a good thing because the design of the programming language reveals the design of the codebase. Useful techniques might be copied around and organized into a library (maybe sharing a specification language, perhaps concurrent separation logic).

## Ideas not to worsen the situation

I think our theorem proving capability will far exceed our political ability to discuss and agree on new formal semantics of existing programming languages.

In order to benefit from the increasing theorem proving capability, avoid programming languages without a specification in a proof assistant. Avoid compilers that do not come with correctness proofs.

You can define your own programming language and make a compiler with a correctness theorem. If you are lucky, Pancake, its [Lean](https://flapjack-lang.dev/) or [Rocq](https://galette-lang.dev/) port, or CakeML will already suit your purpose.

For small enough things, skip everything in the middle. You can reason about both Lean functions and assembly code directly in Lean. Kim Morrison [released](https://kim-em.github.io/blog/2026-12-15-programming-languages-are-dead-long-live-lean--assembly/) an experimental Lean package for replacing a Lean function with assembly code accompanied by correctness proofs. When this matures, we'll be able to skip the Lean-to-C and C-to-machine-code compilation passes that do not provide proofs.

Learn to read statements in a proof assistant, and read them.

There's a lot to do. Have fun.

*I used Codex for fixing grammar and style, making a summary, choosing tags and related posts, and adding hyperlinks and a thumbnail to this post. Views are my own.*
