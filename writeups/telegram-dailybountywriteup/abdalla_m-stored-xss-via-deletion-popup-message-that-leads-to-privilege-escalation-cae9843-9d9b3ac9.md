# Stored XSS via deletion popup message that leads to privilege escalation

- **Source URL:** https://medium.com/@abdalla_M/stored-xss-via-deletion-popup-message-that-leads-to-privilege-escalation-cae98437dadd?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@abdalla_M
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15009 (id 15009)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
the vulnerability was found in self-hosted bug bounty program but it triggered as Duplicated.

the idea here is:

- you can create item or items that been shared with your team or workspace.

- the item name itself is escaped but when trying to delete it the deletion confirmation popup displayed the item name without any escaping.

- the session is protected from JavaScript calling by using the \`HTTP only\` flag but, still the attacker can perform actions as the victim because the browser will append the victim session for every request.

- to demonstrate the vulnerability I used the following payload as the item name:

\<img src='x' onerror='alert(1)'>

- also because the item name is not client-only: it survives page reloads and logout/login, and it executes in other users’ sessions (verified with two independent accounts ), which is what makes this a genuine stored XSS and not self-XSS.

### How this leads to privilege escalation ? (Higher impact)

- as the member can make an item, when the owner or admin try to delete it the attacker member can perform actions as this owner or admin which can be editing the workspace setting, deleting other members and so on.
