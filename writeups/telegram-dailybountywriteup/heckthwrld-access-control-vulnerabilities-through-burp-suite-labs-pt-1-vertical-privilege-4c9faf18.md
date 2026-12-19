# Access Control Vulnerabilities(Through Burp Suite Labs) Pt. 1

- **Source URL:** https://medium.com/@heckthwrld/access-control-vulnerabilities-through-burp-suite-labs-pt-1-vertical-privilege-escalation-63acbce0afce?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251006125055/https://medium.com/@heckthwrld/access-control-vulnerabilities-through-burp-suite-labs-pt-1-vertical-privilege-escalation-63acbce0afce
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11180 (id 11180)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Access Control Vulnerabilities(Through Burp Suite Labs) Pt. 1: Vertical Privilege Escalation

## What’s Access Control?

Access control basically means *deciding who gets to do what*. It’s the system that says:

*“You can log in, but no, you can’t delete other people’s accounts.”*


In web apps, access control depends on two pillars:

- **Authentication:** Confirms *who* you are, your role, and permissions.
- **Session Management**: Keeps track of your login state between those stateless HTTP requests.

Now, humans design these systems. And humans, my friend, are *beautifully flawed*.

So when business rules, legal constraints, or just plain laziness mix in, we end up with errors — and those errors often lead to **Broken Access Control**, one of the most common and critical web vulnerabilities today.

## Before Exploiting — Let’s Understand Access Control Models

An **Access Control Security Model** is basically the rulebook that defines *who can access what*. These models exist across operating systems, networks, databases, and web apps.

### Programmatic Access Control

This is where permissions are stored in the database or a matrix, and the code enforces them.

They can be per-user, per-role, per-resource, or per-workflow. Super flexible, very granular.

### Common Models

1. **Discretionary (DAC):** The resource owner decides who can access what.
Great flexibility, but it can get messy fast.
2. **Mandatory (MAC):** Everything is centrally controlled. Users can’t change permissions.
Common in strict, high-security setups.
3. **Role-Based (RBAC):** Permissions go to roles, and users are assigned roles.
Scales well if your roles are properly designed.

## Vertical Privilege Escalation

Alright, time to get practical.

Vertical privilege escalation is when a regular user manages to sneak into admin territory; like deleting accounts or modifying credentials.

Go ahead and solve this lab yourself — don’t worry, there’s plenty of help here to guide you. All Labs are available in [here](https://portswigger.net/web-security/access-control).


### Unprotected Functionality

**Lab 1–2: Unprotected Admin Functionality**

Start by checking `robots.txt` (yep, that file meant for crawlers can leak stuff).

Example:

`Disallow: /administrator-panel`
Now, try visiting `website.com/administrator-panel` directly — boom, admin access! Delete Carlos’s account and call it a day.

**Solved.**

Sometimes, you can just *guess* the subdirectory. That’s called **security by obscurity**, and it’s about as secure as hiding your house key under the doormat.

But, they are not that easy, but you are smart as you can also look into JavaScript files via:

`view-source:website.com`
Sometimes the URLs or hidden admin panels are right there.

### Parameter-Based Access Control

**Lab 3–4: Role controlled by request parameters or user profile**

Some apps decide your role at login — then store that role in a **cookie**, a **hidden form field**, or even a **query parameter**.

If you change the stored value from `user` to `admin`, refresh, and things go wrong for the app — congratulations, you just promoted yourself.

Of course, that’s terrible design — but it’s shockingly common.

**How it usually looks in labs:** when you try to visit `/admin` with a normal user session you’re blocked. But if you intercept the responses with Burp, you may notice the server sets a cookie like `Admin=false`. If the server trusts that cookie value without verification, changing the cookie to `Admin=true` in your requests may grant admin privileges.

Labs often also use numeric role identifiers. For example, the admin role might be `roleid=2`. Different variables (e.g., `role`, `roleid`, `is_admin`) can control access. Use your tools to compare requests and responses for different roles, find which field governs the privilege, and then change it.

### Platform Misconfiguration

Some front-ends enforce access controls by URL and HTTP method, but backends or proxies accept override headers (for example: `X-Original-URL`, `X-Rewrite-URL`, or `X-Forwarded-For` style headers) or alternate request paths. That mismatch can be abused.

**Example scenario:** the gateway denies `POST /protected/path` if your role is `manager`, but the backend supports an override header like:

```
POST / HTTP/1.1
Host: target
X-Original-URL: /admin/deleteUser
...
```
If the backend honors `X-Original-URL` and performs the action without re-checking the user’s role, you can reach admin functionality.

**Labs 5–6: Circumventing URL- and Method-based Access Control**

- Some apps reject direct requests to `/admin` but accept requests to `/` that contain an override header (e.g., `X-Original-URL: /admin`). Changing the request that way may let you hit admin handlers.
- Gateways sometimes check URL+method, while backends have alternate handlers that skip authorization for other methods (or treat different methods differently).

**Method-switching trick:**

If the backend exposes the protected action via a different HTTP method that isn’t properly checked, you can try sending an allowed method/path with parameters targeting the protected action. Example:

- Convert `POST /admin/promote` into `GET /admin/promote?username=<you>` while using a non-admin session.
- Put the data into the query string instead of the body (remove `Content-Type`/body), because some backends accept GET and perform the action without the role check.

So that wraps up **Part 1: Vertical Privilege Escalation.**

We’ve seen how sloppy access checks, insecure parameters, and lazy platform configurations can hand admin powers to regular users.

The main takeaway:

**Never trust the client side.** (We’ll cover prevention in later parts.)


Next up: **Part 2: Horizontal Privilege Escalation.**

where we’ll dig into IDORs, weak object references, etc.
