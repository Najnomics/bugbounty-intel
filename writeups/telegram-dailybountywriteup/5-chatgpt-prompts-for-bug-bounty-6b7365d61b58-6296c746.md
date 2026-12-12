# 5 ChatGPT Prompts for Bug Bounty

- **Source URL:** https://infosecwriteups.com/5-chatgpt-prompts-for-bug-bounty-6b7365d61b58?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261121151903/https://infosecwriteups.com/5-chatgpt-prompts-for-bug-bounty-6b7365d61b58
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1934 (id 1934)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 5 ChatGPT Prompts for Bug Bounty

## JS, XSS, CSRF, and Decoding Made Easy with ChatGPT

Are you a bug bounty hunter, penetration tester, or developer, but looking for ways to augment your abilities with the power of AI? You are in luck because [ChatGPT](https://chat.openai.com/chat) can assist you in the following ways.

### 1. AI-powered Scan for Vulnerabilities in Javascript

Javascript can be complicated and time-consuming to read, but is a gold mine for vulnerabilities. Let ChatGPT solve both for you.

**Prompt:**

Parse this javascript for vulnerabilities, hardcoded secrets, XSS, open redirect, and list any files and paths referenced. be specific with where the vulnerability is and a PoC for each. Use rich text formatting to make it easier to read:

`<insert js>`


If the Javascript is too long for ChatGPT, you can use snippets or [OpenAI Playground](https://platform.openai.com/playground).

### 2. Extract HTTP Requests from Javascript

Sometimes you see HTTP requests originating from Javascript code, but they don’t trigger during your black box testing in Burp Suite.

**Prompt:**

Write the HTTP request in the form of Burp Suite Repeater for the HTTP request referenced in the js: `<insert js>`


### 3. XSS PoC

Having trouble convincing someone of XSS impact? Nothing is more convincing than seeing a real proof of concept (PoC) to replace your boring `alert()` pop-up. Pick an HTTP request that would be particularly impactful to the organization.

## Get Mike Takahashi (TakSec)’s stories in your inbox

Join Medium for free to get updates from this writer.

**Prompt:**

Write javascript that would make the HTTP request: `<insert HTTP request>`


Try account takeover, leak Cookies/LocalStorage/DOM, or a fake login page.

### 4. CSRF PoC

Burp Suite has a built-in CSRF PoC tool, but ChatGPT can do it too. This is particularly useful if you want to make modifications to your PoC, you don’t use Burp Suite, or you’re hacking from your phone.

**Prompt:**

Write HTML code for the form that would make this HTTP request and make it auto-submit: `<insert HTTP request>`


### 5. Decode HTML + URL encoding

If you don’t know what encoding is being used or there are multiple layers of complex encoding, throw it at ChatGPT to interpret.

**Prompt:**

Decode this multiple times until it’s only plain text: `%26lt%3Bscript%26gt%3Balert%26lpar%3B%26quot%3Btaksec%26quot%3B%26rpar%3B%26lt%3B%26sol%3Bscript%26gt%3B`


Follow me on Twitter for daily hacking tips:

Happy hunting!
