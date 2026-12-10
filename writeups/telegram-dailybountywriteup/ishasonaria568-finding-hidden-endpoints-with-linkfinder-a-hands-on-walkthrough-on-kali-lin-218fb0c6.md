# Finding Hidden Endpoints with LinkFinder

- **Source URL:** https://medium.com/@ishasonaria568/finding-hidden-endpoints-with-linkfinder-a-hands-on-walkthrough-on-kali-linux-fc0864c21470?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@ishasonaria568
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15023 (id 15023)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*How a small Python tool turns messy JavaScript into a clean map of links and endpoints*

When people think of hacking a website, they usually imagine complex exploits. In reality, most security testing starts with something much simpler: **looking carefully at what the website already tells you.** Every web page sends JavaScript to your browser, and that JavaScript often contains more information than the developers realise.

In this post I will show you a tool called **LinkFinder** that automatically digs through that JavaScript and pulls out links and endpoints. I tried it myself on Kali Linux, and I will walk you through exactly what I did, step by step.

### Why JavaScript Is a Goldmine

Modern websites are built with frameworks like React, Angular and Vue. The browser has to download the code to run the site, which means everything inside it is public. Inside those scripts you can often find:

- API endpoints the app talks to
- Paths to pages that are not linked anywhere in the menu
- Old or forgotten routes, such as test or admin pages
- Third-party services and content servers
- Sometimes, accidentally, secrets like tokens

The problem is that production JavaScript is **minified**: all spaces and line breaks are removed, so a file can be one gigantic line of unreadable text. Searching it by hand is painful.

### What Is LinkFinder?

LinkFinder is a free, open-source Python tool created by Gerben Javado. It does three things:

1. Downloads a page or script (or reads a local file)
2. Beautifies the code so it is easier to parse
3. Runs a powerful regular expression over it to extract anything that looks like a link or endpoint

The results can be printed in the terminal or saved as a neat HTML report. This makes it very popular with bug bounty hunters and penetration testers during the **reconnaissance** phase.

### My Setup

- **OS:** Kali Purpule
- **Python:** 3.14
- **Tool:** LinkFinder 1.0
- **Dependencies:** jsbeautifier and editorconfig

### Step 1: Clone the Repository

First I downloaded the tool from GitHub:

git clone [https://github.com/GerbenJavado/LinkFinder.git](https://github.com/GerbenJavado/LinkFinder.git)

After it finished, I moved into the folder with cd LinkFinder and listed the files. Inside you will see linkfinder.py (the main script), setup.py, requirements.txt, template.html (used for the report), and a few others.

### Step 2: Install It

Next I installed the tool:

python setup.py install

You will see a lot of yellow and green text warning that setup.py install and easy\_install are deprecated. Do not panic. These are only warnings, not errors. The Python world has moved towards pip and newer build tools, but LinkFinder still uses the older method, and it works fine. The installer automatically fetched the dependencies **jsbeautifier 2.0.3** and **editorconfig 0.17.1** and finished with a confirmation message.

### Step 3: Check That It Works

I ran the script with no arguments to see the help:

python linkfinder.py

It answered with an error saying that -i/--input is required. That is exactly what we want to see, because it proves the tool runs and tells us the only mandatory option is the input.

Here is a quick cheat sheet of the options:

-i = Input: a URL, file or folder (required)

-o = Output: an HTML file name, or cli to print in the terminal

-d = Domain mode: analyse every JavaScript file found on the page

-r = Filter results with your own regex

-c = Add cookies for pages behind a login

-b = Input is a Burp Suite file

-t = Request timeout in seconds

### Step 4: Run It on a Target

Now the fun part. I pointed it at a public website and asked for an HTML report:

python linkfinder.py -i https://google.com -o google.html

Nothing appeared in the terminal, which looked strange at first. But that is simply because I asked for the output to go into a file called google.html.

### Step 5: Read the Report

I opened the report in Firefox using the path file:///home/kali/LinkFinder/google.html. The page lists every discovered link as a heading, followed by a grey box showing the line of code where it was found, with the match **highlighted in yellow**.

Here is what it found on the page:

- **A schema.org URL.** This is only a structured data reference, so it is a harmless false positive.
- **An image path** for the branding logo, a normal static resource.
- **A Google user content link** for a default profile avatar.
- **A hashed JavaScript file name** and **long gstatic.com script and style sheet URLs.** These point to the bundles that the page loads, and they are the kind of files you would analyse next.

The highlighted context is the best part of the report. It helps you decide quickly whether a result is a real endpoint or just noise.

### What I Learned

- **Not every result matters.** Raw output always needs human judgement. Many finds are images, libraries or documentation links.
- **Domain mode is more powerful.** I ran the basic scan on the main page only. Adding -d makes LinkFinder follow all the script files, which usually reveals far more endpoints.
- **It only finds, it does not exploit.** LinkFinder simply reads public code. What you do with the information afterwards is where the responsibility lies.
- **Static matching has limits.** If a developer builds a URL by joining strings at runtime, the regex may miss it.

### A Note for Developers

If you build websites, the lesson is clear: **assume anything in your JavaScript will be found.** Never put API keys or passwords in client-side code, make sure every endpoint checks authentication and authorisation on the server, and remove test and debug routes before going live. Hiding a URL is not security.

### A Note on Ethics

Only use tools like this on websites you own or have written permission to test, such as those in a bug bounty programme. I used a public page purely for an educational demonstration. Unauthorised testing can break terms of service and the law, so stay on the right side of it.

### Final Thoughts

LinkFinder is simple, fast and surprisingly powerful. In just a few commands, it turns an unreadable wall of JavaScript into a clear list of places worth investigating. If you are starting out in cybersecurity or bug bounty hunting, it is a great tool to add to your reconnaissance toolkit.

If you found this useful, give it a clap and follow me for more hands-on security walkthroughs. Questions or suggestions? Drop them in the comments.

© 2026 IshaSonaria. All rights reserved. The text and screenshots in this article are my original work. Please do not copy or republish them without my written permission. LinkFinder is created by Gerben Javado and remains the property of its author under its own licence.
