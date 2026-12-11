# 🐛 Bug Bounty Writeup

- **Source URL:** https://medium.com/@t4nv1/how-i-turned-a-single-packet-mismatch-into-a-10-000-single-packet-race-condition-h2-http2-window-eaee18019a86
- **Fetched from:** https://web.archive.org/web/20261118164237/https://medium.com/@t4nv1/how-i-turned-a-single-packet-mismatch-into-a-10-000-single-packet-race-condition-h2-http2-window-eaee18019a86
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14978 (id 14978)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How I Turned a Single Packet Mismatch into a $10,000 Single-Packet Race Condition (H2/HTTP2 Window Bypass)

## Introduction

In the current bug bounty landscape, automated tools and LLM scanners fail at one specific boundary: **sub-millisecond state synchronization across distributed microservices**.

Standard race condition techniques — like sending dozens of parallel HTTP/1.1 requests using multi-threading — are often bottlenecked by network jitter, round-trip times (RTT), and TCP handshake overhead. Most web application firewalls (WAFs) or API gateways easily rate-limit or stagger these incoming connections, rendering classical race conditions obsolete on modern target infrastructures.

However, the widespread adoption of **HTTP/2 (H2)** introduced a fundamental shift in how streams are multiplexed over a single TCP connection. By taking advantage of HTTP/2 frame multiplexing and the **Single-Packet Attack (TCP sync head-of-line blocking)** technique, I was able to trigger a high-concurrency state window bypass on a financial SaaS platform, resulting in a **$10,000 USD** P1 triage.

Here is the technical breakdown of how the vulnerability worked, why standard scanners missed it, and how to test for it.
