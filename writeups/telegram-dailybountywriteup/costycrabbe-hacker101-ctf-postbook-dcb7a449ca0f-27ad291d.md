# Hacker101 CTF — Postbook

- **Source URL:** https://medium.com/@costycrabbe/hacker101-ctf-postbook-dcb7a449ca0f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260227114912/https://medium.com/@costycrabbe/hacker101-ctf-postbook-dcb7a449ca0f?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/12781 (id 12781)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Hacker101 CTF — Postbook

Interactive walkthrough of the Postbook challenge from Hacker101 CTF to capture all 7 flags 

I will guide you step-by-step through the process of uncovering each flag.

Firstly, create an account on the web application since you are a new user

Now let’s explore how the web application works.

Welcome to the home page. This page has 5 features;

1. Home ( is the main page of the website )
2. Write a new post
3. My Profile
4. Settings
5. Sign-Out
6. Create Post

Now lets find our flags, starting with Flag 0; this deals with user credentials

**Flag 0**

Find other user credentials and log in with it.

Now we have a hint, the website informs us about users so our first credential will be **USER**

Now lets use Burp (Intruder) to find the default password to **USER**

Use the burp suite intruder to generate you payload and attack to find password credentials

start the attack to find the credentials of your password

The highlighted text responds with different in formation with the sign in page. credentials is **password**

payload = password

status code = 302

response receive = 294

length = 1426

**Flag 1**

Find the flag editing someone else’s post

- Create a post to get a flag

- Now lets edit the post

- The url contains the id of the post. Change the id and edit someone else’s post to get the flag.

Flag 3

Let use “Inspect Element” on the form when creating a new post

Now create your new post and find your flag

Flag 4

Lets find the Mystery ID Number

Hint 189\*5 =945

Post?id=945

A hidden post appeared with Flag

**Flag 5**

Cookie Tampering

Delete a user and temper with the cookie to find a flag

Use MD5 Hash find the decrypt hash of the cookie

You can use an online tool to check and decrypt the md5 hash. This also means you can create an md5 hash of the user admin by encrypting 1

When you get the hash, edit the cookie value and replace it with this one. You will be able to switch accounts

Your flag will be revealed

**Flag 6**

1. Clicked “Delete” on my post, captured request.

2. Saw the ID was an MD5 hash.

3. Guessed it was \`md5(post\_id)\` confirmed by generating hashes for post IDs.

4. Replaced hash with one from another user’s post.

5. Deleted their post and found Flag 6 in the response.

Working through the Postbook on Hacker101 CTF helped me understand how common web vulnerabilities actually appear in a real application.

**Vulnerabilities Covered**1. Insecure Direct Object Reference

2\. Cookie Manipulation

3.Password Attack

One of the biggest lessons was testing every input and feature. Almost every flag in the challenge came from interacting with normal parts of the site like posts, login forms, profile fields, and uploads. Small things like changing a parameter in the URL or inserting simple HTML were enough to reveal issues.

Happy hacking! 

Stay curious.
