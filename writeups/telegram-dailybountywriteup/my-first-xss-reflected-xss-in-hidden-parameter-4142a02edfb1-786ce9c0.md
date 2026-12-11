# My first XSS

- **Source URL:** https://anonysm.medium.com/my-first-xss-reflected-xss-in-hidden-parameter-4142a02edfb1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250512095450/https://anonysm.medium.com/my-first-xss-reflected-xss-in-hidden-parameter-4142a02edfb1
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7031 (id 7031)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My first XSS: Reflected XSS in hidden parameter

Hi, welcome back to another blog. In this blog, we're going to know how I found my first XSS in the Public Bugcrowd program. So, before starting, if you haven’t followed our medium account, do follow, guys. So without wasting time let's get into the story of the XSS.

# **The Early Days**

During this XSS finding phase, I had a little bit of knowledge about bug bounty. I have 1+ months of bug bounty knowledge. In starting as we know everybody will start with HTML, and XSS in the beginning stage of bug bounty learning.

I started testing HTML and XSS vulnerabilities in every bug bounty program. Because I think those are the only vulnerabilities that exist in the bug bounty world. Think about my mindset and knowledge that I have in that phase. Lol!

Generally in starting stage, we can’t understand which one is a vulnerability, how the vulnerability makes an impact and we don’t know if this is the vulnerability or not. But in HTML and XSS we can easily find out if the code is rendered the output becomes like HTML or popup a box or something like this then yeah! this is the vulnerability. Now we can report it to the program.

That’s why many newbies start their bug bounty journey with HTML and XSS-related vulnerabilities.

# Discovering Hidden Parameters

I gathered every input box and filled all the inputs with HTML and XSS payloads. none of them worked. After I researched more about XSS vulnerabilities, I learned that we can also find XSS in URL parameters. At this phase, I don’t even know the difference between GET and POST parameters.

Then I started gathering URL parameters by using paramspider. none of them vulnerable to the XSS. After Medium suggested a blog which was about XSS. I read the blog about XSS in hidden parameters. When I read the blog, I learned about hidden parameters that can be viewed by source code.

Arjun tool also doing this same. The tool also reviews the source code sees which input tag was hidden and gives it as an output. At the time Arjun is not popular. So I don’t know about the Arjun tool.

# **The First Success: Triggering My First XSS**

I viewed the source code of my target program 1Shoppingcart in Bugcrowd. I got three hidden parameters. two parameter are already have values with filters. like…

`<input type="hidden" name="XXX" id="XXX" value="XXXX" />`
But the one parameter has no value in the source code.

`<input type="hidden" name="XXX" id="XXX" value="" />`
So I copied the input parameter name and entered it in the URL path like

Now view the source code. Yeah! muthu was reflected in the source code. Now I entered muthu’”>\< in the URL parameter. double quotes “and angle brackets are sanitized by filters. But single quotes were reflected.

In this phase, I don’t know about modifying payloads depending on source code and reflecting areas. I just copied a bunch of XSS payload triggering **with single quotes ‘** from GitHub. Started brute forcing by using Burp Suite. I just randomly opened the responses and the 5th payload triggered an XSS popup.

XSS payload: ‘;a=prompt,a(document.domain)//


This is the first valid bug I found without even knowledge about XSS. But I did it. Finally, I going to report the XSS bug to the program. So I took a screenshot and attached it. But they need POC as a video. At this point, I can’t even record my screen. because I have 1 GB RAM 8-year-old laptop. So I just entered the URL in my phone and recorded the screen for the POC video.

Here is the POC video:

Unfortunately, after 2 days, the XSS issue got duplicated. I felt very sad. But fortunately, I found a valid bug. Thats fine.

That’s all in this blog. Thanks for reading. So what’s your first valid bug? comment below. TaTa…
