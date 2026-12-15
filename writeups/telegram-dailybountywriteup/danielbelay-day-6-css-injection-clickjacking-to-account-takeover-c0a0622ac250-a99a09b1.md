# Day 6

- **Source URL:** https://medium.com/@danielbelay/day-6-css-injection-clickjacking-to-account-takeover-c0a0622ac250?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501111723/https://medium.com/@danielbelay/day-6-css-injection-clickjacking-to-account-takeover-c0a0622ac250?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8749 (id 8749)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Day 6: CSS Injection + Clickjacking to Account Takeover

# Introduction

In today’s challenge, I’ll break down an **interesting account takeover chain** where **CSS Injection and Clickjacking** were combined to trick victims into **changing their email**, ultimately leading to **full account takeover**.

# Step 1: Finding the CSS Injection

The platform allowed users to create **custom communities**, assigning a **subdomain** for each. For example:

`https://test.app1.com`
In the **community settings**, users could customize **theme colors, background images, and fonts**, which affected **all pages**, including the **account settings page**.

# Key Discovery:

- The style was applied via an **external CSS file**:

`<link href="https://test.app1.com/custom_theme.css">`
- Quotes (`'`) **weren’t escaped** in font inputs.
- Payload: `Rubik’;}*{color:red;};` → Made the **entire site red!** 🚀

# Step 2: Exploiting Clickjacking to Trick Users

The **account settings page** allowed users to **change their email** via a simple form:

```
<form action="/changeEmail" method="POST">
  <input type="hidden" name="csrf_token" value="xyz123">
  <input type="email" name="new_email" value="victim@example.com">
  <button>Change Email</button>
</form>
```
📌 **Issue:** If you **omitted the CSRF token**, the email **still appeared in the input field**, but the request failed. A second click would **confirm the change**.

✅ **Final Exploit:** 1️⃣ Hide everything **except the submit button** using **CSS Injection**. 2️⃣ Modify the **text of the button** using `:before`. 3️⃣ Trick the user into **clicking it**.

🎯 **Result:** The victim’s email changed to the **attacker’s email**, allowing them to reset the password → **ATO achieved**.

💰 **Bounty:** $1,150

credit: [https://twitter.com/RenwaX23](https://web.archive.org/web/20250501111723/https://twitter.com/RenwaX23)
