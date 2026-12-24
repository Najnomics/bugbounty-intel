# Resource Exhaustion

- **Source URL:** https://medium.com/@tusharpuri6/unleashing-the-chaos-my-dive-into-denial-of-service-dos-attacks-1ad06478b89a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501121453/https://medium.com/@tusharpuri6/unleashing-the-chaos-my-dive-into-denial-of-service-dos-attacks-1ad06478b89a
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7469 (id 7469)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Resource Exhaustion: Leveraging Denial-of-Service Attacks for Maximum Impact

During a recent penetration testing exercise, I was tasked with testing an internal educational platform for potential vulnerabilities, particularly those that could lead to Denial-of-Service (DoS) attacks. As the platform was used by employees to complete mandatory courses and explore additional learning opportunities, ensuring the platform’s stability was critical for the organization’s operations.

One might expect to rely on classic DoS tools like **Slowloris** to disrupt the platform, but I suspected there were deeper, more creative ways to exploit this system. Little did I know, I would uncover multiple avenues to not only degrade performance but completely paralyze the system.

# Digging Deep: The Application’s Basic Layout

After logging in and exploring the platform, I found typical features: course enrollment, certificate downloads, and a profile section where users could upload certifications. Nothing out of the ordinary, but I had a gut feeling the platform had hidden cracks waiting to be exploited.

I began probing the file upload functionality in the profile section. Uploading certificates seemed innocent enough. But my intuition told me that if something as mundane as file uploads lacked proper rate limits, I could flood the server with requests, potentially exhausting its resources.

I ran some tests, but at this point, nothing definitive. So, I dove deeper into the structure of the web app using **Dirsearch**, and that’s when things started getting interesting.

# Uncovering Hidden Features: The /blog Directory

Dirsearch flagged an unexpected directory: `/blog`. Now, this caught my attention. There was no blog section in the visible UI of the application. A forgotten directory perhaps?

Curiosity led me to navigate to this hidden subdirectory, and lo and behold, there was a full **blog UI**. It even allowed users to upload text and images. It seemed this feature was still functional despite being buried from regular users. I uploaded a test image with some text — it worked.

This was my first real hint of vulnerability. With automation tools, I could potentially flood the blog with endless posts. I set up Caido, routed my traffic through it, and fired off 10 simultaneous blog posts. The server didn’t blink — 10 identical blog posts were successfully posted. This was a promising lead, indicating that the server had no rate limits to prevent automated abuse. I knew this was just the beginning.

# The /error Directory: Feedback Submission Gone Rogue

While combing through **Dirsearch** results, another directory stood out: `/error`. I visited it to find a **feedback submission form**—another potential entry point. Users could submit text feedback, which the server processed and thanked them with a persistent banner message: “Thanks for your feedback.”

I wondered — what’s the limit on the text submission here? To my surprise, the system accepted absurdly long inputs, even over 200,000 words! No restrictions, no throttling.

I crafted a quick script and sent 10 automated requests to the feedback endpoint. Not only did the server accept all of them, but multiple persistent “Thanks for your feedback” banners started stacking on top of the website’s interface, messing with the layout and pushing everything down. This feedback form was wide open for abuse, and the potential for resource exhaustion was obvious.

# Calendar Events: Another Goldmine

I moved on to explore another feature — **the calendar**, where employees could schedule events. This seemed fairly straightforward, but what piqued my interest was the option to create events for multiple dates. I wondered if there was a limit to the number of events one could create.

After experimenting with manual event creation, I intercepted the HTTP request to see if I could modify it. Sure enough, simply changing a single parameter allowed me to create identical events across multiple dates. So, I fired up Caido again and sent 10 simultaneous event creation requests.

The server accepted them all. Ten calendar events were created instantly without any rate limiting or other protections. Imagine what would happen if I ramped this up. Thousands of events could be generated within seconds, and I had just found another weak point to exploit.

# Comment Section: A Backdoor to Flood the Server

While reviewing the blog functionality I’d uncovered earlier, I noticed a **comment section**. Users could leave comments under blog posts, which would be visible to others. Once again, I tested the feature by intercepting the HTTP request and automating the process.

The results were predictable: I was able to submit dozens of comments in rapid succession with no resistance from the server. It happily processed and stored them all, oblivious to the potential for abuse. I added this to my list of attack vectors.

# Evidence Uploads: More Opportunities for Exploitation

Finally, I turned my attention back to the profile section, where users could **upload certifications** as proof of course completion. There was no visible file size restriction, and after some testing, I realized there was no rate limiting either.

I automated the upload process and, just as expected, the server accepted multiple certificate uploads without a hitch. This endpoint could be exploited to continually upload large files, overwhelming the server’s storage resources.

# The Chain Reaction: Coordinated Attack

Now that I had a collection of vulnerable endpoints, it was time to see what would happen when **they were all exploited simultaneously**. Each of these flaws — blog submission, feedback submission, calendar events, comments, and evidence uploads — had the potential to cripple the server on its own. But chained together, the damage would be devastating.

- **Blog Flooding**: I intercepted the blog submission request, automated it, and posted **5,000 identical blog posts**, complete with images, in less than a minute.
- **Feedback Overload**: Over **19,000 feedback submissions**, each containing 134,000 words, were posted in the first minute. The server struggled to process this flood of data.
- **Calendar Event Bombardment**: I created **5,000 calendar events** for the same date within 30 seconds, then followed it up with another 5,000 for subsequent dates. The server accepted them all.
- **Comment Storm**: Over **5,000 comments** were posted under a single blog post within a minute, all successfully processed and stored by the server.
- **Evidence Uploads**: I uploaded 5**,000 certificate files** within a minute. Each file was processed and accepted without triggering any alarms.

# The Fallout: A Complete Denial of Service

As expected, the system couldn’t handle the flood. The server began to slow down and eventually became **unresponsive**. Legitimate users were unable to log in, submit feedback, or even view the calendar. The feedback submission form, intended for something as harmless as user input, had brought the system to its knees.

Each of these vulnerabilities, when exploited together, created a **chain reaction that led to a complete denial of service**. No single endpoint had proper protections — no rate limiting, no throttling, and no restrictions on input sizes. The lack of basic security measures allowed me to turn the system’s functionalities against itself.

# Lessons Learned: The Importance of Rate Limiting and Proper Input Validation

This experience highlighted the critical importance of implementing robust security controls, particularly **rate limiting and input validation**. The absence of these safeguards allowed me to exploit otherwise benign features like blog posts, feedback forms, and calendar events to launch a DoS attack.

Security teams must recognize that every endpoint is a potential attack vector. Even seemingly innocuous features like feedback submission or event creation can become tools for exploitation if they’re not properly secured.

Ultimately, this penetration test served as a stark reminder of how overlooked vulnerabilities can be chained together to devastating effect. Organizations must take a holistic approach to security, ensuring that every part of their application is fortified against exploitation.

In the world of penetration testing, no stone should be left unturned. What may seem like an ordinary feature could be the key to bringing down an entire system.

Thank you for your attention. I look forward to sharing more insights in future articles!
