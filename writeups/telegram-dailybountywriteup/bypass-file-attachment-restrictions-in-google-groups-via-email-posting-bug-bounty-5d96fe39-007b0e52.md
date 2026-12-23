# Bypass File Attachment Restrictions in Google Groups via Email Posting | Bug Bounty

- **Source URL:** https://ph-hitachi.medium.com/bypass-file-attachment-restrictions-in-google-groups-via-email-posting-bug-bounty-5d96fe39e46d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250414163635/https://ph-hitachi.medium.com/bypass-file-attachment-restrictions-in-google-groups-via-email-posting-bug-bounty-5d96fe39e46d
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9353 (id 9353)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bypass File Attachment Restrictions in Google Groups via Email Posting | Bug Bounty

# Introduction

While tinkering with Google Groups’ settings and features, I stumbled upon an interesting misbehavior that turned into a **classic case of broken access control**.

The bug allowed a regular member of a Google Group to **bypass file attachment restrictions** by simply sending an email to the group’s address — even if the group settings explicitly stated that **only owners** could upload files.

This subtle oversight in permission enforcement could have significant consequences, especially in **closed or sensitive groups** used by enterprises, academic institutions, or internal teams.

# The Vulnerability

In Google Groups, administrators (Owner) can restrict who can post messages, add attachments, and more. One such control is the **“Attach files”** setting, which can be set to allow **only group owners** to upload attachments.

However, if the group has the **“Allow Email Posting”** feature enabled (which allows members to email the group via `groupname@googlegroups.com`), the system **fails to enforce** the attachment restriction.

Even with the file upload permission set to **owners only**, regular members could send an email to the group with a file attached — and it would **successfully post**, complete with the attachment.

# Proof of Concept

**Note:** This vulnerability was submitted to Google VRP but was marked as a **duplicate**. Regardless, I’m sharing this write-up for educational purposes and to document the process.


**Contact**:

Email: [ph-hitachi@wearehackerone.com](mailto:ph-hitachi@wearehackerone.com)

Twitter: [https://x.com/PhHitachi](https://x.com/PhHitachi)

LinkedIn: [www.linkedin.com/in/phhitachi](http://www.linkedin.com/in/phhitachi)
