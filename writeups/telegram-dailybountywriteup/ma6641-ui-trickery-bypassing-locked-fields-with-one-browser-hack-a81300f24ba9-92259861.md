# Modifying Locked Fields via UI Manipulation Due to Missing Server Validation

- **Source URL:** https://medium.com/@ma6641/ui-trickery-bypassing-locked-fields-with-one-browser-hack-a81300f24ba9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251105104232/https://medium.com/@ma6641/ui-trickery-bypassing-locked-fields-with-one-browser-hack-a81300f24ba9?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11492 (id 11492)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Modifying Locked Fields via UI Manipulation Due to Missing Server Validation

## 👋 Introduction

My name is **Mohamed (0xdracola)**, and I work as an ethical hacker specializing in penetration testing.

In the world of web app testing, some of the most intriguing bugs emerge from simple user-interface interactions.

Recently, while exploring an administrative operations app, I uncovered a glitch that allows updates to sensitive data despite the interface appearing fully locked down.

The best part? The discovery required no fancy tools — just the built-in developer features of any modern browser.

In this write-up, I’ll walk through the process step by step, emphasizing the method used, without revealing any specifics about the app for privacy and security reasons.

## 🎯 Context: The Initial Challenge

I was reviewing the main settings section of the app, where key fields like legal identity details or tax information are displayed.

These fields are designed to be *“locked”* (disabled) by default — a common practice to prevent unauthorized changes that could impact compliance or records.

A standard edit attempt does nothing — no edit button, no save option.

But curiosity led me to dig deeper, and that’s when I spotted the issue:

*The request reaches the server and saves successfully.*


## 🔍 Discovery and Reproduction Steps

The approach was straightforward and direct, relying on the **Inspect Element** feature in browsers like Chrome or Firefox.

Here’s the breakdown, which you can replicate in similar apps to test UIs:

### 1️⃣ Access the Page

Navigate to the target section, where the locked fields appear.

Note that they’re non-interactive — you can’t type in them or click them.

### 2️⃣ Inspect the Element

- Right-click on the locked field (like a text input for sensitive data).
- Select **Inspect Element** (or press `F12` to open DevTools).
- In the **Elements** tab, locate the field’s HTML code, something like:

`<input type="text" name="field_name" value="current_value" disabled>`
The `disabled` attribute is what enforces the lock.

### 3️⃣ Remove the Restricting Attribute

- In the HTML editor within DevTools, delete the `disabled` part entirely.
- Hit Enter to apply the temporary change.

Now, the field is editable as if it was never locked!

### 4️⃣ Change Values and Send the Request

- Enter new values into the field (for example, swap text or a number with test data).
- Click the **Save** button or submit the form.
- In the **Network** tab, monitor the outgoing request — you’ll see a PATCH call to a server endpoint, with the body containing your updated values, like:

```
{
  "field_name": "new_value",
  "another_field": "another_value"
}
```
### 5️⃣ Verify the Outcome

The request returns a **200 OK** response, confirming the server saved the changes successfully.

The UI updates to reflect the new data immediately.

## ⚙️ Analysis: The Root Cause and Impact

This glitch stems from **over-reliance on client-side restrictions** (like the `disabled` attribute) without enforcing proper backend validation.

In framework-based apps (such as React or Vue), UI locks should only complement backend logic — not replace it.

From a security perspective, even if permissions are validated on the server, this reveals a **mismatch between design and functionality**:

*Users or attackers can easily bypass a “read-only” view and modify data that should never be changed from the UI.*


Such behavior can lead to **accidental or malicious edits** to critical information like compliance or identity records.

## 💡 Lessons Learned and Practical Tips

✅ **Start Simple:** Browser tools like *Inspect Element* are often enough to uncover unexpected flaws — no heavy tools required.

✅ **Backend Validation Is Key:** Always ensure server-side checks enforce permissions, even if the UI looks secure.

✅ **Effective Reporting:** I submitted a detailed report with clear reproduction steps, and it was accepted as *medium priority* — proof that clarity and structure matter.

## 🧩 Closing Thoughts

If you’re into web testing, try this technique on your own projects — explore how your app behaves when you manipulate UI restrictions.

You might be surprised by what you find.

💬 **Have you ever discovered a similar UI trick?**

Share your experience in the comments — and stay tuned for more stories from the field!
