# PII Leak via Email

- **Source URL:** https://medium.com/@hossam_hamada/pii-leak-via-email-3ff4eb5199d9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251123030108/https://medium.com/@hossam_hamada/pii-leak-via-email-3ff4eb5199d9
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9654 (id 9654)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# PII Leak via Email

## Hello everyone,

I’m **Hossam Hamada**, I recently discovered a security vulnerability through a bug bounty program on **HackerOne**, and I’d like to walk you through how I found it.

## The Context

There was a subdomain that was initially **out of scope**. However, after I contacted the company, they agreed to bring it into scope. This meant that very few researchers were competing in this area .

## Understanding the Subdomain’s Functionality

The subdomain allowed users to register accounts. Once signed in, users were required to submit personal details to apply for a specific service provided by the company.

After submission, the application would go into a “pending review” status, and the user could later log in to check whether it had been accepted or not.

## How the Application Process Worked

The service required filling out several fields. There was also an **optional field** to enter the details of an “Owner.” Once completed, the form could be submitted for review.

## Diving into the Requests

As usual, I started reviewing the **request history using Burp Suite**, looking for anything unusual. That’s when I came across a **GraphQL request** responsible for creating the **Owner** .

This request contained the data I had entered: first name, last name, email, and phone number. The response confirmed that an Owner user was created using the same data — though notably, the user was **not yet activated**.

I usually experiment with anything that comes to mind — whether it makes sense or not — in pursuit of new or unexpected results.**I decided to resend the same request with the same data.**


The response? It returned the **same** **userID**

That got me thinking: what if I change some data? Would that result in a new user being created?

I tried altering individual fields — first name, last name, phone number — and resubmitting the request each time. Still, the response kept returning the **same userID**. The server simply ignored any changed data.

Then I tried changing just the **email address**. That’s when it finally created a new Owner and returned a **different userID**.

That was the key. The system **used only the email** to determine whether to create a new user or not.

## **A practical example**

First Request

```
Request:
{
  "email": "test1@test.test",
  "firstname": "test1",
  "lastname": "test1",
  "phone": "9018011234"
}
```
```
Response:
{
  "id": 12345,
  "email": "test1@test.test",
  "firstname": "test1",
  "lastname": "test1",
  "phone": "9018011234"
}
```
Modified Request ( Name and Phone Changed)

```
Request:
{
  "email": "test1@test.test",
  "firstname": "test2",
  "lastname": "test2",
  "phone": "9018011111"
}
```
```
Response:
{
  "id": 12345,
  "email": "test1@test.test",
  "firstname": "test1",
  "lastname": "test1",
  "phone": "9018011234"
}
```
No new user was created. The system returned the data for the existing user — based **solely on the email address**. Other fields had **no effect**.

**This meant:**

- If an email had never been used before → a new user would be created.
- If the email already existed → the system would return the **existing user’s data**, regardless of what other fields were submitted.

## The Impact: Sensitive Data Exposure

This behavior made it possible to **enumerate and leak user data**.

I created a brand new account and submitted an Owner creation request. But this time, I used an email address I had already used in a previous request (`test1@test.test`).

Instead of creating a new user, the server **returned the full details** of the **existing user associated with that email**.

That’s a significant issue. If someone were to use real users’ emails, they could pull sensitive data such as:

- Full name
- Phone number (which the platform stated was for contact purposes only and not publicly visible)
- Role and other profile attributes

## Real-World Testing

To confirm the severity, I needed to test it on a **real user** — but I didn’t have any verified accounts myself.

So, I searched for public emails of employees at the company hosting the service.

Using a few of those emails in the same Owner creation request, I was able to extract **real profile data**, including names, contact info, and roles inside the organization — **without authentication**.

## The Report and Result

I immediately reported this vulnerability to the company. They acknowledged it, fixed the issue, and accepted the report through the HackerOne program.

Shortly after, I received a bounty reward for the finding.

**Takeaway:**

Always pay attention to seemingly minor implementation details. A single field — like an email — can often be the gatekeeper to far more sensitive data than expected.

Thanks for reading!
