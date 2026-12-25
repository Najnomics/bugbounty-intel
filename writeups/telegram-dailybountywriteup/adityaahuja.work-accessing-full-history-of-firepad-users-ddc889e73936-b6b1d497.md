# Accessing full history of Firepad users.

- **Source URL:** https://medium.com/@adityaahuja.work/accessing-full-history-of-firepad-users-ddc889e73936?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250215175557/https://medium.com/@adityaahuja.work/accessing-full-history-of-firepad-users-ddc889e73936
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7340 (id 7340)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Accessing full history of Firepad users.| CVE-2024–51210

[Firepad](http://www.firepad.io/) is an open-source, collaborative code and text editor which allows users to easily copy-paste contents from one instance to another.

It’s very simple to use where you just create your own private pad with a desired name and just paste content. You can open the same pad anywhere else and the data you have pasted will be available there. That's it.

But what happens after you delete the text from the editor? It must be gone forever right? Unfortunately that’s not the case here. Don’t be surprised when I say firepad does not delete the pasted data from it’s server, it just makes it disappear for the end users. Let's dig down further on how to extract the pasted data from firepad

Opening the pandora’s box


Intercepting the requests made when a new pad is created and data is input into the same, I came across a bunch of HTTP and WebSocket requests which were being made. Existing data is loaded onto the firepad using Websocket request to the backend server, but the interesting part is that the WebSockets not only transfer the existing data, but also the whole history of everything that has ever been pasted onto it.

Firepad does not have any authentication mechanism which means anyone can access the private pads by just knowing the identifier, but being able to retrieve history of what other people might have pasted at some point of their life increases the criticality of the issue.

Proof of Concept


Now we remove the data and send the request again.

And boom! we got the content which has been deleted by the user.

This security gap can lead to leakage of sensitive data like passwords,keys etc. which a user might have pasted here and has the misconception that deleting it after use has completely removed it from anywhere.

Digging deep I was able to find potential endpoints and credentials of I don’t know maybe friends, colleagues etc..XD.

Anyway folks, thanks for reading.
