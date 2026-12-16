# zksecurity-pq-tracker-pq-migration-guidance-2026-12-16

- **Source URL:** https://blog.zksecurity.xyz/posts/pq-tracker/
- **Fetched:** 2026-12-16
- **Researcher:** zksecurityXYZ
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Today we are releasing [PQ Tracker](https://pq.zksecurity.xyz/) and announcing the introduction of quantum-readiness scans in [zkao](https://zkao.io).
The PQ Tracker contains both our, pragmatic, guidance to recent revelations, 
how to migrate different systems and what to migrate to, on which timeline.
It also tracks deployments, standardization efforts, 
additional signature/KEM candidates and their tradeoffs (along with our recommendations).
We hope it becomes your one-stop guide for how to transition different cryptographic systems,
including advanced systems where we have special expertise,
both on a short timeline (to deal with current pre-quantum attacks) and on a longer timeline (to deal with the quantum threat).

## zkao Quantum-Readiness Scans

The quantum-readiness scan in [zkao](https://zkao.io) produces a report that gives you an initial assessment of the engineering effort required for a complete post-quantum migration of your project. It estimates the difficulty of the migration, points out the hard parts with references to your code, and maps out the blockers that may arise from third-party dependencies. It also proposes alternatives for each quantum-vulnerable algorithm it finds, based on the latest standards and cryptanalytic results.

As part of our early-access rollout, we are offering **free quantum-readiness scans** to selected projects. [Get in touch with us](https://zksecurity.xyz/contact) to discuss a scan of your project.

As an example, we used our quantum-readiness scan on [wireguard-go](https://github.com/WireGuard/wireguard-go).

A score of 34 out of 100 means that a redesign of the core protocols will be needed, as there is no straightforward post-quantum alternative. The main threat is exposure to harvest-now-decrypt-later attacks.<sup>[1](#fn:wireguard-creator)</sup> As it stands, wireguard-go does not have any dependencies it must wait on before migrating.

[Explore the PQ Tracker](https://pq.zksecurity.xyz/), check out [zkao](https://zkao.io) and stay tuned for more.

1. Our scan's conclusion was already a known fact for WireGuard and [has been addressed](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html) by its creator, Jason Donenfeld. [↩](#fnref:wireguard-creator)
