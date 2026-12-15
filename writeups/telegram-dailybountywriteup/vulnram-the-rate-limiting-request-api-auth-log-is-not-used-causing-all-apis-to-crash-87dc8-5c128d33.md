# The rate limiting request /api/auth/_log is not used causing all APIs to crash.

- **Source URL:** https://medium.com/@VulnRAM/the-rate-limiting-request-api-auth-log-is-not-used-causing-all-apis-to-crash-87dc89c4f178?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501113244/https://medium.com/@VulnRAM/the-rate-limiting-request-api-auth-log-is-not-used-causing-all-apis-to-crash-87dc89c4f178?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9125 (id 9125)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The rate limiting request /api/auth/\_log is not used causing all APIs to crash.

**Hello everyone,**

Today, I will talk about a vulnerability I discovered in A certain website. In summary, it is an **Resource consumption**

**About Me:**

My name is Ramzey Elsayed Mohamed , and I am a cybersecurity professional specializing in penetration testing, bug hunting, and vulnerability research. I have extensive experience in identifying and reporting security flaws to enhance the safety of digital platforms. ِAnd my nickname is @VulnRAM

**##About a Resource consumption in API Vulnerability##**

The product does not properly control situations in which an adversary can cause the product to consume or produce excessive resources without requiring the adversary to invest equivalent work or otherwise prove authorization, i.e., the adversary’s influence is “asymmetric.”This can lead to poor performance due to “amplification” of resource consumption, typically in a non-linear fashion. This situation is worsened if the product allows malicious users or attackers to consume more resources than their access level permits.

**## Impact (**High)**##**

Impact (as an Attacker)

Exploiting this vulnerability allows an attacker to:

Disrupt Service Availability: By continuously sending requests to the /api/auth/\_log endpoint, an attacker can overwhelm the server, causing it to slow down or become unresponsive.

Affect User Experience: Legitimate users may experience delays or inability to access critical session-related functionalities. and Retrieve data and specify the user to retrieve their data

Resource Exhaustion: The server may consume excessive CPU, memory, or disk space while logging each request, leading to further degradation of service.

Amplify Attacks: Combining this attack with other vectors (such as distributed DoS) could magnify the impact and prolong service outages.

# ##How I Found the Vulnerability##

During a penetration test, I discovered a Denial of Service (DoS) vulnerability in the session management API of a target application. This issue arises due to a flaw in how session errors are handled and logged.

# Vulnerability Description

The application uses the /api/auth/\_log endpoint to handle session errors. This endpoint is intended to log session-related activities, such as login attempts or session timeouts. However, it appears that the endpoint processes incoming requests without enforcing rate limiting or authentication checks. Retrieve data and specify the user to retrieve their data

## I tried to check if there was a limit on using this API, so I sent 1,000 requests to it using **Intruder** with random values,

## and the surprise… Guess what happened ….??!!

## I found that all request responses were **200 OK**, with a significant delay in the server’s response to these requests….!!!

# This left me confused, and I started thinking about it.

So I started analyzing all the requests related to this API.

I started thinking about it as if I had put it into a mathematical equation.

Since the API is named **/api/auth/\_log endpoint**, I also found that the API responsible for login, logout, user data retrieval, and all critical operations—such as requesting or building anything—completely depends on **/api/auth/**

Additionally, this API has another branch: **/api/auth/\_log endpoint**.

My mind was about to explode from all the calculations! Hahaha! 😅

And after a long analysis and deep thinking… I **finally** found it! 🎉

And the analysis went as follows:

First, since the API that has no request limit is **/api/auth/\_logWhat is this API, and what does it do?**

This API directory is responsible for logging session errors or failures.

On the other hand, the **/api/auth/authentication, session management, retrieving user data, and identifying user purchases to add them to each user's shopping cart.**

So, imagine the following scenario:

What if an attacker **sent more than 100,000 requests** from multiple different locations to **/api/auth/\_log**

What do you think would happen? 🤔

As I expected, first, the server would be **flooded with session error logging requests**, causing it to crash. But is that all?

**Of course not!**

This would also lead to a **complete failure of the website’s frontend**, affecting:

- **Logins and logouts**
- **User data retrieval**

Which in turn would result in **significant financial losses** due to the **disruption of all authentication processes on the server.** 🚨

# And finally… once again!

# Now you think the loophole is acceptable and you took the bonus

# No , That was the response from the triage team…! 😅

# My Facebook account :

[https://www.facebook.com/profile.php?id=100035076459679](https://web.archive.org/web/20250501113244/https://www.facebook.com/profile.php?id=100035076459679)

# My linkedin :

[https://www.linkedin.com/in/ramzey-elsayed-mohamed-1a2126246/](https://web.archive.org/web/20250501113244/https://www.linkedin.com/in/ramzey-elsayed-mohamed-1a2126246/)
