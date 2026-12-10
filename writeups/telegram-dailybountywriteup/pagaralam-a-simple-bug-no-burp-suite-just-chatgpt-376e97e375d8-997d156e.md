# A Simple Bug

- **Source URL:** https://medium.com/@pagaralam/a-simple-bug-no-burp-suite-just-chatgpt-376e97e375d8
- **Fetched from:** https://medium.com/feed/@pagaralam
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15040 (id 15040)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
This is a short story about a bug I found while casually looking at how an IoT device communicates with its cloud backend. IoT systems rely heavily on automation and trust, which sometimes makes subtle security assumptions easy to overlook. This story is about one of those assumptions that didn’t quite hold up.

#### Observation

During the initial analysis, I noticed that the device consistently connected to its cloud endpoint at redacted.com over **TLS on port 8444**. This appeared to be the primary channel used by the device to transmit event-related data to the backend. At a glance, the setup looked standard and well-designed.

#### Well encrypted communication

When I first looked at the traffic, everything seemed fine.

- TLS was enabled.
- No plaintext packets.
- No obvious red flags.

#### It started with two simple questions

How does this device know it is talking to the real server?

What happens if the device talks to the wrong server?

#### Becoming fake server

Instead of doing anything complex, I took a very simple approach. I asked ChatGPT to help me create a simple Python server that listens on port 8444 and It simply presented a **self-signed TLS certificate**, generated locally.

To make the device reach my server, I positioned myself on the local network path. Using a combination of ARP spoofing to place my machine as the gateway and DNS spoofing to redirect the cloud domain to my own IP address.

#### Result

And yep, it worked. The device accepted the fake, self-signed certificate without any complaint and established a connection with my server. From there, the full request including its structure and the image data was visible in clear form on the fake server.

In the end, bug hunting isn’t about the tools you use, but how creatively you use every resource available. If AI can help you think differently, move faster, or see what you missed before, then it absolutely deserves a place in your hunting workflow.
