# How I Found an Authentication Flaw in a Chat Feature

- **Source URL:** https://medium.com/@krishnast545/my-first-high-severity-bug-how-i-found-an-authentication-flaw-in-a-chat-feature-58fb0f939a4a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240927123429/https://medium.com/@krishnast545/my-first-high-severity-bug-how-i-found-an-authentication-flaw-in-a-chat-feature-58fb0f939a4a?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7389 (id 7389)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi, I’m Krishna Tiwari, and in this blog, I’ll walk you through my first high-severity bug bounty discovery, which earned me my first bounty. Due to confidentiality, I can’t disclose the domain name, so I’ll refer to the target as example.com. Here’s how I uncovered a vulnerability that allowed me to impersonate users in a chat application due to insufficient authentication on socket connections.

# The Initial Exploration

When I began testing example.com, one of the first features I looked at was its chat functionality. My initial goal was to find common vulnerabilities such as Reflected XSS or NoSQL Injection within the chat interface. After probing around with different payloads, I couldn’t get any significant results from those attack vectors.

Undeterred, I decided to take a deeper look at the functionality using Burp Suite to inspect the HTTP traffic between the client and the server.While examining the HTTP history in Burp Suite, I noticed something interesting. The chat data wasn’t being sent through traditional HTTP requests as expected. Instead, the data was communicated via a WebSocket connection to the server. This intrigued me since WebSocket communication can sometimes introduce unique security issues.

**WebSockets** offer a full-duplex communication channel between a client and server, often used in real-time applications like chats, online games, and live feeds. Although WebSockets provide efficient data transmission, they also pose unique security risks if not properly configured:

- **No built-in authentication**: WebSockets don’t inherently provide mechanisms for managing authentication.
- **Lack of SSL/TLS**: Using plain WebSockets (ws://) instead of encrypted WebSockets (wss://) can expose communication to **Man-in-the-Middle (MitM) attacks**.
- **Session fixation**: An attacker can hijack or reuse WebSocket sessions by manipulating the session ID (sid).

I started experimenting by trying to modify the content of the chat messages mid-flight to see if I could manipulate the data sent to the server. However, each time I tried, the server responded with a 403 Forbidden status, indicating that my changes were being rejected.

Analyzing the Requests: The ‘sid’ Parameter

After hitting the 403 error several times, I closely examined the request and spotted something crucial: a parameter labeled sid (likely a session ID). My first instinct was to tamper with or remove this parameter to see if I could bypass any restrictions. Unfortunately, even after removing or modifying the sid, the server continued to block my attempts, still returning the 403 error.

# Discovering the Vulnerability

I decided to check all the WebSocket requests to see if there were any patterns or exploitable weaknesses. That’s when I found a request where the server was issuing a new sid to the user in the response. This immediately grabbed my attention.

I theorized that if I could manipulate the request to use this new sid in conjunction with another part of the chat request, I might be able to bypass the authentication checks. So, I tried changing the username parameter in the chat request and combined it with the new sid I had obtained earlier.

To my surprise, it worked!

I was able to send messages as any username I chose, without the server rejecting my requests. This meant I could impersonate other users in the chat system by simply modifying the sid and username parameters. The issue was clear: the server wasn’t sufficiently authenticating or validating the WebSocket connection when it issued a new sid.

I immediately documented my findings and reported the vulnerability as Insufficient Authentication on WebSocket Connections. Given the nature of the bug — being able to impersonate users in a chat system — it was classified as a high-severity issue.

Within three days of submitting the report, I received a response from the team acknowledging the vulnerability and its potential impact. Shortly after, my report was accepted, and I received my first bounty.

# Takeaways from My First Bug Bounty

This experience taught me a lot about the importance of persistence and understanding the **intricacies of protocols** like WebSockets. Here are some key security lessons I learned:

1. **Proper Authentication for WebSockets**: Always ensure that WebSocket connections are validated with strong authentication mechanisms. Session IDs and tokens must be checked on every request, not just during the initial handshake.
2. **Session Management**: Sessions should be invalidated or refreshed frequently, especially if tokens like **sid** are involved. Reusing session tokens without sufficient validation opens up potential attack vectors like session fixation.
3. **Encryption**: WebSocket communication should always use **WSS** (WebSocket Secure) to prevent MitM attacks. Insecure communication channels can be intercepted easily, exposing sensitive information.
4. **Server-Side Validation**: Never trust the client. Always enforce strict validation and authentication checks on the server-side to prevent parameter tampering or manipulation.

# Addressing WebSocket Security

This vulnerability highlighted several critical issues related to **WebSocket security**:

1. **Strong Authentication and Authorization**: WebSockets don’t natively handle authentication beyond the initial handshake. Developers must implement strong **authentication mechanisms** at the application layer. For instance, the **sid** (session ID) should be tied directly to the authenticated user’s session and validated with each WebSocket request.
2. **Token Expiry**: Session tokens (such as the sid) should have an expiration time and be invalidated when a new session is created. Implementing **token revocation** can prevent unauthorized reuse of session IDs.
3. **Use of WSS**: All WebSocket communication should be encrypted using **WSS (WebSocket Secure)** to protect against **eavesdropping** and **MitM attacks**. Failing to use encryption exposes sensitive data like session IDs, chat messages, or user credentials.
4. **Rate Limiting and Monitoring**: Implement rate limiting on WebSocket requests to prevent brute-force attempts to hijack or manipulate sessions. Monitoring for suspicious WebSocket traffic patterns can also help in detecting and mitigating attacks early.

# Conclusion

Finding my first high-severity bug was a rewarding experience, not just because of the bounty but also for the knowledge and confidence it gave me moving forward. I hope this story inspires you to keep pushing in your own bug bounty journey. Happy hunting!
