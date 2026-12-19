# How to write a Nuclei Template

- **Source URL:** https://medium.com/@kankojoseph/how-to-write-a-nuclei-template-8208645c8fc3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143655/https://medium.com/@kankojoseph/how-to-write-a-nuclei-template-8208645c8fc3
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11377 (id 11377)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How to write a Nuclei Template

Today, we’re diving into one of the most powerful tools in the **bug bounty** and **offensive cybersecurity** world — **Nuclei**.

If you’ve ever explored vulnerability scanning or automation, you’ve likely heard of Nuclei, developed by **ProjectDiscovery**. It’s an incredibly fast and flexible vulnerability scanner that allows security researchers and ethical hackers to automate checks across large scopes.

But here’s where things get even more interesting: beyond simply *using* Nuclei, learning how to **write your own templates** gives you an edge. It lets you **create custom vulnerability detections**, **tailor scans to specific targets**, and **automate your unique security discoveries** like a professional penetration tester.

In this blog, we’ll walk step by step through **how to write a Nuclei template**, understand its structure, and follow best practices for effective use.

## What is a Nuclei Template?

A **Nuclei template** is a simple **YAML file** (`.yaml` or `.yml`) that describes **how to detect a specific vulnerability**.

In essence, it tells Nuclei:

- What request to send
- What response to expect
- And how to determine if a vulnerability exists

Each template contains:

- **Metadata** (template information)
- One or more **requests** (HTTP, TCP, DNS, SSL, etc.)
- **Matchers** that define what patterns or responses indicate a vulnerability

## Basic Structure of a Nuclei Template

Here’s an example of a simple template that detects an exposed `.git` directory:

```
id: exposed-git
info:
  name: Exposed .git Directory
  author: joseph
  severity: medium
  description: Detects exposed .git directories which may contain sensitive information
  tags: git,exposure
requests:
  - method: GET
    path:
      - "{{BaseURL}}/.git/HEAD"
    matchers:
      - type: word
        words:
          - "ref: refs/heads"
```
**Explanation line by line:**

- **id** → A unique identifier for your template
- **info** → Contains metadata such as name, author, severity, and description
- **requests** → Defines the request(s) Nuclei will make
- **method** → The HTTP method used (GET, POST, etc.)
- **path** → The URL path to test (`{{BaseURL}}` is automatically replaced by the target’s URL)
- **matchers** → Conditions used to verify if the vulnerability exists (e.g., response text, status code, regex)

## Understanding Matchers

**Matchers** define the logic that determines whether a vulnerability is found based on the response.

Common matcher types include:

- **word** → Looks for specific keywords in the response
- **regex** → Uses regular expressions for pattern matching
- **status** → Checks for specific HTTP status codes (e.g., 200, 403)
- **dsl** → Allows more advanced expressions (e.g., content length, headers, body conditions)

Example:

```
matchers:
  - type: status
    status:
      - 200
  - type: word
    words:
      - "Welcome"
```
This means the detection is successful if the page returns a **200 OK** and contains the word **“Welcome.”**

## Variables and Placeholders

Nuclei includes built-in variables such as:

- `{{BaseURL}}` → The full target URL
- `{{Hostname}}` → The target’s hostname
- `{{RootURL}}` → The domain root

You can also create **custom variables** for dynamic requests or more complex templates.

## Testing and Validating Your Template

Once your template is ready, save it in:

`~/.local/nuclei-templates/`
Then, test it using:

`nuclei -t ~/path/to/template.yaml -u https://target.com`
This command allows you to verify that your template works correctly before deploying it across larger scans or sharing it publicly.

## Best Practices for Writing Templates

✅ Use **clear and unique IDs**

✅ Always include a **meaningful description** and **tags**

✅ Test on **non-production environments**

✅ Avoid **destructive requests** (like DELETE or PUT)

✅ Contribute to the **ProjectDiscovery community** with your well-crafted templates

## Conclusion

Writing your own Nuclei templates is like crafting your **personal vulnerability scanner**.

At first, it may look technical, but once you understand the structure, it becomes an incredibly **powerful and reusable skill**.

By mastering Nuclei template creation, you can:

- Identify vulnerabilities specific to your targets
- Save time during pentests
- And most importantly, **contribute to a safer, more proactive cybersecurity ecosystem**

So next time you use Nuclei, don’t just rely on existing templates — **create your own and automate your discoveries like a pro!**
