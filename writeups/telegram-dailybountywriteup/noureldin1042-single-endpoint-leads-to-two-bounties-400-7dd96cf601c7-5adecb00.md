# Single endpoint leads to two bounties!(400$)

- **Source URL:** https://medium.com/@noureldin1042/single-endpoint-leads-to-two-bounties-400-7dd96cf601c7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241117054731/https://medium.com/@noureldin1042/single-endpoint-leads-to-two-bounties-400-7dd96cf601c7
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7642 (id 7642)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Single endpoint leads to two bounties!(400$)

## Target:

It is a Business management application , that have 4 roles (Owner-Security admin-Editor-Viewer) , Security admin can make api token to access data using the api , Api tokens has three types (Export-Import-Audit logs) , the Export api token is used to export data from application , What is vulnerable was the Audit logs api token , it was exporting the logs of application like changing email , creating users , deleting users.

*1)First Vulnerability:*

*-Audit logs still valid after removing User from organisation.*

The Security admin makes an api token , then save it to use after the owner removed him from account , So if user is banned from the organisation he can still access to critical data of the organisation.

Steps to produce:

1. Make an api token with Account (A).
2. Remove user (A) with owner account.
3. Test api token.

I reported it but it was duplicate for 200$.

After that i digged depper with the endpoint , the vulnerable endpoint can be more vulnerable.

*2)Second Vulnerability:*

The request of creating api token has a parameter with name “actasowner” its value was true , i changed it to false , then guess what , i made an api token that hasn’t owner , so i can make an api token to use after the user is removed from organisation!

Steps to produce:

1. Intercept the request of making api token.
2. change the param “actasowner” from true to false
3. test api token.

Thanks god , it wasn’t duplicate , and i got rewarded with 200$

**The End:**

And that’s all , as you can see single endpoint can cause alot of vulnerabilities , so the best advise to give is to dig depper when you got duplicate on an endpoint , you can get a bypass , you can get another vulnerability also.
