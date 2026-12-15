# WAF bypass technique — Part 1

- **Source URL:** https://medium.com/@yee-yore/waf-bypass-technique-part-1-cc01e5639313?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906054852/https://medium.com/@yee-yore/waf-bypass-technique-part-1-cc01e5639313?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10098 (id 10098)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# WAF bypass technique — Part 1

## Introduction

If you’ve spent any time in BBP, this will sound familiar. Most targets are hiding behind some kind of WAF. A lot of people stop there. But if you want to go further, bypassing WAFs needs to be part of your passive skill.

### What is WAF?

A WAF (Web Application Firewall) sits in front of a web application and acts like a shield. It blocks classic attacks like SQLi, XSS, and RCE. But when it comes to logic flaws, it’s often ineffective. WAFs can operate in many ways: signature-based detection, regex matching, IP blocking, rate limiting, body size limits, and text transformations.

**Well-known WAFs**AWS WAF, Cloudflare WAF, Akamai, F5 BIG-IP, Imperva WAF

**Filtering Methods**Blacklist: known bad patterns like \<script>,

```
UNION SELECT
```
Whitelist: only allows known good patterns
Hybrid: mix of both

You can figure out which filtering method is being used by injecting \<yourowntag>


## Known techniques to bypass WAF

### Common techniques

There are a lot of bypass tricks out there, but only a few are still practical today. Things like large payload padding ([https://github.com/assetnote/nowafpls](https://web.archive.org/web/20250906054852/https://github.com/assetnote/nowafpls)) or invalid encodings used to work, but most are patched now.

That said, techniques like JSON wrapping, double URL encoding, and using lesser-known DOM events (`onbeforetoggle`, `onpointerenter`) are still worth trying. Switching HTTP methods (like PUT, DELETE) or HTTP Parameter Pollution(HPP) might help too.

Unicode spaces, HTML comments, and even splitting SQL keywords with comments are old but sometimes still effective — especially against misconfigured WAFs. For XSS, try encoding characters, using uncommon tags, or building payloads client-side.

### So, what should we actually be testing?

The answer depends — on what kind of WAF the target uses, how it’s configured, and what kind of vuln you’re testing for. In the next post, we’ll break down WAF bypass strategies by vulnerability type (like XSS, SQLi, etc).

### Tools

There are two main categories of tools: WAF fingerprinting, and WAF bypass. Today focuses only on the first category.

1. **wafw00f** — most widely used. [https://github.com/EnableSecurity/wafw00f](https://web.archive.org/web/20250906054852/https://github.com/EnableSecurity/wafw00f)
2. **WhatWaf** — Uses multiple payloads to detect behavior and even evaluates bypass potential. [https://github.com/Ekultek/WhatWaf](https://web.archive.org/web/20250906054852/https://github.com/Ekultek/WhatWaf)
3. **wafpass** — Simple, fast. [https://github.com/Orange-Cyberdefense/wafpass](https://web.archive.org/web/20250906054852/https://github.com/Orange-Cyberdefense/wafpass)

## Conclusion

Even if a WAF is in place, it’s always worth testing. Some bypasses still work, and filters aren’t always as tight as they seem.
