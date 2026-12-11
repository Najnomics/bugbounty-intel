# Oops, your target has csrf protection….

- **Source URL:** https://medium.com/@spettyial/oops-this-target-has-csrf-protection-b48db18b99aa?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126181940/https://medium.com/@spettyial/oops-this-target-has-csrf-protection-b48db18b99aa
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3950 (id 3950)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Csrf with content type change.

Hi guys, i hope your well. Today i will tell you how i made 400 dollars with csrf. This writing will be a little long because it will contain both technical information and help you understand what emotional state I am in when searching for vulnerabilities. I think this will be a good writing for beginners. Those who only want technical information can skip to the steps to reproduce section.

## What is CSRF?

Cross-site request forgery (also known as CSRF) is a web security vulnerability that allows an attacker to induce users to perform actions that they do not intend to perform. It allows an attacker to partly circumvent the same origin policy, which is designed to prevent different websites from interfering with each other. In short, you prepared an html file or a link to use the csrf vulnerability. When you have the victim open this link, you can perform some actions on the victim’s account on the vulnerable website.


**Let’s Begin.**

First of all, I call our website vulnerable.com. The vulnerable.com website has two versions. One is used by everyone and the other is the beta version that has just become available to everyone. I first started looking for vulnerabilities in the normal version and found an email verification bypass vulnerability, but unfortunately they did not consider it valid :(

I started examining the beta version. I didn’t pay much attention to the beta version because I thought it was just for looks. I guessed that the software side is the same as the normal version, because if you already have software that works well in the normal version, why would you change it?

Because I was bored and the beta version had a dark theme, I continued to look for vulnerabilities in the beta version (It was a bit of luck that I found the csrf vulnerability in the beta version :) ).

I went to my profile section, changed my user information and caught the request, but the content type of the normal version and the path where I changed my user information are completely different. I compared it with the normal version to understand exactly what was different.

I don’t know if you noticed, but the “csrfmiddlewaretoken” parameter is missing in the beta version but there is still csrftoken parameter. I saved a blog called Ways to bypass the csrf token, I immediately read it and started trying it. *“https://cysky0x1.medium.com/my-methodology-to-bypass-csrf-token-with-5-methods-d4a334a6c08a”*

After a few tries, I realized that this token is not valid. I completely removed the csrftoken parameter and my transaction was still processing. I opened the csrf poc generator plugin from burp. I got an error like this: “*Warning: The CSRF form uses a different encoding type than the original request, and so the application may not process the request in the way required. Further, the CSRF form uses plain text encoding, and the request body cannot be exactly reproduced because it does not contain the = character. Try modifying the original request so that the body contains the = character.”* I ignored the error and prepared csrf poc, but as you can imagine, it did not work. I didn’t know much about csrf. I started looking for why it wasn’t happening and the reason for the error message I was getting. Apparently csrf did not work because the content type was json. I learned how to change the content type (I can’t write all the technical information here, it would be too long, and it’s memorable when you research it yourself).

I changed the content type to “application/x-www-form-urlencoded” in the beta version, arranged the parameters accordingly and prepared the csrf poc. I tried it and it worked. I made my first successful csrf.

I hope you liked my writing. I tried to explain that I encountered a few problems while finding the csrf vulnerability and what I did to solve them. I hope it will be useful for you. I am not very experienced in bug bounty. If I have given wrong information, I would appreciate it if you could write it in the comments section.

*Steps To Reproduce:*

1- Enter the attacker account, edit the user profile as you wish and capture the request with the help of burp.

2- Csrf cannot be applied because the content type is “application/json”. For this reason change the content type to “application/x-www-form-urlencoded” and edit the parameters. Click on generate csrf poc under the engagement tools heading.

3- Click test in browser and copy the link.

4- Log in to your other account and paste the link to the url. Click submit request. Afterwards, you can see the changes in the account.
