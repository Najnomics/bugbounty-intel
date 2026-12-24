# Unreleased function leads to 150$ bounty

- **Source URL:** https://medium.com/@noureldin1042/unreleased-function-leads-to-150-bounty-c8521e3e3ba8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241106213240/https://medium.com/@noureldin1042/unreleased-function-leads-to-150-bounty-c8521e3e3ba8
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7654 (id 7654)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Unreleased function leads to 150$ bounty

# Story:

Hi ,

The story begin in the past , this was my first bounty in the bug hunting field, and in my luck , it was in a public BBP in hackerone .

# Target:

The target is a paying platform , its for making paying links , while i was hunting i saw a request with a name “/enforce\_mfa” , i didn’t what it is for in the begining , but after i changed the parameter in response body from false to true , I realised that this request is for a function that makes you must make a 2fa to open your account , so i reported it as a “enforce mfa bypass” , after two weeks i opened the application one time and see a team function that you can enforce the invited users to set 2fa to have access for the account!

Steps to produce:

1. Set a simple match and replace to make the “true” to “false”

## Learned Lessons:

Don’t only change from true to false , you can also change from false to true , you may find an unreleased functionality.
