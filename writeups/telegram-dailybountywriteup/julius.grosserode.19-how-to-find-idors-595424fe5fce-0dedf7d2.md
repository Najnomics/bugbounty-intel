# How to find IDORs

- **Source URL:** https://medium.com/@julius.grosserode.19/how-to-find-idors-595424fe5fce?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250305220722/https://medium.com/@julius.grosserode.19/how-to-find-idors-595424fe5fce?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8971 (id 8971)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*This is part of my NahamSec bug bounty course series. Summary + Solutions for all Sections.*

IDOR is short for Insecure Direct Object Reference. **Its one of the most found bugs in bug bounty.**

In this vurnability you can read, change or delete information (often belonging to another user) on a website without permission.

This happens when user-supplied input points to an object (a piece of data) that he shouldnt be allowed to get but the webpage provides it anyway. This could include personal information about other users like passwords or phone numbers. Its also possible to modify or delte this data.

As an example lets say if you visit your profile page on a website you are logged into and your Browser automatically send a request to this url:

The response might look like this

```
{  
  "id": 167865,  
  "username": "nahamsec",  
  "address": "1234 another street"  
}  
```
Lets say you change the url in a way that you are surely not supposed to:

https://example.com/api/user/1/address


```
{  
  "id": 1,  
  "username": "admin",  
  "address": "1234 another street"  
}
```
Now we can understand the name of this Vurnability: The **Object** is this piece of data that gets returned. Its beeing **directly refrenced** by the id in the url. Furthermore its an **insecure refrence** because you can change the id and get results back for another User: **Insecure direct object refrence.**

The refrence dosent have to be in the URL, it could be in the request and if you change it with Caido or Burp you get the same result. You might also use a PUT method to overwrite data of other users.

Here are a few tipps by nahamsec how to approach search for IDORS:

1. Understand how the application works:
- How does it fetch data
- How does it create new data
- How does it delete or modify data
2. Look for any numerical IDs in the requests
3. Create two users and compare IDS and Objects the have.
4. Sometimes application use encryption to obfuscate information such as the userld (often base64)

If you find a ID but cant decode it easily you can try searching for leaks of userids. For example lets say you know your userid is *595424fe5fce* and you have no idea how to decrypt it. You go to another users profile page and look at the source of their profile picture:

`<img src="/assets/profile_picture/bfe5c6a8/avatar.png">`
The source of their profile\_picture includes their userid. You can steal it. The userid might also be leaked when you report the user.

Now some techinal details on how to find IDORS. When on the target page open the Network Tab of your DevTools. Filter for Fetch/XHR. Now you have a list of diffrent api you can check. Double click on them and mess with *id like* loking parameters.

## Request Methods

If you cant see any id’s in the URL you could check the request body.

```
POST /settings HTTP/1.1
Host: rjq4fnyp.eu2.ctfio.com
{
  "request-id":"KW34BPD1GP6G8WJC7Z0J",
  "user_id":4
}
```
IDORS are not limited to GET request. Also try POST, PUT and DELETE. Sometimes GET is not allowed but POST is. Other times you might be able to use DELETE to delete entries.

## Automation using Caido

You can do this using Burp suite too. I will only explain Caido here. First identify the endpoint and the id parameter. In my case it is:

Now intercept the request and send it to Automate (**^M**). Highlight the ID, in my case 80392 and click the plus (+) symbol. Set the payload type to numbers and also set start and end of the number range. Optionaly configure how fast the attack should be done. It might sometimes be wiser to have a few miliseconds of pause between requests so you dont get blocked by the WAF. Now press run and look for requests that have diffrent Status codes or Lengths. Verify if you found a valid ID by hand.

## Solutions

In OWASP what category does IDOR fall into? **Broken Access Control**

In the first lab, what is the username of user id 9? **ryana6**
