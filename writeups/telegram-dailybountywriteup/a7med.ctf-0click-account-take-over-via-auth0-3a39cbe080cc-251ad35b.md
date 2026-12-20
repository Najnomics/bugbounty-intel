# 0click Account Take over via Auth0

- **Source URL:** https://medium.com/@a7med.ctf/0click-account-take-over-via-auth0-3a39cbe080cc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250920071833/https://medium.com/@a7med.ctf/0click-account-take-over-via-auth0-3a39cbe080cc
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10470 (id 10470)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 0click Account Take over via Auth0

Hi, my name is Ahmed Mahmoud, and I am a penetration tester and bug hunter. Today, I will share details about a zero-click account takeover vulnerability via OAuth. First, let’s explore what Auth0 is

Auth0 is a popular identity management platform that simplifies the integration of secure authentication and authorization into applications. It provides developers with tools to implement OAuth 2.0, OpenID Connect, and other protocols, enabling seamless user login, single sign-on (SSO), and access control across web, mobile, and API services. Auth0 acts as an intermediary between applications and identity providers (e.g., Google, Facebook, or enterprise systems), handling user credentials securely and issuing access tokens for authorized access. Its flexibility and robust security features make it a go-to solution for developers, but as with any system, misconfigurations or vulnerabilities in its implementation can lead to critical security issues, such as the account takeover we’ll discuss in this write-up.

Auth0 further enhances security by using Multi-Factor Authentication (MFA) to verify users’ identities prior to granting access. MFA is an extra layer of security that requires users to provide more than one piece of verifying information before logging in.such as One-time passwords (OTP) sent via text or email

so we our domain is myhippo.com i can share it since it resolved

For login it use Auth0 otp using email

so after enter email and wrong otp it will give us 403

So i start to think what about if we try to signup

```
POST /dbconnections/signup HTTP/1.1
Host: auth0-customer.myhippo.com
Content-Type: application/json
Content-Length: 246
{
  "client_id": "YOUR_CLIENT_ID",
  "connection": "YOUR_DATABASE_CONNECTION_NAME",
  "email": "user@example.com",
  "password": "SecurePassword123",
 
}
```
and it work but i didnt get jwt token but now we had account can use it to login with auth0 so i visited auth0-customer.myhippo.com

I found it already enable signup so after login or signup it redirect us back to main domain and we can login so here we can get ATO for any email
