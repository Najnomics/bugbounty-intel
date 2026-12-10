# Understanding Reflected XSS in JavaScript Template Literals | PortSwigger Lab

- **Source URL:** https://medium.com/@daboss7er/understanding-reflected-xss-in-javascript-template-literals-portswigger-lab-1fedbc090c44
- **Fetched from:** https://medium.com/feed/@daboss7er
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15042 (id 15042)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Reflected XSS into a JavaScript Template Literal EN

السلام عليكم ورحمة الله وبركاته

**A practical walkthrough of a PortSwigger Web Security Academy lab.**

### Introduction

Today’s lab is about a Reflected XSS vulnerability in the Search functionality.

Before solving the lab, let’s understand a concept in JavaScript called **Template Literals**, and how we can use them to execute JavaScript expressions.

### 1. What Are Template Literals?

As we know, in JavaScript, there are different ways to write a String. We can use either double quotes "" or single quotes ''.

But there’s another way, which is called **Template Literals**.

Template Literals have additional features compared to regular strings. For example, they allow us to write strings across multiple lines and embed JavaScript expressions inside them.

**Backticks ( ):** These are the characters we use to define a Template Literal.

Let’s look at an example:

var message = \`0 search results for 'payload'\`;

`document.getElementById('searchMessage').innerText = message;`
In the first line, we can see that the text is written using Template Literal syntax.

How did we know?

Notice that the text is surrounded by backticks instead of regular quotation marks:

\`text goes here\`

### 2. How Can We Embed JavaScript Expressions Inside a Template Literal?

So, how can we take advantage of this?

As mentioned earlier, Template Literals allow us to write regular text and embed JavaScript expressions inside the same string.

But how do we write the JavaScript expression?

We use a dollar sign $ followed by curly braces {}.

The syntax looks like this:

`` `${code} text` ``
Anything written inside ${} will be evaluated as a JavaScript Expression.

For example:

var name = "Newton";

``var message = `Hello ${name}`;``
console.log(message);

The output will be:

Hello Newton

### 3. Applying This to the XSS Vulnerability

Now that we understand how Template Literals work, let’s apply this concept to the lab.

The Payload we will use is:

`${alert(1)}`
Why does this work?

Because we don’t need to break out of the Template Literal itself. We can simply use ${} to insert a JavaScript Expression that will be evaluated when the Template Literal is processed.

Let’s look at how the Payload fits into the original code:

``var message = `0 search results for '${alert(1)}'`;``
As we can see, the injected expression is placed directly inside the Template Literal.

When JavaScript evaluates the Template Literal, it executes alert(1).

This happens even though the application escapes other characters, such as angle brackets, single quotes, double quotes, backslashes, and backticks.

The important point is that we don’t need those characters to execute our expression.

And that’s how we solve the lab!

### Conclusion

In this lab, we learned how JavaScript Template Literals work and how expressions inside ${} are evaluated.

We also learned that when user-controlled input is reflected inside a Template Literal, it can lead to Reflected XSS if the application does not safely handle the interpolation syntax.

**The important thing is to understand why the Payload works instead of just memorizing it.**

### References

- [PortSwigger — Reflected XSS into a Template Literal Lab](https://portswigger.net/web-security/cross-site-scripting/contexts/lab-javascript-template-literal-angle-brackets-single-double-quotes-backslash-backticks-escaped)
- [PortSwigger — Cross-Site Scripting Contexts](https://portswigger.net/web-security/cross-site-scripting/contexts)
- [MDN — Template Literals](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Template_literals)

Edited by AI
