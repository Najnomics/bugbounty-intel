# $1000 Bounty

- **Source URL:** https://medium.com/h7w/1000-bounty-reset-any-password-474606e18441?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821175822/https://medium.com/h7w/1000-bounty-reset-any-password-474606e18441
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10338 (id 10338)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $1000 Bounty: Reset any password

## A simple logic flaw in Pixiv’s password reset flow enabled unrestricted verification code brute-forcing — earning a $1000 bounty

# Introduction

While most security systems carefully monitor sensitive flows like password resets, it only takes one missed check to open a door for attackers. This write-up details how a seemingly harmless flaw in Pixiv’s verification code handling turned into a critical vulnerability — one that allowed any account’s password to be reset by brute-forcing the 6-digit code.

Let’s walk through the steps, understand the impact, and highlight how such mistakes can be avoided.

# Understanding the Flow

Pixiv’s password reset process includes three major steps:

1. Enter the email address to request a password reset

2\. Submitting the 6-digit verification code received via email
