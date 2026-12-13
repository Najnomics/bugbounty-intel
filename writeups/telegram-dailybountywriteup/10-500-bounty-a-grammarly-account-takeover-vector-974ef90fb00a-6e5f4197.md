# $10,500 Bounty

- **Source URL:** https://infosecwriteups.com/10-500-bounty-a-grammarly-account-takeover-vector-974ef90fb00a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250519204723/https://infosecwriteups.com/10-500-bounty-a-grammarly-account-takeover-vector-974ef90fb00a
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9661 (id 9661)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $10,500 Bounty: A Grammarly Account Takeover Vector

## When a Space Breaks the System: How Improper Entity Validation Led to a Full SSO Denial and Potential Account Takeovers

In today’s interconnected SaaS ecosystem, Single Sign-On (SSO) is the cornerstone of secure scalable access control. But what happens when a seemingly innocent string a trailing space becomes the key to hijacking access entirely?

That’s exactly what researcher cache-money uncovered in Grammarly’s SSO flow earning a $10,500 bounty for exposing a bug that could deny service for entire organizations and potentially lead to user account takeovers.

**Background: Grammarly and SSO Integration**


Grammarly Business allows organizations to centrally manage access via SAML-based SSO. Typically each organization sets up a unique entityId (Identity Provider Issuer) allowing secure login via corporate identity providers.

But in this case the system failed to sanitize and validate entity IDs properly resulting in a dangerous edge case.

## The Bug: When entityId + “ “ ≠ entityId

The vulnerability stemmed from inconsistent handling of entityId values:

- The SAML Response verification…
