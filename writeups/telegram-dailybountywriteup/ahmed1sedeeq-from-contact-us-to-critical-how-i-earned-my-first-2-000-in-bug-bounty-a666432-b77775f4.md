# From Contact Us to Critical — How I Earned My First €2,000 in Bug Bounty

- **Source URL:** https://medium.com/@ahmed1sedeeq/from-contact-us-to-critical-how-i-earned-my-first-2-000-in-bug-bounty-a666432ef0fb?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260721075124/https://medium.com/@ahmed1sedeeq/from-contact-us-to-critical-how-i-earned-my-first-2-000-in-bug-bounty-a666432ef0fb
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13965 (id 13965)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **From Contact-Us to Critical — How I Earned My First €2,000 in Bug Bounty**🔥

How a simple contact form and one random thought led me to discover my first Critical vulnerability.

I opened the target expecting absolutely nothing.

No login.

No dashboard.

No account system.

Just a normal company website.

About Us.

Resources.

Contact Us.

One of those targets that usually make you think:

**“Yeah… nothing interesting here.”**

But then I noticed something.

There was a Contact Us form.

And my brain immediately went:

**Wait… if users send messages… who receives them?**

There has to be somewhere those messages end up.

Some kind of backend.

Some kind of dashboard.

Some kind of admin.

So instead of interacting with the website normally…

I opened Burp.

And started digging.

After opening Burp…

I turned on sitemap and started mapping how the application behaved behind the scenes.

I wasn’t hunting for vulnerabilities yet.

I was just trying to understand the application.

Then one endpoint appeared.

`/responses/assets`

And immediately that caught my attention.

Because…

For a website that looked completely public…

This felt oddly specific.

So I opened it.

At first, I thought:

**Okay… this is interesting.**

The endpoint loaded publicly and exposed application assets.

Technically…

This could’ve been treated as information disclosure.

Interesting?

Yeah.

Enough impact?

Not really.

And I didn’t want to force impact where there wasn’t any.

But one thing kept bothering me.

The assets themselves weren’t important.

The interesting part was the path.

`/responses/assets`

And then I had a thought.

Instead of going deeper…

What if I go one step back?

From:

`/responses/assets`

To:

`/responses`

Because usually…

Paths like this don’t exist for no reason.

Maybe I wasn’t looking at exposed files.

Maybe I had just found the entrance.

So I tried.

And then…

I stopped.

For a second I got excited.

Then I stopped myself.

Because honestly?

Finding an admin login page isn’t a vulnerability.

You can reach admin logins everywhere.

That alone means nothing.

But what made this different…

was how I got there.

I didn’t discover it randomly.

I didn’t brute force paths.

I came from inside.

From:

`/responses/assets`

Then stepped back to:

`/responses`

And that’s when something clicked.

If stepping one level back exposed an actual workflow…

What if stepping sideways does the same thing?

What if there are other endpoints behind `/responses/`…

And one of them doesn’t stop me?

So I started thinking.

Not random guessing.

Only things that already existed in the website.

Then I remembered the thing that started this entire story.

Contact Us.

Users send messages.

Someone has to receive them.

And if there’s an admin workflow…

There has to be a place where those messages are managed.

So I tried one last thing.

`/responses/contactus`

And…

That’s where the story stopped being normal

I froze for a second.

Because this wasn’t a login page anymore.

I was inside.

Actual functionality.

Actual data.

At that moment, the goal changed.

I wasn’t trying to prove access anymore.

I wanted to answer one question:

**Does the backend trust me?**

So I validated carefully.

Minimal interaction.

Just enough to confirm impact.

And that’s when it became clear.

This wasn’t frontend exposure.

This was real administrative functionality.

Now I just needed to understand —

**How far could this actually go?**

## Impact

At this point, I knew I wasn’t looking at a single page anymore.

After reaching the Contact Us section…

I started noticing something else.

There were more tabs.

Users.

Partners.

Videos.

Management sections.

Different workflows.

That’s when I realized —

this wasn’t just access to a contact inbox.

This looked like an actual administrative environment.

So I validated carefully.

Minimal interaction.

No unnecessary changes.

Just enough to answer one question:

**Does the backend actually trust this access?**

The answer was yes.

I was able to create a sub-admin account.

Confirm that it appeared in the system.

Then remove it immediately.

No authentication.

No special conditions.

At that point, it was obvious.

This wasn’t an exposed admin page.

This was administrative functionality working exactly as intended —

for someone who should never have had access.

## In the End

A static website.

A simple form.

A random thought.

That’s all it took to find my first Critical vulnerability

And earn my first €2,000 bug bounty.

Definitely one I won’t forget.
