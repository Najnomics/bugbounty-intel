# One Root Cause, Many Faces

- **Source URL:** https://hamdiyasin135.medium.com/one-root-cause-many-faces-the-6-silent-csrf-that-got-buried-2dec4472744a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250506161146/https://hamdiyasin135.medium.com/one-root-cause-many-faces-the-6-silent-csrf-that-got-buried-2dec4472744a
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9440 (id 9440)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🎭 One Root Cause, Many Faces: The 6 Silent CSRF That Got Buried

**قَالَ اللَّهُ تَعَالَى: “يَرْفَعِ اللَّهُ الَّذِينَ آمَنُوا مِنكُمْ وَالَّذِينَ أُوتُوا الْعِلْمَ دَرَجَاتٍ ۚ وَاللَّهُ بِمَا تَعْمَلُونَ خَبِيرٌ” (سورة المجادلة، الآية 11)**

💥 **Summary**

In the world of bug bounty hunting, not every vulnerability gets the recognition it deserves. Recently, while exploring a large **test management platform** as part of a **private bug bounty program**, I uncovered **multiple Cross-Site Request Forgery (CSRF)** vulnerabilities — each one allowing **unauthorized deletion** of critical assets from different parts of the application.

Let me break that down.

A **CSRF vulnerability** is when a malicious actor tricks an authenticated user (usually an admin) into unknowingly executing unwanted actions on a web application — without their consent. This is done by abusing the trust a site has in the user’s browser. In my case, that action was **deleting important data** across the system.

One of the most severe examples? The ability to **delete a Custom Field** — a core building block within this test platform.

🔧 **What are Custom Fields?**

Think of Custom Fields as labels or metadata structures that teams use to categorize, track, and organize test cases. They’re not just cosmetic — they define the shape of workflows, automation logic, and test categorization. Removing them silently can introduce chaos.

But it didn’t stop there. I discovered **five different endpoints**, all vulnerable to the same class of attack:

1. `Delete Project`
2. `Delete Custom Field`
3. `Delete Test Plan`
4. `Delete Test Run`
5. `Delete Test Case`
6. `Delete Test Case Folder`

Each one had its own impact, its own endpoint, and was tied to a **different feature** within the platform. And yet, the response from the program? *“All duplicates. Same root cause.”*

Let’s dive deeper into one of these.

🧠 **The Vulnerability: CSRF in Custom Fields Deletion**

📍 **Affected Endpoint**

```
POST /api/v1/admin-v2/settings/custom-fields/{custom_field_id}/delete
Host: test-management.ScamSite.com
```
🐞 **Vulnerability Type**

Cross-Site Request Forgery (CSRF) — No CSRF token, no SameSite cookie protections, and no user interaction required. The endpoint allows **immediate deletion** of a custom field when a POST request is made — no confirmation, no logs, no second chance.

💡 **Why It Matters**

Deleting a Custom Field is like deleting the blueprint for your tests. It:

- Breaks automation logic
- Destroys metadata structure
- Interrupts categorization and reporting

🧪 **Proof-of-Concept (PoC)**

```
<html>
  <body>
    <form action="https://test-management.ScamSite.com/api/v1/admin-v2/settings/custom-fields/194210/delete" method="POST">
      <input type="submit" value="Submit request" />
    </form>
    <script>
      history.pushState('', '', '/');
      document.forms[0].submit();
    </script>
  </body>
</html>
```
Host this anywhere. Send the link to a logged-in admin. If they open it — **the field is gone**.

🎯 **Attack Scenario**

- Attacker once had admin access (or obtained a valid ID via logs/screenshots)
- Creates a PoC as shown above
- Sends it to a current admin
- Admin opens the link while logged in
- Boom. Data deleted, silently

🤨 **The Program’s Response**

After providing everything — clear impact, exploit scenario, full PoC — I got this:

