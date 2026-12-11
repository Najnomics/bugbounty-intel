# 🐛 Bug Bounty Writeup

- **Source URL:** https://medium.com/@affanhaxor/get-ahead-picoctf-write-up-finding-a-flag-in-http-response-headers-e0140fbf8900
- **Fetched from:** https://web.archive.org/web/20260911063755/https://medium.com/@affanhaxor/get-ahead-picoctf-write-up-finding-a-flag-in-http-response-headers-e0140fbf8900
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14907 (id 14907)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# GET aHEAD — picoCTF Write-up | Finding a Flag in HTTP Response Headers

## Introduction

While practicing web exploitation challenges on picoCTF / CyLab Academy, I came across a simple but useful challenge called GET aHEAD.

This challenge focuses on HTTP request methods and teaches an important lesson: interesting information is not always present in the webpage body. Sometimes, we also need to inspect the HTTP response headers.

The challenge title itself gives a clever hint — GET aHEAD — pointing toward the `GET` and `HEAD` HTTP methods. ([an's security blog](https://panman4040.github.io/training/picoctf/web_exploitation/get-ahead/?utm_source=chatgpt.com))

**Challenge:** GET aHEAD

**Category:** Web Exploitation

**Platform:** picoCTF / CyLab Academy

**Main Concept:** HTTP Methods, HEAD Request, Response Headers, Burp Suite

## Exploring the Application

After launching the challenge, I found a very simple webpage with two options:

Clicking the buttons changed the background color of the page.

At first, there wasn’t much to interact with. So instead of focusing only on what was displayed in the browser, I decided to inspect the HTTP traffic using Burp Suite.

## Capturing the Request

I intercepted the request and sent it to Burp Repeater so I could inspect and modify it easily.

The normal request looked similar to:

The server returned a normal `200 OK` response containing the HTML for the page.

Nothing particularly interesting appeared in the response body.

This made me think about the challenge name again:

GET aHEAD

The word HEAD looked intentional.

## Understanding the HEAD Method

`HEAD` is a standard HTTP request method.

A normal `GET` request asks the server for the resource and its response body:

`GET → Headers + Response Body`

A `HEAD` request is similar, except the server returns the headers without the representation body:

`HEAD → Headers Only`

This makes `HEAD` useful for checking metadata about a resource without downloading its full contents. ([Wikipedia](https://en.wikipedia.org/wiki/HTTP?utm_source=chatgpt.com))

Since this was a CTF challenge and the title specifically emphasized **HEAD**, I decided to test it.

## Changing GET to HEAD

Inside Burp Repeater, I changed:

`GET /index.php? HTTP/1.1`

to:

`HEAD /index.php? HTTP/1.1`

Then I sent the modified request.

The server returned `200 OK`, but this time I focused entirely on the response headers.

And there it was.

A custom HTTP response header named:

`flag:`

contained the picoCTF flag.

Challenge solved! 🚩

This is the intended concept of GET aHEAD: changing the request method to `HEAD` exposes the flag through an HTTP response header. ([Medium](/%40hasnain_abid/get-ahead-picoctf-web-exploitation-writeup-9e9cf918c4cc?utm_source=chatgpt.com))

## Understanding What Happened

The complete process was:

`Open Challenge → Inspect Application → Capture Request in Burp → Send to Repeater → Notice GET Method → Think About "GET aHEAD" → Change GET to HEAD → Send Request → Inspect Response Headers → Find Flag 🚩`

The challenge was simple, but it demonstrated something important:

*An HTTP response contains more than just the webpage you see in the browser.*


Headers can contain useful metadata and, when an application is misconfigured, potentially sensitive information.

## GET vs HEAD

The main difference can be understood simply:

**GET**

`Request Resource → Server Returns Headers + Content`

**HEAD**

`Request Resource → Server Returns Headers Without the Content Body`

For example, a HEAD response might contain:

`HTTP/1.1 200 OK`

`Server: Apache`

`Content-Type: text/html`

`Content-Length: ...`

`Custom-Header: ...`

In this challenge, one of those custom headers contained the flag.

## What I Learned

This challenge helped me understand:

- The difference between `GET` and `HEAD`.
- How HTTP request methods affect server responses.
- How to modify an HTTP method using Burp Repeater.
- Why HTTP response headers are worth inspecting.
- How challenge names and hints can reveal the intended technique.
- Why sensitive information should never be exposed through custom response headers.

The most interesting part was how the challenge name itself contained the clue. Instead of trying complicated attacks, understanding GET aHEAD → GET + HEAD led directly to the solution.

## Conclusion

GET aHEAD was a short but informative picoCTF web exploitation challenge.

I started with the normal Red/Blue webpage, captured its request using Burp Suite, and inspected the server response. After noticing the clue in the challenge title, I changed the HTTP request method from `GET` to `HEAD`.

The server then returned the flag directly inside an HTTP response header.

The main takeaway is:

*Don’t inspect only what a webpage displays. Understand the underlying HTTP communication as well.*


## Connect With Me

**LinkedIn:** [https://www.linkedin.com/in/affanhaxor](https://www.linkedin.com/in/affanhaxor)

**Instagram:** [https://instagram.com/affan\_haxor](https://instagram.com/affan_haxor)

*Follow me for more CTF write-ups, web security labs, and AppSec content.*
