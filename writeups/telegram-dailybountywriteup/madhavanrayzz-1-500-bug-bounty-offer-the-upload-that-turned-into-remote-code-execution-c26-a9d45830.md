# €1,500 Bug Bounty Offer — The Upload That Turned Into Remote Code Execution

- **Source URL:** https://medium.com/@madhavanrayzz/1-500-bug-bounty-offer-the-upload-that-turned-into-remote-code-execution-c263f45a4f6d
- **Fetched from:** https://medium.com/feed/@madhavanrayzz
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15053 (id 15053)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
The program offered me **€1,500** after I reported that its application had executed a file I uploaded. The test ended with a reverse shell. It started with a much simpler question: **What happens to a file after the application says “Upload successful”?**

### Why did I look at file uploads?

I started by checking the application with Wappalyzer. It indicated that the site used PHP. When I saw that the application also accepted file uploads, I wanted to know how those files were handled after they reached the server.

Think about uploading a profile picture. You choose a file, get a confirmation, and move on. The application still has to do something with it behind the scenes. It might store it, process it, or serve it back to a browser. I wanted to know whether this application could also **execute** something a user uploaded.

### The upload worked. What did I know at that point?

The application accepted my test file. That answered one question: it let the file through. I still didn’t know how the server would handle it.

If you were writing the report at that point, what could you say with confidence? **The upload succeeded.** The bigger claim, that the server executed the file, needed its own evidence.

### Where did ngrok come in?

I used **ngrok** to make my test endpoint reachable from the server. Its role was to relay the connection back to my test environment.

Then the connection came back, and I had a reverse shell. In plain terms, the server opened a connection that gave me command access with the permissions of the application process. That was my evidence of **remote code execution (RCE)**.

### What did I lead with in the report?

My testing notes started with Wappalyzer. In the report, I put the impact first:

*The application executed a user-uploaded file as server-side code, allowing commands to run with the application process’s permissions.*

That gave the security team the finding in one sentence. The rest of the report explained how I got there. The program reviewed it and offered **€1,500**.

The part I’ll remember is what the upload confirmation left unanswered. The browser told me the file had arrived. I still had to find out what the server did with it.
