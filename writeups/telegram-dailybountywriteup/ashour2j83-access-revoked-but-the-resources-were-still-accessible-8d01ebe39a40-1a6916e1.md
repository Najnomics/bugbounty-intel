# Access Revoked, But the Resources Were Still Accessible

- **Source URL:** https://medium.com/@ashour2j83/access-revoked-but-the-resources-were-still-accessible-8d01ebe39a40
- **Fetched from:** https://medium.com/feed/@ashour2j83
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15049 (id 15049)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How I found broken access control across multiple resource endpoints in an engineering collaboration platform.*

### Understanding the Application

I was testing an engineering collaboration platform designed to help engineers organize, review, and work with their projects in a shared digital workspace.

The application uses a few important building blocks:

- **Notebooks** act as workspaces where project resources are organized.
- **Pages** provide dedicated views inside those workspaces.
- **Widgets** display information and project-related configurations within pages.
- **3D Models** allow engineers to work with and view their engineering models.

These resources are connected. A model or widget does not exist in isolation; it belongs to a larger structure within a Notebook.

That relationship became important during my testing.

I wanted to understand how the application handled access permissions, especially when a collaborator was removed from a workspace.

### Starting With a Simple Question

I began with two separate researcher-controlled accounts:

- **Account A:** The owner of a private Notebook.
- **Account B:** A collaborator who was initially granted access.

While Account B had legitimate access, I explored the application normally and monitored its HTTP traffic through Burp Suite.

One detail caught my attention: resource identifiers were returned by the application’s normal API responses.

For example, while browsing a Page, the application returned its associated PageStates and Widget identifiers. I could also find the same resource relationships through another structured-pages API response.

This meant I didn’t need to guess identifiers, brute-force them, or enumerate resources.

The application itself exposed the IDs to a user who was legitimately allowed to browse the workspace.

I started wondering:

**What happens if the owner revokes that user’s access, but the user still knows the IDs of resources they previously accessed?**

### The First Finding: A Widget That Survived Revocation

I created a private Notebook, added a Page and a Widget, and shared the Notebook with Account B.

Using Account B’s own authenticated session, I browsed the Page and obtained the Widget ID from the normal API response.

Before changing anything, I requested the Widget directly:

```
GET /api/widget/{widgetId}/get_widget
Authorization: Bearer <COLLABORATOR_JWT>
```
The server returned:

HTTP/2 200 OK

The response contained the Widget’s name, description, and other configuration fields.

So far, this was expected: Account B was still an authorized collaborator.

### Revoking access

Next, I used Account A to modify the Widget’s name and description and save the changes.

After confirming that the updated values were persisted, I revoked Account B’s access to the Notebook.

I then checked whether the revocation had actually taken effect.

The normal Page endpoint returned:

`GET /api/page/{pageId}/get-all-pagestates`
HTTP/2 403 Forbidden

This was the expected behavior. Account B could no longer access the Page.

But I repeated the direct Widget request using the same valid JWT and the Widget ID obtained earlier:

```
GET /api/widget/{widgetId}/get_widget
Authorization: Bearer <SAME_COLLABORATOR_JWT>
```
The result was different:

HTTP/2 200 OK

More importantly, the response contained the **latest Widget configuration saved by the owner**, including the modified name, description, and updated timestamp.

This was not simply an old response being returned from a cache. The values had changed after the collaborator’s access was revoked, and the revoked account could still retrieve those updated values.

The same behavior was reproduced with different collaborator permission levels.

### What was actually happening?

The application correctly checked whether Account B could access the Page, but the direct Widget retrieval endpoint did not enforce the same current permission check.

In other words, authentication was still required, but possession of a previously obtained Widget ID was enough to retrieve the Widget through that endpoint, even after the user’s Notebook access had been revoked.

That was the first indication that the problem might extend beyond a single resource endpoint.

### Looking Beyond Widgets

After identifying the Widget issue, I didn’t want to assume it was an isolated implementation mistake.

I started looking at other resource types and how the application handled their identifiers and access permissions.

One area I wanted to understand was the 3D model workflow.

Unlike a simple Widget configuration, a model had a more involved lifecycle. Uploading a model did not necessarily mean that its optimized downloadable version was immediately available.

