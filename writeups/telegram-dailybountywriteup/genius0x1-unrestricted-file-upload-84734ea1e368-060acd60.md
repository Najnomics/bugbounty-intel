# Unrestricted file upload

- **Source URL:** https://medium.com/@genius0x1/unrestricted-file-upload-84734ea1e368?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230626230626/https://medium.com/@genius0x1/unrestricted-file-upload-84734ea1e368
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2999 (id 2999)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
hello hackers, this is my first write up ever and i hope it would be clearly.

First we want to know what is Unrestricted file upload.

File upload vulnerability is a major problem with web-based applications. In many web servers, this vulnerability depends entirely on purpose, that allows an attacker to upload a file with malicious code in it that can be executed on the server. An attacker might be able to put a phishing page into the website or deface the website.

An attacker may reveal internal information of web server to others and in some chances to sensitive data might be informal, by unauthorized people.

so lets begin

lets suppose that our target is example.com

this is booking site that allow users to book trips from city to another

i created an account and went to profile\_information page

[https://example.com/user/profile/general](https://example.com/user/profile/general)

first thing i noticed that user can upload his photo so i tried to upload my photo and every thing is ok.

So I tried to upload the php file includes phpinfo() function instead of the image and intercepted the request

the request Sent correctly and the file uploaded successfully

after that i went to https://example.com/user/profile/general once again and clicked view page source , so i can find where the file was uploaded

and i got this https://api.example.com/storage/1/user/0266f1dc8a113698e82d4d8d66c1f556d523f25d.php

The surprise was that the function worked successfully and information was displayed

it was a very easy vulnerability , thanks for your time
