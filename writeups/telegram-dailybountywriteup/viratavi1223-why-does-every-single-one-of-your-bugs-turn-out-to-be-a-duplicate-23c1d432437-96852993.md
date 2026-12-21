# Why does every single one of your bugs turn out to be a duplicate?

- **Source URL:** https://medium.com/@viratavi1223/why-does-every-single-one-of-your-bugs-turn-out-to-be-a-duplicate-23c1d4324371
- **Fetched from:** https://medium.com/feed/@viratavi1223
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15055 (id 15055)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
So, has it ever happened that you discovered a bug, thought it was brilliant, and planned a whole lot of things to do with its bounty, only for the triager to mark it as a duplicate? Annoying, right?

Yes, I’ve been there too. Or, more accurately, I still get many duplicates. It’s annoying, but also something to learn from.

One thing I’ve always said is that bug bounty is a game of patience. Don’t lose hope just because you’re getting nothing but duplicates. We’ve all been there. Let’s now see how to deal with it and why it keeps happening.

### First, understand why you’re getting duplicates

Before blaming your luck, understand one thing: you’re probably not the only person testing that application.

Popular bug bounty programs attract hundreds, sometimes thousands, of researchers. And most of them are looking at the same assets, endpoints, features and functionalities.

Think about it.

If a company has a login page, how many researchers do you think are testing it? Everyone is looking for authentication flaws, weak access controls, session issues and other common vulnerabilities.

Eventually, someone discovers something before you do.

That doesn’t necessarily mean your research was bad. It simply means someone reached the same conclusion earlier.

### You’re probably testing what everyone else is testing

This is something worth thinking about.

Most beginners start with the same approach:

- Pick a popular bug bounty program.
- Open the main website.
- Start looking for common vulnerabilities.
- Test the same publicly known endpoints.
- Repeat.

There’s nothing inherently wrong with this approach. It’s a good way to learn.

However, when hundreds of people follow similar testing patterns, duplicate reports become more likely.

Instead of only focusing on the most obvious parts of an application, spend some time understanding how it actually works.

Look at its different features, user roles, workflows and less-explored functionality.

Sometimes, the most interesting security issues aren’t hiding in the places everyone is already looking.

### Stop treating every duplicate as wasted time

Here’s where I think many researchers make a mistake.

They see a duplicate notification and immediately consider the entire investigation a waste.

But was it really?

You discovered something interesting, investigated its behaviour, understood the application and learned how a particular feature works.

That’s experience you didn’t have before.

A duplicate can also tell you something about the program’s security landscape. Perhaps a particular functionality is already heavily researched, or a specific class of vulnerability has been reported repeatedly.

Pay attention to these patterns.

Your goal shouldn’t be to collect as many reports as possible. Your goal should be to become better at identifying genuine security issues.

### Try changing your approach

If you’re continuously getting duplicates, perhaps it’s time to change how you’re approaching your targets.

Here are a few things worth trying:

**1. Understand the application first**

Don’t immediately start throwing payloads at every input field. Spend time understanding the application’s functionality and how different components interact.

**2. Explore beyond the obvious**

Popular features receive a lot of attention. Explore other legitimate functionality within the program’s scope.

**3. Read disclosed reports**

Public reports can help you understand what researchers have already discovered and how similar vulnerabilities were identified.

**4. Think about the impact**

Don’t just search for a vulnerability because it’s a popular category. Understand what could go wrong, who could be affected and why it matters.

**5. Keep proper notes**

Document what you’ve tested, what you’ve learned and what you’ve ruled out. This prevents you from repeatedly investigating the same dead ends.

### One last thing

Getting duplicates is frustrating. There’s no point pretending otherwise.

But don’t let a duplicate notification decide whether you’re good at bug bounty hunting.

Some researchers spend weeks without finding anything valid. Others discover something only to realise that someone else reported it earlier.

That’s part of the process.

Remember, you’re competing in a field where thousands of people can be looking at the same application, sometimes with the same tools and techniques.

So, instead of asking yourself, *“Why am I always getting duplicates?”*, start asking:

*“What am I overlooking that other researchers aren’t?”*

That small change in thinking can make a big difference.

Keep researching, keep observing and, most importantly, keep learning.

**Happy hunting!**