I needed to understand how the application created and registered that optimized version before I could test its access controls properly.

### Understanding How the 3D Model Was Created

I first read the platform’s documentation and watched a video demonstrating the model workflow.

This helped me understand that the application had a processing stage after the original model was uploaded.

I followed the normal workflow using the owner account:

1. Opened the Notebook in Edit mode.
2. Uploaded a .3dm model through the application's upload interface.
3. Opened Widget Settings and selected the uploaded model under the Models section.
4. Saved the Page.
5. Switched to View mode and selected the model from the viewer.
6. Waited for the application to generate and register the optimized GLB version.

After the optimization completed, I reloaded the Page and confirmed that the model was available.

At this point, I had a properly created model and could investigate how the application exposed its identifiers and served the optimized file.

This step mattered. Without understanding the model’s lifecycle, I could easily have tested an ID before the optimized GLB resource existed and mistaken a normal “not found” response for an authorization result.

### Finding the Model Identifier

I returned to the API traffic and looked for the requests responsible for loading Notebook assets.

I found that model identifiers were available through normal authenticated application requests, including:

`GET /api/notebook/{notebookId}/get-all-assets`
and:

POST /api/models/load-models-for-notebook

The responses included model information and identifiers under the returned model data.

Again, there was no need to guess or enumerate IDs. A Viewer who could legitimately browse the Notebook could obtain the model ID through the application’s own responses.

I kept the source model ID for the next test, rather than using the separate identifier associated with the hidden optimized GLB record.

### The Second Finding: A Revoked Viewer Could Still Download the Model

With the model fully optimized, I repeated the access-control test using the second account.

Account B had initially been granted Viewer access to Account A’s Notebook. It obtained the model ID while access was still legitimate.

Then Account A revoked the Viewer permission.

Before testing the download endpoint, I checked other endpoints using Account B’s existing JWT:

`GET /api/notebook/{notebookId}/info`
Returned:

HTTP/2 404

And:

`GET /api/model/{modelId}/info`
Returned:

HTTP/2 403

These responses confirmed that the revocation had taken effect.

However, I then sent the direct GLB request using the same revoked account and the previously obtained model ID:

```
GET /api/models/glb/{modelId}
Authorization: Bearer <SAME_VIEWER_JWT>
```
The response was:

HTTP/2 200 OK

The response included a glbUrl containing a signed CloudFront download URL.

There was an important detail here: **the URL was generated by the application after revocation**, in response to the revoked user’s authenticated request.

This was not a case of reusing a signed URL that had been issued before access was removed.

I opened the returned URL and downloaded the optimized GLB file.

The downloaded file matched the owner’s uploaded test fixture. Its size was 452 bytes, and its SHA-256 hash matched the original fixture.

So the issue went beyond exposing model metadata. The revoked Viewer could still obtain a fresh download URL and retrieve the actual model file.

### What Connected These Findings?

Although the affected resources were different, the underlying authorization problem followed a similar pattern.

In both cases:

1. A user was initially granted legitimate access to a private Notebook.
2. The application exposed resource identifiers through normal API responses while that access was active.
3. The user retained those identifiers.
4. The owner revoked the user’s Notebook access.
5. Other endpoints correctly rejected the revoked user’s requests.
6. A direct resource endpoint still returned the protected resource.

The important distinction is that the two endpoints exposed different kinds of information:

- The Widget endpoint returned the owner’s latest saved Widget configuration, even after it had been modified.
- The GLB endpoint generated a fresh signed download URL after revocation, allowing the revoked Viewer to download the optimized model.

The common weakness was not that the identifiers were predictable. It was that the direct resource endpoints did not consistently verify the caller’s current authorization against the resource’s parent Notebook.

### The Fix and Retesting

Both issues were eventually marked as resolved after follow-up verification.

For the GLB endpoint, the behavior changed from returning 200 OK with a signed download URL to:

HTTP/2 403 Forbidden

With the message:

```
{
  "message": "You do not have access to this model"
}
```
This was the expected result after revocation.

The appropriate authorization approach is to verify the user’s current access to the parent Notebook before returning a Widget configuration or generating a signed model download URL.

Possessing a valid JWT and a previously obtained resource ID should not be enough.
