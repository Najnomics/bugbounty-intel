# How I Found Two Role-Based Access Control (RBAC) Vulnerabilities

- **Source URL:** https://medium.com/@Muhammad_Wageh/how-i-found-two-role-based-access-control-rbac-vulnerabilities-f6ac62e42b65?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251027073345/https://medium.com/@Muhammad_Wageh/how-i-found-two-role-based-access-control-rbac-vulnerabilities-f6ac62e42b65
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11341 (id 11341)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found Two Role-Based Access Control (RBAC) Vulnerabilities

## First, I spent two days understanding the target and taking notes on things like:

- Objects
- Mechanisms
- Application boundaries
- Roles
- Validation patterns
- Validation for IDORs
- Validation for RBAC
- Validation for sessions
- Attack vectors

**I noticed that the Member role and Collaborator role are not supposed to have access to the Meta-Data field.**

Owner Role:

Member Role:

Collaborator Role:

So, I tried different attack vectors like Create, Update, and Delete, but they weren’t working. In this request:

## Create Data:

POST -> [https://api.test.com/api/clm-metadata/workspace/](https://api.test.com/api/clm-metadata/workspace/) `{"key":"test","settings":{},"metadata_category":"custom","metadata_type":"single_line","is_removed":false}`

- Machanism: Create Data
- CRUD: Create
- Object: Data
- IDOR Boundary: User -> User
- RBAC Boundary: workspace Non-Admin -> Admin
- Tests:
- Admin Create Data
- Expecation: Success
- Result: Success
- Member Create Data
- Expecation: Fail
- Result:`{"type":"permissions_error","detail":"You do not have permission to perform this action."}`
- Collaborator Create Data
- Expecation: Fail
- Result:`{"type":"permissions_error","detail":"You do not have permission to perform this action."}`
- I replaced the Authorization with the Member role and Collaborator
- And the response was:
- Result:`{"type":"permissions_error","detail":"You do not have permission to perform this action."}`

I tried different bypasses from “[https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-web/403-and-401-bypasses.html#403--401-bypasses](https://book.hacktricks.wiki/en/network-services-pentesting/pentesting-web/403-and-401-bypasses.html#403--401-bypasses)" and changed the method from POST to GET, and BOOM — now I could see all the Data fields!

So, I tried it with two low-privileged roles: Member and Collaborator. It worked, and I reported them as two vulnerabilities, one for each role.

Unfortunately, it was a duplicate!

See you in the next valid bug report.

Cheers,

Muhammad Wageh
