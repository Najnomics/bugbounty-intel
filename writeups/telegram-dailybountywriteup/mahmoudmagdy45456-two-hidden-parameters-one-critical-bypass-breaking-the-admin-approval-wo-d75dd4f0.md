# Two Hidden Parameters, One Critical Bypass

- **Source URL:** https://medium.com/@mahmoudmagdy45456/two-hidden-parameters-one-critical-bypass-breaking-the-admin-approval-workflow-5c1e3610a178
- **Fetched from:** https://medium.com/feed/@mahmoudmagdy45456
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15044 (id 15044)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Hello Hackers 👋**

Sometimes, you need to understand how different parts of an application’s workflow interact.

That’s exactly what happened during a security assessment of a shipping and logistics platform.

The application had an administrator approval process for newly registered company accounts. Users were supposed to register, wait for approval, and only then gain access to the platform’s approved-user functionality.

But I started wondering:

**What happens if I can control the approval status myself during registration?**

Let’s get into it.

### 🔎 Understanding the Registration Workflow

I started by creating a normal account through the application’s registration page.

After registering, I inspected my profile information and JWT.

I noticed that the account contained the following property:

```
{
  "isApproved": "N"
}
```
This made sense because the account was newly registered and hadn’t been approved by an administrator.

At this point, I knew that isApproved played an important role in determining the account's approval state.

So I started investigating whether this property was properly protected by the backend.

### 🧪 My First Attempt: Mass Assignment

I intercepted the registration request using Burp Suite.

The endpoint responsible for creating accounts was:

POST /api/proxy-service/users

I wondered what would happen if I manually added properties that weren’t intended to be controlled through the public registration form.

So I injected:

```
{
  "isApproved": "Y"
}
```
I submitted the modified request.

And the server accepted it.

But I still needed to verify whether the application actually treated the account as approved.

### 🤔 The First Confirmation: Already Approved?

After receiving the Create Password Email , I opened the link to create a password.

However, when I submitted the password, the application returned an interesting error :

That was interesting (Server think that no need to create password as i am already approved) .

even though no administrator had reviewed or approved it.

This confirmed that my injected isApproved=Y value had affected the account's actual approval state.

However, I still couldn’t complete the password setup to login with my account .

I needed to understand why.

### 🔍 Investigating the Password Workflow

I tried another approach.

Instead of using the normal password-creation link, I went to the Forgot Password functionality.

But this time, I received another error :

Password is not configured for that account.

So I had an interesting situation:

- The account was already considered approved.
- The normal password-creation flow wouldn’t let me configure a password.
- The Forgot Password functionality wouldn’t work either (Because no password for this account yet) .

I started investigating the account’s other properties and the differences between the registration and password workflows.

That’s when I noticed another parameter.

### 💡 Finding the Missing Piece: isActive

While investigating why the password-creation process behaved differently, I noticed something interesting.

When a newly registered user successfully created their password through the normal registration flow, the account’s isActive property was set to:

```
{
  "isActive": "Y"
}
```
This made me think:

**What if the Forgot Password functionality requires the account to be active to be done?**

I had already confirmed that I could manipulate isApproved through Mass Assignment.

So I decided to test whether I could also control isActive during registration.

I modified the registration request again and injected both properties:

```
{
  "isApproved": "Y",
  "isActive": "Y"
}
```
The server accepted both values.

I then tried the normal password-creation flow, but it still returned:

So I went back to the Forgot Password functionality.

#### But, This time it worked!

I was able to reset the password and configure credentials for the newly created account.

My assumption was confirmed: setting isActive to Y allowed the account to pass the condition preventing the Forgot Password workflow from working.

Now I had valid credentials for an account that was already considered approved, without any administrator approval.

### 💥 The Final Result: Approved Account Without Admin Approval

I logged in using the credentials I had just configured from Forgot Password.

And there it was.

The application treated my account as an approved company account with more features.

I could access the functionality available to approved users without going through the intended administrator approval process.

The complete exploitation chain was:

Normal User Registration

|

v

Inspect Profile Data and JWT

|

v

isApproved = N

|

v

Intercept Registration Request

|

v

Mass Assignment

isApproved = Y

|

v

Account Created as Approved

|

v

Password Creation Returns Error:

"User is already approved"

|

v

Forgot Password Returns Error:

"Password is not configured"

|

v

Investigate Account State

|

v

Inject isActive = Y

|

v

Register Another Account

|

v

Forgot Password Now Works

|

v

Configure Password

|

v

Login Successfully

|

v

Approved Account Access

Without Admin Approval

The interesting part was that isApproved and isActive were both accepted from the registration request, but they affected different parts of the application's workflow.

Combining them allowed me to bypass the intended registration and approval process and obtain working credentials.

### 🚨 Security Impact

This wasn’t simply a registration validation issue.

An unauthenticated attacker could manipulate security-sensitive account properties during registration and obtain an account treated as administrator-approved.

The resulting account gained access to functionality intended for approved company users.

The security implications included:

**Confidentiality**

Access to company-level and booking-related information restricted to approved accounts.

**Integrity**

The ability to perform operations available to the resulting approved-user role, including company and booking-related operations where permitted.

**Privilege Escalation**

An unauthenticated registrant could effectively obtain approved-company-user privileges without any administrator approval.

The issue crossed an important authorization boundary: the application allowed the registering user to influence the state that determined whether administrative approval was required.

### 🛠️ How It Should Be Fixed

The root cause was insufficient restriction of client-controlled account properties during registration.

The backend should:

1. Implement an explicit allowlist of permitted registration properties.
2. Never accept client-controlled isApproved values.

**One Mass Assignment vulnerability, two manipulated account properties, and an administrator approval workflow completely bypassed.**

The report was classified as Critical (CVSS 10.0).

### Connect With Me

**LinkedIn:**

[https://www.linkedin.com/in/mahmoud-magdy-0a8078269/](https://www.linkedin.com/in/mahmoud-magdy-0a8078269/)

**Email:**

[mahmoudmagdy45456@gmail.com](mailto:mahmoudmagdy45456@gmail.com)

**Thanks for reading, and stay safe out there 🛡️**
