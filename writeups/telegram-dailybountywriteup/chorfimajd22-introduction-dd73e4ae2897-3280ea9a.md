# Introduction

- **Source URL:** https://medium.com/@chorfimajd22/introduction-dd73e4ae2897?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822185023/https://medium.com/@chorfimajd22/introduction-dd73e4ae2897
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10246 (id 10246)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# ⏱️ Bypassing Limits with Style: Exploiting a Race Condition in the Wild 🚀🧠

# 🧭 Introduction

This was one of my earlier discoveries as a hacker under the name **ValidByAccident** — a case that showed me how **concurrency issues** can slip under the radar even in mature systems.

At first glance, the endpoint I was testing looked like it had basic protections in place — a 10-try limit to prevent abuse when associating a user with an ID. But a deeper look revealed something more subtle: a **race condition** in the backend logic that made the limit completely meaningless. 🚦🔓

By sending multiple requests in parallel, I was able to **bypass the counter entirely** — effectively brute-forcing those IDs without triggering any lockouts. What should have been a hard stop turned out to be a soft suggestion.

In this post, I’ll break down how I discovered it, how I proved it worked, and why this class of vulnerability deserves more attention in bug bounty and engineering circles alike. 🧵🧠

# 🛠️ Steps to Reproduce

*For confidentiality, I’ll refer to the target as redact.com.*


# 1️⃣ Log into your account on `tax.redact.com`

Head over to the functionality that associates a user with an `Id`. When submitted, this triggers a POST request to:

`POST /associateidAndUser`
# 2️⃣ Intercept the request with Burp Proxy

Capture this request while submitting an `Id` — even an invalid one works for this test.

# 3️⃣ Send multiple copies in parallel

- Clone the request in Burp Repeater (3, 10, or even 50 times).
- Group the requests in a **Group tab**.
- From the group dropdown, choose: **Send in parallel**

# 4️⃣ Analyze the server responses

- Despite sending multiple concurrent requests, the server only counted **one** attempt.
- The rest slipped past the counter logic — all processed without triggering the attempt limit.
- With enough parallel threads, this allowed **unlimited tries** without lockout.

# 5️⃣ Bonus: PoC Video Evidence

I recorded a full video PoC showing how the attack works. It demonstrates:

- Over 3 concurrent requests bypassing the limit
- The attempt counter not updating correctly
- Successful brute-force without hitting the 10-try wall

# 🧠 Why This Happens

The backend logic uses a **shared resource** (attempt counter) to track how many times a user has tried linking to a vendor ID. But it doesn’t protect this resource properly in **concurrent execution** scenarios.

This leads to a **race condition**, where multiple requests access and update the counter **simultaneously** without proper locking or atomic operations. The result? The system thinks only one attempt was made, when in reality, dozens were.

It’s a textbook example of what happens when **state management** isn’t thread-safe in a multi-request environment. 🧩🔁

# ⚠️ Security Impact

This vulnerability had real-world implications for both user and vendor security:

- 🚫 **Bypassed brute-force protections** — the 10-attempt limit became irrelevant.
- 🧑💻 **Enabled Id enumeration or guessing** attacks.
- 📬 **Opened the door to unauthorized associations** between users and vendor accounts.
- 🕵️♂️ **Weakened the integrity of fraud detection mechanisms**, which rely on tight control over repeated attempts.
- 🧨 **Potential for mass abuse** if the Id patterns or values were guessable or leaked.

Even if valid `Id`s are hard to obtain, the existence of this race condition meant that, **if an attacker got one**, they could exploit it without limitation.

# 🧾 Lessons Learned

This bug taught me that **controls can lie** — especially when they’re not designed with concurrency in mind.

Security features like attempt limits are only as strong as the **synchronization mechanisms** that enforce them. Without atomicity or locks, even a seemingly robust system can be quietly bypassed.

It also reminded me how powerful **parallel request techniques** can be in discovering flaws — and how overlooked concurrency bugs often are in traditional security testing.

Yes, this report was **eventually rewarded** with a bounty, and yes, the issue was fixed . But more than that, it became a milestone in my understanding of **backend logic bugs** and race conditions.

Each vulnerability — fixed, duplicated, or underappreciated — adds another layer to how I think about systems.
