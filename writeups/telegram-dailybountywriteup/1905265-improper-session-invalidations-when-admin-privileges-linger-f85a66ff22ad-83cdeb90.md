# Improper Session Invalidations

- **Source URL:** https://medium.com/@1905265/improper-session-invalidations-when-admin-privileges-linger-f85a66ff22ad?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260301115727/https://medium.com/@1905265/improper-session-invalidations-when-admin-privileges-linger-f85a66ff22ad
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12892 (id 12892)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Improper Session Invalidations: When Admin Privileges Linger

As bug hunters, we often focus on obvious vulnerabilities such as XSS and SQLi. But sometimes, the most impactful bugs **hide in plain sight — in the way sessions are handled**.

Recently, while testing a platform I’ll call **Redacted.com**, I discovered a fascinating vulnerability: **revoked admins could keep full privileges in active sessions.** Here’s how it unfolds.


## Step 1: The Setup

### **Two admins exist:**

- Admin A (Existing admin)
- Admin B (Newly created admin)

Both are logged in and have full admin privileges.

```
Browser 1: Admin A       Browser 2: Admin B
   |                         |
   |------Login------------> |
   |                         |
   |---Admin privileges------|
```
Everything looks normal — util Admin A changes the Admin B’s role.


## Step 2: Role Downgrade

Admin A downgrades Admin B from **admin → regular user**.

**Expected Behavior:** Admin B immediately loses admin privileges.

**Reality:** Admin B’s **active session remains fully functional**, allowing continued admin access.

```
Admin A changes role:
[Admin B: admin] -> [Admin B: user]
BUT:
Browser 2 (Admin B) session persists -> admin actions still possible
```
## Step 3: Exploiting the Active Session

While still logged in, Admin B can:

- View all users.
- Add/edit/delete users.
- change system settings.

```
Browser 2 (Admin B)
---------------------------------
Action: Delete User X
Action: View all users
Action: Create new admin
---------------------------------
All succeed despite role downgrade
```
This happens because the **session token still contains the original role**, and the backend **does not validate roles on each request**.


## Step 4: The Token Refresh Trap

Redacted.com provides a `/cookie_refresh` endpoint to extend session tokens:

- Timestamp(exp) updates on each call of the above api.
- Role field remained unchanged.

```
Token before refresh: role=admin, exp=10:00 AM
Token after refresh:  role=admin, exp=11:00 AM
```
Result: Admin B can **extend unauthorized access indefinitely**.


## Step 5: Account Deletion Escalation

Even more shocking: deleting a user account **does not terminate active sessions**.

Scenario:

1. Admin A deletes Admin B.
2. Admin B’s session remains active.
3. Admin B can still perform admin actions.

```
Admin A deletes Admin B
Admin B session still active
Can access admin endpoints -> critical risk
```
This **raises the severity** because deleted users should never retain access.


Key Lessons for Bug Hunters:

- Always test **active sessions during role changes**.
- Check **token refresh endpoints** for privilege persistence.
- Don’t ignore **server-side session cookies**; JWTs are only part of the picture.

Flowchart Summary Concept:

```
Admin B logs in -> Admin privileges
Admin A revokes privileges
Active session persists
Token refresh keeps admin role
Account deletion does NOT kill session
```
## Closing Thoughts

This vulnerability is a great reminder: **sessions are living entities**. Role changes and account deletions must be actively updated every session. Failing to do so allows unauthorized actions that can escalate to full system compromise.

For developers and bug hunters alike, this is a perfect example of how **small oversights in session handling can become critical vulnerabilities**.

💡 **Tip for Bug Hunters:** Always verify **downgrade, deletion, and refresh scenarios** — not just login/logout flows. That’s often where hidden access control bugs hide.
