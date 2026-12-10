# How I Got a Four-Digit Bug Bounty From Grammarly

- **Source URL:** https://medium.com/@dreadpacket/how-i-got-a-four-digit-bug-bounty-from-grammarly-698f1e492b0d
- **Fetched from:** https://medium.com/feed/@dreadpacket
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Sometimes, big bugs hide in the simplest places. While testing Grammarly’s document upload feature, I noticed a tiny detail in the upload response, a parameter called blobId. Naturally, my curiosity kicked in: *what happens if I change it?*

### The Test

I uploaded a document from my account, and Grammarly returned a blobId, basically the file’s secret ID. Here’s what the request looked like:

POST /xxxxxx/xxxxx/xxx

Host: xxx.grammarly.com

Content-Type: application/json

```
{
  "blobId": "bl-5geoz6PRk-",
  "fileName": "test.docx"
}
```
Curious, I opened a new browser session with a different account and sent the same blobId. And then boom, the server returned the file. No questions asked. No ownership check. Just the file, like it was saying, *“Here you go, enjoy!”*

### What Happened

The system trusted the blobId alone instead of checking who owned the file. This is called an **IDOR (Insecure Direct Object Reference)**. In simple words: if someone knows a file’s ID, they could access someone else’s file.

### Takeaway

Always check ownership and never blindly trust file IDs. And sometimes, a little curiosity can pay off literally.

Thanks to Grammarly for quickly addressing the issue and acknowledging my report with a four-digit $$$$ bounty. It was a great reminder that curiosity, when combined with responsible reporting, can lead to positive outcomes.

**Reported on:** September 14, 2025

**Fixed on:** October 9, 2025

### Contact

If you’d like to connect or learn more about my work, you can reach me at:
