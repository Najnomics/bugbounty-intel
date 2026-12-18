# Race conditions / TOCTOU / limit overrun

_Harness check spec. Every signal, payload and automation note below is drawn from the cited local files (full verbatim text under `posts/`, `writeups/`, `projects/`). Nothing here is invented; where a source only states a pattern, no concrete payload is asserted._

_No concrete findings mined into `findings.jsonl` for this class yet. Placeholder for harness coverage._

## Added 2026-12-18

Gift-card purchase race: "buy gift card race condition and u get 3-4x what u buy gift card for" (details undisclosed). Test parallel buy/redeem/apply requests on gift-card endpoints and check the balance afterwards. Source: [@mdp_sec](../../posts/mdp_sec/2026-12-18-2133715736132817083.md).
