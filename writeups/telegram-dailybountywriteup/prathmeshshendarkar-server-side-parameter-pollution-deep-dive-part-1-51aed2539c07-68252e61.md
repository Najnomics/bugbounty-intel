# Server Side Parameter Pollution — Deep Dive — Part 1

- **Source URL:** https://medium.com/@prathmeshshendarkar/server-side-parameter-pollution-deep-dive-part-1-51aed2539c07?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250313075511/https://medium.com/@prathmeshshendarkar/server-side-parameter-pollution-deep-dive-part-1-51aed2539c07
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9021 (id 9021)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Server Side Parameter Pollution — Deep Dive — Part 1**

I don’t want to just dump random techniques or tricks related to Server-Side Parameter Pollution (SSPP). We’ll explore the core concept first and dive into techniques later.

## What is SSPP?

SSPP is a fascinating technique that allows attackers to exploit the server-side logic of an application by manipulating request parameters. When hunting for SSPP vulnerabilities, the most crucial step is understanding the parameters used by the application. As the name suggests, this is a **parameter pollution attack**, meaning **the more parameters you find in an application, the more pollution you can cause.**

## Exploiting SSPP in APIs

Imagine you discover an endpoint that fetches or posts data to an internal API using parameters visible in the frontend. However, internal APIs often include extra parameters that aren’t exposed to users, something like:

(param1, param2, param3={})


What if the frontend doesn’t show \`*param3*\`, but you manually add it to the request? If the backend accepts it — **bingo!** — you’ve found a potential SSPP vulnerability.

## How Backend Systems Handle Parameters

Many backend languages append all parameters into a query before processing them. If these parameters aren’t properly sanitized or validated, it can lead to:

\- **Unexpected database responses** (extra results being fetched, modified, or deleted)

- **Authorization bypass** (altering permissions by injecting hidden parameters)

- **Logic manipulation** (affecting server behavior in ways the developers didn’t intend)

## Real-World SSPP Testing Methodology

1\. **Observe Response Behavior**: Check how responses change when you introduce duplicate, extra, or modified parameters.

2. **Utilize Special Characters**: Some key characters that help in crafting SSPP payloads include:

? # / % & => Encoded versions: %3F %23 %2F %25 %26


## Breakdown of Key Characters

\- \`&\` (\`%26\`): Used to append additional parameters that the backend may process differently.

- \`#\` (\`%23\`): Can be used to truncate parameters, preventing the frontend from sending certain values to the backend.


## Bypassing Frontend Validations

When injecting additional parameters, a naive approach is to add \`¶m=new\_value\` in a Burp request. However, some frontends **reject extra parameters** before they reach the backend. One trick is **encoding** the extra parameters within an existing one:

\- The frontend thinks it’s a single parameter.

- The backend decodes it and processes multiple values.

This can lead to unintended behavior, such as adding new parameters that weren’t originally allowed.

## Truncating Parameters with \`#\`

Imagine you find an \`is\_Premium\` parameter during recon, and the frontend sends it as a hardcoded string. But you want to override it. Try appending \`#\` after your own parameter:

is\_Premium=false#


The frontend sees \`#\` as a fragment identifier and i**gnores everything after it**, while the backend may still process it — **effectively overriding the original value.**

## Understanding Backend Processing Differences

Different backend technologies handle duplicate parameters differently:

\- **Node.js**: Uses the **first occurrence** of a parameter.

- **Python**: Uses the **last occurrence**.

- **IIS & Apache**: May process all occurrences as an **array**.

Your job? **Identify how the target backend handles duplicate parameters and craft your payloads accordingly.**

## Conclusion

SSPP is a powerful technique that can lead to **unauthorized access, data leaks, or even full application compromise** if not properly handled. The key takeaway is:

\- Always test for hidden parameters.

- Understand how different backends process duplicate parameters.

- Use encoding tricks to bypass frontend validation.

- Experiment with truncation techniques to manipulate server-side logic.

Happy hunting!
