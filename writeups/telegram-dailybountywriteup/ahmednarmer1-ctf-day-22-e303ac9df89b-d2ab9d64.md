# CTF Day(22)

- **Source URL:** https://medium.com/@ahmednarmer1/ctf-day-22-e303ac9df89b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905092004/https://medium.com/@ahmednarmer1/ctf-day-22-e303ac9df89b
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10078 (id 10078)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CTF Day(22)

## picoCTF Web Exploitation: WebSockFish

## Introduction

### What are WebSockets and what makes it an Attack Vector?

**WebSockets** are a communication protocol that allows a **persistent, full-duplex connection** between a client (like a browser) and a server over a single TCP connection. While powerful for real-time apps, this difference from traditional HTTP makes them **a target for various vulnerabilities**. Here’s why:

### **Connection Type**:

- HTTP is **stateless** and one-way (client to server).
- WebSocket is **stateful** and **bi-directional**, allowing real-time communication.

### **Data Exchange**:

- HTTP sends headers each time.
- WebSocket sends headers only once (during handshake), then uses light frames.

### **Security Risks**:

- WebSocket can be vulnerable to **CSWSH**, **hijacking**, and **DoS** if not secured.
- Lacks built-in protections like **CSRF** or **CORS** enforcement.

### **Authentication**:

- HTTP supports cookies and headers.
- WebSocket needs manual token/auth checks during handshake.

### **Monitoring & Filtering**:

- HTTP is easier to inspect with WAFs and proxies.
- WebSocket is harder to monitor, making attacks stealthier.

## Challenge Walkthrough

Right from the description, the title *“***WebSockFish***”* gives us two key clues about the challenge:

1. **WebSocket** — This suggests that the application uses the WebSocket protocol for communication, likely instead of traditional HTTP.
2. **Stockfish** — A reference to the open-source chess engine, indicating that the lab is related to a **chess application**, possibly involving **real-time gameplay** or chess move evaluation through the backend.

By connecting these two hints, we know we’re dealing with a **chess web app that uses WebSockets for communication**, and our goal will likely involve **intercepting or manipulating WebSocket messages**.

After reaching the lab, we were presented with a single page featuring a **chessboard** and a **talking fish** that responds interactively as we play. This dynamic behavior strongly indicated real-time communication with the backend.

By inspecting the **HTML source**, we noticed the presence of the keyword **wsWebSocket connection**.

At this point, our next step is clear:

We need to **intercept the WebSocket traffic**, observe the messages being exchanged, and **manipulate the communication** to extract the flag.

While playing chess in the lab, we noticed that the application sends evaluation scores through WebSocket messages — for example, a value like -13. This score represents the game’s current state.

We decided to manipulate the value and changed it to a much larger negative number, like -130000000000. After sending it, the fish became confused and surrendered, revealing the flag !!

## The Point of This Lab

Nothing difficult here — just a simple and fun introduction to understanding what **WebSockets** are, how they work, and how **manipulating WebSocket messages** can reveal hidden behavior .
