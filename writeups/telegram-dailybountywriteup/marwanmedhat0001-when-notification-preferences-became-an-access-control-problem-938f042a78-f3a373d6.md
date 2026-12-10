# When Notification Preferences Became an Access Control Problem

- **Source URL:** https://medium.com/@marwanmedhat0001/when-notification-preferences-became-an-access-control-problem-938f042a7840
- **Fetched from:** https://medium.com/feed/@marwanmedhat0001
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How a seemingly harmless notification feature led to unauthorized access and privilege escalation.*

**وَمَا تَوْفِيقِي إِلَّا بِاللَّهِ ۚ عَلَيْهِ تَوَكَّلْتُ وَإِلَيْهِ أُنِيبُ**

Hi, I’m **Marwan Medhat (M4R0O0)**, a Security Researcher, Bug Hunter, and Ethical Hacker.

In this writeup, I’ll share an interesting **Broken Access Control (BAC)** vulnerability I discovered in collaboration with **Kero**.

What made this finding particularly interesting was that it didn’t originate from a feature responsible for managing permissions. Instead, it started with something much less obvious: **notification preferences.**

Sensitive information and the target’s identity have been removed for reasons of confidentiality.

### Understanding the Application

The application was a recruitment platform, similar in concept to LinkedIn’s recruitment services, where companies could create job advertisements and manage the team members responsible for them.

Administrators could assign permissions, manage team members, and control which users had access to individual jobs.

The expected behavior was straightforward:

**A user without access to a restricted job should not be able to view, modify, or manage it.**

While examining the application’s notification settings, we noticed that notification preferences were associated with individual jobs and users.

This raised an interesting question:

*Could modifying notification preferences affect a user’s actual access to a restricted job?*

### Step 1: Establishing the Permission Boundary

For our testing, we used two controlled accounts belonging to the same test company.

- **Account 1 — Administrator:** Had access to the test job and permission to manage it.
- **Account 2 — Restricted User:** Had all optional permissions disabled and no access to the test job.

Before proceeding, we established that Account 2 was not authorized to access the job. This gave us a clear baseline for testing the application’s authorization mechanisms.

### Step 2: Investigating Notification Preferences

While testing the notification preferences functionality, we examined how the application handled updates associated with individual jobs.

The application unexpectedly accepted a notification-preference update authenticated using the restricted account’s JWT, despite that account having no access to the associated job.

The following is a sanitized excerpt of the GraphQL request associated with the notification preferences functionality.

POST /graphql HTTP/2

Host: \[REDACTED\]

User-Agent: Mozilla/5.0

Accept: \*/\*

Accept-Language: en-US,en;q=0.5

Accept-Encoding: gzip, deflate, br

Referer: \[REDACTED\]

Content-Type: application/json

Authorization: Bearer \<REDACTED\_TOKEN>

Origin: \[REDACTED\]

Sec-Fetch-Dest: empty

Sec-Fetch-Mode: cors

Sec-Fetch-Site: same-origin

```
{
  "operationName": "SetNotificationPreferences",
  "variables": {
    "input": {
      "[REDACTED_RESOURCE_FIELDS]": "[REDACTED]",
      "[REDACTED_PREFERENCE_FIELDS]": "[REDACTED]"
    }
  },
  "query": "[REDACTED_MUTATION]"
}
```
Initially, we thought we had discovered a straightforward Broken Access Control vulnerability that allowed an unauthorized user to modify notification settings.

**However, the actual behavior was much more interesting.**

After the update, the restricted account appeared to gain access to the job itself.

**The issue was not limited to modifying notification preferences. The functionality also affected job membership and access permissions.**

Our testing revealed that a restricted user could grant themselves access to a job they were not authorized to manage. We also identified the possibility of granting access to other users through the same mechanism.

A feature designed to manage notifications was unexpectedly behaving like a permission-management feature.

### Step 3: Confirming the Impact

Once we observed the unexpected change in access, we investigated what operations the restricted account could perform.

Our report documented the retrieval of restricted job information and several unauthorized job-management operations, including:

- Accessing restricted job information.
- Editing the controlled job advertisement.
- Expiring the controlled job advertisement.
- Accessing candidate information.
- Restoring access after an authorized team member revoked it.

During testing, the user interface displayed an authorization-related error. However, we investigated the server-side behavior separately rather than treating the interface as proof that access was properly restricted.

**Modifying a response locally does not establish a server-side authorization bypass. The actual impact must be demonstrated through successful server-side operations.**

What made this finding interesting was the relationship between two seemingly unrelated functionalities: notification preferences and job-level access control.

### Root Cause and Impact

The observed behavior suggested a **Broken Access Control vulnerability resulting in privilege escalation**.

The application did not consistently enforce the authorization boundary between notification preferences and job-level permissions.

A user who is allowed to manage notification settings should not automatically gain permission to access or manage the associated resource.

The potential consequences included unauthorized access to recruitment information, unauthorized modification of job advertisements, and ineffective access revocation.

### Final Thoughts

One of the most interesting aspects of Broken Access Control testing is that vulnerabilities do not always appear in functionalities explicitly responsible for managing permissions.

Sometimes, a seemingly harmless feature can affect a completely different security mechanism.

This finding reinforced an important lesson:

**Never assume that a feature’s intended purpose defines the limits of its security impact.**

Notification preferences should control how users receive information, not determine whether they are authorized to access it.

Special thanks to **Kero** for collaborating on this research.

Thanks for reading, and happy hunting.

### About Me

I’m **Marwan Medhat (M4R0O0)**, a Security Researcher, Bug Hunter, and Ethical Hacker.

I share my bug bounty research, vulnerability discoveries, and practical web security experiences where disclosure is permitted.

**X:** [M4R0O0](https://x.com/m4r0o0_m?s=11)

**LinkedIn:** [Marwan Medhat](https://www.linkedin.com/in/marwan-medhat-53b8822a6/)
