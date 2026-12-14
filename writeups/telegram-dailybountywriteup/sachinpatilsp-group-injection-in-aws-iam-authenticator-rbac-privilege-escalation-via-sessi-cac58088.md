# Group Injection in aws-iam-authenticator

- **Source URL:** https://medium.com/@sachinpatilsp/group-injection-in-aws-iam-authenticator-rbac-privilege-escalation-via-sessionname-77bd287bbff9
- **Fetched from:** https://web.archive.org/web/20261111145013/https://medium.com/@sachinpatilsp/group-injection-in-aws-iam-authenticator-rbac-privilege-escalation-via-sessionname-77bd287bbff9
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14973 (id 14973)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Group Injection in aws-iam-authenticator: RBAC Privilege Escalation via `{{SessionName}}`

**A coordinated disclosure story: the finding, the vendor dialogue on fix strategy, and where a documentation fix ends and a code fix begins.**

## Background

aws-iam-authenticator is the security bridge between AWS IAM and Kubernetes RBAC. Many EKS clusters use it — or the recommended replacement, EKS Access Entries — to translate AWS identities into Kubernetes permissions. A flaw in this bridge can have authorization-layer consequences on both sides of it.

One point on ownership, up front: **aws-iam-authenticator is an open-source project maintained under kubernetes-sigs.** AWS is a major contributor and ships it for legacy EKS authentication, but the code itself is upstream Kubernetes community code rather than an AWS-controlled component. That distinction matters later in this post.

This post documents a privilege escalation vector I discovered in aws-iam-authenticator v0.7.11 (latest at time of research), reported to AWS VDP via HackerOne, and resolved through coordinated disclosure. The resolution was a documentation update rather than a code change — which itself became an interesting discussion about where “vulnerability” ends and “misconfiguration” begins.
