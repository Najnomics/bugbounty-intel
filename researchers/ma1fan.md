# @ma1fan

Compiled 11 Nov 2026 (WAT). Full verbatim post text lives under [`posts/ma1fan/`](../posts/ma1fan/).

| Field | Value |
| --- | --- |
| X | [@ma1fan](https://x.com/ma1fan) (user id 259729223, joined 2011-03-02) |
| Name (profile) | Nolan | ExVul |
| Followers (11 Nov 2026) | 5438 |
| Bio (verbatim) | Founder of @exvulsec @exfing_browser, All Stars @immunefi. Security Researcher, Ex @huawei, In time monitor: https://t.co/cFuPcoekT1 |
| Specialty | Web3 |
| Platforms | Immunefi (All Star per bio) |
| Evidence of valid finds | Compiler bug report. |

## Key findings and analysis

_No single post in this capture describes a specific vulnerability in enough detail for a root-cause write-up; see the posts list and writeups below._

## All captured posts (verbatim files)

- 2026-10-19 — Lol. Reported a smart contract compiler bug I assessed as Critical. Waited a month. The team said they found n — [`posts/ma1fan/2026-10-19-2112203544350880105.md`](../posts/ma1fan/2026-10-19-2112203544350880105.md) · https://x.com/ma1fan/status/2112203544350880105
- 2026-10-29 — This is a interesting bug and great writeup! — [`posts/ma1fan/2026-10-29-2115690656077382003.md`](../posts/ma1fan/2026-10-29-2115690656077382003.md) · https://x.com/ma1fan/status/2115690656077382003
- 2026-10-22 — No compromises when it comes to user safety. Another rigorous audit in the books, report dropping very soon. L — [`posts/ma1fan/2026-10-22-2113150455232803112.md`](../posts/ma1fan/2026-10-22-2113150455232803112.md) · https://x.com/ma1fan/status/2113150455232803112
- 2026-10-05 — We just added screenshots and annotations to ExVul Decompiler 📸 — [`posts/ma1fan/2026-10-05-2107053390211731457.md`](../posts/ma1fan/2026-10-05-2107053390211731457.md) · https://x.com/ma1fan/status/2107053390211731457
- 2026-10-29 — Loved working with the  @0xHedgehood  team on this one! 🦔 — [`posts/ma1fan/2026-10-29-2115824592875045259.md`](../posts/ma1fan/2026-10-29-2115824592875045259.md) · https://x.com/ma1fan/status/2115824592875045259

## Writeups saved (full text)

- None fetched in this pass.

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 1 finding(s). Full verbatim posts under `posts/ma1fan/`._

- **Range-proof soundness: a,b not bound in transcript before c derived (Agave)** (`zk-circuits`)
  - post: https://x.com/ma1fan/status/1923289818529923306
  - local: `posts/ma1fan/ARCHIVE.md`, `data/x_posts.jsonl`

## 2026-12-17 run additions

- **Initia MoveVM signer forgery (2026-12-16, ~3.47M USDC, L1 halted):** quoted @initia ("Why has Initia's MoveVM always sucked?"). Bug class: Move capability forgery (forged `ConstructorRef` via `json::unmarshal` + `copyable_any::unpack` label-only check → `object::generate_signer`, reported mechanism). Root cause: deserializer could construct a capability type. How found: attacker exploit; analysis by PandaSecurity/Telem. Takeaways: fuzz bytes→T paths for capability structs; governance limits fall to any signer forgery. Post: [`2133398650755924342`](../posts/ma1fan/2026-12-17-2133398650755924342.md). Writeups: [PandaSecurity](../writeups/ma1fan/pandasecurity-initia-movevm-address-impersonation-usdc-drain-2026-12-16.md), [Telem](../writeups/ma1fan/telem-initia-l1-drained-forged-signer-exploit-move-2026-12-16.md), [DefiPrime](../writeups/ma1fan/defiprime-initia-movevm-halt-2026-12-16.md), [Initia Nov-9 infra post-mortem](../writeups/ma1fan/initia-infra-exploit-post-mortem-261215-pdf.md).
