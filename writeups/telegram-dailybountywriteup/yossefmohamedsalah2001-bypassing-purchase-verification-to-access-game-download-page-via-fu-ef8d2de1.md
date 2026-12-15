# Bypassing Purchase Verification to Access Game Download Page via Fuzzing

- **Source URL:** https://medium.com/@yossefmohamedsalah2001/bypassing-purchase-verification-to-access-game-download-page-via-fuzzing-99d83d6052cc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905080323/https://medium.com/@yossefmohamedsalah2001/bypassing-purchase-verification-to-access-game-download-page-via-fuzzing-99d83d6052cc?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10110 (id 10110)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bypassing Purchase Verification to Access Game Download Page via Fuzzing 😎

Hey everyone! 👋

*I want to introduce myself first Iam*

**Youssef Ibrahim** and i start my journy of hunting in 2022 

and Thats My First Bug Hunting Journey

What is fuzzing first ???

Enumerate hidden files and directories, or parameters that you can find in your hunting. **It's important**.

This game costs 2.00 $ dollar

During my fuzzing assessment on the site https://`████████████`/truewrestle/ using the tool **dirbuster**, I discovered a critical hidden page

I am using command

`dirbuster -u https://████████████/truewrestle/ -l /usr/share/wordlists/dirbuster/directory-list-2.3-medium.txt -t 50`
The scan revealed a sensitive endpoint:

`https://████████████`/`████████████/ipn/`

What’s on the `/ipn/` Page?

I am visiting`/ipn/` shows a message confirming a successful purchase, along with a download link

But When I clicked it Tell Me `Not Found 404` But I am not submitted

## Exploiting the Bypass

By directly accessing the `/ipn/` endpoint, I bypassed the purchase verification mechanism, gaining unauthorized access to the download link.

But i actually make a brute force and get that

`ffuf -u https://████████████/████████████/ipn/FUZZ?FUZZ=5 -w SecLists/Discovery/web-content/parameters.txt`
found that

`https://████████████/████████████/ipn/getDemo.php?id=5`
i get Found 301

until continue to contact with Admin 😂

Then i download it

## Impact and Recommendations

This vulnerability allows unauthorized users to access paid content without payment, which can cause significant financial loss.

## **Recommendations:**

- Implement strong session or token-based verification on sensitive endpoints.
- Ensure pages with purchase-dependent content check user authentication and purchase status.
- Avoid exposing download links or purchase confirmations publicly or without proper authorization.

## Attached:

- Fuzzing until reach `/ipn/` Screenshot of the page showing the purchase confirmation and download link
- know parameter `?id=` in endpoint `/getDemo.php`
- Screenshot of the conversation with the admin

Follow me to see more things
