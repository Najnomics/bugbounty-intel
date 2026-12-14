# #2 Host Header Injection — Secure Code Explain

- **Source URL:** https://securitycipher.medium.com/2-host-header-injection-secure-code-explain-9ebcb06d5aa7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142235/https://securitycipher.medium.com/2-host-header-injection-secure-code-explain-9ebcb06d5aa7
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4111 (id 4111)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# #2 Host Header Injection — Secure Code Explain

1 min readOct 12, 2023

Here is an example of vulnerable code that is susceptible to a Host Header Injection Attack :

## 🥺 Vulnerable Code

```
import java.io.IOException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
public class PasswordResetServlet {
public void resetPassword(HttpServletRequest request, HttpServletResponse response) throws IOException {
String email = request.getParameter("email");
String resetLink = "https://" + request.getHeader("Host") + "/reset-password?email=" + email;
// Send password reset link to the user's email
// ...
response.sendRedirect(resetLink);
}
}
```
In the vulnerable code snippet above:

- The `resetPassword` method takes an HTTP request and response as parameters and extracts the `email` parameter from the request.
- It constructs a password reset link by directly using the `Host` header from the HTTP request. This allows an attacker to manipulate the `Host` header and potentially redirect the password reset link to a malicious site.

## 😎 Secure Code

[https://securitycipher.com/docs/host-header-injection/](https://securitycipher.com/docs/host-header-injection/)

#securecode #securecodeseries #bugbounty
