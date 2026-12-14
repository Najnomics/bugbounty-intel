# Stored DoS via Missing Parameter

- **Source URL:** https://medium.com/@mostafaabogoda8/stored-dos-via-missing-parameter-4e0394f211d4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260426120926/https://medium.com/@mostafaabogoda8/stored-dos-via-missing-parameter-4e0394f211d4
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13370 (id 13370)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Stored DoS via Missing Parameter**

**بِسْمِ اللَّهِ الرَّحْمَنِ الرَّحِيمِ** ─────────────

**اللهم صلِّ وسلّم وبارك على سيدنا محمد**

Server-side validation issues are often underestimated, but sometimes a single missing parameter can lead to a full service disruption.

In this write-up, I’ll walk through how a simple input validation flaw led to a **stored Denial of Service (DoS)** affecting product pages.

## Target Overview

The target was an online platform that allows users to submit reviews on product pages.

Each review request includes multiple :

`note_global=20&review=f&review_goods[]=&review_bads[]=&action2=submit_review&prod_id=17306&usid=<valid_usid>``note_global`
This parameter represents the user’s rating for a product, and it accepts specific numeric values: — 20 → Negative rating (Dislike) — 100 → Positive rating (Like)

## Discovery

While testing the review submission functionality, I started analyzing how the backend handles malformed input.

Normally, when submitting a valid request:

`POST /en/<prod_id>-buy-<product-name>/``note_global=20&review=f&review_goods[]=&review_bads[]=&action2=submit_review&prod_id=17306&usid=<valid_usid>`
The server responds with:

`{"success": true}`
Everything looked normal — until I tried something slightly unexpected.

then I tried a slightly different approach.

I sent **note\_global** as an empty value:


note_global=&review=ssss&review_goods%5B%5D=&review_bads%5B%5D=&action2=submit_review&prod_id=22401&usid=
The server responded with:

`{"error":"All the fields must be filled."}`
This shows that the backend does validate the parameter

So I took it one step further.

I removed the **note\_global** parameter entirely from the request:

`review=f&review_goods[]=&review_bads[]=&action2=submit_review&prod_id=17306&usid=<valid_usid>`
Interestingly, the server did not return an error.

Instead, it responded with:

```
HTTP/2 200 OK
{"success": true}
```
At this point, everything looked normal. No crash. No validation error. Nothing suspicious. But then I refreshed the product page I got this

The page was completely unusable.At first, I thought it might be a temporary glitch.

So I refreshed again.

Same result.

Then I opened the page in an incognito window.

Still broken.

I even tried accessing it from another account…

Nothing changed.

— -

The page was **completely broken for all users**.

This means:

- The invalid data was **stored**
- The rendering logic failed permanently
- The page remained inaccessible until manual intervention

**This vulnerability allows:**

Any user to break any product page

Persistent Denial of Service

No special privileges required

Potential for automation → mass disruption

**From a business perspective**:

Loss of sales (users cannot access product page)

Damaged user experience

Platform instability

## **Disclosure & Reward**

I reported the issue responsibly to the security team.

The vulnerability was:

Acknowledged

Confirmed

Rewarded with **bounty**
