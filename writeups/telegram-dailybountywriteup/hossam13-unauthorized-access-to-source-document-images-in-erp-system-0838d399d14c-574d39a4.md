# Unauthorized Access to Source Document Images in ERP System

- **Source URL:** https://medium.com/@hossam13/unauthorized-access-to-source-document-images-in-erp-system-0838d399d14c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905080234/https://medium.com/@hossam13/unauthorized-access-to-source-document-images-in-erp-system-0838d399d14c?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9797 (id 9797)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Unauthorized Access to Source Document Images in ERP System

**بِسْمِ اللَّهِ الرَّحْمَـٰنِ الرَّحِيمِ وَقُلْ رَبِّ أَدْخِلْنِي مُدْخَلَ صِدْقٍ وَأَخْرِجْنِي مُخْرَجَ صِدْقٍ وَاجْعَل لِّي مِن لَّدُنكَ سُلْطَانًا نَّصِيرًا**

\[الإسراء: 80\]

My name is [**Hossam Hussein**](https://web.archive.org/web/20250905080234/https://x.com/h_hussein11), and I am a [**Bug Bounty Hunter**](https://web.archive.org/web/20250905080234/https://app.intigriti.com/researcher/profile/hossan_11).

I discovered this vulnerability during my testing and decided to share it in this writeup.

I am also working in **collaboration with** [**Eslam Adel**](https://web.archive.org/web/20250905080234/https://x.com/Soo000ly). He is not just a work partner — he is my **brother since childhood** and a true friend.

## Target Information

The target is a **private bug bounty program**, and for the purpose of this writeup, we will refer to it as: **free-palestine.com**

**ERP system**.

*An ERP (Enterprise Resource Planning) system is software that helps companies manage their daily business activities such as accounting, procurement, project management, and supply chain operations — all in one place.*


## Summary

While testing the ERP system used by **free-palestine.com**, I found an **authorization bypass** vulnerability.

This issue allows **unauthorized users** to access and view **restricted images** related to the **Purchasing** category.

The exposed images also contain **EXIF metadata**, which may include sensitive information such as date, time, device details, and even location data.

This vulnerability could lead to **information leakage** and unauthorized access to internal documents.

## Proof of Concept (PoC)

**- Understanding the System First:** We logged in using

**Account A**, which has full permissions.

We explored the ERP system and focused on the

**Source Document Images**section under the

**Purchasing**category.

**- Observing How Images Are Loaded:** We noticed that images were loaded through this endpoint:

`GET /api/internal/photos/imagelist/ HTTP/2`
The response included a list of images with their

`photo_id`.
We also found that each image could be accessed directly using:

`GET /api/internal/photos/<photo_id> HTTP/2`
**- Testing with a Low-Permission Account:** We switched to

**Account B**, which has

**no access to the Purchasing section**.

We replaced the

`Cookie` and `org-id` headers with Account B’s values.
Then, we sent the same request to:

```
GET /api/internal/photos/imagelist/ HTTP/2
```
**💥 First Surprise:**
The server responded with the full list of image data, even though this account shouldn’t have access.

**- Trying to Access a Specific Image:** We picked a

`photo_id` from the list and sent the request:`GET /api/internal/photos/<photo_id> HTTP/2`
Still using Account B’s headers.

**💥 Second Surprise:** The image was downloaded successfully without any permission checks.

**- Checking for Sensitive Metadata:** We opened the image and found

**EXIF metadata**.

It included sensitive details like:

- Timestamps
- Device info
- Camera settings
- And more

## ✅ Final Result:

We confirmed that any unauthorized user could access restricted images and sensitive metadata by simply using a low-privilege account. This is a clear **Privilege Escalation vulnerability**.

## Impact

Unauthorized users can access sensitive images and their metadata.

This leads to:

- Exposure of confidential documents.
- Leakage of sensitive information in image metadata.
- Serious security and privacy risks for the company.

## Report Timeline

## 👨💻 Researchers

This vulnerability was discovered by:

🧑💻 **Hossam Hussein:**

🔗 [Twitter](https://web.archive.org/web/20250905080234/https://x.com/h_hussein11)

🔗 [LinkedIn](https://web.archive.org/web/20250905080234/https://www.linkedin.com/in/hossam-hussein-393a05247/)

🐞 [HackerOne](https://web.archive.org/web/20250905080234/https://hackerone.com/hossam13)

🔐 [Intigriti](https://web.archive.org/web/20250905080234/https://app.intigriti.com/researcher/profile/hossan_11)
