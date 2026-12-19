# Injected #1

- **Source URL:** https://medium.com/@red.whisperer/injected-1-from-api-bugs-to-file-impersonation-attack-477f2e5a91bf?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142229/https://medium.com/@red.whisperer/injected-1-from-api-bugs-to-file-impersonation-attack-477f2e5a91bf
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11286 (id 11286)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Injected #1: From API Bugs To File Impersonation Attack

Hi hackers!

I’m starting a newsletter based on Medium to share some important moments from the ethical hacker’s day-to-day job. Let’s dive in!

### Hacked This Week

This week was full with thorough and deep research on the API of a web app that I’m currently work on.

Once again, it turns out that even a mature product with solid experience at AppSec and used by the big brands like Google, Snapchat, Tripadvisor and more, still has to educate its developers on how a threat actor with criminal mind would abuse their features and use them against the users.

It’s not that the developers don’t understand basic security principals, but sometimes they don’t see how a hacker would do anything to break their product and weaponize everything he/she can in order to achieve anything useful — accessing data, tampering data or even disruption of services. I saw it many times with SSRF, when a company insists that sending a request on behalf of the server is a necessary feature, but they don’t think on how to prevent from people like us to take advantage of it.

In this specific case, I was looking at the app’s file-management feature — the normal stuff: upload or import a document, share it with co-workers, edit metadata. For example, a file like “Onboarding Gant.docx” for new employees, that should be accessed by many people in the company.

I started by testing the API of this file management feature in the app as a regular user with read/write permissions of files, as it is probably something normal to get from the admin.

For uploading a new file, we send a POST request to the server with a JSON containing the remote address we want to fetch the file from under the value *\`import\_address\`*. So of course I tried many types of SSRF attacks but it seemed like the application is immune to it. But in response to our POST request, we get a big JSON blob with many interesting values:

- File\_id — UUID generated for the file
- Fileondisk — same UUID from the file\_id, given to the file when writing it to the server’s disk
- Uploaded\_by — the owner of the file who actually uploaded it
- Creation\_time — when the file was uploaded to the server
- Size — the size of the file in bytes
- Title — the name of the file appears in the UI of the app
- Description — some words about the file content if the user want to add
- Some more values about the metadata of the file (width, height, folder…)

First thought: the user doesn’t need all this data, it’s absolutely unnecessary for the user. So it’s kind of API excessive data exposure. Not too bad, but also not a good practice.

Next, I wanted to see if along with the *\`import\_address\`* parameter we send in the POST request, we can also send the values we got in the response from the server and manipulate the way our file is being saved in the server. In didn’t work and the server completely ignored the additional parameters I tried.

The other thing I wanted to check is the “File Edit” feature and see if I’ll have more luck there. The “File Edit” feature sends a PATCH request to the */file/{file-UUID}* endpoint with fields like *\`title\`* and *\`description\`*, but nothing like the *\`fileondisk\`* or *\`creation\_time\`*. But let’s try again to add those parameters, this time with PATCH request. I sent a request with every parameter the server sent me in the response and — BOOM! I was able to alter important data like the file name on the disk, the owner of the file, the date when the file was uploaded and more!

This is a classic **mass-assignment** problem: the server blindly mapped user-supplied properties into the object persisted in the DB. In this codebase the problem stemmed from an update pattern that spreads arbitrary fields into the DB model (the common “rest/spread” anti-pattern in JS). The consequence: server-side schema fields that should be immutable were writable.

Behind the scenes, it happened because of this line of code:

By using the rest parameter in JavaScript (these 3 dots and a variable name), the method of updateOne takes an infinite number of arguments as an array instead of listing each one individually. It causes to every argument that is used in the schema of the object in the database to be vulnerable to modifications by the user!

Now, mass assignment on its own is bad. Couple it with **broken access control** — the API didn’t verify ownership when updating certain fields — and the world gets interesting.

If I can change uploaded\_by I can make a file appear to be owned by someone else. Combine that with changing fileOnDisk and timestamps, and you can replace a trusted user’s file with an attacker file while keeping metadata intact.

With these 2 bugs I wanted to find exploitation scenario to write in the report for the company.

So I came up with something I called **File Impersonation**: chaining these two vulnerabilities together could lead to high risk of malware distribution through files of legitimate users.

Imagine a manager uploads `Weekly-Brief.docx` for the team. An attacker uploads a malicious DOCX, then uses the chain to overwrite the manager’s file on disk and set `uploaded_by` + `creation_time` to match the original. To end users the document looks identical — it’s trusted content with a malicious payload. That’s a realistic path to malware propagation inside an org.

I wrote a report and sent to the company. The company refused to acknowledge the BAC bug and claimed that if the user has read/write permissions, the company does not consider it as a vulnerability if the user can tamper files of other users on the system. I strongly disagree, but it’s not my product.

Of course that the company couldn’t reject the mass assignment bug, as it still provides threat actor to alter data that shouldn’t be under user control.

Lessons for hunters:

- **Find the weird JSON** — large response payloads with unexpected fields are worth a second look. Excessive data often means excessive attack surface.
- **Try update endpoints** — things you can’t do on create might still be possible via PATCH/PUT.
- **Think in chains** — low-severity findings (excess data, writable flags) become critical when combined with ACL gaps or file handling bugs.
- Test for mass assignment — not only if you have a large JSON blob with parameters, use also tools like Arjun to brute-force parameters.

We’re hackers — we think like attackers. That’s our edge. Developers aren’t always missing basics; they’re often blind to creative chaining. Our job is to see how small oversights can be weaponized.

### **Chuxploit:**

Last week Intigriti hosted a CTF that I created as the challenge for October. Check out my new YouTube video with the walkthrough to this challenge, it is based on some real world cases I met.
