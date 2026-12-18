# GitHub Actions DoS

- **Source URL:** https://masimshahzad.medium.com/github-actions-dos-the-5-000-commit-hash-collision-f62acb176cb1
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Teddy Katz forged a commit sharing a 7-character short hash and broke GitHub Actions builds worldwide during the private beta

*AI-assisted: drafted with AI help from public sources, then reviewed and edited. This is an analytical case study of a public disclosure, not my own discovery.*

*Cover: AI-generated illustration.*

This GitHub Actions DoS took two minutes of laptop time and no special access. Teddy Katz created a commit whose short hash matched the version of an official action that GitHub’s setup wizard pinned, and every build using it started failing. GitHub paid $5,000 and changed how workflows reference code.

***Disclaimer:*** *Educational and defensive use only. Teddy Katz found this in GitHub’s private bug bounty program for the Actions beta in December 2018 and published the write-up on 12 November 2019, after the fix. He has said he should have tested on his own repository first; do not repeat this against real projects.*

### Vulnerability Overview

- **Type:** Denial of service through an ambiguous, truncated commit reference in CI configuration
- **CWE (analytical mapping):** CWE-328 (Use of Weak Hash, via truncation), CWE-829 (Inclusion of Functionality from Untrusted Control Sphere)
- **CVE / CVSS:** Not reported
- **Bounty:** $5,000, per the researcher

### How the GitHub Actions DoS Worked (high level)

In the 2018 beta, GitHub’s workflow wizard wrote a reference to an official action as a repository plus a commit. The commit was a 7-character short hash, not the full 40-character ID. At run time, the runner downloaded that action’s code as an archive using the short hash.

Short hashes are a convenience. Git only resolves them while exactly one commit matches. By the birthday problem, a repository with around 19,300 commits is already likely to contain a natural collision, and anyone can create one on purpose much faster by generating commits until the first seven characters match. Katz had built a joke tool for exactly that years earlier.

The remaining question was write access, which he did not have. He did not need it: GitHub shares commit objects between a repository and its forks. He forked the official action, pushed his colliding commit to the fork, and the short hash became ambiguous for the original repository too.

GitHub’s archive endpoint did not pick a commit. It returned “not found”, and every Actions build that used that pinned action failed. Deleting the fork did not help.

The timeline is short. On 19 December 2018 around 22:00 UTC (20 December, about 03:00 PKT) he pushed the commit, contacted GitHub’s security team within minutes, and roughly 45 minutes later GitHub cleared the outage by running git garbage collection on the repository. The bounty came on 4 January 2019. In the following week, the wizard switched to full 40-character hashes.

### Business Impact

CI is the software supply chain. A dependency that any outsider can make unresolvable stops releases and security patches. In my assessment, a resolver that simply picked one match could have run attacker code instead of failing.

### Fixing the GitHub Actions DoS Pattern (my own analysis)

**1. Pin dependencies by full commit SHA,** never by short hash or mutable tag.

**2. Make resolvers fail closed** on short or ambiguous references, and say why.

**3. Only trust commits reachable from the upstream repository’s own refs,** not objects that arrived through a fork.

\# Pseudocode: resolve an action reference safely

import re

FULL\_SHA = re.compile(r"^\[0-9a-f\]{40}$")

def resolve\_action(ref, repo):

owner\_repo, \_, commit = ref.partition("@")

if not FULL\_SHA.match(commit):

raise ValueError("pin actions to a full 40-character commit SHA")

obj = repo.lookup(owner\_repo, commit)

if obj is None:

raise LookupError("commit not found")

if not repo.reachable\_from\_own\_refs(owner\_repo, commit):

raise PermissionError("commit only exists in a fork network")

return repo.archive(owner\_repo, commit)

### Key Takeaways

- Abbreviated identifiers are for humans in the moment, not for long-lived config.
- Shared storage across forks quietly extends who can affect a repository.
- Test disruptive ideas on infrastructure you own.

### Credit & Sources

Research by **Teddy Katz**. Primary source: [How I accidentally took down GitHub Actions](https://blog.teddykatz.com/2019/11/12/github-actions-dos.html), 12 November 2019. Facts come from that source; analysis and code are original.

Next breakdown: another real bug bounty case. Follow @masimshahzad for daily bug bounty breakdowns.
