# The IDOR I Almost Missed

- **Source URL:** https://medium.com/@ahmed1sedeeq/the-idor-i-almost-missed-c6aff6ee72f3?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@ahmed1sedeeq
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 14001)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How one failed ID change led me to discover a valid cross-account IDOR.*

I opened the app and immediately noticed something.

Projects.

And projects usually mean one thing.

IDs.

Ownership.

Authorization.

So of course…

I created one.

Opened Burp.

Started watching the requests.

Nothing fancy.

Just normal browsing.

Until I noticed something.

Every project had an ID.

And my brain instantly went:

Wait…

What if I just change it?

### But then I had another thought.

What if the project itself is protected…

but something inside the project isn’t?

Projects usually aren’t just one object.

They have actions.

Configurations.

Workflows.

And workflows usually create more IDs.

So I went back to the website.

Started clicking around.

And found something.

Projects could be configured.

Perfect.

I created one.

Opened Burp again.

And there it was.

A new identifier.

itemGroupId

Not for the project.

For the project configuration.

And suddenly —

the request wasn’t using only:

projectId

anymore.

Now there was another object involved.

Another ID.

And this time…

my brain immediately went:

**Wait… what happens if I change this one instead?**

So I kept everything the same.

Went to the second account.

Opened its project.

Created a configuration.

Captured the request.

And took the itemGroupId.

Then I went back.

Same project.

Same session.

Same token.

Changed only one thing.

The itemGroupId.

Sent.

And…

This time —

the server answered.

Not Unauthorized.

Not Forbidden.

Actual data.

From the other account.

And that’s when I realized —

the project wasn’t vulnerable.

The object inside it was.

### Raising the Impact

At this point —

the IDOR was already confirmed.

I could read configuration data from another account —

just by replacing the itemGroupId.

But I wanted to know one thing.

Could I modify it too?

So I went back to the website.

And noticed there was an edit feature.

Name.

Description.

Normal configuration settings.

I made a normal edit on my own account.

Captured the update request.

Then did the exact same thing again —

same request.

same session.

same token.

same project.

Changed only one thing.

The itemGroupId.

This time —

I replaced it with the itemGroupId that belonged to the second account’s configuration.

Edited the name.

Edited the description.

Sent.

200 OK.

Then I opened the second account.

And the changes were already there.

No account switch.

No second login.

No second token.

Just my original request —

using my original account —

with only one identifier changed.

That’s when it stopped being read access.

And became a real Read + Write IDOR.

### Outcome

The report was accepted.

And looking back —

if I had stopped after the first failed ID change…

I would’ve completely missed the vulnerability.

Sometimes the first **Unauthorized** isn’t the end.

It’s just the wrong object. 🔥
