# The Day Admin Access Became an Organisation Takeover

- **Source URL:** https://medium.com/@kaivalyagurav8291/the-day-admin-access-became-an-organisation-takeover-0ee5d34677e5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260410090916/https://medium.com/@kaivalyagurav8291/the-day-admin-access-became-an-organisation-takeover-0ee5d34677e5
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13015 (id 13015)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **The Day Admin Access Became an Organisation Takeover**

Who am i

I am Kaivalya Gurav, a self-taught cybersecurity researcher focused on identifying real-world application security vulnerabilities, particularly in fintech and Healthcare web platforms.

While testing an Indian fintech platform that provided loans to small retail vendors, I identified a critical security flaw that ultimately led to full administrative access over the organisation’s internal dashboards

The vulnerability was discovered during routine request-response analysis while interacting with the platform’s KYC submission process. While inspecting traffic, I noticed that one of the API responses contained hardcoded credentials embedded directly within the JSON body.

The affected endpoint appeared to be: POST /api/v1/kyc-process


The request contained the following structure:

```
{
  "kyc_data": {
    "name": "example_user",
    "phone": "XXXXXXXXXX"
  },
  "auth": {
    "email": "borrower_admin@company.com",
    "password": "borrower@123"
  }
}
```
These credentials were not user-supplied. They were automatically injected by the frontend application itself. Any user inspecting network traffic could extract these credentials and attempt authentication against internal systems.

At this stage, the credentials appeared to correspond to a borrower-level account. However, exposed authentication secrets often signal deeper weaknesses in backend access control mechanisms.

With valid credentials in hand, the next logical step was to determine where they could be used.

To identify potential admin panels, I conducted targeted discovery using search engine indexing techniques (Google Dorking)

`inurl:company.com intext:"admin" OR intext:"login"`
After limited reconnaissance, I identified a login portal associated with the organisation’s internal dashboard.

Using the previously exposed credentials (`borrower_admin@company.com / borrower@123`), I successfully authenticated into the system.

At this stage, access appeared limited to a borrower-level or operational dashboard.

Upon successful authentication, the dashboard did not immediately appear highly privileged. It resembled an internal operational or marketing interface rather than a core financial control panel.

The visible data included:

- Total user sign-ups
- Active loan applications
- Applicant names
- Phone numbers
- Email addresses
- Requested loan amounts
- Application status

Although KYC documents were not directly accessible at this level, the exposed information already constituted personally identifiable information (PII).

At this stage, the access appeared limited. However, a critical interface detail suggested further privilege boundaries might be weak.

In the top-right corner of the dashboard, a user account dropdown displayed multiple internal organizational email accounts, including:

- `ceo@company.com`
- `admin@company.com`
- Region-specific accounts
- Team-level operational accounts

The presence of these identities within the session interface raised an important question:

Was the system properly enforcing role-based authorisation, or merely switching identity context client-side?

When selecting `admin@company.com` from the dropdown menu, the application redirected to the same login interface previously used for the borrower account.

This indicated that the system did not automatically switch roles within the session. Instead, it required separate authentication for higher-privileged accounts.

I attempted authentication using the previously exposed password. And also guessing the password. The login attempt failed, confirming that credentials were not universally shared across accounts.

This indicated that while basic authentication protections were in place, the deeper question remained:

Was role enforcement happening strictly on the server side, or was identity context being handled insecurely within client-controlled parameters?

The presence of multiple internal accounts within the session interface suggested potential flaws in the authorisation logic rather than in authentication strength.

At this stage, authentication as `admin@company.com` had failed through normal login attempts. However, I already possessed a valid authenticated session response from the successful `borrower@company.com` login.

Instead of attacking the password mechanism further, I shifted focus to the request-response flow.

Using an intercepting proxy, I revisited the successful authentication transaction. I captured the HTTP exchange that returned a `200 OK` response containing the authenticated session context.

The response included identity-related attributes tied to the logged-in user.

I then:

1. Intercepted the authentication request.
2. Enabled response interception.
3. Replaced the server’s original response with the previously captured valid `200 OK` response.
4. Modified the identity parameter within the response, changing:

“email”: “[borrower\_admin@company.com](mailto:borrower@company.com)”


to

“email”: “[admin@company.com](mailto:admin@company.com)”


The manipulated response was forwarded to the client.

The application accepted the modified identity without performing strict server-side role validation. Upon reload, the session reflected administrative privileges.

This confirmed that the system was trusting client-controlled identity context rather than enforcing authorization checks server-side.

Once authenticated as `admin@company.com`, the dashboard exposed:

- Complete invoice records
- State-wise financial summaries
- Download invoice data in CSV format
- Loan disbursement and repayment details
- Paid and overdue amounts
- Customer bank account numbers
- Sensitive financial transaction data

Monthly invoices totals exceeded approximately ₹200+ crore.

At this point, the vulnerability was no longer limited to exposed credentials. It had escalated into a full authorization bypass affecting organizational administrative controls.

The vulnerability stemmed from multiple architectural weaknesses:

- Hardcoded credentials exposed via client-side request
- Over-permissioned service account accessible through public workflow
- Session-based authentication without strict role validation
- Trusting client-modifiable identity parameters
- Absence of robust server-side authorization enforcement

Authentication existed.

Authorization integrity did not.

### Flow chart

### Impact

The authorization bypass exposed complete administrative control over the fintech platform’s financial operations.

Monthly invoice volumes exceeding ₹200 crore were accessible, including customer names, bank account numbers, loan amounts, repayment status, and overdue records.

An attacker could have exfiltrated financial data, manipulated operational records, or leveraged the exposure for fraud and regulatory exploitation. This represented a critical business and compliance risk.

### Remediation Recommendations

- Remove hardcoded credentials and isolate internal service authentication from client workflows.
- Enforce strict server-side role validation tied to session storage.
- Implement robust RBAC checks on every privileged endpoint, independent of client-supplied identity data.

The issue was responsibly disclosed to the organization’s technical leadership, as no public vulnerability disclosure program was available. The administrative interface was subsequently removed.

While recognition was not provided, the primary objective of responsible disclosure is risk mitigation, which appeared to have been addressed.

Thanks for reading

You can also reach me here:

LinkedIn [Kaivalya Gurav](https://www.linkedin.com/in/kaivalya-gurav-29157b244/)
