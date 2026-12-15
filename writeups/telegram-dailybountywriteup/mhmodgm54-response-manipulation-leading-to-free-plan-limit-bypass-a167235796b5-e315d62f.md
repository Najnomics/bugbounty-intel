# Response Manipulation Leading to Free Plan Limit Bypass

- **Source URL:** https://medium.com/@mhmodgm54/response-manipulation-leading-to-free-plan-limit-bypass-a167235796b5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260316084108/https://medium.com/@mhmodgm54/response-manipulation-leading-to-free-plan-limit-bypass-a167235796b5?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12819 (id 12819)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Response Manipulation Leading to Free Plan Limit Bypass

## Introduction

This write-up will describe response manipulation bug and how can lead to a lot of impact depending on the scenario and in my situation it lead to bypass the limits of free user plan

## The Scenario

The application allows users to:

- Create projects
- Invite members to projects

free plan users are limited to inviting only **3 users** per project.

Naturally, I wanted to test whether this restriction was properly enforced

## Discovery Process

### First Attempt — Race Condition

The first idea that came to mind was a race condition attack.

If the server checks the limit and then inserts the new user separately, maybe sending multiple requests simultaneously could bypass it.

Unfortunately it failed.

So I moved on

### Understanding the Invitation Flow

After intercepting the traffic I noticed the invitation process follows this flow:

1. Verify email
2. Check subscription plan & remaining slots
3. Send invitation request

That second step get my attention so i look to it in two situation one i have free places and another when i not have any place in my project

When I still had available places, the response looked like this:

When I reached the limit:

Instead of attacking the final request directly, I tried something simpler.

I intercepted the response that checks the plan limitation and modified:

```
"success": false,
"error":"over limit"
```
to:

`"success": true`
And it worked.

The application proceeded as if I still had available places even though I had already exceeded the limit.

I was able to invite unlimited users.

## Why Did This Work

Because the server trusted the client.

The back-end did not re-validate the subscription limit when processing the final invitation request.

The limit enforcement was effectively happening on the client side.

## End

i wish you benefit from this simple write-up

*أن رجلا جاء إلى رسول الله صلى الله عليه وسلم فقال : ( يا رسول الله ! أيُّ الناس أحبُّ إلى الله ؟ فقال : أحبُّ الناس إلى الله أنفعهم للناس…)*
