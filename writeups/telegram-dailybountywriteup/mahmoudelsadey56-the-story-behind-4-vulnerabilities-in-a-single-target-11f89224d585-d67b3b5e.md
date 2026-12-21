# The Story Behind 4 Vulnerabilities in a Single Target

- **Source URL:** https://medium.com/@mahmoudelsadey56/the-story-behind-4-vulnerabilities-in-a-single-target-11f89224d585?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821184957/https://medium.com/@mahmoudelsadey56/the-story-behind-4-vulnerabilities-in-a-single-target-11f89224d585
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9580 (id 9580)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Story Behind 4 Vulnerabilities in a Single Target

I recently spent some time testing a target platform that offers e-commerce store management tools. The goal was simple: understand how the system works, explore its features, and see if anything breaks along the way.

What I found were **four different vulnerabilities**, all in the same platform:

- 2 Stored XSS vulnerabilities via file upload (high)
- 1 Logic Bug (high)
- 1 Race Condition (high)

Let me walk you through them as if you were there — in story mode

# Scene 1: A Small Image with a Big Impact (Stored XSS #1)

While exploring the **store settings page**:

[https://target.com/store/app-setting](https://shelfmerch.com/store/app-setting)

I noticed you could upload three images:

- Invoice Logo
- Favicon

Here’s the issue: the system allows SVG uploads and ***only checks the file extension***, not the actual file **content**.

So, I crafted a malicious SVG containing this payload:

`<script>alert('hacked!' + document.cookie)</script>`
I uploaded it using a tricked filename: `xss1.svg%00.jpg`

Once saved, I opened the image in a new tab — and boom 

The JavaScript executed, and the document’s cookies were exposed.

*This could allow an attacker to steal session cookies of admins or users who view the image.*


# Scene 2: The Profile Picture That Bites (Stored XSS #2)

Next, I went to the **account settings page**:

[https://target.com/store/my-account](https://shelfmerch.com/store/my-account)

Once again, I was able to upload an SVG file as a **profile picture**, and just like before — there was no a good validation or sanitization.

So, I crafted a malicious SVG containing this payload:

`<script>alert('hacked!' + document.cookie)</script>`
I uploaded it using a tricked filename: `xss1.svg%00.jpg`

I used the same payload inside the SVG, saved it, and opened the image in a new tab.

When user visit my store(attacker) with my link and open my store photo it make alert

Result? **Script executed. Session compromised.**

Any user visiting my profile or viewing the image would unknowingly run the malicious script that can make me to steal the cookies.


# Scene 3: Outsmarting the Logic (Logic Bug)

The Free Plan is supposed to limit users to **25 products**.

So I tested what would happen when I hit the product limit.

After creating a new product, you’re redirected to the mockup customization page:

[https://target.com/store/product/mockup/{id}](https://shelfmerch.com/store/product/mockup/{id})

I discovered that even after reaching the 25-product cap, I could still:

- Go to the mockup page
- Add more variations up to 36 product
- Click **Publish Product** again

Each time, the system accepted the request and created a new product — **no backend validation!**

This bypassed the Free Plan’s restrictions, giving me **Premium-level features for free** and potentially causing financial loss for the platform.


# Scene 4: Racing to Bypass Limits (Race Condition)

The Free Plan only allows **one user per store**.

But I wanted to see if I could add more via a **race condition**.

Here’s what I did:

1. Opened the “New User” form at:
[https://target.com/store/users](https://shelfmerch.com/store/users)
2. Intercepted the request in **Burp Suite**
3. Cloned it multiple times and changed the user details in each request
4. Sent them **simultaneously** using multi-threaded requests

Result? I ended up with multiple users added under the Free Plan.

*The system failed to apply locking or atomic checks, and multiple users were created in parallel.*


# Key Takeaways

From this experience, I learned:

- File **content validation** is just as important as extension checks
- Always perform **server-side validation**, never trust frontend logic
- Preventing **race conditions** requires mutexes, transactions, or atomic checks
- **Logic bugs** are subtle but highly exploitable — often with big business impact

If you enjoyed this storytelling-style write-up, let me know — I’d be happy to turn more of my bug bounty findings into similar formats!
