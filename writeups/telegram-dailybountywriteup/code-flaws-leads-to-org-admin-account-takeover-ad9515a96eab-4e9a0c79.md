# Code flaws leads to Org/Admin Account Takeover

- **Source URL:** https://mr23r0.medium.com/code-flaws-leads-to-org-admin-account-takeover-ad9515a96eab?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142420/https://mr23r0.medium.com/code-flaws-leads-to-org-admin-account-takeover-ad9515a96eab
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/464 (id 464)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Code flaws leads to Org/Admin Account Takeover

Hello Everyone, I’m Saransh Saraf and I’m back with another unique account takeover idea, so let’s just dive into it :)

Let’s Start with the Application Design :

The Application was only allowing one Admin/Manager per one organization, but other viewers has to login in order to view the content. Note: After creating an account user cannot change the organization\_name.

**Design Flaw/ Insecure Design** : While creating an account I saw a very weird parameter in the **POST** request

POST /some\_ajax/create\_event\_flow HTTP/1.1

Host: portal.example.com

Connection: close

Content-Length: 663

sec-ch-ua: "Google Chrome";v="105", "Not)A;Brand";v="8", "Chromium";v="105"

Accept: application/json, text/javascript, \*/\*; q=0.01

Content-Type: application/json; charset=UTF-8

X-Requested-With: XMLHttpRequest

sec-ch-ua-mobile: ?0

User-Agent: Mozilla/5.0 (X11; Linux x86\_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/105.0.0.0 Safari/537.36

sec-ch-ua-platform: "Linux"

Origin:[https://](https://portal.eventus.io)[portal.example.com](https://portal.example.com/create_event_flow)

Sec-Fetch-Site: same-origin

Sec-Fetch-Mode: cors

Se;c-Fetch-Dest: empty

Referer:[https://portal.example.com/create\_event\_flow](https://portal.example.com/create_event_flow)

Accept-Encoding: gzip, deflate

Accept-Language: en-GB,en-US;q=0.9,en;q=0.8

Cookie:{"methodName":"onboard","params":{"some\_params":{"some\_name":"Account takeover","some\_modules":\[1\]},"user\_params":{"name":"User\_name","email":"admin@mr23r0.rocks","password":"Password\_Secret"},"community\_params":{"name":"Organization\_name","slug":"testthing-for-ato",**"c\_id":683**,"client\_time\_zone":"Asia/Calcutta"}}}

“c\_id” noticed it? I hope so, let’s see what is happening in the backend

While trying to register, the application creates a entry with the email address and creates a row in the organization table (if it’s SQL)

Then our current request goes into the users table and makes a user with a predefined organization

`INSERT INTO users (username, password, organization) VALUES ("Jack","123", "organization_name") WHERE c_id='683';`
So I changed the “c\_id” with the victim’s “c\_id” and as expected it took me to the victim’s organization.

Note : The Application doesn’t supports multiple Admin/Manager in one organization.


So we got our first bug ;) Design flow but we can also call it “Horizontal privilege escalation”

Horizontal privilege escalation is **when a user gains the access rights of another user who has the same access level as he or she does**.


See when I do testing, primarily what I want to achieve is an Account takeover and testing is like a video game for me completing every level one by one… so I started looking for more vulnerabilities :)

And after 15 minutes of search I got it, found a stored cross site scripting on the “Organization\_name” now the problem is how can I change the victim’s “Organization\_name”

I tried to replicate the create an account request and BOOM!! we can send a POST request to “/some\_ajax/create\_event\_flow” no authentication required and also if we put cross site scripting payload in “Organization\_name” and change our “c\_id” with the victim’s “c\_id”, the victim’s “Organization\_name” gets changed ;)

We got the victim’s active cookies — but no-one will accept account takeover with active cookies -\_-

So I simply checked for “Session Fixation / No logout” and I got lucky the application was vulnerable :)

Last two vulnerability, the application was taking current password in order to change password but “the fun part :)” after intercepting the request I found that they’re not sending or checking the current password ;) and there wasn’t any authentication on change email operation….

Quick wrap up :

Create an account --> change the "c\_id" and add the blind xss payload in the "organization\_name"copy the victim's cookies Login as the victim by using the cookieschange the password by using:

i. Change Password

ii. Change Email --> Recover password

So we’re back on the title question “What was that? Organization takeover or Admin Account takeover” either way the bug is triaged :)

I hope you’ve learned something new from this, see at bsidesahemdabad me and got a chance to share ideas with and as summary we can say it’s all about understanding the backend logic and details.

If you like this please don’t forget to give this article a clap and connect with me on twitter and linkedin. if you want to dicuss an idea feel free to create a thread and mention me ;)
