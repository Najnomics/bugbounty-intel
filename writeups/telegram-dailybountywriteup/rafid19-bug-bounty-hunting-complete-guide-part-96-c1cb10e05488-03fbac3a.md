# Bug Bounty Hunting — Complete Guide (Part-96)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-96-c1cb10e05488?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502082643/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-96-c1cb10e05488
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8785 (id 8785)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunting — Complete Guide (Part-96)

# The Deprecated Expect-CT Header: A Historical Overview

The Expect-CT response header was a mechanism designed to allow websites to opt-in to Certificate Transparency (CT) reporting and enforcement. CT is a system aimed at preventing the use of mis-issued SSL/TLS certificates by requiring them to be logged in public CT logs. This makes it more difficult for malicious actors to use fraudulent certificates without detection.

**How Expect-CT Worked (Historically):**

The Expect-CT header allowed a website to specify how a browser should handle certificates that did not meet CT requirements. It had three main directives:

- **max-age=\<age>:** Specifies the number of seconds the browser should remember the Expect-CT policy for the site.
- **report-uri=”\<uri>” (Optional):** Specifies a URI where the browser should report CT failures.
- **enforce (Optional):** Instructs the browser to enforce CT and refuse connections with certificates that violate the policy.

**Example:**

HTTP

Expect-CT: max-age=86400, enforce, report-uri=”https://foo.example.com/report"

This example told the browser to enforce CT for 24 hours (86400 seconds) and report violations to [https://foo.example.com/report.](https://foo.example.com/report.)

**Why Expect-CT is Deprecated:**

While initially a promising approach, Expect-CT has been deprecated and is no longer recommended for use. The primary reason is that Certificate Transparency enforcement is now the default behavior in modern browsers, particularly those based on Chromium (like Chrome and Edge).

- **Universal SCT Support:** Since May 2018, all *new* TLS certificates were expected to support Signed Certificate Timestamps (SCTs) by default. Certificates issued before March 2018 (which could have a maximum lifespan of 39 months) expired by June 2021. This effectively meant that by mid-2021, virtually all valid certificates should have met CT requirements.
- **Chromium’s Default Enforcement:** Chromium-based browsers now enforce CT by default, making the Expect-CT header redundant. Chromium has removed support for the header entirely as of version 107.
- **Overriding Root CAs:** Root CAs manually added to a browser’s trust store can override and suppress Expect-CT reports and enforcement.

**Key Points:**

- **HTTPS Only:** The Expect-CT header was only effective over HTTPS. It was ignored on HTTP connections.
- **Browser Implementation:** Only Chromium-based browsers (Chrome, Edge, etc.) implemented Expect-CT. Firefox and other browsers did not.
- **Obsolete:** Expect-CT is now largely obsolete due to the default enforcement of CT in browsers and the requirement for SCTs in modern certificates.

**In summary,** while Expect-CT was once a useful mechanism for promoting Certificate Transparency, it has been superseded by default CT enforcement in browsers. It is now deprecated and should not be used in new websites. Existing code that uses Expect-CT should be updated to remove it.

# Understanding the HTTP Expires Header

The HTTP Expires response header specifies the date and time after which a cached response should be considered stale. It’s a mechanism used for HTTP caching, allowing browsers and other intermediaries to avoid unnecessary requests to the server for resources that haven’t changed.

**How it Works:**

The Expires header provides an absolute expiration date and time. If a cached response has an Expires header and the current time is later than that date, the cache must revalidate the resource with the server before using it.

**Syntax:**

HTTP

Expires: \<day-name>, \<day> \<month> \<year> \<hour>:\<minute>:\<second> GMT

**Directives:**

- **\<day-name>:** One of Mon, Tue, Wed, Thu, Fri, Sat, or Sun (case-sensitive).
- **\<day>:** Two-digit day of the month (e.g., “04” or “23”).
- **\<month>:** One of Jan, Feb, Mar, Apr, May, Jun, Jul, Aug, Sep, Oct, Nov, Dec (case-sensitive).
- **\<year>:** Four-digit year (e.g., “2023”).
- **\<hour>:** Two-digit hour (e.g., “09” or “23”).
- **\<minute>:** Two-digit minute (e.g., “00” or “59”).
- **\<second>:** Two-digit second (e.g., “00” or “59”).
- **GMT:** Greenwich Mean Time. HTTP dates are *always* in GMT.

**Example:**

HTTP

Expires: Wed, 21 Oct 2024 12:00:00 GMT

This example indicates that the cached response should be considered expired after 12:00:00 GMT on October 21, 2024.

**Important Considerations:**

- **Cache-Control Precedence:** If a Cache-Control header with the max-age or s-maxage directive is present, the Expires header is *ignored*. Cache-Control provides more fine-grained control over caching and is generally preferred.
- **Zero Value:** A value of 0 for the date/time represents a date in the past, effectively indicating that the resource has already expired.
- **Server Time:** The Expires date/time is based on the server’s clock. It’s crucial that server clocks are accurate to avoid caching issues.
- **Browser Compatibility:** Expires is widely supported by browsers.

**Best Practices:**

While Expires is functional, it’s generally recommended to use Cache-Control with max-age or s-maxage instead. Cache-Control offers more flexibility and control over caching behavior. It’s often a good idea to include both Cache-Control and Expires for backward compatibility with older clients.

**In summary,** the Expires header is a legacy mechanism for specifying the expiration time of a cached resource. While still supported, it’s largely superseded by the more versatile Cache-Control header. When used, it provides an absolute expiration date and time, after which the cached response is considered stale.
