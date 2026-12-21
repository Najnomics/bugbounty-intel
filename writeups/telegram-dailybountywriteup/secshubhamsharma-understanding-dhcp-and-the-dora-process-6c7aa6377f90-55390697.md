# A Beginner’s Guide to Understanding DHCP and the DORA Process

- **Source URL:** https://medium.com/@secshubhamsharma/understanding-dhcp-and-the-dora-process-6c7aa6377f90?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905224352/https://medium.com/@secshubhamsharma/understanding-dhcp-and-the-dora-process-6c7aa6377f90
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10169 (id 10169)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# A Beginner’s Guide to Understanding DHCP and the DORA Process

Hey folks, welcome to another article. In this article, I’m going to talk about DHCP and the DORA process, covering everything about it.

You must thank DHCP because whenever you connect to a Wi-Fi network and starts using the internet without typing anything complicated, that’s because of DHCP. It works in the background and quietly assigns your device the network settings it needs to communicate.

### In this article, we will break down:

1. What is DHCP ?
2. Why is it used ?
3. What is the DORA process ?
4. How does it all work together

## What is DHCP ?

**DHCP** stands for **Dynamic Host Configuration Protocol**. It runs on **ports 67–68**. It is a **network management protocol** used to automatically assign IP addresses and network configuration details to devices on a network.

So think of it like this when a device gets connected to a network, there must be a way for those devices to communicate. And as you know, devices need IP addresses. How do they get the IP address? Who is responsible for assigning it?

Well, you have the answer now it all happens with the **DHCP protocol**.

Instead of setting IP addresses manually for every device, DHCP does it for you **quickly and accurately**.

### When a device (like a laptop or phone) joins a network, it needs:

1\. An IP address (to identify itself)

2. A subnet mask (to understand which network it belongs to)

3. A default Gateway (to connect to the internet)

4. Some other configuration (so that devices can communicate)

## How Does DHCP Work ? (The DORA Process)

Now we know what DHCP is. There is a **4-step process** through which a DHCP server assigns an IP address to a device, and that process is called the **DORA process**, which means:

Now there is two things to know,

Client → The client is the device which wants an IP address, Port(68)

DHCP Server → The DHCP Server assigns IP address to the Client Port(67)


## 1. D — Discover

Your device knows it must get an IP address to function, but it doesn’t know where the DHCP server is. At this point, the client (device) doesn’t have any IP address to directly communicate with the DHCP server. So it sends a **broadcast packet** to the entire network.

### Technical Behavior:

- The packet is sent to IP `255.255.255.255` (broadcast to all devices on the subnet).
- The client’s source IP is `0.0.0.0` (because it doesn't have one yet).
- It uses **UDP port 68 (client) → 67 (server)**.
- This message contains the device’s **MAC address** so the DHCP server can reply directly.

So the purpose of this step is to discover any available DHCP server on the network.


## 2. O — Offer

Now, one (or more) DHCP servers on the network hear the broadcast. Then the server sends back a **DHCP Offer** message to offer the client (device) an IP address and other network configurations.

The DHCP server assigns the IP address to the device on a **lease time**, meaning the client gets the IP for a specific time. After that, it expires, and the client must **renew the lease**.

### Technical Behavior:

- This can be sent as:
- **Unicast** to the MAC address of the client, or
- **Broadcast**, depending on the situation (e.g., if client still doesn’t have an IP).
- Includes:
- Proposed **IP address**
- **Subnet mask**
- **Default gateway**
- **DNS servers**
- **Lease time**
- Server ID (to identify which DHCP server sent it)

So the purpose of the offer process is to let the client know that a DHCP server is available and ready to assign an IP address.


## 3. R — REQUEST

The client selects one DHCP Offer (usually the first one received) and sends a **DHCP Request** to the DHCP server, accepting the offer. If there were multiple offers, this also lets other DHCP servers know that their offer was not accepted.

### Technical Behavior:

- This message is **broadcasted again** to ensure all DHCP servers receive it.
- It includes:
- The **IP address being requested**
- The **server identifier** (ID of the chosen DHCP server)
- Still sent from `0.0.0.0` (source) because the client **hasn’t been fully assigned** the IP yet.

The purpose of Request process is to formally request the offered IP address and confirm the intention to use it.


## 4. A — Acknowledge

The DHCP server sees the request and replies with the **IP address** and other networking configurations. This message **officially assigns** the IP address to the client.

### Technical Behavior:

- May be sent as **unicast or broadcast** depending on the client’s ability to receive unicast.
- Includes:
- IP address
- Subnet mask
- Default gateway
- DNS servers
- Lease time
- The client **now configures its TCP/IP stack** with these details and can begin normal communication.

So the purpose of Acknowledge process is to finalize the lease and allow the client full access to the network.


## Final Thoughts

DHCP may be a background service, but it plays a vital role in how devices connect to networks today. By understanding the **DORA process**, you gain deeper insight into how networking works and why IP assignment is mostly hassle-free for end users.

Whether you’re preparing for a certification, writing documentation, or just curious about networking, grasping DHCP is a fundamental step.

I hope yo liked the article and In case you have any questions or anything you can connect with me

Linkedin: [https://www.linkedin.com/in/secshubhamsharma/](https://www.linkedin.com/in/secshubhamsharma/)

Email: [secshubhamsharma@gmail.com](mailto:secshubhamsharma@gmail.com)

Thank You, For reading till the end
