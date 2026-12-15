# How I Used Cloudflare’s Health Checks to Bypass Their WAF Rules

- **Source URL:** https://medium.com/@melege/how-i-used-cloudflares-health-checks-to-bypass-their-waf-rules-75a8a55adcc6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502091612/https://medium.com/@melege/how-i-used-cloudflares-health-checks-to-bypass-their-waf-rules-75a8a55adcc6?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9513 (id 9513)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Used Cloudflare’s Own Health Checks to Bypass Their WAF

# **🧭 A Quick Background**

In late 2019, I discovered an unexpected method to bypass firewall protections on a website behind Cloudflare — using Cloudflare’s own load balancer health checks. I responsibly reported the issue via their HackerOne program, and while it was ultimately marked as “informative,” it was also acknowledged and awarded a bounty. This write-up is being shared with Cloudflare’s permission, purely for educational purposes.

This case is a strong reminder that good security controls can be subverted when internal platform features aren’t carefully sandboxed.

# **🧠 The Setup**

Here’s the scenario I tested:

- The victim website uses Cloudflare as a pull CDN.
- The origin server is configured to only accept connections from Cloudflare IPs (per Cloudflare’s public IP list).
- A Cloudflare firewall rule was added to block access to a specific URL path (e.g., /wp-cron.php).
- The site enforces Host header checks to only allow requests to [www.victim-domain.com](https://web.archive.org/web/20250502091612/http://www.victim-domain.com/).
- The origin IP was unintentionally leaked (via email services or DNS configuration).

So far, this sounds like a strong setup: limited origin access, firewall protections, and restricted routing.

But there’s a catch.

# **🧪 The Trick: Leveraging Load Balancer Health Checks**

Cloudflare allows even free-tier users to set up load balancers with health checks that originate from Cloudflare’s infrastructure.

Here’s what I did:

- Created a Cloudflare account and added a dummy domain.
- Created a load balancer with a pool pointing to the exposed origin IP of the victim.

Configured the health check to:

- Use HTTPS
- Skip TLS certificate validation
- Check the path /wp-cron.php (which is blocked by the victim’s firewall)
- Inject the Host header [www.victim-domain.com](https://web.archive.org/web/20250502091612/http://www.victim-domain.com/)

Cloudflare’s health checker made requests to the origin server from Cloudflare IPs with the expected Host header — which meant the origin accepted the requests, bypassing:

- The firewall rule (since this wasn’t external traffic)
- Host header checks
- Any WAF or rate-limiting enforced via Cloudflare’s frontend layer

# **💥 The Impact**

This trick allowed me to:

- Trigger blocked endpoints remotely
- Bypass Cloudflare WAF and firewall rules
- Simulate blind HTTP requests
- Potentially execute blind attacks (e.g. SQLi or DoS)

And because health check frequency is configurable, the load could be amplified by lowering check intervals.

This isn’t just a misconfiguration — it’s a logic flaw in how internal CDN features interact with externally protected applications.

# **💡 Potential Abuse Scenarios**

Some broader uses include:

- Triggering blind vulnerabilities (e.g. SQL injection)
- Measuring application responses via health status codes (side-channel leaks)
- Indirect DoS attacks on resource-heavy endpoints
- Enumerating internal app behavior via health-check tools

# **🛠 Recommendations & Fixes**

In my report, I suggested:

- Limiting load balancers to only send Host headers for domains owned by the account
- Requiring IP ownership validation before allowing origin IPs to be used in health checks
- Separating health check infrastructure from real traffic IP pools
- Using Argo Tunnels or Authenticated Origin Pulls to fully eliminate origin exposure

**Resources:**

[Authenticated Origin Pulls (mTLS)](https://web.archive.org/web/20250502091612/https://developers.cloudflare.com/ssl/origin-configuration/authenticated-origin-pull/)

# **📣 Disclosure Timeline**

- December 2019: Report submitted via HackerOne
- January 2020: Issue acknowledged, bounty awarded
- Later in 2025: Disclosure requested via HackerOne and waited for response.

# **🔐 Final Thoughts**

Security isn’t just about rules — it’s about the edge cases, the unexpected interactions between features.

This bug wasn’t about a broken firewall. It was about how an internal CDN mechanism — health checks — could be misused to bypass security policies the user assumed were airtight.

If you’re building on top of cloud infrastructure, take the time to understand what internal features can speak directly to your origin — and what assumptions you’re making about who can send traffic.

Thanks again to Cloudflare for reviewing the report and supporting responsible disclosure.
