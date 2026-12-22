# The Delete Button Was Gone. The API Still Deleted the Resource.

- **Source URL:** https://medium.com/@psaibtech/the-delete-button-was-gone-the-api-still-deleted-the-resource-d92433421331
- **Fetched from:** https://medium.com/feed/@psaibtech
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15056 (id 15056)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*One small permission mismatch can turn an ordinary account into an unauthorized operator.*

Imagine a manager logging into an application.

They can view trackers. They can create them. They can update settings.

But the administrator has explicitly denied them permission to delete trackers.

The interface respects that restriction.

There is no Delete button. No destructive menu option. No visible route to perform the operation.

So the application looks secure.

But the important question is not what the interface displays.

**What does the backend authorize when the DELETE request actually arrives?**

### The hidden permission gap

This is where Broken Function Level Authorization (BFLA) becomes interesting.

Consider three application roles:

**OWNER**

- Can view resources.
- Can create and update resources.
- Can delete resources.
- Can access administrative operations.

**MANAGER**

- Can view resources.
- Can create and update resources.
- Cannot delete resources.

**ADVERTISER**

- Can view assigned resources.
- Cannot delete zones.
- Cannot activate or deactivate banners.

Now imagine the backend checks only whether a user belongs to the organization.

It never checks whether that user has permission to execute the specific operation.

The frontend hides the Delete button, but the API still accepts the request.

**The interface says no. The backend says yes.**

That is the permission gap worth investigating.

### Why changing object IDs is not enough

Traditional IDOR testing often focuses on changing an object identifier and checking whether another user’s resource becomes accessible.

But authorization has another dimension: the action itself.

A user might be allowed to view a tracker but not delete it.

A user might be allowed to update a banner but not activate it.

A user might belong to a project but not have permission to export its data.

Object access and action permission are separate security decisions.

### A practical way to investigate

In an explicitly authorized test environment, start by creating a permission matrix for each role.

Then:

1. Capture an allowed request using an authorized owner account.
2. Replay the same operation using a lower-privilege test account.
3. Compare the server’s response with the expected permission.
4. Verify whether the resource actually changed.
5. Check negative controls, such as administrator-only endpoints.
6. Record the actor, action, resource and impact.

Do not rely on HTTP status codes alone.

A successful response does not always mean an operation succeeded. Verify the actual resource state and any available audit evidence.

### The most interesting places to investigate

Look beyond the visible interface.

Pay attention to:

- Delete and bulk-delete operations.
- Activate and deactivate actions.
- Export and administrative functions.
- Older API versions.
- GraphQL mutations.
- Background jobs and delayed operations.
- Role changes and stale permission state.

Only test operations that are within the target’s authorized scope.

### The real question

A hidden button is not an authorization control.

A frontend restriction can improve user experience, but the server must independently enforce the user’s permissions every time an action is executed.

That is why access-control testing should go beyond changing IDs.

**Test the identity. Test the resource. Test the action. Verify the state change.**

### I built a practical lab around this problem

I created an intentionally vulnerable Flask API with synthetic Owner, Manager and Advertiser identities.

The lab demonstrates:

- A manager deleting a tracker without delete permission.
- An advertiser deleting a zone.
- An advertiser changing banner activation state.
- Negative controls for administrator access and tenant boundaries.
- A practical Burp Suite testing workflow.
- Server-side authorization fixes.

The complete investigation, reproducible code and testing walkthrough are published on HackLogs.

**Read the full technical investigation:**

[https://hacklogs.com/beyond-idor/](https://hacklogs.com/beyond-idor/)

*HackLogs — Bug Bounty Field Desk*

Recon. Validate. Disclose.
