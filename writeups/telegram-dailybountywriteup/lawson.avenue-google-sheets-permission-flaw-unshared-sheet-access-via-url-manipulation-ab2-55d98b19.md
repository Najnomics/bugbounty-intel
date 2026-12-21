# Google Sheets Permission Flaw

- **Source URL:** https://medium.com/@lawson.avenue/google-sheets-permission-flaw-unshared-sheet-access-via-url-manipulation-ab2f954fb92c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250920092858/https://medium.com/@lawson.avenue/google-sheets-permission-flaw-unshared-sheet-access-via-url-manipulation-ab2f954fb92c
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9835 (id 9835)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Google Sheets Permission Flaw: Unshared Sheet Access via URL Manipulation

**By Dhaval Khamar (#247 HoF)**

**Published: June 5, 2025**

In February 2025, I reported a Google Sheets vulnerability to Google’s Vulnerability Reward Program (VRP). The flaw allowed unauthorized access to unshared sheets within a workbook using old Publish to Web links, exposing sensitive data due to a misleading user interface.

**The Vulnerability** Google Sheets’ Publish to Web feature lets users share specific sheets (e.g., Sheet1) via a public link. The UI suggests sheet-level control, but permissions are enforced at the workbook level. This meant an old Publish to Web link for Sheet1 could grant access to unshared sheets (e.g., Sheet2) in the same workbook, even if explicitly restricted.

By tweaking parameters in the Publish to Web URL, I accessed restricted sheets without authentication. This risked leaking sensitive data, like financial reports or customer details, to anyone with an outdated link.

**Impact**

Businesses relying on Google Sheets for sensitive data faced significant exposure risks. The UI’s lack of clarity on workbook-level permissions could lead to accidental leaks, especially in collaborative environments.

**Google’s Response** Google rated this as an S3 vulnerability ($500) under Tier 1 (Workspace), classifying it as a “documentation issue.” They updated their support pages (\[support.google.com/docs\](

[https://support.google.com/docs](https://support.google.com/docs))) to clarify permissions but didn’t fix the underlying UI flaw. I appealed for an S2c ($10,000) rating, arguing the security impact, but the appeal was denied. The bug remains unfixed as of May 2025.

**Takeaways** This bug highlights persistent design flaws in Google Workspace’s permission models. Clearer UI cues, like warnings on workbook-level access, could prevent such risks. I’m grateful to Google VRP for their review and continue hunting to secure Workspace apps.

Follow my #bugbounty journey on X: @KhamarDhaval. Stay safe, hunters!

\*Thanks to Google VRP for their collaboration. Reported under Google VRP guidelines.\*
