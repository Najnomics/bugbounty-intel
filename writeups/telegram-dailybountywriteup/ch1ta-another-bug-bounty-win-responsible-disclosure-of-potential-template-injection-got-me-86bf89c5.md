# #Another Bug Bounty Win

- **Source URL:** https://medium.com/@ch1ta/another-bug-bounty-win-responsible-disclosure-of-potential-template-injection-got-me-250-a1d7be3cc781?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250828001658/https://medium.com/@ch1ta/another-bug-bounty-win-responsible-disclosure-of-potential-template-injection-got-me-250-a1d7be3cc781
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10718 (id 10718)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# #Another Bug Bounty Win: Responsible Disclosure of Potential Template Injection Got me 250$

After successfully earning my first bug bounty for an HTML injection, I kept hunting for more security flaws — and found \*\*another vulnerability\*\*! This time, it was a Request/response manipulation → unsanitized input reflected in multiple UI elements.

**## 🔍 The Discovery**

While exploring targeted platform, I noticed that workspace names were reflected across the dashboard. I intercepted the workspace creation request using \*\*Burp Suite\*\* and replaced the \`name\` parameter with \`{{7\*7}}\`. Instead of being sanitized or escaped, the payload rendered directly in multiple parts of the UI.

Although the payload wasn’t evaluated (it stayed \`{{7\*7}}\`), this behavior suggested a possible \*\*SSTI risk\*\* if the backend template engine ever processed input without proper escaping.

**## 🧪 Steps to Reproduce**

1\. Create a new Workspace through the UI.

2. Intercept the request via Burp Suite.

3. Replace the \`name\` field with \`{{7\*7}}\`.

4. Forward the request and see the unsanitized payload reflected in the UI.

**## 📉 Impact**

Even though no code execution occurred, reflecting template syntax without escaping is a red flag. If backend logic changes or templating contexts shift, this could lead to:

\* Server-Side Template Injection (SSTI)

\* Increased risk of XSS or UI-based attacks

**## 🔐 Recommendations**

\* Properly \*\*escape all user input\*\* before rendering in templates.

\* Apply \*\*server-side validation\*\* in addition to frontend checks.

\* Use \*\*context-aware escaping libraries\*\* for safety.

**## 💰 The Bounty**

I responsibly reported this vulnerability to the target security team. They classified it as \*\*Low Severity\*\* but acknowledged the risk, awarding me \*\*another $250 bounty\*\*!

This was a huge confidence boost and reinforced the importance of looking beyond obvious exploits — even small findings can contribute to securing platforms.

— -

**### 🔑 Takeaways**

\* Test inputs beyond frontend restrictions by intercepting requests.

\* Escaping user input is critical in all contexts.

\* Even non-exploitable bugs today could become severe tomorrow.

This was another step in my journey as a security researcher, and I’m excited to keep learning and contributing to safer software.
