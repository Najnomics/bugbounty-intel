# Your GitHub OIDC Token Looks Secure. But Is Your Cloud IAM Policy Trusting the Right Identity?

- **Source URL:** https://medium.com/@psaibtech/your-github-oidc-token-looks-secure-but-is-your-cloud-iam-policy-trusting-the-right-identity-a2efc02070e0
- **Fetched from:** https://medium.com/feed/@psaibtech
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15058 (id 15058)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*The token had an immutable subject. The cloud provider accepted it. Everything looked correct.*

So I started asking a different question.

What if the identity inside the token was not the identity actually used by the cloud permission policy?

That question led me into a surprisingly interesting corner of cloud security: GitHub Actions OIDC and Google Cloud Workload Identity Federation.

### The security assumption

Modern CI/CD pipelines increasingly use OpenID Connect instead of storing long-lived cloud credentials inside GitHub repository secrets.

It is a meaningful security improvement.

GitHub can issue short-lived identity tokens, and Google Cloud can exchange trusted identities for temporary cloud access.

But there is one detail worth investigating.

An OIDC token contains multiple claims.

Some represent stable numeric identity. Others represent human-readable names.

And those names can change.

### Here is where things get interesting.

Imagine a deployment repository called:

acme/deploy-prod

Your cloud configuration trusts that repository to access a production service account.

The repository has a numeric identity too.

Now imagine the original repository disappears, while a different repository later obtains the same visible name.

Would your cloud IAM policy distinguish the two identities?

Or would it see the familiar repository name and trust it?

That is the question I wanted to investigate.

### The detail most people might overlook

GitHub’s immutable subject claims and Google Cloud’s custom attribute mappings are separate parts of the authentication chain.

A secure-looking sub does not automatically prove that every IAM authorization decision uses the same immutable identity.

The provider mapping matters.

The attribute condition matters.

And the final service-account IAM binding matters.

One weak link can make the entire trust relationship behave differently from what an administrator expects.

### I built a test around one simple idea

Keep the repository name identical.

Change the numeric repository ID.

Then compare the authorization decisions of a name-based policy and an immutable-ID-based policy.

The result exposes an important difference between trusting a label and trusting an identity.

But there is a catch: a synthetic policy test is not proof of a live cloud vulnerability. A real finding requires reproducing the authorization behaviour in an authorized environment.

### The bigger lesson

When reviewing cloud CI/CD security, do not stop at:

“Does this workflow use OIDC?”

Ask:

“Which exact identity claim is trusted when cloud access is granted?”

That question can reveal configuration risks that a simple JWT decoder or secret scanner will never explain.

I have documented the identity chain, the test methodology, the claim collision scenario, and the hardening approach in a practical HackLogs cloud-security research note.

**Read the complete investigation on HackLogs:**

[https://hacklogs.com/oidc-claim/](https://hacklogs.com/oidc-claim/)

*Research note · Cloud Security · GitHub Actions · Google Cloud WIF · OIDC Trust*
