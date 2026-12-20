# Clickjacking

- **Source URL:** https://medium.com/@0xAbJr/clickjacking-everything-you-need-to-know-about-this-ui-based-threat-22a3ade82fba?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821185723/https://medium.com/@0xAbJr/clickjacking-everything-you-need-to-know-about-this-ui-based-threat-22a3ade82fba
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10356 (id 10356)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Clickjacking: Everything You Need to Know About This UI-Based Threat

# 🔹 Before We Talk About Clickjacking…

You should first understand two key concepts:

1. iframe
2. X-Frame-Options

— — — — -

# What is an iframe?

**An iframe is an HTML tag used to display one web page inside another.**

Example :

 `<iframe src="https://www.w3schools.com" title="W3Schools Free Online Web Tutorials"></iframe>` Use cases include :

- Embedding Google Maps in your website
- Displaying Facebook Like buttons

Let me show you how it works.


In the image above, I used simple HTML and CSS to embed a popular vulnerable site: [vulnweb.com](http://testphp.vulnweb.com/login.php)

```
<style>
   iframe {
       position:relative;
       width: 500px;
       height: 3000px;
       z-index: 2;
   }
</style>
<iframe src="http://testphp.vulnweb.com/login.php"></iframe>
```
Yes, it’s that easy.

— You can try it yourself. If you want to learn more about `iframe`, just search **"iframe w3shcool"** on Google

# **What is X-Frame-Options?**

It’s an **HTTP response header** that prevents your site from being embedded in an iframe on **other websites**.

- Its main purpose is to **prevent Clickjacking attacks**

**There are three values :**

1. `DENY`: Prevents the page from being displayed in any frame.
2. `SAMEORIGIN`: Allows the page to be framed only by the same domain.
3. `ALLOW-FROM uri`: Allows specific sites to frame the content. *(Deprecated /not supported in modern browsers)*

Yes, I know we spent time learning `iframe` and `X-Frame-Options`,

but trust me — **you needed to understand them first**


# Now Finally… Let’s Talk About Clickjacking

**— What is Clickjacking?**

Clickjacking is a **UI redressing vulnerability** where an attacker tricks the user into clicking on something different from what the user sees — to perform an unintended action.

- *For example :*

The user sees a fake button like “Win an iPhone!”

But when they click it, a **hidden command** is executed — like deleting their account or uploading a file.


# Why is Clickjacking Dangerous?

— Clickjacking can be used to:

- Change user account settings (email, password, etc.)
- Steal sensitive data
- Trick users into making unwanted actions

— And the worst part?

- It happens **without the user ever noticing.**

# How to Find Clickjacking Vulnerabilities

There are many ways, but let’s cover two methods:

🔹 **Method 1: Burp Suite**

1. Go to the **Proxy** tab and enable **Intercept**
2. Browse the target web app

3\. Select a request and right-click → choose 

`Do Intercept → Response to this request`

— This lets you inspect the **HTTP response headers**.

If you don’t see `X-Frame-Options` in the Response headers, then the page **might be vulnerable** to Clickjacking..

🔹 **Method 2: Firefox Extension — *Clickjacking Tester***
My favorite (and lazy) method!

- Use the **“**[**ClickJacking**](https://addons.mozilla.org/en-US/firefox/addon/click-jacking/)**” extension** by *Daoud Youssef* (available on Firefox).

Once installed:

- Nothing happens immediately
- But when you visit a vulnerable page, a **red bar appears** at the top.

✅ Red bar visible = **potential Clickjacking vulnerability**

❌ No red bar = likely safe

# Final Tip: Context Matters!

Not every red bar = vulnerability.

Focus only on **critical pages**, such as:

- Profile edit pages
- Change email / password forms
- Comment or action submission pages

— To confirm, try loading the page inside an `<iframe>`.

I**f the page appears and contains sensitive functions, then it’s a valid security vulnerability — and worth reporting.**


# Summary

- Understand `iframe` and `X-Frame-Options`
- Use tools like Burp Suite or browser extensions
- Always validate findings with sensitive pages
- Clickjacking is **easy to miss, but easy to test**
