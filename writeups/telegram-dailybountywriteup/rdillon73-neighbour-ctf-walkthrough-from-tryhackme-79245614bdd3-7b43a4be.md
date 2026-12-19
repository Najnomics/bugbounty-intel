# “Neighbour” CTF Walkthrough from TryHackMe

- **Source URL:** https://medium.com/@rdillon73/neighbour-ctf-walkthrough-from-tryhackme-79245614bdd3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221221111753/https://medium.com/@rdillon73/neighbour-ctf-walkthrough-from-tryhackme-79245614bdd3
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/799 (id 799)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# “Neighbour” CTF Walkthrough from TryHackMe

Hello!

This is a step-by-step walkthrough of a straightforward CTF challenge for absolute beginners, “Neighbour” from the TryHackMe online platform (see [https://tryhackme.com/room/neighbour](https://tryhackme.com/room/neighbour)).

From the instructions, we understand we have to circumvent the authentication process, most likely by an IDOR (Insecure Direct Object Reference) vulnerability.

Start the VM and access it in your browser:

First things first: to understand what we are facing, we should always start by checking the source code of the page. Start the dev tools (or press Ctrl+U as hinted by the page itself):

We have a straightforward POST form, but we also have some very interesting notes: there’s a “guest” account, with a “guest” password we are authorized to use, and we are also informed of the existence of an off-limits “admin” account.

Now, hold your horses, and do not think of launching a massive brute force attack using Hydra or similar tools on the form as your first option! Most likely, we can find something much easier and faster.

Let’s log in via the guest account:

What detail should attract your attention here?

The account name is used in the URL in plain text!

This is potentially very dangerous: if no proper authentication checks are done later server-side, we may be just able to specify a different user and access their accounts (that would be the most basic, and deadly, IDOR ever)!

Let’s try to specify the user “admin” instead of “guest”:

And we get into the admin account with no effort at all!

This is probably the easiest CTF challenge I've come across so far, but it’s still very useful to illustrate in a very clear way, and with no superfluous distractions, what kind of dangers an IDOR vulnerability can expose us to.
