# CSRF Hunting Methodology

- **Source URL:** https://medium.com/@drthkol478/csrf-hunting-methodology-basics-9e447f241043?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231012141554/https://medium.com/@drthkol478/csrf-hunting-methodology-basics-9e447f241043
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4077 (id 4077)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CSRF Hunting Methodology: Basics

--

Hi, nullorx here!

Today I would like to talk about **CSRF ( Cross Site Request Forgery )** and share a useful methodology regarding hunting for this specific web app vulnerability ;)

Im planning on writing two further posts about CSRF Hunting, so this post will be just an introduction, containing the basic information and techniques :)

Let’s get started.

# Intro: What is CSRF?

Firstly I would like to explain **what CSRF is** and **how it works**. It is actually quite simple, but it needs to be laid out properly.

So, **CSRF is a web app attack that arises due to the fact that the web app doesn’t properly verify if a user did an action on his/her own or was tricked into performing it**. A classical example of a CSRF attack is a scenario where a user receives a link, that when clicked changes their account information ( or does some other sensitive action, like buying something or transferring money ).

## Okay, but how does this even work?

Fundamentally CSRF works in the following way:

- A user is logged into the application. ( has an active session )
- The same user receives a link.
- That link, when clicked performs an action on the user’s behalf.

**CSRF works because when you send a request to the web application that you’re logged on to, your browser sends the cookies that are associated with that domain**. These cookies authenticate you ( verify who you are ) and authorize every possible action. Without any protective measures in place, the user can be made to do anything, just **by being tricked into clicking a link**.

Okay, now that we made a short overview of CSRF, let’s clear it up even more by showing some real-life based examples.

Note: In this post I am using the CSRF labs from Portswigger to showcase everything. You can go to their site and create a free account to log into their academy and try these labs yourself. I recommend them, they’re truly great ;)


# Case Number One: CSRF with no defense

Let’s imagine that we are testing an application. We research what it does, what functionality it offers etc. Then we create a user account and log in. That’s the place where we shall hunt for CSRF.

When looking for CSRF we should essentially note **every function that performs some meaningful changes.**

## That could be for instance:

- ***Changing the email.***
- ***Changing 2FA settings.***
- ***Resetting the password.***

While testing the app we visit the profile management page and see, that there is an option to update our email. How convenient, right?

Let’s spin up Burp Suite and update our email.

When we look in to the “Logger” in Burp, we see our request. Upon close examination we see, that the **only data supplied is the POST “email” param containing our new email and our session cookie.**

This functionality is vulnerable to **CSRF.**

# **That’s true because:**

- **There are no anti-CSRF protections** ( like special tokens or headers. )
- **We can insert data that will make a significant change to a victim’s account.**

Now time for action. We need to make an exploit.

Now you might ask yourself: “But the request is using POST, so we can’t just make a link to induce it, right?”.

That is true. But here the classical example of CSRF breaks into the second possible attack vector. **A link to a site which generates the request including the user’s credentials upon visiting it.**

Note: The request made by the malicious site can’t be read by its javascript code, due to the SOP ( Same Origin Policy ). So the attack can’t read any information, it can just send a request and perform changes.

If you want to learn more, check the portswigger CORS topic :)


Going to the exploit server provided in the lab, we can write some HTML code mixed with simple javascript to make this POST http request and then send the victim a link to this file, hosted on the exploit server ;)

When the user visits the page, their email will be set to “12311@gmail.com” :))

# Case Number Two: CSRF through method change

In the second example, we test the same user panel. We curiously click again on the “update email” button.

This the request we see in the logger.

Now we see that the app devs implemented a security solution against CSRF, namely a token. It looks like it is unique and bound to a specific user, but meant for multiple use ( it doesn’t expire ).

In the screenshot above it can be seen that with a valid CSRF token the request succeeds whereas with an improper one we receive an error from the application backend.

Let’s try to bypass this measure by using one of the known bypasses for CSRF exploitation, changing the HTTP Method. In this case let’s try to change the POST request to a GET request and observe the response.

Now, using the GET Method the token is not checked anymore. We can even delete it completely and the application still accepts our request.

Now we just need to adjust the exploit code from the last example and change the request method from “POST” to “GET”.

This time we can send the victim the exploit as a standalone link, pointing directly to the vulnerable application.


# Case Number Three: CSRF through deleting the protecting token

In the third example we see that the same email change request again contains a CSRF protection parameter.

The things is, that this time if we try the manipulate it or change the parameter, the request errors out.

And even if we try the method bypass we get a “405” response code from the server….

So what else can we do? As always when the problem is a parameter, we can try to manipulate it and if that doesn’t work it is good to delete it completely so see if we can induce a different response from the server.

The exploit code is pretty much identical to one in the previous example.

\*Note

An important thing that I needed to do to complete this particular challenge is to change the “Content-Type” header from plain text ( default in XMLHttpRequest ) to “application/x-www-form-urlencoded”. Just an information to bear in mind ;)


# Last Case ( #4) : CSRF through a token, not tied to a user session.

In the fourth lab once again we have the possibility to change our user email. Let’s go ahead what security solutions are in place.

Let’s look at the request.

We observe the “csrf” POST parameter without which the request fails and throws an error. Trying the previous two techniques we learned today fail….

So, what can we do now?

Well, sometimes the application only checks if the ANTI-CSRF Token is valid. That means, it checks if it exists in its database, or a large pool of tokens and it doesn’t verify which user does it exactly belong to.

You all see where this is going, right?

Let’s just add our “attacker user” anti-csrf token into the malicious request made by the js code hosted on our exploit domain :))

When clicked, the link to our domain will now make the victim change their email for the last time today.

So that was a lot, right?

I would like to end this post with the 4th example.

To sum up, let us look over what to do when hunting for CSRF:

- ***Look for functions that do sensitive operations.***
- ***Look for anti-csrf tokens.***
- ***Then try to bypass the protections using the basic methods we discussed today!***

# Thank you for reading & see you next time!

nullorx out ;)