*“Though the issue is on different endpoints, the underlying root cause is the same and a single fix fixes all such issues. Hence, only the first report will be rewarded.”*


Let’s pause.

*How do you fix something you don’t know exists? If your only report is for /projects/\<id>/delete, how would your fix magically protect /custom-fields/\<id>/delete or /test-runs/\<id>/delete? If no one told you about these other endpoints, did you really fix the root cause?*


In reality, they didn’t.

Here’s what actually happened:

- My first report was for the `Delete Project` CSRF vulnerability.
- It was marked as a **duplicate** of report `#3034168`, which was submitted by another researcher.
- Then I reported **five other CSRF vulnerabilities** — each one valid, each on **different features**, and **different endpoints**.
- **All five of them were also marked as duplicates of that same report** **#3034168**
**.**

Let’s break that down.

Sure — the vulnerability class was the same (CSRF). But each report:

- Targeted a different endpoint
- Was tied to a different feature
- Had its own security impact

Here’s what I reported:

- **Project Deletion**
- `POST /api/v1/projects/{project_id}/delete`
- Deletes an entire project, including all its associated test data.
- **Custom Field Deletion**
- `POST /api/v1/admin-v2/settings/custom-fields/{custom_field_id}/delete`
- Removes metadata structures critical for organizing tests.
- **Test Plan Deletion**
- `POST /api/v1/test-plan/{test_plan_id}/delete`
- Deletes collections of test cases designed to validate a feature.
- **Test Run Deletion**
- `POST /api/v1/test-run/{test_run_id}/delete`
- Removes the execution record of a test cycle.
- **Test Case Deletion**
- `POST /api/v1/test-case/{test_case_id}/delete`
- Deletes individual test scenarios essential to QA coverage.
- **Test Case Folder Deletion**
- `POST /api/v1/test-case-folder/{folder_id}/delete`
- Removes the organizational structure used to group related test cases.

So I ask again:

*If you weren’t told these other endpoints were vulnerable, how exactly would you fix them?*


Your patch for `/projects/<id>/delete` won’t magically cover the rest unless you were shown they exist and were tested. These aren’t cosmetic duplicates—they’re separate failures across different features.

And yet, they told me:

*“Thanks, but… same root cause.”*


Let’s be real:

*“Different features, different endpoints, different consequences… but we’re calling it one bug to save budget.”*


🔍 **What Makes This CSRF Different?**

Most CSRF bugs you see involve changing user settings — like updating an email, phone number, or password. Annoying? Sure. But not catastrophic.

This one was different.

These *CSRF vulnerabilities that let an attacker delete critical resources — projects, test plans, test cases, and more — with only one click.*


This isn’t just a misconfiguration — it’s **destructive, silent, and final**. And the damage?

- Permanent data loss
- Broken workflows
- Disrupted teams

There’s a big difference between tweaking a profile and **wiping out an entire project’s QA history** with a single POST request.

— -

🚩 **A Program That Rewards Silence**

This private program dismissed five valid vulnerabilities with real-world impact because they weren’t *“new enough.”* They hid behind the logic of a shared fix without acknowledging that:

- The fixes hadn’t been applied yet
- The endpoints were different
- The features were different

Let’s call it what it is:

*A reward scam, hidden inside a private system.*


🧠 **TL;DR**

✅ I found **five valid CSRF vulnerabilities**, each on a **different endpoint** and tied to **different features**.

🔥 Each allowed **unauthorized deletion** of critical data (Projects, Custom Fields, Test Plans, Test Runs, Test Cases, Folders).

❌ The program called them all **duplicates** of a single initial report for deleting projects (Report `#3034168`).

🎭 Their logic? “One root cause = one fix = one reward.”

💬 Reality? They hadn’t even discovered the rest.

🚨 This happened in a **private bug bounty program**.

If you’re running a security program:

*Respect research. Reward independent discovery. Don’t use “root cause” as a shield to ignore the rest.*


**Security deserves better.**

— @khoof
